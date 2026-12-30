# 暗夜精灵经济

[English](../night-elf.md) | 简体中文

Warcraft III 里其他每个种族
玩的是同一套经济游戏、
配不同美术：
一个工人走到资源、
装满、走回家、卸货、重复；
一栋建筑是你放下、
随后不管的东西。
暗夜精灵玩的是*不同的游戏*，
而差别里几乎没有调参值
—— 每一块都是一条规则、
而每条规则由
`Units\AbilityData.slk`
或 `Units\UnitBalance.slk`
里一行陈述。

这就是那份清单，
好让下一个人不必重新发现哪一列说什么。

实现：[`src/sim/world.ts`](../../src/sim/world.ts)
里的 `tickHarvest` /
`applyHarvestData` / `popFromCanopy` /
`finishConstruction` / `tickMineCrews` /
`tickReplenish` / `tickRenew` /
`toggleRoot` / `issueRootAt` /
`tickRootSettle` /
`issueEntangleInstant` / `issueEntangleAt` /
`entangleSite` / `tickEntangleAt` /
`issueDrink`，
[`src/sim/spells.ts`](../../src/sim/spells.ts)
里的 `Aent` / `Ambt` / `Adtn` / `Aeat`
handler，
[`src/data/races.ts`](../../src/data/races.ts)
里 Wisp 的 profile，
[`src/render/mapViewer.ts`](../../src/render/mapViewer.ts)
里的 `raiseEntangledMines` /
`collectMoonWellWater`
和命令卡的 `UPROOTED_ONLY`，
以及 [`src/render/unitAnims.ts`](../../src/render/unitAnims.ts)
/ `RtsController.applyFormAnims`
里的两形态动画挑选。
由 `tools/tests/sim-nightelf-test.cjs`、
`tools/tests/sim-root-test.cjs`
和 `tools/tests/sim-ancient-anim-test.cjs`
（`pnpm sim:test`）核对。

## 1. Wisp 不搬运

`Awha` "Wisp Harvest"
是它自己的技能 **CLASS**、
不是重新定价的 `Ahar`，
而那个 class 就是差别：

| 列 | 值 | 含义 |
| --- | --- | --- |
| `DataA1` | 5 | 每间隔木材 |
| `Dur1` | 8 | 间隔、秒 |
| `DataB1` / `DataC1` | 5 / 150 | Wha2/Wha3 —— "Intervals Before Changing Trees" / "Art Attachment Height"（**未花**） |
| `Targetart` | `TargetArtLumber.mdl` | 被干活树上的光 |
| `Effectsoundlooped` | `WispHarvestLoop` | 不是每击音效：一个 loop |

根本没有 depot 那一段。
每 8 秒 5 木
—— 0.63/秒
—— 直接记到 wisp 所站处的钱袋，
在一个舍入误差内
落在一个 Peasant 每趟 10 的往返上。
wisp 用*卡在树里*买下这份持平：
它不往任何地方走，
于是它也不守着任何东西。

**而工资为**干过的**那个间隔付。**
`Dur1` 是八秒的活，
于是一个 wisp 滑进树干的那个 tick
什么都不付、
头 5 在八秒后落
—— `workT` 在它挂上时
（`tickHarvest`）
从 `chopPeriod` 起、
而非留在零。
留在零它到达就付，
那不是舍入细节：
它让*落地*成为被付的事件，
于是一个在树间弹来弹去的 wisp
一跳挣 5、
且每个新 wisp 的第一棵树立刻付。
一个 chopper 正相反、被放着不管
—— 它的计时器是挥击周期，
而木材随那一击一起到
（`chopSeq` 在同一 tick 播斧子），
那正是 WC3 所展示的。

**而那些数没有一个写在我们的代码里。**
`Units\UnitAbilities.slk`
点名每个工人带的采集技能
—— Peasant 和 Peon `Ahar`、
Ghoul `Ahrl`、
Wisp `Awha`、
Acolyte `Aaha`
—— 于是 `WorkerProfile.harvestAbility`
带着**名字**，
而 `SimWorld.applyHarvestData`
从那行读速率
（`DataA` 每间隔木材、
`DataB` 载荷、
`DataC` 一趟值多少金、
`Dur1` 间隔）。
同一个读者顺手更正了两个手打值：
一个 Peasant 每 **1.1** 秒砍、
一个 Ghoul 每 **1.35**，
而非曾被转写的整 1 和 1.1。

`damagesTree: false` 是字面。
一棵被 wisp 干活的树从不倒，
于是暗夜木材只受
森林里有多少 wisp 限制。
这正是为什么
`WorkerState.lumberCapacity`
对 wisp 是 0、
且为什么 `Awha`
没有任何有意义的容量字段：
没有趟，就没有东西可装。

**一棵树一个 wisp。**
一个 chopper 从外面干活、
几个 Peasant 可共享一根树干，
与原版一样；
一个 wisp *在*树里，
于是一棵被占的不是你加入的队列
而是一个被坐了的座位
—— WC3 把第二个 wisp
送到邻近的树，
而被叫去采一根树干的五个 wisp
最终在五根里。
`SimWorld.treeWorkedBy`
答谁有一棵树、
`pickTreeNear`
找没人的最近一棵；
`issueHarvest` 在指令处改道、
`tickHarvest` 在树干处重问，
因为一个 wisp 出发时空的座位
到它落地时可能被占
（且同一口气被派往一棵空树的
两个 wisp 都为它出发）。
指令时刻的检查
把一个**正走向**一棵树的 wisp
算作持有它
—— 那正是把一组人
在路上而非到终点才分开的东西
—— 而到达检查只让给一个
真正在**干**它的 wisp，
于是先到的那个保住它的树。

它是**推导的、从不存储**。
树上一个 `takenBy` 字段
得被一个 wisp 能离开它的每条路径
（一条新指令、Stop、
Detonate、一次死、
一口 Moon Well、
树被烧掉）清掉，
而漏掉的那条
会把那棵树整局楔死
—— 金矿的 `busy` 门闩
曾花过我们的同一种 bug
（`popFromMine`）。
门控在 `deliversInPlace`，
于是它是 wisp 的规则、
不是别人的。

**姿态是 `Stand Lumber`，
而两个动画不可互换。**
`Wisp.mdx` 恰好创作五个：
`stand`、`Birth`、`Death`、
`Stand Lumber`、`Stand Work`，
且没有任何攻击
（一个 wisp 不打树）。
`Stand Lumber` 是采集；
`Stand Work` 是它用来**建造**
和 Renew 的锤打
—— 一次修理，
这正是为什么 `pickSequence`
经 `u.repair.active`
而非经采集分支够到它。
在树冠里穿工作姿态
正是让暗夜木材
看起来像我们自己发明的动画、
而非模型所附带的那个的东西。

**那五个里也没有 Walk**，
且那不是遗漏：
一个 wisp 悬停，
于是它的 idle **就是**旅行姿态，
而 WC3 在它飞时恰播那个。
挑选器得说明
—— `a.walk` 这里是 −1，
而返回它让调用方
没有动画可应用、
模型上已有的那个继续播，
于是一个从树上被召回的 wisp
一路飞过去
仍穿着 `Stand Lumber`。
一个没有 walk 动画的模型
以它的 stand 旅行、
不按速率
（没有步幅可匹配到速度）。

**而它**在树里**静止不动地待着。**
一个干活的 wisp
取树干自己的位置、
挂在那儿
—— 不是它前面的一个点、
也不是绕它的一个圈。
（我们确曾让它绕圈、
每 `Awha` 间隔一圈，
理由是"没有挥击可动画，
于是运动就是动画"。
那是我们的发明，
而播对了动画后
没什么可给它添的。）

