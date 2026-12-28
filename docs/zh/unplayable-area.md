# 不可游玩区域

[English](../unplayable-area.md) | 简体中文

每张 WC3 地图都比你实际玩的那张更大。
在可游玩地面四周留着一圈地形，
它被完整建模、贴图、打光，
而你永远不能走进去、在上面建造、
从上面飞过或瞄准它 —— 那道黑边。
地图作者可以用 World Editor 的 **Nothing** 工具
从地图中间再挖掉一块，
(2)BootyBay 的海岸线正是这么一大片手工形状的范例。

这是四个文件关于它的说法，
好让下一个人不必重新发现该信哪一个。
（议题 #117。）

实现：[`src/world/terrain.ts`](../../src/world/terrain.ts)
里的 `isBoundaryTile` / `boundaryCorners` /
`playableRect` / `cameraBoundsOf` / `CAMERA_MARGIN`，
[`src/sim/pathing.ts`](../../src/sim/pathing.ts)
里的 `PathingFlag.Unflyable` / `playable` /
`playableAt` / `nearestPlayable`，
[`src/data/gameplayConstants.ts`](../../src/data/gameplayConstants.ts)
的 `FOG_OF_WAR`，
[`src/render/fogOverlay.ts`](../../src/render/fogOverlay.ts)
里的 `BOUNDARY_DARK` / `boundaryTint` /
`boundaryMask`，
[`src/sim/world.ts`](../../src/sim/world.ts)
里的 `inPlayableArea` + `airPath` +
`pathTo` 的飞行分支 + `teleportUnit`，
[`src/jass/natives/camera.ts`](../../src/jass/natives/camera.ts)
里的 `SetCameraBounds` / `GetCameraMargin`，
以及 mdx SD fragment shader 里的
`applyBoundaryTint`
（[`patches/mdx-m3-viewer@5.12.0.patch`](../../patches/mdx-m3-viewer@5.12.0.patch)）。
由 `tools/tests/sim-boundary-test.cjs`（`pnpm sim:test`）核对。

## 1. 一个事实，四个文件

一个 `.w3x` 把边界说了四遍，
在由编辑器四个不同部分写出的四个文件里。
它们精确一致，
这正是其中任何一个都可被核对的原因。

| 文件 | 它怎么说 |
| --- | --- |
| `war3map.w3e` | 两个逐**格**标志：**boundary flag 1** = 水位字的 bit `0x4000`（编辑器自己的留边），**boundary flag 2** = 贴图字节的 bit `0x80`（Nothing 工具）。任一为 1 即不可游玩。 |
| `war3map.wpm` | 那些格的寻路单元带 **`0x04`**，而地图里别的东西都不带 |
| `war3map.j` | `main()` 以 `SetCameraBounds(<playable rect> ± GetCameraMargin(…))` 开头 |
| `war3map.w3i` | `cameraBounds` —— 那个和的*结果* —— 加上 `cameraBoundsComplements`，每边以格计的留边 |

**两个 w3e 标志其实是一个标志。**
mdx-m3-viewer 的解析器称它们 `mapEdge`
和 `boundary`；
`isBoundaryTile` 是它们的 OR，
而每个消费者都问它、从不问其中之一。
一张像 (2)EchoIsles 的对战地图只用
`mapEdge`；BootyBay 两个都用、大量重叠；
一张在中场画了 "Nothing" 条带的手工测试地图
对那条带只用 `boundary`。

**标志在 TILE 上，存在 tile 的左下角。**
最后一行角点和最后一列角点不锚定任何 tile，
而 BootyBay 的那些是陈旧的、且**未打标志**
—— 相信它们会把可游玩 rect 推出整整一行。
每个遍历边界的循环都跑 `ty < height - 1`。

## 2. `0x04` 是边界自己的寻路位 —— 且它意为"不可飞"

边界的 wpm 字节是 `0xce`；
悬崖的是 `0xca`。只差一位，
而那一位正是格式规范称作 *unflyable* 的。
值得直说，因为"`0xce` 是不可行走地形"
这个显然的读法恰好把它藏住了：
悬崖和边界都不可行走、不可建造、无水，
而边界比悬崖多挡住的**唯一**东西是空中单位。

在三张地图上逐单元交叉制表
（`tools/tests/sim-boundary-test.cjs` 每跑一次都复核）
`0x04` 恰好置在那些地形 tile 带 w3e 边界标志的单元上，
且不在别的任何单元上。
所以 `PathingGrid.playable()`
—— "`0x04` 是否清空？"
—— 就是"这个点是否属于地图"的整个问题，
从网格而非矩形作答，
这正是 BootyBay 那种有形状的边界能成立的原因。

