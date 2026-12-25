# 不死族经济

[English](../undead.md) | 简体中文

暗夜精灵与另外三个种族玩的是不同的经济游戏
（[`night-elf.md`](../night-elf.md)）。
**不死族**玩的又是一种不同的游戏，
而两者不是同一种差别：
暗夜精灵的关乎*工人在哪*
（树里、矿里），
而不死族的关乎*工人不在哪*。
一个 Acolyte 从不把一趟货搬到任何地方、
从不留下来把一栋建筑建完、
也从不站在它金子被挖出的地方。
其中几乎没有调参值
—— 每一块都是一条规则、
而每条规则都由一列陈述。

这就是那份清单，
好让下一个人不必重新发现哪一列说什么。

实现：[`src/sim/world.ts`](../../src/sim/world.ts)
里的 `tickBlight` / `blightPaintOf` / `reassertBlight` /
`footprintBlighted` / `mineCrewOf` / `hauntedMine` /
`ringStation` / `mineRingStations` / `freeRingSlot` /
`tickRingHarvest` / `tickMineCrews` / `hauntTarget` /
`hauntMine` / `issueGoldWork` / `stepOffFootprint` /
`unsummonBuilding` / `summonsBuildings`，
网格本身在 [`src/sim/blight.ts`](../../src/sim/blight.ts)，
`Auns` 和 `Aweb` 的 handler 在
[`src/sim/spells.ts`](../../src/sim/spells.ts)，
Acolyte 的 profile 在
[`src/data/races.ts`](../../src/data/races.ts)，
`requirePlace` 在
[`src/data/units.ts`](../../src/data/units.ts)，
`syncBlight` / `groundSuitsBuilding` /
`snapPlacement` / `collectMineCircles` /
`playSummonGesture` 和 `tickPendingBuild`
的 haunt 分支在
[`src/render/mapViewer.ts`](../../src/render/mapViewer.ts)，
`SetBlight*` native 在
[`src/jass/natives/melee.ts`](../../src/jass/natives/melee.ts)，
以及 `standWorkGold` / `playWorkAnimOnce` 在
[`src/render/unitAnims.ts`](../../src/render/unitAnims.ts)
和 [`src/game/rts.ts`](../../src/game/rts.ts)。
由 `tools/tests/sim-undead-test.cjs`
和 `tools/tests/sim-regen-test.cjs`（`pnpm sim:test`）核对。

## 1. 荒芜是**地形**，且游戏里每栋建筑都对它有意见

值得先写下的发现：
荒芜不是一个不死族特性再焊一个反特性。
它是**一个带布尔值的机制**，
而 `Units\UnitAbilities.slk`
把它的一块交给游戏里每个结构。

| 技能 | `Area1` | `DataA` "Expansion Amount" | `Dur1` | `DataB` "Creates Blight" | 由谁带着 |
| --- | --- | --- | --- | --- | --- |
| `Abgs` Blight Growth (Small) | 768 | 64 | 0.08 | **1** | Ziggurat、Crypt、Altar、Tomb、Slaughterhouse、Boneyard、Sacrificial Pit、Temple、Haunted Gold Mine… |
| `Abgl` Blight Growth (Large) | 960 | 64 | 0.08 | **1** | Necropolis 链 |
| `Abds` Blight Dispel (Small) | 768 | 64 | 0.08 | **0** | 约 50 栋 Human / Orc / Night Elf / 中立建筑 |
| `Abdl` Blight Dispel (Large) | 960 | 64 | 0.08 | **0** | 那些种族各自的主厅 |

于是一名人族玩家在一个死掉的不死族基地上扩张、
仅靠在那儿完工一座 Farm
就把腐坏擦掉，
而**没有代码需要说明这点**。
按 **ABILITY ID** 而非 base `code` 匹配
—— 四者共用 `Abli`。

`DataA` 和 `Dur1` 是那个圆盘不*出现*而**生长**的原因：
每十二分之一秒 64 世界单位，
于是一个 768 的晕开用 0.96s、
一个 960 的用 1.2s。
那正是玩家看着从一座新 Ziggurat 铺开的紫色洗色。

