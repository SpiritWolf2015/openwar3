# 可行走的可破坏物：桥、坡道与二层

[English](../walkable-destructibles.md) | 简体中文

动 [`src/render/walkableHeight.ts`](../../src/render/walkableHeight.ts)、
[`src/game/rts.ts`](../../src/game/rts.ts) 里的
`RtsController.groundOrDeck`，
或 `MapDestructible` 上的 `walkable` 字段之前，先读本文。

## 那一列

`Units\DestructableData.slk` 有一列 **`walkable`**，
247 个原生类型里 **106** 个为 1：
每座桥（`LT00`–`LT11` 木、`YT00`–`YT31` 岩与石、
`DTsb`–`DTs3` 恶魔之力桥、
`YSdb`/`YSdc` 废墟之城桥）、
石坡道 `LTr1`–`LTr8`、
达拉然王座，
以及地图作者用来搭二层的隐形平台。
那张表里没有别的列有哪怕半点类似的含义
—— 其余每列都是关于这东西由什么做成、
有多少生命、或它怎么死。

## 它是高度标志，不是寻路标志

一个单位能走哪儿，在读 `walkable` 之前就已经定了。
这些类型各带一个 `pathTex`
—— `PathTextures\CityBridgeLarge45.tga` 及其同类
—— 像树或门一样被盖到寻路网格上，
而正是它让桥下的水从一开始就可穿越。
`walkable` 额外加的是：**地板是甲板、不是地形**。

要紧恰恰因为桥跨过一道缺口：
它下面的地形远在低处。
Human01（The Defense of Strahnbrad）上
`(1216, -960, -114)` 处唯一那座 `LT05`
架在 **-165** 的河床上，两岸约 **+73**。
把地板读成地形，每个过桥单位都会被画到水里、
在它本该站着的木板下方
—— 在这块落地前 OpenWar3 正是这么做的。

## 高度怎么找：一条笔直向下的射线

参考实现沿世界 Z 轴向可破坏物自己的几何投一条射线，
取它遇到的最近表面。
Warsmash 的形状值得引用，因为它也定下两个边缘情形：

```java
ray.set(x, y, 4096, 0, 0, -8192);                 // QuadtreeIntersectorFindsWalkableRenderHeight
if (instance.intersectRayWithCollision(ray, out, true, true)) z = max(z, out.z);
…
final float unitZ = Math.max(getWalkableRenderHeight(unitX, unitY),
                             terrain.getGroundHeight(unitX, unitY));
```

* **同一点上有两层甲板** → 最高的赢，
  这正让一叠隐形平台成为二层而非一场争论。
* **地面始终在 max 里** → 一个从桥头走下去的单位
  在同一步里回到草地上，没有任何东西说明甲板在哪停，
  且一张没有 walkable 的地图完全不花代价。

我们做同一条射线，簿记上只有一处不同：
三角形在**地图加载时**一次性变换到世界空间，
而非每次查询都对着活实例做。
一个可破坏物不动，
所以它的甲板是固定几何；
变化的只是谁站在上面。
它们进一个粗桶网格（128 世界单位），
于是一次查询只碰 handful 个三角形、
而非模型的几百个。

**几何是直接从归档解析出来的，
不是从 viewer 的 doodad 实例上取的**
—— 因为 viewer 并不保留它。
`setupGeosets` 把每个 geoset 上传进 GL 缓冲，
运行时的 `Geoset` 持有该缓冲里的字节偏移、不是顶点。
所以 `MapViewerScene.walkableMesh` 经 VFS 用
`mdlx` 解析器读 `.mdx`，每个不同模型一次。

## `.doo` 的 `z` 是绝对的

一条 doodad 记录的第三个坐标是**世界**高度、
不是相对地形的偏移：
viewer 自己的 `Doodad` 把实例逐字移到
`doodad.location`，不在它下面加任何东西。
Strahnbrad 那座桥的 `-114` 正是让数字对得上的东西
—— 模型的甲板从两端的 **195**
升到拱顶 **274**，
于是放在 -114 时它落在 **+81** 的岸上
（那里地面 +73），并在水上抬到 **+160**。

`tools/tests/render-walkable-height-test.cjs`
拿真实安装断言的正是这四个数字，
因为变换一错它们就会错：
忘了记录的 z、或把模型转反，
其中一个就会挪动几百单位。

## 应用在哪

`RtsController.groundOrDeck(x, y)` 是唯一答案，
站在地板上的一切都问它：
被画的身体（逐帧单位 sync 里的 `this.loc[2]`）、
`standZ`（并经它：选中圈、闪光圈、
框选所用的屏幕投影）、
移动指令箭头、
选中地面物品的圈和集结点旗。

**还有点击射线。** `RtsController.groundHit`
让射线从镜头对着 `groundOrDeck` 行进、
而非对着地形 —— 甲板是玩家正看着的，
所以它必须是玩家正点着的。
只对着地形行进，射线会直穿木板、
落在它们之后相当远的水里：
Strahnbrad 桥上对桥跨中点的一次右键
出来偏了 **381 世界单位**，
靠近远端时最多 **600**。
那同时是"桥不好使"的两半
—— 点击不落在你点的地方，
以及随后过桥从不发生，
因为它确实落到的目的地是河里一个没有单位能站的点。
把甲板放进这次行进后，
同样三次点击落在瞄准点 0–2 单位内。