只从地形**基线**读它，
绝不从建筑/树的盖印读：
一栋兵营站在一个单元上并不会挪动世界的边缘。

## 3. `GetCameraMargin` 是横向 512、上下 256

不在任何数据文件里 —— 引擎自己留着
—— 但也不是猜的。
把每张地图自己 `main()` 传给
`SetCameraBounds` 的字面量
减去其 w3i 的 `cameraBounds`，
留边就落出来，每次都是同一对：

| 地图 | `main()` 的字面量 | `war3map.w3i` cameraBounds | 留边 |
| --- | --- | --- | --- |
| (2)BootyBay | −10240, −5376, 10240, 3840 | −9728, −5120, 9728, 3584 | 512 / 256 |
| (2)EchoIsles | −7424, −5632, 7424, 5120 | −6912, −5376, 6912, 4864 | 512 / 256 |
| BoundaryTest | −3328, −3584, 3328, 3072 | −2816, −3328, 2816, 2816 | 512 / 256 |

`common.j` 把它们索引为
`CAMERA_MARGIN_LEFT, RIGHT, TOP, BOTTOM` = 0..3，
且它们是普通 `constant integer`
—— **不是**隔壁 `camerafield` 那种转换过的句柄，
于是这个 native 读 int。
把它们当 enum 句柄读会回答 −1，
静默地让每个留边为 0、
并让每张地图的镜头宽出一整个留边。

由此出来三个 rect，
且它们不可互换：

| rect | 是什么 | 谁问 |
| --- | --- | --- |
| `GetWorldBounds()` | 整张地形网格，含黑边 | 小地图图像 |
| `GetPlayableMapRect()` / `bj_mapInitialPlayableArea` | 单位可以在哪 —— 非边界 tile 的包围盒 | 脚本、`playableRect` |
| camera bounds / `bj_mapInitialCameraBounds` | 那个被镜头留边**收进来**的 —— 镜头**焦点**可以在哪 | 镜头钳制、`GetCameraBoundMinX` |

Blizzard.j 从最后一个推导中间那个
（`InitBlizzard`：
playable area = camera bounds *放宽*留边），
于是一个错的留边会挪动游戏里
**每张**地图的 `GetPlayableMapRect()`、
不只是镜头。

**小地图**在脚本挪过 camera bounds 之后
给同一个被放宽的 rect 加框
（`scriptMinimapFrame`，`world/terrain.ts`）。
一个贴着地图边缘铺开的区域，
其留边会伸出地形之外，
而它的框就在那里被裁掉：
Kobold Kingdom 的起始枢纽就是一例，
而按整张地图画出来，
它所有标记都挤在一个角上。

## 4. 那个染色是迷雾，且游戏自己这么说

`UI\MiscData.txt` 把边界的颜色放在
**`[FogOfWar]`** 段里，
与已探索和未探索地面的那些并排：

```
FoggedTerrain=170,16,16,32          BlackMaskedTerrain=255,0,0,0
BoundaryTerrain=230,0,0,0           FoggedBoundaryTerrain=170,16,16,32
BoundaryObject=255,0,0,0            FoggedBoundaryObject=255,64,64,96
```

ARGB。那一对就是整条规则：
视野**内**的不可游玩地面取
`BoundaryTerrain`，
230/255 的黑 —— 形状还在、别的都没有
—— 而迷雾下的不可游玩地面取
普通迷雾染色
（`FoggedBoundaryTerrain` 逐字节等于
`FoggedTerrain`，因为迷雾已是更强的陈述）。
所以**边界是暗度的地板、绝不是天花板**，
而 `fogOverlay.ts` 正是这么应用它：
`dark = max(dark, 230/255)`。

两个值得知道的后果：

- 这个地板加在迷雾的柔化模糊**之后**。
  与视线边缘不同，
  这不是一个想要缓动的视觉边界，
  而一次模糊会把一格宽的 "Nothing" 带
  （半径 2 下权重 1/5）化得几乎什么都不剩。
  逐格掩码反而被膨胀到角点网格上
  （`boundaryCorners`），
  于是一个边界 tile 均匀发黑、
  而衰减花在可游玩那一侧
  —— 一格的淡入地图，
  这正是那道边读起来的样子。