能站在那儿
只因为一个干活的 wisp
已经放弃了一切会禁止它的东西
—— 它不持 reservation、
也不与任何东西碰撞
—— 而那正是
`popFromCanopy` 存在的原因：
那些是树自己的 **BLOCKED** 格，
而 A* 不能从其中一个起步。

绕圈被移除后
还有两样活下来，
因为它们从来不是关于运动：

* **到达是对树的
  BLOCKED footprint 量**、
  而非对一把斧子的臂长。
  一个 wisp 根本不进那些格
  —— 它抵着它们停下、
  比一个 chopper 站得更外。
  按 chopper 的方式量
  它到达、被判够不到、
  改瞄最近的树、
  又够不到、
  并一次一棵树横穿地图。
* **且那棵树得是它本可**走**到的**
  （`treeReachable`，
  由 `pickTreeNear`
  对它提供的每根树干问）。
  这是同一事实的另一端：
  一个 wisp 靠**就在那儿**
  完成走进树干的最后一步，
  于是一棵不问就挑的树
  是它传送进去的树。
  被派往一片前排已被占的树丛，
  它抵着树线停、
  到达修正把最近的**空**树干
  —— 第二排
  —— 交给它，
  而它跳进一排没人能走过的树后；
  从**那儿**量，
  下一次挑又更深一层。
  报告是 wisps 坐在森林中央。
  这个问题
  由寻路网格的静态连通性标签
  （`PathingGrid.regionAt`、
  按移动者自己的 footprint 键控）
  而非用一次 A* 作答：
  树干工作触及内
  有没有一格
  这个工人容得下、
  且位于它所站 region 里？
  一根被别的树干围住的
  没有。
  Choppers 被问同一个问题
  —— WC3 从离你点击处
  最近的 **ACCESSIBLE** 树采集，
  而那就是 "accessible" 的意思。
* **一个干活的 wisp 不占格**
  （`unsettle` + `noCollision`），
  否则一具抵着树线停的身体
  会一次一个 wisp 地把森林封死。
  代价是它所站处
  可能在邻近树干的 block 内
  —— 一片树丛的 footprints 重叠
  —— 而 A* 不能从 blocked 格
  **START**，
  于是 `popFromCanopy`
  在它被给任何别的指令那一刻
  把它放回可走地面。
  没有它的症状：
  从树丛被召回的 wisps
  接受指令、播 walk、
  且永不到达。

### Wisp 的另外两个按钮

**Detonate**（`Adtn`）
是 Wisp 的最后一幕，
而爆炸所带的不是伤害：

| 列 | 值 | 含义 |
| --- | --- | --- |
| `DataA1` | 50 | 爆炸里每个单位被烧掉的蓝 |
| `DataB1` | 225 | 伤害 —— 仅对**召唤**单位 |
| `Area1` | 300 | 爆炸 |
| `targs1` | `air,ground,ward,invu,vuln,tree` | 根本没有阵营标志 |

从那份目标清单落出两件事、
且两者都是技能、
而非疏忽。
没有 `enemy`，
于是 Detonate 烧**友方**蓝
与烧敌方一样容易
—— 一个在你自己军队中间爆的 wisp
把自己的施法者清空。
而 `invu` 被列出、
但只为了 dispel：
"Since Patch 1.25b Detonate no longer
drains mana from invulnerable units.
The dispelling effect still affects
invulnerable units"
（Liquipedia，Wisp）。
50 是 1.30 时代的数；
它在 1.32.9 变成 40、
远在我们所是的版本之后。

**Renew**（`Aren`）是修理。
修理是一个技能穿四张皮
—— `Arep`（兽族、
也是人族 `Ahrp` 所派生的基础）、
`Arst`（不死族 Restoration）
和 `Aren`
—— 每一个上面
同样的两个数：
Rep1 "Repair Cost Ratio" 0.35
和 Rep2 "Repair Time Ratio" 1.5，
一栋建筑价格的三分之一
除以它一倍半的建造时间。
一个 wisp 以恰是一个 peasant 的速率、
且恰是一个 peasant 的钱去修。

Renew 自己的是
一个缺掉的标志。
`Arep`/`Ahrp`/`Arst`
全在 Targets Allowed 里
列 **`nonancient`**，
而 `Aren` 不
—— 于是只有 Wisp 能修 Ancient，
那是暗夜建筑的一半。
那个标志如今是真的
（`targetError`、
以游戏自己的
"Unable to target Ancients." 拒绝），
这意味着规则
在两个方向都成立、
且任何地方无需特殊情形。

一个 **UPROOTED** Ancient
像任何别的那样被修、
而一个在走的被跟随：
一个其目标走出修理触及
（`Rng1` 50）的工人
追它直到它回到里面
（`tickRepair`，
与 Siege Engine 同样的规则）。
触及到的是**身体**
—— 它站过的盖印
在它走时离开网格（`siteHalf`）。

四者都自动施法
（`Orderon`/`Orderoff`），
且没有一个作为法术被派发：
修理是一份**活**、
跑得和建筑还伤着、
且所有者付得起一样久。
于是卡的 `ability:<code>`
arm 普通修理指令，
而 `tickRenew`
派发自动施法工作
—— 只给**闲置**工人，
因为一个每次塔挨一下
就把 wisps 从经济上拉走的自动施法
会比根本没有技能更糟。

## 2. 一个 Wisp 从**里面**长出建筑，
而一座 Ancient 吃掉它

暗夜建造是兽族建造
—— 工人消失进工地、
一个工人、无协助、
在里面期间无敌
—— 外加一条每个暗夜玩家
都据以规划的规则：

> 一个长出 **Ancient** 的 Wisp
> 被它花掉。
> 一个长出别的什么的 Wisp 走出来。

那个类别是数据自己的：
`UnitBalance.slk` 的 `type` 列，
它对
Tree of Life/Ages/Eternity、
Ancients of War/Lore/Wind/Wonders
和 Ancient Protector
读 `Ancient`，
对 Moon Well、Hunter's Hall、
Altar of Elders 和 Chimaera Roost
读 `Mechanical`。
（游戏自己的 Targets Allowed
带一个 `nonancient` 标志
—— 人族 Repair 列它
—— 于是这是它对这个类别的概念、
不是我们的。）
`SimUnit.ancient` 带着它。

三个时刻、三个答案：

* **完工**
  —— 一座 Ancient 吞掉建造者。
  `removeUnit`、不是一次 kill：
  一个被合并的 Wisp
  不是死、是停止存在，
  而一次死亡
  会为一项你刚完工的建筑
  把经验递给附近敌方英雄。
* **Cancel**
  —— 总把 Wisp 交回。
  什么也没完工。
* **壳在建到一半被毁**
  —— 一座 Ancient 把 Wisp 带走；
  一口 Moon Well 放它走
  （Warcraft Wiki，Wisp）。
  这里是被杀而非被移除：
  那一个*是*一次死亡，
  而归属归拆掉壳的人。

## 3. 金子是一队人、不是一个队列

三行、没一个在 wisp 上
—— 而第四个在它造的建筑上：

| 技能 | 在 | 说 |
| --- | --- | --- |
| `Aent` "Entangle" | Tree of Life | `Rng1` 500、`Cast1` 3s、`targs1` = `_`、**`UnitID1` = `egol`** |
| `Aenc` "Cargo Hold (Gold Mine)" | `egol` | `Car1` = 5 —— 那队人 |
| `Aegm` "Entangled Gold Mine" | `egol` | 每 `DataB1` 1 秒 `DataA1` 10 金 |
| UnitBalance | `egol` | **`bldtm` = 60** —— 且 `goldcost`/`lumbercost` 0 |