仍会偏的点击只有**拱**遮住的那些：
桥是一条曲线，从浅的镜头角度
拱顶确实挡住它后面的远坡。
参考实现也是如此
—— 你点不到一段你看不见的桥。

**画在甲板上的圈画成平的。**
一个选中圈是 ubersplat，
而 ubersplat 逐角贴合地形
（`render/uberSplatOverlay.ts`），
在桥上这就把它放到所属单位下方
几百单位的河里。
`RingInfo.deck` 在单位站在甲板上时带上甲板高度，
`SplatOptions.floor` 随后在那个高度发出
一个四边形、而非细分地面。
甲板上没有地形角可跟随，
且甲板平得不需要细分。

两样东西刻意**不**问它：

* **建筑的座位**，它采样 footprint 所跨的最高地形
  （议题 #15）—— 游戏里没有东西把结构建在桥上；
* **寻路网格**，它从不问模型任何事。
  这与 `collisionSize` 对模型的 `COLLISIONSHAPE` 节点
  是同一种分工（见
  [`selection.md`](../selection.md)）：
  一套是 2D、关于你能去哪，
  另一套是 3D、关于你被画在哪。

## 桥不是高地 —— 迷雾 pass 也得这么说

sim 里没有任何东西把甲板当作高地。
`VisionSet.initBlockers` 装的是
**cliff-level** 采样器（`makeCliffLevelSampler`），
从不是 `groundOrDeck`，
于是视线从不过问某点上头有没有桥。
横跨 Strahnbrad 那段实测：
从岸到岸 cliff level **0**，
而甲板立在 **+161**。
桥边的单位能看见桥上，且一直都能。

**它也不是低地，那是缺掉的另一半。**
Strahnbrad 的河与岸齐平，
于是地形自己的 cliff level 恰好从头到尾都对。
多数河不是：Prologue02 的
`(5440, -4224)` 处 `LT05`
连接 cliff 层 **5** 的两岸、
跨过被切到层 **4** 的水，
单读地形，一个过桥单位离开岸的那一刻就掉了一层
—— 对它正走去的岸瞎了（你看不上悬崖），
且够不到站在上面的近战单位
（`SimWorld.meleeApart`）。
所以被装进去的字段是
`WalkableSurfaces.levelAt`：
地形的 cliff level，在甲板是地板处
**抬到**那甲板所**落**的地面层级
（甲板距地形 40 单位以内各点中最常见的层；
一个什么都没碰到的平台整体高出其下方好几层）。
甲板与它所连接的东西齐平
—— 从不高出、也从不低于。
改后实测：跨那段从岸到岸 640，
两侧水里 512。

它仍*看起来*像高地，原因在渲染器的一行。
`fogWidgets` 用 `bestStateAt(origin, radius)`
给每个 prop 打光，
而 `radius` 只对**树**非零
（`treeFogRadius`，议题 #43
—— "用 footprint 里最亮的格给 prop 打光，
而不是 origin 所在的那一格"）。
树只有一个格宽，所以那就是全部。
**桥不是**：`LT05` 首尾一千多世界单位，
而它的 origin 坐在跨中、伸在河上
—— 两岸玩家最后看见、最先失去的那一格。
于是整段随水里那一格的状态
在 explored 灰（×0.5）与全亮之间翻转：
走到桥边它变暗、踏上它又亮起，
读起来恰像一个站上去才看得见的甲板。

`MapViewerScene.propFogRadius` 是树的那个修复
扩展到每个 prop：
doodad 自身**寻路纹理**的半跨度，
那是数据对一个 doodad 有多大所做的唯一陈述。
`CityBridgeLarge45.tga` 是 32×32 格，
于是桥体从 origin 伸到 **512**；
树的 `4x4Default.tga` 给 **64**，
所以关于树什么都没动。
树保留 `treeFogRadius`
（它兼作视线阻挡者），
prop 表是它之下的兜底。

它并不让一切变亮：
一个整个身体是 remembered-but-unseen 的 prop
仍以 ×0.5 绘制。
`tools/tests/render-walkable-height-test.cjs`
钉住两半 —— 桥纹理自己的跨度，
以及 `bestStateAt` 以该半径
把一个暗格变成亮 prop、
而全暗的身体保持暗。

## 一座**看起来**太高的桥，是镜头的事、不是桥的事

credits 地图的桥（Reign of Chaos 的
`LT05`/`LT06`，The Frozen Throne 的
`YT41`/`YT42`）曾被报为
高出它们所连接的岸太多。
它们并没有，而这是对照真实 1.30.4 客户端
定下来的、不是争出来的。
它们每一个都带 `.doo` 标志 `0x4`
（编辑器的固定 Z，由桥以及少数手工摆放的
火炬、岩石和水景 prop 携带），
所以它的 `z` 要按字面理解
—— 而 viewer 本来就是这么用的。