- 同一张逐角亮度纹理也喂给打过补丁的
  悬崖和水 shader，
  于是边界内的悬崖面和水
  随地面一起变暗、而非保持亮着。

`EnableWorldFogBoundary(false)` 关掉这个染色
—— `UI\TriggerStrings.txt` 称它
"Enable/Disable **Boundary Tinting**"
—— 而 Blizzard.j 的 `CinematicModeExBJ`
在过场期间把它与
`FogEnable`/`FogMaskEnable` 一起丢掉，
于是一次飞掠可以离开可游玩区域、
仍看得见地面。
它是纯渲染开关；
sim 的视野图从没听说它。

## 5. 边界拒绝什么

| 谁 | 怎么被挡 | 在哪 |
| --- | --- | --- |
| 地面或水上单位 | 那些单元是 `Unwalkable`；`findPath` 本就把目标吸附到最近可走单元，于是朝黑里下的指令尽量走近 | `sim/pathfind.ts` |
| 飞行单位 | 目的地被拉进地图内，且飞行本身被**绕行** —— 见 §6 | `pathTo` / `airPath`、`teleportUnit` |
| 建造者 | 那些单元也是 `Unbuildable` | `PathingGrid.buildable` |
| 点目标技能（Blink、Blizzard、Dagger of Escape…） | 以引擎自己的话直接拒绝：`Units\CommandStrings.txt` 的 [Errors] **`Outofbounds`** —— "Targeted location is outside of the map boundary." 点击不被消耗、准星保持 armed。 | `castError` / `issueCast` / `useItem` |
| 镜头 | 焦点钳制到 camera bounds | `clampTarget` |

`castError` 是点击时刻的应答，
`issueCast` 是每条路共用的门
—— 触发器的 `IssuePointOrder`、
一条过线的指令、一次自动施法
—— 与其余每条施法规则都在两处检查是同一理由。

### ……以及它**什么都没**拒绝的那一样

`SetUnitPathing(u, false)`
—— 脚本自己的"这个单位没有碰撞"
—— 连边界带其余一切一起忽略。
这不是什么偏门角落：
战役正是靠它把一具身体走出地图，
而人族战役第一章恰好这么干。
离开 Strahnbrad 的兽人商队被下令到
`gg_rct_RemoveCaravan`
`Rect(-96, 5184, 800, 5408)` 的中心，
其每个 `war3map.wpm` 单元都读 **`0xce`**
—— 黑边 ——
而地图在路过 `Slave_Collisions` 时
给每个护卫和每个被掳村民关掉寻路。
`RemoveSlaves` 随后在每个身体进入 rect 时删掉它。

当作普通地面读，这一切都不可能发生：
商队停在最后一个可走行、
enter-region 触发器永不触发，
而过场刚展示过 marched away 的兽人
在玩家拿回控制权时还站在地图里。
所以一个 ghost 搜索自己的域
（`PathDomain` 的 **`ghost`**，`sim/pathing.ts`），
其 `walkable` 对每个界内单元答 true，
且 `SimUnit.pathingOff` 是与 sim 自己的
`noCollision` 分开的标志，理由有二：
它在会清掉那个标志的普通指令下存活
（"manual control restores collision"），
且它把地形一起带上。
打开它还会**在飞行中重新规划**行走，
因为地图是在指令下达数秒后
从触发器里拨这个开关的
—— 单位正跟着的路线是按旧规则规划的、
会在地面到头处停下。
`tools/tests/sim-unit-pathing-test.cjs` 钉住三者。

## 6. 空中移动：一条直线，直到不再是

一个飞行单位的路径只有一个 waypoint
—— WC3 空中单位穿过悬崖、树、建筑与人群，
所以没什么可搜。
边界是唯一例外，
而值得精确说清它改动得有多小：
`pathTo` 问 `segmentPlayable`
这条直线是否留在地图内，
只有答案为 no 时才在**空中域**上跑 `findPath`。

`PathDomain` 的 `"air"` 不是第三种地形标志。
它是几乎每条规则的缺席
—— `walkable(cx, cy, "air")` 读
`Unflyable` 且完全不读盖印，
于是一处码头、一排树和一道悬崖
对它都是开阔地，只有黑是关的。
这意味着搜索与一个 Footman 跑的是
同一个 A*、在同一张网格上，
结果也由同一个 `smoothPath` 拉成线，
于是一架被命令穿过一条画出来带子的
Gyrocopter 会以两段长跑绕过它的端点、
而不是踩出 45° 的台阶。