`targs1` 是 `_`
不是遗漏：
Entangle **不带目标**。
你按下按钮、
它包住 500 单位内
任何未被缠的矿，
这正是为什么暗夜扩张
是**在矿边**种一棵 Tree of Life。
且它不**转化**矿
—— `UnitID1` 说它*创建一个单位*，
于是 `SimMine` 继续是金子、
而一栋 800 HP 的建筑
被升在它之上。
`SimMine.entangledBy` 是接缝。
把建筑拆掉、
矿又是一座矿。

**拿一座矿花一分钟，
而最后一行是那住在哪。**
因为 `Aent` 创建一个*单位*，
它造的矿像任何别的
结构一样被 **CONSTRUCTED**：
`egol` 带 `bldtm` **60**，
且它像一口 Moon Well
服务它的 50 那样服务它
—— 从它 800 血点的十分之一
升到全部、
条填满前什么都不付。
于是一次扩张
真实成本是那一分钟、
且完全无资源，
那是这一种族所建基于的交易：
没有往返就到的金子、
用一座在根合拢期间
裸露立在矿边的大厅买下。
（`Cast1` = 3s
在正常玩法里从不跑
—— Entangle 是行走卡的按钮，
而它派的那趟差事
在树种下时抛根、
前面没有施法。见 §4。）

没东西**建造**它。
`egol` 什么都不花、
没有 Build 指令造一个、
也没有 Wisp 被吞
—— 是**树**的根把它升起来。
于是它是游戏里唯一一栋
没人敲打、
自己推进建造的结构：
`BuildingState.selfBuilds`，
由 `attachEntangled` 设、
而 `tickBuildings` 在去找建造者之前读它。

例外是 melee 开局，
而再一次是**指令**这么说、
而非一个特殊情形：
`entangleinstant` 在两种意义上都瞬时
—— 无 3s 施法、
也无 60s 建造
—— 于是一局暗夜游戏
以一座完工的矿开局、
它的五个 Wisps 径直走进去。

**对局开始时矿已被缠好**，
且那不是 melee 开局里的特殊情形
—— 是开局给的一条**指令**。
`Blizzard.j` 的
`MeleeStartingUnitsNightElf`
把树种在最近矿旁、
并立刻下达

```jass
call IssueTargetOrder(tree, "entangleinstant", nearestMine)
```

`entangleinstant`
是同一个 `Aent` 行上
第二个 order 串
—— `UI\TriggerData.txt`
列它
（和一个不带目标的
`autoentangleinstant` 孪生），
而 `NightElfAbilityFunc`
只点名 `Order=entangle`，
于是普通的
"把 order 串与单位技能匹配"查找
找不到它、
它得按名字被认出。
它是丢掉施法时间、
且**点名**矿的 Entangle，
在触及内不止一座时这点要紧：
六个暗夜战役章节
以同一行开局。
我们的在 `authorityHooks`
被截获，
即金矿仍是一个单位的
唯一接缝
（`MINE_ID_BASE`），
并落到
`SimWorld.issueEntangleInstant`。

**一棵为缠矿而扎根的树
扎在岩石**旁边****
—— "Must root adjacent to a gold mine
to entangle it."
（`Mustroottoentangle`）。
"adjacent" 意味什么
被写下一次，
在同一个
`MeleeStartingUnitsNightElf`：
开局的树被投影到距矿 650、
并钳进
`GetRectFromCircleBJ(mine, minTreeDist)`，
`minTreeDist =
3.50 * bj_CELLWIDTH`
—— 每轴 448，
在 Echo Isles 上
这让它立在距岩石 590、
对一座 Town Hall 的 781。
于是 `entangleSite`
先取
那个方形内
距树最近的点
（`ENTANGLE_ADJACENT`、
`adjacentSite`）、
且仅当方形内无空处
才回落到仅在 `Rng1` 内的点。
`HALL_MINE_DISTANCE`（768）
是一条关于**建造**大厅
且仍约束建造的规则，
这正是为什么一次扩张是两幕：
建在 768、
随后走进来。
Computer+ 恰这么做
—— 带 `adjacent` 的 `entangleat`
把一棵本可从所站处缠的
已种树拔起
（`AiPlayer.entangleMines(true)`）；
实测，
它的扩张 Trees
从距其矿 770.7 到 452.5。

**一棵把自己从地里拔出来
—— 或被拆掉 —— 的树
把矿放开。**
根是**树**的
—— `SimUnit.entangler` 是那条链、
在建筑被升起时设
—— 于是把一棵 Tree of Life
拔根、摧毁它
（任何 tier：
Tree of Ages 和 Eternity
原地 morph 并保留这条链）
或一个脚本对它 `RemoveUnit`
会塌掉它的 Entangled Gold Mine
（`releaseEntangledMine`）、
把那队人放出来
（`unloadBurrow`、
不是一次埋葬）、
并留下一座谁都能干活的普通矿。
这次塌是**被看见**的：
建筑经
`takeMineCollapse` 离开，
即一座矿采空所用的同一道门，
于是它播自己的 Death 动画
（根从岩石上收回）
—— 无爆炸、无尸体、无击杀归属。
被伤害 **RAZED** 是另一道门：
建筑像任何别的那样死
（它的 Death 动画）
**并且**以它那行自己的
"Art - Special"
（`[egol] Specialart` =
`NECancelDeath.mdl`）炸上天，
那只有那道门播。
再次种下不把它交回：
缠矿是一个你按的按钮。
（开发者的决定：
一座 Entangled Gold Mine
不长出它的树没了之后
还靠自己的 800 HP 立着。）

那队人骑与 Orc Burrow
同样的货舱机器
（`cargoHold` 匹配
`Abun`、`Aenc` 和 `Acar`）；
区分它们的是
一个 burrow 和一座矿的乘客
必须是*工人*，
而一个运输单位带任何人。

**每秒 10 金是**满**矿的速率、
不是一个 wisp 的。**
数据里没东西
用这么多话陈述这个缩放；
四族采矿速率的持平说了。
一座被缠矿里的五个 wisps
得挣一座经典矿里
五个 peasants 挣的，
而一个 peasant 的循环是
`Agld` 的里面 1s 加走路
—— 各约 2 金/秒、
整条 10。
于是一个落单 wisp 值 2 金/秒、
一座满矿 10
—— 一个硬的逐工人速率、
每个种族相同。

**它以整**波** 10 到达。**
`DataB1` = 1 秒
是一个 **CLOCK**、
不是一个可除的单位：
每帧付一枚硬币的分数
会在国库里放一个跑动的
`656.5666666`、
让计数器蹑行
而非 WC3 的步。
少人也不付更小的一波
（一个落单 wisp
每秒浮一个 "+2"）：
每次发放都是该行整个 `DataA` 10，
而 CLOCK
（矿建筑上的 `SimUnit.workT`）
按那队人占容量的份额跑
—— 五个 wisps 每秒付 10、
一个每五秒付 10。
一个间隔中途变了的队
改变这一波余下部分填得多快，
而时钟从不被重置，
于是把 wisps 开进开出
买不到一次提前的。

**那队人从地图上可见。**
WC3 在一栋有驻军的建筑的
血条下浮第二条、
按槽切成分格
—— 矿五个（`Aenc` `Car1`）、
Orc Burrow 四个（`Abun`）
—— 且只在里面有人时显示。
它是一个 **COUNT**、
不是一个分数：
`BarSpec.garrison`
带 `filled`/`slots`，
而 `worldOverlays`
每槽搭一条小轨，
于是五分之四
一眼读得出、
与原版一样。

