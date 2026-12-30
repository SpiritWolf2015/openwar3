# 镜头 —— 焦距、缩放、贴地跟随，与地图自己的镜头

[English](../camera.md) | 简体中文

Warcraft III 的镜头实际做什么，
以及那个让本项目连着错好几次提交的坑。
这里的数字是**对照真实客户端实测**的，
用一把任何资产都污染不了的尺子（见下）
—— 此前两次尝试都测的是一个*模型*，
两次都错了。

代码在
[`src/render/mapViewer.ts`](../../src/render/mapViewer.ts)
（`GAME_FOV`、`fovFromWc3`、
`ZOOM_MIN`/`zoomMax`（render/zoomRange.ts）、
`meleeStart`、`followGround`、
`readCamera`/`writeCamera`）、
[`src/render/scriptCamera.ts`](../../src/render/scriptCamera.ts)
（地图脚本所驱动的 tween），
字段默认值在
[`src/data/gameplayConstants.ts`](../../src/data/gameplayConstants.ts)
（`CAMERA.*`）。

## TL;DR

| 量 | 值 | 从哪来 |
|---|---|---|
| **渲染用焦距** | **32°** 垂直 FOV | 从真实客户端实测（见下）。**不是** FOV 字段 |
| FOV *字段* | 70 | `Scripts\Blizzard.j` 的 `bj_CAMERA_DEFAULT_FOV` —— 脚本**所说**的；`fovFromWc3` 把它放到焦距上 |
| 默认距离 | 1650 | `bj_CAMERA_DEFAULT_DISTANCE` —— **真实客户端**一局开局所在之处 |
| 我们开局的距离 | **2400** | 我们的、且是刻意偏离：滚轮远端（`meleeStart` = `zoomMax()`，2400，除非玩家 "Maximum Zoom:" 挪了它） |
| Angle of attack | 304（= −56°） | `bj_CAMERA_DEFAULT_AOA` |
| Rotation / FarZ | 90 / 5000 | `bj_CAMERA_DEFAULT_ROTATION` / `_FARZ` |
| **近平面** | **100** | `UI\MiscData.txt` [Camera] `NearZ` —— 过场是照它创作的（见下） |
| 焦点高度 | **它下方的地形** | 镜头保持的是到**地面**的距离、不是到 z = 0 |
| 我们的缩放范围 | 1250 – 2400 | 我们的；夹住 WC3 的 1650 默认。WC3 自己的滚轮止点在我们信得过的任何地方都没记载 |
| 滚轮 | 7 档，0.44 s 缓出 | 我们的。WC3 镜头的任何东西都不 snap —— 见"滚轮按档移动" |
| 最近档的 AOA | 地平线上 30° | 我们的；近缩放倾进第三人称视图 |
| Insert / Delete | ±90°，线性，约 0.45 s | 角度来自手册/wiki；速率是我们的 |
| Melee 镜头中心 | 起始**工人** | `Blizzard.j:8299` —— *不是*城镇大厅 |

## 那个坑：焦距与距离是同一个旋钮

你看到的东西由
**distance × tan(fov/2)** 决定。
收窄焦距、一切看起来更远；
把距离推出去可以藏住这点，
而画帧看起来几乎一样。
于是一个错的焦距不会自称"焦距错了"
—— 它自称*游戏里每个距离都意味着错的东西*，
而且很容易一直靠调缩放常量来"修"它。

因为两者退化，
**任何求解都必须钉住一个**。
钉距离：一局 melee 开局帧保证在
`bj_CAMERA_DEFAULT_DISTANCE`（1650）、
AOA 304、rotation 90、
且没有脚本碰过它。

## 32° 是怎么确立的（照做、别重新争）

用一把游戏自己定义的尺子。
`Blizzard.j` 的 `MeleeStartingUnits*`
把五个起始工人放在它*随后把镜头居中于*
的那个点周围的精确偏移上：