尺子：真实 TFT credits 的一帧
（Wine、1600×900、"Game Design" 卡片），
七个地图陈述了世界位置的点
—— `YT41` 四座大塔的尖顶
（模型的 `CityBridgeLarge45` 顶到 447，
于是 162 + 447 = **609**）、
营火、雪人和近处火炬，
后三个站在地形上
—— 以及一个为全部六个参数解出的针孔镜头。
以桥在记录自身 z 处拟合到
**5.0 px RMS**。
把四个塔点移 −50 / −100 / +50，
最佳拟合退化到 7.6 / 17.1 / 12.3 px。
真实游戏里的桥就在我们这里，误差远在 50 单位内。

不同的是看它的方式。
同一次求解，把主点放在信箱边之间
那块区域的中央、镜头跨该区域高度，
几乎精确返回 credits 脚本自己的镜头
—— 旋转 **93.3**（脚本写 93.3）、
12.0° 俯仰（AOA 349.1 = 10.9°）
和 26.6° 镜头（`fovFromWc3(61)` = 27.1°）：
**在过场里真实客户端是投影进信箱区的，
不是整个屏幕。**
它的焦点也比我们的高约 120–150
（约 480 对我们的地面 + ZOFFSET = 355）。
我们把镜头对整个舞台居中，
于是过场里的视图比客户端的更平、更近，
而从那么低看一座桥会露出甲板下的桥墩
—— 读起来就是"太高"。

## WC3 不做什么

你不能从桥**底下**走。
引擎把甲板当作地面、并拒绝低于零的飞行高度，
这正是 World Editor 每个"两层"教程
其实都是寻路阻挡者加隐形平台的配方、
而非第二层寻路层的原因。
这里没有任何东西试图比那更聪明。

## 会动的甲板：Volcano 的锥体

`Volc`，Firelord 的 Volcano 所立的可破坏物
（`[ANvc] UnitID1`），也是 `walkable`，
而它的甲板会**升起**：
Volcano.mdx 的锥体挂在一根骨头（`Tube01`）上，
它沿 Birth 动画爬升 223、
在 Death 里落到地下。
`WalkableSurfaces.addMoving` 对静止网格投射，
再加上该骨头此刻的高度，
从模型自己的动画读出（`liftAt`），
于是站在那儿的任何东西 —— 建筑也算
—— 被一起带上去、再放下来。
它是个坡、从来不是高地：
视野所读的字段 `levelAt` 完全不问会动的甲板。

一个在上升中**被切断**的锥体从它已到的高度沉下去。
Death clip 开场在一个已经立着的锥体上（`Tube01` 在 78），
于是从它第一帧播起，一个还在地下的锥体
会从地里弹出来、再落下去。
`fadeOutFx` 从抬升相符处接进那段 clip（`frameAtLift`）。
Test of Balance 在每座 Volcano 上显出它：
英雄自己的和一个隐藏 helper 的在同一刻、同一处开场，
而英雄那个在十分之一秒后被停掉。
从那里接进 clip 是我们的选择；
真实客户端对一个这么早被切断的锥体画什么，没有核过。

## 一个**脚本**挪动的甲板：Brown Elevator 的升降台

甲板会动的另一种方式，是地图自己的脚本在它身上播一段 clip。
`DTrx`（`ElevatorPuzzle.mdx` 的 "elevator"）是 `walkable`，
而 Brown Elevator 把整个场地用 256 个静止的它铺出来，
再用 `SetDestructableAnimation` 操作：
"death third" 把一格抬到顶并保持在那儿，
"birth" 把它放回竖井底下。
模型唯一那根骨头（`goodWall01`）沿 Bezier 键爬升
—— Stand 里 0、Stand Second 里 128、Stand Third 里 255.9 ——
而每个 geoset 都骑着它，
于是甲板就是静止的网格加上**脚本最后设的那段 clip** 里
那根骨头的高度、在它设下的时刻
（`MapDestructible.clip`、`deckLift`，按格自己的 1.1 缩放）。
时间是 **SIM** 的时钟、绝不是被画实例的帧：
`GetLocationZ` 读甲板，
于是每个 peer 和一份 replay 都必须对它一致。
改成从静止网格读，一格被抬起的甲板留在 23 单位高，
而那格被画在约 305 高，
每个英雄都**站进**升降台里、只露出一条血条。
一份存档把那段 clip 连同时间一起写下（`SavedScene.destClips`）。

站在地板上的不只是单位。
一个脚本的点特效（`AddSpecialEffect`）、
一个 buff 或法术的地画、
一件掉落的物品、一具尸体和一个浮动文字标签
也都问 `floorAt`：地图把它们放在一个点上、从不设 Z，
而在一个抬起的升降台上，它们脚下的地形就是竖井底
—— 它的死亡气团、尘云和爆炸被画在战斗下方约 280 单位。
镜头的焦点、一栋建筑的座位和一座金矿仍只问地形。