根在它上面期间
矿对**每个人**关闭：
一个暗夜不能经典采它自己被缠的矿，
而一个敌方 peasant
不把根拆掉
根本不能采它。

**"去干那座矿"是一条指令、
两份不同的活。**
把 Tree of Life 集结到它自己的矿上
是标准暗夜开局，
而执行它的调用方
（`SimWorld.sendToRally`）
不知道它拿着谁的工人。
`issueHarvest`
刻意拒绝一座被缠的矿
—— 正确地、双重地：
没有矿坑、
且一个 wisp 没有 pick
—— 于是一次要 harvest 的集结
得到一次拒绝、
落到一次普通 *move*，
而每个新 wisp 走到岩石、
站在它旁边。
`SimWorld.issueGoldWork`
是两份活都过的唯一一道门：
被缠 → `issueGarrison` 进建筑
（这队人）、
裸 → `issueHarvest`（其余每个人）。

普通**右键**是另一个调用方，
且它从两个方向到同一处：
建筑盖住岩石，
于是多数点击落在 `egol` 上、
经 `orderOnBuilding`，
而一个落在 footprint 边缘的
找到矿、顺
`SimMine.entangledBy`
到同一个宿主。
两者都经 `RtsController.manHold`，
且两者在根仍在**合拢**时都作数
—— 那队人走过去、
在门口等（1.10，上）。
`manHold` 加的是**上限**：
`Aenc` `Car1` = 5，
于是一次选中八个 wisps 的点击
派五个、
留其余三个做它们本在做的。
不管不顾全下令
它们会全走过去、
等完整个 60 秒、
随后被先到的五个打发走。

那一切发生期间
它们没一个是 **IDLE**，
且左边徽章得同意。
一个走向一份活的工人
整段走都把活
作为它的 `order`
（这里是 `garrison`）带着，
而站在一座还没完工的矿门口
是一次等、而非闲置
—— 但一个**在里面**的工人
被停在 `idle`，
因为在里面没有指令可有。
于是 `isIdleWorker`
测 `isOffField`、
不只是 `inMine`：
一个在一座被缠矿里采矿的 wisp
和一个守 burrow 的 peon 在干活，
而那个提议把镜头飞向它们的徽章
否则会提议去选中一个不在地图上的单位。

它推出的 wisp
生在离岩石几格处，
近到足以在两个寻路细节上咬人，
且两者都在所属之处被修好、
而非在集结里。
`hostApproach` 现在
把门吸附到
乘客实际**容得下**的一块
（`nearestWalkable` 清一格，
而一格门对两格 wisp 不是门
—— 与 `mineStandSpot`
长篇记录的同一个坑），
且 `issueGarrison` 不再把
一次被挡的 A* 读作"路关了"：
挡路的身体把走停下、
在它们挪开时再拿起
（议题 #108 的规则），
只有地形结束它。

**渲染器。**
`EntangledGoldMine.mdx`
是整座被根包住的矿、
不是铺在一座上的装饰，
于是建筑立着期间
普通金矿的地图 widget 被藏、
倒下时再显示。
它的 `NGOL` 地基贴花
随它一起升
（`egol` 在同一处画 `EMDB`，
而两块 ubersplat 在一处
混合成一块暗污）。

藏起 widget
并不阻止**光标**找到矿，
而那是另一份活。
矿的地面 pick 宽、
而建筑的点击形状
是其基部一块平 slab，
于是一次错过 slab 的点击
过去选中底下的 Gold Mine。
`RtsController.minePickAt`
以建筑应答
一座被盖矿附近的
每次选中、悬停和右键。
建筑的悬停板
带矿的 `Gold: N`（`coverGold`），
与一座裸矿完全一样。
Haunted Gold Mine
共享以上全部
（docs/undead.md §4）。

## 4. 一座 Ancient 是一栋能走的建筑

Root / Unroot
（`Aroo`、
别名 `Aro1`/`Aro2`）
—— `Order=root` / `Unorder=unroot`、
一个技能、两个方向。
两个状态的几乎一切都是*推导*的：
`recomputeStats` 读
`uprooted` 给走速
和给哪个武器槽是活的
（`DataA` "Rooted Weapons"、
`DataB` "Uprooted Weapons"
—— Ancient Protector 的 `Aro2`
把它们反过来，
这正是为什么种下时
是 700 射程的塔、
拔起时是 128 射程的近战单位）。
**护甲**是开关唯一写的东西：
`DataD` "Uprooted Defense Type"
（`Roo4`、
打作 `defenseTypeInt`）
在两行上都是 2、
LARGE
—— 于是一株走着的 Ancient
是 Heavy、不是 Fortified，
且吃 Pierce ×1.00
和 Magic ×2.00
直到它种下、
拿回自己的类别
（`SimUnit.rootedArmorType`，
议题 #356）。

不能被推导的是
这次物理过渡，
而咬人的是哪个 footprint 被意指。
一个结构在网格上
挡一块被**盖印**的 `Footprint`
（`setPathStamp`）
—— Ancient of War 的是 12×12
—— 而那块盖印
根本不属于 reservation 系统。
一株拔起的 Ancient
带着四处走的 4 格身体
是另一样东西。
一株走着仍留着盖印的 Ancient
在自己的墙里：
每条出去的路都失败、
而再次种下
被它留下的洞拒绝，
于是它把根拔起、
随后永远站在那儿。
于是拔起时
把盖印抬起并带着
（`SimUnit.rootedStamp`），
种下时把它放回
—— 吸附到 build 网格、
即一栋新建筑会去的地方。

种下也得**先停下并松手**。
一株拔起的 Ancient
持一个 mover 的 reservation、
且步中途持对前方格的 claim；
在它还持着它们时问
`footprintBuildable`
是在问它能不能种在
它自己正站的点。
答案每次都是不。

**Eat Tree**（`Aeat`）
是每个 Ancient 能做的另一样：
把一棵树拔起吃掉、
在 `Dur1` = 30 秒里
换 `DataC1` = 500 生命点。
那是一次随时间治疗、
不是一次治疗
—— "Eating trees now gives a constant,
non-stacking healing effect"
（1.03），
在 1.13 抬到如今的
500/30s
—— 而不叠
正是 buff 被组在
技能自己的 `BuffID1`
（`Beat`）上的原因：
治疗中途吃第二棵树
替换第一棵、
而非把速率翻倍。
树是成本：
它被直接摧毁、
且没人拿到它的木材。

这里它瞄向一个 **POINT**
而非一个树句柄，
因为在这个 sim 里树不是一个单位；
handler 吃掉
离点击最近、
且 Ancient 实际够得到的一棵
（`Rng1` = 32、
从它的船体量
—— 对一座 12×12 的
Ancient of War，
那正是这个数能这么小的大半理由）。
`DataA1` 0.8 和 `DataB1` 2.5
是 "Rip Delay" 和 "Eat Delay"
（AbilityMetaData `eat1`/`eat2`
经 `UI\WorldEditStrings.txt`）
—— 动画的两拍、
不是治疗的、
且保持未花。

一株拔起的 Ancient
训练和研究什么都不做
—— WC3 **暂停**队列、
而非取消它，
于是 Ancient 种下时
从它停下的地方续上。

反过来说，一株**种着的**、正在训练的 Ancient 不攻击（`busyAncient`）：
玩家排一个 Wisp 来阻止 Tree 抢走野怪的最后一击
（docs/creeps.md "用 Ancient of War 打野"）。