```jass
local real unitSpacing = 64.00
...
call CreateUnit(whichPlayer, 'hpea', peonX + 1.00 * unitSpacing, peonY + 0.15 * unitSpacing, ...)
call CreateUnit(whichPlayer, 'hpea', peonX - 1.00 * unitSpacing, peonY + 0.15 * unitSpacing, ...)
...
call SetCameraPositionForPlayer(whichPlayer, peonX, peonY)
```

于是两侧两个工人**恰好相距 128 世界单位、
在焦点处**。
没有模型尺寸、没有资产缩放、
没有关于镜头指向哪的猜测。

1. 在真实客户端开一局遭遇战
   （`Frozen Throne.exe -window`），
   截**没碰滚轮**的开局帧
   —— 500/150 资源是什么都还没发生的证据。
2. 选中工人好让它们的**选中圈**被画出
   （那些平躺在地面；
   一条血条浮在约 100 单位上、
   读起来宽约 5 %）。
3. 量两个侧面工人圈心之间的像素距离。

在 1424×720 帧里，
128 世界单位对应约 101 px，
于是以
`k = (H/2)/tan(fov/2) = px_per_unit · z`：

```
  k    = 0.786 px/unit × 1614  ≈ 1269
  fov  = 2·atan(360 / 1269)    ≈ 31.7°      ⇒ 我们渲染 32°
```

拿一个 MPQ 直说的尺寸交叉核对：
在 32° 下人族 Town Hall 的墙环量得
约 400 世界单位宽，
而它的 ubersplat
（`Splats\UberSplatData.slk`，
`HTOW`，`Scale` 230 = 半宽）
是 460 宽
—— 墙恰好坐在自己的土块内侧，
与屏上一样。
45° 下它们会是 610 宽、
70° 下约 690，
两者都明显溢出它。

### 早先那两个答案，以及为什么没中

- **45°** 拟合了两个地标（矿 + 城镇大厅），
  却不得不同时网格搜索镜头焦点，
  于是拟合有地方可藏。
- **70°** 在一帧它以为是 1920×1080 的画面上
  量了城镇大厅墙环 320 px。
  那帧是 1424×720。
  在真实高度上跑同样数字，
  那次测量说的是 45°、不是 70°
  —— 是分辨率搞混、不是新发现。

两者都对着一个**模型**标定，
于是都继承了我们自己渲染器
对那个模型尺寸弄错的一切。
工人间距没有这种失败模式。

> FOV 字段在 WC3 写它处仍是 70，
> 而 `GetCameraField` 在默认镜头上
> 仍必须答 70。
> `fovFromWc3`/`fovToWc3`
> 在 **tan 空间**里翻译，
> 于是一个脚本所请求的取景*比例*被保留：
> 70 ⇒ 32°，
> 而一张收窄到长焦的地图
> 按它在真实游戏里同样的倍数收窄。

## 焦点骑在地形上

WC3 保持的是到**屏幕中央下方地面**的距离、
不是到 z = 0 平面
—— 滚上一片高地，镜头随之爬升。
`followGround` 每帧采样焦点下的地形、
设 `target[2] = ground + CAMERA_FIELD_ZOFFSET`
（议题 #73），
其中地面是平滑过的那个（见下）。

把焦点钉在 z = 0，
会让每张地图为自己的地形付账：
在 Tirisfal Glades 最高的高地（+1268）上，
眼睛 —— 只在焦点平面上方
1650·sin 56° = 1368
—— 最终几乎陷在泥土里，
而一张坐在平面下方的地图取景又过宽。
Melee 地图大多开在中等高度的平坦高地，
自定义地图则去作者放它们的任何地方，
这恰好是该议题所报的
"自定义地图看起来和对战地图不同"。