普通地图上永远没什么挡路，
`segmentPlayable` 几十次单元读取就说了，
空中移动的代价与从前完全一样。

## 7. 立在里面的东西是黑色剪影

`BoundaryObject = 255,0,0,0` 和
`FoggedBoundaryObject = 255,64,64,96`
是 §4 那几行地形的对象孪生，
且它们遵循同一形状：
`BoundaryObject` 逐字节等于
`BlackMaskedObject`、
`FoggedBoundaryObject` 逐字节等于
`FoggedObject`。
两者 alpha 都是 255
—— 但文件没说这一行怎么被**应用**，
而显然的读法是错的。
当作平涂的**替换**颜色读，
它把 DotA 边界里的每棵树都变成
淡紫 (64,64,96) 的剪贴画，
而真实客户端保留每棵树的形状和明暗。
所以这一行是**调制**，按顶点色的读法
（×2，128 为中性）：
`FoggedBoundaryObject` 是模型半亮度、
并推蓝。
视野内与 remembered 都取它
—— 视野内那行是平黑，
而我们视野内的一棵树
在刚好界外那棵旁边变黑，
会沿每条边画出一条硬线
—— 而 NEVER SEEN 是
`BlackMaskedObject` 的黑。
这个应用是**我们的**，
由开发者从四个候选
（平涂、调制、60 % 混合、单色）
凭眼看挑的；那些行是游戏的。

这一处需要 mdx **SD fragment shader**，
因为一个单位或 doodad 由模型流水线绘制、
而非地形 pass。
`applyBoundaryTint` 按世界 XY 采样掩码
（于是一个在黑上方三百单位的飞行单位
像别的东西一样被压暗），
且**最后**跑、在光照和距离雾之后。
它由掩码的 B 通道**加权**、
而非在 0.5 处切开：
掩码是 LINEAR 过滤的、
边界被膨胀到角点网格上，
于是 B 在边界旁那一个可游玩格上
从 0 斜坡到 1
—— 与地面那个地板所取的同一格淡入
—— 一个跨在边缘上的模型淡出、
而不是被一条直线劈开。
加性层（filter mode 3/4）淡到黑而非淡到染色，
因为黑是它们的单位元
—— 边界内的一个光晕必须停止叠加。

这正是迷雾掩码是 **RGBA**
而非一个亮度字节的原因。
三件事实必须被区分，
折进一个通道会丢掉两件：

| 通道 | 它带什么 | 谁读 |
| --- | --- | --- |
| R | **带**边界地板的地形亮度 | 悬崖和水 shader（`.r`，未改） |
| G | **不带**它的迷雾亮度 | 模型 shader，用来在两行对象色间挑 |
| B | 边界掩码本身 | 模型 shader，用来知道染色是否适用 |

R 答不了 G 的问题：
凡边界处它都已被压平到约 0.1，
不管迷雾怎么说。
`EnableWorldFogBoundary(false)`
同时清掉 R 的地板和 B，
这正是一个开关如何把未打光的边界
*和*未被刷黑的 doodad 一起还给过场。

## 8. 边界**不是**什么

**它不阻挡视线。**
一条画出来的 "Nothing" 带两侧的两个单位
能像那条带是开阔地一样
看见、索敌并互相射击。
这曾被试过、随后按开发者的决定撤掉，
所以值得明说为什么数据也不要求它：

- 边界那几行住在 `[FogOfWar]`
  且每一行都是一个**颜色**。
  `UI\MiscData.txt` 里没有任何东西说
  能透过边界**看见**什么，
  只说那里的东西被怎么涂。
- 一个边界 tile 带普通地形高度，
  而地形高度正是 WC3 视线被阻挡的依据
  （`sim/vision.ts` 的 `block` 字段，
  悬崖与树线规则）。
  一个平的 tile 对一只眼睛不是墙。
- 近黑的染色本已是地图边缘的全部可见效果：
  一个贴着边界站的单位会点亮边界格，
  而它们反正以 `BoundaryTerrain` 的
  230/255 黑渲染。
  不需要第二个机制去解释那道边看起来如何。

所以边界挡住脚、翅膀、建造者和瞄准的法术
—— 一切属于**位置**的东西
—— 而不挡任何属于视线的东西。
若真实客户端哪天证明相反，
它想要的机制会是一个带自己掩码的
无限 `block` 高度
（边界里的一棵树被砍倒时不得清掉它）
—— 但那是该凭证据做的改动，
不是凭对称做的。