**它的**卡**说它哪面朝上，**
且那不是装饰。
WC3 把普通移动指令集
交给一株走着的 Ancient
—— Move、Stop、Hold、
Attack、Patrol
—— 并把整张建筑卡拿走，
因为上面多数东西要根：
队列被暂停、
且没有集结点可放。
于是 `buildCommandCard`
干脆让一株拔起的 Ancient
落到可移动单位分支，
而属于某一姿态的技能行
按名字被过滤：

* `UPROOTED_ONLY`
  —— **Eat Tree**（`Aeat`）
  和 **Entangle Gold Mine**
  （`Aent`，见下）。
  对 Eat Tree 是**数据**说为什么、
  而非直觉：
  `[Aeat] Buttonpos=0,2`
  与 `[Reib] Buttonpos=0,2`
  （Improved Bows）迎头相撞，
  而 Sentinel 在 1,2、
  Vorpal Blades 在 2,2
  把那一行填满。
  两个按钮不能共享一格，
  于是种下卡的底行归升级、
  而 Eat Tree 不在上面
  —— 这也是它怎么被用的：
  一株 Ancient 靠**走到**一棵树去吃它。

**而一株走着的 Ancient
在一棵树上右键**就是 Eat Tree**，
与一株走着的 Tree of Life
在一座金矿上右键
是 Entangle 同样方式。
像任何别的指令一样可 Shift 排队
—— 四次点击是四棵树、
按被点的顺序吃
—— 这在 `QueuedOrder`
里要了一个 `cast` 成员：
没有它，
`c: "cast"` 径直越过队列去 sim，
于是每次点击替换上次、
而 Ancient 走过三棵树
去吃最近点过的那棵。

关于一棵树有两样
让瞄准比看起来难，
且两者都是关于同一事实
—— **一棵树是寻路网格上
一块 BLOCKED 的
4×4（或 2×2）方块、
而指令点名它的中间**：

* `Rng1` = 32
  是量到那个中间的、
  而没有东西能站在距它 32 内。
  于是接近等在一个
  它永远达不到的射程、
  施法从不发火。
  `SimWorld.aimedBlockRadius`
  把方块自己的半跨度
  加到待施法的射程上
  —— 一样属于被瞄之物的性质、
  而非技能，
  这正是为什么它在 issue 处加、
  而非在数据里加。
* 卡住看门狗
  向走所瞄的那个点问
  "那个目的地是可到达地形吗？"，
  而对一根树干答案总是不
  —— 于是一次长到触发看门狗的走
  让指令在半步里被 **CANCELLED**
  （`holdOrGiveUp`），
  在一列排队的树上
  静默跳过一棵、
  挪到下一棵。
  `checkStuck` 现在
  放着一条 `cast` 指令不管、
  与它放着一条 `attack` 不管
  出于同一理由：
  tickCast 的接近拥有它。

（改为走向射程环上一个算出的点
是**不**成立的修法：
一根树干周围的环
是树丛其余部分所在，
于是目标落在 blocked 格、
路径"到达"时差一具身体，
而 Ancient 站在那儿、
法术永不施放。）

**一株 ROOTED 的 Ancient
是一座**塔**，
而 sim 得同意。**
它在两个姿态里
都带一个步行者的 `baseSpeed`
—— 它是同一个单位，
而走正是它为拔起而存在的
—— 于是任何单从速度字段问
"这东西能不能来我这儿？"的
都会弄错。
`SimWorld.canPursue`
是那个问题所住之处，
且它排除一株根在地下了的 Ancient；
挂在它上面的一切
随后免费落出：
一次超出武器射程的下令攻击
在点击处以 [Errors]
`Notinrange` 被拒、
一个走出射程的目标
被放开而非按住、
以及一次在地面上的右键
根本不是一条移动指令。
最后一样是可见的 bug
—— 一株 Ancient Protector
为每次地形点击转身、
并留下一支绿色移动箭。

**扎根手势转得比它落定快一倍。**
走往工地的最后一段
被摊在整个 2.5s 过渡上
（`SimUnit.rootSettle`），
但转回 `builtFacing`
以 `ROOT_TURN_SPEEDUP` = 2 跑
—— 到一半就与 base 齐了。
一棵根已入地、
却还在转着圈的树
读起来像被拖到位、
而非自己种下。

**Entangle Gold Mine
在**行走**卡上、
且只在那里。**
它读起来像个扎根技能、
而它不是：
一株 Tree of Life
恰在它走到一处扩张
所需的那么久里被拔着根，
而那正是你想按这个的整个时间。
游戏自己的拒绝行
是证明、而非反证
—— `Mustroottoentangle` =
"Must root adjacent to a gold mine
to entangle it."
是**行走**卡得能抬的
一个错误，
因为一张行走卡从不显示的按钮
永不产得出它。
于是 `Aent` 加入 `Aeat`
于 `UPROOTED_ONLY`，
而一株种下的 Tree of Life 的卡
是 Train Wisp /
Nature's Blessing / Backpack /
Well Spring / Tree of Ages /
Uproot，
在 1,2 什么都没有。

在一株走着的树上按下
它根本不是一次施法、
而是一趟 **ERRAND**，
右键也是：

* 用一株拔起的 Tree of Life
  **右键一座空闲金矿**
  → `{kind:"entangleat"}`。
  `SimWorld.issueEntangleAt` 挑工地、
  `issueRootAt` 把它走过去，
  而 `tickEntangleAt`
  在它种下那一刻抛根。
* 用一株**种下**、
  其根还不持矿的 Tree of Life
  （`holdsEntangledMine`）
  **右键一座空闲金矿**
  → 同一条指令、
  抢在集结点之前取。
  矿在 `Rng1` 内
  它就地缠；
  够不到它先拔根，
  而 `tickEntangleAt`
  在 2.5s 过渡松开它的那个 tick
  起步行走
  （`SimUnit.entangleUproot`）。
  一株已有其 Entangled Gold Mine
  的树
  以它的集结点答这次点击。
* **按下按钮**
  是同一趟没点名矿的差事：
  `issueCast`
  把 `Aent` 径直交给
  `issueEntangleAt`，
  后者应用技能自己的无目标规则、
  取 `Rng1` = 500 内
  最近的空闲矿。
  触及内没有
  正是错误行所描述的拒绝。
* **工地的唯一要求
  是技能能从它施放。**
  `entangleSite`
  绕**矿**扫环
  —— 答案得是 build 网格上
  一整块空 12×12，
  而一块岩石周围只有 handful
  —— 但它按到**树**的距离给它们打分、
  取最近的、
  外到 `Rng1` + 矿半径
  （正是 `entangleMine` 所量的）。
  一株已站在那个范围内的树
  因此无处可去、
  就地扎根：
  把一株本已够到岩石的
  走起来、
  会是指令压过技能自己的射程。
* **前面没有施法、
  也没有手势。**
  `[Aent]` 不点名 `Animnames`
  —— 只有 Roots `Casterart`
  —— 于是树什么都不播
  （`rts.ts` 的 `CAST_ANIM_STAND`）。
  矿在树开始把自己
  降上工地的同一 tick
  开始合拢
  —— 不在 2.5s 扎根过渡之后、
  也不在 `Cast1` 之后。
  `tickEntangleAt`
  直接调 `entangleMine`、
  而非经 `issueCast`，
  这也正是让它
  点名玩家所点的矿、
  而非重新推导"最近那个"的东西。
  （`Cast1` = 3s
  在原始 cast 上存活，
  即一条瞄向种下树的
  JASS `entangle` 指令仍得到的
  —— 而那也播不出动画。）