**而画上去的就一直画着。**
荒芜是地面、不是光环：
把 Ziggurat 拆掉把腐坏精确留在原处。
经典手册的措辞对这点很精确
—— 荒芜 "can be dispelled by your enemies
**once the building that generated it
has been destroyed or unsummoned**"
（[basics](https://classic.battle.net/war3/undead/basics.shtml)）
—— 于是源立着时没有东西可驱散，
且一栋**活的**不死族建筑在一次驱散擦掉它之后
把自己的圆盘径直拿回来
（`reassertBlight`，由驱散事件驱动、而非轮询。

**这张格网是地形自己的。**
`BlightGrid` 是 `war3map.w3e` 每 **CORNER** 一个标志、
相距 128 单位、
共用地图的 `centerOffset`
—— 与 mdx-m3-viewer 的地面 shader
把 `corner.blight` 混合上去的是同一张格网。
更粗或更细都得重采样去画、
接缝就会露出来。
sim 从不见 w3e
（交给它的是一张 `PathingGrid`）
且不必见：
寻路图恰是 tile 网格的 4×，
于是 `corners = pathingCells / 4 + 1`
是一个恒等式、不是估计。

**渲染它是一次重贴图、不是一张贴花。**
tileset 附带自己的
`TerrainArt\Blight\<Tileset>_Blight.blp`，
viewer 本就加载它、
本就尊重一个 `corner.blight` 标志；
它过去没办法做的是在加载后改一个。
补丁加了 `setBlight` / `flushBlight`
（重新推导一格的四贴图槽、
只 `bufferSubData` 那些字节），
而 `syncBlight` 是唯一调用方。
因为荒芜进入该格正常的贴图栈，
它像任意两种贴图那样
混进邻近的草里、
而非止于一个硬圆。

**且它被**加雾**。**
荒芜是地面，
于是一个玩家对它所知的是 **TERRAIN MEMORY**
—— 上次有眼睛在那个角上时它所处的状态
—— 从不是实时馈送。
`syncBlight` 无条件推 sim 的网格，
结果是一个不死族对手的扩张
在 Necropolis 完工那一刻自我宣告：
一个紫色圆盘在没人侦察过的地面上铺开、
又在一人族拆掉建筑的瞬间缩回去。
一个本地玩家**当前**看不见的角的改动
如今被停放（`blightPending`）
并在其视野回来后的那次 pass 上应用；
`blightShown` 是地形实际穿着的，
于是一个在视野外改了两次的角
下次被看时是一次推、
而改回去的那个是零次。
停放清单按迷雾自己的 10 Hz 节奏重查、
而非每帧。

**它也在**小地图**上**（议题 #212），
且在那儿是一**层**、而非画面的一部分。
小地图的地形是 `war3mapMap.blp`、
由 World Editor 画一次，
于是它无法展示一局中对局里腐烂的地面
—— 而真实客户端把荒芜画在它**上面**：
一个换上自己小地图图像的地图作者
仍发现每块荒芜被画在顶上，
不管他们对图像或荒芜贴图做了什么
（[hiveworkshop 318604](https://www.hiveworkshop.com/threads/minimap-question.318604/)）。
`GameHud.paintBlight` 每 **TILE** 画一个像素
（alpha = 它四角中有多少荒芜），
让浏览器的双线性拉伸把边缘羽化，
在画面与迷雾纱之间、
由 Alt-T 随画面一起隐藏。
它的来源是**地形**的角标志
（`MapViewerScene.minimapBlight`）、
不是 sim 的网格
—— 于是它免费被加雾、
恰在它出现在地面上时出现在小地图上、
且含一张地图自己预置的荒芜。
它的颜色是地面所穿的那张
`TerrainArt\Blight\<name>_Blight.blp`
的均值（Lordaeron Summer 在页面实测 56,51,38）。
`UI\MiscData.txt` [FogOfWar]
`FogColorBlightMask=0,63,63,64`
显然是小地图自己的荒芜条目，
但没有东西说一个零 alpha 的掩码
怎么与画面合成，
而试过的每种读法
（add、OR、modulate）
在每个 tileset 上都给出同样的中性灰；
它等一次对真实客户端的实测。

> **路上修好的上游 bug：**
> `this.blightTextureIndex = this.tilesetTextures.length`
> 读的是*上一张*地图的贴图列表
> （当前那张还在局部里构建），
> 于是下标指向地面 tileset 0、
> 荒芜本会画成泥土。

两个开放项，记录而非猜测：

* `Units\MiscData.txt` 带
  `BuildingUnblightRadius=350`、
  注释 "Radius of building blight dispel"。
  它与 `Abds`/`Abdl` 自己的 768/960 不一致，
  且没有东西说它属于哪个事件。
  逐建筑行是更具体的数据、
  也是带着机制的那一个，
  于是实现的是它。
* 未建模：荒芜给附近**树**的病态重涂色
  （每 tileset 一张独立的
  `*TreeBlight.blp`，
  它活得比荒芜本身久），
  以及真实客户端撒在它上面的
  `Environment\BlightDoodad` 道具。

## 2. `requirePlace` = "blighted" 是整条摆放规则

`UnitBalance.slk` 有一列叫
**`requirePlace`**
（"Pathing - Placement Requires"），
而在整张原生表里它恰好取一个值：
`blighted`，在恰好**十一**座不死族结构上
——

    uaod  Altar of Darkness      usap  Sacrificial Pit      uzig  Ziggurat
    ubon  Boneyard               usep  Crypt                uzg1  Spirit Tower
    ugrv  Graveyard              uslh  Slaughterhouse       uzg2  Nerubian Tower
    utod  Temple of the Damned   utom  Tomb of Relics

**不**在那份清单里的才是要点：
**Necropolis 链**和 **Haunted Gold Mine**。
这恰是手册的
"only the Necropolis and a Haunted Gold Mine
can be placed on normal land"。
那一列**就是**规则，
于是不需要任何地方有一份 id 清单，
且一张自定义地图自己绑定荒芜的建筑免费生效。

它问的是 footprint 覆盖的每个 **BUILD SQUARE**、
而非其中心：
一座 12×12 的 Temple of the Damned
横跨 384 单位、
而它一半悬在腐坏边缘外
恰是真实客户端拒绝的摆放。
那个方格（64 单位 —— WC3 自己的摆放网格）
也是绿/红 ghost 画出的分辨率，
于是玩家看见被拒的与被拒的是同样的方格。

拒绝有自己的句子和自己的声音，
而不死族是唯一有第二个的种族：
`[Errors] Offblight` =
**"Must summon structures upon Blight."**，
经 `UISounds.slk` 的 `OffBlightUndead`
→ `AcolytePlacedOffBlight1.wav` 说出，
与四族共用的 `CantPlace*`（"Unable to build there."）不同。

旁边两列说地面**不可以**是什么、以及水得多近：
`UnitBalance.preventPlace`（"Placement Prevented By"）
和 `UnitData.requireWaterRadius`。
每栋普通建筑禁止 `unbuildable`；
五个船坞禁止 `unwalkable` 且要 384 内有水，
于是它们落在浅滩（wpm `0x08`：可涉水、不可建造）
或岸上，绝不在深水、也绝不内陆
（[Errors] `Notonshoreline`）。
`PathingGrid.placeable` / `waterWithin`、
`tools/tests/sim-placement-test.cjs`。

## 3. 一个 Acolyte 召唤完就走开

> "Acolytes do not need to maintain buildings under construction.
> Buildings will continue construction on their own (like Protoss)
> so start a building summoning then move the Acolyte
> to another task."
> —— [basics](https://classic.battle.net/war3/undead/basics.shtml)

于是一个到达工地的 Acolyte
把结构交给它自己的时钟
（`BuildingState.selfBuilds`）、
并就地被释放。
那个标志本就为 Entangled Gold Mine 存在，
后者从另一头到达它
—— 没**人能**被放到那一个上，
而不死族是一栋建筑**有**工人随后放它走。

后果正是玩家据以规划的：
一个 Acolyte 在一个 Peasant 建一栋的时间里
放下 Ziggurat、Crypt 和 Altar，
且**没有东西能靠杀它的工人打断一栋不死族建筑。
这也是不死族没有人族 speed-build 等价物的原因：
那儿没人可以堆上去。

按种族的建造风格如今读作：

| 种族 | 怎么 | 谁能帮 |
|---|---|--- |
| 人族 | 从外面、敲打 | 任意数量 —— *speed build*，加价 |
| 兽族 / 暗夜 | 从壳**里面** | 一个，且被藏起来 |
| **不死族** | **召唤、随后离开** | **没人，且不需要人** |

"随后离开"有两件事必须字面地意味着，
且两者都曾缺失：

* **它从自己升起的东西底下走出来。**
  Acolyte 走到**工地**
  —— 它行走时没有 footprint 要绕开
  —— 而盖印在结构升起的那一刻落下，
  于是召唤者被留在自己的地基里、
  站在没有东西能走开的格上。
  这件事的每个后果都读起来像不同的 bug：
  它在模型中央跪着、
  一条瞄向新建筑的修理指令从中心起，
  且 Acolyte 根本出不去。
  `stepOffFootprint` 是 Peasant 一直做的那一步、
  也是 `emergeBuilder` 为一个从里面回来的 peon 做的。
  不死族分支干脆在到达它之前就返回了。

* **召唤手势在升起时播**一次**。**
  每个别的工人**留着**，
  于是它的工作动画可由普通挑选器
  从 `constructing` 驱动；
  到挑选器下次被问起一个 Acolyte 时
  已经没有活可读了。
  于是跪姿在它发生处发火
  （`playSummonGesture` → `playWorkAnimOnce`）
  并按动画定尺寸
  —— Acolyte 站在那儿期间保持、
  玩家把它走开的那一刻丢掉。

### 一次召唤**看起来**是第二个模型

每座不死族结构的 "Birth" 长 60 s、
并在其前六分之五**藏起**建筑
（Ziggurat：每个 geoset 的 `KGAO`
到 60000 的 49667 才为 1；
Altar of Darkness：它唯一可见 geoset
的材质 alpha 到 53333 才非 0）。
玩家转而看的是一个 **ATTACHMENT**：
Birth 动画显示一个 `BirthLink` 节点、
点名 `SharedModels\UBirth.mdl`
—— 绿色符文、
绕它升起的骨爪、
符文光束和缎带，
盖在 UBirth 自己 60 s 的 "Birth" 上。
建筑被擦到建造**进度**
（`repinConstructionFrames`），
于是附着动画也得被擦：
viewer 补丁的
`AttachmentInstance.ow3Sync`
在附着模型有一个与父动画**同名**的动画时
把它奴役到父的帧上、
按比例映射进它自己的区间。
留在自己的时钟上
它从上次被显示起按固定速率跑、
建筑离屏时**暂停**
（一个附着实例只经它的父推进）、
忽略不是 60 s 的建造时间和一次停下的建造
—— 于是在视野外召唤的任何东西
回来时以 30 % 或 70 % alike 都是一个光秃符文。

## 4. Haunted Gold Mine：一队人、一个时钟、没有往返

`Abgm` "Blighted Gold mine"
在四列里带着整个安排：

| 列 | 值 | 含义 |
|---|---|---|
| `DataA1` | 10 | Gold per Interval |
| `DataB1` | 1 | Interval Duration（秒） |
| `DataC1` | 5 | Max Number of Miners |
| `DataD1` | **200** | Radius of Mining Ring |

满员每秒十金是**每个 Acolyte 每秒两金**
—— 恰是一个 Peasant 每趟 10 的往返，
且是这一种族并不单纯更富的原因。
`Aegm`，Entangled Gold Mine 的行，
在同样两列说同样两个数，
于是一个读者服务两者
（`mineCrewOf`），
唯一差别是那队人站在哪（docs/night-elf.md）。
少人是按同样的 10 金波次付、更慢
—— 时钟按那人占 `DataC` 的份额跑
（一个 Acolyte：每五秒 10），
而非每秒一份更小的报酬
（docs/night-elf.md）。

而*那*就是整笔交易。
一个 Wisp 是**安全且卡住**
—— 它是一栋 800 HP 建筑里的货物。
一个 Acolyte 是**暴露且自由**
—— 它在 200 单位的开阔处跪着、
任何东西都够得到，
且可以被拉去召唤什么、
而不丢它在队列里的位置，
因为没有队列。

> "Up to five Acolytes may gather around the Haunted Gold Mine
> and begin adding gold to your reserves,
> without having to carry it back to the Necropolis."

**工人自己那一行也说 200。**
`Aaha` "Acolyte Harvest" 是游戏里最空的采集行
—— 无每间隔木材、无容量、
无每趟金、无对树的伤害
—— 而它唯一的数是 `Rng1` = **200**，
即从工人一侧看见的环半径。
对比 `Ahar`/`Ahrl` 的 116
（一臂长：够到矿坑或树干的触及）
和 `Awha` 的 900
（一个 wisp 找树看多远）。
两行、一个距离、一套机制。
`WorkerProfile.minesInRing`
是点名它的标志，
且它与 Wisp 的 `deliversInPlace`
是同一种*陈述*：
这个工人的采集能力**不**搬什么。

**它的模型也同意。**
`Acolyte.mdx` 恰好创作了八个动画
——

    Stand · Stand 2 · Walk · Attack · **Stand Work Gold** · Death · Decay Flesh · Decay Bone

—— 哪儿都没有 "Stand Gold"、
也没有 "Walk Gold"，
因为一个 Acolyte 从不带金、
也从未画过带金的姿态。
取而代之的是一个在矿边跪着、原地干活的动画。
它是游戏里唯一带它的单位
（`AnimSet.standWorkGold`）。

几何逼出的三条实用规则：

* **环沿自己的射线被往外推**，
  当一个站点会落在实心地面里时。
  `Abgm` 的 200 从矿中心量、
  而一座金矿是 16×16 格建筑。
  *径向*推让环保住形状、
  槽位保持彼此不同；
  一次最近空格搜索
  会把两个邻居塌到同一门槛上。
* **一个槽在**到达**时认领、
  且最近的空槽赢。**
  Acolyte 从一侧成团到达
  —— melee 开局字面地把三个一起生成
  —— 而按下标顺序发槽
  会把其中一些送到建筑远侧、
  穿过已经坐下那两个。
  它们卡住、环永不填满。
* **一个 Acolyte 根本不能采**裸**矿。**
  矿被 haunt 之前没有环：
  `[Errors] Blightminefirst` =
  "Must haunt gold mine first."
  是一个 Wisp 没有 pick 的镜像。

**且环被**画出来**。**
WC3 在五个站点每一处
在地面画一个符文圆
—— `Abilities\Spells\Undead\UndeadMine\UndeadMineCircle.mdx`
—— 正是这让一座五个里被占三个的矿一眼可读。
该模型恰好创作 **Birth · Stand · Death**、别无其他，
而那就是美术所陈述的整个生命周期：
标记随 haunt 完工绽放、
建筑立着期间保持、
记录走时播它们的 Death
—— 采空，或被敌人拆掉、
留回它本是的裸岩。
它们骑 buff 美术所用的 persistent-FX 池
（`collectMineCircles`），
于是三幕免费到来。

标记存在落出两件事，
且没有一件是表面文章：

* **那些站点是**一个**答案、
  而非两个必须一致的。**
  `mineRingStations`
  是渲染器据以放标记的、
  也是 `tickRingHarvest` 把 Acolyte 走过去的，
  于是一张把环加宽、
  或坐进第六个 Acolyte 的地图
  无需第二次读 `Abgm`
  就得到相符的圆。
* **一个 Acolyte **踩上**它的标记、
  而非绕过去走到它。**
  接近是一段、不是两段：
  它走到**环**（对着它正前往的标记量，
  因为站点被推离建筑 16×16 格 footprint，
  而"在 `Abgm` 的 200 内距中心"
  是谁都不能站的地面），
  到达时取最近的空标记、
  并被放到它上。
  第二段瞄向站点的行走
  径直穿过建筑，
  于是寻路器带它绕矿远路、
  路过已经跪着的人
  —— 而行走碰巧停在哪儿、就留在哪儿，
  一队人读起来像五个 Acolyte
  站在五个圆*旁边*。
  站点按构造可走
  （`ringStation` 沿自己射线往外推直到它是），
  且这发生一次。
* **标记被**转**得朝向矿。**
  圆不是径向对称的：
  它是一个断环、
  开口那侧 —— 符文所挂的直条
  —— 是 Acolyte 跪的那一侧。
  不旋转，
  五个全指同一方向、
  其中四个读起来像地上的垃圾。
  模型以它的条沿 **−X** 创作，
  于是把条**送进**矿的朝向
  是**背离**它的那个
  —— 与通常"模型朝 +X"差半圈，
  对真实客户端实测、
  而非假定。

**环不是货舱，
且集结点路径得知道这点。**
瞄向一座上面有建筑的矿的 "Go and mine"
（`issueGoldWork`
—— 在岩石上右键、
以及插在它上的集结旗）
过去无论建筑是什么
都以 `issueGarrison` 作答。
那对 ENTANGLED 矿是对的
（它的人爬进里面），
对 HAUNTED 的错
（它没有可进的舱）：
指令被拒、
Acolyte 落到一次普通移动、
站在岩石旁什么都不做。
`garrisonCap` 就是那个问题，
以 `mineCrewOf` 读两行的同样说法问
—— 一个舱，还是一个环。

**一座仍在被召唤的矿已经是一份活。**
一个被派往仍在升起的
Haunted Gold Mine 的 Acolyte
—— 在建筑上右键、
一座集结点在它上的 Necropolis
—— 保留它的采集指令、
走到环并在那儿等，
并在建筑立起的第一个 tick 取它的标记
（`hauntedMine(id, true)` → `tickRingHarvest`）。
它等时不占标记、
也不是闲置：指令是 `harvest`。
那与 wisps 在 Entangled Gold Mine 门口
保持的是同一次等（docs/night-elf.md）。
一个被留在矿边、
既没有立着也没有升起的 Haunted Gold Mine
—— 建筑被拆、取消或 unsummon
—— 停下，
因为一路走进矿坑会是一个 Peasant 的活。
取消一个升起的把矿交回
（`cancelBuilding` → `releaseEntangled`）。
那个修复之前
矿被一栋已不存在的建筑占着。

**它下面的岩石不是点击目标。**
建筑立在 `SimMine` **之上**、
而非取代它，
于是矿宽大的地面 pick
过去坐在底下、
赢走每一次错过建筑平基底 slab 的点击。
`RtsController.minePickAt`
把那个点送到**建筑**
（选中、悬停、右键），
那正是原版里对矿 `RemoveUnit` 使之成立的东西。
建筑的悬停板带矿自己的 `Gold: N` 行
（`coverGold`）。
集结点旗和 Gather 光标仍解析到矿，
因为矿才是它们干活的东西。

**摆放吸附到矿。**
一栋带 `Abgm` 的建筑
恰在一座空闲金矿处有效、
别处都无效，
于是 ghost 从矿跳到矿、
而非在地面上滑
—— 且普通 footprint 测试被绕过，
因为矿自己的格被盖成不可建、
而那正是建筑所属的一处工地。

**melee 开局已经把这一切都要求了。**
`Blizzard.j` 的
`MeleeStartingUnitsUndead`
跑 `BlightGoldMineForPlayerBJ`
（即对矿 `RemoveUnit`
+ 在原处 `CreateBlightedGoldmine`），
随后
`SetBlightLoc(whichPlayer, nearMineLoc, 768, true)`
—— 矿周围一块腐坏，
正是站在那儿那三个 Acolyte
据以回血的东西。
两者过去都是 no-op；
作为 no-op，
这一种族从荒芜之外、
挨着一座它用不了的矿开始它的游戏。

`CreateBlightedGoldmine`
升起一座真的 `ugol`、
却刻意交回**矿**的句柄：
我们的矿不是一个单位
（见 `MINE_ID_BASE`），
金子活在矿记录上、
建筑只是立在它之上
—— 而 Blizzard.j 拿返回值做的两件事
（`SetResourceAmount`、`GetUnitLoc`）
都是关于矿的问题。

## 5. Unsummon：拿回一半

`Auns` —— DataA "Salvage Cost Ratio" **0.5**、
DataB "Accumulation Step" **50**。

> "Converts buildings back into resources,
> recovering 50% of construction costs.
> Acolytes automatically Unsummon Haunted Gold mines
> after they are empty."
> —— [Acolyte](https://classic.battle.net/war3/undead/units/acolyte.shtml)

它是召唤的镜像，
也是为什么不死族玩家能*重塑*一个基地、
而非与之共存：
一座放错地方的 Ziggurat
拿回一半金子、不是全损。
建筑以一栋被**取消**的离开
—— 无死亡、无尸体、无击杀归属，
且渲染器在那个点播该种族自己的取消爆炸
—— 这不是近似：
一次 unsummon 是一栋建筑被其所有者**取消制造**，
那恰是一次 cancel 所建模的。

开放：该行不带**时长**
（`Dur1` 和 `Cast1` 都是 0），
于是这里建筑立刻走、
而非像真实客户端展示的那样几秒里塌下去。
50 那个 step 量的是什么无记载
—— 退款涓流进来的粒度是显然的读法，
而一次涓流需要那行不给的时长
—— 于是它被用作报酬的取整。

## 6. Acolyte 有**一个**工作姿态，而 Ghoul 没有锤子

两张卡与动画的事实属于这里，
因为两者都从同样那些行直接读出。

**一个姿态、三份活。**
`Acolyte.mdx` 根本没创作 "Stand Work"
—— 它唯一的工作动画是
**"Stand Work Gold"**，
而 WC3 为 Acolyte 用手做的三件事
都播同一个跪姿：
采 Haunted Gold Mine、
修理（`Arst` Restoration）、
以及它放下的建筑上的召唤手势。
于是 `AnimSet.build`
按 `standWork` → **`standWorkGold`**
→ 攻击挥击的顺序回落；
没有中间那一档，
一个 Acolyte 会对它修的每样东西挥刀。
对两份持续的活（矿、修理）循环、
对一份不持续的（召唤 —— 见 §3）播一次。

采矿的跪姿还需要多说一样。
`chopLumber` 为一个没创作
"Attack Lumber" 的模型
回落到普通攻击动画，
而 Acolyte 没有
—— 于是渲染器的 chop 驱动分支
让它按 chop 时钟砍岩石、
`pickSequence` 的环分支从不到达。
`ringSlot` 是把两种采集分开的标志：
对树的一挥、
还是对矿的一次引导。

**Gather 是一个**按钮**，
且数据说了四遍。**
`Ahar`（Peasant/Peon）、`Ahrl`（Ghoul）、
`Aaha`（Acolyte）和 `Awha`（Wisp）
各在相同槽带同一对面
——

    Art=ReplaceableTextures\CommandButtons\BTNGatherGold.blp
    Unart=ReplaceableTextures\CommandButtons\BTNReturnGoods.blp
    Buttonpos=3,1        Order=harvest

—— 而 `[Ahrl]` 在
`CommonAbilityFunc.txt` 里的条目
是一条把它说出来的注释：
"Lumber Harvest uses button art and position
from the [Ahar] Harvest ability."
`Un` 那一半不是开关、
而是一个 **STATE**：
一个带着货的工人显示 Return Goods，
因为那是同一个按钮接下来做的
（`isHarvestCode` 在 `data/races.ts`，
`toggleIsOn` → `carryGold || carryLumber`；
指令是 `returnresources`）。
一个 Wisp 和一个 Acolyte 从不带任何东西，
于是它们的永不翻面
—— 原版展示的也正是这个。

这让 **GHOUL** 的卡从数据里落出、
而非从一份 id 清单里：

| | Ghoul | 为什么 |
|---|---|---|
| Build Structure | **无** | `[ugho] Builds` 是空的 —— 它只采木材、别无其他 |
| Repair | **无** | 其 `abilList` 是 `Acan,Ahrl,Aiun` —— 哪儿都没有 `Arep`/`Arst`/`Aren`，且 `repairRefusal` 本就拒绝每次按下 |
| Gather / Return | **有** | `Ahrl`，与其他人同样的 `Buttonpos=3,1` |
| Cannibalize | 研究后 | `[Acan] Requires=Ruac` |

Build 按钮现在问工人自己的 `Builds` 清单
（一个空清单过去打开一个空页），
通用 Repair 兜底没了：
修理是一项技能，
且四个原生工人各自带着自己的行。

## 7. Web（`Aweb`）—— 朝上的 Ensnare

Crypt Fiend 的，
而两个技能在数据里是**一个**：
`AbilityMetaData.slk` 把
`Ens1..Ens3` 字段组声明为
`useSpecific = "Aens,ACen,Aweb,ACwb,AIwb"`，
于是一个 Web 的 Data 列**就是**
一个 Ensnare 的，
且数字相符（两者 `DataA` 0.6、
`DataB` 200）。
不共享的是 `targs1`：
Ensnare 取 `ground,air,enemy,neutral`、
Web 取 **`air,enemy,neutral`**
—— 它是 Ensnare 里只指向飞行单位的那半。

这正是为什么它做 Ensnare 不必做的一件事：
目标被**拉下来**。
`SimUnit.webbed`
像 `ethereal` 由 Banish 的组推导那样
由 buff 的组推导，
而它改两个答案
—— `targetKeyOf` 报 `ground` 而非 `air`
（近战单位够得到一个被网的 Gargoyle，
正是这技能的全部意义），
且 `flyHeight` 落到地面、
退去时回到类型自己的 `moveheight`。
钉住本身是 Ensnare 的完整 root：
它不能动、仍能射。
时长 `Dur1` 12、`HeroDur1` 7。

**按钮**是根本不需要代码的那部分，
而那正是 bug：
`[Aweb] Requires=Ruwb`
本就经普通科技检查门控它、
且该行本就从出生坐在 `ucry` 上
（`[ucry] abilList = Aweb,Aspa,Abur,Aiun`），
于是研究落在一个
`KNOWN_ABILITIES` 从没被告知的技能上。
加上那一行
才让 Web 升级可见。

## 献祭

一个仪式、两个按钮：
Sacrificial Pit 的 `Asac`
（"Target an Acolyte…"）
和 Acolyte 的 `Alam`
（"Target a Sacrificial Pit…"），
后者被交给 pit 的
（`SimWorld.issueCast`）；
选中 Acolyte 时在自己的 pit 上右键
是同一个 `Alam`。
pit 不能走，
于是 **ACOLYTE** 走进
（`TARGET_COMES_TO_CASTER`）
并**离开世界**
—— 它不被杀、
也不当场变成一个 Shade。
pit 随后在自己的队列里按
`[ushd] bldtm`（15 s）
**训练** Shade，
Acolyte 的人口已付
（`SimWorld.sacrificeInto`、
BuildJob `rite`/`offering`）：
原版的 pit 在献祭后被选中
读 "Training" 带 Shade 图标、
一条条和 Cancel、
没有编号队列槽
（`HudSelection.soleJob`）。
一次一个
—— `Pitalreadysacrificing`
从 pit 派人去叫 Acolyte 那一刻
按到它的 Shade 出来。
CANCEL 把 Acolyte 按它进去时
多伤就多伤地交回：
没有文件或参考说原版在那儿做什么，
而 Acolyte 是这份活所花的全部。

## 还缺什么

这个里程碑是**经济**。
这一种族其余部分是数据驱动、
大体免费到来
（科技树、单位名册、四个英雄的法术），
但这些是已知缺口：

* `Arpb` Replenish，
  Obsidian Statue 一族的生命与蓝行，
  没有原生单位带着
  —— 在
  [`abilities-audit.md`](../abilities-audit.md)
  里仍是 `todo`。
  这份清单过去点名的其余一切都完成了：
  Nerubian Tower 的 Frost Attack
  （一个 orb，[`orbs.md`](../orbs.md)）、
  Banshee 的三个、
  Raise Dead、Meat Wagon 的尸体、
  Graveyard 的、
  Stone Form、Shade 的 Ghost、
  以及 Crypt Fiend 的 Web 和 Spider Attack。
* **树**上的荒芜、
  和荒芜 doodad（见 §1）。

## Destroyer Form 是一次付费、永久的飞形态变

`[Aave]` 是唯一一个
设了全部 `Eme2` Morphing Flag
（`DataB1` = 31
—— 各位在
`UI\UnitEditorData.txt` [morphFlags] 里被命名）
的形态开关，
而其中两位就是这个技能：

* **Requires Payment**
  —— 按下在 `uobs` 的价之上
  收 `ubsp` 的价，
  100 金 / 50 木 / 2 人口
  （`SimWorld.morphPriceOf`），
  以一个被训练单位的方式
  用 `Nogold`/`Nolumber`/`Nofood` 拒绝。
  该行不写自己的 Tip：
  按钮的 "Morph into Des**t**royer"、
  它的 T 和它的 Ubertip
  是 `[ubsp]` 单位行的。
* **Permanent**
  —— 没有回头的路，
  尽管 `ubsp` 仍列着 `Aave`、
  且该行有一个 `Unorder`。
  卡不给它画按钮。

`Cast1` 1 + `Dur1` 1.1
是雕像经
`ObsidianStatue.mdx` 的 2 秒
"Morph" 动画被 **LOCKED**
（一个形态开关没有 wind-up；
它的施法时间是过渡的一部分），
而 `DataC1` 1
（"Altitude Adjustment Duration"）
是它随后爬到 Destroyer 的
`moveHeight` 240
所花的一秒
（`SimWorld.shiftAltitude`）。
一次付费形态变以新类型的
`mana0` —— 0 —— 到达，
而 Destroyer 的回蓝是 −3/s，
于是它的蓝来自
`Advm` Devour Magic
（每吞一个单位 +50 hp / +75 蓝，
对一个**友方** buff 什么都不给
—— `DataF1` "Ignore Friendly Buffs"）
和 `Aabs` Absorb Mana
（你**自己**一个单位的蓝，
按 Destroyer 容得下多少
—— `targs1 = player` → `Targetowned`）。

## Obsidian Statue 是这一种族唯一的治疗者

`uobs` 带两个自动施法、
且它们**不是** Moon Well 的 `Ambt`
—— 那是一个单位走上去喝的电池，
这正是为什么一口井立在基地、
而一尊雕像随军队走。
雕像的是它向自己周围发出的
一次 **PULSE**、**无目标**
—— 按下就是施法。
`UI\TriggerData.txt`
把两个 order
（`replenishlife`、`replenishmana`）
归在 `unitordernotarg` 下，
且两个 Ubertip 都说
"to nearby friendly units"：

- **`Arpl` Essence of Blight**
  —— 恢复生命。
  要紧的那个：
  没有它一支不死族军队
  得在两战之间回家，
  而在一张 melee 地图上那*就是*战斗。
- **`Arpm` Spirit Touch**
  —— 恢复蓝。

两者都活在每尊雕像上、
且**都从同一个蓝池取**，
于是一个两个都开着的雕像
两份活都干不好。
这正是为什么不死族玩家造两尊、
把它们分开，
也是 `ComputerPlusAi.statuePass`
所做的（生命给第一尊
—— 见 [`computer-plus.md`](../computer-plus.md)）。

这也是为什么它们**本来就不能**同时开：
**一个单位有**一个**自动施法槽**，
开一个就关另一个
（`SimWorld.toggleAutocast`）。
Priest 是另一个展示它的单位
—— Heal 或 Inner Fire、从不同时。
那个槽限的是 **TOGGLE**、
从不是按下，
而那正是不死族玩家都懂的
那个技巧的全部：
**一口气按两个热键、两个都发。**
它成立是因为两次按下都不 wind up
—— 见下一节。

科技门是
`[uslh] Requires=unp1,ugrv`
（一座 Slaughterhouse 需要
Halls of the Dead 和 Graveyard
—— tier 2）
和 `[uobs] Requires=utom`，
即 **Tomb of Relics**，
它也是这一种族的商店。
`uobs` 的 UnitAbilities 是
`"Arpl,Arpm,Aave"`；
AbilityData 里那个
base code **是** `Ambt`、
注释说 "Mana Battery (Obsidian Statue)"
的 `Amb2` 行，
不是该单位所带的。

### 一次 replenish **看起来**像什么，
以及两列关于它撒谎的列

`Units\UndeadAbilityFunc.txt`
在 `[Arpl]` 和 `[Arpm]` 下
写同样的形状：

| 字段 | `[Arpl]` Essence of Blight | `[Arpm]` Spirit Touch |
|---|---|---|
| `Casterart` / `Casterattach` | `…\ReplenishHealth\ReplenishHealthCaster.mdl`，**origin** | `…\ReplenishMana\ReplenishManaCaster.mdl`，**origin** |
| `Specialart` / `Specialattach` | `…\ReplenishHealth\ReplenishHealthCasterOverhead.mdl`，**overhead** | `…\ReplenishMana\ReplenishManaCasterOverhead.mdl`，**overhead** |
| `Targetart` | `…\Human\Heal\HealTarget.mdl` | `…\ReplenishMana\SpiritTouchTarget.mdl` |

**这里的 `Specialart` 是 CASTER 美术。**
在一次 Flame Strike 上它是柱子、
在 Moon Well 的 `Ambt` 上
是喝的人穿的东西，
于是字段名读起来像"法术的另一端"
—— 但这两者都挂在雕像上、
一个在基座里、
一个在它头顶，
而被补充的单位唯一看见的是
`Targetart`。
两者都骑自己的附着**骨头**
（`Origin Ref`、`OverHead Ref`，
`ObsidianStatue.mdx` 为它两种形态
各自创作了它们），
于是继承雕像的动画、
而非被带着在它底下走。
四个模型全是一个单独的 **Birth** 动画、
别无其他
—— 两个 `…Caster` 为 1.03 s、
两个 `…CasterOverhead` 为 1.63 s
—— 于是一次 pulse 是一次播放、
随后它们就没了。
（两个 overhead 附带一个叫
`nothing` 的诱饵首序列；
按名字要 Birth，
与 `ManaShieldCaster.mdx` 所设的同一个坑。）

而雕像**不做手势**。
两行都不带 `Animnames`，
于是引擎回落到普通的 "Spell" 动画
—— 而 `ObsidianStatue.mdx` 没有：
它的清单是每形态的
Stand / Walk / **Attack Spell** /
Death / Decay，
而 "Attack Spell" 是雕像的
`weapTp1 = missile`、
`atkType1 = magic` 的 bolt
（`UnitWeapons` `uobs`）、
不是一个施法姿态。
它就那么站着
（`rts.ts` 的 `CAST_ANIM_STAND`）。

没有手势也就没有 wind-up，
而那正是双热键技巧所证明的。
该技能自己的施法时间什么都不是
（它的 `Cast` 列是下面的计数上限），
只剩 CASTER 的
`castpt`/`castbsw`
—— `uobs` 上 0.5 和 0.51
—— 而那是给一次没东西可 wind up 的按下
收费的错误数字，
与它们对 Call to Arms 一样。
所以一次 replenish 是 `NO_WINDUP`
（`sim/world.ts`）：
它在 **ORDER TIME** 结算、
且不占 order 槽，
于是雕像不乱步伐、
而第二次按下发现第一次已经花掉。
没有目标也就没有"射程外"
—— 每次按下都在雕像所站处发火。

另一列撒谎的是 `Cast1 = 6`，
而 `AbilityMetaData.slk` 直接点名它：
replenish 一族
（`Arpb`、`Arpl`、`Arpm`）
给它自己的列命自己的名，
而那里的 `Cast` 是
`WESTRING_AEVAL_RPB6` =
**"Maximum Units Affected"**。
在一个 `Cool1 = 1` 的技能前面
六秒 wind-up，
是当你把它当施法时间读时
它所读起来的样子。
该族其余标签，
从同样那些行：

| 列 | 标签 | `[Arpl]` | `[Arpm]` |
|---|---|---|---|
| `DataA` | Hit Points Gained | 10 | —— |
| `DataB` | Mana Points Gained | —— | 3 |
| `DataC` / `DataD` | Minimum Life / Mana Required | 0 | 0 |
| `DataE` | Maximum Units Charged To Caster | 5 | 5 |
| `Cast` | **Maximum Units Affected** | 6 | 6 |

`spells.ts` 的 `replenishPulse`
把这一切花掉：
一次 pulse 够到 `Area1` = 700 内
最多**六**个附近友方
（Ubertip 说 "nearby friendly **units**"、
复数，
而雕像就是那句话所讲的单位；
该行的 `Rng1` = 250 从不读，
因为一次无目标 order 没有东西可收拢到），
恢复 `DataA` = 10 生命或
`DataB` = **3** 蓝，
且对其中最多**五**个
按 `Cost1` = 2 收费
—— 于是一次满六盟友的 pulse
花十蓝、第六个免费搭车。

那里有两样是**我们的**，
因为没有列陈述它们。
**谁**拿到那六个槽：
最惨的先，
与 sim 里每个别的友方自动施法
所用的"最惨的先"相同。
而一个这根条已满了的盟友
根本不占槽。

**一次没人占槽的 pulse 从不被施放。**
一次按下以游戏自己的话被拒
—— Essence of Blight 的
`UnitHPmaxed` "Already at full health."、
Spirit Touch 的
`UnitManaMaxed` "Already at full mana."
—— 而非白付蓝和冷却，
且自动施法在发火前问同一个问题
（`spells.ts` 的 `replenishRefusal`、
两者都读）。
那也正是让 Spirit Touch
**能**自动施法的东西：
它过去经友方单位目标搜索、
后者按**生命**给盟友排名，
于是从不挑中那个满血、
蓝池空了的施法者。

最后一条子句里有个笑话。
`targs1` =
`ground,air,friend,self,organic,vuln,invu`
列着 `self`
—— 而雕像仍不能修自己，
因为 `UnitBalance` 给 `uobs`
`type = Mechanical`、
而 `organic` 拒绝它。
它也不能修站在旁边的雕像、
或一辆 Meat Wagon。
`tools/tests/sim-undead-test.cjs`
钉住以上全部。

## Graveyard 藏着的 Create Corpse（`Agyd`）

`Units\UnitAbilities.slk` 给 `ugrv`
`abilList = Abgs,Agyd,Arlm`，
而中间那行是没人能按的：
`UndeadAbilityStrings.txt [Agyd]`
把它的 `Tip`、`Ubertip` 和 `Hotkey`
注释掉了，
于是它没有按钮
—— 建筑立起的那一刻它就跑。
它做的是在一片还没提供过任何尸体的战场上
为 Necromancer 的 Raise Dead
和 Ghoul 的 Cannibalize
提供一份**尸体供给**
（`src/sim/world.ts` 的 `tickGraveyards`，
由 `tools/tests/sim-graveyard-test.cjs` 钉住）。
每个数都是该行自己的，
列名由编辑器的名字
从 `UI\WorldEditStrings.txt` 读出：

| 列 | 值 | 编辑器名 | 是什么 |
|----------|--------|------------------------------|---------------------------------------------------------|
| `Cool1` | 15 | | pulse —— 一 pulse 一具、立起后一 pulse 第一具 |
| `DataA` | 5 | Maximum Number of Corpses | 配额，按 `DataC` 数 |
| `DataB` | 200 | Radius of Gravestones | `SpecialArt`（`GraveMarker.mdl`）伸多远 |
| `DataC` | 250 | Radius of Corpses | 一具尸体可躺多远 |
| `UnitID` | `ugho` | Corpse Unit Type | 一个 Ghoul —— 这正是它们作为骷髅起身的原因 |

三样不是数字。
被数的尸体是**所有者自己**、
**FREE** 躺着的：
一具被 Meat Wagon 带走、
或被一个法术花掉的
在配额里开一个位置，
那正是让它是供给而非一堆的东西；
一处仍在被升起的工地没有时钟；
而一具尸体落在哪
是地面接纳的一格、
越过建筑自己的船体、
以 sim 的 rng 的一个角度
—— 于是每个 peer 在同一格放同一具尸体。
一具从没当过单位的尸体
没有可 adoption 模型的死亡，
于是渲染器自己给它身体
（`mapViewer.spawnCorpseBody` →
`RtsController.adoptCorpseBody`），
在其 flesh 阶段加入普通腐烂跑。