**它所骑的地形是平滑过的。**
真实客户端的焦点并不坐在它下方的地面上：
它浮过河床、在到悬崖前先升起、
且从不落进池塘。
用一份 Twisted Meadows 的拷贝实测
（其脚本在过场模式下巡览八个点，
AOA 330、distance 1650、ZOFFSET 0，
于是焦点高度就只是引擎的地形答案、别无其他），
把每个真实帧与我们的对照、
焦点以 20 单位步进扫过，
外加《冰封王座》credits 自己的镜头：
对角落高度做一次
**σ = 4 格（512 单位）** 的高斯模糊
把八点全拟合到 11 单位 RMS，
约等于测量分辨率，
而原始地面差 57
（credits 的目标：地面 204、
平滑后 314、实测 314）。
它是地面而非水面。
触及范围是数据的；
核的形状是我们的，
因为同触及范围的一个盒或帐篷拟合得几乎一样好。
`CameraHeightField`（render/cameraHeight.ts）
每张地图构建一次。

跟随是**缓动**的（`GROUND_EASE`，约 0.12 s），
否则翻过悬崖会让整个视图一帧里
猛跳 128 单位的一层；
一次真实瞬移（加载地图、小地图跳转、
脚本应用镜头）
被检测为一帧里焦点移动 ≥ 512 单位、
改为直接吸附。

所以 `CAMERA_FIELD_ZOFFSET` 按它**所是**存储
—— 一个**高于地形的偏移**、不是焦点的世界 z。
`readCamera`/`writeCamera` 说的是偏移；
`followGround` 把地面加回去。

## 近平面是 100，且过场依赖它

`UI\MiscData.txt` [Camera] 在 `FarZ` 旁
带 `NearZ=100,100,100,100,100,100,60`：
镜头 100 世界单位内什么都不画。
那读起来像渲染器的私事、其实不是。
一个 camera 对象是在 World Editor 里
凭眼摆的、
在同一个近平面之下，
于是什么都拦不住作者把眼睛停在一个 doodad 里
—— 编辑器从没让他们看见那面墙。

Prologue02 收尾那场是发现它的例子。
`gg_cam_Victory_Alternate_C`
（"I'm fine, little brother" 下的双人镜头）
有 rotation 55.8、AOA 346.5
和到一个比监狱院子低两层 cliff 的目标
1509.9 的距离，
这把眼睛放在约 (-5089, -2884, 710)
—— 在一面位于 (-5120, -2752)、
正挡住视图的 Barred Wall（`DSp9`）
后面约 70 单位。
真实客户端把那面墙切掉、
显示院子里的 Grom 和 Thrall；
以近平面 16 画同一镜头
得到的是墙的内部：
两根模糊的柱子和一根横梁，
中间夹着兽人的腿。
镜头的位姿、焦距或高度没有一样错
—— Grom 和狼两种情况下落在同样像素上。

所以近平面是 `CAMERA.NEARZ`
（data/gameplayConstants.ts），
对对局和过场 alike：
任何别的"这个场景里镜头位置有点怪"的报告，
在碰镜头任何东西之前
都该先核对眼睛 100 单位内立着什么。

## 地图自己的镜头

World Editor 写出的每个 camera 对象
都带**整套字段**，
不管地图作者对其中的字段有没有用意。
`(4)WarChasers` 的 `gg_cam_CamStart1`
精确就是 `bj_CAMERA_DEFAULT`、
只把距离推了一下：

```jass
call CameraSetupSetField( gg_cam_CamStart1, CAMERA_FIELD_ZOFFSET,         0.0,    0.0 )
call CameraSetupSetField( gg_cam_CamStart1, CAMERA_FIELD_ROTATION,        90.0,   0.0 )
call CameraSetupSetField( gg_cam_CamStart1, CAMERA_FIELD_ANGLE_OF_ATTACK, 304.0,  0.0 )
call CameraSetupSetField( gg_cam_CamStart1, CAMERA_FIELD_TARGET_DISTANCE, 1790.9, 0.0 )
call CameraSetupSetField( gg_cam_CamStart1, CAMERA_FIELD_FIELD_OF_VIEW,   70.0,   0.0 )
call CameraSetupSetField( gg_cam_CamStart1, CAMERA_FIELD_FARZ,            5000.0, 0.0 )
```