* **"Free"** 在 smart 指令上查、
  不在技能上：
  未被缠
  （且未被 haunt，
  眼下是空闲的
  —— 我们不建模一座
  Haunted Gold Mine）
  **且**没被另一个玩家干着。
  最后一样不是 `Aent` 的规则
  —— Entangle 完全乐意
  包住一座一个敌方 peasant
  正从里面走出的矿
  —— 它是**点击**的规则，
  后者不得静默把你的城镇大厅
  开进某人的基地。

"No rally point" 随后
也得在卡之外被强制，
而 `SimWorld.acceptsRally`
是那里：
集结旗、集结按钮、
英雄肖像集结
**和普通右键**
全读它，
否则一株走着的 Ancient
会以"去那儿"作答
种下一面旗并站着不动。

`Aroo` 自己
是那个必须在**两者**里出现、
穿相反两张脸的按钮
—— 一行、两个方向，
而 `NightElfAbilityFunc`
把这一对拼出来：

```
[Aroo]  Art=BTNRoot    Order=root      Tip="Root"     Buttonpos=3,2
        Unart=BTNUproot Unorder=unroot  Untip="Uproot" Unbuttonpos=3,2
```

一个 toggle 显示它**接下来**能做什么，
于是一株种下的 Ancient
穿 `un` 那一半
（BTNUproot、"Uproot"），
而一株走着的穿普通那一半。
那些 `Un*` 列现在被解析
（`AbilityDef.unIcon`/`unTip`/…）
—— 每对 Order/Unorder 带它们，
每个自动施法 toggle 的
开/关美术也带。

**过渡花 2.5 秒，
而 Ancient 在那期间两者皆非。**
`Aroo` 自己的 `Dur1` 这么说、
模型也为它创作了那一对动画。
姿态立刻翻
—— 从 `uprooted` 推导的一切
（活武器槽、走速、
模型显示哪一半）
得从一瞬起一致
—— 单位随后按动画自己的长度
被 **LOCKED**：
`SimUnit.morphT` 倒计它、
`castLocked` 全程拒指令、
`recomputeStats` 把速度归零。
没有这个锁
一株刚拔起的 Ancient
会在自己的 morph 里
滑过地面，
而一株种着的
在还没坐下时
就已是一栋建筑。

**一株种下、
队列里有任何东西的 Ancient
根本不能把自己拔起。**
WC3 在它训练或研究期间
把 Uproot 灰掉，
而 `SimWorld.rootRefusal`
是唯一说这点的
—— 卡读它以灰按钮、
`toggleRoot` 在行动前读它，
于是两者永不一致。
（它是"一株走着的 Ancient
队列被暂停而非取消"的镜像：
暂停只需覆盖已在进行的工作。）

**且它落得方正。**
WC3 里一栋建筑有**一个**朝向
（`bj_UNIT_FACING`、270°），
于是一株种下的 Ancient
不保留它恰在走的方向的任何东西：
它转回
`SimUnit.builtFacing`、
它被**升起**时的角度。
逐单位而非一个常数，
因为一张地图可把建筑放在任何角度、
而那是它应返回的。

**……且两个方向不是同一个**手势**。**
Uproot 是瞬时：
Ancient 在它所站处
把自己拽起来。
**Root 是一次摆放**
—— 按下它把恰是一个工人的
Build 按钮所交的东西
交给玩家，
完工建筑的剪影
骑在绿/红 footprint 网格上的光标，
而点击挑**工地**。
Ancient 随后走到那儿、
在上面落定。

所以 Root 是一条带目的地的指令
（`{kind:"rootat"}`、
`SimWorld.issueRootAt`）、
不是一个 toggle，
且它整体骑建造摆放机器：
`MapViewerScene.placement`
长出一个 `rootUnitId`，
而设了它时
点击跳过工人、
跳过价格、
并把指令下给 Ancient 自己。
工地被问两次
—— 一次在点击，
好让玩家被告诉
（"Unable to root there."、
游戏自己的 `Cantroot`），
再一次由 `toggleRoot` 在到达时，
因为一株以速度 40
走 500 单位的树
期间地面可能被占。

**每个工地都被走到、
包括它自己脚下那个。**
没有"够近了、现在种"的捷径，
而理由是捷径的触及
是一具身体的宽：
一座 Ancient of War 横跨 144，
于是*玩家实际瞄的
大部分地面*在它里面、
而树在点击上
就 snap 进扎根姿态
—— 这也意味着
一个想走扎根流程的玩家
得把 ghost 放得比本意更远。
`issueRootAt` 现在总下移动；
一个它已站在上面的工地
仅由 `issueMove` 拒绝
（`MOVE_MIN_DIST`），
那不是对**指令**的拒绝
—— 树只是下一 tick 就地扎根。

**且这次种下是一个手势、
不是一次跳。**
一次移动在距所瞄点
一具身体内停、
朝向它旅行的随便哪边；
一栋建筑得最终**在**它的工地上、
且与 base 齐（`builtFacing`）。
两者因此都摊在
过渡自己之上
（`SimUnit.rootSettle`、
`tickRootSettle`）：
最后一步和转身
在 `Aroo` 自己的 2.5 秒里
随扎根动画播完，
且两端被钉住、
好让时钟不能把一栋建筑
半路留在任何地方。
ubersplat 是唯一**不**等的
—— 它铺在 FOOTPRINT
落下的地方（`pathStamp`）、
即工地、
而非单位这一帧所到处。

两个容易弄错的细节。
玩家瞄用的网格
是 Ancient **抬起**的盖印
（`SimUnit.rootedStamp`）、
不是对寻路贴图的新读
—— 它们一致、
且这不能漂。
且到达容差
得含单位自己的 **RADIUS**：
一座 Ancient of War 横跨 144、
而一次瞄向点的走
停在约差一具身体处，
于是一次平的一格测试
每次丢掉指令、
树只是站在那儿。
（容差是让指令在走中**存活**的东西；
上面的落定是补上它留下的差。）

**两个状态是**一个**模型的两半**，
而显示哪半是
`SimUnit.altModel`
（`recomputeStats`：
种下 = alternate）。
Ancients 不带静态 `Animprops`，
于是没有别的东西会替它们选，
而映射与显然的猜测相反：
**普通**动画是行走形态
（`Walk` 没有 alternate 孪生
—— 只有拔起的 Ancient 走）、
`* Alternate` 那些
是种下的树。
这正是为什么训练姿态是
**"Stand Work Alternate"**：
一株 Ancient 只在种下时训练。
一个非 Ancient 的暗夜建筑
—— Chimaera Roost、
Hunter's Hall
—— 根本没有 alternate 一半、
径直播 "Stand Work"。
一株 Ancient 是**种着被建**的，
于是它的建造动画
也带 alternate props 被读
（`attachInstance`）：
TreeOfLife.mdx 根本没创作
普通 "Birth"、
只有 "Birth Alternate"，
而以类型的裸 props 读
它什么也没找到、
把一棵完工的树从地里放大出来。

那里面住着两个坑、
且两者都是只在屏上才看得见的那种：

* 一个到挑选器看它时
  名字仍说 "alternate" 的动画
  属于单位**不在**的那个形态。
  `applyAnimProps` 在
  alternate props 开着时
  重命名或清空它们，
  于是一个 props OFF 的
  未锚定 `/stand work/` 匹配
  找到种下树的工作姿态
  —— 那正是一株拔起的 Ancient
  走时播的、
  其队列仅仅被暂停。
  于是有 `AnimSet.standWork`、
  像它旁边的 carry/swim 变体
  一样按名字排除。