……而它的 `Snap Camera to Player` 触发器
**每 2 秒**重新应用它
（`TriggerRegisterTimerEventPeriodic`，2 s），
叠在用 `SetCameraTargetControllerNoZ`
骑着玩家 wisp 之上。
那个 70 是*默认*字段、
不是广角请求：
经 `fovFromWc3` 它落在
1790.9 处普通的 32° 焦距上，
那正是地图的意思、也是真实客户端所显示。
（它还附带 `Player1..7 Disallow MouseWheel`
触发器：WarChasers *打算*管住你的镜头。
那部分是真实的；别动它。）

## 缩放

`ZOOM_MIN = 1250`，
远端 `zoomMax()` 默认 **2400**，
而一局对局**完全缩到最远**开局
—— `meleeStart` 是 `zoomMax()`，
即缩放档 0。
因为焦距是对的，
这些距离意味着真实游戏里它们所意味的东西。

- **远端属于玩家**：
  Options → Gameplay → "Maximum Zoom:"
  （一个滑块和一个编辑框，
  1700–4000、步长 100、默认 2400；
  glue Options 界面和 F10 → Options  alike；
  `render/zoomRange.ts`）。
  我们的 —— 真实客户端没有滚轮可设。
  更长的范围按默认梯子的比例**加档**
  （`zoomSteps`，2400 时 7 档、
  4000 时 12 档）
  而非把七档拉长，
  于是一格感觉相同；
  远平面和距离雾本就随距离缩放，
  于是超过 2400 没什么画错。
  对局中途调低它会立刻把滚轮收进来
  （`seenZoomMax`）。
- **绝不为改变游戏有多宽敞而重调焦距。**
  杠杆是 `zoomMax`。
  改 `GAME_FOV` 会静默地重新定义
  每个距离常量和每张地图的镜头。
- WC3 自己的滚轮止点没测过；
  1250/2400 是我们的选择、不是地面真相。
- **开局距离是对真实客户端的刻意偏离**，
  后者开在 `bj_CAMERA_DEFAULT_DISTANCE`
  （1650，约第 4 档）。
  开发者要求的；
  回退意味着把 `meleeStart` 指回
  `CAMERA.DEFAULT_DISTANCE`、别无其他。
  常量本身仍是 1650、仍意味着它本所意味的
  —— `SetCameraField(CAMERA_FIELD_TARGET_DISTANCE, …)`、
  `CameraSetupApply` 和每张地图自己的镜头
  都未触碰。
  只有**玩家**滚轮起始的那一档挪了，
  于是一个把镜头停住再交回的脚本
  （`ResetToGameCamera`）
  仍把玩家送回他们实际所在的缩放。

### 滚轮按档移动，且每次移动都被插值

WC3 镜头的任何东西都不 snap。
滚轮是一架**固定档的梯子**
（`zoomSteps()` —— 默认范围下 7 档、
`zoomStopDistance`），
一格就是一档；
镜头随后在 `ZOOM_EASE`
（**0.44 s**，三次
—— 应开发者要求从 0.22 翻倍，
为更长、更从容的滑动）
上**缓出**到那一档。
档是几何的
—— 每档比上一档近同一个*比例*
—— 因为那才是一个距离在屏上所值的：
150 单位在缩近时是一整步、
在缩远时是一次轻推。
2400 → 1250 上的七档
也几乎把 WC3 自己的默认（1650）
精确落在第 4 档上，
于是一局开在那里的对局会开在**档上**
而非两档之间
—— 而我们的、开在 `zoomMax()` 上的，
出于同一理由坐在第 0 档。

缓动永远从**镜头此刻所在处**起、
而非从它离开的那档起，
于是一秒内连拨四次
是一次连续的推轨、
而非四个打架的 tween。
`zoomStopOf` 从一个原始距离读回档，
于是一张地图的脚本把镜头停在
两档之间后梯子仍有意义。

### 最近的一档会倾斜镜头

最后一格不只是更近
—— 它把 angle of attack 从默认的
地平线上 56° **降到 30°**
（`TILT_FINAL_AOA_DEG`），
把俯视变成缩到底时得到的
深梯形 / 第三人称镜头。
它随距离搭同一段缓动，
于是下降与推轨是一次动作，
且它被限定在最后一档
（`TILT_STEPS = 1`），
于是其他每个缩放级别都保持
WC3 精确的 56°。

最初那次扫描（在 Echo Isles 上拍：
50/45/40/35/30）挑了 **40**
—— 45 几乎看不出来。
开发者随后要求最后一格多转些，
于是它现在坐在同一次扫描的底部：
56° → 30° 是 **26°** 的下降、
对从前的 16°。
代价正是扫描记下的那个
—— 30 时树线和地图远边升进画框顶部
—— 而超过 30 就超出曾被看过的范围。
把下降摊到更多档仍是错的杠杆：
它会让普通的中段缩放丢掉原生的 56°。

因为滚轮如今是唯一改动 AOA 的玩家控制，
玩家的镜头是一个距离**和**一个俯仰
—— `playerDistance` + `playerPitch`，
两者都喂给 `ScriptCamera` 的
"game camera" getter，
于是 `ResetToGameCamera` 交回你实际有过的视图。

## Insert / Delete 转动视图

> "Hold down Insert to rotate view 90 degrees left
> and hold Delete to rotate view 90 degrees right.
> Letting go of the key will snap the view back to center."
> —— 经典手册/wiki。

按住 = 朝 ±90° 转，
松开 = 转回 0。
这一项是**线性**的
（`SPIN_RATE`，200°/s，
四分之一圈约 0.45 s）、不缓动：
它是一个按住的控制，
于是必须在按住期间恒速转、
并在极限处死停。
一次缓出会让最后几度爬、
按键感觉卡住。

它被留作一个**偏移**（`spin`），
且只有它每帧的 *delta* 被加到 `yaw`，
于是这次摆动与任何别的持有旋转的东西
（地图镜头、脚本 tween）**合成**、
而非替换它。
`writeCamera` 绝对地设 rotation，
所以它也把 `spin` 归零
—— 从一个已不再含该偏移的 yaw 里
把它解出来，
会在键抬起时把镜头留在偏 90° 处。

## Melee 镜头居中

Blizzard.j 把开局镜头居中在**起始工人**上、
不是城镇大厅
（`Blizzard.j:8297`，每种种族同一块）：

```jass
if (doCamera) then
    // Center the camera on the initial Peasants.
    call SetCameraPositionForPlayer(whichPlayer, peonX, peonY)
    call SetCameraQuickPositionForPlayer(whichPlayer, peonX, peonY)
endif
```

工人簇坐落在大厅与最近金矿之间，
于是**城镇大厅落在略偏右于中心**
—— 真实客户端和我们 alike。
我们靠执行 Blizzard.j 本身
而非重新实现 melee 设置免费拿到这点，
所以这里没什么可"纠正"。
（这也正是工人间距可用作尺子的原因：
镜头精确指向它们中间。）

## `SetCameraQuickPosition` 不是一次镜头移动 —— 它是空格键

那两行不是笔误、
也不是双保险式地移动两次。
**`SetCameraQuickPosition` 什么都不移动。**
World Editor 给这个动作的名字是
`"Set Spacebar-Point"`，
而旁边的提示一字不差说了一个是什么
（`UI\TriggerStrings.txt`）：

```
SetCameraQuickPositionLocForPlayer="Set Spacebar-Point"
SetCameraQuickPositionLocForPlayerHint="A spacebar-point is a location that the game camera jumps to when the player presses the spacebar."
```