* **工作姿态得按 TOKENS 匹、
  而非按短语 "Stand Work."**
  Ancients 把它们的拼作
  `stand work alternate`；
  Tree of Life 把它的拼作
  `stand birth alternate work
  upgrade first second`。
  一次子串测试
  找到第一个、找不到第二个，
  这正是一株训练 Wisp
  或升着科技的 Tree of Life
  干脆保持它已在播的随便哪段动画的原因。
* **一个 state prop 是 EXCLUSIVE、
  而一个 tier prop 是 inclusive**，
  且 TreeOfLife.mdx
  是一个文件服务全部三个 tier，
  于是它的两个 stand
  带同样的 tier tokens：
  `Stand Upgrade First Second`
  和
  `Stand Alternate Upgrade
  First Second`。
  `isMine`
  是一个超集测试
  （"我的 tokens 全在"），
  这对 tier 是对的
  —— 一个
  `Birth Upgrade First Second third`
  服务三座塔
  —— 却把这两者
  都认给一株 Tree of Ages，
  于是它走着时
  在行走姿态与种下姿态间
  坐立不安。
  一段带我没有的 `alternate`
  的动画是另一形态的、
  不管它还带什么。
* **`Morph` 是一个形态
  用来**离开**该形态的动画。**
  "Morph Alternate"
  是种下的 Ancient 把根拽起；
  普通 "Morph"
  是走着的那个落回去。
  于是过渡
  从被移**出**的状态读，
  而新的 stand/work 组
  为被移**入**的状态建
  （`RtsController.applyFormAnims`）。
  两者都从目的地读，
  每个方向会播另一个的动画：
  一株 Ancient 在种下时
  可见地把自己拔根。

而它的**地面贴花**随它走。
ubersplat 是根留下的印，
于是它属于根所在处：
Ancient 拔起的那一刻被移走、
并在它种下的任何地方
重新画上
—— 一个新点，
因为种下吸附到 build 网格。
一株 Ancient 是游戏里唯一会动的建筑，
于是这是唯一一处
一张 splat 被重定位置，
且值得知道
一张**地图摆放**的 Ancient 的贴花
按其 `.doo` 下标、
而非其 sim id 键控，
且得按它被追踪所对的 id 找到
（mapViewer 的 `liftedSplats`）。

## 5. Moon Well 是一块电池

"Mana Battery"
是 `Ambt` 在
`AbilityData.slk` 里
自己的注释，
而这个词是精确的。
`emow` 持 300 蓝
（`manaN`）、
只在天黑后回满、
并把它有的倒给谁需要：

| 列 | 值 | 含义 |
| --- | --- | --- |
| `DataA1` | 2 | 每点**井**的蓝换的生命点 |
| `DataB1` | 0.5 | 每点井蓝换的蓝 |
| `DataC1` | 10 | **未花** —— 喝是一次爆发、见下 |
| `Area1` | 400 | 喝的人得多近 |
| `DataD1` / `DataE1` | 30 / 1 | **未花** —— 见下 |

生命与蓝之间的切分
是没有列陈述、
而每个暗夜玩家都知道的那部分：
一半花费被提供给各自，
而没人要的那一半
**溢进另一边**。
于是一个满血英雄
把一口井整份抽进它的蓝条，
而一个机械单位
什么也拿不到
（`targs1` 说 `organic`）。

**喝是**一步**。**
一个够到井的单位闪一下、
其条跳、
而井的蓝按那次花费掉
—— 它在一次交易里
拿走它能用的一切、
且只在井干时提前停。
一眼看出一口井
还剩不剩另一个单位的份
是这一种族被玩的大半，
而一份计量式的倾倒
读不出那个，
于是 `DataC1`
保持未读、
而非以每秒十蓝涓流出来。
花费仍在两端有界：
被喝的人能吸收的
（`(maxHp − hp) / DataA1` 加
`(maxMana − mana) / DataB1`，
以井自己的货币
好让两半可比）
和井还剩的。

`Rng1` = 99999
刻意不被用作射程。
一个"整张地图"的射程
是引擎从不拒绝指令的方式；
给喝设界的是 `Area1`，
而把 99999 当真
会让一口井隔图治疗。
一个被下令从远处井喝的单位
保留指令、
且走进去前什么也拿不到。

**你下令的是**喝的人**、
不是井。**
`Ambt` 是游戏里唯一一个
按钮在一个单位上、
而指令被给到另一个的技能：
你选中一个单位、右键一口 Moon Well
—— 你自己的或一个**盟友**的
—— 而那个单位走过去喝。
于是指令活在单位上
（`SimUnit.drinkWellId`、
一条 `{kind:"drink"}` QueuedOrder），
而井在喝者到达时读它。
它得是一条显式指令、
而非自动施法的副作用，
因为井附带自动施法**关**：
`emow` 的
`UnitAbilities.slk` `auto`
列是 `_`。
一个喝者被挑有三种方式、
按玩家意图跑的顺序
—— 井被手工瞄向的单位、
随后被右键到它上、
且已到达的谁、
然后（仅自动施法）
附近最需要的友方。

美术全在那一行、
一处所属一个模型
—— 而三者中只有两个是施法特效：

```
[Ambt]  Casterart  = …\NightElf\MoonWell\MoonWellCasterArt.mdl   在井上闪
        Specialart = …\Human\Heal\HealTarget.mdl                 在喝者上闪
        Effectart  = …\NightElf\MoonWell\MoonWellTarget.mdl      就是水。见下。
```

`Specialart` 是 Priest 自己的
Heal 模型不是搞混
—— 绿色治疗闪光
在一个喝着的单位上方
正是从它来，
而音效随之：
WC3 把 `HealTarget.wav`
留在那个模型自己的文件夹里，
那恰是 `playSpellSound`
从一个特效的美术解析出的东西。

### 盆里的水**就是**蓝条

`Effectart`
是一份五条清单，
而该行自己的注释
说那五条是什么：
"One for each normal race,
and a special one for demons
and their corrupted moon well."
那是一份**井**的清单、
不是喝者的。
`MoonWellTarget.mdl`
是一块涟漪蓝水的平六边形
—— 立在盆里的池
—— 而它的**高度就是井的蓝**。

那个高度是一个 **HEIGHT**、
且是引擎来设的：
没有动画可停播放头。
该模型是一根骨头
（"PoolSurface"）、
在平躺 z = 7.28 的
六个顶点上
**根本没有动画轨**；
它两个序列唯一动的
是一个全局序列上的贴图旋转
和 `ElderPond01` 发射器的漂移。
把它当作一条加载条读
（docs/loading-screens.md）
—— 沿 `Stand` 的蓝分数、
`timeScale` 0、`forced`
—— 因此什么也没动：
井在每一份蓝上都满溢。
那比 no-op 更糟，
因为冻住的时钟
把涟漪和粒子也停了；
两者都骑 `dt * timeScale`。

所以它根本不在一次施法上播。
它是建筑上一份常驻模型、
与 buff 美术骑同一个池
（`collectMoonWellWater`），
而变的是那张平面被**放**在哪：
在蓝分数上
于
`MOON_WELL_WATER_LIFT_DRY`
和 `MOON_WELL_WATER_LIFT`
之间线性，
于是一口满井漫溢、
一口抽干的露裸石、
而一口夜里回满的井
可见地爬升。
当作施法特效读，
水飞向喝了的人、
几秒后蒸发。