按键本身在 `UI\HelpStrings.txt`
—— "**Spacebar** — Center on last notification(s)"
—— 而它往回够多远是 TipStrings **Tip36**：
"Pressing the spacebar will center your screen
on the location of the last transmission.
Repeatedly pressing the spacebar will move
your screen through the locations of the
**last eight** transmissions."
所以它是一个八个的环、最新在前，
一次按下沿它往回走一步。
一条新通知把行走放回顶部。

两样东西武装它
（`mapViewer.noteSpacebarPoint`）：
**一次小地图 ping**，
那正是一条通知
—— `DoTransmissionBasicsXYBJ`
会 ping 说话者，
于是"最后一次传输"自己武装自己
—— 以及脚本自己的
`SetCameraQuickPosition`。
一个重复最新那点的点不占槽，
因为原生的任务给予者那一对
在同一地点两样都做：

```jass
call PingMinimapLocForForce( udg_AAAPG_Arthas, GetRectCenter(gg_rct_LedgerCenter), 7.00 )
call SetCameraQuickPositionLocForPlayer( udg_AAAP_Arthas, GetRectCenter(gg_rct_LedgerCenter) )
```

把它读成一次跳转不是小错。
*The Defense of Strahnbrad*
在**每个**任务 ping 旁设一个
spacebar-point，
于是每一个都把镜头从玩家正在做的事上拽走
—— 而 Ledger Quest 那一对
上面一行的 `SmartCameraPanBJ(…, 0.5)`
若下一行反正吸附到同一点就毫无意义。

## 按住英雄键或编队数字，镜头跟随

在双击窗口内点两次 `F1`/`F2`/`F3`
或一个编队数字，
会把镜头居中到那次选中。
**把第二次按下保持住**，
镜头就骑着它直到键抬起（议题 #114）
—— 与按住肖像同一个手势，
后者锁到主单位（`focusSelected`）。

两半瞄准同一个点，
而那个点是一**具身体**：
队伍的领队单位
—— 它的 "captain" ——
即 `orderedSelection` 的第一个
（最高 `UnitData` `prio`，于是英雄领先；
平局时最老优先），
也就是控制台肖像正显示的那个单位。
`selectionAnchor` 是跳转和按住跟随
都问的唯一答案。

它刻意**不是**成员的质心。
质心是队伍中间的一个点、
而非其中任何一个上的点，
于是一旦队伍不站成一团
—— 落下的掉队者、冲在前的英雄、
仍在走回家的工人
—— 它就落在他们之间的空地上，
而双击读起来像把镜头放错了地方。
锚在领队上也让热键跟随
与肖像跟随意见一致，
后者一直骑着主单位；
若跳转和跟随锚得不同，
键一按住就会把视图
从跳转刚放到它下面的那个单位上滑开。

### 按住按钮时什么都不能平移它

只要键（或肖像）被按住，
屏幕边缘、中键拖拽、方向键
和手柄的摇杆都不移动镜头
（`cameraHeld`）：跟随每帧都把它放回去，
两者对着拉会把视图抖起来。
Ctrl+C 的锁定正相反：
没按着任何东西，
于是第一次平移就结束它。

### 跟 sim 的时钟，不跟帧的

焦点是向那个领队**缓动**、而非从它写出，
但让它不抖的不是缓动 —— 是**时钟**。

这段写在单位还直接从 sim 位置画出的时候。
既然规则每秒走 20 步（`src/game/simRate.ts`），
一个身体画在最后两步**之间**，
于是焦点跟的是**画出来的**位置
（`rts.drawnX/drawnY`）、在画出的时钟上，
绝不是 sim 自己的；规则仍是同一条。
在一个被骑乘的工人上按每秒 20 步和 60 步实测，
焦点相对它每帧滑开的中位数是 0.00 单位、
95 分位是 1.31 对 1.21。当时的情形是：

单位以整步按 60 Hz 前进、
不管显示器跑多快。
一个按帧的 `dtMs` 缓动的焦点
每帧覆盖的距离都与该帧单位走的不同，
于是单位相对屏幕中央来回滑。
恰好 60 Hz vsync 时
每帧落一步、这被藏住；
在 144 Hz 面板上
—— 或关掉 vsync
—— 帧多于步，
那就是*全部*的抖动。
在 Echo Isles 上一个被按住的英雄上实测，
帧跑赢 sim 时：

| | 英雄在屏上滑动 | 焦点对单位，每帧 |
| --- | --- | --- |
| 按帧的 `dtMs` 缓动 | 3.83 px | 3.28 单位 |
| 按 sim 的 `lastSimStep` 缓动 | 0.47 px | 0.11 单位 |

由此得出两件事，哪件都不能省：

- 帧循环在 `advanceSim` **之后**推导镜头、
  不是之前。
  瞄准队伍一帧前所站处，
  会把同样的误差直接放回来，
  误差量随该帧后来消费了多少步而变。
- 剩下的
  —— 偶尔一帧消费两步或零步
  —— 靠把缓动做成**临界阻尼弹簧**
  而非一阶滞后来吸收。
  滞后在一帧内回应一个双倍步，那是一次闪；
  弹簧有速度，于是把修正摊到接下来几帧。
  关于目标有闭式解
  （`x(t) = (d + (v + ωd)t)·e^(-ωt)`，
  ω = 1/τ），
  于是任何帧长都稳定。
  它拖在队伍后 `2·τ·speed`：
  对一个奔跑的英雄约 24 单位、
  一个地形格的五分之一。

一次**按住**的单按不跟随。
只有第二次轻点武装它，
且释放在 `keyup` **和** window 失焦上处理
—— 一次永远拿不到 keyup 的按住
（按住中 alt-tab）
否则会把镜头粘在队伍上、
却没有任何键可松开。

## 过场里焦距框住信箱条

`ShowInterface(false)` 把信箱边立起时，
真实客户端把世界投影进两条黑边**之间**
的那条带：
焦距跨那条带的高度、
主点是那条带的中点。
黑边是
`UI\FrameDef\UI\CinematicPanel.fdf`
的 `CinematicTopBorder`（Height 0.0275）
和 `CinematicBottomBorder`（0.14），
在 0.6 高的 FDF 屏幕上，
于是那条带是舞台的 72 %、
其中点在 clip 空间里
高于舞台中心 0.1875。

实测而非假定：
用真实《冰封王座》credits 的一帧
解一个针孔
（地图所陈述的七个点
—— 四座桥塔顶、营火、雪人、一支火炬），
主点放在**整个**屏幕中央时
需要 15.7° 俯仰和 36.5° 焦距，
两者都不是 `gg_cam_Camera_001` 所求。
把主点和焦距放到那条带上，
同一次求解返回脚本的镜头：
rotation 93.3 对 93.3、
俯仰 12.0° 对 AOA 349.1 的 10.9°、
焦距 26.6° 对 `fovFromWc3(61)` 的 27.1°。

`cinematicLens`（mapViewer.ts）
把它做成整个 canvas 上的一个
离轴视锥
—— 垂直焦距按 1/0.72 加宽、
`P[9]` 挪动中心
—— 而非一个更小的 GL viewport，
于是拾取、视锥裁剪和每个世界到屏幕投影
都读与画面同样的矩阵。
焦距对了之后，
同一次求解把真实焦点放在
credits 目标处地面 + ZOFFSET 上方约 110 单位，
这正是引出上面平滑后焦点高度的东西。

## 相关

- [`docs/triggers.md`](triggers.md)
  —— JASS/触发器跟踪表；
  脚本镜头是里程碑 7.24。
- [`src/render/scriptCamera.ts`](../../src/render/scriptCamera.ts)
  —— 一张地图的镜头是*架在唯一那台游戏镜头
  上的 tween*、不是第二台镜头；
  一次 tween 结束就松手
  （`ResetToGameCamera` 是一张地图回家的方式）。