**一个量表不得透过迷雾被读。**
井一旦被探索、
自身保留它的影像
—— WC3 把你最后看见的东西
留在地上
—— 但这个模型的高度
是井的**活**蓝，
于是从那份记忆画它
会每秒、
且从地图对面
告诉你一个敌方暗夜
存了多少治疗、
以及恰在什么时候
一个单位刚喝过。
`collectMoonWellWater`
现在取对井的活视野
（`pointVisible`），
像别的一切会动的东西；
池自己收拾走、
而下一眼
以它真已到的随便哪一级重新填满。

两个摆放坑，
都看起来像"水不见了"：

* 它得以井为**中心、
  并被抬进盆里**、
  而非挂在一根骨头上。
  该模型在被放处之上
  带自己的高度，
  于是在单位脚边
  它坐在石头里
  —— 画了、且不可见。
  美术自己的答案是
  井的 `Sprite First Ref`，
  它在对的高度、
  但在**边沿**，
  于是骑它把池
  半放出岩石；
  `MOON_WELL_WATER_LIFT`
  是那个高度去掉偏移，
  且它是**量**出来的、
  而非读出来的，
  因为没有列陈述它。
  `MOON_WELL_WATER_LIFT_DRY`
  —— 斜坡的底
  —— 同样从几何量、
  而非凭眼：
  把 `MoonWell.mdx` 的身体
  沿池自己的 footprint
  笔直向下射线，
  而盆是一个 **DISH**，
  正中的石头在 z = 11.2、
  六边形边沿在 z ≈ 17.5，
  而一张平平面
  只能歇在一个碟子最浅的部分。
  减去池自己的 7.28 是 10
  —— 零蓝带走模型之前的
  最后一小摊。
* 参考高度是**建筑**的、
  不是地形的。
  一栋结构坐得比它所站地面高，
  于是它的水得随之升。

`DataE1` = 1
是与 Obsidian Statue
本就相同的 `Amb2`
（它是 0）
唯一不同的列，
在两者相异的同一处
—— 雕像在任何时辰回蓝、
而井不。
"Night-only regeneration"
是显然的读法。
"can restore mana"
（`Amb2` 的 `DataB` 是 0）也是。
两个同样好的读法不是一个读法，
于是井的夜规则
改为键在自己的技能行上、
并引到单位自己的 tooltip
（"Regenerates mana at night"、
`NightElfUnitStrings [emow]`）。
`DataD1` = 30
对雕像的 −1
同样未读。

非英雄回蓝
如今从
`UnitBalance.slk` 的 `regenMana`
来、
而非一个平常数
—— Sorceress 0.667、
Priest 0.72、
Spirit Walker 1、
Moon Well 1.5。
一个缺席的列
和一个被陈述的零
对解析器看着一样，
于是 0 意为"该行什么也没说"、
并回落到 `UNIT_MANA_REGEN`。

### 它完工前没有蓝

一栋仍在建的结构
没有蓝**也没有蓝条**
—— 一口你建了一半的 Moon Well
不是你能喝的一口。
通过把**上限**归零
而非当前值来扣住，
因为条是从上限画的：
留 `maxMana` 上去、
`mana` 在 0
会显示一条空蓝条、
而 WC3 根本不显示。

随完工建筑到的是
**`mana0`**、不是池。
那一列是一个真的逐类型数、
且对游戏 40 行
短于 `manaN`
—— 每个你得等的施法者：
一个 Priest 以 75/200 训练出、
一个 Sorceress 75、
一口 Moon Well 完工时
100/300（"Initial Mana: 100"，
Liquipedia）。

### Well Spring（`Rews`）

| 效果 | 值 | |
| --- | --- | --- |
| `rmnx` | 125 | 蓝上限，300 → 425 |
| `rmnr` | 0.52 | 每秒蓝，在井自己的 1.5 之上 |

升级里没有东西点名 Moon Well：
链接是反方向的，
从 `emow` 自己的
`upgrades` 列
（`Rews,Rgfo`），
这正是为什么整件事
经普通 `upgradesUsed` 路径走、
里面没有暗夜代码。

`rmnr` 是一个 **FLAT** 速率、
不是百分比，
尽管 tooltip 把它渲染为
`<Rews,base2,%>%`
—— Liquipedia 把它列为
"0.52 mana per second"、
且更好地解释了那个数从哪来：
多出的蓝本意
恰在一夜回满，
而 125 ÷ 240 秒夜 = 0.52。
（现补丁的 +100
以同一除法给它的 0.4167，
那就是核对。）

它已持有的蓝
随上限一起升
—— `recomputeStats`
穿过任何上限移动
保留一个单位的填充 **FRACTION**
—— 于是一口新升级的井
以 141.67 开局、
而非 100。
且夜规则覆盖整个速率、
升级包括在内：
一口白天涓流的井
会毁掉它所要升级的那个东西。

## 还没做

这一种族自己的清单上没有。
一个技能被**刻意**略去：

* **Wisp Healing（`Awhe`）
  在任何地方都没有数字，
  所以没建**（议题 #457）。
  它的按钮存在
  —— `NightElfAbilityFunc.txt`
  给美术
  （`BTNWispHealOn`/`Off`）、
  一个位置（2,2）、
  `Requires=Rewh`、
  `Targetart` `HealTarget.mdl`
  和 order
  `wispheal`/`wisphealon`/
  `wisphealoff`，
  而 `NightElfAbilityStrings.txt`
  给名字 "Heal" 和热键 L
  —— 但从 1.07 到 3.0.1
  的**任何**构建里
  都没有 `AbilityData.slk` 行、
  也没有 `Rewh` 升级行
  （核对了 Reforged 2.0.4
  和 3.0.1、
  两个 edition 的数据集），
  且 1.29.2 归档里
  97 张战役与情景地图、
  以及
  `Campaigns\DemoCampaign.w3n`，
  没有一个带它的对象、
  或在脚本里点名
  `Awhe`、`Rewh` 或 `wispheal`。
  没有治疗量、成本、
  冷却、射程或目标清单可读，
  建出来的任何东西都会是发明，
  于是它保持为一个
  数据从不索求的按钮。

（曾在这份清单上、
如今完成：
sim 里的 2.5 s
root/uproot 过渡
（`ROOT_MORPH_TIME`、
`Aroo` `Dur1`）、
一株拔起 Ancient 的
Heavy 护甲
（`Aroo` DataD、
议题 #356）、
Ultravision、
Tree of Life 的 `Atol`、
和来自 `Rep1`/`Rep2` 的
修理速率。）

## Moon Well 得被 **ARMED**，
而 Burrow 按它的技能 code 被问

两个 bug
都来自把一栋暗夜建筑
当作别的东西对待，
且两者都让这一种族
付了很大代价：

- **`Ambt` 在 Computer+ 的
  `HAND_AUTOCAST` 清单上**
  —— 那份 plus/casting.ts
  刻意不替自己打开的
  自动施法短清单
  —— 这把决定留给军队管理器，
  而军队管理器从不做它。
  于是一个暗夜电脑的井
  只倒给它明确走过去的单位。
  `ComputerPlusAi.wellPass`
  现在 arm 它拥有的
  每个补充者。
- **Entangled Gold Mine
  有一个 `garrisonCap`**
  （`Aegm` Car1 = 5），
  于是任何问
  "这栋建筑有没有货舱"
  而非"这是不是一个 Orc Burrow"
  （`Abun`）的代码
  都会把它捡起。
  Computer+ 的 burrow pass 就这么做了，
  且每次军队 pass
  把整队矿工**收兵**
  —— wisps 整局
  每两三秒
  进出它们自己的金矿。
  问舱自己的技能 code；
  见 [`computer-plus.md`](computer-plus.md)。
