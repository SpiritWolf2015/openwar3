# Computer+ —— 改良版 melee AI

[English](../computer-plus.md) | 简体中文

> 在动 [`src/ai/plus/`](../../src/ai/plus/)、Advanced Options 面板的 Computer+ 开关、
> 或 Gameplay 面板的 "Use Computer+ as default AI" 之前先读本文。Issue #124。
>
> 它的兄弟是 [`melee-ai.md`](melee-ai.md) —— 暴雪自己的 melee AI，本作不替换、不改动它，
> 也不与它共享一行状态。

Warcraft III 随包一个 melee computer，而**我们运行它**：四份 JASS 脚本架在一个 JASS 库上，
出自玩家自己的安装，跑在约 150 个引擎 native 上
（[`melee-ai.md`](melee-ai.md)）。它是参照，也是 —— 按 2002
年以来每一份说法、包括 issue #124 的 —— 一个 *不愉快的首个对手*：easy computer 照样扩张、
照样造塔、照样堆兵、照样跑一套新手答不上来的建造顺序。

## 它的名字

一个 Computer+ 座位用一个编出来的名字出场：`AI_` 加上过滤器自己的双词名字
（`makeName`，一个无名的 LAN 玩家拿到的那个）："AI_WarmTheory"，而不是 "Computer+ (Normal)"
—— 开发者的要求。它只在**一次**地方摇出，即对局 config 被构造之处
（[`src/ui/aiNames.ts`](../../src/ui/aiNames.ts) 的 `nameComputerPlus`，由 Custom Game 屏、
LAN 主机的 `buildStart` 和 dev boot 调用），并作为 slot 的 `playerName` 随行
（LAN `start` 时作为 slot 的 `name`）。`playerLabels` 读它，于是加载屏的名册、owner 行、
聊天和 `GetPlayerName` 说的是同一个名字。经典 computer 保留它的大厅标签，
**地图**把座位定为 computer 的也一样（大厅里那行灰色、锁住的座位，比如 Test of Balance 的
敌方一侧）：它按 Computer+ 关掉时该有的名字命名。

## 它是一个 MELEE 玩家，在自定义地图上它不玩

Computer+ 从头到尾是一个 melee 玩家：建造顺序、扩张时钟、tier-up 阶梯、一波在另一个玩家的
城镇出发的兵、按一支队伍定价的 creep 营地。一张 CUSTOM 地图没有这些可供意指的东西 ——
它的 "computer" 是地图自己的 trigger 把那个座位做成什么就是什么 —— 于是坐在那里的一个
Computer+ 整局在造一座没人要的基地，而每条读 tech tree 或起始位置的规则都在读一个并不
存在的 melee 形状。

所以 `RtsController.startMeleeAIFor` 拒绝它：在一张 w3i melee flag 清掉的地图上，一个被大厅
标为 Computer+ 的座位改拿**暴雪自己的 AI**，那正是这样一张地图所针对写的、也是真实客户端会
放在那里的东西。Advanced Options 开关是一个 melee 设置，而它在那里就不再是。每局在日志里
说一次，于是勾了框却看着经典 AI 玩的玩家不必猜。

一章 CAMPAIGN 直接拒绝它，不管 melee flag：一章的 computer 永远是暴雪的 —— 该章自己的
`.ai` 脚本（docs/melee-ai.md "Campaign chapters"），或某章若曾要过的种族脚本。
`prepareMeleeAI` 被告知这局是战役（`MeleeConfig.campaign`），把每个座位的 `plus` 清掉，
`startMeleeAIFor` 在座位处再次检查 `campaignMatch`。一章的 config 今天不设 `aiPlus`
（main.ts `campaignConfig`），所以这是一条规则而非 config 的偶然：没有偏好、大厅或 dev boot
能把 Computer+ 放到一个任务背后。决定本身是 [`src/game/aiSeating.ts`](../../src/game/aiSeating.ts)
里的两个纯函数 —— `armAiSeats`（对局 armed 时清 flag 的那个）和 `pickAi`（在座位处再次拒绝，
哪怕一章的 w3i 设了 melee flag）—— 而 `tools/tests/ai-seating-test.cjs` 把每道守卫**各自**钉住，
于是谁也不能悄悄变成唯一那道。也在 Orc03 上实时核对过：把 `plus` 强加到一个座位、并向
`startMeleeAIFor` 要 `human.ai`，暴雪的 AI 接了它。

### ……除了 ALTERED MELEE 地图

一张自己的脚本跑完 WHOLE Melee Initialization 的自定义地图 —— 一张 melee 地图的 init trigger
所发出的全部八个 `Melee*` 调用，含 `MeleeStartingAI`（`world/mapKind.ts` 的 `runsMeleeInit`）
—— 用 melee 库自己搭起一局 melee，Computer+ 玩它（`AiMatch.alteredMelee`，从
`MapViewerScene.beginMatch` 传入）。全随机 "ATR" 地图就是这一类：它们 w3i melee flag 清掉，
可它们是一局 melee 游戏加一条规则（由 trigger 从每个祭坛出一个随机英雄）。扫过安装里每张地图，
四张 ATR 地图和一张测试地图跑全八个，(4)Monolith 跑五个、没有 scenario 超过一个，于是
ALL eight 就是那条线 —— Monolith 的 creep 玩家和每个 scenario 保留暴雪的 AI。一章战役不管它
脚本跑了什么都拒绝它。这样一张地图仍读 CUSTOM data set（docs/editions.md）：它的 flag 说明它
在哪套表上玩，而那不是这条规则该挪的。

**祭坛自己的兜底**（`ComputerPlusAi.settleHeroSlots`，每个难度）才让一张 ATR 地图可玩。
它们的祭坛训练三个 PLACEHOLDER 而不是英雄 —— 在 (2)SunhoofMesa_v1.4_ATR 上是 `h001`，
然后 `h000`、然后 `h002`，基于 Peasant 的单位、各自被上一个经 `SetPlayerTechMaxAllowed`
启用 —— 而地图的 trigger 把训练出的那个换成 24 个英雄里随机一个。一个英雄槽点名一个 TYPE
（`pickHeroes`），而每个英雄行按那个 type 数它，于是不死要的 Death Knight 从来不在祭坛上、
那一行整局站在阶梯顶上。两条规则，在每次建造 pass 之前跑在计划前头：

- 一个我们**不在任何槽里**的英雄被 ADOPT 进第一个我们没有英雄的槽（活的、死的、或正从
  祭坛回来的）—— 地图用一个 placeholder 做出来的东西成为那个槽的英雄，被计数、复活
  （`reviveFirst`）、并按它能学的任何东西点技能（`AiPlayer.spendSkillPoints`）。
- 一个其英雄拿不到的槽 —— 本族祭坛不训练它、我们也没有任何祭坛训练它，没有 Tavern 卖它，
  或地图把它撤了（`maxAllowed` 0）—— 从 AI 自己的流里训练祭坛自己列表上、地图仍允许的一个
  RANDOM 条目。在一张 stock 地图上计划好的英雄总在列表上，这个从不触发。

在 Sunhoof Mesa 上实时核对：Normal 派出它的两个随机英雄（Dark Ranger，然后 Warden），
Insane 派出三个；座位 0 的人一个都没收到（那用了 `Interpreter.withTrigger` 里的
`GetTriggerPlayer` 修复 —— 在它之前，computer 的祭坛造出的每个英雄都被交给 Player 0）。

三张**确实**有 Computer+ 的自定义地图坐在完全不同的地方、不受此影响 —— **Extreme Candy War**
经 `startCandyWarAI`、**WarChasers** 经 `startWarChasersAI**、**Azeroth Grand Prix** 经
`startGrandPrixAI`，各有自己的 AI 对象和只为那一张地图的规则（docs/candy-war-ai.md、
docs/warchasers-ai.md、docs/grand-prix-ai.md）。没有一个经过 `StartMeleeAI`，因为一个
scenario 一点 melee 库都不跑。

**Computer+ 是坐在同一套操控前的第二个玩家。** 不是第一个上面的难度滑块：不同的策略层、
不同的军队管理器、不同的技能选择器和不同的一套礼节，由 Advanced Options 里的一个勾选框
按槽安放。

#### 雇佣兵是那里军队的一部分

在一张 altered melee 地图上，Computer+ 从地图自己一侧的 Mercenary Camp 雇它军队的一部分
（`mercSupplyPass`，每个难度），如 ATR 玩家所为。地图就是为此搭的：0:00 时每个营地都被地图
自己的 `n00A` 替换（`nmer` 的一份拷贝，其 stock 列表清空），其货架十格、每个 creep LEVEL
一格，在地图的时钟上各自变成该等级的一个随机 creep（1:00 出 1 级 … 25:00 出 10 级，
`Replace_Dummy` trigger）。占位者是 Chicken 且没有武器，那正是让 AI 不碰它们的东西（`mercWare`）。

- **哪个营地：** 比任何其他玩家的起始位置都更靠近我们起始位置，且只在其守卫死后
  （`campHealthAt`，结束一次 creep run 的那个读数）。清掉它是普通的 creeping。
- **什么：** 货架上合身的最高等级士兵，平手随机。
- **多少：** 雇佣兵最多占活军队上限的 `MERC_SHARE`（三分之一）**叠在它之上**，从不超过空余
  supply，并且用高于 `PlusProfile.mercReserve`（400 / 250 / 150）的金子买 —— 建造阶梯对银行
  有第一调用权。
- **怎么：** 一个 PEON 走到柜台（`AiPlayer.hireFromShop`，Tavern 英雄的差事，于是两者共用一个
  跑腿且英雄雇佣优先）。不只是随便一个工人：被挑作跑腿的 Ghoul 会被军队自己的命令带走、
  雇佣永不落地。

一个营地被它自己的 id **或**由地图自定义类型所源自的 stock id 认出（`UnitDef.baseId`），
而它的货架被 LIVE 读取（`shopWaresOf`），绝不由类型的 `Sellunits` 读 —— 两者都是为什么
Insane 的"清营地后雇佣"（`mercPass`）现在在那里也工作。

## AMAI 贡献了什么，以及没贡献什么

[AMAI](https://github.com/SMUnlimited/AMAI) 是 issue #124 点名的参照，且诚实交代从它拿了什么
很要紧 —— 它是 **GPL**、且作为 JASS 随一张地图发布，于是 [`AGENTS.md`](../../AGENTS.md) 里
的长期规则适用：*study, don't lift*。它被读过；什么都没抄。没有 AMAI 代码、没有 AMAI 数字。

它的两个**形状**在这里，且两者都是想法而非数据：

* **一个种族是一张带权重的具名 build 表，且每个 build 拥有自己的扩张时钟。** AMAI 的
  `TFT/<Race>/Strategy.txt` 是这一点可读之处 —— 每个策略一行（"I'm going gryphon riders"、
  "I'm going mass crypt fiends"），各带其关键单位、目标的 tier、一个 roll 权重、以及一对
  `expansion time` / `second expansion time`。最后一列是值得拿走的洞见：*什么时候拿第二个矿
  是建造顺序的一部分*，不是玩家有多好的一个属性。我们的 `PlusStrategy` 就是那个想法，配我们
  自己的 build 和时序。
* **一个被打败的 AI 说出来并离开** —— 而 issue #124 明确要求我们*不要*抄的那一件、
  它出门时拆自己基地，就是下面那一节。

它的两个想法被刻意拒绝：

* **个性档。** AMAI 的 `TFT/Profiles.txt` 给每个 bot 一个名字、一个嘲讽率和一个投降值
  （Hunter、Crazy_Rusher、Xerox…）。Issue #124 用明话把整个想法排除。一个 Computer+ 玩家
  是匿名的：build 决定打法，没有东西决定个性。
* **中期策略切换。** 见下。

有一处我们走得更远：AMAI 手工点名每个策略的关键建筑，那可能与策略实际要求的单位不一致。
这里一个策略只点名单位和权重，它的建筑和升级是派生的 —— 一个 build 不可能与自己不一致。

## 一段话的形状

| 层 | 经典 melee AI | Computer+ |
| --- | --- | --- |
| 策略 | 四份转录脚本，各一套建造顺序 | ONE build routine 架在每种族一张 NAMED BUILDS 表上，每局掷一次（[`plan.ts`](../../src/ai/plus/plan.ts)、[`races.ts`](../../src/ai/plus/races.ts)） |
| 应对 | 无 | 从游戏自己的伤害表读侦察到的敌方构成（[`counter.ts`](../../src/ai/plus/counter.ts)） |
| 难度 | 散在五个文件里的 40 个 `!= MELEE_NEWBIE` 守卫，加两个引擎作弊 | 一张表，[`profile.ts`](../../src/ai/plus/profile.ts) |
| 军队 | `common.ai` 的 captain：一份点名册，一次一波 | 一个组，在生产处按 food 封顶，带 defend/attack/retreat 状态 |
| 技能 | 一个 Hive 帖，转录（[`casting.ts`](../../src/ai/casting.ts)） | 角色 + 优先级阶梯 + 目标价值（[`plus/casting.ts`](../../src/ai/plus/casting.ts)） |
| 物品 | 无 | **造一座商店**、从它买、按它带的按钮 |
| 礼节 | 无 | glhf、gg，然后它离开 |
| 库 / native | [`aiPlayer.ts`](../../src/ai/aiPlayer.ts) | **同一个文件** |

最后一行是要紧的那行。`AiPlayer` 是普查、build 数组、`OneBuildLoop` 的黄金优先级、结构摆放、
采集计划、城镇记账和英雄技能 —— 没有一个*是*策略，全都是两个 AI 都需要的，且全是暴雪自己的
设计。Computer+ 保留它并替换它上面的一切。

## 它不作弊

经典 INSANE computer 恰好拿两样东西，而两样都不是技术：

* 它工人每趟背回家的货被**付两次**（`INSANE_HARVEST_FACTOR`）；
* 它**无视战争迷雾**（`AiPlayer.knows`）。

Computer+ 在**任何难度**两样都不拿。`ComputerPlusAi.add` 设 `AiPlayer.bypassFog = false`，
而 `RtsController.startMeleeAIFor` 对一个 Computer+ 座位在采集加成之前就返回。它三档之间
的每个差别都是 `PlusProfile` 里的一个数字，而那些数字每一个都是*人*会变的东西。

那也是为什么 Computer+ 有一个 **scout** 而经典 AI 没有：没有雾作弊，把一个工人走过敌方基地
是它能得知一次扩张的唯一途径（`AiPlayer.enemyExpansion` 门控在 `knows` 上）。一个工人、
一趟巡游，死了绝不补。

### 巡游的是敌方 START LOCATIONS

`scoutWaypoint`。在围绕**最近敌人的起始位置**、半径 `SCOUT_STANDOFF`（1000）的环上三个停点，
从 scout 已经来的那一侧起步、由 `SCOUT_ARC` 向两侧各迈一步 —— 然后是**其它敌方起始位置**，
各自以同样方式站开，然后回家。

那句话里的每个名词曾经都是别的东西，而每一个都是 scout 死掉的一种方式。

- **环心是一个 START LOCATION，不是 `enemyBase()`。** `enemyBase()` 交回离*我们*家最近的敌方
  结构 —— 它们基地的近**边缘**、或一座对着我们立起的塔 —— 于是绕它画的环是绕门槛画的环：
  在我们自己方位上的停点确实在外，而它旁边两个离一座边缘建筑 1000、因此深深**在**基地里。
  那就是"scout 走得太深然后死了"，而且是几何而非调参。一个起始位置不移动、也不依赖敌人建了
  什么。读它们不是雾绕过 —— 是 `AiPlayer.knows` 已为敌方主矿陈述的同样豁免
  （*"every melee player is handed the start locations — that is what a melee map's start
  locations ARE"*），以 `PlusHost.startLocations` 接进来。
- **后面的几段是起始位置而不再是 GOLD MINES。** 一张 melee 地图的矿*每个*都**有守卫**，
  于是巡游以前以把一个孤独工人瞄向一个 creep 营地收尾 —— `standOff` 不让它一路走进去，
  可一段其全部目的就是靠近营地的路，就是一段站在营地边缘的路。它们也不是 scout 所*为*的
  东西：一个人想从第一个工人得到的是对手的基地，而在一张 melee 地图上那恰好就是起始位置。
  扩张反正从同一次走路上读出 —— 一座敌方大厅站在地图许诺没人的地方，正是 `enemyExpansion`
  所找的，而两个起始位置之间的路线经过它们之间的地面。
- **`SCOUT_ARC` 是 0.7 rad（约 40°），不是 1.1。** 相隔 63° 的三个停点跨 126°，那不是从三面
  看一眼 —— 那是一圈，而一个 melee 主基地坐在只有一条坡道的高台上，于是从一个停点走到下一个
  被寻路器直接路由回它正站开的那个基地里。
- **`SCOUT_STANDOFF` 是对真实视野半径量的。** 一个工人白天看 **800**、夜晚 600
  （`UnitBalance.slk` 的 `sight`/`nsight`；Wisp 1000/750）—— *不是*本文件早先一条注释所称的
  1400。一个 melee 主基地的建筑 sprawl 到离大厅约 600-1000，于是从 1000 处 scout 站在 sprawl
  边缘、近半在其自己眼里，而 tech 从它能看见的建筑读，而非从它够不到的大厅读。

把第一段瞄向城镇中心 —— 最初版本所做的 —— 让一个孤独工人穿前门、过塔、走进军队：它死了，
`scoutDone` 锁上因为没人跟进一个没回来的 scout，而那一次走路就是这个 AI 对地图所学的一切。

### 它在第一道擦伤时就跑

再好的几何也盖不住这一条，而它是"它走得太深然后死了"的另一半：站开环说的是 scout *打算*
站在哪，而一支走出来迎它的军队、或一座它看着时立起的塔，说的是它实际在哪。于是两条规则
当场结束巡游，都在 `scoutPass` 里：

- **它的生命掉了。** 从上一 pass 起 HP 下降读出，而不是从一次伤害事件 —— *"我是不是在被射"*
  是命令系统答不出、而一次比较能答的问题。剩下可看的比这个工人贱，而一个带伤走回家的 scout
  已经交付了它进来路上看见的一切。
- **一个 PLAYER 的武装单位在 `SCOUT_DANGER`（700）内。** 走出来迎它的敌方军队、它看着时
  立起的一座塔。工人和无武装建筑不是威胁，否则巡游会在它看见的第一座 Farm 上自我放弃。
  700 恰好在一个工人自己白天视野之内，于是规则在 scout 真能看见的东西上触发；它仍门控在
  `knows` 上，好让以后改半径不能悄悄把它变成雾绕过。

  **这里刻意不问 CREEP**，把它们留着会让整个巡游毫无意义。一张 melee 地图的营地恰好坐在
  两个基地之间的地面上，`safeLeg` 给它们 900 的余量但交回的是它的 *best attempt* 而非保证，
  而 700 的尽力结果是极普通的 —— 于是 scout 在它路过的第一个营地就掉头，每局如此、通常在
  它看见任何东西之前。Creep 已经有对的两条规则：余量把路线绕成弧、每秒重问两次，而若有一个
  真的获取了 scout，它的生命掉、第一条规则送它回家。这条规则所*为*的是没有任何余量能算出来
  的东西 —— 一支军队，它选择了在那里。

两者都**只在 scout 已离家之后**（`TOWN_RADIUS`）问，而这个子句不是细节：结束巡游会锁
`scoutDone`（`release`，在 src/ai/plus/index.ts），于是第六十秒站在我们自己基地里的一波 rush
否则会在工人迈出一步之前就结束整局的侦察。在家被射是 `defendPass` 的事、不是巡游的 ——
巡游还没开始。

### ……而且它在自己的时钟上被思考

`SCOUT_PERIOD`（0.5 秒），不是 `armyPeriod`。这个 pass 以前跑在 `armyPass` 里，而那个周期是
难度的*反应*时间：Easy 三秒、Normal 1.5。一个工人每秒走 190-350，于是 Easy 上路线每走
600-1000 单位才被重问一次 —— **比 `CREEP_BERTH` 本身还宽**。绕营地的每道弧被决定一次、
然后盲目走完，那大半就是"它有时还是会惹上 creep 营地"：余量从没错，只是 scout 穿过它时
没有被重问。一个单位和一次距离检查便宜到任何难度都能每秒问两次，而且难度本就不该管它 ——
一个 easy computer 对一次*攻击*反应慢；它不是更常走进树林。

### 走回家是一段 LEG，不是一道临别命令

`headHome` / `release`。巡游以前以朝家发一次 `safeStep` 并在同一行锁 `scoutDone` 结束，
而两半以同样方式都错了 —— 巡游在 scout 还整张地图要穿的那一刻停止被管理：

- **`safeStep` 交回的是一个 *step*，不是一个目的地。** 当营地在路上时，那个 step 是从回家连线
  上*侧向*抛出的一个绕行 waypoint。于是 scout 被释放时带的命令从来不是"回家"：是"走到地图
  中间的一个点"，而那正是工人停下、采集计划找到它的地方。那就是 *"they came back and started
  chopping miles from the hall"* —— scout 根本没回来。
- **没有东西重问路线。** *出去*的路每秒两次绕营地成弧，*回来*的路是一条穿过它们的直线。
  那就是 *"scouts don't avoid creeps on the way home"*，而且是更贵的那个方向：出去路上死的
  scout 至少看过了。

所以走回家是与别的一样的一段 leg。scout 保持 `held`（经济不许在半张地图外把一个工人重新
派活），那个 step 每 `SCOUT_PERIOD` 经同一套 `safeLeg` 弧重新瞄准，而 `release` 把工人交回
站在它自己的大厅 —— 采集计划擅长安放它的地方。这段 leg 需要两个出去那些不需要的细节：

- **到达只按距离量**，不按 `lookedAt`。看一个地方和到它是不同问题：`lookedAt` 把
  *"下一个安全 step 是无"* 算作到达，那对一段其全部目的就是看的 leg 正确，对这一段是灾难性的
  —— 它会在一个营地第一次挡在它与基地之间时把工人释放到旷野。
- **creep veto 不适用**，且必须不。拒绝 step 只在有下一段 leg 可落时才终止；回家路上没有，
  于是拒绝意味着根本不动 —— 而位置里什么都没变，因为 scout 站着不动、守卫营地也站着不动，
  于是同一个拒绝被永远重新决定。那就是 *"all the scouts froze in the middle of the map"*，
  而卡住看门狗救不了它：它注销一个 waypoint，而 waypoint 从来不是问题。在走过营地和站在旷野
  直到对局结束之间，一个玩家走过营地 —— 下面的后退是让这诚实的东西，而若它挨一下，撤退规则
  已经指着家。
- **一个"无"的 step 不是命令。** `standOff` 把一个本身就在 creep 余量内的目标钳回
  *"不要动"*，那对一段其全部目的就是靠近那个目标的 leg 是诚实的 —— 当一个营地停在我们自己
  基地附近时，它对 HOME 也是答案。那段走路于是被命令到它已站着的点、立刻完成、下一 pass
  一模一样地重新决定。在 `SCOUT_STRIDE`（64）之下，命令改为直接瞄向大厅，由寻路器处理。

两条撤退规则和 `SCOUT_TOUR` 期限全都经 `headHome`（幂等 —— 它走时每 pass 重新触发），
而 `SCOUT_HOME_BY`（60 秒、一次穿图，从*走路*开始而非从巡游开始量）是让工人在走路本身
失败时去它站着的地方的兜底。

### 派谁去

`freeWorker`：先**空闲**工人，然后一个伐木工，**金矿班组最后** —— 是一个偏好而非过滤器，
因为一个只有矿工的玩家仍要派一个。

它以前是"这个玩家拥有的第一个不在场外的工人"，带一条声称 scout 来自树林的注释。在三个种族上
那条注释因偶然而真：一个金矿工人在竖井里或在一座 Entangled Gold Mine 里，于是 `isOffField`
早已跳过它。**不死把它彻底打破。** 一个 Acolyte 哪儿都不去 —— 它在 Haunted Gold Mine（`Abgm`，
[undead](undead.md)）周围*露天*跪成一圈 —— 于是按那条规则的每个测试它都在场上，
而迭代顺序里第一个 Acolyte 就是 Acolyte 一号、五人班组的一员。巡游每局拿走不死整整五分之一
的收入，而**第六个** Acolyte —— 建造阶梯恰好为此训练的那个空闲（`SPARE_WORKERS`：
*"the one a player keeps out of the mine to put up buildings with and to send to go and look"*）
—— 整局站在基地里。`onGoldDuty` 是闭合它的东西，且它按不死的方式（`ringSlot`）以及所有
别人的方式问那个问题。

**而且 builder 不会随后把它要回去。** `AiPlayer.freeWorker` —— *另一个*，挑谁立一座结构的
—— 从不尊重 `captainHeld`，而 `applyHarvest` 一直尊重。那个洞与上面那个同形、出现在同一个
种族上：不死的空闲 Acolyte *既是* builder *又是* scout，于是巡游一开始用空闲而非矿工的那一刻，
build loop 就把 scout 从地图上拉回家去立一座 Ziggurat —— 被观察为 *"the Acolyte came home
before it had finished scouting"*。被把住的工人现在是"在场上"和"下了洞"之下的第三档，
仍是偏好而非禁令：一个每个工人都被说好了的玩家仍必须能建造。

**它绕着 creep 营地走，而不是穿过它们**（`safeLeg`）。一张 melee 地图的营地恰好坐在两个基地
之间的地面上，于是从家到敌人前门的直线通常穿过一个 —— scout 被获取、杀死、`scoutDone` 锁上，
而那次走路又成了 AI 所学的一切。路线每步重问，所以这不必是一条路径：它得是一个不进营地的
下一个 *step*，其余寻路器做。只有**还活着**的 creep 算 —— 清掉的营地就是地面。

它做三件事，而前两件是 scout 仍在出去路上死时余量所缺的：

- **一个营地是 CLUSTER，所以余量从它里面每个 creep 量**，绝不从营地中心。`CreepCamps` 把
  相隔 `CAMP_LINK`（600）以内的守卫岗连起来并交回它们的 *centroid*
  （[`minimapView.ts`](../../src/game/minimapView.ts)），于是一个六 creep 营地足有 1200 宽：
  绕中心的 `CREEP_BERTH`（900）让 scout 走到离近缘 creep **300** —— 在获取范围内，且离整个
  营地的一次 `CreepCallForHelp` 呼喊一声之遥。逐个问每个 creep，900 才是这个常量一直声称的
  那个余量。
- **余量是一个 AMBITION；`CREEP_PASS`（750）是要求。** 这个拆分正是两个数字的用途，而把它们
  并成一个正是让巡游随之崩掉的东西。`safeLeg` 交回它的 *best attempt* 而非保证，而对着 900
  "best" 出人意料经常低于 900 —— 弧边第二个营地、宽敞那侧一道悬崖。每道弧仍*为* 900 而画；
  那一道拿不到时，路线以 750 再问一次，那是容易得多的弧、且仍在一张 melee 营地所由构成的
  每个 creep 的注意之外。750 从游戏自己的表读出：`SimWorld.acquireRange` 给一个 creep 地图
  放置的 `targetAcquisition`、否则其武器的 `acquire`，而那一列跨 `UnitWeapons.slk` 全部是
  **510 行 500、142 行 600、24 行 650、21 行 700** —— 以上的全是攻城器械和塔，不是营地 creep。
- **一个本身就在营地内的目标被站开**，而不是走进去（`standOff`）。旧例程只看路线*经过*的
  营地 —— 目标之外的营地"不在路上" —— 而巡游后面几段是 **gold mines**，一张 melee 地图
  每一个都有守卫。它每局把 scout 瞄向坐在扩张点上那个营地的正中。（那些段现在是其它起始
  位置，没有东西守卫 —— 但这仍配占位置：一个其主人把营地圈进墙里的基地，与*军队*被派去的
  一个矿，是同一种情形。）`lookedAt` 把"下一个安全 step 是无"读作*到达*，于是 leg 在那里
  完成而不是拖到 `SCOUT_STUCK_AFTER` 注销它。
- **一个 waypoint 必须是 scout 能站的地方**（`standable`，由调用方从 sim 自己的寻路网格交进
  来 —— 地形的 `walkable` 与盖在其上的一切，**以及**地图边界的 `playable`，后者是单独一位、
  且别处都不设；见 [unplayable area](unplayable-area.md)）。没有它，几何很乐意把一个绕行
  干净地抛出世界边缘：它偏好的垂线由 *creep* 在哪一侧选出，那对哪一侧是 *map* 什么也没说。
  瞄向一个够不到的点，寻路器把单位走到它能到的最近东西 —— 而在一个被边界顶住的营地旁边，
  离"地图外"最近的东西正是营地站着的那条地。那就是那个回家路上**走进**边界营地、而不是
  走向自己 Tree of Life 的 Wisp。被拒的弧干脆不是候选；一个不剩时直线成立，而寻路器绕悬崖
  比一条垂线强得多。`backOffSpot` 问同一个问题且在答案为否时**扫掠** —— 同样距离、
  每次转二十度直到任一侧八十度，取第一个既 standable 又是改善的方位，并宁可放弃也不命令
  走进墙里。
- **然后它绕过去。** 余量内第一个 creep 被垂直于连线绕开、偏好它不在的那一侧；随后抛出量
  **一步步加宽、并把所得 leg 对每个 creep 重新量**，每个宽度两侧都试，因为一次固定推挤只
  清掉算出它的那个 creep，而错过中心的弧走进侧翼。scout 身后或目标之外的 creep 根本不在
  路上 —— 而一个已在 scout 所站之处的余量*之内*的被排除在绕行外，因为没有 waypoint 躲得开
  它，且留着它给每个候选打同样差的分、取消掉它本仍能绕过的那个营地周围的绕行。

**而且它从已经身处其中的东西里退出来**（`backOffSpot`）。这是余量从未覆盖的洞，值得说精确：
`safeLeg` *刻意*丢掉在 scout **所站之处**余量内的 creep —— 没有 waypoint 躲得开它们，留着它们
给每个候选打同样差的分并取消它本仍能绕过的营地周围的绕行。于是一个已经误入营地注意内的
scout 被交给一个按那个营地不存在算出的 step、径直走进它。那就是那个 *"hugged a creep camp
and died while returning home"* 的 Wisp，而它不是走回家的 bug —— 同一个洞在每段 leg 上。
一个玩家转身**走出去**，这个也是：远离余量内一切的 **pooled** 方位（pooled 而非最近，
否则夹在两个之间的 scout 在它们两个答案之间来回、哪儿都不去），远到按 `CREEP_BACKOFF`
  把最糟的那个清掉 —— 出去越过 `CREEP_BERTH`，在那时 `safeLeg` 又能看见营地并正确绕弧。
它在 `CREEP_PASS` 触发、在越过 `CREEP_BERTH` 时退出，而那个间隙是滞回：擦一下余量不是
紧急状况，否则 scout 会走出刚被交给的路线。被围时 pooled 抵消、没有*远离*可点名，于是它取
回家的方位：未必通畅，但是一个方向 —— 站着不动是唯一肯定错的事。

**而且只有到那时它才接受否 —— 靠 WAITING，而不是烧掉那段 leg。** 一个连 `CREEP_PASS`
都保不住的 step 是踏进营地注意的一步，scout 不迈它。

在那里把 **leg** 放弃 —— 最初所做的 —— 让整个巡游蒸发。scout 站着不动时位置里什么都没变，
于是紧接的下一 pass 在半秒后为*下一段* leg 重新决定同一个拒绝，整份行程约一秒半花完。
`SCOUT_STUCK_AFTER` 才是*"这个 waypoint 不会发生"*的正确答案：八秒无进展注销**一段** leg，
以一个巡游能活下来的速率。

即便八秒也只因上面两层搜索让走到这里变罕见才可忍，而那是最后一轮报告的教训。
一根杆在 900 时拒绝很常见，而被拒的 scout **站着不动** —— 从那里它唯一能发生的事就是看门狗
每隔八秒注销一段 leg 直到巡游没了。三段、二十四秒、一个从地图中间转身回家、什么都没看见的
computer。那同时是**剩下的两份报告**：*"standing still in the enemy base"* 的 Wisp 是在守卫
他们扩张点的营地旁做这件事，而 *"coming home half-way"* 的 Acolyte 是在两个基地之间的营地旁
做这件事。Orc 的路线上干脆没有营地，这就是为什么它的侦察看着没问题 —— 其中从来不是种族
之间的差异。

**一个 scout，且没人接替它。** `scoutDone` 在 scout 死的那一刻锁上。这曾短暂允许第二个
（*"a worker is 75 gold and the map is worth more than that"*），而第二个把同一趟巡游走进杀死
第一个的东西里 —— 于是 AI 付了两次、学了一次，账单落到最付不起的那个头上：**Wisp** 是一个
120 点生命的伐木工、其木头记在它站着的那棵树上（[night elf](night-elf.md)），于是暗夜精灵
把森林班组的三分之一丢给一次它已什么都没学到的走路，而它的木头停了。不再看一次所放弃的是
应对、扩张和 creeping 跑在一份更旧的读数上 —— 那正是 `EnemyMemory` 的用途，由队友的目击经
[scouting intelligence](#scouting-intelligence-the-team-scouts-once) 补充。

**而且巡游有期限**（`SCOUT_TOUR`，150 秒）。离开 `scoutPass` 的每条别的路都是一个 *event*
—— 它到了、它卡了、它死了 —— 于是一趟其事件干脆从不来的巡游会整局把一个工人扣在经济之外
而一无所获。期限写成 *"start walking home"* 而非一个特例，于是它像一趟完成的巡游一样回去干活
—— 而 `SCOUT_HOME_BY` 是那之下的兜底。

**而且停下的 scout 会被注意。** 巡游以前只在 *arrival* 上推进，而 `scoutPass` 在命令仍是
"move" 时提前返回 —— 于是一个被悬崖挡住、卡在建筑后、或被它幸存的 creep 掉头的工人整局站在
那里握着一条陈旧命令，而再没东西看它。`SCOUT_STUCK_AFTER`（8 秒移动少于
`SCOUT_PROGRESS`、300 单位）注销 waypoint 并取下一个，对最后*位置*量而非对命令 ——
"这条命令是不是陈旧了" 是没有任何命令能对自己回答的问题。

## 难度，以及每一档放弃什么

下面一切都在 [`profile.ts`](../../src/ai/plus/profile.ts)。**没有一样是 Warcraft III 的**
—— 安装里没有任何东西描述一个改良 AI，所以不像种族脚本（那里一个数字是暴雪的、除非注释
另说），这里每个值都是我们的。

| | Easy | Normal | Insane |
| --- | --- | --- | --- |
| build / army / spell pass | 3 s / 3 s / 2 s | 2 s / 1.5 s / 1 s | 1 s / 0.5 s / 0.35 s |
| 多久后注意到基地被攻击 | **15 s** | 10 s | 1 s |
| 进一场架多久后才施法 | 2.5 s | 1 s | 0 |
| 每镇工人 | 8 | 11 | 14 |
| 扩张 | **never** | 1，10 min 后 | 3，5 min 后 |
| **军队 food 上限** | **12** | 17（曾 30，然后 26、20、18 —— 见下），**25:00 解除** | 80（`UPKEEP_TIER2`） |
| 塔 | **0** | 1 | 4 |
| tier 2 的攻城单位 | **0** | 1 | 2 |
| 英雄 | 1 | 2 | 3 |
| 大厅 tier | **1** | 3 | 3 |
| 升级 rank | 1 | 2 | 3 |
| 动画取消 | 否 | 否 | **是** |
| 远程单位 stutter-step | 否 | 否 | **是** |
| 远程撤出者在 ARRIVAL 时归队；低于 15 % 的（英雄也算）回 HOME，22 % 时回来 | 否 | 否 | **是** |
| 远程单位先补掉触及范围内受伤的身体（`finishWounded`） | 否 | 否 | **是** |
| 近战英雄挥向它 REACH 得到的，绝不走向组里的施法者（`meleeHeroReach`） | 否 | 否 | **是** |
| orc 在野战门口、Shadow Hunter 身上重买两份 Healing Salve（`RACE_FIELD`） | 否 | 否 | **是** |
| 魔法高于 80 % 的英雄把药水让给低于 40 % 的（mana relay） | 否 | 否 | **是** |
| tier 2 一立起就冲 tier 3，研究扣住直到付清（`tier3Rush`） | 否 | 否 | **是** |
| 每个英雄一瓶 Potion of Lesser Invulnerability，近战优先（`invulnEach`） | 否 | 否 | **是** |
| 用驱散先杀敌方召唤物 | 否 | 否 | **是** |
| 首次进攻 | 7–10 min，按座掷 | 6–8 min，按座掷 | 2½–3 min，按座掷 |
| 成波的军队 food | 10 | 12（**25:00 起 30**） | 16，**每级大厅 +10**（26 / 36） |
| 波间静默（每波掷 ±25 %） | 150 s | 120 s（赢一场架后减半） | 30 s（赢一场架后减半） |
| **撤退后等整支军队** | **是**（`refill`） | 否 | 否 |
| **第一个 creep 营地** | 4 min —— **家附近两个绿营，然后永不** | 5 min，7 min 前只绿营，两次营间在家一分钟 | 1½ min，营地接营地 |
| 成 creeping 队伍的军队 food | 8 | 10 | 8 |
| 撤退被打崩的军队 | **否** | 35 % | 40 % |
| **把一个受伤单位走出战斗** | **否** | 25 % | 25 % |
| 集火 / creep / 袭扰工人 | 否 / 一点 / 否 | 否 / 是 / 否 | 是 / 是 / 是 |
| 它逛商店找的腰带格 | **0** | 2（有钱时 6） | 6 |
| 从商店扣下的金子 | — | 500 | 200 |
| 保有并补回一个 Town Portal | 否 | **是** | **是** |
| 造本族商店 | 否 | **是** | **是** |
| 多久后接受输局 | 35 s | 20 s | 12 s |
| 它用的技能角色 | heal、nuke、summon、morph | + panic、disable、buff | 全部九种 |
| **瞄准** | **最大的身体**（`naive`） | 一个单位**是什么**（`sound`） | + **技能是干什么的**（`expert`） |
| 施法点错 | 35 % | 15 % | 从不 |
| 英雄权重 | 0.3 | 0.7 | 1 |
| 能掷的 build | 仅 tier-1 | 全部 | 全部 |

**Insane 取消动画；其它把每个动画播完。** 每个 computer 的单位、以及每个 creep，在追击前都把
一击的后摇站完（`SimWorld.holdsBackswing`），因为游戏自己的 AI 从不把 follow-through 切断。
Insane 改像一个熟练玩家：它的座位在 `SimWorld.cancelsBackswing` 里（在 `startMeleeAIFor`
设置），于是一击发出去的那一刻它的单位就动出挥击、并在一个技能发出那一 tick 接下一条命令，
而不是站完 `castBackswing`。这不是作弊 —— 两者都是任何玩家为切断恢复所做的那一次点击。

它还让远程士兵 **stutter-step**（`PlusProfile.stutterStep`、plus/index.ts 里的 `stutterPass`，
几何在纯函数 `stutterAim`）：一个刚开火的单位用冷却走路 —— 远离近处攻击它的近战单位
（kite），或追一个正退出其射程的目标（绝不近于射程一半）—— 并在武器就绪前 `STUTTER_LEAD`
被放回攻击或 attack-move，那就是转身回来。剩余冷却少于 `STUTTER_MIN` 的不迈步，因为那时转身
会赔掉那一发。它每个 AI step 跑而非在军队时钟上，因为它按冷却定时。英雄留给施法者和腰带。

**Normal 被拉向 Easy。** 报告：从 Easy 到 Normal 的一步是 "quite a massive difference … not very
friendly for beginners" —— 而从表上读确实是，因为 Normal 上几乎每个旋钮都坐得离 Insane 的值
比离 Easy 的近。切的是初学者 FEELS 到的：军队上限（26 → 20，对 Easy 的 12；后来 17，
"just a little less"；然后回到 20、按 WHOLE army 数 —— `wholeArmyCeiling`，issue #210 ——
因为上限曾被按 mix 的每行花掉、后期在它旁边站着多达 31 food 的士兵；然后 18、现在 17 ——
每次被问就减一个 food）、第一波（准 5 min → 按座掷 6–8 min，于是一桌 Normal computer 也不再
同一 tick 出发）、波间隔（90 → 120 s）、英雄（从 4 min 而非 2½ 开始 creeping，那正是把带着
一腰带货水的 3–4 级英雄送进对一个 1 级 Easy 的第一场架的东西；两格腰带而非四格，且从商店
扣下 500 金而非 300）、以及基地（一座塔和一个攻城单位而非各两个，10 秒而非 6 秒才注意到
一次 raid）。让 Normal 成为一个不同 PLAYER 而非更大 Easy 的那些没动：两个英雄、tier 3、
一次扩张、把伤员走出战斗。

**Normal 到得了 tier 3。** 它以前停在 Keep，那是一个比读起来更大的 handicap：`techTier` 也是
哪些 *build* 可掷的过滤器（`rollStrategy`），于是一个 tier-2 上限把 Normal computer 关在它
种族大半张表之外 —— 没有 Knights、没有 Bears、没有 Frost Wyrms、没有 Tauren —— 让它永远只玩
两三种开局。一个 Normal 玩家到得了 tier 3；他们只是在上面花更久、且够不到整棵树，那正是
`upgradeRank`、`expandDelay` 和上面的时钟已经说的。**军队 food 上限**才是承载 issue #124 的
"no unit massing" 的东西，不是 tech 上限。

注意 creep 那一行，因为它是这张表里唯一一条曾是 *bug* 而非设置。`creeps: true` 以前并不产出
一个会 creep 的 computer：creeping 是 `pickTarget` 的一档，而 `pickTarget` 坐在 WAVE 门后面
—— `firstAttack`、`waveGap` 和 `attackFood` —— 于是一个 Normal computer 的第一个 creep 营地
在**五分钟**来，那时一个天梯玩家已有三个营地和 4 级英雄。Creeping 不是攻击：它是早期游戏的
另一种经济，它带英雄和几个士兵出门而非带一波，且它与英雄大约同时起步。于是有 `creepAt`
和 `creepFood`，是它自己的。

队伍也绝不缺 **captain**。一个 creep 营地是经验、而经验落在英雄上，于是 `squadHero` 门控这次
run，且英雄没了的那一刻 run 结束 —— 没有那个，军队独自 creep 下去、拿士兵换没人剩下来收的
经验。它也拒绝在一个低于 `CREEP_HEALTH` 的英雄上起步：在三分之一生命进营地是一个死英雄，
而一个死英雄是一张 melee 地图上最贵的东西。

### 哪个营地：队伍被 PRICED，不是按 food 量

另一半，是 [`plus/power.ts`](../../src/ai/plus/power.ts)。队伍*可以*走进哪个营地以前是军队
**food** 的五分之四对上一个营地 creep **level** 之和的比 —— 两种恰好都是数字的度量单位。
在三十 food 时那读作"14 到 24 之间的营地"，即橙和红，并把当时站着的随便什么送进它们：
一局真实对局以一个把三支不同队伍喂给同一个红营、根本没到过敌人的 Computer+ 玩家收场。

**营地颜色是游戏的，且它们就是整把尺子。** WC3 把 Neutral Hostile creep 聚成营地、按营地
等级之和给每个标一个彩点 —— 绿 1–9、黄/橙 10–19、红 20+（`game/minimapView.ts` 涂色的
同一张表）。一个营地已经用一个数字说明它有多难。必须被发明的只是每种颜色下一支军队得看起来
像什么，而那以单位陈述因为玩家就是这样想的：

**FOOD 不是一支军队所值**，那是第二个教训。第一版杆子说"十 food 的战士清一个橙营" —— 而
十 food 是四个 Grunt（16 dps、700 hp）或五个 Archer（11 dps、245 hp），是输给完全不同营地的
两支军队。所以一支队伍按它实际*能做*的来定价，那是开发者自己的建议：

> POWER = √ Σ (一个单位每秒伤害 × 它的**当前**生命)，× 英雄系数 `1 + 0.35 × level`

那是一个玩家看着一支军队做决定时估算的普通"有效生命 × 输出"数值。它以对的方式是二次的
—— 两倍军队是四倍 power —— 于是平方根把它放回可读的"军队规模"单位。当前生命而非最大是
开发者的 "current health must be taken into account"。算过的例子，用游戏自己的数字：

| 队伍 | power | 清得掉 |
| --- | --- | --- |
| 4 Grunts + 3 级英雄 | ≈ 434 | 橙 |
| 6 Footmen + 3 级英雄 | ≈ 319 | 橙，勉强 |
| 4 Archers + 3 级英雄 | ≈ 217 | 只绿 |
| 8 Grunts + 5 级英雄 | ≈ 822 | 红 |

杆子是 **power 120 / 英雄 1 级**（绿）、**280 / 1**（橙）和 **620 / 5**（红），
外加三档共用的 **75 % 组生命和 80 % 英雄生命**。橙和红依 "the AI is attacking orange creep
camps with very weak armies" 被*抬高*。

**绿色随后又降回来，150 → 120**，依相反的报告：*"it sits too long in its base while having a
decent army instead of creeping."* 150 不是一个绿营的代价，而是本局 FIRST 营地要走到所花的，
而没有人的开局队伍付得起 —— 一个英雄加三个 Footmen 定价 ≈ 148，一个英雄加三个 Ghoul
≈ 136，都被拒 —— 于是每个种族站在家等第四个士兵，而不死、其士兵是游戏里最弱的身体，
等得最久。它也与问那个问题的档不一致：Normal 上 `creepFood` 是 10，那*就是*一个英雄加三个
小士兵，于是一道门称那为队伍、另一道不称。一个绿营是 1–9 级之和 —— 两三个 3 级 creep ——
而一个英雄带后面几个士兵在真实游戏里就是清掉一个的东西。橙和红没随它动：出绿的阶梯是英雄
自己的等级，而一个绿营差不多就是一级。

**橙的 HERO LEVEL 随后也去掉，3 → 1**，依报告 *"big armies are staying in the base instead of
creeping orange camps — e.g. 1 hero + 8 grunts, and the hero is level 1"*。那支队伍定价
≈ 404、远超橙的 power 杆，而等级子句照样拒了它。那个子句是一个**鸡生蛋**：一张 melee 地图
上唯一给英雄升级的是营地，绿是出它的阶梯，而一张近营全是橙的地图 —— 多数都是，因为扩张矿
由橙守卫 —— 没有这样一级。于是英雄永远停在 1，`maxCampLevel` 从没交回超过 `CAMP_GREEN_MAX`，
而 `waveReady`（下）在同一等级上前十分钟也拒了攻击 —— 整个开局站在集结点。

它还是一次**重复计数**。`heroFactor` 已经给等级定价：同一支队伍在 1 级值 1.35 × 其士兵、
3 级值 2.05 ×，于是一个 1 级英雄得再带约半支军队才能清同一条杆。拒掉弱队伍的是它弱。
杆子现在以开发者自己的单位陈述 —— **约四个 Grunt** —— 且对一个有等级英雄得出近于旧数的结果：
4 Grunts + 1 级英雄 ≈ 286 清得掉、3 Grunts + 1 级英雄 ≈ 247 不行、4 Archers + 3 级英雄
≈ 217 仍不行。Red 保留 `hero: 5` 且不是同一个陷阱，因为橙*正是*到 5 级的阶梯、且现在任何
等级都够得到。

### 中断是与起步不同的问题

……而且杆子低得多。打到一半重问起步杆会在第一道擦伤上中止每次 run，因为一支队伍一旦开始
总是更弱。`fightLost` 问玩家所问的 —— *这是不是糟到该走？* —— 而答"是"有两条路：**组**
低于其生命 40 %，或 **captain** 低于 20 % *而它所打的仍有一半以上*。第二个子句正是阻止它
从一场几乎赢了的架里跑掉：一个 15 % 的英雄站在最后一条一丝血的 creep 上会补掉它，而同一个
英雄面对一整个新营地是一个死英雄。

"仍有一半以上" 对两类对手量得不同，因为它们自报的方式不同：一个 **creep 营地**是固定名册，
于是 `AiPlayer.campHealthAt` 直接量它；一个**玩家的军队**不是（它们死的单位干脆没了），
于是用同一个 `armyPower` 度量定价 —— 仍火力压过我们就是"仍健康"对对手而言的意思。
同一条规则服务两者，这就是为什么 `fightLost` 不叫 `creepLost`。

**而 Scroll of Town Portal 只在两者之一上花。** `ItemCtx.portalWorthIt` 在军队所逃离的是
creep 营地时为 false、是玩家时为 true：creep 不追、不跟你回家、两分钟后仍站在那里，于是一张
用来离开它的卷轴买几秒走路、随后在决定游戏的那一架里不在腰带上。

**英雄自己那层皮不是那条的例外 —— 它有自己低得多的杆。** 报告：AI *"should never use its
Scroll of Town Portal while fighting a creep camp"*，而它以前用，因为 `escape` 档里英雄那一半
在 `ESCAPE_HP`（40 %）触发、不管它在打什么。一个在营地里被磨的英雄在卷轴之前有两个更便宜的
答案，且两者早已存在：

* 它像任何别的伤员一样被**走出营地**（`pullPass`）—— 而在营地里英雄拿到卷轴以前所触发的
  那条杆（`pullBar` → `HERO_KILL_HP`）而非士兵的四分之一，因为撤出正是在那里*取代*卷轴的东西；
* 而若这场架本身已没了，`fightLost` 把队伍断开、它**走回家**。

剩下的是两者都够不到的情形：一个英雄已经低到走出这一步都完不成。那是 `LAST_RESORT_HP`
—— **8 %**，一个地板而非战术 —— 且它是唯一还在 creep 上花卷轴的东西。说明这一点的 flag 是
`ItemCtx.creeping`，而它刻意*不是* `portalWorthIt`：那一个是关于一次已被下令的撤退的问题，
因而在还没人放弃的每场架里都是 false，而英雄从队伍朝营地出发那一刻起就站在营地里。

一个从营地撤出的英雄也带自己的一对时钟（`HERO_PULL_HOLD`，hold 和 see-saw 守卫都是 20 秒）。
是士兵十秒外出的两倍，好让走回去不是走进它离开的那些打击；而守卫是同一个数而非
`PULL_BACK_AGAIN` 的四分之三分钟，因为一个仍在杆下归队的英雄必须能直接再走出去 ——
四十五秒锁定是英雄死在营地里握着一张用不了的卷轴，正是这次替换所取代的失败。

**最近的营地先。** `creepTarget` 把搜索半径一步步扩出去（3000 → 6000 → 整图）而非一次扫过，
于是队伍旁边的营地总在地图对面那个之前被取：一支在走路的队伍既不 creeping 也不防守。

`maxCampLevel` 把队伍变成一个上限、并恰如旧 food 数字那样交给 `GetCreepCamp`，于是 AI 仍取
它应付得来的**最近**营地而不是四处挑。选营地的两处（`creepNext` 起一次 run、`pickTarget` 给
没有更好主意的一波瞄准）问同一个函数，于是它们不可能意见不合 —— 它们曾不合，而那正是一支
`creepNext` 拒派的队伍如何片刻后照样被派出。

这些数字没有一个是 Warcraft III 的；它们所陈述所对的 *scale* 是。

### 一次 run 在 CAMP 死时结束 —— 不是在一个半径安静时

报告是 "**Computer+ stays on empty creep camps for ever, especially orange ones — they pretty
much stay frozen there**"，而它的全部就是一次 creep run 没有自己的结束条件。它按一次对一个点
的突击的方式结束：*有人站在目标 600 内（`atGoal`）且在 `CLEARED_RADIUS`（900）内没有敌对
东西*。两个完全普通的情形让这句话在余下对局里不可满足：

* **隔壁的营地。** 营地通过把守卫岗相隔 600 以内的 creep 连起来聚类（`CAMP_LINK`，
  `MiscGame` CreepCallForHelp），于是两个*不同*营地只需比那再远一点点 —— 舒舒服服在那波所问
  的 900 之内。邻居坐在它们自己 500 获取范围之外、没谁朝谁走：队伍既不打也不完，永远。
  那正是为什么在**橙**营上最糟 —— 它们是大而 sprawling 的那些，也是一张 melee 地图放在商店
  或扩张营地旁的那些。
* **一支停在 centroid 之前的队伍** —— 一个凹角里的营地、被 cohesion 规则把领队压在后面的
  卡住 captain —— 于是没有东西 ever 在 `atGoal` 所要的 600 内，不管营地死得多透。

一次 creep run 现在在它真正所关于的东西上结束：`campHealthAt(target) <= 0`，
`oppositionHealthy` 已用来给 run 定价的同一个固定名册度量，于是两者不可能意见不合。

### ……而且没有东西永远等

更深的错是那波**没有任何期限**，那是 `GATHER_PATIENCE` 在同一次走路另一端修好的错误。
任何组够不到的目标 —— 悬崖对面的营地、寻路器不肯路由到的目标、自己建筑背后的一个点 ——
把整支军队、含英雄、永久冻住。

`stalled` 是那只看门狗：组在 `PUSH_STUCK_AFTER`（20 秒）内没能把与目标的差距缩短
`PUSH_PROGRESS`（300），对组**在哪**量而非对它的命令 —— 因为"这条命令是不是陈旧了"是没有
命令能对自己回答的问题。一个**在打**的组不卡且重置时钟 —— 问单位自己的挥击
（`inCombat` / `targetId`，因为一次 attack-move 在*不改变*单位命令的情况下接战）而非问半径
里站着什么，因为对峙恰恰是附近有东西而没谁朝它走的情形。

一个在打的组重置时钟，而**"在打"是接触、不是接近**。它以前对活 `targetId` 答 true，
不成则对锚点 `COHESION_COMBAT` 内任何敌对东西答 true —— 而两者对一个 *standoff* 都真，
那正是这只看门狗要抓的东西。一支停在树线、被派去的营地在八百单位外隔着树的军队获取那些
creep（没有东西挡视线）、够不到、丢掉、半秒后再获取：`fighting` 每 pass 说 yes、时钟每 pass
重启，那波根本从未被注销。它现在读 `inCombat`（种在武器范围内、WC3 单位唯一会从中挥击的
状态）或一记在途挥击，那是 sim 自己在一击处记录的东西。什么都没丢 —— 一支*走*进一架的组
在缩短距离，于是下面的间隙本来就盖着它。

**Progress 是 GAP 在缩小，不是走过的地**，而这个区别就是看门狗的全部。它以前是走过的地，
而有一个情形走很多地却哪儿也没到：一个 captain 在目标和它被把住的身体之间来回摆
（见下 *The army moves as one body*）。它每 pass 动半屏，于是时钟永远重启、军队在同一段地图上
跟着它上下走完余下对局 —— 报告为 *"their captain is moving towards a spot and then goes back and
keeps being stuck on that loop while its army is trying to follow the captain"*。sim 自己的
`attackMoveStalled` 早已用同样的话学过这一课：*"a unit shuffling between two spots it can reach
covers plenty of ground and closes nothing"*。

`abandon` 随后注销目标、**记住它** —— 一个够不到的营地被避开 `CAMP_SHUN`（120 秒），
否则看门狗是一个循环而非决定：那波放弃、`massing` 要它应付得来的最近营地、拿回同一个、
再朝它走 —— 并**把队伍走回家**。

回家是试了两次的那部分。`abandon` 以前调 `endWave`，它把队伍丢进 `massing`，而 `massing` 的
集结点在队伍出城时是 **captain 自己的脚下**（`muster` → `afieldAt`；那正是让 creeping 成为
一趟巡游的东西）。在一支刚因哪儿也没去而被注销的队伍上，那是一个自己合上的陷阱：军队聚在它
离不开的那个点、`gathered` 因大家都站在上面而为真、从那里又选了一个营地、同一片地又挡路，
英雄带着停在它周围的军队在那条树线站到对局结束。注销 *objective* 什么也没做，而 *muster
point* 是卡住的英雄。所以一次 stall 撤退 —— `retreating` 给每个单位一道去 town hall 的移动
命令，那是队伍显然有路可达的地因为它从那里走出来过，而 `REGROUP_PATIENCE` 连那个也框住。
它的理由是它自己的（`"stuck"`），因为 `ItemCtx.portalWorthIt` 读那个字段、而一张 Scroll of
Town Portal 是用来离开一场架的、不是用来离开一次没走成的路。

### Insane 不在家等：ROAM

在它存在之前量过（Echo Isles 上实时 Insane 对局，2:00 后每 3 秒采样）：一支军队把时间的
**14–19 %** 花在家 massing 而无所事事 —— 没有它队伍能定价的营地，且太小不成波
（`attackFood` 16）。`PlusProfile.roam`（仅 Insane）把那份等待挪到 **MAP 上**：massing 时、
带一个适合 creep 的英雄（`creepAt`、`CREEP_HEALTH`、`creepFood`），集结点是基地 AHEAD 的
空闲金矿组成的一圈（`roamCircuit`）（900 内没有任何人的建筑、900 内没有活营地），
最近优先，每处 `ROAM_DWELL`（35 秒）—— 且**不是**它已清掉的营地，它以前包含它们、并被读作
"revisits camps (especially green ones) even after beating them and chilling/standing at them"
（绿色的是基地前方最近的地面、也是最先倒的）；一个都没有时，取朝敌人 `ROAM_SHARE` 路程处
的一个点、至多 `ROAM_OUT`。其它一切不变、只是从那里发生：一次 creep run 从队伍脚下出发、
一波在就绪时出发、遇上的敌方军队是 `contactPass` 的、而家里的威胁是 `defendPass` 的、在每种
模式之上。roaming 时 `b.afield` 为 true，于是在家的差事（购物、Ghoul 换班）等军队回家。
所有数字都是我们的。

"Ahead" 沿从我们大厅到他们的连线量：一个点在 15 % 到一半路之间合格（`ROAM_AHEAD_MIN`）。
第一版取"我们这一半"（离我们大厅比离他们的近），那也包含我们基地**背后**的一切 —— 报告为
一个 orc 的 Blademaster 和 Grunt "standing at the back of its base for a while"；一个英雄加一个
Grunt 恰好是 Insane 的八个 `creepFood`，于是 roam 是那支队伍做的第一件事。

而没有任何点可以在 creep 的 NOTICE 里、或越过一个：`ROAM_CAMP_CLEAR`（900）内没有活东西、
且从家出去的直线 `CREEP_PASS`（750）内没有东西，对每个活 creep（`liveCreeps`）量而非对营地
中心。兜底点朝家按 `ROAM_PULL_IN` 一点点拉回直到合格，且若永不合格就丢掉（队伍在家集结）。
在 Lost Temple 上报告为 "triggered the aggro of a red camp at the start of the game"：从上方基地
对左方基地，裸投影落在守卫 Goblin Laboratory 的 21 级 ogre 营地约 150 处，第一次 roam 把英雄
走进它。

### Insane 对大营地 HUNGRY

`PlusProfile.creepHunger`（Insane 1.2、别处 1 —— 我们的）做三件事，全在 plus/power.ts 和
`creepTarget`：它把队伍的定价乘到营地杆上（`maxCampLevel`）、让每个 `CREEP_REACH` 环以
`PREFER_MARGIN`（1.25）的余量**优先**要队伍清得掉的最难颜色（`preferredCampFloor` —— 于是
随军队和英雄成长，橙或红营地胜过旁边一个绿营，尽管隔壁营地仍胜过一段长走）、以及过了
`CREEP_UNTIL_LEVEL` 后只继续 creep **橙和红**营地、直到 `HUNGRY_UNTIL_LEVEL`（9），
而其它每个难度在那里会转去那波。报告：Insane *"don't seem too keen towards creeping orange
and red camps … especially as their armies and hero levels grow"*。

### ……而且它在清掉的 Mercenary Camp 雇人

`PlusProfile.mercChance`（Insane 0.5，我们的）：当一次 creep run 杀死守卫一个 Mercenary Camp
（`[nmer]`、`[nmr0]`…`[nmrf]`）的营地时，为那个营地掷一次（`mercRoll`），命中则在接下来
`MERC_WINDOW` 秒里雇它一两件非英雄货（`mercPass`）—— 中立货架上普通的 `train`，商店只在柜台
有单位时接受，恰如 `hireAtTavern` 雇一个英雄。不为它存钱：买不起就干脆不是这一次。

### 一波是 SETS OFF 的东西，不是存在的东西

*"the undead leaves its army at home and the hero goes out to creep by himself"* 的另一半，
而它根本不是一个种族的 bug —— 不死只是每局都撞上，因为它的士兵也是它的伐木工、因而是一支
惯常*不*站在集结点的军队。

`gathered` 有一个**期限**（`GATHER_PATIENCE`，12 秒）且必须有：没有一个，一个够不到集结点的
士兵会把整支军队、含英雄、永远扣在家。可它后面的规模门 —— `creepNext` 的 `creepFood`、
`waveReady` 的 `attackFood`、以及 `creepTarget` 给营地定价所对的队伍 —— 仍在数**队里的一切，
不管它恰好站在哪**。于是期限触发时，一个其 ghoul 在森林里的英雄读作*一个英雄加四个 ghoul*、
独自清掉八或十的 `creepFood`、并单独出发。

`mustered` 是修法且它是一行：队伍在地图上时是 captain 自己的脚下、在家时是家里的集结点
—— `muster` 把所有人送去的同一个点。`squadFood` 和 `creepForce` 都收它、且只数在它
`GATHER_RADIUS` 内的东西。

这**不是**叠在 `gathered` 上的第二道门。"够不够的在这里"和"在这里的够不够大"是一个决定，
而 bug 是两者可能意见不合。也没有东西在它上死锁，因为 `massing` 每 pass 把所有人重新命令到
同一个点：队伍到达、food 达标、run 一 pass 后带着身后的军队起步。

`creepForce` 只在问题是*这支队伍可不可以出发*时收集结点。`fightLost` 不带它问 —— 一支已在
营地里的队伍按定义全都在场，而按半径给那个定价会把掉队者注销两次。

### 前十分钟属于 CAMPS

报告：*"Computer+ seems to like to hit the enemy base very early with a really weak hero
(especially Orc and Human like to do that with a level 1 blademaster or level 1 archmage)"*。

机制不是对基地的偏好 —— `massing` **先**问 `creepNext`，而 `pickTarget` 的第一档是一个营地。
是这两者在 `maxCampLevel` 把队伍定价到连绿营都够不到的那一刻都答 `null`，而它们底下那档
就是敌方基地。于是一个 AI 最不该攻击任何人的唯一状态 —— 1 级英雄带两个士兵 —— 恰好是除了
攻击什么都不剩的状态。

`waveReady` 直说：在 `EARLY_GAME`（600 s）内，一支 captain 未到 `EARLY_HERO_LEVEL`（3）的
队伍根本不为玩家基地出门。它改做天梯玩家做的事，且免费掉出来 —— `waveReady` 也是
`creepNext` 在让英雄等级上限拒绝一个营地之前所问的时钟，于是**关掉的波窗口在任何英雄等级
都是开着的 creep 窗口**。

3 级也曾是 [`power.ts`](../../src/ai/plus/power.ts) 的 ORANGE 杆，而两者曾被刻意设为同一个
数：一个清掉它绿营的英雄就是 3 级的英雄，于是 *"它一直在 creep 吗"* 与 *"它可以去打一个玩家
吗"* 是问一次的一个问题。**它们现在是两个问题** —— 橙不再要等级（上），因为那个子句在一张
没有绿营的地图上挣不到，而这一条仍可以：它是一个营地与一个玩家基地之间的偏好，且在这里被拒
的队伍是被派去 creeping 的队伍。十分钟后由普通时钟单独决定，因为那时仍 1 级的英雄不会靠等
到那里。Easy 经它自己的档豁免而非经一个测试 —— 它只 creep 一点（`creepCamps` 2、
`creepCampMax` 绿、`creepRange` 离自己城镇 3000：开发者的 "only one to two green camps that
are close to its base and that's it"），而两个营地不是十分钟的它们，于是它的波保留自己的时钟。

Normal 出于同样理由比天梯路线 creep 得更 SLOW（`creepRest` 两次 run 间在家 60 s、
`creepGreenUntil` 7:00、从 5:00 起）："creeping both heroes to level 3 quite fast for newer
players"。其余在 creeping 是一个选择处问（`creepNext`、`pickTarget` 的第一营地档），而不是在
最后一档问，那里的替代是一支站着不动的军队。

### 一个 UNDEAD 基地需要一支真军队

文件里唯一一条种族专属杆，且是开发者自己的要求：*"Computer+ AI should always require a very
strong army to attack an UNDEAD opponent's base"*。它背后是不死基地用同样的金子比任何别的
防守得更好 —— Ziggurat 是 supply、就地升级成一座**塔**，整个基地站在治疗其上一切的 blight
上，而本该是一次 raid 便宜击杀的 Acolyte 在外面围成一圈而非下到竖井里（docs/undead.md）。
走进去的 food 得打败已在那里 food *加*地面给它的东西。

`mayAssault` 被问一次，在 `massing` 里、目标选定之后、那波承诺之前：`UNDEAD_ARMY`（1.75）×
`attackFood`，上限封在 `UNDEAD_CEILING`（0.8）× 难度自己的 `armyFood`。上限不是装饰 ——
每个难度都封它的生产，而 1.75 × `attackFood` 高于一个 Easy computer 可能拥有的量，
于是没有它规则会读作*永不以任何方式攻击不死*。

它刻意不是的两件事。它是一条 **food** 杆而非 power 比较，因为那波缺的是身体、且不能要 AI 给
一个它只看见一半的基地定价 —— Computer+ 从不绕过雾。而种族从**那波所瞄准的建筑**
（`UnitDef.race`）读、而非从大厅读，于是被回答的是*我即将攻击的那个东西是一个不死结构*，
那是关于它看见过的某件事的事实。一个 creep 营地没有种族、从不被门控，野地里一架也不 ——
那是 `contactPass` 的，且是对称的，因为两支军队都在露天。

### ……而且它在出发 BEFORE 就问能不能到

看门狗是兜底、不是计划。`creepCamp` 从地图的固定营地表和一条**直线**距离作答，而一条直线
对这里与那里之间的河或树林一无所知 —— 于是列表上最近的营地常常是一条没有路到得了的，
而一支军队对着树线站成一行二十秒不是一个玩家会做的事。`creepTarget` 现在对队伍问
`SimWorld.canWalkTo`（captain、以及它后面一个普通士兵，否则飞行英雄会通过一个军队没路可走的
营地）并避开任何它到不了的 —— 那既结束搜索循环、也阻止下一 `massing` pass 再为同一趟 A*
付钱。只对**地形**问，于是一个仅被此刻身体遮住的营地不被判死。

它问的是营地的 **creep**，不是它的中心（`campAim`）。一个营地的中心是其守卫岗的 MEAN，
而一个围着一座建筑聚起的营地中心在它里面：守卫每个 Echo Isles Mercenary Camp 的 Kobold 营地
（16 级）离营地建筑 50–77 单位、在它占地里，于是对它 `canWalkTo` 对地图上每支队伍都是 false、
营地每次出现都被避开 —— 没有 Computer+ 军队曾拿过它，不管多强。中心仍先试；不成，队伍被
瞄向离中心最近的可达 creep 的岗（它的营地伙伴应答呼救），而 `writeOff` 不管瞄的是哪都避开
营地的 CENTRE（`AiPlayer.campAt`），于是跳过测试仍匹配它。

还有两样在对着树线走，且两者都是我们的而非寻路器的。军队管理器*算出*而非从地图读出的每个
目的地都是算术 —— 一个掉队单位合向的质心、线后 `PULL_BACK_DIST` 处的点、大厅前投影
`RALLY_OUT` 的集结点 —— 而算术落在哪就是哪：森林里、悬崖上、水里。对这样一个点的移动命令
不被拒绝，它被 best-effort 回答，而对森林的 best-effort 就是*森林*。`standSpot` 先把它们
各自吸附到单位真能站的地上，以单位自己的域、为它自己的占地。

第三样在寻路器自己里、且是症状如此常见的原因：`findPath` 的扩展上限平在 8192，那在一张
384 格 melee 地图上是一团约 1600 世界单位宽的 blob —— 于是一道*绕*比那更大的东西的命令
耗尽预算、best-effort 回来。上限现在是一个地板，预算按实际要求的距离成比例增长
（`EXPANSIONS_PER_CELL`，封在 `MAX_EXPANSIONS_FAR`）：过一条街的搜索不变、跨一张图的拿到绕
地图大小的东西所花的、而一个岛上的目标仍有界 —— 只是界更远。

`retreating` 得到同样待遇（`REGROUP_PATIENCE`，45 秒）。它在所有人到家 **且** 组已疗到
`REGROUP_HP_FRACTION` 时结束，而有两种情况那永不发生：一个寻路不到家的单位让 `allHome`
永远 false，以及 —— 真正咬人的那个 —— 游戏里多数单位根本不再生（英雄会、不死在 blight 上会、
暗夜精灵在夜里会、一个 Footman 不会），于是一个半血回家的人类或兽人组能坐在自己基地里，
直到仅靠新生产才把平均值抬上去。

### ……而且一个 HIDDEN creep 不在那里

在 Echo Isles 上发现：夜里一支 Insane 军队走到 (-3136, -3656) 的 Murloc 营地、在它前面站着
什么都不做二十秒、然后 `stuck` 回家。四个之一是一个 Murloc Nightcrawler（`nmrm`），
它在自己的岗上融进去（`[Ashm]` Hide，docs/creeps.md）。它站得离营地中心最近，那正是
`focusTarget` 破平手的方式，于是每次 commit 把整支军队命令到它身上；sim 在同一 tick 丢掉
那道命令，因为那边没人看得见它；`REISSUE_PERIOD` 后它又被命令一次。它旁边睡着的三只
Murloc 从没被挥过。

`knows` 问的是雾网格，而雾是关于 GROUND 的。`AiPlayer.detects` 是另一半：一个隐形的身体
只被它自己一方、或在我们的 True Sight 下被看见（`SimWorld.teamDetects`，sim 丢掉攻击所对的
那个测试，也是施法者的 `seenFoes` 早已做过的）。`knows` 在 `bypassFog` 之前问它，因为被告知
整张地图不会让一个融进去的单位成为合法目标，而每个军队 commit 据以瞄准的 `enemiesNear`
直接问它。Nightcrawler 在它的营地被打那一刻起身，随后像任何别的身体一样被挑中。

一个其 LAST creep 全都藏起来的营地（`campHidden`）在天亮前没有可打的东西，于是 run 在到达时
结束：营地被避开 `CAMP_SHUN`、队伍去下一个。`tools/tests/ai-plus-hidden-creep-test.cjs` 钉住两半。

### ……而且一个它到不了的 ASSAULT 也被注销

同一条规则，在目标列表的另一端，而本文件大半生命里它的后半是缺的。基于敌方基地不是一个
AI 可以决定不再去的地方 —— 那对 *decision* 为真、对 *walk* 什么也没说 —— `abandon`
以前只避开一个 **camp**、别的都不。替代发生的是 shun 清单本要防住的循环、再往下一档：
那波因哪儿也没去被注销、`massing` 下一 pass 因为什么都没变而重新瞄向同一个基地、
队伍整局朝同一道悬崖走。报告为 *"give up on trying to reach unreachable areas via pathfinding
if not possible and move to another task (e.g. pick another creep camp)"*。

所以 `writeOff` 记住**无论哪一种**目标：一个营地在 `Brain.shunned`（`CAMP_SHUN`，120 秒，
在 `SHUN_MATCH` 200 处匹配）、一次 assault 在 `Brain.avoid`（`GOAL_SHUN`，90 秒，
在 `GOAL_MATCH` 1200 处匹配）。两个数不同因为两种目标是不同形状：

* 一次 assault 瞄向恰好**离我们最近**的结构（`AiPlayer.enemyBase`），而那建筑可能死或被另一座
  取代 —— 于是一个营地大小的匹配会在紧接的下一 pass 以不同的名字把同一个到不了的基地交回
  队伍。匹配是一座基地自己的宽度；
* 且它**更早**被再次提供，因为"我到不了那里"几乎总是一句关于*此刻*的话 —— 一座挡路的建筑、
  走廊里一场架 —— 而一个敌方主基地不是 AI 可以一劳永逸注销的地方。

`pickTarget` 在每档读那份清单，那才是 *"move to another task"* 真正发生的地方，且它为它在敌方
基地之下长出第五档：**任何英雄等级的一个 creep 营地**。等级上限（`CREEP_UNTIL_LEVEL`）是一个
营地与一次攻击之间的 *preference*，而在下面这里没有攻击可偏好 —— 一个岛上的对手、一次行军
到不了的基地、一座已夷平只余一栋寻路器不肯路由的建筑的基地。旧答案是 `null`，那是一支在
集结点站到对局结束的军队。`creepTarget` 仍给队伍对营地定价、仍拒它走不到的一个，于是新档
不能把任何人派到本文件其余部分不会派去的地方。

列表**顶端**那档也拿到了它从没有过的可达性测试：`expansionFoe` —— 坐在建造顺序想要的那个矿
上的东西，在一张 melee 地图上是一个 creep 营地 —— 现在像每个别的营地被问 `canWalkTo`。
`AiPlayer.takeExp` 在它拒绝时被刻意留着，因为扩张仍被想要、且那个问题只花一次 region lookup；
拒绝买到的是那波去做一件它*能*做的事。

#### 一个有守卫的矿由 CAMP 守卫，不是由半径

报告：AI *"seems to be sending a worker to their nearest expansion gold mine constantly in order
to expand, but the camp guarding it has not been cleared!"* —— 每个种族。把大厅扣住的是
`expansionFoe`（它非 null 时 `startExpansion` 在 `setProduce` 前返回），而它问错了问题：
它从矿到每个**单独身体**量 900 单位。一张 melee 地图的扩张守卫不站在石头上。它们是一个摊在
营地上、并游荡到 leash 尽头的 cluster，于是一千单位外的一个 ogre 被读成无人守卫的矿，
peon 被送进营地。

`AiPlayer.townGuarded` 现在问两次，而第二个问题是营地的：

1. **站在场址上的任何敌对东西**，在 `EXPANSION_FOE_RANGE`（900，不变）—— 一支在石头上扎营的
   敌方军队、一座塔、一只散 creep。
2. **拥有这个矿的营地**，在 `EXPANSION_CAMP_RANGE` = `CAMP_MATCH` + 600 内按聚类营地表自己的
   **centre** 匹配（`CreepCamps`，在 `CAMP_LINK` = 600 处连接 —— `MiscGame` CreepCallForHelp）。
   centre 是固定地图数据，所以守卫被拉来拉去时它不动，而**该营地的任何活成员**都是答案：
   清一个营地意思就是清掉那个营地。

Town 0 从不被问 —— 我们自己的起始位置按定义是我们的，且在一张近营坐落在该范围内的地图上，
那个测试会拒绝主基地它自己的矿。

**`expansionFoe` 不是唯一的门。** 不死的扩张是 **Haunted Gold Mine**，而那经 plus/plan.ts 的
`mineBuildings` 从 `secondaryTown` 上去，而非经 `startExpansion` —— 那一行存在正是为抓住一个
`expand` 只 *claimed* 的镇，因为 `nextExpansion` 在 foe 被问之前就登记了镇。它谁都没问，
于是一个 Acolyte 每个建造 pass 都走进 Necropolis 被扣住所对的那个营地。两道门现在都问
`townGuarded`，这正是它为何是 public。钉在 `tools/tests/ai-plus-ladder-test.cjs`。

**……而且曾有 THIRD 道门：`meleeTownHall(1, …)`**，在阶梯靠顶处，它为任何有矿无大厅的镇
要一座大厅 —— 一个被 claim 的镇就是。在 Echo Isles 上观察（一个 Insane 暗夜精灵对人类，
seed 3）：暗夜精灵在 5:39 claim 了它由 troll 守卫的扩张，而那一行在 troll 活着的七分钟里
从每 pass 顶部预留一棵 Tree of Life 的 340/185，它的第二英雄在底下停在 750 金；人类把一个
builder 走进自己的营地并丢了 Town Hall 场址。它现在也问 `townGuarded`。

#### 为什么暗夜精灵从不扩张：它的大厅没地方站

`AiPlayer.siteFor` 把一棵夜间精灵的扩张 Tree of Life 保持在它矿的 Entangle 触及范围内 ——
`Rng1` 500 hull to hull，于是 500 + 矿的 128 + 树自己的身体 —— 且在大厅规则的地板
`HALL_MINE_DISTANCE` 768 之上。它只从树的 FOOTPRINT 扣掉树的身体，而 `12x12TreeOfLife`
挡一个 8 格跨：半径 128、上限 756、**低于地板**。那段带是空的，`siteFor` 对地图上每个矿都答
null，而一个 Computer+ 暗夜精灵根本无法建立扩张 —— 任何难度、任何地图、无论阶梯其余怎么走
（Echo Isles 上实时量到：两个扩张矿都没场址）。sim 自己的 `entangleBody` 取碰撞半径与占地
半径的 LARGER，而 `[etol] collision` 是 144，于是一棵种下的树实际有的触及是 772；
`siteFor` 现在正好用那个度量，Echo Isles 两个扩张矿都有场址（768 和 771 外）。那条带即便
如此也只有四单位宽 —— 矿周围 64 单位建造格点的二十个位置 —— 那正是把一个 pathing cell
隔一格走过一遍大厅各环的用途。

#### 我们下一个矿上的营地是我们 creep 的第一个

同一局显示了第二个更小的理由，且它不是暗夜精灵独有的。它的扩张在 5:39 被 claim，而它上面的
troll 在 12:36 还站着，尽管那营地是队伍能拿的、且一条路之外：前十分钟里每次 creep run 都从
`creepNext` 起步，它取 NEAREST 营地，而唯一瞄向扩张守卫的档（`pickTarget` rung 0）只在一次
WAVE 被瞄准时被读 —— 十分钟 creep 窗口（`waveReady`）恰好把它压那么久。旁边的人类在 10:47
扩张只因为它自己的扩张营地碰巧是它最近的。所以 `creepTarget` 现在先要 `EXP_CAMP_REACH`
内、`expansionFoe` 所点名的无论什么东西旁边的营地 —— 像任何别的那样定价（`maxCampLevel`）
和抵达（`campAim`），且只在 foe 是一个 CREEP 时（石头上的敌方军队是一波的事）—— 拿不到时
回落到最近优先。

#### ……而一场 WON FIGHT 是下一个矿被拿下的时机 —— 四分之一的时候

开发者同一份报告的后半：在 *"when it gets the chance — notably after winning a fight (the enemy
army teleported out, fled or was wiped)"* 扩张。`ComputerPlusAi.victoryPass` 每个 army pass
监视与一个 PLAYER 军队的接触（`contactPass` frame 和 filter —— 无 creep、工人、建筑、幻象或
被雾盖的身体），其 power 达到我们的 `WON_MIN_SHARE`（¼），并在那个接触消失 `WON_QUIET`
（6 秒）、我们不撤退、我们的锚仍站在他们军队最后被看见之处的 `CONTACT_LOOK` 内
（我们 HOLD THE FIELD —— 接触也在我们离开时结束，而第一次实时跑有一个暗夜精灵"赢"了一场
它的英雄刚 Town-Portal 出去的架）、带进它的 power 至少 `WON_KEEP`（½）仍站着（同一支军队
从人类基地出来时十二个单位剩三个、都是健康的）、且剩下的持有 `WON_HEALTH`（40 %）生命时，
把这场架叫 WON。

这场赢被 SPENT 在的地方是一次 roll（`rollWin` → `winPlan`），每场架一次，按开发者的赔率：
**先扩张、40 %（只靠一个矿活时 50 %），然后在 7:30 前（`WIN_LATE`）30 %、之后 45 % 攻击
输家基地，以及用剩下的继续**（30 % / 15 %）。攻击赔率曾是 10 % 和 40 %，依开发者的
"after a fight is won, the Computer+ Normal doesn't seem very keen on attacking its opponent's
base … I want there to be more velocity between fights" 抬到 30 % 和 60 %、扩张在其后 25 %
—— 然后依 *"after winning a fight we must also give chance to the winning Computer+ AI to
expand (take a new gold mine under its control) instead of attacking the enemy base"* 把扩张放到
第一。一个没人守卫其矿的扩张把军队走 **TO** 新镇而不是继续往前（`expandOnWin`）：
那波自己的目标通常是输家基地，于是 "expand" 以前读作背后起一座大厅的 "attack"。
一场被 carry on 的赢仍缩短下一波的间隔（`PlusProfile.wonGap`，Normal 和 Insane 减半，
从 `Brain.lastWon` 量出）。赢以前每次都意味着攻击（见下面的 push），而那恰好是一个天梯玩家
对一场赢架并不总做的事。一个玩家拿不了的扩张（`expansionOpen`：Easy、其上限已到、
在 `TIER2_CLOCK` 前）改为 carry on。*Carry on* 没什么特别 —— 那波照常结束、军队回去
creeping 和自己的时钟。

*Expand*（`expandOnWin`）做两件事。它记下 `Brain.wonAt`，且在其后 `WON_EXPAND_WINDOW`
（90 秒）内、从 `TIER2_CLOCK` 起，plus/plan.ts 的 `wonExpansion` 抬起 build 的扩张时钟 **并**
把扩张行从阶梯底部挪到核心军队正下方 —— 一个打开的时钟对一行 loop 从不抵达的行什么也不做。
任一种族都是一行二选一（重复行预留两次），而每道别的门仍立着（`expansions`，于是 Easy 从不；
受威胁时从不；`startExpansion` 的矿、价格和营地）。在阶梯 fixture 上，一场 4:00 赢下的架把
一个 Normal 暗夜精灵的第一次扩张从 672–806 秒提到 246 秒，代价是它 tier 2 上 28–46 秒。
而它把 ARMY 直接从战场派向坐在那个矿上的无论什么（`nextExpansion` 恰如建造行一 pass 后所会
的那样 claim 镇，且 `AiPlayer.townGuarded` 点名营地）—— `pickTarget` 的 rung 0，现在被取而
非等阶梯下次设 `takeExp` 且后来一波抵达它时，且因同样理由被拒（队伍走不到或已注销的矿、
低于 `WON_HEALTH` 的军队、已在 creeping 的队伍）。

### 最后手段：一个停止移动的 captain 把队伍带回家

这上面坐着四只看门狗 —— `stalled` 问那波是否在缩短与派去之处的距离、`gathered` 问集结是否
在填满、`REGROUP_PATIENCE` 问撤退是否在结束、`SCOUT_STUCK_AFTER` 问巡游是否在推进。
每只对自己状态是正确的问题，且在它之外都瞎。所以真正抵达一局的冻结是那些**发生在它们之间的
间隙里、在一趟差事而非一波上**的：

- 一个走向 **drop** 的英雄带着 `getitem` 命令，`commit` 和 `massing` 都*按名字*跳过它，
  好让差事不被争来争去；
- 一个走向 **shop** 的英雄以同样方式被跳过（`PlusItems.errand`）。

两者都不是波，于是都没被看。而因为军队集结在它的 captain 上，一个完不成差事的英雄把整支
队伍停在它周围直到对局结束。那就是被报了两次的冻结 —— *"the hero freezing in front of the
treeline"* —— 而它的直接原因在 sim 而非这里：`tickGetItem` 是游戏里唯一**没有 give-up** 的
走路，一个忽略失败的裸 `pathTo`，于是一躺在没身体到得了的地方（树线，恰好是 creep 死的地方）
的掉落把走路者钉在原地每 tick 重跑 A*。它现在像每次别的走路那样遵守 issue #108 的规则 ——
身体会动，所以等它们；地形不会，所以命令结束 —— 且 `loot` 在把一个英雄派出去之前就问
`SimWorld.canWalkTo`，因为每 `LOOT_PERIOD` 被重派是更慢速率的同一个冻结。

`freezePass` 是**不在乎为什么**的那只看门狗。它读每次冻结共有的唯一一件事 —— captain 的脚在
`FREEZE_AFTER`（35 秒）内没移动 `FREEZE_PROGRESS`（300）且没有东西在被挥向 —— 并以 AI 总能
确信有路可达的唯一目的地作答，即它走出来的那座 town hall。时钟被三种合法静止重置：
它动了；它*在打*（`stalled` 所用的同一个接触而非接近读数）；或它**本该**静止 —— 治疗
（`recovering`，一趟 Moon Well 的全部意义）、在自己的时钟上被走出队列（`pullPass`）、
为身体跟上而把住（`b.waiting`）、施法中、或干脆**在家**，那里闲站是一波与一波之间军队所做的。
阈值舒舒服服坐在 `GATHER_PATIENCE`（12）和 `PUSH_STUCK_AFTER`（20）之上，好让具体答案总先
轮到。

它做的刻意迟钝。它诊断不了命令 —— 全部要点就是原因是没人想过的某个东西 —— 于是它 **stop**
英雄（那结束它所在的无论什么差事，`PlusItems.forget` 释放购物声明、好让腰带不立刻把它交回），
若有目标则避开它，并撤退。

### Creeping 是一趟 TOUR，不是一串往返

"the army is constantly in the base" 的另一半：集结点以前永远在家。一支刚清掉营地的队伍被一路
走回集结点、在那里重新集结、再派出去 —— 于是一支 Computer+ 军队把大半对局花在往返经过自己
前门，而 `creepTarget` 的 "nearest camp" 从一个它五分钟前离开的基地量起。

两处改动，且是同一个想法：

* **`muster` 跟着 captain。** 队伍出城时（`afieldAt`）且 `creepNext` 为它还有另一个营地时，
  军队在 *captain 所站之处* 集结并从那里出发。集结规则不变 —— 只是围着 captain 而非围着
  集结点聚，那也正是掉队者如何在路上被捡起来的。
* **`creepCamp` 收一个 `from`。** 距离从队伍量而非从 town 0（经典脚本仍什么也不传、仍从家量，
  因为它们只从基地 creep 出去再回来）。

**集结 pass 必须能 REACH 一个掉队者，而很长时间它不能。** 它的跳过清单平白写着
*"leave anything already carrying a move or an attack order alone"*，不管那单位恰好站在哪
—— 而那正是一个被丢下的士兵的定义：集结是唯一把军队重新收拢的 pass，而它曾是唯一对恰恰
与它脱节的单位瞎的 pass。一个回家路上捡了东西的 Grunt、一个走进路边营地的掉队者、任何留在
一波已完事的基地里的东西：各自独自打下去且从不被叫回来，因为 sim 里一场架*以单位仍带着它的
攻击命令*结束。改为两行：

* 一个 **attack** 只在集结点 `GATHER_RADIUS` 内被放过 —— 在军队所在处打，是*与它一起*打；
  在别处打是要被召回的一个身体；
* 一个 **move** 只在它瞄着约略集结点时被放过（`moveGoal`）。那个点在队伍集结在自己 captain
  上时*会动*，于是一个仍走向 captain 一分钟前所站之处的单位正走向空无。

`moveGoal` 值得自己一行：它读 `chaseX`/`chaseY` —— sim 重新寻路所朝的目标 —— 而**不是**
当前 `path` 的末端，后者只到搜索抵达之处。它们恰在要紧处不同，因为绕人群的一条路线会提前
停、单位 *park* 在它仍带着的命令上。从 path 末端读，本文件里每道这样的守卫都判定命令陈旧、
每 pass 重新发它，那是一个掉队者在重新寻路而不是走路。

家是 **fall-back**，正是开发者所要求的：captain 受伤时（`CREEP_HEALTH`）、它不够强对付地图上
剩下任何东西时（plus/power.ts）、或没有东西可拿时，队伍回去。

**而且等级上限是偏好、不是能力。** `CREEP_UNTIL_LEVEL` 以前直接结束 creeping，于是一个 6 级
英雄在 `waveGap` 后站在集结点、地图上还有三个营地、两分钟完全无所事事。它现在只在真有一次
攻击可偏好于营地时才适用 —— `waveReady`、那波自己的三个时钟，在一处问好让 `creepNext` 和
`massing` 不能漂移开。

写下那个时掉出一个 bug：`massing` 在 `pickTarget` *之后*那行清 `Brain.creeping`，而
`pickTarget` 的 rung 1 设它 —— 于是一波瞄向营地的波被当作一次对玩家的突击来定价、结束和
撤退，含 Scroll of Town Portal。重置挪到问之前。

### 军队作为一个身体移动

Cohesion，没有它一波只是一个都被给了同一目的地的单位列表。一个 Grunt 走 270、一辆 Meat
Wagon 190（`UnitBalance.slk` `spd`），一个停下来杀东西的英雄落后一屏，而抵达营地 —— 或敌方
基地 —— 的是一列一个两个、按到场顺序被杀。那是与追一个英雄同样的错误，由没谁特意犯下。

两条规则，走路两端各一条：

- **军队齐了之前没有东西出发。** `gathered` 以 *food* 在集结点量那波（`GATHER_SHARE`，
  五分之四）而非要求所有人到齐，于是一个掉队者不能把军队永远扣在家。它同时门控 creep run
  和那波，而它的缺席真正伤人的是 creep run：Insane 上 `creepFood` 是八 food，第四个士兵
  被*训练出*的那一刻就达到 —— 于是队伍从生产线出发而非从集结点、英雄在它后面某处。
- **在路上，军队跟着它的 CAPTAIN。** 锚是英雄而非质心，因为一个在 creep 营地的英雄与六个在
  家的士兵的质心是地图中间一个没人站着的点。离它两个半径：越过 `COHESION_RADIUS`（600）
  时，一个*比 captain 更靠近目标*的单位等待 —— 只有领头者，因为掉队者已被同一道命令带在正确
  方向；越过 `FOLLOW_RADIUS`（1400）时它径直合向 captain，不管在目标哪一侧。第二个是
  "army units stuck at base while the hero is out creeping alone" 的答案：一个在队伍出发后
  训练出的 Grunt 按每种度量都是掉队者，而目标自己的 attack-move 把它一个一个走进队伍已在打
  的营地。绝不动一个 `COHESION_COMBAT` 内有敌人的单位 —— 把一个从架里拉出来不是 cohesion
  —— 且防守完全豁免：有东西在基地里，先到那里的士兵该在挥击。
- **LOST 在 fighting BEFORE 问，而这个 ORDER 就是规则。** 上面两个测试被陈述为一个函数
  （`cohesionCall`，钉在 `tools/tests/ai-plus-army-test.cjs`），precisely 因为哪个先跑就是整个答案：
  一个越过 `FOLLOW_RADIUS` 的单位**不在一场架里** —— 它站着的地方没有架，只有它自己和找到
  它的东西 —— 于是把士兵留在战斗里的规则不许够到它。反过来问（以前正是那样），一个在路上
  惹了 creep 的 Grunt 被钉在外面、只要有任何敌对东西在它 500 内就一直，而那在一张 melee
  地图上*直到它死*。报告为 *"there are a lot of stranded units during the mid to late game
  which are not sticking to their captain"*，而那是那份报告的大半。
- **在 FRONT 的单位站着不动；它绝不被走回 BACK。** 两个走失者要相反的命令，而把它们折成一个
  正是让军队来回摆的东西。锚自己在同一个 commit 下向前走，于是一个被命令*到它身上*的领头者
  转身、迎上、被重新指向目标、再次走出队伍、再转身 —— 一个两个方向都走过地、哪儿也没到的
  循环。站着不动不花队伍什么，因为身体反正合上来。只有真 lost 的（越过 `FOLLOW_RADIUS`）
  有地方可走。
- **……带滞回，否则停顿是抖动。** `COHESION_RESUME`（350）是身体要多靠近一个等待单位才继续
  走 —— 不是停下它的同一个 600。以同一半径释放，英雄（组里最快的东西）在下一 pass 前又在
  它之外，于是它小跑前进又停、前进又停，军队随它起步又停。那正是 `PULL_BACK_AGAIN` 的
  see-saw 守卫，以距离而非时间陈述。
- **……而 CAPTAIN 不免于自己的规则。** 锚*就是* captain，于是"这个单位离锚多远"对 captain
  是零，cohesion 把军队里每个单位都扣住、除了那个死了就输掉对局的。它也是最可能冲在前面的
  单位，因为它通常是组里最快的东西 —— 而一个 **Wind Walk** 下的 Blademaster 又快 10-70 %
  （`[AOwk]` DataB）。正是那样报的：*"the Blademaster seems to be using Windwalk to leave its
  army and go and fight another creep camp while its army is currently fighting another one."*
  captain 现在对 **body** 量 —— 队伍其余、把自己排除 —— 于是同样两个半径能问到它。
  没有 body 可把它把住时（一个英雄独行）它不被把住任何东西。
- **……而 BODY 是 WITH 它的东西，不是队伍的均值。** `bodyCentre`，而区别是死锁。把住结束于
  body 进入 captain 的 `COHESION_RESUME` 内；对整个队伍量，一个落在地图对面的单独士兵
  —— 队伍出发后训练的一个、停下来打的一个、树线后的一个 —— 把算术均值从其它每个士兵实际
  站的地方拖开数百单位，于是均值永不抵达、于是 captain 再也不走。军队随后围着一个冻住的英雄
  停着，而它的掉队者被一个一个走进来。所以 body 是 `FOLLOW_RADIUS` 内的队伍成员 —— 分
  *trailing* 与 *lost* 的同一条线 —— 而 lost 不被它忽略，它们正是已被命令合向 captain 的那些，
  且靠抵达加入 body。只有在什么都没与它一起时，captain 才回落到整支队伍的中心，那为一支
  正过来的军队把住它、而不是把它行进得更远。
- **……而一个 HOLD 有期限**（`HOLD_PATIENCE`，十五秒），理由与 `gathered` 和
  `REGROUP_PATIENCE` 相同：本文件里没有期限的每个状态最终死锁。站着不动只在 body 真的合上来
  时才重组军队，而不合时那个单位整局站在野地里 —— 对每只看门狗不可见，因为 `freezePass`
  刻意不把一个等待单位算作 *still*（闲站正是它被吩咐做的）。过期时答案是 **follow**，绝不是
  *carry on*：最终在军队旁边是全部要点，而继续走正是把单位弄到这儿来的东西。
- **……而这道门 GIVES UP WAITING。** 没有期限的门是死锁，而这道以最贵的方式死锁：一个够不到
  集结点的单独士兵把整支军队、含英雄、扣在家（"the AI is moving the hero to its base and
  locking it there instead of going out to creep"）。`GATHER_PATIENCE` 是十二秒，之后带着来的
  那些走。
- **一次 MARCH 是走出来的，不是打出来的。** 报告：*"some army units are distracted by creep
  camps and they stop following their captain."* Cohesion 答不了那一条，且刻意拒绝：一个
  `COHESION_COMBAT` 内有敌人的单位*在一场架里*，而上面每条规则把它留在那。诱饵是 ORDER
  而非 cohesion —— 一个 attack-move 下的纵队打它外排够得到的任何东西，而那在一张 melee
  地图上是路经过的每个营地，且 `marchAim` 把队伍*绕*一个营地走、再要军队沿着一条为避开正是
  那个营地而画的绕路 attack-move。

  于是队伍 **travelling**（`marching`）时每个成员拿到一道朴素 `move`，而那一个词就是全部：
  一道移动命令不自动获取 —— sim 为 attack-move 跑 `tickAttackMove`、为 move 不跑任何类似东西
  —— 于是一个营地够不进纵队，而一个已被拿下的士兵被同一道命令放回行军。那是玩家所做的：
  你到达时 A-move，不是走路时。

  三个子句说一次走路什么时候是走路，而第三个是让这不会变成一支在自己的战斗中漫步的军队的
  那个：不在 **defending 或 retreating** 时（防守按定义是一场架，撤退已在自己命令下走）；
  目标一旦进入 **`MARCH_DIRECT`**（900 —— 同一个 `marchAim` 停止绕行的 "practically there"
  界，于是两条规则在同一行交接）；以及锚的 `CONTACT_LOOK` 内有一个 **玩家军队** 时不
  （以 `contactPass` 自己的 filter 量）。Creep 刻意不在最后那个里 —— 它们站它们站的地方且
  leash 回家 —— 而那正是全部要点。AI 放弃的是它路过什么上的免费击打，那恰好是它为作为一个
  身体抵达所该拿来换的。两个方向都钉在 `tools/tests/ai-plus-army-test.cjs`。

### 接战，或回家 —— 但绝不走过一支军队

报告：*"when the AI sees their enemies' army they must either engage or fall back to their base
instead of ignoring them and letting them pass"*。忽略正是它所做的，而理由是**管理器关于敌方
军队的每条规则都是关于一个 PLACE**。`defendPass` 只往我们自己镇里看（`isInvader`、
`TOWN_RADIUS`）；`fightLost` 只问一场*已加入*的架是否走坏。去 creep 营地路上在地图中间遇上的
一支军队两者都不在，于是那波在它的 attack-move 下走过它、两组擦肩而过。

`contactPass`（[`plus/index.ts`](../../src/ai/plus/index.ts)）是缺的那个问题，在四种状态下问：

* **在家** —— 什么也不做。`defendPass` 拥有基地且已在它上面跑过。那个次序要紧：一支在自己的
  大厅正被杀时转身在野地打的队伍做了错的决定。
* **前面什么都没有** —— 时钟被清掉，那正是让下面的 dwell 成为一次 *reaction* 而非冷却的东西。
* **已经在朝他们去** —— 瞄准在他们的中心保持新鲜，`attacking` 被留着跑。这个分支是阻止规则
  跟自己打架的：每 pass 重取一次决定会每 pass 调 `setMode`、把重新发令时钟归零、每半秒给整支
  军队重新寻路（见 `recommit`）。
* **一次决定。** 两侧都由 `armyPower`（[`power.ts`](../../src/ai/plus/power.ts)）在各自实际
  摆在战场上的身体上定价，而队伍在 `CONTACT_ENGAGE`（0.9）承诺 —— 刻意**低于势均力敌**，
  因为一场势均力敌接下的架就是一场架、而一支从每场势均力敌跑掉的队伍永远一场都没有。
  被火力压过时它以 `"player"` 撤退，那是英雄的 Scroll of Town Portal 摆在桌上的唯一一种撤退
  （`ItemCtx.portalWorthIt`）。

两件它小心的事。定价是 `powerOf` 而非 `creepForce`：后者把英雄留在战士之外、并把其余乘上
它的等级，那是 *这支队伍能不能清一个营地* 的正确形状、却是比较两支军队的错误形状 ——
敌方的英雄像我们的一样是战场上的一个身体，而 `heroFactor(0)` 会把一支没英雄的军队定价成
什么都没有。且决定等 `PlusProfile.defendDelay`，于是**一个难度注意到面前一支军队慢多少，
就注意到它基地里一支慢多少** —— Easy 十五秒、Insane 一秒。

Creep 刻意不在其中，幻象也不。路上的一个营地是 march 绕过的东西（下）、也是 `creepTarget`
定价的东西；这关乎另一个 *player*，其军队追击、增援、且是一波出去的全部理由。

**Contact 对整个 COLUMN 量，而不是对 captain。** 上面那条规则是对的、却仍让一支军队穿过一支，
因为 *near* 是离锚的距离 —— 而锚是 captain、一列在长行军上被拉成 `FOLLOW_RADIUS` 更长的
纵队头上的一个点。站在路旁的一个敌人在英雄已越过它 `CONTACT_LOOK` 时遇上了那波的 **tail**：
没有东西登记为 contact、`marching` 保持 true、而一次行军在朴素 `move` 命令下被走、那些不
自动还手（见下）—— 于是纵队的尾部在不还手的命令下走过他们。报告为 *"they must change their
mind and commit to fighting the opponent that they just met instead of trying to pass through
the opponent's army"*。

`armyFrame` 是答案、且被刻意共用：`contactPass`（把行军变成一架）和 `armyInReach`
（把行军关掉）读同一个 frame，因为一个其中一个看得见、另一个看不见的身体是一列停止走路却
从不决定任何事的纵队。frame 是波里每个身体加锚、外面一个 bounding box —— box 是让它便宜的
东西，因为 contact 对世界上每个单位、每个 army pass 都问、而几乎一切以 O(1) 过不了它。
`inContact` 是纯的且被导出，并由 [`tools/tests/ai-plus-army-test.cjs`](../../tools/tests/ai-plus-army-test.cjs)
为与 `marching` 相同的理由钉住。

### 军队远在外的基地被攻击：英雄 READS 卷轴回家

`recallPass`，在 `defendPass` 里。当有东西在我们某个镇里、且 captain 离它超过 `RECALL_FAR`
（**2200**，开发者的数字）、带着一张它能按的 Town Portal 时，军队不是被走回家 —— 是被
CARRIED。让卷轴值得的规则是那个 gather：卷轴在它 `Cast1`（5 秒）等待的 END 收走其 `Area1`
（1100）内 "the surviving units"，于是每个已不在防守的士兵被走 **AT** 英雄（一道 MOVE，
好让它不在路上停下来对打）、英雄若在走则被停下，而卷轴在每个士兵被 PREDICTED 在 channel
结束时位于圈的 `RECALL_INNER` 内时（`speed × wait × RECALL_PACE` 还有的路要走）被读 ——
对一支本就一起行军的队伍，立刻。过了 `RECALL_PATIENCE`（4 秒）`RECALL_QUORUM`（80 %）就行，
到 `RECALL_DEADLINE`（9 秒）带着到的人读：基地在它等时正烧着。掉队者在 channel 里继续走进来。
一个离入侵者比离英雄更近的士兵被改派向入侵者 —— 卷轴只能把它带得 AWAY 离那场架。
它瞄 **AT** 入侵者，于是 `nearestHall` 让军队落在被围的镇、扩张或主矿。除 2200 外每个数字
都是我们的。在 Echo Isles 上实时验证：一个 5,300 单位外的 Paladin 收拢一支散队、
2.6 秒后读卷轴、并带它落在被 raid 的 Town Hall 旁。

### 一场赢架 MAY 是一次 PUSH 的起点，不是一波终点

自从赢架 roll（上）以来这是三个答案之一，在 roll 说 *attack* 时取 —— 7:30 前赢的 30 %、
之后 60 %。下面一切就是那个答案所做的。

报告：*"when the enemy heroes are dead, the Computer+ AI that won the fight must attack their
enemy's base"*。它没有，而理由是那波自己的结束：野地里遇上的一架瞄向一个 SPOT
（`contactPass` 把目标设成敌方军队的中心、`id` 0），抵达一个没有东西站着的地方就结束那波，
而 `endWave` 把军队走回家等掉 `waveGap` —— 恰好是那一分钟、输家英雄在祭坛队列里、
一个玩家花在另一个玩家基地里的那一分钟。

`victoryPass` 现在每场架保留它在 contact 中看见的每个敌方 HERO、以及其中哪些它 SAW 倒下
（`noteHeroKills`：死的、或在进入我们 frame 的 `HERO_DOWN_SEEN` 内从表里消失的 —— 一个走出
视线、在别处死掉的英雄不是这支军队学到的事实）。两件事启动 push（`pressOn`），且都把军队
直接交给输家的基地：

* **他们的英雄全倒**（`heroesDown`）而他们军队剩下的比我们的轻 —— 每场架一次、且不待
  `WON_QUIET`。若 verdict 还没取 roll，这里是取它的地方；*expand* 和 *carry on* 随后等
  verdict，因为他们的军队仍站在我们面前时两者都没有意义。若军队仍瞄着野地那架，这次 press
  只是 ARMED：先收掉落队者、`objectiveDone` 随后把军队带去基地。打到一半重新瞄向基地试过又
  撤回 —— `contactPass` 下一 pass 把它瞄回掉队者，两者每半秒翻一次目标、每次给整支军队重新
  寻路直到 stall 看门狗注销它。
* **这场架被已有 verdict 判赢**。

输家是它带进场的大半英雄的 owner（`pressFoe`），基地由下面的 `baseTarget` 选。
`Brain.press` 保持 `PRESS_WINDOW`（60 秒 —— 约一个英雄复活），期间一个倒下的目标把军队交给
那个玩家的 NEXT base 而非家。从 creep 营地、撤退中、以及军队低于 `WON_HEALTH` 时被拒；
一场在我们自己基地赢下的架也被 press，但只在 `defendPass` 放手后 —— verdict 落在最后一个
入侵者之后 `WON_QUIET`，守军随后朝着派出他们的那个基地走出去（反击）。

### 一次 assault 夷平的是 BASE，不是它瞄着的那栋建筑

那波在它的目标建筑死的那一刻就结束，于是一支打进基地的军队杀掉 Town Hall 就走回家，
把 Barracks、Altar 和每座塔留着重建。`objectiveDone` 在目标结束的全部三条路（目标死了、
换了手、或那个点清空了）上取代 `endWave`，并趁军队仍持有
`max(retreatHp, WON_HEALTH) + 0.1` 的生命时按顺序取：同一 owner 在 `RAZE_SWEEP`
（1600、一座基地的宽 —— 大厅和塔算近三分之一）内的下一栋建筑、press 的下一个基地、
以及一支军队在路上遇上一波时那波正走向的基地（`Brain.resume` —— `contactPass` 以前覆盖那个
目标，于是赢下小规模冲突把那波送回家）。只有那之后才回家。

### ……而且它 EDGE 上的塔被军队的一份早早拆掉

`killValue` 给一座塔定价 1.5 个士兵，于是每个施法者和每个可杀的英雄都出价高过它、军队在炮口
下打守军，而炮口只在防守崩掉后才被碰（开发者：*"it's diving with units inside a base with
towers instead of first destroying the towers guarding it"*）。`towerDetail` 把能打它的士兵的
`TOWER_SHARE`（40 %，绝不少于 `TOWER_CREW_MIN` = 2）分出去 —— 最近优先、英雄和攻城排除
—— 派向军队附近、且够得到它的那一座塔（其射程 + 队伍中心的 `TOWER_LOOK`，且绝不派一座已
退到建筑后面的，`deepIn`）。其余继续打防守。"Not too hard" 是那份；"early" 是塔一进射程那一
pass 就开始。

### 一场架在对方军队压过我们时 LOST —— 不是在我们的几乎死光时

报告：*"when a fight is being lost, the losing Computer+ AI player must fall back along with all
of its units"*。`fightLost` 只问 OUR 一侧 —— 组低于其生命 40 %、或英雄低于 20 % 而对手仍健康
—— 于是一支遇上两倍于己的军队打到两者都成立，那时没有东西剩下来走回家；而一次其英雄已死的
assault 无条件打下去（`heroLevel < 1` 对除 creep run 外的一切返回 "not lost"）。现在，对一个
PLAYER（`losingFight`）：当接触中的敌人以 `LOSING_RATIO`（1.3）压过我们站着的、且这场架已
花掉我们带进来的 power 的 `LOSING_BLED`（五分之一）时判输 —— 第二个子句把"我们遇上更大的
军队"留给 `contactPass` 的决定、让这一条关乎一场正走错的架。一次没有 captain 的 assault
只要对手仍压过它就判输。撤退本身早已是 WHOLE squad —— `retreating` 重新命令每个不在家的单位、
不管它在做什么，而仍在去架路上的单位也在 squad 里 —— 所以修的是更早注意到。

### 前六分钟为了 KEEPING 军队

*"Make Computer+ AI smarter when it comes to falling its entire army back (or teleporting). Right
now, it seems to really like to fully commit into the enemy base until its hero is hurt enough to
trigger a scroll of town portal … within the first 6 minutes the Computer+ AI's main goal is to
preserve its army (of course, it shouldn't avoid picking off easy enemy units etc.)."*
卷轴的 40 %（`ESCAPE_HP`）实际上是那样一波遇到的第一道杆，有两个理由：两支军队被**不带塔**
比较（`oppositionPower` 跳过建筑，于是两座 Guard Tower 下的三个 Footmen 读作三个 Footmen），
以及一次基地 assault 被 `contactPass` 整块交给 `fightLost`，其杆是军队流掉五分之一 *且* 1.3×
 deficit，或组 40 % / 英雄 20 %。

在前 `EARLY_PRESERVE`（360 秒）内、对一个玩家、在每一条会撤退的档上（`retreatHp` > 0 ——
Easy 是看着的那个玩家），`earlyLost` 带着 TOWERS 计数跑在那些杆之前（`towersOnUs`：一座武装、
完工的敌方建筑在其自身射程加一个士兵的 `EARLY_TOWER_SLACK` 内、在我们自己眼下，由同一个
`armyPower` 定价）：

| 什么时候走 | 我方 |
| --- | --- |
| 明显被压、在付出任何东西之前 | 他们 > 1.25 × 我们（`EARLY_OUTGUNNED`） |
| 一场开始让我们付出的势均力敌 | 他们 > 我们 **且** 我们 < 带进来的 90 % |
| 组低于其生命 55 % | ……而他们仍持我们 power 的 75 % |
| captain 低于 50 % | ……而他们仍持我们 power 的 75 % |

`contactPass` 在那个窗口里也数塔，于是退到塔下的防守不被误认成露天的一支。每道杆也问
OTHER 一侧，那是开发者的 "picking off easy units"：一个 scout、一只散 Peasant、或一场我们明显
在赢的架一条都不绊。撤退是普通那一次（`retreat(b, "player")`），于是英雄的 Scroll of Town
Portal 为它摆在桌上、恰如对玩家的每场输架。

### 它去打 EXPANSION —— 而且它去 LOOK 一个

报告：*"more keen towards scouting for enemy expansions and choosing to attack the enemy's
expansion instead of their main base most of the time (if an expansion exists)"*。两个故障坐在
那下面。`AiPlayer.enemyExpansion` 要一座**此刻**在我们眼下的大厅 —— 于是一座 scout 走过又转身
离开的扩张在雾回来的那一刻被忘掉 —— 且需要两座这样的大厅在视野里才作答。而 scout 在一分钟
做了 ONE tour，那看见敌方主矿（反正是地图数据）远在任何一方扩张之前。

* **记忆**（`noteHalls`，每个 army pass）：每个被 SEEN 站在离每个起始位置超过 `START_HALL`
  的敌方大厅、Haunted Gold Mine 或 Entangled Gold Mine 被留在 `Brain.halls` 里，直到我们再看
  那个点而它没了。一座建筑不走路、且游戏自己的雾一直画着它 —— 这是同一份知识，不是绕过。
* **选择**（`baseTarget`，pickTarget 的 rungs 2–3 和 press）：一个已知的扩张以难度的
  `expansionFirst` 几率（Easy ½、Normal ¾、Insane 0.85）被取在 main 之上，一座塔压在它上面时
  减半。MAIN 是起始位置处的大厅（`mainOf`），而不是 `AiPlayer.enemyBase` 的 "enemy hall nearest
  us"，后者是某人的扩张与是主矿一样经常；`anyBase`（那个旧档、整个）是最后手段，好让一个
  main 被夷的玩家仍能被了结。**一个已知扩张被问到它的 EDGE**（`reachable(b, h, hall)` →
  `SimWorld.canReachUnit`）。它以前被当作一个 POINT 问 —— 大厅的中心 —— 而 `canWalkTo`
  给一个点两格余量，可一座 Town Hall 的中心在自己被封的 stamp 里深四格：地图上每个扩张都读成
  不可达，于是每波和每次 press 都去 main（"currently they target only their main base"），而
  `expansionFirst` 的 roll 甚至从未被抵达。`tools/tests/sim-reach-building-test.cjs` 钉住两个答案。
  我们自己 NEXT 矿上的守卫（`expansionFoe`，别人先到时是一座建筑）以同样方式问。
* **扫掠**（`sweepPass`）：开场巡游回家后，每 `PlusProfile.sweepEvery`（Normal 120 秒、
  Insane 75 秒；Easy 从不侦察）同一套 scout 机器带一个工人绕最多 `SWEEP_STOPS` 个矿
  （`sweepStops`）：不是起始位置自己的、不是我们的、不是已知已被拿的、不是周期内看过的、
  且**不是仍有守卫的** —— 一个矿 `SWEEP_GUARD` 内的活 creep 意味着没人拿它，那也正是让工人
  不进营地的东西。离敌方起始最近的被留下并作为一条路线走。一个死的 sweep scout 不结束
  sweeping（开场巡游的 latch 是关于 THAT 走的）—— 下一个只是等两倍久。

### 一个 channelled ULTIMATE 从不被军队打断

报告：Priestess of the Moon、Keeper of the Grove 和 Shadow Hunter 取消它们自己的大招
*"to do things such as attack, move etc."*。施法者和腰带早已把一个正在施法的单位单独留下，
但 ARMY pass 没有 —— `commit` 每 `REISSUE_PERIOD` 重新瞄整个 squad、含英雄，而 cohesion
会停住一个冲在前面的英雄 —— 于是一次 Starfall 撑到下一次重新发令。`HELD_CHANNELS`
（Starfall `AEsf`、Tranquility `AEtq`、Big Bad Voodoo `AOvd`，以及其它 channelled 大招
Death and Decay `AUdd`、Earthquake `AOeq`、Stampede `ANst`）在 `issue`、以及在
`drainOrders` —— 每道军队命令离开的唯一一道门 —— 处，只要 `SimWorld.holdsChannel` 说单位在
其中一个里就被拒绝。不是每个 channel：一次 Blizzard 或 Drain 是一个英雄可以为走出一场输架而
放弃的短按。一张 Scroll of Town Portal 仍会打断一个；那次按是腰带的，且离开是那里的决定。

### 一次行军绕开路上的营地

军队那一半的、scout 一直走的弧（`safeLeg`，几何见 [the scouting
section](#the-tour-is-the-enemy-start-locations)）。一波被派去地图远侧的一个营地会走直线，
而一张 melee 地图上的直线穿过另外两个营地 —— 于是队伍带着已打过它*未被定价*的那些抵达它被
*定价*所对的目标。

`marchAim` 把 `commit` 里每个 attack-move 目的地、以及 `retreating` 里的回家走路，都经 scout
所用的同一个 `safeLeg` 路由：一个清掉每个活 creep 余量的下一个 **step** 而非一条路线，
每次重新发令重问。目标本身不动 —— `attacking`、`atGoal` 和 `stalled` 仍读真实目标 ——
于是一次绕行能延迟目标、且永不能丢掉目标。

**开发者自己的条件是它必须永不冻结**，三件事承载那个：

* **目的地 AT 的 creep 不是障碍。** `liveCreeps` 收一个 `except` 点并丢掉目标
  `MARCH_GOAL_CAMP` 内的一切 —— 一个余量加一个营地自己的 spread，因为 `creepCamps` 把相隔
  600 内的守卫岗连起来并交回它们的 *centroid*。没有它，`standOff` 每 pass、永远把目的地
  从那波被派去清的那个营地里拉回来，而一次对一个由营地守卫的基地的 assault 永不抵达。
  （scout 什么也不传且不受影响：没有东西把一个 scout 派 *at* 一个营地。）
* **一个不移动军队的绕行被丢弃。** `safeLeg` 能交回一个在我们头顶的点 —— 队伍已在一个余量
  内时 `standOff` 钳到零 —— 而一支被命令到它自己脚上的军队正是这条规则不许造成的冻结。
  在 `MARCH_STEP`（200）之下直线成立。
* **而且有一只看门狗。** 若绕行生效时锚在 `MARCH_STUCK` 秒里没能走过 `MARCH_PROGRESS`，
  绕行被关掉 `MARCH_IGNORE`（30 秒）、原逻辑跑 —— creep 营地和一切。`MARCH_STUCK` 是**十**
  秒、且必须远低于否则会先触发的两只看门狗（`PUSH_STUCK_AFTER` 20、`FREEZE_AFTER` 35），
  否则撤网是只在波已被注销之后才发生的事。

Cohesion 对 **waypoint** 量而非对目标，因为"谁冲在前面"是一个关于军队实际走的方向的问题。
在绕行上按目标判，整支军队读成 trailing、领头者根本从不被把住。

### captain 是 FIRST 英雄，然后第二个，然后第三个

`squadHero` 以前返回等级最高的英雄，而那错了两遍。AI 自己的英雄顺序（`heroId`/`heroId2`/
`heroId3`，在座位时掷）是它们被*训练*的顺序、因而也是它们被升级和装备的顺序，于是第一个是
走在前面的那个 —— 而按等级挑让 captaincy 每次第二个英雄 ding 时**中途换手**，那让
`creepNext`（门控在 captain 的生命上）和 `attacking`（captain 没了就结束 run）毫无意义。
第一个死时第二个接手，那个死时第三个。

**一个死掉的 captain 是兜底、不是耸肩。** `attacking` 现在把队伍放进 `retreating` 而不只是
结束那波：`endWave` 把它丢进 `massing`，其集结命令对任何已在打的东西被跳过
（`u.order === "attack"`），于是士兵留在营地里一个一个死掉。

**Easy 被抬了两个身体**（army 8 → 12、wave 6 → 10），在真实对局发现最底档太好打之后。
两个数都包含它们一直包含的东西：`armyFood` 是计划训练的士兵，`attackFood` 是*带*英雄的波
（`squadFood` 数英雄的五），于是那波是一个英雄和约三个士兵。

### 一支被打崩的军队不立刻回来（`refill`）

报告：*"the Computer+ AI on Easy re-attacks immediately after falling back"*。没有东西拦它。
一波唯一的杆是 `attackFood`（加 `waveGap`），而一场输架的幸存者 —— 一个英雄和两个走回家或
传送回家的士兵 —— 很常仍清得掉它，于是同一支破队疗好又走进打崩它的那场架。那读起来像一个
没注意到自己输了的 computer。

`PlusProfile.refill`（仅 Easy）在军队 **falls back** 时锁 `Brain.refill` —— 从玩家或营地
`retreat`（一次 `"stuck"` 撤退没丢东西、不算），或一波被全灭到最后一个身体 —— 且它设着时
`waveReady` 也问 `refilled`：在集结点集结的 SOLDIERS 是不是计划正在训练的整支军队？下一波
出发时清掉它。两个细节让杆够得到，各是一种它本会成为一个永不再攻的 computer 的方式：

* **杆是 PLAN 的数，不是 `armyFood`。** `army` 把一个 food 预算变成单位数、且份额向下取整
  —— 三 food 单位的七 food 份额是它两个、六 food —— 于是杆是同样那些行被定价后的结果
  （plus/plan.ts 的 `armyTarget`，`army` 自己现在也从它读行）。一座被夷的 Hunter's Hall
  把 Huntress 从计划和杆里一起拿掉。
* **减去经济留着的。** 行是绝对计数，于是一个被留在树林的 Ghoul（`lumberCrew`）是军队行所要
  的 Ghoul 之一、且从不被训练两次。

Easy 之上的档在接架前已给一架定价、并在 `retreatHp` 离开一架，于是它们派回去的波已被判过；
easy computer 的没有。

### 一个停下的 builder 被再派一次，然后退款

这一族里唯一一个 sim bug，且是 *"a night elf Computer+ on Easy trained no army, just the hero"*
的实际原因：Ancient of War 被夷、一个 Wisp 被派去立另一座，而它**停在到达半径外 3 单位**
—— 走路是到场址的 EDGE 标记（`SimWorld.buildApproach`），寻路器尽可能靠近那个标记 park，
而一座 12×12 场址的角比 `tickPendingBuild` 画的圆离其中心更远。一个握着 PAID build 的工人
不被任何东西重新派活，且一个 pending build 算作一个进行中的，于是 AI 再没放过另一座：
英雄独行、8000 金存着、直到对局结束。`tickPendingBuild` 现在把一个 `idle`、不动、且在触及
之外的 builder 当作 STRANDED：它被走一次到场址中心（在地基升起前是开阔地），第二次搁浅则
带退款取消该 build、好让下令者能再放一次。它是渲染器的，像 raise 的其余部分一样，于是它
覆盖玩家自己的 Peasant 与 computer 的 Wisp 一样多。

把 Easy 那一列读作一个玩家的描述：它造八个工人和十二 food 的 tier-1 士兵、从不扩张、从不造
塔、从不离开它的 Town Hall、七到十分钟后才来找你（每座掷自己的 —— `firstAttackSpread`
—— 于是一桌 Easy computer 不在同一 tick 全部离家）、整块地喂它的军队、且花十五秒才注意到
你在它基地里。那就是 issue #124 的 brief —— "must essentially be able to be beaten by players
who have played MOBAs" —— 写成数字。

### ……而 SECOND 个随 Keep 来

`extraHeroes` 刻意坐在 **expansion 之下**：一个英雄行在 AI 为它存四百金时暂停 build loop，
而放在扩张之上那次暂停正是一个 insane orc 从不建立第二镇的东西。那个推理是关于前五分钟的，
那时第二个英雄是奢侈品、第二个矿才是游戏。在 **tier 2** 反过来 —— 军队出去了、收入在跑，
而第二个英雄是一个天梯玩家买的下一件。报告为 *"make the Computer+ AI (Normal and Insane
only) be more keen towards training a second hero when it reaches tier 2"*；Easy 由它自己的
`heroes: 1` 排除而非由一次难度测试。

于是那一行被**在两个不同高度问两次**，tier 决定两者中哪个 ever 触发（`tierTwoHero`）。
tier-2 那份坐在哪就是它发不发生的全部：第一次把它放在扩张正上方，而那量出来完全没有变化
—— [`tools/tests/ai-plus-ladder-test.cjs`](../../tools/tests/ai-plus-ladder-test.cjs) 有二十个 build 里
十个到十分钟时 tier 2 带**一个**英雄、在它们三分之一的 pass 上停在第二个英雄自己那行。
**一行不必 unreached 才 unaffordable**：`OneBuildLoop` 花一份滚动预算，于是它上面的 tech
建筑、升级和 Castle 在英雄行被读到之前把金子拿走，每 pass、永远。它放到三者全部之上、
`army(coreArmy)` 之下 —— 后者是唯一绝不能被存过去的东西，因为一座没军队的基地不需要第二个
英雄，它需要一支军队。放在那里，每个 build 十分钟内派出两个英雄、且每条别的阶梯检查不变。

**……然后它又挪了，到核心军队正下方，且 Keep 升着时它 SAVES。** 报告：*"Computer+ AI
(Insane) being training their second hero VERY late after getting tier 2"*。带 `hero2@` 列的
阶梯 fixture 同意：24 个 Insane build 上第二个英雄在 Keep 后 60–150 秒才被要，且三个 build
（`human/knights`、`undead/fastexpand`、`nightelf/lategrove`）十分钟内从没要过。两个原因。
仍在它上面的行 —— Town Portal 预留、辅助建筑（人类的 Arcane Sanctum）和单位技能研究 ——
在它被读之前拿走金子，且对不死是那一百 LUMBER；而一个英雄在 tier-2 大厅立起前不合法
（`Requires1=TWN2`），于是存钱只在 Keep 完工后才开始。`tierTwoHero` 现在直接坐在
`army(coreArmy)` 下，且升级在大厅队列里时它为英雄的金**和木**发一行预留
（`AiPlayer.reserveGold(gold, wood)` —— 预留行为此长出一个木头半边）。之后：每个 Insane
build 在 Keep 后 0–16 秒要它，钉在 30 秒。

**……而 Keep 一立起它就在军队之上被 BANKED。** 报告：一个 Insane 人类 *"took quite a lot to
train its second hero after reaching tier 2"*。在 `army(coreArmy)` 之下它等核心军队填满 ——
tier 2 时那个地板升到 24 food，而一个 `army` 行是 `SetBuildNext`、每 pass 每行多一个士兵，
于是每 pass 用英雄的金子买了一个士兵 —— 而英雄的腰带从同一家银行逛出去、从不读阶梯。
所以一旦军队派出 `HERO2_ARMY`（`heroBanked`），那行上移到开局（班组、大厅、supply、祭坛、
第一英雄、Barracks）正下方，那里它的暂停把工人、商店和它下面的军队行本会花的存进银行；
而 `secondHeroHold` 在建造顺序为它存钱期间、含 Keep 的建造，把英雄的价钱从腰带所见的金子里
拿走（`Brain.heroHold`）。低于 `HERO2_ARMY` 时它仍像以前那样留在核心军队下。派出第二个英雄
的每一档。

此外暂停在两边都有界：它是**一次**购买（英雄一排队就没有东西重问 —— `ai.count` 数队列里
的一个工作），且 `releaseStall` 让阶梯越过一行已不再接近其价格的行。

### ……而 THIRD 个随 tier-3 大厅来，每个种族

报告：*"the orc ai doesn't seem to keen towards getting its 3rd hero. same for human … we should
have a logic that allows them get their 3rd hero as part of their tier 3 priorities."*
`tier3Hero` 曾是 orc 独有（在它的 `tier3First` 研究之后）；每个别的种族仍只有阶梯底部的
`extraHeroes`，而那一行错了两遍。它在滚动预算付过 tech、升级、攻城和扩张之后才被读 ——
在阶梯 fixture 上五个 Insane 人类 build 里两个（`sanctums`、`knights`）二十分钟内从没要过
第三个英雄 —— 且在 TIER 2 它甚至不合法。第三个英雄是 `Requires2` = tier-3 大厅
（`[Ofar] Requires1=ostr`、`Requires2=ofrt`；每个 melee 英雄一样），于是从 30 军队 food 起
那行是一笔死掉的 425 金预留、正坐在 `tierUp` **之上**：每 pass 把英雄的价钱从英雄在等的那座
大厅扣下。

所以 `tier3Hero` 是每个种族的，且是 `tierTwoHero` 的设计往上一 tier：tier-3 大厅在队列里时
它 SAVES 英雄的金木（`thirdHallGoingUp`，且 `secondHeroHold` 把那个价钱也交给腰带），
而大厅立起、带 30 food 军队在外后，它直接被 BANKED 在 `tier3Research` 之下、核心军队之上
（`tier3Banked`、`heroBanked` 的孪生）—— 于是 orc 自己的顺序（*Berserkers, then Bloodlust,
then the third hero*）仍成立、且每个别的种族先买英雄。`extraHeroes` 不再要第三个英雄。
在 fixture 新的二十分钟 Insane 跑上量过：每个到 tier 3 的 build 在大厅后 0–48 秒要它的第三个
英雄（钉在 60 秒）；`human/sanctums` 曾是 4½ 分钟、且两个人类 build 从没要。

### ……而不死的第二个英雄 ALWAYS 是 Death Knight

`PlusRaceTable.secondHero`，由一个种族陈述：无论一个不死 build 以什么开局，Death Knight 是
`heroId2`（`pickHeroes` 在第二/第三次抛硬币 AFTER 把他挪到其余之前，于是 roll 仍挑第三个）。
开发者的规则：Death Coil 是不死军队除雕像外唯一的野战治疗、Unholy Aura 是它被玩的速度，
于是一个把 Lich 翻到第二位的 Crypt Lord 或 Dread Lord 开局派出一支没有续航的 tier-2 军队。

### 军队上限在 PRODUCTION 处执行

`armyFood` 是承重最大的一个数，而*在哪*应用它就是全部要点。它是 `buildPlan` 里沿种族单位 mix
花掉的一份预算，于是一个 easy computer **要十二 food 的士兵然后就停止要**。改为封 *wave* 的
大小会产出一个造二十个 Grunt、用六个进攻、且你走进它基地时仍有二十个 Grunt 站着的 AI ——
那正是 "must NOT mass armies at all" 排除的。

上限属于 WHOLE 军队时（`wholeArmyCeiling`，Normal），给 mix 之外的身体定价（`offMixFood`）
并不够，而一个 Normal orc 被报在它的 FIRST 波带着两个英雄、一辆 Catapult、六个 Grunt 和
三四个更多出门 —— 20 上限上约 30 food 的士兵。四个漏，每个是一个没人收费的身体：

- **一个 mix 行的盈余。** 份额是绝对计数，而 mix 仍 NAMES 的一行被 `offMixFood` 跳过。
  一个（War Mill 之前）只有 Grunt 的开局把二十全花在六个 Grunt；War Mill 把 Grunt 份额降到
  四、Head Hunter 行在那六个旁边填满它的整份。每次重新加权 —— 一个 tier、一次 counter、
  `thenAt3` —— 同样棘轮。
- **侧行。** `siegeLine`、`always` 和 `antiAir` 是从不问上限的绝对计数，于是 Catapult 落在
  一支已经满的军队上。
- **不死的战斗 Ghoul。** 计划把整行木头（六）留作经济，但 `recruit` 只把 `lumberCrew`
  （约三分之一）留在树林、把其余走进那波。

于是 `fitted` 把每一行 —— mix 和 side 一样 —— 对 `soldierFood`（站着或排队的每个目录士兵，
减去 brain 真正的森林班组）量，带一份 per-pass 账本好让两行不能花同一份空间，且 mix 为侧行
所欠的留后手（`sideOwed`：从一开始的攻城、其 tier 立起后的雕像、触发把住期间的对空），
于是它们抵达在上限*之内*而非之上。一支满的军队只在它丢身体时再长。十分钟 headless：
之前 13–31 food 士兵，之后 13–21。

**上限在 25:00 于 Normal 取掉**（`PlusProfile.unlockAt`，经 `liveProfile` 读，brain 在那里建
计划的上下文）：从那时起军队可长到引擎自己的 food 上限，工人共享它。开发者：
"right now games tend to get stuck. we must unlock it after minute 25 so that games can finish
in all-out brawls" —— 十八 food（开发者要再少两个之前是二十）对一个较新的玩家早期是正确的
军队、四十分钟时是错的，那时两座满级的基地交换谁也推不过的波。Easy 和 Insane 从不解锁
（Insane 的上限已是 upkeep、不是 handicap）。从同一分钟起一个 Normal 波等
`lateAttackFood`（30）而非 `attackFood`（12）—— "late game waves should wait for a bit more
food" —— 否则解锁的军队以十二 food 一组的涓流走出去。

**每波的间隔被 ROLLED**（`rollWaveGap`、`WAVE_GAP_SPREAD` ±`waveGap` 的 25 %，从座位自己的
流，一波结束时重掷）：一个从一波末尾量起的固定间隔，在两支军队第一次在中间相遇时把两个
computer 余下对局同步了 —— 两波在一个 pass 结束，于是两个下一波在一个 pass 出发
（"the two Computer+ AI players decided to attack each other at the same moment"）。
Insane 的第一波出于同样理由得到 30 秒 `firstAttackSpread`。

**不死的第二波带它的 Meat Wagon**（开发者的决定）。在上限之下 wagon 根本不再来 ——
它的 Slaughterhouse 为同样稀缺的木头等在 Temple of the Damned 和升级之后、约十一分钟才立起，
而那时军队已填满上限。所以不死的攻城行是 EARLY（`PlusRaceTable.siegeEarly`：在第一座塔和
tech 建筑之上）、攻城的空间从 `siegeLine` 开始朝它工作的那一 pass 起被欠着（`siegeDue`）、
Statue 行不碰那份空间、wagon 可以拿走空间的最后一点哪怕略不足四（`fitted` 的 `roundUp`，
仅攻城 —— 最多超三 food），而 SECOND 波为在途的一个攻城单位最多等 `SIEGE_WAIT`（45 秒）
（`siegeHeld`）—— 绝不紧接一场赢架之后，那是那次赢买下的窗口（它曾是第一波之后每一波、
90 秒，被读作 "not keen on attacking"）。Headless：每个不死 build 在 9:40–10:20 有它的 wagon
出来，之前十三分钟没有一个有。

## 策略：一个种族是一张 build 表，不是一个 build

每个种族拥有几个具名 build（[`races.ts`](../../src/ai/plus/races.ts)）—— Human 玩
Riflemen-Priests-and-Mortars、双 Arcane Sanctum、Riflemen-and-Priests、tier-3 Knight build
或 Gryphons；Night Elf 玩 Archers-and-Huntresses、两座 Ancient of Lores 出的
Dryads-and-Druids-of-the-Claw、mass Dryads、Archers-and-Talons 或 Chimaeras —— 而一个在
**座位时**以权重、从 AI 自己的 RNG 流被掷出。同一地图上两个 Computer+ 玩家开局不同；
同一座位同一 seed 两次开局相同。

这些 build 是一个人会说得出名字的，那正是它们的要点：一个到 tier 2 的 orc 不是在
"going Shamans"，它是 Head Hunters 带 Shamans 和后面一个 Kodo，或 Grunts 与 Head Hunters
以 Raiders 和 Wind Riders 加强。一个值得掷的 build 点名一支 ARMY 和随它来的辅助。

ORC 是表被写成网格的种族。开发者的：*"the orc basically plays two builds, a blademaster
opening … and a far seer opening"*，而 tier 2 时各自走两条路之一 —— 两座 Beastiary 的
Raiders 带 Ensnare 和一个 Kodo（地图控制：争营地、扩张、打对方扩张），或 STANDARD 一座
Beastiary 加一座 Spirit Lodge 并直冲 tier 3 的 Berserker Upgrade 和 Bloodlust。于是四个 build
（`bmraiders`、`bmstandard`、`fsraiders`、`fsstandard`），各自 OPENING 在 Stronghold 长成
它的 tier-2 ARMY（`thenAt2`：`orcraiders2` / `orcstandard2` —— Head Hunters 作主伤害、
一两个 Grunt、四 Raiders 和 Kodo 作 `lead` 计数；开发者的 *"3-4 raiders and the rest should be
headhunters and maybe 1-2 grunts"*），standard 那个把它的 Fortress 扣到三个 Raider 出来
（`tier3After`，10:00 放弃 —— `TIER3_AFTER_LATEST`），四个都长进 `taurens` —— Berserkers、
带 Master Training 的 Shamans、以及 Berserker Upgrade 进来后的 Taurens（`waitFor`）。
Blademaster 开局把第二个矿 **WITH** Stronghold 拿（`expandWithTier`，它打开时钟并把行留在
原地 —— 上移过，它的 Great Hall 把阶梯扣在 Raiders 之上数分钟）并在那里买 Shadow Hunter；
Far Seer 开局堆 Head Hunters（`fsstandard` 出自两座 Barracks）、在 Stronghold 买 Tauren
Chieftain、并围绕他作为 build 的 CARRY 玩（`PlusStrategy.carry`，下）。两个两-Beastiary build
把 Fortress 把到自己的 10:00 时钟（`tier3Held`）—— Insane rush 是 standard 计划的。

一个 strategy 是一份**带权重的单位 mix** 和两个时钟，别无写下之物：

* 它需要的**建筑**从它点名的单位派生（`UnitRow.from` / `needs`）；
* 它取的**升级**是它的建筑能研究的无论哪些 —— 于是一个 Gryphon build 取 Aviary 的升级、
  一个 Footman build 不取，没有清单要跟上；
* 它开局的**英雄**是 build 自己陈述的那个（一个 Tauren build 开 Tauren Chieftain、
  一个 Bear build 开 Keeper of the Grove）、否则本族的。

两个可选子句越出一份单位清单，因为一份真实建造顺序会说一份单位清单说不出的事：

* **`factories`** —— build 被*命名所依据*的生产者份数：两座 Arcane Sanctums、两座
  Ancient of Lores、两座 Crypts。它是 strategy 唯一点名建筑之处，且只能说 mix 已隐含的某物
  *多少*（规则 2 存活）。一座 Sanctum 一次造一个施法者，于是一个其军队 IS 施法者的 build
  带一座时以半速抵达。`plan.ts` 在第一座 STANDING 后买第二座。
* **`thenAt3`** —— 一座 tier-3 大厅落地时这个 build GROWS INTO 的 build。一个到 Castle 的
  rifle 开局就是经典的 Knights-Priests-Mortars-Flying-Machines 军队；一个到 Fortress 的
  mass-Grunt build 是 Tauren 那个。它不是下面的中期策略切换：没有东西对任何东西反应，
  该子句是座位开局时掷下的 build 的一部分，而没有 `thenAt3` 的 build 永不移动。
  更早的 build 已摆到战场上的东西继续站在军队里 —— 后继者只决定*从此刻起* TRAIN 什么。

**施法者是军队的一份，绝不是军队**（`UnitRow.caster`、plan.ts 的 `CASTER_SHARE`）。没有
build 要一支只有 Shamans 的军队，可它仍可达，因为 counter 重新加权只能往一个方向推：
`counterScore` 把一个无武器的施法者留在平 1.0 —— 伤害表对一个技能什么也没说 —— 而它把
周围每个带武器的挪动，于是一个坏对局悄悄提拔它判断不了的施法者。军队的一半是上限，
设在不与一个 MEANS 施法者密集的 build 争执之处：双 Sanctum 把它的 Priests 和 Sorceresses
恰好留在它自己权重放的地方。

**难度挑哪些 build 在菜单上。** 一个 strategy 声明它瞄准的大厅 tier，而高于难度 `techTier`
的一个从不被提供 —— 于是一个 easy computer 只掷它种族最简单的开局，且在一个种族的 build
**全部**瞄准高于其上限时，它在最低 tier 的那些之间掷、而不是它玩的每局被交同一个 build
（其 `techTier` 反正把 mix 封在 tier 1，于是它派出的是那个 build 的 tier-1 那一半）。
Normal 和 Insane 都能掷任何东西，那正是把 Normal 抬到 tier 3 大半*为*什么：tier 2 时它被
关在每个种族大半张表之外。

我们掷 ONCE 并守住它。AMAI 在 `strat_minimum_time` 过后中期切策略；我们不，因为一次切换
放弃半建好的生产、而这里还没有东西量它值不值。Countering（下）和 build 自己的 `thenAt3`
是会动的两样，且两者都不是计划的改变：一个重新加权 build 已点名的 mix，另一个是 build 在
对局开始前写下的子句。

### 英雄：开局者是 build 的，其余是 PAIRINGS

开局英雄是 build 的（上）。第二和第三个是开发者自己的配对，以开局者为键
（`PlusRaceTable.combos`、plus/races.ts `HeroCombo`）且在 EVERY 难度应用 —— Easy 只是从不
到第二行、Normal 从不到第三：

| 种族 | 开局 | 第二 | 第三 |
|---|---|---|---|
| human | Paladin | Blood Mage，**Siphon Mana 优先** | Alchemist |
| human | Archmage | Mountain King | Paladin |
| orc | Blademaster（**Critical Strike 优先且点满**） | Shadow Hunter | Tauren Chieftain |
| orc | Far Seer | Tauren Chieftain（build 的 **carry**） | Shadow Hunter |
| orc | Tauren Chieftain（现在没有 build 以他开局） | Shadow Hunter —— **绝不** Blademaster | Far Seer / Shadow Hunter |
| undead | Death Knight | Lich | Dark Ranger (Black Arrow) / Crypt Lord (Impale) |
| undead | Crypt Lord（**Carrion Beetles 优先**）、Dreadlord | Death Knight | Dark Ranger |
| night elf | Demon Hunter | Keeper of the Grove / Naga Sea Witch / Pandaren Brewmaster | Alchemist / Priestess of the Moon |
| night elf | Priestess of the Moon（`potmbears`） | Demon Hunter / Pandaren Brewmaster —— **build 的 carry** | Keeper of the Grove / Alchemist |
| night elf | Keeper of the Grove | Demon Hunter / Pit Lord | Alchemist / Fire Lord (Lava Spawn) |

配对没说的地方，build 自己的英雄清单 AS WRITTEN 被遵守 —— 以前有一次抛硬币交换它的第二和
第三个，而那（加上 `taurens` 把 Blademaster 列第三）正是一个 Tauren Chieftain 如何被
Blademaster 接上。一个 `third` 是一列 OPTIONS、掷一个，且在一个选项内取第一个尚未派出的英雄
—— 那正是 "Alchemist，或按缺什么取 Tauren/Shadow Hunter" 的写法。Shadow Hunter 以 Hex 或
Healing Wave 开局（两套技能 build、掷一个），而施法者把 Hex 先瞄向 HEROES
（plus/casting.ts `HEX_HERO_FIRST`）。Paladin 旁边的 Blood Mage 是一台 mana PUMP
（`siphonTarget`）：Siphon Mana 抽干对面有魔法的无论什么、喂给一个短魔法的友方英雄 ——
对治疗者热切三倍 —— 而一个持有过半条槽的 Paladin 在 90 % 而非通常 75 % 把它花在 Holy Light
上（`HOLY_LIGHT_TOPUP`）。那个 channel 被 HELD 住、挡住军队自己的命令
（`HELD_UNLESS_DANGER`，挨着大招的 `HELD_CHANNELS`）：只要他高于 `SIPHON_LET_GO_HP`
（50 %）且军队不撤退，没有重新发令、attack-move 或 cohesion stop 打断它 —— 恰是那些会把他
走出危险的每道命令。每个以 Paladin 开局的人类 build 堆 RIFLEMEN（`knights` 的 tier-1/2 行
是 Rifleman 而非 Footman），且 Blacksmith 升着时 Footman 顶替是两个身体
（`FALLBACK_WHILE_TECHING`），不是十六 food 的核心军队。

**Tavern 是一家英雄商店。** 一个我们建筑都不训练的英雄在最近的 Tavern 被雇
（`AiPlayer.hireAtTavern`）：一个工人先走到它门口 —— Tavern 的 `Ane2` 只卖给在其 450 触及内
有单位的买家 —— 并在雇佣落地前是 `tavernRunner`，于是采集计划不碰它。在英雄 LEGAL 之前不
（`heroLegal`：下一个英雄的 tier，按我们已有几个索引），否则一个工人会站在门口等一座 Keep。
一张没有 Tavern 的地图、以及混乱之治（没有这些英雄）回落到种族自己的顺序。

同一条 tier 规则修好了一笔死预留：`extraHeroes` 在 TIER 1 要第二个英雄，而每个 melee 英雄
是 `Requires1=TWN2`，于是 425 金从它下面每一行（整支军队）扣下直到大厅升起来。它现在只在
英雄可买时问。

### Insane 专属 build：rush 和 fast expand

有一个 build 从不被掷；它在以某个英雄开局时 REPLACES 掷出的 build（`PlusStrategy.replaces`、
`insaneVariant`），仅 Insane。（曾有一个 orc 的、在所有 Far Seer 开局半数背后的 Head Hunter
rush —— Fire Lord 或 Beastmaster 第二、Stronghold 把到 6:00。它没了：开发者的 Far Seer
开局堆 Head Hunters *"while also teching up"* 并在 Stronghold 买 Tauren Chieftain，且 48 局
观察的 Insane 对局里 rush 平均 13:29 到 Fortress、对它取代的 build 是 9:46。）

* **Fast expansion**（undead，每个 Crypt Lord 或 Dreadlord 开局）—— 第二个矿在 2:30 时钟、
  两座 Crypts 的 Ghouls 和 Fiends，Halls of the Dead 把到 5:30。

### 一个 build 可以带的子句

* **`carry`** —— 一个不是开局者、却是 build 围绕其玩的英雄（Far Seer 开局的 Tauren
  Chieftain：*"basically the carry … gain a lot of levels and items through creep camps and
  shops"*）。他活着时是军队的 captain（`squadHero`：队伍集结在他身上、跟在他后面 creep），
  购物者先挑他（`shopper`），且他在更近的英雄之前拿走 `LOOT_WALK` 内任何掉落（`loot`）。
* **一个近战 CARRY 的装备**（plus/items.ts `CARRY_KIT`、`HERO_KIT`）：Potion of Lesser
  Invulnerability 几乎在一切之前被买 —— 从钱包出、为那个英雄先（`firstFor`）、野战门口也是
  —— 而 Scroll of Healing 紧跟近战腰带其余后面，然后是本族商店的一瓶 Potion of Healing。
  每个近战 carry 都拿到它（Blademaster 和 Demon Hunter 在各自开局、Far Seer 的 Tauren
  Chieftain、人类的 Mountain King、Priestess 开局的 Demon Hunter 或 Brewmaster），而 Tauren
  Chieftain 总是拿 —— 开发者的 *"potion of invulnerability should be a high priority purchase"*；
  上次 benchmark 里他八次死亡中六次是被 Lich。
* **Kodo Beasts 与 War Drums**：orc 的 tier-2 军队一个 Kodo、tier 3 两个（`lead`，于是倒下一个
  被替换），而 War Drums（`Rwdm`，一级，`Requires=ofrt`）是一个 Kodo 出来后被存钱解锁的行
  —— 它曾是用剩料买的普通三级行。
* **Insane 的早期 druid**（`UnitRow.insaneTier`，`tableForDifficulty`）：一个 Insane 暗夜精灵的
  Druid of the Claw 是 TIER-2 单位，而 `recruit` 把每个 druid 留在军队之外直到 Master
  Training（`Redc` rank 2、`heldAtHome`）—— 于是 Bear Form 落地时熊已站在家，而非在它之后
  才被训练。其它每档把 druid 留在 tier 3。
* **暗夜精灵的 tier-2 顺序**（开发者的）：第一座 Ancient of Lore BEGUN（一条 tier-2 辅助行）、
  SECOND HERO、然后 Tree of Eternity（`PlusRaceTable.tier3After`：`started` 一座 Lore、
  `heroes` 两个 —— begun 与 queued 都算，finished 从不算）。Tree 升级期间：一个 Dryad、
  ABOLISH MAGIC begun、然后 SECOND Lore（`SupportRow.moreWhen: { researching: Resi }`、
  `AiPlayer.researchBegun`），只有那之后才是 druids（bear build 的 `waitFor` 两座 Lores
  begun），第一只 druid 之后 Adept Training。两座 Lores 优先试过：实时里 Tree of Eternity
  在 12:00–13:31 来、而对 ~9:56，因为第二座 Lore 的 155/145 出自 Tree 的钱包。
  （`SupportRow.count` 对想要几个的行问比已 begun 的多一个。）
* **一个升级之前先有一个单位**（`UpgradeRow.forUnit`，开发者的长期规则）：每个属于某个单位的
  升级等战场上或队列里有它一个，其其它形态计入（`townCount`：熊是 druid、Berserker 是
  Head Hunter）。
* **一个不死 EXPANSION 是公平游戏**（`mayAssault`）：Insane 上它自己的不死基地杆不作用于一个
  不死扩张，于是一波可以推它早早拆掉 Haunted Gold Mine。旁边试过一条对不死 MAIN 的 70-food
  把住又移除 —— 48 局观察的 Insane 对局里面对不死的 24 个玩家中 16 个从没到过 70 food、
  暗夜精灵根本没攻、不死赢 21/23。Ensnare 等第一个 Raider（`forUnit`）。
* **Scrolls of Healing**（`ItemCtx.healScrolls`：Insane orc 总是、面对不死的任何 Insane 种族）：
  每英雄一张、野战门口紧跟无敌药水后；Insane 上圈内四个友方身体低于 68 % 时在一场架里读
  （`SCROLL_FIGHT_*`），且一个拿两张的英雄递一张给没有的英雄（`share`）。面对不死时每个
  RANGED 英雄还带一瓶 Potion of Healing 作为第一笔购买（`RANGED_KIT`）。这些对 orc 是
  Goblin Merchant 的货，于是在一张 Merchant 离家远的地图上它们在一个英雄路过时到。
* **远程英雄留在线后**（`backlinePass`、`backlineSpot`，Normal 和 Insane）：一场架里，一个
  在我们近战线中心之前、或 350 内有敌人的远程英雄被走到线后 300 并留在那里 1.5 秒。
* **Ensnare 与网**（plus/targeting.ts `PREFERRED`、index.ts `nettedPick`）：Raider 的 Ensnare
  对 Crypt Fiend、Obsidian Statue 或 Lich 值 ×3（开发者的），而一个远程单位在组的集火之前打
  一个它已经够得到的被网敌人（Ensnare 或 Web）—— 在一次 kill shot 之后，且绝不代替补掉一个
  英雄。
* **`HeroCombo.carry`** —— 同样，但为一个 build 无法点名、因为配对 ROLLS 他的 carry：
  Priestess of the Moon 的第二英雄、一个 Demon Hunter 或 Pandaren Brewmaster，无论哪个出现都是
  carry（`pickHeroOrder` 在座位时解析它）。
* **`waitFor`** —— mix 的一个单位（连其生产者）被留在外面直到一个条件成立，以
  `PowerSpike` 形状：人类的 Gryphons 在六个 Knights 之后、orc 的 Taurens 在 `Robk` 之后、
  暗夜精灵的 Chimaeras 在五只熊之后。一个单位连同其其它形态被计入（`townCountDone`），
  于是 Bear Form 的 druid 仍是 Druid of the Claw。
* **`notInsane`** —— 一个 Insane 从不掷（`rollStrategy` 的 `insane`）而其它档仍掷的 build：
  暗夜精灵的 `talons` 和 `dryads`，在 48 局观察的 Insane 对局里走了 0–4 和 1–5。
* **`expandWithTier`** —— 第二个矿在那座大厅立起的那一刻到期，且那行像一次赢架的扩张那样
  在阶梯上上移（`expand`、`withTier`）。
* **一个 build 的 `tier3Clock`** 现在即便对 Insane rush 也被把住（`tier3Held`）：一个点名它的
  build 已决定在那之前它的 tier-2 军队就是计划。
* **`PlusRaceTable.tier2Army`** —— 为第二 tier 存钱期间被把住的军队。人类的是 17
  （一个英雄和四个 Riflemen）而非默认 8，因为它的 2:00 tier-2 时钟让把住从第一个 Rifleman
  撑到 6:30 的 Keep：48 局观察的 Insane 对局里它 7:00 有两个 Riflemen、赢下 20 场已分胜负
  的 6 场。Headless，rifle build 现在从 4:30 把住 20 food（之前 11），其 Keep 约晚 70 秒立起。

AI 的随机流现在也 **SEEDED THROUGH A HASH**（`mixSeed`，src/ai/aiPlayer.ts）：
Park–Miller 的第一次抽取是 `seed × 16807 / (2³¹ − 1)`，于是一个小的 dev seed 总掷出它种族
表里的第一个 build —— 上面 48 局 benchmark 的每个 Computer+ 座位都玩了 `rifles`、
`headhunters`、`fiends` 或 `bears`。一个大厅的 seed 抽到 2³¹、从没显出它。

NIGHT ELF 的 tier 3 是 BEARS FIRST（开发者的 *"more bears on tier 3 … then … some chimaeras
after reaching around 5-6 bears"*）：`lategrove` 和 `chimgrove` 大半是 Druids of the Claw、
lead 行要八个、而 Chimaeras 等五个。一个 Priestess of the Moon 开局（`potmbears`）
在 Archers 之后进入同样的熊，而 Keeper of the Grove 像 Demon Hunter 那样带 Orb of Venom
（`HERO_ORBS`）。

**把单位送回家的法杖**（`staffPass`，index.ts）。Insane 上暗夜精灵买一柄 Staff of
Preservation（`[spre]`，Ancient of Wonders，`Requires=etoa`）、人类买一柄 Staff of Sanctuary
（`[ssan]`，Arcane Vault，`Requires=hcas`）—— 清单上高位、从钱包出、且在开局者而非 carry
身上（plus/items.ts `RACE_STAFF`）。任何带其中之一的英雄对我们一个低于 **15 %** 且尚未在家的
单位按它，HEROES 优先、然后近战（大身体优先）、远程最后（`staffRank`）；合法性是 sim 的
`itemUseError`。Sanctuary 自己的 stun 把住它的单位直到被治好（world.ts）。一个 Preservation
送回家的单位从落地那一刻被把住 —— `issue()` 和命令排空拒绝走它（`sentHomeHeld`），因为实时
量到集结把一个 28 hp 的传送 Archer 又走出去 —— 被走到一座有魔法的 Moon Well、在那里留到
95 %（`STAFF_RECOVER_TO`，不是普通的 65 %），且若它的走停在 400 浇灌之外就再送去另一口井。
以 Echo Isles 中间一个 10 % 的摆好单位实时验证：三个 seed 上都在一秒内传送并回满；
Sanctuary 54 → 519 / 535，15 hp/s。

两条第二英雄技能规则：Far Seer 的 Tauren Chieftain 以 WAR STOMP 开局并点满，而一个第二位
出场的 Mountain King 以 STORM BOLT 开局 —— 除非这个玩家已 SCOUTED 一个不死对手、其第一
英雄是 Dreadlord 或 Crypt Lord（`EnemyMemory.openingHeroes`，锁住），那种情况他以 Thunder Clap
开局（`mountainKingSkills`，每 pass 决定直到他被训练；Thunder Clap 那个选择是我们的）。
而人类的 carry 是 Mountain King，无论他何时派出（`PlusRaceTable.carry`）。

而 Batrider 按 **Unstable Concoction**（`PlusCaster.concoction`），它以前以 `NEVER`
坐在一个花掉该单位的按钮上：只朝爆炸范围内三个敌方飞行单位、或朝两个 Batrider 的生命值
（一只 Frost Wyrm、一只 Chimaera）按 —— 两条杆都是我们的。

### 失去一个 build 所由构成的建筑

一份建造顺序只在它的生产者站着时才是计划。它们不在时 —— 一次 raid、一个被夷的扩张 ——
`buildableMix` 回落到**该种族开局建筑仍能造的一切**：Sanctums 没了的人类出 Footmen *和*
Riflemen、丢了 Beastiary 的 orc 出 Grunts 和 Head Hunters。那是让一个 tier-3 建造顺序从它的
开局出来的同一行、从另一端问，且 build 自己一行恢复上线的那一刻它就让位。没有兵营站着时
它什么都要不了，那是对的：一行为我们造不出的东西会饿死它下面的每一行。

### 扩张是 BUILD ORDER 的一部分

每个 strategy 带 `expandAt` 和 `expandAgainAt`。一条守地的远程线在四分钟拿第二个矿；
一个打算在别处的 Raider build 在八分钟；一个空军 build 更晚。**这不是难度设置** —— 难度
贡献的全部是它将持有多少镇的上限、以及 `expandDelay`、加到 build 所设无论哪个时钟上的秒数。

时钟之上三道门，各答一个不同问题：*能不能*（难度的上限；一个空闲矿；金子；以及场址上的
creep，攻击阶梯先清掉它们 —— 见 `pickTarget` 的 rung 0）、*该不该现在*（strategy 的时钟，
**或**它已拥有的矿里矿脉耗尽 —— 一份建造顺序是计划、不是许诺）、以及 *安不安全*
（有敌对东西站在它某个镇里时从不）。

扩张行在阶梯里坐在 tier-up **以及第二英雄之上**，因为两者都是 AI SAVES for 的东西、而一行
被存钱的行把它下面的一切暂停。第二英雄在它之上时，一个过了自己扩张时间的 insane orc 根本
没建立过第二镇。

### 对 AIR 的回答是一次转型，不是一次重新加权

`PlusRaceTable.antiAir` 和 plan.ts 的 `antiAir` —— 一座 Workshop 出的 Flying Machine、
Troll Batrider、Gargoyle、Hippogryph。

重新加权 mix 是 "他们有很多 Footmen" 的正确回答、而对 "他们有 Gryphons" **完全不是回答**：
一个为空军重新加权的 Grunt build 仍是 Grunt build，而空中惩罚只是告诉它拥有的一切都不值钱。
所以这是整条阶梯里唯一立起一座建造顺序从没要过的生产者的行 —— 且被刻意 BOUNDED：
一座建筑和四个身体、叠在正在玩的任何东西之上，绝不切换到一支防空军队。每个种族的行点名它
的 DEDICATED 回答而非它最好的飞行单位（Flying Machine 和 Hippogryph 只打空中、不打别的），
那正是让它安全地螺栓到任何 build 上的东西。

它遵守与 countering 其余部分同样的三道门，于是它永不能变成雾绕过或免费升级：只有被 SEEN
的、只有出自我难度相信的样本、且绝不在完全不 counter 的难度上 —— 一个 Easy computer 造它
开局所开的、不管什么飞过它基地。"the enemy went air" 那条杆是 `counter.ts` 自己的
`AIR_HEAVY`、被共用而非重述，好让那行与重新加权不能对它意见不合。

**Insane MATCHES 空中**（`PlusProfile.antiAirMatch`）—— 开发者的 *"make sure that the Insane
Computer+ AI is also countering enemy air units etc. properly"*。三处不同：

- **一个计数，不只是一份占比。** `AIR_BODIES`（4）个被看见的飞行单位就是空中威胁、不管旁边
  走多少地面（`EnemyRead.airBodies`，从不设阈）。25 个身体的军队里五只 Frost Wyrm 是它五分
  之一 —— 低于 `AIR_HEAVY`、也低于 Insane 自己的 `counterShare`，于是单看占比读出 0 ——
  而它们照样杀一支打不到上面的地面军队。
- **回答会长大**（`antiAirCount`）：飞行单位一多于本族的四个，每看见一只就多一个防空身体，
  直到 `ANTI_AIR_GROWTH`（3）倍 —— 一个对空中的回答，绝不是一支空中军队。
- **那行坐在 tier 行 ABOVE**、核心军队正下方。在 `always` 旁边时，阶梯为一座大厅存钱而暂停
  期间它不可达 —— 而带 tier-3 rush，那恰好是一支空中军队到达的窗口。

人类的 Flying Machines 还得到 **Flak Cannons**（`Rhfc`、`Aflk` 对空溅射 —— sim 实现它），
一个 Flying Machine 出来后被存钱解锁的行。

### SIEGE 在 tier 2 加入军队

`PlusRaceTable.siegeUnit` 和 plan.ts 的 `siegeLine` —— Mortar Team、Demolisher、Meat Wagon、
Glaive Thrower。开发者的 brief：*"make Computer+ AI (Normal and Insane only) build more siege
units to grow its army — two demolishers or mortar teams or meat wagons or glaive throwers later
into the game would make a lot of sense."* 二十一个 build 里只有四个点名一个攻城单位，于是
多数军队到中期没有任何射程超过一座塔的东西 —— 而攻击阶梯已知道拿一个做什么
（攻城单位被瞄向建筑，`siegeTarget`）。

那行坐在 `antiAir` 旁边、形状像它：`PlusProfile.siegeUnits`（0 / **2** / **2**）个身体
ON TOP of the mix —— `army` 按单位类型问，所以这些是被加上、绝不从士兵里扣 ——
且生产者只在 build 还没有它、且它自己的 `Requires` 满足时（`ai.techMeets`；
一座 Workshop 要 Keep 和 Blacksmith）。"Later into the game" 是两道门：一座 TIER-2 大厅立起
（Glaive Thrower 在表里是 tier 1，可一支 tier-1 军队该在 creeping）和 `SIEGE_AFTER`（16）
军队 food 已派出。`setBuildUnit` 是绝对的，于是一辆丢掉的 Mortar Team 被替换、两辆站着不
预留任何东西。十分钟 headless 量过（tools/tests/ai-plus-ladder-test.cjs）：tier-2 时钟精确到秒不变，
到那时约半数 build 已多派 2–4 军队 food，即攻城（其余十分钟后抵达它）。

## Countering：伤害表，从它侦察到的东西读

> 在一局 TEAM 游戏里 "它侦察到的" 是**队伍的**、不只是这个玩家自己的 —— 见下面的
> [Scouting intelligence](#scouting-intelligence-the-team-scouts-once)。

Warcraft III 的石头剪刀布是一张表 —— `Units\MiscGame.txt` 的 `DamageBonus*` 清单，
Liquipedia 的 *Armor and Attack types* 页和 classic.battle.net 的
`armorandweapontypes.shtml` 渲染的同样数字。Piercing 对 Light 打 2.00、对 Fortified 0.35；
Magic 对 Heavy 2.00；Siege 对 Fortified 1.50、对 Medium 0.50。

所以 [`counter.ts`](../../src/ai/plus/counter.ts) **不含任何 counter chart**。它读
`DAMAGE_TABLE[attackType][armorType]`、由游戏自己的原始清单算出，这意味着一张重调矩阵的
自定义地图会带着 AI 一起动。

它如何工作：

1. **它只 counter 它 SEEN 的。** 在这个 computer 自己眼下的每个敌对 *player* 单位被记住、
   带时间戳 —— creep 被排除，因为一个 creep 营地不是一份要回应的建造顺序（把它们读进来让
   Echo Isles 在任一方造出一个士兵之前看起来像一支七十单位的 Heavy 甲军队）。目击会老化，
   于是读数读的是敌人 *now* 的军队。
2. **两三个单位是噪声；一支军队的三分之一是事实。** 低于难度 `counterShare` 的占比被从读数
   里整个丢掉。
3. **mix 被重新加权、不是被重写。** 每个候选单位得一个分数：它的攻击类型对所见的护甲占比，
   加上在敌方空中密集时为"能不能打上面"给的一大笔溢价或惩罚 —— 后半正是把
   "the enemy went Gryphons" 变成 "build Dragonhawks" 的东西，而没有任何伤害乘数表达它。
   分数以 `1 + (score − 1) × counterWeight` 挪动 strategy 自己的权重、且从不低于地板，
   于是 computer 仍 visibly 玩着它开局所开的 build。

**Easy 完全不 counter** —— 它造它开局所开的，不管什么走进它基地。Normal 要看见十二个单位、
且它军队的一半是同一样东西才相信，把 mix 挪三分之一、九十秒后忘掉。Insane 在六个单位和
四分之一占比时反应、全量挪动、记四分钟。

## 建造阶梯：一套 routine，每 build 一张表

一个 melee 开局在四种词汇里是同一个游戏，所以 [`plan.ts`](../../src/ai/plus/plan.ts) 是
一套 routine、[`races.ts`](../../src/ai/plus/races.ts) 是四张 id、权重和门的表。
`buildPlan` 里的块 ORDER 就是策略，因为 `OneBuildLoop` 沿清单往下预留金子**并在第一个它付不起
的单位行返回**：

> **金矿班组** → **森林班组** → *（不死：闹鬼矿）* → 大厅 → food → **祭坛** →
> **第一英雄** → 兵营 → 其余工人 → **商店** → **核心军队** →
> **tier 2，从 3:00** → **第一座塔** → tech 建筑 → **升级** → always → **扩张** →
> 额外英雄 → tier → 塔 → **其余军队**

那其中七个位置是在一局实时对局发话后被挪过的，且每个值得说明：

- **第一英雄按它 COSTS 定价 —— 什么也不花。** melee 开局的第一个英雄免费
  （authority 的 `hasFreeHero` token：0 金、0 木、只占 food），但 `AiPlayer.rowCost`
  按全额 425/100 给它定价，而一行 loop 付不起就暂停它。于是一个祭坛已立着的 Insane
  computer 坐着为一笔永不会被收钱的英雄存钱：报告为约一分钟后才开始训练一个。`rowCost`
  现在问宿主（`AiHost.hasFreeHero`），而实时里英雄在祭坛完工的同一秒被排队。

- **金矿班组第一、伐木工紧随其后。** `workers` 以前是一行要档的全部人数（Insane 14），
  而因为它是 `SetBuildNext` 行，它每 pass 要*再多一个* —— 于是阶梯一次一个 peon 地花掉
  金子、永远，而它下面的祭坛到达时什么也不剩。量到：一个 **Insane orc 在 2:30 有十四个
  peon、没英雄没军队**，其 Blademaster 终于在近五分钟出来。所以 `mineCrew`（每矿五个、
  加一个建造和侦察）去了最顶 —— 它也是**死工人的替换、以那里最高的优先级**，因为一个从矿上
  被杀的工人是已停掉的收入 —— 而其它一切挪到英雄之下。

  **……而且"最顶"必须照字面理解。** 后来报告：*"when its town gets raided/attacked and
  workers die, it doesn't replace them by producing new ones"*。那行一直在 ASKING ——
  班组目标是绝对的，于是一个死的矿工在紧接下一 pass 就让它短缺 —— 可仍有两行坐在它上面，
  且两者都按一座**建筑**定价：`meleeTownHall` 为我们任何一个有矿无大厅的镇要一座大厅
  （一个被夷的扩张 —— 385 金往上），以及 `mineBuildings` 在一个不死玩家持有一块未闹鬼的
  石头那一刻要一座 Haunted Gold Mine（225 金、且 **210 木**）。一次 raid 恰是银行最小的
  时候，于是那些行那时必定暂停 loop —— 且班组在它们**下面**时，按构造那个暂停是永久的，
  因为短缺本该用没人站着的矿出的金子清掉。一个天梯玩家先补工人、再用它挣的重建大厅。
  现在任何难度上都没有任何东西写在两行班组之上：一个 Easy computer 在它军队和经济*长*多大
  上省，而不是在它的矿有没有人上省。

  **速率也要紧，那是 `crewRow`。** `SetBuildNext` 预留一个工人的金子 —— 那正是让班组行不
  饿死阶梯的东西 —— 可它也意味着整个基地恰好**一个**工人在途，不管缺多少、多少大厅闲着，
  因为 `trainUnits` 往一座建筑放一个工作就走。一次杀五个工人的 raid 于是被经一座大厅一个
  一个修、而扩张的大厅什么都不做。班组行现在要绝对目标、**封在每座大厅一个在途**：
  一个基地上与 `SetBuildNext` 相同、两个基地上两条队列都填满、且绝不整份短缺 ——
  那正是这行最初被挪出的 `SetBuildUnit(12, PEON)` 陷阱。
- **……然后森林班组不得不回到上面，因为 "after the hero" 是 DEADLOCK。** 带着矿的五个和
  一个空闲，`harvestPlan` 恰好留**一个**工人在树林。阶梯下一行付不起的是英雄 —— 425 金和
  **100 木** —— 而 `OneBuildLoop` 在一行付不起时返回，于是它下面的一切停下，*包括本会雇
  第二个伐木工的那行*。在 Echo Isles 上量到：一个 Normal **暗夜精灵从 0:30 到 4:45 站在
  它基地里**、六个 wisp、没英雄、没有再一栋建筑、且**存了两千五百金**，而一个 wisp 一路
  砍到一百木。`forestCrew`（`LUMBER_OPENING`，再多四个）现在与 `mineCrew` 一起坐在顶部。
  它在那里安全、恰在旧 `workers` 行不安全之处：它是一个 **bounded** 目标 —— 十个工人然后
  停止要 —— 而非一行每 pass 永远要多一个。行挪过的同一局：**英雄在 3:01 而非 5:46、
  Ancient of War 2:01 而非 4:46、商店 2:31、tier 2 到了**。
  对 **undead** 同一行意味着 Crypt 和它的头两个 Ghouls，因为一个 Acolyte 不能砍
  （docs/undead.md）—— 一个先买祭坛的不死开局把起步 150 木中的 50 花在祭坛、100 花在
  英雄，然后什么也不拥有能再挣一根棍子的东西。
- **商店和开局在一起，不和 tech。** 它以前以"商店是想要而非开局"的理由在
  `techBuildings` 和 `upgrades` 之下 —— 而一行只有在阶梯 ever 到它时才是"更低优先级"。
  量到：一个 Normal orc **8:30 有三个 Grunt、没 Stronghold、没升级、没 Voodoo Lounge**，
  因为一行 200 金的 Grunt 从第三分钟起每 pass 暂停了 loop。一座 Voodoo Lounge 是 130 金
  30 木、比一个 Grunt 少，而它卖的东西正是让队伍活过接下来十分钟所由构成的 creep 营地的
  东西。`SHOP_AFTER` 现在是一个英雄自己的 food（5），也就是说：一旦有某个带腰带可填的人。
- **英雄排在 Barracks 之上。** 一座 Barracks 是从祭坛正为其存钱的 425 里预留的 160 金；
  量到，一个 1:17 祭坛已立着的 Insane orc 直到过了 3:30 才排队它的 Blademaster。一个天梯
  玩家在祭坛完工那一刻买英雄。
- **升级与 tech 建筑一起、在 tier-up 之上。** 一个升级行不能*暂停* loop（只有单位或扩张行
  能）但它能**不可达**，而它曾不可达：`tierUp` 和 `extraHeroes` 在 AI 为一座 Castle 或第二个
  英雄存钱时暂停 loop，而它们下面的一切数分钟不被读。那就是 "the AI never upgrades
  anything" 的全部。Forged Swords 一百金、让你已有的军队更好；一座 Castle 一千、落地前什么
  也不造。（`startUpgrade` 现在也 *reserves* 它花的，每个别的行早已这样做。）
- **……但 tier-up 有一个 CLOCK，且三分钟时它停止排队等轮到自己。** 上面那条规则是对的、
  也正是一个 computer 永远停在 tier 1 的方式：总有另一个升级、而一行 `SetBuildNext`
  军队行每 pass 要再多一个士兵、世界无穷。所以 `tierUpDue` 从 `TIER2_CLOCK`（180 s）起、
  在阶梯高处第二次要 tier-2 大厅 —— 那是一个天梯玩家大厅升起来时、也是开发者自己的
  "tier 2 transition starts at around 3-4 mins for all races"。那个 180 是**默认**：一个种族
  可以更想要它的第二 tier 并以 `PlusRaceTable.tier2Clock` 说出来，如人类所做
  （120 s —— 见下 *The human tiers a minute earlier than the other three*）。
  一个 pass 里问两次免费：第一次问启动升级、而 `TownCount` 数队列里的一个工作，
  于是第二次已被满足；而若第一次付不起，loop 根本到不了第二次。Tier 3 保留它底部旧位置
  —— 十分钟时有一支军队可花，而那里输掉对局的是 tech 越过你能防守的。

### 人类的 Scout Towers 变成某种东西

报告：*"Computer+ AI for Human is not upgrading their scout towers to Arcane Towers and Guard
Towers"*。塔行要一座 Guard Tower、别的什么都不要，而 Guard Tower 是 `[hgtw] Requires=hlum`
—— 一座人类建造顺序只在 tier 2 才立起的 Lumber Mill。于是那行在一个 tier-1 基地每 pass 被
拒，且比被拒更糟：`startUnit` 在 `setProduce` 被拒之前就给一行定价并从滚动预算预留它的金子，
于是一个永不合法的升级给它下面每行抽税、什么也没买。其 `Requires=` 为空的 Arcane Tower
根本从没被要过。

`PlusRaceTable.towerUpgrades` 以 human.ai 自己的形状（178–180、195–198、240–243、284）
说一座站着的 `tower` 变成什么：**每镇一座 Arcane Tower，其余每座 Scout Tower 一座 Guard
Tower**（`countDone(WATCH_TOWER) − count(ARCANE_TOWER)`）。没有 Cannon Tower —— human.ai
也从不要一个，且其 `Requires=harm` 是一座 Workshop。`towers` 按镇自己已完工的 Scout Towers
发行，且每个 id 只在 `AiPlayer.techMeets` 说它的 `Requires` 满足时 —— 于是一个 tier-1 基地
现在买 Arcane Tower、Lumber Mill 落地时买 Guard Towers。基础行不变、以折叠计数问
（一座 Guard Tower 对 `TownCount` *是* Scout Tower），于是一次升级绝不让它再要另一座
Scout Tower。钉在 [`tools/tests/ai-plus-ladder-test.cjs`](../../tools/tests/ai-plus-ladder-test.cjs)。

### Normal 和 Insane 至少一座塔

开发者：*"for Normal and Insane difficulty, make the Computer+ AI get at least one tower"*
—— 一座 Arcane Tower、Watch Tower、Spirit Tower、Ancient Protector。`towers` 从阶梯最底、
且只从 `TOWER_CLOCK`（8:00）起一路要它们，在 tier-up、额外英雄和扩张之下 —— 每一个都是
存钱时暂停 loop 的行。十分钟阶梯 fixture（现在为主矿的塔付钱而非忽略它们）在 42 次
Normal/Insane 跑里发现恰好 **ONE** 次 10:00 前有一座塔。`firstTower` 把主矿的第一座抬到
tier-2 行正下，门控在第二 tier STANDING（或一次威胁）和塔自己的 `Requires`
（`[owtw]` 一座 War Mill、`[uzg1]` 一座 Graveyard、`[etrp]` 一座 Hunter's Hall —— 全是它上面
的辅助行），而对人类 Scout Tower 随后变成它的 Arcane Tower。量到：每次跑都有一座 ——
多数 6:30–8:20、两个缺木的不死 tier-3 build 约 11:00 —— tier 2 精确到秒不变、
build 的 power-spike 建筑晚 0–30 秒（一个离群值、Insane chimaera 暗夜精灵，76 秒）。

### food 余量是 SUPPLY BUILDING 的，不是 Farm 的

报告：*"the Computer+ AI for Night Elf sometimes does not build enough moon wells, rendering it
unable to produce more army units."*

`supply` 里有两个数、而**两者都是人类的**。它留一份平的六 food 余量、且允许恰好一座 supply
建筑在途（`countDone + 1` 已被一座在建的满足，因为 `SetBuildUnit` 数正在升起的）。那是对一个
立 **Farms** 的玩家的公道描述 —— 80 金、20 木、**35 秒**、六 food —— 而它不描述游戏里任何
别的种族。一座 **Moon Well 是 180 金、40 木、50 秒、十 food**（`UnitBalance.slk`）：
最贵的 supply 建筑、比 Farm 慢一半 again，而暗夜精灵从同一个上限里为每个 Wisp 付一个 food。
六 food 的预警是 Farm 建造时间的大半、约 Moon Well 的三分之一 —— 于是精灵在它那一口井还
升着时撞到上限、停止生产。

两个数现在都问建筑自己：

* **余量是这些建筑中一座所值的 food**（`GetFoodMade`）—— Moon Well、Burrow、Ziggurat 十，
  Farm 六，那让 Human 恰留在它原来的地方；
* **上限真被 REACHED 后可以有两座在途**，且只在那时。被堵与近堵是不同位置：在那行下面
  什么都不能训练直到上限移动，于是第二座建筑预留的金子是本没有别处可花的金子。上限之下
  仍一次一座，那是让这行不把基地铺满的东西。

……而**第三**个数以一种只有一个种族能看见的方式错了。那行是 *relative*（"比我有的多
一个"），于是它必须数 `startUnit` 会数的东西 —— 而 `startUnit` 数的是 **`TownCount`**、
把**升级形态折进来**的 id（`TOWN_COUNT_EQUIVALENTS`）。有一个种族的 supply 建筑会升级，
而它正是 supply 建筑也是其**塔**的那个：一座 Ziggurat 变成 **Spirit Tower**
（`PlusRaceTable.tower` = `uzg1`）并继续造它的十 food。只问朴素 Ziggurat 时，那行说
*"我一座都没有，给我一座"*；`startUnit` 把 Spirit Towers 折回来、答 *"你有三座"*，
而**不死在对局余下时间里再没造过另一座 supply 建筑**。一次 raid 是引出它的东西，因为
`towers` 在一个镇受威胁那一刻触发 —— 一个 Normal computer 把每镇两座 Ziggurat 变成 Spirit
Tower、Insane 四座，而其中每一座都是 AI 永不替换的 supply 建筑。`supply` 现在问
`townCountDone`，于是比较两侧说同一种语言。

### 被夷的建筑：什么让它们回来

没有东西，而那就是设计。farm/supply 行是其中唯一 relative 的；**祭坛、兵营、商店、辅助建筑
和塔全是绝对 ask**
（`setBuildUnit(1, …)`、`guardSecondary(t, n, …)`），由一份每次从世界重建的计划每 pass 从零
重发。一栋被夷的建筑只不过在紧接下一 pass 让它的行重新短缺，阶梯随金子到来按阶梯次序把它买
回来 —— 那也是为什么这里没有东西需要注意一次 *death*。`ai-plus-ladder-test.cjs` 在 headless
经济跑的第五分钟为每个种族把这五类各夷一次，并钉住它们全都重新在进行（最坏 ≈ 180 秒、
铁匠在重建的 Barracks 后面）且玩家不被 food 堵住。

fixture 也抓到了这里被 *stated*、却在一个屏幕之下实现的东西：本族自己的铁匠属于
**tier-up 之上**（"a Forge is two hundred gold and makes the army you already have better; a
Stronghold is three hundred and fifteen and blocks everything under it while the AI saves"），
而它被发在坐在三分钟 tier 行之下的 `techBuildings` 里。于是从 `TIER2_CLOCK` 起铁匠实际上
在大厅之后才被买 —— 而一座被夷的 Graveyard（不死的 Crypt Fiends、它的 Gargoyles 和它每一项
护甲与攻击升级都出自那里）被排在 Tomb of Relics 和 Halls of the Dead 后面、花五分多钟才回来。
`supportBuildings` 就是那段话一直为它声称的位置上的那行；每个种族最坏重建降了三分之一到一半。

一栋建筑、**一行**。一座辅助建筑常常也是 mix 里某物的 `needs`（不死的 Graveyard 是 Crypt
Fiend 和 Gargoyle 的；orc 的 War Mill 是 Head Hunter 和 Kodo 的），而一个 pass 里被要两次的
建筑不只是不整洁：`startUnit` 从同一份滚动预算给每行分别定价，于是一个未满足的重复行为一笔
只付一次的款把价钱预留了两遍。

### 一份建造顺序点名它 INTENDS 的军队；开局士兵是派生的

一个 strategy 是一份带权重的单位 mix，而 mix 是一句关于这个 build 想*最终*拥有什么军队的陈述。
`races.ts` 里二十一个 build 中五个没有点名任何 tier 1 存在的东西 —— 暗夜精灵的 `bears`
（Druids of the Claw、Dryads、Mountain Giants）和 `chimaeras`、人类的 `gryphons`、
不死的 `aboms` 和 `gargoyles`。`buildableMix` 把 mix 收窄到*此刻*能生产的，那回来是空的，
而军队行什么都要不了。

**那不是安静的开局，那是死锁**，而理由是计划里每道 "don't tech with nothing on the field"
门都以 ARMY FOOD 陈述：`TIER2_ARMY` 在大厅升之前要 8、一个 `SupportRow` 要它自己的 `after`、
`TECH_AFTER` 在一座 tier-2 生产者之前要 12。没有东西可训练时场上唯一的 food 是英雄的五、
永远 —— 于是建筑等军队、军队等建筑。从一局真实对局报出：一个 Normal **暗夜精灵不训练
Archer**、一个 Normal **orc 不训练 Grunt**，而不死 —— 被报为没问题、且它*确实*没问题 ——
正常玩，理由把游戏给出卖了：**它的 Ghouls 出自经济、不出自 mix。** `lumberUnits` 与工人一起
坐在阶梯靠顶，于是 `aboms` 和 `gargoyles` 违着自己有了一支军队。

修法是一个玩家在那个位置所做的、也是每份真实 Bear 或 Gryphon 建造顺序写下的：
**以本族基础士兵开局、在它后面 tech。** 当 strategy 自己的 mix 造不出什么时，`buildableMix`
回落到本族的 OPENING SOLDIER —— 且像这里每个别的建筑和升级那样派生它、而非在表上点名
（plan.ts 的规则 2）：`table.barracks` 所造的、**不需要别的任何东西站着**、且既非攻城又非
飞行的最低 tier 东西。那是 Footman、Grunt、Archer 和 Ghoul。

那里面两个子句有分量：

- **"不需要别的任何东西站着"** 是让兜底不进同一个陷阱的东西。人类的 Rifleman 也是 tier-1
  单位 —— 而它等一座 Blacksmith，后者是一条门控在六 army food 上的辅助行。回落到它上会是
  再外一栋建筑的同一个圈。
- **"当 mix 造不出什么时"** 是让它保持为兜底的东西。建造顺序的一行恢复上线的那一刻，
  开局士兵停止被提供，而已买的那些只是站在军队里：一个 `bears` 上的精灵以 Archers 开局、
  在它的 Ancient of Lore 能造一只 Dryad 的瞬间停下。没有那个，每个 build 都会悄悄变成
  "基础士兵，然后 tech"。

在它后面还坐着一道支撑，`starved()`：若*即便带兜底*也真的没有东西可训练 —— 一个被夷的
生产者、一张没有基础士兵的自定义种族表 —— 辅助建筑和 tier-up 上的 army-food 门被抬起，
因为在那个状态下它们是让场地空着的东西、而非关于它的纪律。在一局 stock 游戏里它不可达，
而那正是它的要点。

`tools/tests/ai-plus-plan-test.cjs` 钉住全部：每个种族每个 build 在 tier 1 只站一座大厅和一座兵营
时都有东西可训练、兜底是正确的单位、它只在 mix 为空时被提供、且从没有东西在没有生产者立起
时被要。

### 一次 tier-up 按它 IS 的 UPGRADE 定价

"way too long at tier 1" 的另一半，而它是库里一个朴素 bug 而非策略问题 —— 所以它对
**经典** melee AI 拖得一样多，因为两个 AI 沿同一份 build 数组花钱。

一次结构升级在 WC3 和我们自己的 authority 里被收两栋建筑之间的**差值**
（authority.ts "upgradebuilding"：700/375 的 Stronghold 对 385/185 的 Great Hall 是 315/190）。
`OneBuildLoop` 按新建筑的整行给它定价 —— **一座 Keep 705 金 415 木**，对玩家实际被收的
320/210。于是每个 computer 每个种族坐着存比 tier-up 所费两倍还多的钱；而因为一个单位行在
付不起自己时*暂停* loop，阶梯里它下面的一切在那整段等待里也饿着。

`AiPlayer.rowCost` 现在从 **`upgradeSources`** 给行定价 —— 我们站着的、升级成它 id 的建筑，
忙不忙都算 —— 于是若我们没有任何升级成它的东西，`setProduce` 会 FOUND 那栋建筑而整行是
正确的价钱。

**……而 "忙不忙都算" 是同一个 bug 的后半。** 价钱以前被问于只看空闲的
`upgradeCandidates` 扫描，而一座队列里有工人的大厅在开局大半时间就是这样：每份存在的建造
顺序里工人行都坐在 tier 行之上（`mineCrew`/`forestCrew`/`workers`，plus/plan.ts），
且它们每 pass 重新填满队列。于是头两分钟里五 pass 中四 pass Stronghold 又被定价成 700/375，
阶梯停在那里 —— Barracks、tech、升级和军队行全在它底下。那正是开发者的报告：
*"stuck not building an initial army of grunts and/or headhunters and is also not teching up"*，
一次暂停产出两半。

**而定价对了它仍启动不了**，因为 `upgradeExisting` 要那座大厅闲着、而工人行让它一直忙。
`runBuildLoop` 现在先走一个 `holdForUpgrades` pass：这座清单里某行打算升级、且我们付得起升级
的建筑，在那个 pass 被从 `trainUnits` 里把住。它花一个工人几秒。没有它，一个 computer 只要
还想要工人就停在 tier 1 —— 而按 MINE 数的 `PlusProfile.workers` 下，那是一场扩张对局的大半。

钉在 [`tools/tests/ai-build-cost-test.cjs`](../../tools/tests/ai-build-cost-test.cjs)。

### ……而且没有东西永远暂停阶梯

`OneBuildLoop` 在第一行付不起时返回是 common.ai 自己的规则、且正是它让一份建造顺序成为顺序。
它悄悄假设短缺在**缩小**。它并不总缩小：一行在一个树林里没人的玩家身上短 LUMBER 就永远短，
而那行下面的一切再不被读 —— 包括本会雇一个伐木工、立起抬 food 上限的 farm、或训练一个自己
付得起自己的士兵的那些行。一次杀几个工人的 raid 足够走进它：`harvestGold` 是累积的且先来，
于是活下来的五个工人全回矿上、森林空着。

两样东西，一道支撑一条带：

* **`harvestPlan` 从不让森林空着**，而它做到那点是种族脚本自己的方式 —— 见下面的
  [*The harvest split is INTERLEAVED*](#the-harvest-split-is-interleaved-not-gold-then-wood)。
  `LUMBER_DRY` 地板（银行低于 100 时矿班组之前一把斧子）在它底下存活，给被削减到比主矿
  单独所需还少工人的基地。
* **`AiPlayer.releaseStall` 放一个 pass 过去。** 暂停只要还在 *earning* 就立着：见过的最小
  短缺棘轮下降、任何胜过它的 pass 重置计数。只有一行花了 `STALL_PASSES`（20）个 pass 而一次
  都没更接近价钱，才在**那一个 pass** 被放过，且只放清单里第一个这样的行。没有东西被放弃
  —— 紧接下一 pass 又问那行。

### 采集切分是 INTERLEAVED，不是 gold-then-wood

Computer+ 读的是 *每矿五个，然后剩下所有人去树林*。那是一句貌似合理的话，且不是任何种族
脚本所说的。工人能砍的三个都写同样四行 —— human.ai 623-626、orc.ai 628-631、
elf.ai 688-691：

```jass
call HarvestGold(T,4)
call HarvestWood(0,1)
call HarvestGold(T,1)
call HarvestWood(0,1)              // elf.ai asks 2 here
if <a second mine> then call HarvestGold(T+1,5) endif
call HarvestWood(0,15)
```

这些切片是累积且 ORDERED 的，于是那些行实际说的是：**第五个矿工不如第一个伐木工值钱，
而第二镇整班人不如第二个伐木工值钱。** 折叠成 gold-then-wood，优先级被反转，而它恰花在
最付不起的两个玩家身上：

- **一个 EXPANDED computer 根本不砍。** 三个镇是十五个金座位、对一份 Insane 档的十四个工人
  （`PlusProfile.workers`），于是尾部木头切片扫到 *nobody*。阶梯早期暂停所对的每行都以木定价，
  而一次没有木头收入的木头短缺永不缩小。
- **一个 RAIDED 的也不砍**，只要它每矿短五个工人 —— 那恰好是它正重建、最需要木头的时候。

所以 `harvestPlan` 现在把主矿的班组打开、把两个伐木工从缝里送过去，然后给每个别的镇配班组，
最后把其余扫进森林。

**不死是例外，而 undead.ai 也这么说**（647-652）：`harvest_gold(0..3)`，然后才是
`HarvestWood(0, WG)`。没有东西可 interleave，因为一个 Acolyte 不能砍（`uaco` `lumber: false`）
—— 它的金子是在 Haunted Gold Mine 跪成一圈的 Acolyte、它的木头是出自 Crypt 的 Ghoul，
于是两者根本不在争同一批身体、而尾部木头切片捡起那波没拿走的随便哪些 ghoul。
以 `PlusCtx.workerChops` 问 —— 一个关于这个玩家 WORKER 的问题 —— 而非以种族问，
于是一张给它的 Acolyte 一把斧子的自定义地图无需任何地方的种族清单就得到 interleave。

### ……而且没人闲站：计划之下的兜底

采集计划是**一列切片** —— 主矿五个、一把斧子、第五个矿工、又一把斧子、每座别的矿五个、
以及树林里四十个 —— 而一个没有任何切片够到的工人是一个完全没有工作的工人。成为它有四种
普通方式，而第一种是显出来的那个：

* **它不能砍。** 兜底的最后一个切片是*森林*，而对不死那是没人：一个过了它矿第五个标记的
  Acolyte 是计划没有行的工人，它在被训练的地方站到对局结束；
* **没有树** 在它被指派到的镇的 `sendToWood` 触及内（背水的基地、已被砍光的森林），
  于是一道命令都没发过；
* **它刚完成某件事**，在一个每个切片都满的 pass 上；
* **计划本身短**，因为它本会配班组的矿死了、未闹鬼、或被别人持有（`mineWorkable`）。

`AiPlayer.workIdleWorkers` 是四者之下的地板，且是开发者自己的规则：*"the Computer+ AI
should never leave workers idle, its fallback must be to send them to gather lumber or fill their
gold mine if it doesn't have 5 workers inside it already"*。金子优先，因为金子是建造阶梯上每行
被买所用的、且"那个矿是不是五个"是矿自己能答的唯一问题（`MINE_SEATS`；一个矿的班组被以
四种不同方式数，因为它在四个种族里三个是不同形状 —— 下竖井、在 Entangled Gold Mine 里、
在 Haunted 的圈里跪着、或只是走过去）；否则树林，试每个镇而非只 town 0。

它跑在 `applyHarvest` **之下**而非取代它，于是它只能把工作交给计划留着没活的某人：它唯一
看得见的单位是一个命令字面为 `"idle"` 的，而任何在采集、搬运、建造、修理、走路、或被军队
把住（`captainHeld` —— scout 和那波）的都被放过不动。Computer+ 调它；经典 AI 不变。

### ……而且也没人带着命令闲站：矿看门狗

上面两个 pass 共有一个盲点，且在一局真实对局里被看见：一个 Computer+ 人类的金矿班组
*"had stopped gathering gold altogether and were chillin in the worker line"* —— 五个 peasant
站在矿→大厅线上、每一个都握着一道采集命令、余下对局什么也不存。**带**命令的工人对两个
pass 都不可见、且理应如此：`applyHarvest` 把它算作已在岗（每 pass 重新发一个活班组是
`alreadyHarvesting` 处记录的碰撞 bug），而 `workIdleWorkers` 只能看见一个字面为 `"idle"`
的命令。无论什么楔住他们，上面没有东西会再问一次。

`AiPlayer.kickStalledMines` 是两者之下的看门狗。它的读数是**矿自己的金子**、不是银行：
`SimMine.gold` 在任何人的一个工人从竖井出来的每一次精确减少一车，而银行随每笔购买上下。
一个我们的矿在 `MINE_STALL`（40 秒）里保持同样的金子、而我们有一个班组被指派给它，
就是一个不在采矿的班组、不管它的命令说什么，而那个班组经漏斗被重新发令 ——
`sendToGold` → `issueOrder`，即一个玩家的点击所做的 reset：它把一个工人弹出竖井、
清掉一个 park 的 wait 和到达 latch、并重新给它寻路。只有场上的工人能被吩咐任何事
（authority 拒绝一道点名竖井里某一个的命令），而时钟在 kick 时重启，于是一个真够不到它的
矿的班组每个周期被轻推一次而非每 pass。周期是我们的；它只需长于两车之间最长的诚实间隙，
而一张 melee 地图最远扩张上一个徒步工人远低于它的一半。

同一份报告 sim 那侧是矿的单工人 latch，它现在点名其持有者（`SimMine.busyBy`）并由每个会等
它的矿工核对（`mineLatchStale`），且一个被 Stop 或传送从采集上拿走的工人先被弹出竖井 ——
一个没人持有的 latch 曾把整班人永远 park 在入口。Headless 钉在
[`tools/tests/ai-mine-watchdog-test.cjs`](../../tools/tests/ai-mine-watchdog-test.cjs) 和
[`tools/tests/sim-harvest-test.cjs`](../../tools/tests/sim-harvest-test.cjs) 里的 latch 检查。

### 它修理，且大厅压过一切

`SetPeonsRepair(true)` 在 `StandardAI` 里是无条件的（common.ai 792），所以这是 Computer+
在暴雪 computer 上没什么可改进的少数地方之一：它在座位时、每个难度设同一个 flag。
它背后的 pass 住在 native 所属的共享库层（`AiPlayer.applyRepairs`），并在
[`melee-ai.md`](melee-ai.md#setpeonsrepair--every-melee-computer-repairs-at-every-difficulty)
里描述 —— 大厅优先（按 `UnitBalance` 自己的 `TownHall` 类、不是一张种族清单）、**永远两个
工人**、且空闲工人先于伐木工先于矿工，因为金子是上面阶梯每个别的行被买所用的。

……而且没人被派向一座银行付不起修补的建筑（`REPAIR_FUND_SECS`，以工人自己的 `repairRates`
算三秒）—— **大厅也包括**。`tickRepair` 每 tick 收费、并在银行干掉的那一 tick 让工人起身，
而一个 computer 花掉它的每一枚硬币，于是一次银行空空的大厅豁免雇佣是一个 Acolyte 跪了
ONE frame、起身、下一 pass 又被雇：修理班组在大厅 "jittering"。

### 研究：技能解锁在前，且 Defend 只对远程单位

一个研究行既不预留金子也不暂停阶梯（`AiPlayer.startUpgrade`）；它用剩下的、按 LIST ORDER
被买。于是一个排在攻击和护甲各三级后面的解锁等全部六项：实时量到，一个 Insane 不死的 Web
在 13:21 到。所以单位技能解锁领每个种族的清单（plus/races.ts）：不死的 **Web**
（`[Ruwb] Requires=ugrv,unp1`）和 **Ghoul Frenzy**（`unp2`）、orc 的 **Berserker Upgrade**
（`[Robk] Requires=ofrt,ofor`，tier 3）和 **Ensnare**、人类的 **Defend**。每个仍只在它自己的
requirement 立起后被买。

**Defend 只在侦察到三个或更多敌方 PIERCING 单位后被研究**
（`UpgradeRow.when: "enemyRanged"`、`ENEMY_RANGED`，从 `EnemyRead.pierce` 读）：它只削 piercing
伤害、别的什么都不削，于是对一支 Ghoul 与 Grunt 军队那是 150/100 买空。（Easy 不做侦察读数、
因而从不研究它。）

……而一旦研究了就被 USED（`stancePass`，Normal 和 Insane）：`Adef` 在施法者的
`HAND_AUTOCAST` 清单上、且没有东西手动拿它，于是一个 Computer+ Footman 从不举盾。
有任何武装且敌对的东西 —— 一个单位或一座塔 —— 在 `DEFEND_LOOK`（850：恰过最长塔射程
`[owtw]`/`[hatw]` 800）内时开；没有可挡的、军队 `retreating`、以及一个被走出队列的
Footman（`pullPass`）时关，因为该姿态花他 30 % 移动速度。

### 第二座 Barracks 用 BANK 买，不是用 army food

`techBuildings` 把主生产者的另一份门控在 `armyFood >= 40 && gold > 800`，而前半
**高于三个难度中两个的军队上限**（`PlusProfile.armyFood` 在 Easy 是 8、Normal 是 30）——
于是两者都永不能造一座。它除此之外还是循环：一座建筑一次训练一个东西（`AiPlayer.trainUnits`），
于是一座 Barracks 无论玩家多有钱最多每三十秒一个 Grunt，而"先拿到大军队，再买第二座
Barracks"说的是"一旦不再需要就买一座"。Headless 量到
（[`tools/tests/ai-plus-ladder-test.cjs`](../../tools/tests/ai-plus-ladder-test.cjs)）：十分钟时每个种族的
一个 Normal computer 带着数千未花金子和一小把士兵。

金子阈值是文件自己的 800（`PlusProfile.factoryGold`）；去掉的是与它 AND 的军队子句。
最多 `factoryMax` 份（3；**Insane 4**），每存 800 多一份、且只在军队仍短于难度所允许时。
Insane 还从 tier 2 起无论银行说什么都把住 TWO（`producersAtTier2`）——
*"make the Computer+ AI (Insane) MASS more units"* —— 且它的波随 tier 长大
（`attackFoodPerTier`），于是军队在家站得够久以变大、而非整局每三十秒以十六 food 走出去。
（试过 500 金一份、在 tier 1 买下第二座 Barracks，那饿死了英雄和大厅。）

Insane 的腰带也留更多 MANA（`PlusProfile.eagerMana`、items.ts `RACE_MANA_EAGER`）：
本族两瓶 Lesser Clarity Potion 和每英雄一瓶 Potion of Mana —— 从 tier 2 起 `pman` 在四个
种族货架上都有 —— 且在半条槽时立刻吞一瓶（`MANA_LOW_EAGER`）而非三分之一。

### 核心军队随 tier GROWS

`CORE_ARMY_FOOD` 是 tier-up 之上唯一的军队行，而一次 tier-up 之下的一切在 AI 为它存钱时停下
—— 塔、扩张、以及最重要的 `army(profile.armyFood)`，那是军队的大半。为 315 的 Stronghold
存钱时把住十六 food 是合理的地板。为一千的 Fortress 存钱时它不是合理的，而一个从第六分钟
到第九分钟站在十六 food 的 computer 与游戏另一端所见的 "not building an army" 是同一份报告。
所以地板按站着的大厅 tier 是 16 / 24 / 32（`CORE_ARMY_PER_TIER`），全程由档封顶 ——
一个 Easy computer 的十二 food 上限从不被它悄悄抬高。

### ……而且在一场逾期的 tier-up 被存钱时它 STOPS growing

一旦 tier 行*过了它的时钟*，同一个论证从反方向跑。核心军队是 tier 行正上方的行、且它是一行
`army` —— `SetBuildNext` 每 pass 要再多一个士兵、永远、直到交给它的无论什么预算。于是时钟与
大厅之间的每一点核心军队是大厅没拿到的金子，那恰是阶梯整个排序为阻止的 "there is always
another soldier" 漏、从单独一行内部抵达。

所以 `coreArmy` 在 `tierUpOverdue` 时把住在 **`TIER2_ARMY`** —— 过了种族时钟、tier 2 还没
立起、难度被允许 tech。那两个数是说两次的一个数：计划坚持在 tech 前 *having* 的军队就是它
*在* tech 时满足于把住的军队。大厅落地那一刻把住结束，`CORE_ARMY_PER_TIER` 接手。

十分钟 headless 量过（`tools/tests/ai-plus-ladder-test.cjs`，现在打印第二座大厅和 build 自己的
tier-2 生产者何时升），带下面人类的种族时钟：

| 种族 | tier-2 大厅立起，之前 | 之后 |
| --- | --- | --- |
| human | 442–487 s | **336–379 s** |
| orc | 402–490 s | 362–405 s |
| undead | 398–589 s | 381–456 s |
| night elf | 466–510 s | 384–401 s |

没有种族为此在十分钟派出更小的军队 —— 大厅早落地连本带利把士兵还回来。

### HUMAN 比其它三个早一分钟 tier

报告：*"the Computer+ AI for Human seems to be delaying its tier 2 quite a lot… its first power
spike is related to Arcane Sanctums building casters like priests and sorceresses, so tier 2 is
very important and must be sought after."*

那是一句关于 RACE 而非关于难度的陈述，所以它在
[`plus/races.ts`](../../src/ai/plus/races.ts) 里被回答、而非在 `PlusProfile`。三件事错了，
且每一件都是人类专属：

* **`TIER2_CLOCK` 现在是默认，人类覆盖它**（`PlusRaceTable.tier2Clock`，**120 s**）。
  人类的 spike 完全在 Keep *背后* —— 一座 Arcane Sanctum 是 `[hars] Requires=hkee` ——
  于是不像其它三个，它等的时候没有便宜的半份计划可买。它也是开局最贵的种族：五个 build
  里两个以 Riflemen 开局，而它们是 `[hrif] Requires=hbla`，于是人类在它开始存钱之前先付一座
  Blacksmith *和*游戏最贵的 tier-1 士兵。
* **Lumber Mill 曾是一条 tier-1 辅助行**，而人类是唯一有两个那种的种族。从十二 army food
  起 120 金坐在 tier-up 之上、为一座**没有人类 tier-2 build 需要**的建筑：Knight 和
  Gryphon 是 `Requires=hlum` 且两者都是 tier 3，而它研究的 Masonry 和 Lumber Harvesting
  升级还要更晚才被想要。没有人类天梯建造顺序把 Lumber Mill 放在 Keep 前面。它现在是一条
  **tier-2** 辅助行。
* **Arcane Sanctum IS 一条人类辅助行。** 一条辅助行是"这个种族每个 build 无论 mix 都想要的
  建筑"，而五个人类 strategy 全点名 Priest、Sorceress 或 Spell Breaker —— 于是五个都想要一座
  Sanctum。留给 `techBuildings` 时它被派生在第二个英雄和其余 tech *之下*；作为 tier 2 的
  support 陈述时它直接坐在 tier 行后面。它的 `after` 是 0 因为门是 **Keep**：一条 tier-2
  辅助行在 `supportDue` 自己的 `r.tier <= min(techTier, tier)` 放它过去前不可达，而到那时
  tier 行所要求的 `TIER2_ARMY` 已在场上。

合起来：Keep 在 **336–379 s** 而非 442–487 落地、第一座 Arcane Sanctum 在
**426–468 s** 而非 552–581，而人类现在是四个种族里**第一个**到第二 tier 的、而非最后。
`tools/tests/ai-plus-ladder-test.cjs` 钉住两者。

### 不死的木头出自它的军队

`recruit` 拿走一切会打的，而一个 **Ghoul 不是 `isPeon`** —— 于是按 sim 里每个测试它都是一个
战士，那波在被训练的那一刻认领每个 ghoul。`captainHeld` 随后把 `applyHarvest` 挡在它外面，
而一个不死 Computer+ **整局不砍一根木头**。它是唯一一个木头出自其军队的种族，而它得说出来。

规则中 BANK 的那一半和它的两个数都是暴雪的 —— `Scripts\undead.ai` 205-219：*森林留 10 个伐木工
减银行每 120 木一个，其余全去进攻。* 它自我调节，那正是整条拿走而非挑一个常量的价值：
到 1200 木站着时每个 ghoul 都打。`recruit` 对一个数陈述两个方向，于是一个变短的班组把
ghouls 从那波**拿回**（最新的先）而非只是拒绝再加。

这适用于哪个种族被问于 DATA、绝不问于种族清单：若这个玩家的普通工人能砍
（`WorkerState.lumber` —— Peasant、Peon、Wisp）就一个都不被留下。只有 Acolyte
（`uaco`，`lumber: false`）抵达那条公式。

**但那个衰减是 LATE-game 规则，读到一个开局上它意味着相反。** undead.ai 有**两**个分支、
且只有第二个是衰减：在 OPENING 里那波**先**拿它的六个 ghouls 而 "the rest keep chopping"
—— 切分从那波一侧陈述、森林得余数。Computer+ 没有开局分支，于是它对开局跑衰减：一个
melee 不死头几个 ghouls 带着存下的 150 木到达，那里衰减要**九**个伐木工而只有五个，于是
每个 ghoul 都砍。英雄随后是 squad 里唯一的东西 —— 五 food 对八或十的 `creepFood` ——
而症状正是被报的那个：*不死英雄在自己基地站几分钟、别的每个种族都出去 creeping*，
直到银行长到约 600 木、衰减终于放出一支队伍。

所以有第二道上限且它是**我们的**：森林无论银行说什么都绝不超过 ghouls 的**三分之一**
（`LUMBER_SHARE`），两个上限取较低者。它们三分之二是军队 —— 这是唯一一个士兵与伐木工是同一
身体的种族，而一条让森林仅凭银行竞标它们的规则是一条把军队放进树林的规则。它按玩家的手
那样缩放：四 ghoul 开局后两个在树上、七个后三个、十个后四个、绝不整座 crypt。

同一个 pass 移除了*另一个*上限，那是同一想法的更老形状：一个伐木工以前只在 squad 低于
`attackFood` 时被拿进那波。留在 `lumberCrew` 旁边它把不死的**军队**封在一波上 —— 十四或
十六 food 之后的每个 ghoul 都回树林，于是唯一一个从森林里为军队付账的种族是唯一一个不能
拿它已造出的东西进攻的种族，那也正是本文件说 Computer+ 没有的规则（上限在生产处）。

### ……而且 WHICH ghouls：受伤的回树林

森林留多少是一个问题；那条线两侧是哪些 BODIES 是另一个。一个受伤的 ghoul 在树上比在线里
值钱两遍：它离开的队伍按**当前**生命定价（[`power.ts`](../../src/ai/plus/power.ts)），
于是交换做出的那一刻那波就更强、而非一个 Ghoul 治好自己所花的一分半之后 —— 且它边砍边
治，因为一个 Ghoul 在 blight 上回 **2 hp/s、离了它一点都不回**（UnitBalance `regenType`、
[undead](undead.md)）而 blight 正是它基地所在。

所以两边在任何东西移动前被排序：那波**外**的伐木工最新鲜的先、**内**的最伤的先。每次移动
随后都在两端之间 —— 把一个伐木工还给班组取最伤的、填那波取最新鲜的，且在两者之上有一对一
的 **relief**（`reliefCount`）：一个低于 50 % 的 ghoul 与一个 90 % 或更好的交换，循环在第一个
不值得交换的对处停。那两个数之间的间隙是 "it must not go back and forth" 的全部 ——
一个阈值会在 49 % 把一个 ghoul 换出、换进一个 51 % 的、下一 pass 又换回来。

Relief 只在 **home** 发生（`massing`，不是 `afield`）。在野地里那是两个孤独的 ghoul 朝相反
方向走过一张 melee 地图、其中一个带伤，而它们之间的营地吃掉两者。

**而且森林绝不取一个跟那波在外的 ghoul。** `serving` —— 班组可召回的伐木工 —— 只由站在家
`TOWN_RADIUS` 内的 squad 成员建成，而没有那个子句森林会在 *run 中途* 竞标那波：
`lumberCrew` 随木头银行动、而银行随建造顺序每次花费动。召回一次做两件事、都坏。它把
ghoul 丢出 squad，于是 `commit` 停止移动它、它所在那支队伍少一个身体打；而采集计划随后
让它**独自**穿过一张 melee 地图走回家 —— `serving` 按最差生命排序，于是总是打得最凶里
那个 ghoul 被挑中。那是被报的 *"the undead leaves its army at home"* 的一半。森林干脆等：
班组之上的一切在队伍回家那一刻被交给它，那正是一个玩家做同一件事的时候。

那个切分决定 ghouls 被*怎么*用。同一事实掉出另两样、且都在 `plan.ts`：

- **森林必须被 BUILT。** `lumberCrew` 分一个玩家已有的 ghouls；它不造任何。五个不死 build
  里两个（`aboms`、`gargoyles`）在 mix 里根本不点名 Ghoul，而它们之下该种族什么都不砍 ——
  所以 `PlusRaceTable.lumberUnit` 点名那个伐木工、`workers` 在工人旁边立起 `LUMBER_UNITS`
  个它们，作为经济而非军队。`LUMBER_UNITS` 是**六**，而第六个是 creeping 队伍而非森林：
  带三分之一在砍，六个 ghouls 是两个在树上、四个跟在英雄后面。一个 Ghoul 是 340 点生命、
  13 伤害、1.3 秒冷却（UnitBalance `realHP`、UnitWeapons `avgdmg1`/`cool1`），
  于是跟在 1 级英雄后面三个定价 √(3 × 10 × 340) × 1.35 ≈ 136、四个 ≈ 157，
  对 [`power.ts`](../../src/ai/plus/power.ts) 的绿杆 120 —— 而余量正是要点，因为 power
  从 CURRENT 生命读，于是一支三 ghoul 队伍在任何东西擦伤它的那一刻就不再是一支。
- **一个 Acolyte 不是伐木工，所以五就是那个数。** 一个矿五人班组之外的每个工人是站在队列里
  的 75 金 —— 对三个种族第六个去树林、对不死它哪儿都不去。`PlusProfile.workers`
  （Normal 11、Insane 14）是*一份经济*所值的工人、且只在工人能砍的地方才有意义；
  一个不能的种族得到 `MINE_CREW × towns + 1`，加一那个是 builder 和 scout。修复前量到：
  一个不死 Computer+ 在十九分钟有 **三十八个 Acolytes**。

### 不死祭坛是 `uaod`，不是 `utod`

`races.ts` 里一个词的一行花掉了不死它整个英雄游戏，且值得写下，因为两个名字在英文里读着像：**`uaod` 是 Altar of Darkness**（买英雄的地方）、
**`utod` 是 Temple of the Damned**（训练 Necromancers 和 Banshees 的地方）。表里把第二个点成了
它的 `altar`。

关于那个没有东西大声失败。`basics` 立起一座 Temple of the Damned、以为它是祭坛；
`firstHero` 看见一座站着并要一个 Death Knight；`SetProduce` 没有祭坛可用来造一个 ——
而因为**一个英雄行在 AI 为它存钱时暂停 build loop**，它下面每行余下对局都饿着。
那个不死 Computer+ 从没建祭坛、从没派英雄、从没派军队；它改做的是把整局花在英雄之上那
唯一一行、即工人上。

### 一次扩张由 ONE 工人建立、由 NEW 工人配班组

"When an orc expands it takes **all** its peons to the expansion" —— 而它确实。一个新镇的金子
切片找到五个已在给主矿配班组的工人、它们是最近的可用的身体，而 `applyHarvest` 把它们每一个
都挪了：主基地收入死停、好让扩张的开始。

一个玩家从不那样做。他们派**一个**工人去把大厅立起（那是 `AiPlayer.freeWorker`、
一个不同的问题），而新矿由**在它那里训练出的**工人配班组 —— 那现在自己发生，因为 plan.ts
的 `mineCrew` 按每个 *owned* 的矿要五个、而一个新镇在它大厅落地那一刻抬高那个目标。
让这成立的是 `applyHarvest` 里一个过滤器：**一个矿工绝不被从另一个矿上拿走**
（`onAnotherMine`，它也知道一个在 Entangled Gold Mine 里的 Wisp，因为其整班人是货物、
完全不显示采集命令）。伐木工和空闲工人仍是公平游戏 —— 它们不是已在流的收入，且趁大厅升着
把一个走过去正是一个玩家所做的。它对四个种族全成立。

### ……而一个 UNDEAD 扩张是 MINE，不是 Necropolis

报告：*"when undead is expanding, it doesn't use its acolyte to turn the gold mine into a haunted
gold mine, rendering the expansion useless."* 它正是那样做、而它建立那个镇余下对局什么也没挣。

不死是唯一一个扩张不是石头旁一座大厅的种族。它的 Acolytes 跪在一个**圈**里、而矿被闹鬼前
那个圈不存在 —— `SimWorld.issueGoldWork` 在 `hauntedMine` 为 null 时直接拒绝一道金子命令
（`[Errors] Blightminefirst` = *"Must haunt gold mine first."*，
[`undead.md`](undead.md)）—— 于是一座 Necropolis 自己是一栋建筑、不是一份经济。
更糟，从上往下它*看起来*像一个：`AiPlayer.townHasHall` 数范围内任何 depot，于是 `minesOwned`
把那个死镇读作一个工作的矿，而 `expand` 自己的上限随后阻止 AI 再拿一个。

`PlusRaceTable.mineBuilding` 点名那栋建筑（`ugol`，没有别的种族有），而 plan.ts 的
**`mineBuildings`** 在每一个持有一个矿、还没有它的镇要它。关于它四件事是决定而非管道：

* **扩张以它 FOUNDED。** `expand` 把 `table.mineBuilding ?? table.halls[0]` 传给
  `basicExpansion`，那是 `undead.ai` 自己说了四遍的规则 —— 它每个扩张点都读
  `ai.basicExpansion(mines < N, UNDEAD_MINE)`、从不读 Necropolis
  （undead.ai 179/215/302/322）。
  那也免费定下次序：`startExpansion` 调 `nextExpansion()` —— 它 *registers* 镇 ——
  在它问那行付不付得起之前，于是镇从那 pass 起存在、`mineBuildings` 在阶梯顶部捡起它、
  不管那一秒 225/210 是否付得起；
* 它坐在**阶梯最顶的 `meleeTownHall` 之上**，那是 undead.ai 自己的次序
  （undead.ai 299–302）、也正是那个 bug：一座 Necropolis 是 225 金、**没有木头**，一座
  Haunted Gold Mine 是 225 和 **210** —— 任何不死建筑里最多的木头（`UnitBalance.slk`）。
  在大厅行之下，扩张便宜的那一半每 pass 先被买、而挣任何东西的那一半被留在底下、与下面各行
  一直花掉的木争，那恰是开发者的 *"it only builds a necropolis"*。在它们之上，
  `OneBuildLoop` 自己的暂停做存钱：在这行之下没有东西花一根棍子直到 210 被存下。
  两者谁先完工仍满足 `townHasHall` 并让另一者退役，哪边都真实：真实游戏里一个不死扩张
  常常是闹鬼矿加一座 Ziggurat、上面没有 Necropolis；
* 它以 `townCountTown` 计数，于是一个已在进行的闹鬼不被要两次；
* **暗夜精灵刻意不在其中。** 一座 Entangled Gold Mine 是 `Aent` CAST 造出的、不是工人建的某物，
  且它从两个 AI 共用的库层发出（`AiPlayer.entangleMines`、
  [`night-elf.md`](night-elf.md)）。给精灵一条 `mineBuilding` 行会是一份要一个没有工人
  能建立的 unit id 的建造顺序。

经典 AI 一直做这个 —— `undead.ai` 的 `undead_mine(townid)` 是每镇一行 —— 于是这里缺的是
那行、不是那个想法。摆放是库的、且早已知道：`AiPlayer.siteFor` 把一座矿上建筑放**在矿上、
别处都不放**。

库里两样东西得随它改，且两者是同一个事实从不同方向抵达 —— 对一个种族扩张是一笔**木头**
购买：

* **`AiPlayer.startExpansion` 给木头定价**，像每个别的行（`startUnit`）一直做的。它只问金子，
  那在扩张永远是 Town Hall 时无害、对 225/**210** 的 Haunted Gold Mine 是错的：那行宣称自己
  付得起、authority 随后因缺木拒绝建造，而失败带着背后一份陈旧短缺以暂停回来。
* **`harvestPlan` 不给一个没人能工作的矿配班组**（`mineWorkable`）。`townHasHall` 对一座站在
  裸石旁的 Necropolis 说 yes，因为一座 Necropolis 按它自己的行是金 depot —— 于是计划派五个
  Acolytes 对着空无跪着、闹鬼花多久就多久，而切片是累积的，于是那五个在任何人被派去别处
  之前被数上。它问 `countAt(…, done)` 而非 `townCountTown`：一个仍在升的闹鬼是一个仍不能
  工作的矿，不管 build 数组怎么想它。

#### ……而且它只闹鬼一个 NOBODY ELSE IS ON 的矿

同一个种族报告：*"sometimes the Undead AI is NOT haunting the gold mine to expand to, but
sometimes it haunts a gold mine where an ally is expanding on, which is very bad"*
—— 而两半是一个词。`AiPlayer` 对坐在矿上的无论谁问 `hostileTo`，于是那个读数放过的唯一
座位是一个 **ally**。225 金和 210 木被放到一个队友的工人已站在里面的石头上；而因为那行坐在
阶梯最顶，一个为一个它永拿不到的矿存钱的不死是一个**在它底下也什么都不造**的不死，
那就是 "it is not haunting anything" 那一半。

所以 `mineTaken`（曾是 `mineHeldByEnemy`）关乎 *anybody else*、而非敌人，且它答
`nextExpansion`（别挑那块石头）和 `townHasMine`（一个其矿被别人拿了的镇不再是一个镇）
两者都需要的问题：

* 矿被 **wrapped** —— `SimMine.entangledBy` 为两个会立起一座的种族带着站在它上面的建筑，
  Entangled Gold Mine 和 Haunted Gold Mine 一样；
* 别人**的 depot** 在它上面，在 `EXPANSION_HALL_RANGE` 内；
* 别人的**工人**在它里面 —— 下竖井（`inMine`）或正把它的金子搬出来（`resKind`/`resId`），
  那是开发者自己的措辞：*"allow the haunted gold mine to be built only on gold mines that are
  not occupied by workers"*，且 `SimWorld.mineClaimable` 为暗夜精灵自己的右键读同一对。

**我们的直接赢**，而那个子句不是装饰：一个偷偷溜进我们自己大厅所站之矿的敌方工人，不许让
我们自己的镇读成别人的。且因为一个被 claim、其矿此后被拿的镇现在过不了 `townHasMine`，
`nextExpansion` 的第一个 loop 走过它、另挑一块石头，而非余下对局交回同一块注定完蛋的。

### 它捡东西

creeping 的全部要点，而 AI 一点都不做：它清掉一个营地、走开、把 Tome of Strength 和 Claws of
Attack 留在草地上给另一个玩家。`PlusItems.loot` 以腰带自己的时钟派最近的、有空间的英雄。
两类东西、一条规则：

- 一个 **powerup**（`ItemDef.powerup` —— tomes、runes、一袋金子）在接触时被消耗、从不被存，
  于是一个满背包不是障碍、且它值得为英雄带的无论什么走一趟。它还是永久的，那比商店卖的
  大半东西值钱；
- 一个普通 **item** 要一个空格，于是它只在该英雄有一个时才值得那一走。

只有英雄（melee WC3 里只有英雄有背包），由 `LOOT_WALK`（2200 —— 比一个 creep 营地宽，
于是刚清掉那个营地的战利品总在它内）界定，且**绝不在有敌对东西处于该物品 `LOOT_DANGER` 内
时**：一个为 Ring of Protection 走进活营地的英雄是一个为它而死的英雄。最后那个测试也意味着
一个营地自己的掉落一旦营地死了就干脆被收、没有特例。命令是 `getitem`、普通的右键，
而一个走向掉落的单位被集结和 `commit` 放过、恰如一个购物英雄。

**而一个正在 FIGHTING 的英雄不去地上购物。** `LOOT_DANGER` 围着 *物品*量，那对一件安静躺在
两屏外、而军队正在打决定对局那场架的掉落什么都没说 —— 而 `getitem` 替换英雄当时在做的无论
什么，于是整个 squad 集结所对的唯一单位为一本 tome 走出战斗。所以英雄在有任何能还手的东西
处于*它* `LOOK` 内时被整个跳过（`underFire`，腰带阶梯上每次按都称作 "this fight" 的同一个
读数）。二十秒后掉落仍在那里；架不在。

**……除了它 FEET 处的一件掉落。** 上面两条都是关于 WALK —— 走出架、走进活营地 ——
而一个在英雄 `LOOT_GRAB`（**200**，开发者自己的数 —— 曾是 50）内的掉落根本不是一次走：
它至多是越过引擎自己 150 触及（`PickupItemRange`）一两步，于是它在架中、且营地仍站着时被捡。
不过不是它落地那一瞬：英雄 NOTICES 它、稍后 0.5–2 秒才弯腰（开发者的带，
`lootGrabDelay`，从物品与英雄的 id 而非 `Math.random` 得出、好让每个客户端复现它），
由 `tickGrabs` 在每个 AI step 触发、因为注意到它的那个 pass 只每 0.35–2 秒跑。暂停结束时一切
被重新问，而一个其间被架带过 50 的英雄不被为它送回去。报告：一个 creep 死在杀了它的英雄
旁边的营地里，而英雄绕着它的物品打到整个营地倒下。腰带规则是那次走的（powerup 不需槽、
别的需要），一个握着 channel 的英雄被放过，且每件物品每 `LOOT_GRAB_RETRY`（10 秒）只试一次，
于是一次失败的 grab 不在架进行时被每个 loot pass 重发 —— 那一步被走一次、从不被争论，
那正是让它不把英雄 see-saw 的东西。比 50 更远的仍等营地。

### 一瓶多余的药水给没有的英雄

报告：*"if a hero has more than one healing/mana potion, it must try and give one to a friendly
hero that doesn't have one and has an empty inventory slot"*。购物者是站在商店的那个、而一件
掉落给最近的那个，于是一个英雄收了三瓶 Potion of Healing、另一个一瓶没有。
`PlusItems.share` 每 `SHARE_PERIOD`（2 秒）比较英雄的腰带：一个握着同类中两瓶或更多
（`potionKind` —— heal：`healSelf`/`healOther`/`replenish`；mana：`mana`/`manaRegen`；
一卷 Scroll of Healing 是军队的、两者都不是）的英雄把它的 LAST 一瓶递给 `SHARE_REACH`
（1500）内、没有那一类且有空格的英雄（`potionHandover`，纯的、钉在
tools/tests/ai-plus-items-test.cjs）。它是 sim 自己的 `giveitem` —— 给予者走进 `GiveItemRange`
—— 于是只给我们 OWN 的英雄、如游戏里，且绝不在任一英雄在一场架中时（`underFire`）：
那次走替换给予者当时在做的无论什么。

**MANA RELAY（Insane）。** 开发者的 *"pass a mana potion from a hero that has enough mana (more
than 80%) to another of its heroes that has mana lower than 40%"*：`potionHandover` 的 `relay`
档在其槽高于 `MANA_RELAY_FULL`、另一英雄低于 `MANA_RELAY_LOW` 且一瓶没有时，把给予者的
ONE 瓶 mana potion（不是多余的）递过去 —— 也给一个近战英雄。近战英雄自己的回赠规则
（近战英雄的魔法给施法者）在它的槽低于 `MANA_RELAY_LOW` 时退下，否则两者会把一瓶药水
来回递。

**Wand of Mana Stealing 给一个施法者。** 一个握着一根（`woms`，`[Aste]` 上任何物品）的
近战英雄把它递给 `SHARE_REACH` 内、槽 BIGGEST 且有空格的施法者 —— 用开发者的话是
Shadow Hunter。没有施法者时它留着并自己按。

**无敌药水以同样方式分享、且更远**（`potionKind` "invuln" —— 每个 `panic` 物品：
Potion of Invulnerability、它的 Lesser 孪生和 Potion of Divinity）。开发者的：
*"if a hero has more than one in their inventory, they must pass it to one of their other heroes
(if the target hero has inventory space)"*。第二瓶给持有 FEWEST 的英雄，前提是那至少少两瓶
—— 于是三对一扯平、而二对一从不被来回递。且 Insane 上 EVERY 英雄带一瓶（`invulnEach`）：
腰带的 `pnvl` 行要每英雄一瓶，一个短它 `MELEE_BELT` 那件的近战英雄先被服务、一个一瓶没有的
第二（`firstFor`，在 `shopper` 和野战购买 `itemChance` 里都有）。

### Obsidian Statues：一个管生命、一个管魔法

不死唯一的治疗者，且不像 Moon Well 它随军队走 —— 没有一尊，一支不死部队得在两场架之间回家，
而那在一张 melee 地图上*就是*那场架。五个不死 build 里三个根本不点名雕像，所以它是
一条 `PlusRaceTable.always` 行：**每个存在的不死 build 两尊**，且 `mixBuildings` 也读那份
清单，那正是 "the undead always builds a Slaughterhouse at tier 2" 如何被 *nowhere* 陈述 ——
它从想要那个单位掉出来，像这里每个别的建筑。

随之而来两处数据修复。`uobs` 被列在 tier 3、而不死自己的 tier-3 时钟过了十分钟，于是该种族
唯一的治疗者在游戏已定之后才到；它真正的门是 `[uslh] Requires=unp1,ugrv`
（Halls of the Dead + Graveyard）和 `[uobs] Requires=utom`、Tomb of Relics
—— 那也是这个种族的商店、本来就在升。

**两个技能住在每尊雕像上且都从同一个魔法池抽**，于是一尊两个都开的雕像哪件活都干不好。
`statuePass` 以稳定次序走过雕像、给**第一尊**生命 —— `Arpl` Essence of Blight 是让军队活着的
东西，而 `Arpm` Spirit Touch 只缩短等下一个技能的时间 —— 第二尊魔法、第三尊生命。
它每个 army pass 跑而非只在家，因为一尊雕像的活是治它正站在里面的那场架。

两个技能在 sim 里都不存在（`uobs` UnitAbilities 是 `"Arpl,Arpm,Aave"`，而它们*不是*
Moon Well 的 `Ambt` —— 那是一个单位走上去喝的电池）。两者都是绕雕像的无目标脉冲
（`spells.ts` 里的 `replenishPulse`，见 [`undead.md`](undead.md)），且两者都从不被花到
空无：`Area1` 内没有短于其槽的东西时脉冲在按处、也在 autocast 处被拒（`replenishRefusal`），
没有它一尊 autocast 雕像会在一片满槽上把池倒空。

**tier 3 时雕像在军队 BEFORE。** 在它普通位置下 `always` 行坐在 tier-3 Abomination 行下面、
后者每 pass 暂停阶梯，于是一个 tier-3 不死 "only pumped Abominations"、一尊丢掉的雕像数分钟
不被替换、或永不 —— 两份 Insane 不死日志一次只有一尊雕像、一份整个 tier 3 一尊没有。
plan.ts 现在在第三座大厅立起后直接在核心军队之上问 `always`（`if (c.tier >= 3) always(c)`）。

**……而 Abominations 引向 WYRMS 或 CASTERS。** 开发者：*"after reaching 3-4 abominations, it
should start trying to produce 1-2 frost wyrms or go down the route of producing more banshees or
necromancers"*。每个不死 tier-3 build 是两条路线之一、按座经 `thenAt3Or` 掷
（races.ts `THEN_WYRMS` / `THEN_CASTERS`）：两者都以四个 Abominations LEAD
（`leadUnits`，阶梯高位）；Wyrm 路线随后在三尊 Abomination 立起后加两只 Frost Wyrm 作 lead
计数，而施法者路线把它的 Necromancers 和 Banshees 留在 mix 之外直到那时、之后给它们加权
（`fiendcasters`、`ghoulcasters`、`abomcasters`）。那个把住是 `waitFor`，现在它把一个等待
单位从 LEAD 行以及 mix 里丢出去（plan.ts `waiting`），于是 Boneyard 也不在它被想要之前立起。
钉在 tools/tests/ai-plus-plan-test.cjs。

### Moon Wells：井必须被 ARMED

`Ambt` 在 plus/casting.ts 的 `HAND_AUTOCAST` 上 —— 那份文件刻意不为自己打开的一小列
autocast —— 这把决定留给军队管理器，而军队管理器从没做。于是一个暗夜精灵的井只倒给
`wellPass` 明确走到它们那里的单位。它现在给它拥有的每个 replenisher 上膛，那让
`tickReplenish` 的第三档给已站在井边的无论谁补满 —— 一口 Moon Well 为玩家所做的大半、
也是为一支刚走回家的军队所做的全部。那次走本身现在**先派英雄**：一口井的魔法有限，
而 squad 次序把前面士兵没喝完的留给英雄。

### 谁造它：不是下了洞的那个工人

`AiPlayer.freeWorker` 挑最近能立起结构的工人、且以前停在那里。一个**不在场上**的工人
—— Entangled Gold Mine 里的 Wisp、竖井里的 Peasant、Burrow 里的 Peon —— 站在它宿主自己的
坐标上，对一个金矿那是基地中间、因而比实际空闲的工人更近几乎任何建造点。于是它每次都赢
距离测试：计划摆放的每座结构把一个矿工从矿里拉出来、而空闲 wisp 站在它旁边树林里，
`applyHarvest` 下一 pass 送一个回去，而一个暗夜精灵 computer 整局把 wisp 放进放出它的矿。

它现在是两遍而非一个距离罚 —— 在场上严格胜过更近 —— 沉下去的工人仍最后合格，于是一个
每个工人都下矿的玩家仍能建造。`ComputerPlusAi.freeWorker`（挑 scout 的那个）有同一个洞、
且只问 `inMine`；两者现在都问 sim 自己的 `isOffField`。

四条规则贯穿它。前两条是库自己的行为；后两条是那个行为对一份朴素排序所做的事、且两者都是
靠看一局对局而非靠对代码推理找到的：

1. **没有要造不出的东西。** 一行的金子不管那行能不能启动都被预留，于是一个其生产者缺失的
   行静默饿死它下面的一切。所以每条军队/tech 行都门控在其生产者 *standing* 上。
2. **计数是绝对的**（`SetBuildUnit(n, X)` 是 "have at least n"），那正是让 mix 随 tech 打开
   自我重新平衡的东西：在 tier 1 要六个的 Footman 行、Knights 进 mix 后要三个，而站着的
   六个 Footmen 满足它。
3. **工人和军队行用 RELATIVE 形式**（`SetBuildNext` —— "比已完工的多一个"）。
   在一个拥有五个工人的玩家身上 `SetBuildUnit(12, PEON)` 预留 *七个 peon 所值*、
   九百金，并饿死它下面的一切：量到，一个 orc Computer+ 在三分钟到十二个 peon、
   没英雄、一个 Grunt。
4. **军队的大半 LAST，一小个核心高位。** 军队行总比金子多，于是中间的军队行意味着它下面
   永不跑 —— 量到，一个 insane orc 在七分钟没 Stronghold、一千一百未花木头。辅助建筑也
   *先于* tier-up 来，因为 tier-up 是 AI 真正存钱所对的行、而一行被存钱的挡住它下面的：
   一座 Forge 两百金、让你已有的军队更好，一座 Stronghold 七百。这与 `human.ai` 有的形状
   相同 —— "minimum melee defense" 靠顶、tech tree 在中、以及 "full up with more troops in
   general" 在底。

id 是暴雪的（`src/ai/ids.ts` 是 `common.ai` 自己的 globals 块）、每个研究位置也是
（`Units\<Race>UnitFunc.txt` 里的 `Researches=`）。*构成* —— 哪些单位、什么比例、什么次序
—— 是我们的，循标准天梯开局。

## 技能：角色，不是一张技能表

经典施法者拒绝其源帖未描述的任何技能、并把 transform 族点名为它唯一的一揽子排除。
Issue #124 要相反 —— "it must utilize ALL abilities, especially things like Bear Form" ——
所以 [`plus/casting.ts`](../../src/ai/plus/casting.ts) 被倒过来搭：

1. 每个技能有一个 **role**（`panic`、`heal`、`morph`、`disable`、`nuke`、`summon`、`buff`、
   `debuff`、`utility`），来自 melee 种族的一张表、而对别的任何东西**从技能自己的行派生**
   —— 于是一张自定义地图的技能被玩而非被忽略；
2. 那些 role 是一条**优先级阶梯**，而一个施法者按它最有价值的合法按钮、而非它命令卡上
   第一个。一个射程内有个将死 Footman 的 Paladin 先治疗再晕；
3. **目标被估值**、而非被数 —— 由一条*与军队共用*的阶梯
   （[`targeting.ts`](../../src/ai/plus/targeting.ts)，下一节）：一个施法者值两个半士兵，
   一个 nuke 落在它能补掉的那个、一个 disable 落在最健康的那个；一个范围技能落在 *value*
   最多的地方、而非身体最多的地方；
4. 一次 **reaction delay** 让一个技能不会在一个人本可按之前落地、更小的 role 词汇让新手
   根本不用半张卡、以及更糟的对架**读数**让它不瞄它确实用的那半。

合法性仍是 sim 的 —— `castUseError` / `castError`、点击时刻的门 —— 于是 Computer+ 永不能
比一个玩家所按的按钮更宽松。

Night Elf 的 **Dryads and Druids of the Claw** build 是让 issue #124 点名的那个技能在一局
正常游戏里可达的： `[Abrf]` 门控在 rank TWO 的 `Redc`，于是一个 build 得真的想要
Druids of the Claw、AI 才研究得够远拥有 Bear Form。

**Bear Form 根本没实现**，那正是 issue #124 的例子如何变成一次 sim 改动：`[Abrf]`
（和 `[Arav]` Raven Form）在 `KNOWN_ABILITIES` 里缺，于是 `buildInitialAbilities` 丢掉那行、
按钮从不出现，而一个 Druid of the Claw 够不到它存在所要打的身体。两者都是普通的 morph 形状
—— `DataA1` 点名普通单位、`UnitID1` 点名替代 —— 于是启用它们是两张表行和架在已存在的
`morphToggle` 上的两个 handler。表现侧见 [`spell-fx.md`](spell-fx.md)、机制见
`SimWorld.morphToggle`。

### 一波从它 OWN 的列瞄准 —— Impale 不是 Shock Wave 的行形状

报告：*"the Computer+ AI usage of Cryptlord doesn't really like to use the Impale ability"*。
那是算术、不是策略，且住在两个施法者共用的那一个 helper 里
（`waveDistance` / `waveHalfWidth`，[`src/ai/casting.ts`](../../src/ai/casting.ts)）。

`Units\AbilityMetaData.slk` 声明**三**个波组，而它们不以相同方式给 `Data` 列编号
（见 [`data/abilities.ts`](../../src/data/abilities.ts) 的 `NO_AOE_CURSOR`）：

| 组 | 成员 | 距离 | 宽度 | 伤害 |
| --- | --- | --- | --- | --- |
| `Osh1..4` | `AOsh`、`ACsh`、`ACst` | `DataC` 800 | `Area1` 125 = **半**宽 | `DataA` |
| `Ucs1..4` | `AUcs`、`ANbf`、`ACbc`、`ACbf`、`ACca`、`ACcv` | `DataC` 800 | `Area1` 100 = 半宽 | `DataA` |
| `Uim1..4` | `AUim`、`ACmp` | **`DataA`** 600 | `Area1` 250 = **整**宽 | **`DataC`** |

沿 Shock Wave 列往下读，Impale 的触及回来是 **75** —— 那是它的*伤害* —— 于是从没有敌人在它
里面、从没有方向是候选，Crypt Lord 根本没按过那个按钮。在*两个*施法者里，因为两者从同一个
helper 取触及。`sim/spells.ts` 自己的 `AUim` handler 读 `d(lvl, 0, 600)` 和
`(lvl.area || 250) / 2`，而这两个现在精确镜像它：一个施法者打分的走廊就是那波扫过的走廊。

开发者修复的另一半 —— *treat Impale like Shock Wave* —— 是它的 **role**。它曾被与 War Stomp
和 Thunder Clap 并列评为 `disable`；它现在是与 Shock Wave 和 Carrion Swarm 并列的 `nuke`，
那是它自己 tooltip 领起的东西（*"dealing `<AUim,DataC1>` damage and hurling enemy ground units
into the air in their wake"* —— 空中时间一秒、随伤害而来）。那也把它放回新手的卡：
`rolesFor` 只给 Easy `heal`、`nuke`、`summon` 和 `morph`，于是一个 easy Crypt Lord 一个进攻按钮
都没有、而一个 easy Tauren Chieftain 在 Shock Wave。

### Mana Burn 瞄的是一条 BAR，不是一个身体

报告：*"the Computer+ AI is not utilizing the Demon Hunter's Mana Burn at all"*。两个原因，
而第一个与 Impale 的完全一样。

**它在一个几乎没人有的词汇里。** `AEmb` 被评 `debuff`，而 `rolesFor` 把 `debuff` 只给
**Insane** —— 一个 easy 或 normal 的 Demon Hunter 一生都按不了它。那也不是一个边缘按钮：
`AEmb` 是两套暗夜精灵技能 build（上表）的 *fixed* 一半，于是这个 AI 派出的每个 Demon Hunter
在英雄 1 级学它、5 级有 rank 3。它现在是 `nuke`，那是它的 handler 和 tooltip 都说它是的
—— `sim/spells.ts` 最多烧 `DataA`、然后按它拿走的确切量造成 `spellDamage`，而
`NightElfAbilityStrings [AEmb]` 以 *"Burns mana … Deals damage equal to the amount of mana
burned"* 领起。`Units\AbilityData.slk`：`Rng1` 300、`Cost1` 60、`Cool1` 7/6/5、
`DataA1` 50/100/150。

**而一个 nuke 的瞄法对它来说是错的瞄法。** 一个 nuke 落在它能补掉的身体上；一次 Mana Burn
恰值它 TAKES 的 —— `min(DataA, mana)` —— 于是目标是一直在 *saving* 它的槽的无论谁、
不管其生命说什么。所以 `manaBurnValue` 是它自己的阶梯、两项宽：

| | |
| --- | --- |
| **谁持有魔法** | 一个英雄 `MANA_BURN_HERO` = 任何别人的 4×；一个召唤物 0.5×（它在自己的时钟上离开） |
| **这一按有多少落地** | 池子实际付得起的、本级自身灼烧的占比 |

那是开发者自己的规则 —— *primarily enemy heroes, enemy casters when there is no hero* ——
从一个数而非从一份清单掉出来。一个英雄的槽是 Storm Bolt、Frost Nova 和那场架所系的大招，
且它是场上唯一一条不会走开又满着回来的槽：英雄留住留给它的东西。在 4× 下，一个英雄只在
低于本级所能取的四分之一时才不再出价高于一个满槽 Sorceress —— 那是按钮在工作、而非它的
例外，因为上面已没有东西可烧。

英雄溢价被刻意**不**按 `heroFocus` 缩放，而这个 AI 里每个别的英雄偏好都按它（`bodyValue`）。
那个旋钮是 ANTI-CHASE 规则 —— 军队可被拉向一个它补不掉的英雄多远 —— 而这不是一次追击：
Mana Burn 是一次 300 射程、朝*已经*在 Demon Hunter 面前的无论谁的按。难度在这里仍改的是
那一按来得多晚（`castDelay`）和落在错身体上多经常（`castMistake`）。

**它下面的地板是目标自己最便宜的按钮。** sim 已拒绝任何没有 mana POOL 的目标
（`TARGET_RULES` 里一条 `manaPool` 规则、游戏自己的 `Cantmanaburn` —— 一个 Demon Hunter
根本不可以挑一个 Footman），可一条里面什么都没有的池子合法且无用，而花 60 魔法从一个被抽干的
Sorceress 拿走 4，正是让一个 AI 看起来像为了按按钮而按按钮的东西。`manaBurnWorthIt` 在目标
仍能付得起它 OWN 技能之一时继续烧、付不起时停 —— 从目标正带的无论什么上的 `Cost1` 读出，
于是它不需我们的常量，且那恰是这个技能所*为*：一个低于其最便宜技能的英雄已在架的魔法之外。
它被应用在合法性处、而非作为分数上的罚，于是 misclick 也不能落在那里。

### Destroyer：一尊被刻意花掉的雕像，以及一个会进食的驱散

`Rusp` Destroyer Form 在不死的升级清单上（出自 Slaughterhouse；
`[Rusp] Requires=unp2,utom` 让它自己等 Black Citadel），而 `Aave` 是一个带自己规则的
`morph`（`destroyerWanted`），因为那一按是永久的、且它花掉该种族唯一的治疗者加 100/50/2：

* 一尊**快要丢掉**的雕像（`NEAR_DEATH`，在一场架里）被变形，不管是不是最后一尊 ——
  "Morph your low health statues into destroyers and produce new ones to replace them"
  （Liquipedia，Obsidian Statue）；`always` 重建它，因为它只数 `uobs`；
* 否则只在架里有**值得吃的魔法**时（`DESTROYER_MAGIC` 个 Devour Magic 会付账的身体、
  或敌方施法者）且**仍有第二尊雕像在治疗**时；
* 从不超过 `DESTROYER_CAP` 个 Destroyers —— 对一个对手两个、一局队伍游戏四个
  （"one or two Destroyers are needed when playing alone, but in team matches three or four"，
  Wowpedia）。

一尊已被 ORDERED 进该形态的雕像算作一个 Destroyer：身体只在命令触发时变，而以前一个 pass
里被读到的两尊雕像都在此之前变形。

`Advm` Devour Magic 在 `DISPEL_CODES`（sim/spells.ts）里且被评 `nuke`，于是每个难度都按它、
`pickSpot` 把它当作一个驱散瞄 —— 两侧、`worthDispelling` 逐身体、从不在我们自己的召唤物上。
那些恰是付账给 Destroyer 的身体（敌方 buff、友方 debuff），且它是该单位唯一的魔法。
`Aabs` Absorb Mana 在 `NEVER` 上：`targs1 = player` 派生出一个 HEAL，而 Destroyer 走回家
倒空它自己的雕像。

### 技能 build：一个英雄的十级被 ROLLED，不是固定

`PlusRaceTable.skills` 带每个英雄一份十级 build 的**清单**，而 `pickHeroes` 按座掷一个、
从 AI 自己的随机流、像建造顺序和英雄顺序那样。在它之前是每个一份，于是每张地图上每个
Computer+ Blademaster 以完全相同的方式花它的等级。

每份 build 取同一形状，且那是英雄等级规则逼出的形状而非一种风格 ——
**A B A B A · ultimate · B · C C C** —— 因为一个 rank 花英雄等级 2n−1（rank 2 在 3、
rank 3 在 5）而大招在 6 解锁。于是头两项点名英雄实际玩的那对，而 index 7 起的一切是它
留下的技能。

melee 英雄里一半在卡上有不止一个真实答案，而它们是有替代项的四个：

| 英雄 | build |
| --- | --- |
| Blademaster | Wind Walk + Critical Strike · Mirror Image + Critical Strike |
| Tauren Chieftain | Shock Wave + Endurance Aura · War Stomp + Endurance Aura |
| Demon Hunter | Mana Burn + Immolation · Mana Burn + Evasion |
| Mountain King | Storm Bolt + Thunder Clap · Storm Bolt + Bash · Thunder Clap + Bash |

另外八个带一份 ONE 的清单而非第二个字段，于是有单一形状可读、没有东西要跟上。
一个开 Death Coil 的 Death Knight 和一个开 Frost Nova 的 Lich 不是缺变化 —— 它们就是答案。

### Immolation 是唯一一个有 OFF 的按钮

一个英雄按的每个别的技能被花一次、之后什么也不花。`AEim` 是例外、且它自己的行这么说：
`Cost1` 25 点亮它、然后只要它烧着就每秒 **`DataB` "Mana Drained per Second" = 7**，
直到 `DataC` 的 10-魔法缓冲把它掐灭。一个为一个 creep 营地点亮它、之后再没按的 Demon Hunter
带着一条空槽到达下一场架 —— 没有 Mana Burn、没有 Metamorphosis。Ubertip 从两侧恰为此写：
*"Drains mana until deactivated." / "Deactivate Immolation to stop draining mana."*

`douseImmolation` 是它自己的一个 pass 而非阶梯上一档，因为 `tryCast` 只回答 *对着某物按什么最好*、而这是相反：没有东西可瞄，那恰是条件。
一旦 `IMMOLATION_HOLD`（4 秒，我们的）内触及范围没有敌对东西，它就把火灭掉 ——
一个 dwell，否则一个追营地里最后一只 Ghoul 的英雄在踏出 `MIN_LOOK` 那一刻灭火、一秒后再付
那 25。两半不可能打架：`wants` 要 `engaged` 才重新点亮一个 `buff`，而 `buffFree` 在它烧着时
看见 `BEim`。

### Mirror Image 是唯一一个效果是 BODIES 而非 buff 的 buff

**……且它从不在 INVULNERABILITY 下被按**（`stripsOwnShield`，src/ai/casting.ts）。
那一按 "Dispels all magic from the Blademaster"（`[AOmi]` Ubertip），而 sim 照字面理解
（`startMirrorImage` → `wipeAllStatus`），于是在一瓶 Potion of Invulnerability 下它驱散药水。
开发者的：*"make sure that the AI doesn't use Mirror Image while under the effect of
invulnerability"*。一条规则，由按它的三处都问：Computer+ 施法者的 `wants`、
creep vanguard（`mirrorVanguard`）和经典 AI 的施法者。

报告：Computer+ orc *"seems to be spamming the Mirror Image ability instead of waiting for the
mirror images (illusions) to die first"*。`buff` 档上别的每个东西都在施法者身上留下 `buffFree`
能看见的某物，于是一个已起的技能从不被重按 —— 而 `AOmi` 留下的是 *bodies*。它的
`BuffID1` 是 `BOmi`，而 `BOmi` 根本不是 Blademaster 携带的一个状态：它是一个 image **pops**
时带的效果（`MirrorImageDeathCaster`）。于是数据里没有东西说"你已经做过这个"，而带 `Cool1`
= **3** 对 `Dur1` = **60**，那一档在架持续的每三秒触发。

那比只是浪费更糟，因为一次重施所做：`SimWorld.startMirrorImage` 在放新的之前
**unsummons 施法者的每个 image**（"a re-cast replaces the pack"）。于是一个按冷却按它的
Blademaster 花 100 魔法扔掉上一笔 100 买来的三个身体、一遍又一遍，且从没真正被任何东西
遮住过。

`imagesStanding` 是那道门，且它对 sim 自己的 link 问而非记住：`SimUnit.illusionOf` 是一个
拷贝被*从*之造出的身体的 id（[`illusions.md`](illusions.md)），于是它恰是一次重按会 pop
的那个集合。由同一英雄的 **Wand of Illusion** 造出的 double 也算、且应该算 —— 那一档所为了
是敌方分不出与英雄的、队列里的身体，而那些已经是一些了。

### Wind Walk 是两个按钮，当成一个按会浪费它

`[AOwk]` 是 "一个技能一个 role" 的例外，而它以肉眼可见地坏掉挣得那个例外：
*"the Blademaster hero is not using its Windwalk ability correctly — it seems to like to use it
and just stay in the fight invisible."* 它自己的 `Data` 列说明为何（AbilityMetaData 把它们
命名 Owk1/2/3，而 [`spells.ts`](../../src/sim/spells.ts) 花全部三个）：

| | | |
| --- | --- | --- |
| DataA | Transition Time | 0.6 s —— 他淡出前的那一拍 |
| DataB | Movement Speed Increase (%) | 0.1 / 0.4 / 0.7 |
| DataC | Backstab Damage | 40 / 70 / 100 |

backstab **不是一个常驻加成**。它骑在打破隐身的那 ONE 击上（`SimWorld.breakInvisibility`），
于是这个技能至少与是逃生一样是一个 **opener** —— 而把它只评为 `panic` 按钮正是产出被报行为
的东西：一个英雄在任何东西擦到它的瞬间按它阶梯顶端、并从一个本该用来开架的冷却里得到
40 伤害的一挥。所以 `windWalkRole` 每 pass 决定这是哪个按钮：

* 一个 **EXIT**（`panic`，阶梯顶）当英雄真的在离开 —— 在 `HERO_KILL_HP`（40 %），
  这个 AI 自己的瞄准开始把一个英雄当作 kill 的同一个生命占比，且**只在没有 Scroll of Town
  Portal 可用来离开时**。卷轴按每种度量都是更好的 exit（瞬时、整个 channel 无敌、且结束在
  基地），且是腰带在那个非常阈值一拍后会按的那个 —— 于是这个技能是给一个没有卷轴的英雄的
  逃生。`PlusItems.holdsEscape` 是那个问题、经 `CastCtx` 问，因为一个物品技能根本不在
  `SimUnit.abilities` 里。
* 否则一个 **OPENER**（`buff`）。`buff` 把它放在阶梯上 **大招之下**，那是它所属之处：
  一个 Bladestorm 冷却好的 Blademaster 按 Bladestorm。

**而两半在按之后都需要一道命令**，那正是完全缺掉的部分。`AOwk` 是 IMMEDIATE
（`SimWorld.castImmediate`）：它就地触发、且*完全不动施法者当前的命令*。那对真实客户端
恰是对的 —— Blademaster 在迈步中途淡出，那正是该技能所存在的逃生微操 —— 也正是为什么
一次单独的施法不改变英雄接下来做什么。一个在挥击的英雄继续挥击、并把隐身花在打破它于
已在它面前的无论什么上。

* 所以 opener **瞄准那一击**：英雄由 `killValue` 被放到值得 backstab 的身体上 —— 军队的阶梯
  而非一个技能的，因为这是一挥、且它买到的是一个更接近死的身体。0.6 秒淡出不花什么，
  因为淡出前落地的一挥干脆不是打破它的那记。没有值得打的目标、就不施法。
* 所以 exit **走路**。那道 move 在施法时刻发出（一两秒后的一个 army pass 太晚 —— 英雄会
  已挥击并暴露自己），而 `ComputerPlusAi.escapePass` 随后经军队自己的撤出通道 `pulls`
  把它把住：`commit` 跳过一个撤出单位、`squadFood` 不数它、`pullPass` 让它继续走，
  而 `armyAnchor` 拒绝把军队锚在一个已撤出的 captain 上 —— 于是军队守住地、而非跟着
  英雄回家。`WINDWALK_OUT`（18 秒）坐在该技能自己最短 `Dur1` 之内，于是它到达时仍隐身。

### 瞄准：施法者与军队同一条阶梯，三种读架方式

[`targeting.ts`](../../src/ai/plus/targeting.ts) 是 "我打谁" 的答案，而 **两个**调用者都用它
—— `plus/casting.ts` 问它一个按钮落在哪个单位上、`plus/index.ts` 问它 squad 先杀哪个单位。
它们必须是同一条阶梯、否则 AI 跟自己打架：一个把 Tauren 晕住、而旁边每个 Footman 挥向
Shaman 的 Mountain King，比任一决定单独取都更糟。

`castDelay` 已建模一个玩家**反应**多快。`castTargeting` 建模他们**读**得多好，那是一个不同
的轴、也是让一个难度感觉像人的那个：

* **`naive`**（Easy）—— 屏幕上最大的身体是要紧的，而那几乎就是整条规则：价值是
  `maxHp / 500`，加一个英雄因为是英雄的平溢价（新手注意到英雄；他们做不到的是分辨一个
  可杀的与一个健康的）。于是 Storm Bolt 落在 Tauren、Death Coil 落在 Abomination，
  而它们后面的 Shaman 继续施法。它也不为一个团块把住范围技能（`quorum` 1），
  于是它的 Blizzard 落在一个 Footman 上。一条规则产出每个错误、而非一份手写错误清单。
* **`sound`**（Normal）—— 给一个单位**是什么**估值：施法者高于士兵、召唤物高于几乎无、
  受伤的给治疗或 nuke、最健康的给 disable。
* **`expert`**（Insane）—— 还给**技能是为的什么**定价。一个 nuke 按 *remaining* 生命而非
  按百分比打分，因为一个 Tauren 的 40 % 比一整个 Footman 更多生命、而"最低的槽"和
  "我真能杀掉的那个"是不同单位。一个 disable 按目标每秒伤害、从它自己武器 roll 打分。
  而一个瞄向英雄的 disable 被游戏自己的 **`herodur1 / dur1`** 折减 —— Storm Bolt 对士兵
  5 秒、对英雄 1.5 秒，Hex 15 / 5，Sleep 20 / 10 —— 那正是为什么一个好玩家把 Hex 留给
  Shaman。（那两个是文件里唯一出自安装的数；其余像 `PlusProfile` 的其它部分一样是我们的。）

### 一个召唤物的 `Area1` 是身体去哪，不是谁被抓到

报告：*"the Computer+ Archmage does not cast Water Elemental during fights or during creeping."*
关于这个召唤物没有东西被门控 —— `summon` 在每个难度的词汇里（`rolesFor`）、而 125 魔法在
一个 1 级 Archmage 的槽上付得起 —— 可 `pickSpot` 把
`Units\AbilityData.slk [AHwe] Area1` **200** 读作一个效果范围并对它应用普通的范围 quorum：
*施法者 200 单位内两个敌方身体*。一个站在自己军队后面的 600 射程英雄永不在那个状态，
于是按钮根本从没被按过。

一个召唤物行上的 `Area1` 是被召唤身体在其施法者周围被 **placed** 的半径。没有东西被它抓、
也没有谁非得站在它里面 —— 而同样 200 在 `[AOsf]` Feral Spirit、`[AHpx]` Phoenix 和
`[AEsv]` Vengeance 上，`[AUcb]` Carrion Beetles 是 900，于是这让游戏里每个无目标召唤物
静默、而非一个英雄的按钮。一个召唤物实际有的条件是 `wants` 已问的、也是经典施法者所用的
同一个、直接出自观察帖 —— *"~Water Elemental - Casts when caster or nearby allies are
engaging enemies"* —— 于是触及内有一场架时它是一次 **bare press**。
（`src/ai/casting.ts` 从没有这个 bug：它的 `need` 对任何不是 `cluster` 规则的东西是 0，
于是只有本文件的 `quorum` 曾抵达那行。）

### ……而且不在已经打完的 creep 营地上

报告：*"heroes with summoning abilities … must not waste another summon cast on such a weak
camp. However, it's good if they summon when the camp is still healthy."* 一个召唤物刻意被留在
`OFFENSIVE` roll 之外 —— 开场 Water Elemental 大半是让一个 Archmage 能 creep 的东西 ——
但 `[AHwe] Cool1` 20 对 `Dur1` 60 让它在 run 中途回来，而它在最后一丝血的 Gnoll 上又被按。
`campSpent` 现在按一个玩家所看见的（`AiPlayer.campStanding`：活身体、以及营地的生命、把死的
—— 已消散的也算 —— 以零计）给 NEAREST creep 的营地定价，而召唤物在营地低于其生命
`CAMP_SPENT_HP`（25 %）、或掉到 `CAMP_FEW_BODIES`（2）个身体且低于 `CAMP_FEW_HP`（50 %）
时等。生命那一半是让一个新鲜的两 Gnoll 营地配得上它的开场召唤物的东西，而触及内一个敌方
PLAYER 使它成一场根本不被问及的真架。三个数全是我们的。营地表经 `CastCtx.campLeft`
交进来，于是一张地图 AI 自己的敌人（WarChasers）从不被当作营地定价。

### ……而 Force of Nature 瞄的是树

同一课再往一行、同一个原因：`[AEfn] targs1` 单独是 **"tree"**，于是一个 Keeper of the Grove
想要的点是 `Rng1` 800 内的一条树线 —— `SimWorld.fellTrees` 把 `Area1` 内最多 `DataA`
（2/3/4）根树干变成 Treants、一根一个，而一个里面没有树干的点什么也不召唤、却收全额
100 魔法和 20 秒冷却。作为一个范围技能打分时它被瞄向抓到最多身体的那簇 ENEMIES。

那个搜索是 [`treeSpots`](../../src/ai/casting.ts) 且**与经典施法者共用**，因为技能的形状不是
难度：有树或没施法，且在那些树线里取离架最近的一条（Treants 活 60 秒、若在英雄背后的森林里
被唤起就花在走路上）。Computer+ 在上面放的是它自己的两个旋钮 —— `quorum`（Easy 在一根
树干上按它、其它要一簇、但绝不超过本 rank 能伐的）和 misclick。

在那个读数之上坐着 `castMistake`、朴素的粗糙：一次施法落在一个随机 *legal* 目标（或随机
legal 点）而非最好的那个上的几率。从 AI 自己的 RNG 流抽，于是一局 replay 完全一致。
治疗豁免 —— 一个本想治某人的玩家会治到某人。

### 它不追英雄

暴雪自己 melee AI 被抱怨最多的习惯，是它丢下一切去挥向敌方英雄、跟着它走出架、把军队输给
它走过的那些单位。Computer+ 在两处回答它，且两者都不是难度设置：

1. **英雄溢价是有条件的。** 一个满血英雄值 `HERO_HEALTHY` = 1.15 —— 勉强比一个 Footman
   多。只有低于 `HERO_KILL_HP`（40 %）它才爬升、直到 `HERO_KILLABLE` = 5，因为一个真能
   被 *finished* 的英雄是场上最好的目标：一个死英雄离图一分半。`PlusProfile.heroFocus`
   缩放其中**高于一个士兵**的那部分，于是 0 意味着"英雄是一个单位"而非"永不打英雄"
   —— 一个拒绝碰英雄的 AI 与一个什么都不碰只碰它的 AI 一样坏。
2. **军队不会跟着一个走。** `focusTarget` 丢掉任何它补不掉、且已从 squad 自己中心拉出
   `HERO_CHASE`（700）以外的英雄 —— 从*军队*所站之处量、而非从那波的目标，因为
   "它是不是已从我们这里被拉走" 是一个关于军队的问题。一个站在架里的英雄仍是目标；
   一个在 kiting 的是饵。

这是仅 Computer+ 的规则。`src/ai/casting.ts` 和 `src/ai/index.ts` 是暴雪 AI 的转录、
连疣一起（docs/melee-ai.md），而这是疣之一 —— 在那里修它会是把移植 un-fix。

### 一个 nuke 从不花在它补不掉的工人上

从一局真实游戏报出、且以开发者自己的话陈述：*"the AI must not use nuke spells like Death Coil
and Frost Nova on worker units if it cannot instakill them with that spell (as wasting two Frost
Novas on a peon would be a huge waste of mana)."*

算术是一个玩家不假思索所做的，而游戏自己的数让它刺眼。一个 Peasant 220 点生命、
Acolyte 230、Peon 250、连 Wisp 也 120（`UnitBalance.slk`）；Death Coil 的 `DataA` 在 rank 1
是 200 且它对活物 DEALS 它的一半 —— 100/200/300（"or deal half damage to an enemy living
unit"，`[AUdc]` Ubertip）—— 而 **Frost Nova 的 `DataB` —— 导弹击中的那个单位所拿的占比 ——
在它三级中每一级都是 100**（`DataA` 里缩放的 50/100/150 是它周围的环）。于是两个技能在
Death Coil 第三级以下都不补掉任何种族一个健康工人，而一次施法买到的是一个受伤的 peon
走回矿、而施法者站在那里没有魔法和一个冷却。

`nukeWorthIt`（[`plus/casting.ts`](../../src/ai/plus/casting.ts)）是整条规则、且被刻意做窄：

* **只工人。** 它对一个士兵、施法者或英雄什么都没说 —— 那些是阶梯的事
  （plus/targeting.ts），后者在 `expert` 已偏好一个 nuke 能补掉的。
* **只单体施法。** 一个范围或直线 nuke 瞄向一个 *spot*、按它圈所抓到的之和定价
  （`pickSpot`），那里一个 peon 是堆里多一个身体、完全不是浪费：把 Blizzard 丢在六个
  Peasant 上是那手棋、不是那个错。
* **在 LEGALITY 而非分数里。** 它把目标从 `pickTarget` 的合法池里丢出去，于是 misclick
  （`castMistake`）也不能落在那里 —— 一个把同样魔法花在同一个 peon 上的 "mistake"
  不是粗糙，它是戴了另一顶帽子的同一个 bug。
* **每个难度。** 这不是一个玩家习得的技巧；它是从没人缺过的一个。

`NUKE_BURST` 从 **sim 自己 handler 所读的同样列**（src/sim/spells.ts）给爆发定价、且必须
如此：问题是*即将落下的那一击会不会补掉它*，于是两者必须对那一击的大小一致。
两个条目看着错而不错 —— Frost Nova 的是 `DataB`（`DataA` 是环）、Shadow Strike 的是
`DataE`，因为它的 `DataA` 是摊在十五秒上的 dot、*此刻*补不掉任何东西。**Transmute**
是唯一一个 `Infinity` 的条目：它直接取走任何非英雄身体，于是把一个 Peasant 变成金子是
一个瞄向工人的 nuke 毫不含糊值得做的少数事之一。

不在那张表里的任何东西打 0 分、因而从不被花在工人上，那对一条措辞为 *unless it can
finish it* 的规则是正确的方向 —— Soul Burn、Life Drain 和 Acid Bomb 是持续伤害、这一秒
不从架里移走任何东西，而一个后续补丁或自定义地图加的技能不是该去猜的东西。
魔法免疫和 `magicReduction` 被恰如 `SimWorld.spellDamage` 所网的那样扣掉，
于是规则不能许诺一个 sim 不会交付的 kill。

### 一个驱散花在驱散所做的事上

报告：*"make Computer+ only use Purge against enemy Summoned units and enemy units that have
positive buffs/effects like Bloodlust, Inner Fire and Unholy Frenzy"*，然后
*"apply the same dispel rules to Dispel Magic and Abolish Magic (dryads etc.)"*、
*"…and to the Disenchant ability (spirit walkers)"*、以及 *"mark friendly units under the effect
of Entangling Roots as valid dispel targets, so that they can save friendly units that are
entangled"*。那是一条规则，而现在它住在一个函数里。

一个驱散是游戏里唯一一种对一个身上什么都没有的目标 *什么都不做* 的技能，这正是为什么
"它合法吗" 对其中一个从来不是够用的门。Purge 被评 `disable` —— 它的 slow 是真的 ——
而一个 disable 唯一的门是目标搜索，于是它朝最近站着的无论什么发出：75 魔法买一个三秒
slow。Dispel Magic 的 quorum 是"三个敌方身体"、即每场架。而一只 Dryad 的 Abolish Magic
猎最近的敌人、不管它带不带东西就朝它发。

`worthDispelling` 住在 [`sim/spells.ts`](../../src/sim/spells.ts) —— **sim** 拥有它，
因为它是关于这些 handler 做什么的一个事实、而非 AI 的一个意见，且因为 Dryad 的 autocast
是 sim 自己的决定（下）。`DISPEL_CODES` 是这一族，且是三个 code 因为 alias 折叠：
`Aprg`（Purge —— Shaman 的 `AOpg`、Spirit Walker 的 `ACpu`、purge 法球）、
`Adis`（Dispel Magic **和 Disenchant**，后者的 `Adcn` 行的 *code* 是 `Adis`，
于是它分派到同一个 handler、被任何以 code 为键的东西盖住）、`Aadm`（Abolish Magic）。

两半都从 handler 自己读出，于是 AI 不能许诺施法不会做的事：

* **一个召唤物被销毁或伤害。** handler 的测试是 `summonLeft > 0`，于是这个的测试也是 ——
  一个永久身体对一个驱散不是召唤物、不管它怎么被造。
* **一个效果被剥掉 —— 而 *谁的* 效果决定。** `AbilityBuffData.slk` 里没有东西说哪些 buff
  是好的（它唯一的 flag 是 `isEffect`，而它对 Bloodlust、Inner Fire、Unholy Frenzy、
  Slow 和 Cripple 一样是 `0`），所以极性**不在数据里可读**。*可*知的是谁把它放那里：
  一个由携带者自己一方挂上的 buff 是他们想要的、由另一方挂上的是他们不想要的。
  `team` 是 sim 自己范围效果所作的同一个比较（`areaEffectAffects`）。

**`ours` 是让它成为一个函数而非两个的东西。** 一个驱散两边都切、而 handler 这么说 ——
`Adis` 不问效忠就清掉圈里每个单位 —— 于是把 Bloodlust 读作他们 Grunt 上一个 *buff*
的那同一行，把 **Entangling Roots 读作我们 Huntress 上一个 debuff**：`AEer` 挂一个
`root` 和一个带着敌方 Keeper 自己 `sourceId` 的 `dot`。不需要一张 "坏 buff" 表、
也不存在。唯一的不对称：一个召唤物只是*他们*一侧施法的一个理由。我们的是驱散会
**杀掉**的东西。

两个排除，都因为施法会一无所成：一个 `undispellable` buff（Doom —— `dispelUnit`
恰好保留那些），以及一个 **aura**，那是一个 `timeLeft` Infinity 的 buff、因而在驱散落地后
那一 tick 就回来。一个其 source *gone* 的 buff —— 来自一个死 Shaman 的 Bloodlust ——
不能被放置、也不算，那是安全的方向：漏掉一个的代价是一次驱散没施。

三处问它：

1. **单体施法**（`pickTarget`，Purge）。在 LEGALITY 而非分数里，像 `nukeWorthIt`、
   且同一理由：一个落在没有东西可剥的单位上的 `castMistake` 不是一个错误、
   是一次丢掉的施法。
2. **范围施法**（`pickSpot`/`counts`，Dispel Magic 和 Disenchant）。池是**两侧**
   —— 圈值得画在他们 Bloodlusted 的一堆*和*我们自己被 root 的 Huntress 上 ——
   而 quorum 降到**一个**身体，那是经典施法者为其 `count: 1` 的论证
   （[`src/ai/casting.ts`](../../src/ai/casting.ts)）：一个被召唤单位已值一次 Dispel。
   quorum 曾代替 "这里有什么值得吗"；谓词直接答那个。一个也会抓到我们**一个**召唤物的
   spot 被整个否决 —— 一个驱散是瞎的，而我们付过钱的 Water Elemental 比一个 Grunt 身上
   掉一个 buff 值钱。
3. **Dryad 的 autocast**，那是 sim 的（`dispelAutocastTarget`，在
   [`sim/world.ts`](../../src/sim/world.ts)）。`tickAutocast` 从技能的效忠 flag 决定友方对
   敌方 —— 对游戏里每个别的 autocast 正确、却描述不了这一个：`[Aadm] targs1` 是
   `air,ground,ward,invu,vuln,tree`、完全没有效忠 flag，因为该技能真的两边都去。
   读成 "not friendly" 让 Dryad 成了一个猎手：魔法花在空无上、而一个被缠的盟友站在她旁边
   的根里。施法者被刻意*不*排除 —— 一个被敌方 Keeper 缠住的 Dryad 解放自己是施法按意图
   工作、且 flag 允许它。这一半是一次 **sim** 改动，于是也是玩家的 Dryads 的，
   那正是要点：它是该技能如何行为的。

经典暴雪转录施法者保留自己较粗的读数（`dispellable`：一个召唤物或任何定时 buff、
引自观察帖）—— 它复现那个 AI、连疣一起。

### 一个 autocast 槽：Heal 常开，Inner Fire 手动按

游戏的 autocast 开关是**每单位一个**（`SimWorld.toggleAutocast`：开一个把其余关掉），
而一个 Priest 带两个 —— Heal 和 Inner Fire。`armAutocasts` 以前每 pass 打开关着的那个，
于是两者轮流把对方关掉、Priest 每场架一半时间 Heal 关着、站在伤员旁边。现在单位的槽在它有
HEAL 时给它，否则给它的第一个 autocast（`autocastSlot`），且只在它关着时才切换；
该单位带的每个 OTHER autocast 经普通 role 阶梯、被手动按（`tryCast`）——
Inner Fire 是一个 `buff`，于是在一场架里落在军队上。开发者的：
*"make Computer+ AI use inner fire manually and leave auto cast on heal"*。
一次手按挨着一个 heal 槽为治疗保留 `SLOT_HEAL_RESERVE`（四分之一条槽）。
Easy 没有 `buff` role，于是一个 Easy Priest 干脆治疗。钉在 tools/tests/ai-plus-casting-test.cjs。

"Priest 从不治疗" 的另一半是 SIM：一个带着 MOVE 的单位 autocast 是关的
（正确地 —— Liquipedia 的 Autocast 页），而一个被派向一个点的组以前让它外环永远 PARKED
在那道 move 上、等中间的格子。一道已走到其目标处人群那么远的 move 现在以 stop END
（`holdOrGiveUp`，`CROWD_ARRIVE` = 8 格；开发者：*"move commands turn to simple stop
command … in the original game"*），于是集结点是一团自动获取并 autocast 的停下单位。
钉在 tools/tests/sim-move-crowd-test.cjs（之前 18 个 Footmen 里 13 个仍 "moving"）。

### Insane 用它的驱散 FIRST 杀召唤物

*"Computer+ Insane AI must use its dispel abilities (Priest's Dispel Magic, Dryad Abolish Magic,
Spirit Walker Disenchant, Destroyer Devour Magic etc.) on enemy summoned units to kill them fast
(like water elementals, lava spawns etc.). Again, this should ONLY be done by the Insane
difficulty."* `PlusProfile.dispelSummons`，而 `PlusCaster.dispelSummon` 为那一档跑在整条
role 阶梯 ABOVE。上面的规则已抵达其中一些按钮、但以它们自己的条件：Dispel Magic 是一个
`debuff`（utility 前最后一档），而 **Abolish Magic 是 AUTOCAST** —— 阶梯从不按占着一个
单位槽的 autocast（见下 "One autocast slot"）、而它的 autocast 是刻意不碰召唤物的 *smart*
那个（`AbolishMagicDispelSmart`）。于是一只 Dryad 站在 Water Elemental 旁边、从没碰它。

这族每个成员由自己的 handler 结束一个召唤物、以 sim 所读的同一列和默认读出
（`summonBlow`）：Purge 直接销毁它、Dispel Magic / Disenchant 造成 `DataB`（200）、
Abolish Magic `DataB`（300）、Devour Magic `DataE`（160）。一个单体驱散落在它补掉的
召唤物上、否则射程内最大的；一个范围的落在抓到最多敌方召唤物生命处、且绝不在会抓到同样多
我们自己处。施法者可以走过射程 `DISPEL_REACH`（250）去够一个 —— 一小步，
不是为一个 Spirit Wolf 把 Priest 行军到军队前面。合法性仍是点击的（`castUseError` /
`castError`）。钉在 tools/tests/ai-plus-casting-test.cjs。

### 一场架得配得上那些魔法

报告：*"it feels like the AI is spending too much mana on small creep camps"* ——
一个 Coil 两只 Gnoll 的 Death Knight、一个把 Chain Lightning 打进三身体绿营的 Far Seer、
一个 War Stomp 一对 Murloc 的 Tauren Chieftain。那些施法每一个都合法、没有一个单独看错；
它们的和是一个带着空槽到达决定对局那场架的英雄。

`worthTheMana`（[`plus/casting.ts`](../../src/ai/plus/casting.ts)）是答案且它恰有两个动件：

* **它被 PER ENGAGEMENT 掷 ONCE、不是每 pass。** 那是一个 chance 与一个 delay 之间的全部
  区别。施法者每秒走它的单位两三次；在那里重掷，任何短于零的几率一两秒内就触发、
  什么都没被降低。决定在 `fightSince` 首次被设时取、并在那场架持续期间把住
  （`offense`，随 `fightSince` 清掉）。
* **它按那场架是 AGAINST 什么定价。** 触及内一个敌对 *player* 的身体、答案总是 yes
  —— 一个在真架里被扣下的技能比一个扔给 Gnoll 的浪费得贵得多。只对着 creep 时
  小营地是 `CREEP_SPELL_SMALL`（0.25）、从 `CREEP_SPELL_BODIES`（4）起是
  `CREEP_SPELL_BIG`（0.7），那大约是橙营起步处。

它门控 `nuke` 和 `disable` role —— 开发者自己的清单（"death coil, frost nova, impale,
carrion swarm, war stomp, shockwave"）恰是那两个 —— 别的不门。一个治疗、一个 panic 按钮、
一个 morph 和一个 summon 是对已发生某事的回答、从不被扣下。

**Thunder Clap 改为 ONCE PER CAMP**（`ONCE_PER_CAMP`，plus/casting.ts）。开发者的：
*"make the Mountain King use Thunderclap against creeps as well (don't spam it, perhaps use it
once per creep camp)"*。在 roll 下多数营地从没见过它、而一个掷 yes 的营地每次冷却回来都见。
在一场 CREEP 架（触及内没有敌对 player 身体）里不为它问 roll、而那一按随后被花掉：
每营地每施法者一次，以最近 creep 被放置于的营地记住（`CastCtx.campKey`，
`AiPlayer.campAt` 的 centre）。它仍需要圈里的 quorum，于是它带着营地围在英雄身边落地。
对一个玩家什么都不变。钉在 `tools/tests/ai-plus-casting-test.cjs`。

**Death Coil 需要那条规则说两次**，而那是其中的陷阱。`AUdc` 在阶梯上被评 `heal`（见下），
而一个治疗从不被延迟 —— 于是 `ready` 里的门看不见它。同一个测试因此在 `pickTarget`
里被应用到目标的 *nuke 半边*，那正是为什么开发者第一个点名的那个 nuke 否则会是规则漏掉的
唯一一个 nuke。

**Chain Lightning 根本不花在 creep 上**（`NO_CREEP_SPELLS`，以 base code `AOcl` 为键）。
报告：*"the Far Seer AI is using too much of the 'Chain Lightning' ability on creep camps. we must
disable its usage against creep camps."* 四分之一几率对这个英雄不够：Feral Spirit 是它的
creeping 技能、先点满，于是 Far Seer 在营地里花掉比任何别处更多的游戏，而以 120 魔法一按
（`[AOcl] Cost1`、`Cool1` 9）两按就是一条槽。不是 roll —— 触及内一个玩家的战斗身体
（`playerInFight`、`worthTheMana` 自己的 "always" 半、每 pass 问）是唯一把它重新打开的东西，
于是一支敌方军队走进队伍正清的营地那一刻按钮就在。

### Holy Light 和 Death Coil 是一个按钮上的两个技能

两者都曾因同一理由静默半坏：`friendlySpell` 读 `targs1` flag、而**两行根本不带效忠 flag**。
`AHhb` 的是 `air,ground,organic,notself,invu,vuln,nonancient`。那恰是为什么引擎硬编码它们
的规则、并给各自发自己的错误串（`Holybolttarget` / `Deathcoiltarget`，见
[`sim/spells.ts`](../../src/sim/spells.ts) 的 `POLARITY_SPELLS`）—— 数据说不出
*"a friendly living unit or an enemy Undead one"*。

于是 `friendlySpell` 对两者都答 **false**、目标池只有敌方清单，结果是一个只能砸敌方 Undead
的 Paladin 和一个只能烧敌方活物的 Death Knight。两个技能都没有治疗半边。那是一个 Paladin
的大半、且是不死唯一治疗的*全部*。

`pickTarget` 现在对一个极性技能从**两侧**建池、并以 sim 所做的同样方式决定每个候选是哪半
—— `hostile`，那是 `SimWorld.wouldHeal` 在 `polarityOk` 为种族担保后所问的。三件事从中掉出：

* **每半在自己的阶梯上打分。** 一个友方候选按 `heal` 定价、一个敌对按 `nuke`，
  而治疗半带 `POLARITY_HEAL_FIRST`（2×）好让两者能被比较 —— 把一个身体放回脚下比伤一个
  值钱，而没有天平上的拇指，一个身边有五分之一生命 Ghoul 的 Death Knight 仍会 coil
  站在它面前的无论什么。
* **Death Coil 的治疗比普通的被把得更晚。** `COIL_HEAL_HP` 是 0.3、开发者自己的数，
  对其它一切的 `HURT` 0.75：coil 的另一半是不死的开场 nuke，于是每一发倒进一个轻擦的
  Ghoul 都是一次本会补掉某物的爆发。Holy Light 不与什么竞争（它的另一半只到敌方 Undead）
  并保留普通杆。
* **一个幻象从不被治疗。** 它不造成伤害、满血到达、且本就该死
  （[`docs/illusions.md`](illusions.md)）—— 花在一个上的魔法是花在一张画上的魔法。
* **……而 Death Coil 从不治疗 SUMMON。** 报告：Death Knight 把它自己的 Skeleton Warriors
  coil 回来。一个被唤起的 Skeleton 是不死、友方、且受伤，于是它过了治疗半曾有过的每条规则
  —— 可它在自己的时钟上离开、替换要花一具尸体，而同一发 coil 是补掉对面某物的爆发。
  两个标记都被问（`isSummon`、以及对 `UnitApplyTimedLife` 上任何东西跑着的 `summonLeft`）。
  仅 Death Coil 的治疗：Holy Light 的不与 nuke 竞争、而普通治疗已把一个召唤物定价 DOWN
  （targeting.ts `SUMMON`）而非排除它。nuke 半仍抵达一个 ENEMY 召唤物。

### 一个友方技能抵达 ALLY 的单位

`CasterView.allied` 是同一修复的另一半。施法者的池以前是 *ours* 和 *hostile*，
于是游戏里每个友方技能 —— Holy Light、Heal、Rejuvenation、Bloodlust、Healing Wave、
Tranquility —— 被局限在这个玩家自己的单位上，而一个 Paladin 站在一个将死的盟军 Footman
旁边什么都不做。`castError` 从不介意：极性规则和 `targs1` 问的都是 *allegiance*、
不是所有权。

它是 `coAllied` 和一个真实座位、绝不单是 "not hostile" —— 一个 Goblin Merchant 和一只
critter 既非我们也非敌人的，而一个 Paladin 没道理把魔法花在任一者上。
那是聊天路由所问的同一个问题（[`src/game/chat.ts`](../../src/game/chat.ts)），
于是 "my ally" 在整个 AI 里意味着一件事。

**英雄有优先权**，且那是对阶梯一次刻意的反转而非它的副产品。`bodyValue` 给一个*健康敌方*
英雄定价为 barely 高于一个士兵 —— anti-chase 规则 —— 而照原样读，那说的是在 40 % 的
Footman 之前治你自己 45 % 的 Archmage，那在任何水平都不是任何人的下法。`HEAL_HERO`
（1.5×，在 [`plus/targeting.ts`](../../src/ai/plus/targeting.ts)）是那个修正，且是一个
*preference* 而非覆盖：伤口乘数在一丝血处到 3×，于是一个低于约五分之一生命的士兵仍出价
高过一个只是被擦伤的英雄。在 2× 它会是一条规则、而射程内任何英雄低一点时没有士兵能被
治疗。`naive` 读数豁免 —— 它按体量瞄，于是一个英雄自己的生命已把它放在前面。

**BELT 是同一条规则**，且它缺了同一半。`[AIrl] targs1`（Healing Salve）是
`air,ground,friend,self,organic,vuln,invu`，Scroll of Regeneration、Scroll of Healing、
Scroll of Protection 和 Scroll of the Beast 也都说 `friend`，而 sim 用 `hostile` 而非 `owner`
回答 `friend` —— `targetAllowed` 和 `itemAreaTargets` 合起来意味着**一个盟友的单位一直在
一卷轴所画的圈里**、且一直是一次 salve 的合法按。`itemUseError` 全程都会允许它；
唯一把它们漏掉的是 [`plus/items.ts`](../../src/ai/plus/items.ts) 自己的候选清单。
它现在为同一理由保留施法者所保留的两个池：`own` 是这个玩家给 *orders* 的那些
（谁的腰带可被按、谁可走去商店）、`friends` 是一次按可 *land* 在谁身上。
Wand of Illusion 的 `ground,air,friend,self` 以同样方式读 —— 一个盟友的 Tauren 与我们自己的
一样是值得拷贝的东西，而拷贝不管怎么造都是我们的。

### 一行不点名任何一侧，不是一行瞄向 ENEMY 的

报告：*"the Computer+ AI seems to like to cast Unholy Frenzy on enemy units."* 它确实，
而池是原因。`friendlySpell` 读 `targs1` 的**效忠 flag**，那是正确的读法、也是
`SimWorld.tickAutocast` 所做的同一个 —— 可一个增益行并非必须带一个，而 melee 游戏里三个
根本不带：

| 行 | `targs1` | 是什么 |
| --- | --- | --- |
| `Auhf` | `air,ground,organic` | Unholy Frenzy |
| `Aams` | `air,ground,vuln,invu` | Anti-magic Shell |
| `Ahwd` | `_` | Healing Ward |

sim 恰如引擎那样读它们 —— `targetAllowed` 对一个不点名任何效忠的行允许 **any** ——
于是点击在任一侧都合法、下游没有东西反对。flag 沉默时 `pickTarget` 落到敌方池，而一个
Necromancer 花它的魔法给另一个玩家的 Grunts 一个 75 % 攻速 buff。

当数据不说话时定下它的是按钮所 FOR 什么 —— 它的 `Role`。`friendlyAim` 是那条规则、
且被刻意做窄，因为这里一个错答会把一个技能瞄向错的军队：一个 **polarity** 技能保留自己
两半分支；一个 `enemy` flag 是最后一句话（Lightning Shield 说 `friend,enemy` 且被玩在敌方）；
一个 `dead` 行被瞄向尸体、两个池都不描述它；且只有 `unit` 或 `point` 施法才瞄向任何身体
—— 一个裸 self-cast（Berserk、Mirror Image）不管周围站着什么落在施法者上，而对那些，池
是对 FIGHT 的一次读数。别的每样保留 flag 自己的答案，于是一张自定义地图的无 flag 技能仍
被派生（`roleOf` 为它抵达 `nuke`/`disable`、永不 `heal`/`buff`）且仍像以前一样瞄向敌人。

有一样东西**不**随极性一起被推断：CASTER 是不是候选。每个意在按者自己的行都在 flag 里说
`self`（Divine Shield、Berserk、Mana Shield）、而 `friendlySpell` 在它一说时即为 true ——
于是一个既不说 `friend` 也不说 `self` 的行没有说它是给施法者的，而连那个一起推断会让一个
Necromancer 把 Unholy Frenzy 的每秒三点生命放到它自己 220 hp 的身体上。

**Healing Ward** 是那张表里第三行、且还需要一样东西：`roleOf` 会从它的 `UnitID1` 把它评为
`summon`，而一个召唤物被瞄向敌人 —— 那正是 ward 曾被种下的地方。它在 `ROLES` 里被点名为
`heal`，因为它所召唤的 *is* 一个 heal（`[ohwd]` 带 `Aoar`，与 Fountain of Health 有的
同一个再生光环）。而因为 `[Ahwd] Cool1` 是 **零**，heal role 也先问 `summonStanding`：
数据里没有东西阻止一个 Witch Doctor 在附近有人受伤期间每 pass 在第一个 ward 触及内种下
第二面 200 魔法的 ward。

### 物品：买它们，以及按它们

Computer+ 逛街和喝药。它住在 [`plus/items.ts`](../../src/ai/plus/items.ts)、与施法者分开，
而它必须如此的理由是本节曾警告过的两道门中的第一道：**物品技能不在 `SimUnit.abilities` 里**。
它们挂在背包槽上、经 `useItem` 分派，于是施法者的技能走查看不见一个 —— 它是第二次走查，
不是施法者表里更多行。

#### 三次按和两次卖加起来

* **Wand of the Wind**（`wcyc`，`[AIcy] code = Acyc`）是 `disable` 档、在英雄自己的药水正下：
  在一场架里先扔向敌方**英雄** —— 其 600 射程内等级最高的 —— 且绝不朝一个低于
  `HERO_KILL_HP` 的，因为 Cyclone 同时是一个无敌、把它扔向军队正补掉的英雄会救它
  （`windTarget`）。射程内没有英雄时，在一场 `CLUSTER` 的架里取 `WIND_BODY_HP`
  （800、一个 Knight）以上的最大身体 —— creeping 技巧。没有它会被拒的东西：飞行、
  mechanical、任何已晕、无敌或魔法免疫的。
* **UNSCRIPTED 物品**（`fallbackUse`、`NOT_COMBAT`）。一个其技能都没有 `USE_OF` 卡的物品
  从它自己的 ROW 分类：带来一个单位时是 `summon`（`UnitID1`，或八个 `AIfs` 雕像的
  DATA C/D —— Red Drake Egg、Book of the Dead …；Inferno Stone 是 `AUin` 带 `ninf`），
  瞄向一个 `enemy` 或在脚下发出时（一个 self buff、一个尸体技能）否则是 `generic`。
  两者都只在与一个对手 PLAYER 的架里被按（`playerFight`：`LOOK` 内 `CLUSTER` 个玩家的
  战斗身体、一个英雄算三 —— 永不 Neutral Hostile、永不 `creeping`）。
  一个单位物品落在敌方英雄、否则最大身体上，在 `Rng1` 和 `targs1` 所允许内
  （`fallbackTarget`）；一个点物品落在敌方军队最多处于其 `Area1` 内处（`fallbackSpot`）。
  `summon` 坐在 Wand of Mana Stealing 下、`generic` 最后。`NOT_COMBAT` 点名绝不能被猜的：
  blink 与传送、reveal、小建筑、Tome of Retraining、驱散、法杖。
* **Wand of Mana Stealing**（`woms`，`[Aste]` —— 每充能 50 魔法、`Rng1` 650）是
  `manaSteal` 档、在 Wind 的正下：在一场架里、朝一条 BAR、如 Mana Burn 那样定价
  （`stealTarget`）：一充能值 `min(DataA, mana)`、一个敌方 HERO 的槽值 `STEAL_HERO`（4）
  倍任何别人的，从不按一次拿不到半充能的（`STEAL_SLIVER`），且非英雄只在持有者有空间放
  它交回的东西时。报告：AI 根本从没按过它 —— `Aste` 在 `USE_OF` 上没有卡。
* **Scroll of Healing 作为急救。** 一个低于 `SCROLL_EMERGENCY_HP`（20 %）的英雄在一场架中途
  读它自己的 INSTANT 范围治疗（`AIha`、`AIra`）；一次倾倒（`AIrg`）从不作急救治疗，
  因为下一击会取消它。
* **Crystal Ball 和 Sentry Wards 是 JUNK** —— 阶梯上没有东西是 reveal —— 于是它们像
  Wand of Lightning Shield 一样被当掉。

#### alias/code 陷阱，几乎弄坏整条腰带

从一局真实游戏报出：*"orc is not able to use healing salves (it buys them though)."*
不是 salve 的问题。`USE_OF` 把一个技能映射到按它是 FOR 什么，而 `useOf` 以
**`AbilityDef.code`** 查一张卡 —— `SimWorld.applyItemAbility` 分派所据的同一个东西 ——
可那张表是用 `AbilityData.slk` 的 **`alias`** 列写的。对多数药水那些是不同行：

| 物品的 `abilList` 说 | 它真正的 `code` 是 |
| --- | --- |
| `AIh1` / `AIh2` / `AIh3` —— Potion of Healing、Greater Healing、Essence of Aszune | `AIhe` |
| `AIm1` / `AIm2` —— Potion of Mana、Greater Mana | `AIma` |
| `AIvl` —— Potion of Lesser Invulnerability | `AIvu` |
| `AIdv` —— Potion of Divinity | `AHds`（它 *就是* Divine Shield） |
| `AIrr` —— Scroll of the Beast | `Aroa`（它 *就是* Roar） |
| `AIrl`、`AIsl`、`AIpr`、`AIpl`、`AIp1`–`AIp6` —— Salve、两种 Clarity Potions、Scroll of Regeneration、整个 Replenishment 族 | `AIrg` |

于是那张表几乎什么都没匹配上：购物清单里只有 Town Portal、Scroll of Healing 和
Scroll of Restoration 曾可按。一个英雄能带一瓶治疗药水、一瓶魔法药水、一份 salve 和一瓶
clarity 而四样一样都不用。

`AIrg` 是唯一一个不能仅靠重新为键修好的，因为它是覆盖四种不同物品的一个 code ——
那正是 [`docs/items.md`](items.md) 自己的头条例子。`regenUse` 以 sim 在按钮被按时所已
用的方式、从行本身把它们拆开：`Area1` > 0 是一个范围治疗、`Rng1` > 0 是一个你指向某人的，
两者都不是则意味着饮用者 —— 由 `DataA`/`DataB` 说那口喝的是生命还是魔法。
`tools/tests/ai-plus-items-test.cjs` 里的测试桩曾编码同一个错误（`code` 设成 alias），
那正是它全程通过的原因；它现在带真实的对。

#### 一个再生物品从不在一场架里被花掉

瞄向别人 ELSE 的两档 —— `healArea` 和 `healOther` —— 是唯一两个门控在**根本**没有架上的，
而理由在物品里、不在战术里。从以它开局的两种族都报出：*"the Orc AI must avoid using healing
salve during fights and fighting with creeps … same thing for human's Scroll of Regeneration"*。

`AIrg` 挂一个 HOT —— 400 点生命摊在**四十五秒** —— 而 **sim 在其携带者被击中的那一刻
取消它**（`ITEM_REGEN_GROUP`，[`items.md`](items.md)），那是真实游戏自己的规则。
于是倒在正被挥的 Grunt 上的一份 salve 不是与伤害赛跑的治疗，是一百金和一充能在下一击上
扔掉。它们值得的时刻是营地死了、队伍正要走向下一个的时刻，那正是购物清单说买它们所为了的
差事。

这段以前陈述那个意图、却没有门实现它。它现在是两个测试、且需要两者：

* **PRESSER 不 engaged** —— `LOOK`（900）内没有敌对东西、creep 也算，那是这里别的每样
  所称 "this fight" 的同一读数；
* **且那一充能所倒进的 BODY 也不**（`underFire`，在 `hurtest` 和 `armyHeal` 内问）。
  按者可以离它自己军队所站的那场架九百单位，而一卷 Scroll of Regeneration 是 AREA
  —— 它所盖的单位不是按它的那个单位。

同一推理设定**多伤才算够伤**：`ALLY_HP`、一份 Healing Salve 被倒所对的杆，是 **65 %**
—— 比 `drinkBar`（45–60 %，一个英雄喝自己药水的所在）高**一**杆而非低，与 `ARMY_HURT`
齐平。一瓶药水是急救、立刻治疗；一份 salve 在两次架之间倒四十五秒，于是在一个三充能、
一百金的物品上等半血会让大半支军队带着仍留在腰带里的充能走向下一个营地。

#### ……而一瓶 CLARITY POTION 是再生物品，那正是它从未被喝的原因

报告：computer 必须 *"more eager/keen towards using Clarity Potions to constantly restore their
heroes mana (all races) … note that they should use them only when not fighting as their effect
gets interrupted by damage"*。两半都是数据的：`applyItemAbility` 的 `AIrg` 分支把 Clarity
Potion 的魔法作为 `ITEM_REGEN_GROUP:mana` 里的一个 `manaRegen` **buff** 挂在该行 `Dur1` 上，
而 `breakItemRegen` 在饮用者受**任何**伤害时剥掉那个组 —— 与早已把 salve 和卷轴留在架外
的同一条规则。一瓶 **Potion of Mana**（`AIma`）是 `itemRestore`：槽在按的那一刻移动、
没有东西能把它拿回去。

两件物品、两个很不同的时刻，而 `regenUse` 曾为两者答 `mana`。给它们一档让 eager 的那个
不可达，因为那档是为瞬时药水所写 —— *架开始时喝* —— 那恰是倾倒的那个被扔掉的状态。
阶梯现在带**两**档、且它们近乎镜像：

| | `mana` —— Potion / Scroll of Mana | `manaRegen` —— Clarity、Lesser Clarity |
| --- | --- | --- |
| 架 | 不在乎 | **只在视线内没有敌对东西时** |
| 槽 | 低于 `MANA_LOW`（35 %） | 低于 `MANA_TOPUP`（**75 %**） |
| 浪费 | 不问 | `manaRoom` —— 槽必须有空间装整次倾倒 |
| 已在倾倒 | n/a | 拒（一个 buff 组、一个实例） |

`MANA_TOPUP` 是 "eager" 的意思：一瓶 Clarity Potion 是一个英雄在营地**之间**的走路上拿的，
不是急救。`manaRoom` 是让 eager 不等于浪费的东西 —— 一次倾倒只值落地的部分，
且它从 sim handler 所读的列中的物品自己那行读出（`AIrg` 族是 `DataB`、`AIma`/`AImr`
是 `DataA`）。瞬时药水刻意**不**问它：在三分之一条槽时问题不是"它全部 150 都装得下吗"
而是"这个英雄还能不能施任何东西"，而一个玩家吞下它。

把 fight 门从 `mana` 拿掉也是报告里不死的那一半。它的商店根本不存 Clarity Potion，
于是它唯一的魔法物品是瞬时那个 —— 见下面 `RACE_MANA` 为何它现在买一个。

#### ……而一瓶 REPLENISHMENT POTION 填两条槽，于是任一条都可召唤它

报告：*"all Computer+ AI should be willing to use Replenishment potion even if they have a lot of
health. they should also be willing to use it if they have less than 70% mana."*
它又是同一族（`AIp1`–`AIp4`，code `AIrg`）和同一形状的错：`regenUse` 按行填哪一列拆这个
code，而一瓶 Replenishment Potion **两条都填** —— 于是它从那个拆分里掉出来成 `healSelf`、
即*瞬时*药水那档、门控在 `engaged` 上。AI 于是在下一击正要取消它的那一刻喝下一**倾倒**、
且不在别的任何时刻。物品自己的 tooltip 是全部论证：
*"|cff87ceebNon-Combat Consumable|r … Regenerates <AIp1,DataA1> hit points **and**
<AIp1,DataB1> mana of the Hero over <AIp1,Dur1> seconds"* —— 游戏称它 non-combat，
且在一句话里点名两条槽。

所以它是自己的一档 `replenish`、坐在 `mana` 和 `manaRegen` 之间：

| | `replenish` —— Replenishment Potions |
| --- | --- |
| 架 | 只在视线内没有敌对东西时（它倾倒） |
| 槽 | 生命低于 `REPLENISH_HP`（75 %） **OR** 魔法低于 `REPLENISH_MANA`（**70 %**） |
| 浪费 | 不问 —— 一充能在买两条槽，于是满的一条至多浪费半瓶 |
| 已在倾倒 | 拒（一个 buff 组、一个实例） |

**OR 而非 AND** 是那份报告的全部：一个满血、槽空了的英雄与一个受伤、槽满的一样想要这个，
而要两者让在商店买下的那一对余下对局没被喝。70 % 是开发者自己的数；旁边那条生命杆
是 `MANA_TOPUP` 的而非 `drinkBar` 的、刻意地 —— 这瓶药水不是急救物品，它是一个英雄在
走向下一场架的路上喝的东西。

#### 它卖掉重复品

报告：*"heroes that carry multiple Cloak of Shadows must try to sell them at shops (or goblin
merchant/marketplace) and keep only 1"*。那是一个捡起它走过的每样东西（`loot`）的英雄、
在一张其 creep 营地从同样表掉落的地图上的自然结果 —— 两件 cloak、两枚 Ring of Protection
+1、两个 Talisman —— 以及一条六格腰带里两格花在空无上。

**哪些是重复品不是一份物品清单**，而是 *游戏会不会把第二个加到第一个上* 这个问题，而游戏
恰在一处作答：`SimWorld.itemBonuses` 里的 `switch`，加上旁边的法球规则（一个法球的平伤害
加成是 *"a carried stat, it stacks"* —— [`orbs.md`](orbs.md)）。
[`plus/items.ts`](../../src/ai/plus/items.ts) 里的 `STACKS` 镜像那些 code 并说出来；
一件物品授予的别的任何东西是一个**技能**或一个**光环**，而一个英雄已有的技能的第二个拷贝
根本什么都不做。一个带两件 Cloak of Shadows 的英雄与带一件融进去得一样好。注意两件减伤
物品被刻意不在 `STACKS` 里：sim 对它们取 `Math.max`，于是第二件 Runed Bracers 也什么都不值。

以 "it stacks" 的方式错花一格；以另一方向错**扔掉一件物品**。
所以 `sparePermanent` 在甚至问重复之前就拒掉三整类 —— 任何 `usable`、`charges > 0` 或
`perishable`（两瓶 Potion of Healing 是两次治疗不管其技能做什么）、任何 `powerup`
（根本不在腰带里）、以及商店不肯收回的任何东西（`pawnable`）。它卖**较后**那格，
于是英雄留住一个光环或技能已正被授予自的那份、且没有东西闪掉。

那次卖是 sim 自己的姿态、端到端。`issueSellItem` 把英雄走到商店近缘并在到达时典当，
且它把英雄的命令设成 `"getitem"` —— 那恰是军队管理器已放过的命令（`massing`、`commit`），
于是这趟不需要自己的差事 flag。`canPawnAt` 是让一个 **Marketplace** 或 **Goblin Merchant**
成为合法目的地而 Tavern 不是的东西：它要 `Apit` 技能而非一份货清单，那正是一个空货架的
Marketplace 仍会买东西的全部理由。像购物那趟一样门控在 `mayShop` 且同一理由 —— 它是一次走，
而一次走不是野地里有一波时该开始的东西。

#### ……以及垃圾

`STACKS` 答 *一个 **第二** 件值不值一格*。旁边的 `JUNK` 答更 blunt 的问题
* **第一** 件值不值*，且它是一份短的、带论证的清单而非一条规则，在重复测试之前核对
因为一个垃圾物品在任何数量下都是一格死槽。

清单上一件物品。**Wand of Lightning Shield**（`wlsd`）哪儿都不存货 —— 安装里没有
`Makeitems` 或 `Sellitems` 行点名它 —— 于是它恰以一条途径抵达一个 Computer+ 英雄：
作为一件 `loot` 走过的 2 级 creep 掉落。它的技能 `AIls` 是 Lightning Shield（`Alsh`）
带物品自己的数字：一个施在**敌人**上的进攻 buff、值它所落身体被挤多满，
那是物品阶梯不问的一个瞄准问题。`USE_OF` 里没有 `AIls` 卡，于是 `press` 从不去够那根杖、
它余下对局占着腰带里一瓶 Potion of Healing 想要的一格。当掉它是 75 金
（`PawnItemRate` 0.5 × 150）朝 `LIST` 的下一行。

通则 —— *当掉任何其技能不在阶梯上的东西* —— 被刻意**不**实现：它会在有人为下一件物品
写了 handler、却还没加它的卡的那个窗口里把它当掉。

#### 其余部分

一切都经一个玩家的点击所经的门，且这里没有一条人没有的物品路径：

| 什么 | 门 |
| --- | --- |
| 买 | `Command` `{ c: "buyitem", shopId, itemId }` → `SimWorld.purchaseItem` |
| 用 | `Command` `{ c: "useitem", unitId, slot, targetId, x, y }` → `SimWorld.useItem` |
| 可不可以 | `SimWorld.itemReadyError` / `itemUseError` —— 点击时刻的门，恰如 `castUseError` / `castError` 之于一个技能 |
| 货架上有什么 | `TechRegistry` 的 `makeitems` / `sellitems`，加 `SimWorld.shopStock` 和商店自己的 `building.stock`（一个 Marketplace 的货架是地图的、不是游戏的） |
| 这个英雄能不能收货 | `SimWorld.shopReaches` —— `purchaseItem` 所应用的同一个测试，被暴露好让调用方先把谁走进范围 |

**它按什么**是一条形状像施法者 `Role` 的 `Use` 阶梯 —— *escape, panic, healSelf, healArea,
healOther, mana, replenish, manaRegen, raise, illusion, buff* —— 且它以物品的**技能 code**
为键、绝不以物品 id，因为一个物品的行为不在物品里（[`items.md`](items.md)）。
于是一个条目盖住在一座 Vault 买的一瓶 Potion of Healing 和从一只死 ogre 身上捡的同一瓶。
任何未列出的被带着、从不被按，那是错的安全方向。

**瞄准不是一张表。** 它是物品自己技能的 `target`，恰如
`RtsController.useInventorySlot` 为决定你这一击需不需要第二击所读的：一份 Healing Salve
要一个单位、一张 Town Portal 要一个点，而游戏里每瓶药水在按的那一刻以它行的 `Area1`
决定抵达谁而发出。那是 items 文档开篇所用的同一个三分。

**Town Portal 是一次按里的撤退**，且它救两件不同的东西。它要么在军队管理器自己的
`losing` 读数上发 —— `mode === "retreating"`，于是卷轴与走回家是一个决定而非两个会意见
不合的 —— 要么在**英雄自己那层皮**上、当它快在一场军队还没放弃的架里死时。
第二种情形是关于更小一个组所得出的同一结论，且那正是为什么一个 Computer+ 英雄不会死于
一次它本可走出的 gank。从不在它自己基地的门口，那里它会被花在走零距离上。

它**对一个玩家**在 `ESCAPE_HP`（40 %）离开 —— 对 creep 在 `LAST_RESORT_HP`（8 %）
且一点也不高于它，为此见上 *the fight that is lost* —— 而 40 % 而非 panic 线、
为一个容易搞反的理由：卷轴一被 *按* 英雄整个五秒无敌、**不可能在 channel 中途死**。
一个握着一张的英雄能被杀的唯一窗口是它按*之前*的窗口，而那个窗口的宽度是 AI 自己的
反应 —— 腰带每 `castPeriod` 走一次、Normal 上一秒半。一个 30 %、身上有一支军队的英雄
撑不过一秒不稳，于是设在 panic 线的阈值是有时在英雄已死后才第一次被读到。
40 % 是 `HERO_KILL_HP`：AI 自己的瞄准开始把这个英雄当作一个 kill 的点。

它瞄向**英雄自己**，那是 **double-click** —— `itemTownPortal` 解析到离所点之处最近的
大厅，于是点英雄是 "the user's own nearest hall"
（[`items.md`](items.md) § the one item that is not instant）。改瞄主基地是 one-click 形式、
且在要紧情形下对一次逃生更糟：一个在自己扩张旁逃的英雄会*跑过*本可救它的那座大厅。
五秒 channel 是 sim 的、英雄在它全程无敌 —— 站在它周围的单位不是。

**Normal 和 Insane 都留一张并补它**，优先在**自己的**商店、只把 Goblin Merchant 作兜底：
一个种族商店在基地里（于是差事是几秒而非一次跋涉）且其货架不会被另一个玩家清空。
`keepPortal` 是让补货变 prompt 的东西 —— 它把卷轴放在购物清单顶部，
于是一张被花掉之后的下趟在买任何别的之前先买另一张。

#### 补货压过 OPENING 买，且腰带上限不作用于它

报告：*"heroes don't seem to ever re-buy a scroll of town portal. this should be their number
one priority after they use their scroll of town portal!"* 两条分开的规则在拦它、
而两者都不是 `keepPortal`：

* **`RACE_FIRST` 领清单、且它的行重新满足自己。** 一份 Healing Salve 是 100 金对卷轴的
  350、且它每场架被喝，于是 orc 的两行 salve 比卷轴行 ever 被抵达更快转回来。
  `PlusItems.hadPortal` 是把对局两半分开的 latch：**opening** 是种族的
  （`RACE_FIRST` 先、且上节是为什么），一次 **replacement** 是清单上第一件。
  它在一个 pass 第一次在这个玩家任一腰带里看见一张卷轴时被设、且从不清除 ——
  花掉一张并不停止做一个带一张的玩家，那是 `keepPortal` 自己的措辞。
* **`PlusProfile.shopping` 是一个 HABIT，且它把补货数进去了。** 它是这个玩家费心填多少
  腰带，且它对着 *英雄正带的每样东西、掉落也算* 数 —— Normal 上两格是两瓶药水、
  或一瓶加一件从 creep 身上捡的东西，在那时 `shopper` 根本不返回任何人、AI 带着仍在
  银行里的金子余下对局停止购物。所以 `shop` 现在先问**买什么**再问**谁去取**，
  而一张 Town Portal 豁免上限：一个空*槽* 是唯一可拦它的东西。别的不豁免 ——
  该控制钉在 `tools/tests/ai-plus-items-test.cjs`。
* **……而它仍被从 SURPLUS 里买。** 上面两者落地后又报：它 *"is still not re-buying Scroll
  of Town Portal when able to / is available. it does sometimes but not very often."*
  在清单上第一没用、而那行付不起时，算术刺眼 —— 卷轴是 **350 金**
  （`[stwp] goldcost`）而一个普通行从 `gold − itemReserve` 买，于是一个 Normal computer
  在五秒购物 pass 看的那一瞬需要**手里 650 金**、Insane 550。那是一个 melee computer
  一次只握几秒的钱包，那 precisely 是 "sometimes but not very often"。
  在 `keepPortal` 下卷轴现在是一行 `Want.opening` —— 从 **purse** 买、恰如种族的第一批
  买、且为文件自己陈述的理由：*a replacement is not shopping*。金子地板存在好让商店不能
  吃掉建造顺序的钱，而一个围着带一张 Town Portal 做计划的玩家从建造顺序所出的同一个口袋
  买下一张。

  剩下的是游戏自己的：`[stwp] stockMax` 是 2 对 `stockStart` **440**，于是游戏里没有货架
  在 7:20 前带一张、不管 AI 想要什么，且它每 120 秒补一张。`pick` 问 `shopStock` 并等，
  那是一个玩家所等的同一个等。
* **……而它曾只从 HOME 被买。** 再一次报：AI *"seems to not want to re-buy Scroll of Town
  Portal if it doesn't have one"* —— 它该买一张、最好在它第一英雄上、
  *"when it gets the chance (e.g. near goblin merchant or has shop at home)"*。
  `shop` 里那趟只从在家的集结点起步（`mayShop`）、且只看家 `SHOP_REACH` 内的商店，
  而一支 Computer+ 军队大半对局在野地 —— 于是一个在两个 creep 营地之间 **STANDING**
  在 Goblin Merchant 的英雄没带一张走过去。`portalChance` 跑在腰带的时钟上
  （一个走过商店的英雄在范围里一两秒）并依次取两次机会：一个已有空格、且已在**任何**
  卖我们一张的商店 IN RANGE 的英雄 —— 任何地方、任何模式 —— 就地买它，带一次
  `shopbuyer` 挑好让卷轴落在那个英雄而非商店先收养的一个满腰带的身上；
  以及队伍集结时（`ItemCtx.mayDetour`，野地与家一样）最好的英雄拐去
  `PORTAL_DETOUR`（2000）内的商店。种族的开局买仍在 FIRST 卷轴之前。
  而一旦一张卷轴被带过，一张它尚付不起的缺失被 SAVED for：只要这里一家商店会卖一张，
  `pick` 停在卷轴行、而非把它下面的 salve 金花掉。
* **……而 BUILD LADDER 花掉了商店在存的钱。** 报告：它 *"must save gold toward a Scroll of
  Town Portal when it cannot afford one"*。`pick` 存了 SHOP 的金子，可 build pass 每几秒
  清空银行、且对腰带一无所知，于是 "the purse covers it" 是一个几乎从不来的时刻。
  `PlusItems.portalSaving` 在买自己所跑的恰同条件下答卷轴的价钱（`keepPortal`、
  没带卷轴、过了种族开局买、一个有空格的英雄、一家 NOW 会卖一张的商店 ——
  货架上有货且 tech 满足 —— 在家 `SHOP_REACH` 内或某英雄 `PORTAL_DETOUR` 内），
  而 plus/plan.ts `portalSaving` 把它作为一条 **reserve 行** 花掉
  （`AiPlayer.reserveGold`、我们的第四种行：它从滚动预算拿走 `qty` 且什么也不建）。
  一条 reserve 行从不 HALTS loop，于是它不能是阶梯死在上面的那行；
  它下面的行可为它把住的金子暂停、而它们的短缺随每枚采出的硬币缩小，
  于是 `releaseStall` 把它们读作存钱而非卡住。它坐在**核心军队正下** ——
  班组、大厅、英雄、Barracks、商店和 `CORE_ARMY_FOOD` 永不是什么在等的 ——
  且它被把住直到卷轴被 BOUGHT 而非直到付得起，因为在 350 放手会在同一 pass
  把金子直接交回阶梯。在阶梯 fixture 上作为最坏情形量过（2:30 起想要一张卷轴、
  从没取到）：tier 2 晚 34–48 秒落地、十分钟军队在同样几 food 之内。
* **……而 FIGHT 物品根本从没被买。** 报告：一个 Normal computer 从没买过一卷
  Scroll of Healing 或一瓶 Potion of Lesser Invulnerability，而一局观察的 17 分钟
  Echo Isles 对局同意。三个理由、每道门一个：它们坐在 Potion of Healing 之下，
  于是 Normal 的四格 habit 上限（creep 掉落算）先关上；它们从 `itemReserve` 之上的
  surplus 付、而 pass 看时银行站在 17–298；且它们是 Goblin Merchant 货，
  而 Echo Isles 的 Merchant 离任一出发 ~8000、过了 `SHOP_REACH`。
  所以它们现在是 `FIGHT` 行 —— ESSENTIAL（过上限）、从 purse 出（`opening`）、
  列在种族开局买正后、其 mana 之前 —— 而一张卷轴一旦被带过，一件缺失的与一张缺失的
  卷轴被完全一样地处理：在一个英雄站在商店范围里的无论何处被买、并在野地绕道上取
  （`fightChance`），其价钱在同一条 reserve 行上被从阶梯扣住
  （`PlusItems.fightSaving`）。之后量到：orc 在同一局 16:50 买下两者。
* **……而 Insane 仍没做真正努力。** 再报一次：Insane *"is still not making a big effort
  to always try to buy a scroll of town portal when it doesn't have one (e.g. from its own shop,
  an ally's shop or from a cleared from creeps Goblin Merchant)"*。以只数一张卷轴
  BUYABLE 且缺失的秒数的探针在三局观察的十二分钟 Insane 对局上量过
  （`[stwp] stockStart` 是 440，于是 7:20 前没有货架有、而 2:00 那张是 melee 交给第一
  英雄的免费那张），四个洞依次闭合：
  1. **reserve 坐在核心军队之下**，其 `SetBuildNext` 行（和工人的）每 pass 要多一个身体，
     于是腰带看时银行总在 350 以下。它现在直接坐在 Barracks 之下（`portalSaving`）、
     在其余工人、商店行和核心军队之上；FIGHT 物品的 reserve 留在卷轴曾所在的
     （`fightSaving`，分出成 `PlusCtx.fightReserve`）。
  2. **一支 ROAMING 军队从没靠近商店** —— 带 400–1200 金离一家 4000–6000，
     因为 roam 是地图上的一次集结、而绕道够 2000。缺一张卷轴、purse 盖得住且
     `portalSaving` 找到范围内一家商店时 `ComputerPlusAi.roaming` 为 false：
     队伍在家集结、离种族商店几步，拿到一张后再次 roam。
  3. **一支被打败的军队在家 `retreating` 坐了一分钟**、其英雄离自己商店 700，
     而那种模式下两道门都不开。`mayDetour` 现在在英雄回到自己镇内后开
     （`heroHome`）；回家路上从不、那通常被追。
  4. **一波走过一家 Goblin Merchant**、手里 550 金、离线 820。在一波上
     （`ItemCtx.wave`）绕道单独为 SCROLL 开、在 `PORTAL_DETOUR_WAVE`（1200）上
     —— 药水仍只在路过那里时买。
  一家其周围仍有 creep 营地的商店（`SHOP_GUARD`，800 —— 过每个营地 creep 的 `acquire`）
  不再被这些门中的任何一个、也不被普通购物那趟走向、且不为它存钱：
  *a cleared* Goblin Merchant 是开发者自己的措辞，而 Lost Temple 上两家 Merchant
  都坐在 18 级营地背后。只 creep —— 视线外一个玩家的军队是雾。
  一个已在被守卫商店范围里的英雄仍在那里买。

那些都不改开局：`pick` 不 *save*，它跳过一行付不起的、买下一行，
于是两分钟时没有 350 金在 reserve 之上、而 salve 是被买的那个 ——
那恰是 orc 与 human 第一批买的测试所钉的。

**购物清单**是 [`items.ts`](../../src/ai/plus/items.ts) 的 `LIST`，且它与扩张时钟出于
同一理由属于 strategy 旁而非难度：*买什么*是一个 melee 玩家买的、不是他们有多好。
它上面每个 id 都从一条真实商店行读出 —— `[ngme] Sellitems` 给 Goblin Merchant、
`Makeitems` 给四个种族商店 —— 而四个种族商店都卖 `phea`/`pman`/`stwp`，
那正是为什么那些锚定它。（留神近同形：`pinv` 是 Potion of *Invisibility*、
`pnvu` 是 Potion of Invulnerability、而 `pnvl` 是 Merchant 实际存货的 *Lesser* 那个。）

**一个种族以它自己的买开局**（`RACE_FIRST`），在那份清单上一切之前 —— Town Portal
包括。这在是偏好之前是算术：`pick` 按顺序走清单、在第一行付得起的停下，
而 Normal 上 `shopping` 只有**两格**，于是头两行之下的一切是那里从不被抵达的装饰。
两个种族有一个、且它们是以两种词汇说的同一个想法 —— *在 creep 营地之间把军队拼回去的
那件物品*：

- **orc 的两份 Healing Salves**。`[ovln]`（Voodoo Lounge）是唯一存 `hslv` 的种族商店；
  它是 100 金三充能、游戏里每金最好的生命；且 —— 让它成为 *first* 买而非便宜药水的那部分
  —— 它的行是一个 `healOther`（`Rng1` 500、无 `Area1`），于是它落在出来最惨的那个士兵上。
  两份，因为第一个营地花掉一份。INSANE 上它们整局在 FIELD 门被重买
  （`RACE_FIELD`、`heroChance`），因为这行否则只被回家那趟读、而一支 Insane 军队 roam
  —— 报为 "NOT buying healing salves after tier 1 at all"。Shadow Hunter（`SALVE_HERO`）
  被先服务并留住它们（`share` 不把他的算作多余）。
- **人类的两卷 Scrolls of Regeneration**。`[hvlt] Makeitems` *以* `sreg` 开篇；
  它同样是 100 金；而 `[AIsl]` 是同一效果的 AREA 版本 —— `Area1` 600、225 点生命
摊在 45 秒上倒进圈里站着的一切。于是人类的 captain 一次治好整支队伍，
那正是为什么 `healArea` 档问它一个不同的问题（下）。
- **不死的 Rod of Necromancy**。`[utom] Makeitems` 恰如 Vault 以 `sreg` 开篇那样 *以*
  `rnec` 开篇；它是 150 金 **四**充能；而每充能买的根本不是生命而是两个更多身体 ——
  见下 *The Rod of Necromancy*。它的货架从**空**起步（`stockStart` 0 对 `stockRegen` 60），
  于是 AI 像一个玩家那样等第一根：`pick` 问 `shopStock` 并沿清单往下走直到它在那里。

暗夜精灵以 `LIST` 已以其开篇的药水开局，于是它没有得到被发明的习惯。

#### ……然后是种族的 MANA（`RACE_MANA`）

报告：computer 必须 *"be more eager/keen towards using Clarity Potions to constantly restore
their heroes mana (all races)"*，以及 *"Undead should also buy and use mana potions (unlocked at
tier 2) and use them if their heroes mana is low (since they don't have clarity potions in their
shops)."* 后半完全对，且数据从三个方向这么说：

- `[pclr] Requires = etoe` —— **完整的** Clarity Potion 门控在一棵 Tree of Eternity 上，
  于是对三个种族它是别人货架上的后期物品。
- `[plcl]`、**Lesser** Clarity Potion，根本不带 requirement、花 70、且在四个种族货架中三个上
  （`[hvlt]`、`[ovln]`、`[eden]`）。
- `[utom] Makeitems = rnec,dust,skul,phea,pman,stwp,ocor,shea` **两者都不列**。
  不死的魔法来自一瓶 Potion of Mana，而 `[pman] Requires = TWN2` *正是*报告点名的 tier-2
  解锁 —— 由商店强制（`missingForShop`），于是这里没有东西需要一个时钟。

所以它自己有一行、为 `RACE_FIRST` 自己的理由 —— 一条腰带从不到达的行是不存在的行 ——
且为同一个从 **purse** 买。它坐在 **Town Portal 之后、通用清单之前**：
一条空槽输掉一场架、没有卷轴输掉军队。各一，因为这是 *habit* 而非囤积；
一个有钱的不死已以三瓶更多回应一份存下的钱包（`RACE_SURPLUS`）。

`PlusProfile.shopping` 在 Normal 从三到四、好为它腾地方。三格曾是种族的开局
（两份 Healing Salves、或两卷 Scrolls of Regeneration）加卷轴，而紧随其后的 mana 行在那一档
从没被抵达过一次。自 Normal 被拉向 Easy（"quite a massive difference … not very friendly for
beginners"）以来它又回到**二**，于是 Normal 上 mana 行再次不被抵达 —— 这次是刻意的：
英雄上更短的一条杆是那次削减的一部分。Insane 的六格仍够得到它。

**……而 Insane 上它有自己的一道门，因为一支 Insane 军队从不在家**
（`manaChance`、`manaSaving`）。后来报：computer *"don't seem to buy and use clarity potions.
most notably on Orc and i believe human as well"* —— *"especially during tier 3, Orc must be
more keen towards regenerating its heroes mana"*。那行在清单上的位置不要紧：
普通那趟只从在家的集结 WALKS（`mayShop`），而从 creep 时钟起一支 Insane 军队 ROAMS
（它设 `afield`），于是最初几分钟买的腰带没有随每充能被喝而再被买 ——
salve 的故事（`RACE_FIELD`）和法球的（`heroChance`）再来一次。所以种族的 mana 行得到
同一个野战门、在英雄自己装备之后：在野地绕道上取（从不在一波上）、在一个英雄站在商店
范围里的无论何处买、以及 —— 真正把一个英雄带回基地里种族商店的那一半 ——
当英雄带的少于 `MANA_KEEP`（2）瓶、一个可带下一瓶的英雄（`suits`：绝不近战英雄的 clarity）
有空间、且家 `SHOP_REACH` 内一家商店卖它时，roam 让出一 pass、队伍在家集结
（`roaming` 恰如问 `portalSaving` 那样问 `manaSaving`）。仅 Insane（`eagerMana`）：
它是 roam 的那一档。实时看着（Echo Isles、Insane orc 对 Insane human、十八分钟）：
两者从约三分钟起买 Lesser Clarity Potions、并在 tier 2 各买一瓶 Potion of Mana。

**一次开局买不是可自由裁量的花费**（`Want.opening`）。清单上别的每样从 `itemReserve` 之上的
surplus 买；这些从 purse 买。那正是 reserve 所为了的、诚实读：一个 Normal computer 上
300 金的余量意味着它根本从不逛街 —— 在 Echo Isles 上量到，一个 Normal orc 的金子**整局站
在 2 与 162 之间**而它付 peon 和 Grunt，于是 `gold − 300` 在五秒购物 pass 看的那一刻从没
一次为正。一瓶它永够不到的一百金 salve 是一座为一无所有而建的 130 金 Voodoo Lounge；
一个玩家从建造顺序所出的同一个口袋买 salves，因为在那个价钱上它们是建造顺序的一部分。

一次购买需要买家 **standing at the shop**，而 sim 自己收养范围内无论谁作顾客
（`tickShopBuyers`）—— 于是"选这个英雄作买家"的全部就是把它走到那里，恰如对玩家。
那次走只在军队 massing 时起步，于是差事从不把 captain 从一场架里拉出来。

**难度给它分级**像给别的一切分级一样，而那些数是**我们的**：
`shopping` 是它填多少腰带格（Easy 0 —— 一个新手知道商店在、然后忘了它）、
`itemReserve` 是它不肯放手的金子、`keepPortal` 是它是否围着有一张卷轴做计划
（仅 Insane、它把 Town Portal 放在清单顶而非底）。

`itemReserve` 也是本节曾警告的第二道门的答案 —— 物品金子是 `OneBuildLoop` 本要花的金子。
一道地板是一个分开的 pass 能诚实给建造阶梯第一调用权的唯一方式：商店看 surplus、
别的不看。它不是阶梯里的一档、也不假装是。唯一例外是上面的种族开局买，
且它是为一条陈述过的理由的例外、而非一个漏。

#### ……以及 BASE 被攻击时的一瓶 Potion of Healing（`defenceChance`）

开发者：*"when a Computer+ AI's base is under attack, and that player has a shop built AND is at
least tier 2, he should buy a potion of healing to hold in case his hero's health drops low"*。
普通那趟不能 —— 防守时 `mayShop` 是 false、刻意地，因为一个在防守中途被派去购物 LIST
的英雄是一个出了架的英雄。这是来自一家在被防守镇里的商店的一件物品，于是它是
`itemChance` —— Town Portal 自己的"在你站的地方买、否则一步过去" —— 带更短的绳
（`DEFENCE_SHOP_WALK`，1600）且**没有**绕道的 "not while in combat" 子句：
那场架正是药水存在的全部理由。军队的 `commit` 跳过一个在商店差事上的英雄
（如 `massing` 一直做的），否则 `defendPass` 每 pass 重新 commit 会在商店前把它掉头。
门控在 `ItemCtx.defending`（军队管理器自己的 `defending` 模式）、`ItemCtx.tier` ≥ 2、
一座我们自己的 FINISHED 商店其货清单列 `phea`（四个种族商店都列）、
没有任何英雄已带 Potion of Healing、以及 `shopping` > 0（所以不是 Easy）。
它跑在 Town Portal 之前：军队已在家。买下后它只被 HELD —— `press` 在任何 Potion of
Healing 的同一条杆喝它。货架自己的时钟仍作主：`[phea] stockStart` 是 440，
于是 7:20 前没有东西可买。

#### ……以及金子只是 SITTING 在那里时（`RICH`、`SURPLUS`）

reserve 答 *可不可以花*、那得是低杆否则一个 Normal computer 从不逛街。
它对一个 computer 在一局长局里花掉一半的另一个状态什么也没说：生产封在 `armyFood`、
tech 已完、银行里一千金。那正是 Goblin Merchant 整局未被拜访的状态 ——
一个英雄带一瓶 Potion of Healing，因为 `shopping` 把腰带封在一小把格、而通用清单已把它们
花在掉落上。

所以 `SURPLUS`（reserve 之上 500 —— 比最贵的行、350 金的卷轴还多）打开两样、且仅两样：

- **`RICH` 行**，它们是同一批被更深处想要的物品（第二卷 Scroll of Healing、第三瓶
  Potion of Healing）追加*在整份核心清单之后*，于是抵达它们意味着上面的一切已被满足；
- **腰带上限被取掉**。`shopping` 是一个 habit —— 这个玩家费心填多少腰带 ——
  且它对着英雄所带的每样东西数、掉落也算，于是一个走过两本 tome 和一只 Claws of Attack
  的 Normal computer 带着仍在银行里的金子余下对局停止购物。有钱时它填满它有的六格。

**一个种族的 surplus habit 领那些行**（`RACE_SURPLUS`），且有一个：**不死的 Potions of
Mana**，三瓶。它是唯一一个军队*就是*魔法的种族 —— 一个 Necromancer 为每次 Raise Dead 付、
一个 Banshee 为每次 Curse、一尊 Obsidian Statue 的 Spirit Touch 是花在别的魔法槽上的一条
魔法槽、而 Death Coil 是该种族的治疗 —— 且 `[utom] Makeitems` 存 `pman`，
于是一个银行有钱的不死 computer 的金子变成那个。

**Boots of Speed**（`bspd`、Merchant 的、250）在核心清单而非有钱清单上、且是两份清单带的
唯一 PERMANENT 物品。它从不被按 —— `[bspd]` 不是 `usable`，于是 `useOf` 答 null ——
且它不需要：一个 Computer+ 英雄 creep、在营地间走、从输架跑回家，而三者余下对局都更快。
它坐在消耗品之下，因为一瓶药水赢你面前那场架、靴子赢下一场。

#### 一次范围治疗何时花：军队受伤了吗，且军队在这里吗？

`armyHeal` 是 `healArea` 档、且它问三个问题而非像以前那样数受伤身体：

1. **它在抵达一个组吗？** 圈内 `CLUSTER`（3），否则卷轴在做一瓶药水的活、
   而药水在下一档。
2. **军队过半在圈里吗？** 那是让它成为一件军队物品而非更大一瓶药水的东西 ——
   一卷 100 金卷轴倒在最先到的两个单位上是 100 金花在两个单位上。对整个军队量、
   而非对恰好在英雄旁边的谁。这里没有东西把英雄*走*到任何地方：Computer+ 军队作为
   锚在 captain 上的一个身体移动，于是"等队伍围到你身边"是军队管理器几秒后自己满足的
   条件。
3. **军队受伤了吗？** **Pooled** —— 圈所盖的每个人的生命与最大值上的一个分数、
   英雄自己的也算，那是与数人头不同的问题。五个 90 % 的士兵不是一支需要卷轴的军队；
   三个 15 % 旁边三个完好的是。`ARMY_HURT` 是三分之二、且是我们的。

圈是**物品自己的** `Area1`（`areaOf`）、绝不是本文件的一个常量：
一条对着 `LOOK`（900、"this fight"）写的规则会许诺治站在一卷 Scroll of Regeneration
实际所画的 600 之外 300 单位的单位。

**问题 2 和 3 里那两个池不是同一个池**，而不对称正是要点。圈所 *covers* 的是它里面每个
友方身体、**盟友的也算**（见下）；被它量所对的 *party* 单独是我们的，因为那是英雄与之
同行的身体、而一个盟友站在地图对面的军队不是这个英雄的卷轴被浪费的理由。
把它们放进分母，一个有着忙碌盟友的 computer 永达不到那一半。

**而且有第二个倒它的理由、军队读数看不见。** 报告：*"Computer+ AI for human must use scroll
of regeneration if their hero has low health, even if the overall army is healthy."*
上面三个问题每一个都是关于 **party**，而一个从一个营地以三分之一生命出来、旁边五个未碰的
Footmen 的英雄三条全过不了、却恰是下一场架所系的单位。`selfRegenWorthIt` 是另一半：
英雄自己低于 `drinkBar`（45–60 %、它喝自己药水那条线）且没已在倾倒。
圈反正画在按者身上 —— `aim` 把一个范围物品留在它自己脚下 —— 于是两者是为两个不同理由
问的同一次按：*军队值不值 100 金，还是英雄值*。

它被刻意限于 **pouring** 那一类。两件很不同的物品答 `healArea`：
Scroll of Regeneration 及其 Replenishment 表亲以 `AIrg` 用 100 金倒四十五秒，
而 Scroll of Healing（`AIha`、`AIra`）在按的那一刻恢复 250。只有便宜的涓流值得花在一个身体上
—— 把军队的急救治疗以战斗外 54 % 倒进单个英雄是一个玩家会自踢的按。
上面的军队读数仍花任一种。

仍未碰：**Kelen's Dagger of Escape**（`AIbk`），一个点目标 blink、需要上面瞄准不做的
*where* 决定 —— 它是掉落、从不是商店存货，于是它等着。且有一座 BUILDING 上一个很人类的
按钮：**Call to Arms**。`Amic` 是人类城镇之钟，且它已被
[`plus/casting.ts`](../../src/ai/plus/casting.ts) 的 `townBell` 敲响 ——
对"有东西在我基地而我军队在别处"的回答、且从不在 Easy。

#### Rod of Necromancy：从已死的东西里出两个更多身体

报告：Computer+ 不死该 *"buy and also use Rod of Necromancy on corpses to get skeletons that
can help it creep and fight better, especially at the start of the game"*。

**它根本不是物品行为 —— 它是 Raise Dead。** `[AIrd]` 保留自己的 `code`
（[`sim/corpses.ts`](../../src/sim/corpses.ts) 警告的陷阱：`ACrd` 折到 `Arai` 而 `AIrd`
*不*）但它带整个 `Rai1..Rai4` 字段组，于是 `SimWorld.useItem` 以物品自己的数字跑技能
自己的 handler：**两个 Skeleton Warriors**（`DataA` 2、`DataC` `uske`）
出自 `Rng1` = 600 内**一**具身体、持续 `Dur1` = **65 秒**而非 Necromancer 的 45。
四充能（`[rnec] uses`）、22 秒 `Cool1`、150 金。

**尸体问题在两道门都是 sim 的。** `itemUseError` 问 `corpseRefusal` ——
handler 将从之取身体的同一半径上的同一查询 —— 于是一根在裸地上挥的杖在按之前被拒、
保留充能。[`plus/items.ts`](../../src/ai/plus/items.ts) 里没有东西重述它；
`raise` 档只答 *一个英雄何时去够它*：

- **营地仍站着时。** 一根杖所花的尸体由它被花于其中的那场架造出 ——
  一个五个里倒了两个的营地是地上两具骷髅所值的身体、外加三个还剩下来挥的 creep。
  等架结束会等到骷髅所为了的东西已完结。
- **在营地之间的走路上**，上一个营地的死者踩在脚下、下一个已看见
  （`LOOK * 2` —— "一场架就要开始"）。

一个真正的战斗身体就够、而杖要 `CLUSTER`：一充能不花 food、不花魔法、也不花下一场架
想要回来的任何东西，于是没有可权衡的交易 —— 只有四充能、而行自己的冷却已在配给它们。
一个独自侦察路过的工人仍不是一场架。

在阶梯上它坐在 **Wand of Illusion 之上** —— 这些身体真会挥、而一个幻象不造成伤害 ——
以及 **`mana` 之下**：一个空槽的英雄已输掉架正被赢下的技能，那比两具骷髅值钱。

#### Wand of Illusion：doubles 先 IN

一根 **Wand of Illusion**（`will`、`[AIil]`、三充能）造一个会走、被挥向、且
**完全不造成伤害**的身体 —— `DataA "Damage Dealt (%)"` 为空、即让它无害的 0，
而 `DataB` 是让它挨双倍的 2（[`illusions.md`](illusions.md)）。
于是一充能所买的全部是 *落在拷贝而非队伍上的打击*，而那让它成为两次按而非一次：

- **在一场架里** —— 阶梯自己的 `illusion` 档、恰如 `buff` 门控（一场真架、
  `CLUSTER` 个能还手的身体；一个走过的 scout 不算一个）。
- **在一个 ORANGE 或 RED creep 营地之前** —— `PlusItems.makeIllusions`，
  由军队管理器（[`plus/index.ts`](../../src/ai/plus/index.ts) `vanguardPass`）调用而非从阶梯
  抵达，因为到腰带能看见一场架时 creep 已挑好它们的目标、而英雄是其中之一。
  一个绿营一个都拿不到：它按一个英雄加一两个士兵定价
  （[`power.ts`](../../src/ai/plus/power.ts)）而杖整局三充能。

**它拷贝谁**是范围内最大的身体（`toCopy`）、不总是英雄：拷贝以**满**生命到达、
不管原身多伤（`initIllusion`），于是唯一值得读的是 `maxHp`。一个 Tauren 的 double 比一个
Tauren Chieftain 的活得久。它自己的拷贝被排除 —— 一个拷贝的拷贝是同一身体再隔一层 ——
以及杖 `Rng1` 500 之外的任何东西、那 `itemUseError` 反正会拒。

**多少**：`ILLUSION_CAP` 是 2、且以 *活着的 doubles* 而非按数陈述，
于是它无时钟自我限制 —— 第三充能只在其中一个 pop 后才被花、那是仍在进行的那场架。
数据里没有东西阻止一个英雄一秒内倒空杖：`[AIil] Cool1` 是 **0**。

**vanguard**，依次：

1. 队伍正走向一个橙或红营、captain 进入 `VANGUARD_RANGE`
   （1200 —— 在营地自己 `AcquisitionRange` 500 之外、留空间走到前面）。杖在这里被按、
   而非在集结点，因为一个 double 活**六十秒**（`Dur1`）、在家唤出的一个把其中大半花在走路上。
2. 身体被 **stopped where it stands**。仅把它留在 commit 外不够 —— 它会在已带的
   attack-move 下继续走，那是队伍*与*拷贝一起抵达而非在它们后面。任何已在挥的被放过。
3. `commit` 只走拷贝、径直朝营地、且**豁免 cohesion**（`strayed` 对一个幻象返回 false）
   —— 在锚前面正是全部工作。
4. `VANGUARD_LEAD`（3 秒）后身体跟上、架正常加入。

lead 从拷贝 **set off** 那一刻量、而非从按。杖被按时它们还不存在 —— 生成异步、
请求由渲染器排空 —— 于是抛它们的那个 pass 不能同时命令它们，而从按量起的 lead 会是
每难度不同的 lead（Easy 上三秒 `armyPeriod`、Insane 上半个）且在慢的那个上会在拷贝迈出
一步前花完。所以把住为 lead **加** `VANGUARD_SPAWN_GRACE` 而装弹，而 set-off 把期限
**拉进来** —— `min`、绝不 `max`，好让一个抵达营地、闲置、被重新命令的拷贝不能把期限推到
自己前面、让整支军队余下对局站着不动。每次 run 一次尝试、不管有没有按都标 done，
于是一个没杖的英雄不被每 pass 重问、一个有杖的不每几秒往走路里滴一个新 double。

**Mirror Image 是同一个 vanguard**（`mirrorVanguard`）。报告：Blademaster "uses mirror images
and attacks with the real blademaster + grunts instead of attacking with the illusion"。
施法者自己那档只在英雄 engaged 后按它、到那时营地已挑上他。
于是 `vanguardPass` 自己从 ANY 营几秒外按它（杖只在橙和红、因为它的充能是整局的；
Mirror Image 花魔法且会回来），images 走进去 `VANGUARD_LEAD` 而军队把住。
施法的英雄是把住不停的唯一单位，因为一道 stop 命令取消施法。
实时，一个 5 级营在头 12 秒朝 image 挥了 16 次、朝真军队 0 次。

#### 一个幻象是军队的 PICTURE，不是它的一部分

拷贝加入 squad —— 它们必须，否则没有东西给它们命令 —— 且属于 squad 被评判所用的**任何**
算术之外（`isCopy`，[`plus/index.ts`](../../src/ai/plus/index.ts)）。
其中每一个都以要紧的方式曾错、且全都已通过 Blademaster 的 Mirror Image 可达：

| 读数 | 数一个拷贝做什么 |
| --- | --- |
| power（`creepForce`、`oppositionHealthy`） | 对一个伤害为零的单位定价 `dps × hp` —— 队伍以它没有的力气走进营地，那正是 [`power.ts`](../../src/ai/plus/power.ts) 存在要防的失败 |
| 生命（`creepForce`、`readiness`） | 拷贝满血到达且**本该**死，于是 vanguard pop 被读成军队崩了、`fightLost` 从一个它还没开始打的营地行军回家 |
| food（`squadFood`、`gathered`、`armyFood`） | 一个 double 不占 food、活一分钟 —— 一波在即将消失的身体上相信自己够大，而生产上限停止训练真的那些 |
| 线（`squadCentre`、`pullPass`） | 拷贝刻意在前面，于是它们不许把锚往前拖；且一个在最后四分之一的正做着它恰所为了的事、不许被走出架 |

随之而来一处 sim 修复。`[AIil]` 把它的 double 归在**按者**之下、而非它所拷贝的东西下
（`SimUnit.illusionOf`，其全部工作就是链回原身 —— 两者对 Mirror Image 重合、且只对它）。
`levelUp` 走那条链让一个英雄的 images 随他升级，于是一个用英雄的杖造的 Grunt 的 double
会 ding、闪光、并作为一个 6 级 Grunt 站在那里。

### 伤员走出架、再回去

一个玩家在学会集火一个目标很久之前就捡起的唯一一块微操、且是这个 AI 完全没有概念的：
一个在最后四分之一上的 Grunt 离成为花在空无上的 200 金和 2 food 只**一击**，
而它正站在线上挨那一击。`pullPass`（[`plus/index.ts`](../../src/ai/plus/index.ts)）
把它走出、在那里把住、再让它回去。

它**不是** `retreatHp`、而区别是全部要点。`retreatHp` 是 *军队*放弃一场架；
这是一个士兵在架继续没有它也赢着的时候退出射程一步。两者独立、且都跑。

| | 是什么 | 为什么那个数 |
| --- | --- | --- |
| `PlusProfile.pullOutHp` | 0.25，且 **Easy 上 0** | 开发者的杆。Easy 给一道命令然后看它发生 |
| `PULL_BACK_DIST` | 900 | 开发者的 "around 800-1000"。一个远程士兵在 500 获取、一个施法者在 700–800 施法，于是它出了正要落地的一切 |
| `PULL_BACK_HOLD` | 10 s | 它在外面待多久 |
| `PULL_BACK_AGAIN` | 45 s | **see-saw 守卫** —— 从拉出 *开始* 量，于是冷却是整轮 |

三道门、且各自回答一种弄错这个的方式：

* **这个难度做不做这件事。** `pullOutHp` Easy 上 0，且那份 map 与读数一起被清，
  于是一个不微操的档从不留一个士兵站在游戏外。
* **它得 IN 一场架。** 一个受伤单位走过一张空地图回家不是微操、是逃兵 ——
  没有这个，每个曾掉到杆下的士兵会余下对局待在后面。半径是 `COHESION_COMBAT`（500），
  那是 cohesion 规则以"这个单位在战斗里"所意味的同一个半径；两者刻意对同一个单位说
  相反的事（*别把一个在打的单位拖回阵型* / *恰把那些拖出来*）且它们不许对在说哪些单位
  意见不合。
* **它不许 see-saw。** `PULL_BACK_AGAIN` 是开发者的 "some sort of internal unit timer"。
  一个在杆下一丝处被释放的单位紧接下一 pass 又想被拉，而一条没有记忆的规则是一个在
  余下战斗里走进走出线、而非在其中打的士兵。`pullDue` 是纯的、且两个方向由
  `tools/tests/ai-plus-army-test.cjs` 钉住 —— FALSE 那个最要紧、如这里一贯。

**它去哪从 ARMY 量、而非从单位自己的脚**（`pullBackSpot`，也纯、也钉）。
那是让它成为 *在其主人军队后面* 而非仅仅 *远离敌人* 的东西：一个已冲到前面的士兵一路走回
线后、而一个已在后面的不白再走九百单位。

**Insane 从那里往两个方向微操**（开发者的、且仅 Insane）：

* **一个 RANGED 士兵一到达就归队**（`pullRejoin`）。它的武器从它站的地方够得到，
  于是退出近战那一步就是全部救援、而其余 `PULL_BACK_HOLD` 是架白白没打出的伤害。
  它以 attack-move 回到它被走离之处（否则锚），于是它边射边进、而非穿过线走；
  see-saw 守卫（`next`）不动。英雄保留自己的规则。
* **ANYTHING 低于 15 % 回 HOME —— 远程单位和 HERO 也算**（`sendHomeHp`、`sendHome` /
  `homeTrip`）。开发者的：*"once a unit (even heroes) reaches below 15% health, it must return
  to its base to move away from danger completely … once above 22% health, the unit is safe to go
  join the army group again"*。（它曾是近战士兵独有、12 %。）退一步对一击就死的身体不是
  救援 —— 它走到大厅并在那里治（它的再生、一座 fountain、一口 Moon Well ——
  `wellPass` 仍可送它去一口、且那趟从不把它从井上重新命令 —— 或一尊雕像）。
  一个带 Scroll of Town Portal 的英雄在同一 pass 读它（腰带自己的杆）、那是更快的回家路；
  那次走是给没有一张的英雄。问它是不是在一场架里、从不问一个已在 `SEND_HOME_NEAR`
  （1200）家内的，且也从一次普通拉出转换而来（一个 24 % 被拉、出去路上又挨了一击的
  Grunt）。它在被治到 `rejoinHp`（22 %）或在那次走加 `SEND_HOME_REST`（45 秒）后归队
  —— 有界，因为一个暗夜精灵士兵白天什么也不再生 —— 且此后 `PULL_BACK_AGAIN` 内不再被派。
  15 % 与 25 % 拉出杆之间一个远程单位仍只被走到线后、再直接回去，
  同一份报告称那没问题。
* **一个 MELEE HERO 挥向它 REACH 得到的**（`meleeHeroReach`、`meleeHeroPick` ——
  纯、钉在 `tools/tests/ai-plus-army-test.cjs`）。报告：近战英雄穿过线走向组集火的 Priest、
  把伤害丢在路上。在 `commit` 里、组集火之前：仅当集火本身在英雄 `range` +
  `MELEE_REACH`（48）之内才取它；否则按 `reachValue`（targeting.ts —— 触及内施法者 2.5、
  远程 1.6、近战 1、一个英雄按 `bodyValue` 的 kill 爬升、全 × 多伤）取该触及内最好的身体，
  保留它已在挥的除非最好的以 `MELEE_SWAP`（1.35）胜过它；且触及内什么都没有时取最便宜的
  WALK（距离除以 `reachValue`、施法者按其所是的远程身体定价、健康英雄上的 anti-chase 规则）。
* **一个 RANGED 单位先补掉受伤的**（`finishWounded`、`finishPick` ——
  纯、钉在 `tools/tests/ai-plus-army-test.cjs`）。开发者的：*"focus down targets with low health
  first (if directly in range)"*。在 `commit` 里、组集火之前，每个远程士兵与远程英雄射
  其自己射程（+`FINISH_REACH`，32 —— 它从不为它走一步）内、低于 `FINISH_HP`（35 %）、
  生命 FEWEST、在我们自己眼下且它武器可触及的敌方身体。这一 pass 许诺的打击被计数
  （`owed`、各一个平均打击），于是五个 archer 不会全朝一只头两支箭就杀掉的 Ghoul 放箭。

从规则不显然、且漏了每一个都是 bug 的两个后果：

* **一个撤出的 captain 不是锚。** `commit` 把军队在它的英雄上把住（`armyAnchor`），
  于是一个被拉出架的英雄会把整支军队在它后面拖回去 —— 把一个受伤英雄变成没人下令的
  总撤退。一个撤出的英雄落到质心，而质心自己只数仍在线里的单位。
* **一次总撤退取代它。** `retreating` 已在把所有人走回家、`massing` 已在把所有人走向集结，
  于是两者整个清掉那份 map：同一单位的第二个目的地是两道互相撤销的命令，
  而一个陈旧条目会把那个士兵留在下一波之外（它在外时不计入 `squadFood`、
  与一个在治疗的出于同一理由不计入）。

### 英雄回家治疗 —— 有时

*"Computer+ AI players whose hero is very low on health (below 40%) must choose to go back to
base and heal sometimes."* `healTrip` / `healTripStep`：一个低于 `HEAL_TRIP_HP`
（40 %、也是 `HERO_KILL_HP`）、在我们镇外、且不在一场架里的 captain 为每次伤抛 ONE 硬币
（`HEAL_TRIP_CHANCE` 0.5，`Brain.healRoll`）—— 正面，整支队伍走回家
（`retreat(b, "heal")`）；反面，它继续玩、且那道伤在英雄回到线上之前不再被问。
在 `attacking`（`fightLost` 和 `retreatHp` 之下）和在营地之间于野地集结的 `massing` 里问。
它是普通的 `retreating` 走、但不是一场输架：`itemCtx.losing` 对它 false
（不读 Town Portal 去省那次走）、且它在 HERO 到 `HEAL_TRIP_DONE`（80 %）时结束、
而非在军队的 pooled 生命上、或 `HEAL_TRIP_PATIENCE`（90 秒）后。
钉在 tools/tests/ai-plus-army-test.cjs。

### 伤员，以及他们在哪治

一个在 HEALING 的单位不被派去打。三个来源、一条规则（`recovering`）：
一份 **Healing Salve** 或一卷 **Scroll of Regeneration** 挂一个再生 buff
（`ITEM_REGEN_GROUP`，一个前缀于是一个过滤器抓住整族），而一口 **Moon Well** 倒进被派去
的无论谁（`drinkWellId`）。三者都*随时间*倒 —— 两卷 45 秒 ——
于是一个被下药、直接行军回去的士兵花掉效果挨比它回得更多的打，那与没治它一样。
它在效果结束**或**到 `RECOVER_TO`（65 %）时被释放、取先到者，
且它在外时不计入 `squadFood`：数一个 `commit` 不会移动的单位是四个的一波如何出发时
相信自己是十个的一波。

**Moon Well** 需要两件分开的东西、且一件都没有。Replenish（`Ambt`）是一座 **building**
上的一个 autocast、而施法者的 `canAct` 当场拒一座建筑 —— 于是一个暗夜精灵的井整局、
每局、倒给没人。上膛现在经 `canArm` 问、一份短得多的清单（上膛是一个开关、不是一个动作）。
那只是一半：`Ambt` 的 `Area1` 是 400，于是一口井倒进*站在它那里*的无论谁，
而一支在集结点等的军队不是。另一半是 `wellPass` —— 对一口友方井的普通右键
（`{ c: "drink" }`）、只在 **massing** 时发，因为一趟井之行替换单位当时在做的无论什么、
在架中途跑它会把一个 Grunt 走出战线而非治好它。

### Burrows：orc 用来代替钟的城镇之钟

一座有 peon 在里面的 Burrow 会射，那让它成为游戏里唯一一栋工人变成塔的结构。
于是有东西在基地时，工人进去 —— 且**只伐木那些**。

**一座 burrow 由它 HOLD 的技能 code 问、而非由"有没有货舱"问。** `Abun` 是 Load
（Orc Burrow）。游戏里另一个仅工人的 hold 是 `Aenc` —— **Entangled Gold Mine**、
五个 wisp 所值的 `garrisonCap` 坐在你一座完工建筑上（[`night-elf.md`](night-elf.md)）
—— 而 `burrowPass` 以前把它当一座 burrow 扫进去。它未受威胁的分支随后每 army pass
把整个矿班组 **stand down**、`applyHarvest` 下一 build pass 把它们放回去，
而一个暗夜精灵 computer 整局每两三秒把它的 wisp 从自己金矿里进出一次。
那不是观感：它是该种族收入的大半，因为一个在走的 wisp 不在采矿。

那正是为什么它一次一个 peon 做（`{ c: "garrison" }`）而非经建筑自己的 Battle Stations
按钮：`battleStations` 收*最近*的无论哪些工人，在一个受威胁的基地上那意味着金矿班组，
而一座停止为它所资助的架付账的矿换几支箭是坏交易。`SimUnit.resKind` 是 sim 自己对
"这个工人在什么上"的回答、且它活过回家那趟，于是一个正搬一车木头回去的 peon 仍算伐木工。
它们经 `standdown` 出来，那是*记得*那份工作的门（`unloadBurrow(id, true)` →
`resumeGarrisonJob`），于是一个进去时在砍的 peon 出来在同一棵树上砍。

**……而 AI 把 sim 没能放回去的那些放回去。** 报告：orc *"seems to not return some workers
back to lumber gathering after they un-garrison from a burrow after a defense"*。
注意 *some*。Stand Down 记得的是一棵特定的**树**（`SimUnit.garrisonJob` 是
`{kind:"harvest", res, nodeId}`），而 `resumeGarrisonJob` 陈述自己的限 ——
*"a mine that ran dry or a tree that fell while it was inside simply refuses, and the worker
stands where it came out, which is the honest answer."* 一次 raid 恰是一棵树倒的时候：
peon 在里面半分钟、而班组其余把它在的那棵砍完。还有两种出来却没东西可回的：
一个夹在两次交付之间的 peon 没有 `resId` 给 `jobOf` 写下、以及一座**死**时班组仍在里面的
burrow 经丢掉记忆的那道门清空。

所以 `burrowPass` 自己留一份它对谁敲了钟的笔记（`Brain.burrowCrew`），
而 `backToTrees` 把 sim 留着站着的任何人走回**森林**。它与 Stand Down 在同一 pass 跑，
因为 `standdown` 同步经 authority —— 到下一行 peon 已出来、其命令已说它们发生了什么
—— 且它只碰一个命令字面为 `"idle"` 的工人，于是一个*确实*落地的 resume 从不被重新命令。

为什么具体地是森林、而非留给 `AiPlayer.workIdleWorkers`：那个兜底最终会够到它们，
可它的第一偏好是**一个短于五个的矿**。留给它，每次防守都会悄悄把伐木班组的一小份
变成矿工。

### 它不在一个它补不掉的英雄身上 park

anti-chase 规则作用于整支军队、不只是集火路径。`focusTarget` 曾是唯一知道英雄的东西、
且它在 Insane 以下不跑，于是 **Normal** 上根本没有东西阻止组在一个它杀不掉的英雄上 park、
而随它来的军队在杀着。`commit` 现在把一个单位从一个健康的敌方英雄上断开 ——
`heroKillable`，瞄准阶梯所用的同一条 `HERO_KILL_HP` 线 —— 并**把它重新瞄向一个身体**。
重新瞄准要紧：一次 attack-move 会被 sim 自己的获取应答、它取*最近*的敌人，
而它刚走开的那个英雄正站在那里。

### 有任何东西在防守时，一座建筑不是目标

报告：*"the Computer+ AI has a tendency to attack buildings first when sieging/attacking/raiding
an enemy's town."* 两个分开的原因、且两者都得修。

**阶梯根本没给一座建筑定价。** `focusTarget` 干脆跳过它们，于是唯一 ever *decided* 一座
Farm 与一个 Footman 之间的是 sim 自己的自动获取、它取最近。plus/targeting.ts 现在给一个定价：
`BUILDING` = 0.15，低于一个 WORKER（0.4），那是要紧的比较 —— 一个 Peasant 跑开并修理、
一座 Farm 两者都不，于是站在一支军队前面的两样东西里只有一个变得更贵去杀。
`naive` 读数这次**不**豁免（治疗和英雄溢价豁免它）：它按体量瞄、
一座 Town Hall 是三个 Tauren 的体量、而一个放任的 easy computer 会是三个里最坏的冒犯者。

每个玩家都做的唯一例外是*就是*那场架的建筑：`isTower` —— 一座武装建筑、
`AiPlayer.isTowered` 已用的同一读数 —— 被定价 `TOWER` = 1.5、高于一个士兵、低于一个施法者。
那是开发者自己的 *"army units and towers first"*。

**那个修正必须被问于 ORDER-LESS 单位。** 一次 attack-move 在接战时不改变单位的命令
—— `tickAttackMove` 以 `order` 仍 `"attackmove"` 挥击 —— 于是一个基地里几乎每个士兵是一个
其命令说 "attackmove"、其 `targetId` 是它正在打的建筑的单位。已有的 anti-hero 规则被写成
`u.order === "attack" && u.targetId`，那样读它从没看见它为之所写的军队；
两条规则现在只以 `u.targetId` 为键。（那是 *"the AI units still focused the hero quite a lot"*
为何在第一次修复后存活的大半。）

**……直到防守被打破。** `RAZE_EDGE`（2.5）是开发者的 *"until their army is noticeably
larger"*、以比率陈述：低于它 `holdTheLine` 保持纪律、任何游荡到一座 Farm 上的东西被重新
瞄向有脉搏的什么；高于它架除名义外已完、那波接着夷平。两侧都由 `armyPower` 定价
—— 与这里每个别的比较相同的 √Σ(dps × 当前 hp)，于是 2.5 在那些单位里约是原始战斗重量的
六倍。它是一个比率而非一个计数、出于这里别的每样同样的理由：
一个站着的 Tauren 不是一个站着的 Peasant。

### ……而攻城单位做相反的事

*"Things like siege units (mortar teams, demolishers, glaive throwers, meat wagons etc.) should
focus buildings whenever possible."* `isSiege` 回答它，且它从 **UnitWeapons.slk** 读、
而非从一份 id 清单 —— 可它得产出的清单是游戏自己的、且被写下：
`Scripts\common.ai` 里的 `AddSiege` 点名 MEAT_WAGON、MORTAR、TANK（Siege Engine）、
BALLISTA（Glaive Thrower）和 CATAPULT（Demolisher）。两列恰点名那些：

* **`weapTp` = `artillery` / `aline`** —— 一发朝 GROUND 飞并溅射的弹。
  那是整个炮兵名册：Mortar Team、Demolisher、Meat Wagon、Glaive Thrower 和 creep
  Catapult、别无其它。它们的 `targs1` 甚至不列 `structure`；一座建筑被爆裂的
  `splashTargs` 抓到、那个列。
* **一个 STRUCTURE-ONLY 槽** —— `targs` 承认 `structure` 且既不 `ground` 也不 `air`。
  一个只能打建筑的武器是单位为建筑*而*被给的武器：Siege Engine 的炮、
  Chimaera 的 Corrosive Breath（那是为什么那个槽在升级被买前被关掉）、
  以及 Mortar Team、Demolisher 和 Meat Wagon 各自恰因其地面弹够不到墙而带的第二槽。

**这避开的陷阱是 `atkType1`。** 一个 Raider 造成 *siege damage* 且不是一个攻城单位；
Troll Batrider 也是。以攻击类型为键，半支 orc 军队会走过你的 Grunts 去打一座 Farm。

**攻城在架期间继续干** —— *"siege units should focus buildings more, because that's useful
even during a fight"*。攻城分支里没有东西问 `hold` 或敌人是不是在炮旁：
一门炮在那波建筑（`razeAim`）处于炮自己射程内加几步（`siegeReach`）时被指向它、
否则指向它从所站之处 CAN 够到的最好建筑（`siegeNear`，按 `razeValue` —— 射程内一座塔先），
且只有两者都不成才走向那波的 pick。所有炮在一栋建筑上仍是要点：
四辆 Demolisher 在一座 Barracks 上，以其中一辆在四栋不同建筑间走的时间把它带倒。
`commit` 在下令前核对 sim 自己的 `weaponVs`，于是一门没有承认 structure 的槽的炮
落到普通规则、而非被命令向一个它只能站在旁边的东西。

### 夷平一座基地：从外到内

*"When Computer+ is sieging an enemy base, it should start from the outside and slowly destroy
outside buildings first instead of diving the enemy base. It should also focus towers and
production and upgrade buildings first."* 一波被 AIMED 向一座大厅 —— 一座大厅是点名一座
基地的东西（`baseTarget`）—— 而朝它走正是 dive：穿过每座塔、经过每座 Barracks、
到中间那一栋建筑。三块撤消那个：

* **阶梯**（plus/targeting.ts）：`razeValue` 有三档 —— 一座 TOWER（2.2）、一栋 PRODUCES
  的建筑（1.4：tech registry 里的 `Trains`、`Researches` 或 `Revive`，town hall 被留在外面
  因为把它与 Barracks 一起排就是把 dive 排名）、别的每样（1）—— 而 `razeCost` 是
  **离军队**的距离除以它。距离主导，于是一下一栋建筑总在剩余之物的外侧；
  那些档只把它掰弯，于是往里一排的一座塔先于边缘的 Farm、一座 Barracks 在约同样距离
  先于 Farm。
* **剥离**（`peelPass`）：一旦军队进入它被派去的大厅 `PEEL_RANGE`（2600）内，
  目标被按 `razeCost` 重挑、随外环进入 SIGHT（`knows`）每 pass 重问、
  军队进入其 pick 的 `PEEL_LOCK`（700）内后把住不动、且只被一个便宜 `PEEL_MARGIN` 的
  换掉，于是同价两栋建筑不能交换位置。每栋倒下的建筑以同样方式交给下一栋
  （`nextBuilding`，从军队量、不再从倒下的那栋量）。
* **一波在一栋建筑上**（`razePass`）：防守被打破（`RAZE_EDGE`）后，pick 的
  `CLEARED_RADIUS` 内每个士兵被命令到 **IT** 上、而非它 attack-move 走进的无论哪堵墙
  —— *除了* 一个在士兵 `RAZE_CLOSE`（500）内的敌方 BODY 先来（*"it should focus the
  enemy units if they are close instead of focusing buildings!"*），
  以及一个已在挥向一个身体或一座塔的被留给它。同一个半径现在在架的**任何**阶段把一个单位
  从一栋建筑上拿开（`stuckOnBuilding`，以前只在防守把住时问）、把住时 `SWAP_LOOK` 仍是
  触及。一个健康的英雄仍不是任何人为之被从建筑上拿开的东西 —— anti-chase 规则。
* **不跟着他们进去** —— *"if the defender runs back into their base (behind their buildings),
  the Computer+ AI must continue attacking the buildings and work its way inside instead of
  chasing"*。`assaultFrame` 画那波的 LINE：从 squad 中心（不是 captain、它是最可能跑进去的
  单位）到正被夷平的建筑的距离，加 `DEEP_SLACK`（250）。越过它的防守者已后撤
  （`deepIn`）并被留在 `commit` 所取的每个读数之外 —— 纪律门、Insane 的集火挑、
  逐单位换 —— 于是一支后撤的防守让那波继续弄建筑；一个已跟着一个进去的单位被放回建筑
  （`chasingIn`）。例外是一个仍在架*中*的防守者：正挥向我们之一、
  或在 `RAZE_CLOSE` / 它自己武器触及内对一个（一个隔一座 Farm 射箭的 archer）。
  而 `contactPass` 放过一支正在夷平基地的波（`assaulting`）：`CONTACT_LOOK`（1400）
  比多数基地宽，于是它里面任何防守者都被读作 "in contact"、而把那波重新瞄向他们的中心
  正是那次追击本身。

### 一个 Ghoul 的采集按钮不是技能 —— 且 Cannibalize 等架结束

报告：Ghouls "play their attack animation and stop it abruptly before the attack registers"。
实时追过（Insane undead、Echo Isles）：七分钟里 227 次 Ghoul 对 creep 挥击中
**188 次被取消** —— 且每次取消都是一道 **`Ahrl` "Harvest Lumber"** 的 CAST 命令、
瞄向正被打的 creep（118 次在同一只 Forest Troll）。施法者把它没有行的任何技能按技能自己的
数据分级（`roleOf`），工人被 `isPeon` 排除、而一个 Ghoul 不是 peon，
于是它的采集按钮被读成一个单位目标攻击技能；每次按在挥击中途重新派活
（`issueCast` → `cancelSwing`）每 `castPeriod`（Insane 0.35 秒）、比它的挥击短。
四个采集 code（`Ahar`、`Ahrl`、`Aaha`、`Awha`）现在都在施法者的 `NEVER` 清单里。

Cannibalize 有同一形状、且在它旁边被修：它与 `panic` 按钮坐在一起、后者在施法者被攻击时发
—— 对一个营地里的 Ghoul 永远是。它现在只在触及内没有敌人、且 Ghoul 低于 70 %
（`CANNIBALIZE_HP`）时被按，而一个在吃的 Ghoul 算作 `recovering`，
于是没有集结或 commit 命令把它从它的饭上走开。

## 礼节：glhf、gg，以及离开

经典 AI 从不做的两件事、都由该 issue 要求、且都被刻意做得朴素 ——
AMAI 给它的 bot 编造的名字和一本笑话书，而 issue #124 用明话排除两者。
匿名天梯简写的行、从 AI 自己的 RNG 流抽、由大厅已用来称那个槽的无论什么说出。

那些行经**普通聊天路径**发出（`RtsController.onChatSaid` → `MapViewerScene.deliverChat`），
于是一个 computer 的 "glhf" 像一句打出来的一样被路由、标记、着色、记录、中继给 LAN 客户端，
且一张带聊天 trigger 的地图看得见它。

**行和时刻都被抽。** `GREETINGS` 是八个开场白而非三个：一厅 computer 共享的三个不是抽、
是轮转，而一张四玩家地图上两个每局说同一个词。**没有一个称呼 ROOM** ——
"gl all"、"hf all" 和 "glhf all" 曾在清单里、又被拿出去：
一个座位无论大厅是什么抽同一行，而多数大厅是 1v1、那里问候 "all"
是把一个人当四个人问候。而*何时*每个说被按座抽进窗口
`GREET_AT`…`GREET_AT + GREET_SPREAD`（2-8 秒，`Brain.greetAt`），
而非 `GREET_AT + GREET_STAGGER × slot` —— 那是节拍器：每个座位按升序槽序、
恰好相隔一秒、每局说话。两个 computer 落在同一拍、然后一段停顿，
才是一个大厅实际听起来的样子。它仍是*按 seed* 确定的、像每个别的 Computer+ 决定。
`GREET_STAGGER` 存活因为**盟友开场白**仍由它错开（`openerTalk`），那里固定节拍是对的：
那些是句子而非两字母的词、读它们想要它们分开。

### 认输，不拆自己的基地

`hopeless()` 把局面读**两次**：五个 CLAUSES、每一个自身就是一次完败，
然后在它们之上一次 **weighed** 读数（`despair`）给那些同时在三处正输、
却在任何一处都没全输的对局。任一就够。然后局面得 *stay* hopeless `concedeAfter` 秒
（Easy 24、Insane 8：更弱的玩家更久才接受）、它说 gg、等五秒、并**离开**。

头三个各自意味着"从这里没有回来的路"、且关于**什么还站着** ——
没有大厅、也没办法立一座；基地里的 raiders 没有军队也没有工人；
基地里的 raiders 没有军队、也没有可造一座的大厅。第四个改读**架**：
*我们的英雄死了、他们的没有、且他们的在我们基地里。* 一个英雄是一支 melee 军队围绕其搭的
棋子，而对着一个已进你基地的活敌方英雄无英雄，是人们早在最后一栋建筑倒下前就打 gg 的
局面 —— 所以这一条刻意对建筑或金子什么也没说、且是四条里最松的。
让那安全的是 `concedeAfter` 而非那个子句：若 raiders 死或离开、若他们的英雄死或走出、
或我们之一回到场上的那一刻，它就解锁。

**Clause 5** 是拿掉敌方英雄、把**军队**放进去的 clause 4：
*我们的英雄死了、我们的军队没了、且他们在我们基地里*，不管站着的是谁。
它存在因为 clause 4 被证明只能偶然可达 —— 一局真实游戏里，在其军队其余正夷平基地的那一刻
玩家的英雄通常在别处，于是 `invaderHeroes` 是 0、什么也没触发。
两者都被保留而非一个取代另一个：clause 4 里的敌方英雄是让一个局面**早**输的东西、
而我们一支军队仍在场上。

两个项让 clause 4 诚实。它除 `heroes === 0` 外也问 `heroesLost > 0`，
因为"我们没有英雄"对每个还没造一个的玩家也为真 —— 没有它一次早期英雄 rush
会被读作一局输掉、那正是 `CONCEDE_NOT_BEFORE` 存在要防的错。
而一个已在祭坛复活时钟上的英雄算作我们*有*的一个：它在一分钟内满状态回来、
那是从这里的一步、且 AI 确实复活（`AiPlayer.reviveFallen`）。
"正在攻击的组的一部分"不是一个分开的概念 —— `invaderHeroes` 从与 `invaders`
完全同一个 `isInvader` 谓词数，于是它永不能超过它。

第三个子句 —— *基地里的 raiders、没有军队、且没有可造一座的大厅* ——
是让头两个可达的那条、且值得知道它为何必须存在。那两个都被一个幸存的**工人**否决：
clause 1 被"某人仍可把一座大厅立回来"、clause 2 被 `workers === 0`。
一个工人是一个玩家最后杀的东西，于是角落里两个带存金的 Peon 把认输整局开着、
而你得一栋栋夷平基地才能赢一局几分钟前已定的。注意 clause 3 仍拒绝说的：
一次夷平在大厅站着时**不是**输了 —— 那个局面真能重建、而 AI 把它玩下去。
且它自己解锁，因为 `hopelessSince` 在 raiders 离开（`invaders`）
或任何东西进入生产（`armyFood`）的那一刻重置。

### 加权读数：没有英雄，也没有大厅

五条"从这里没有一步"的子句是一条诚实规则、也是一条**窄**的。
一个子句的每一项都得全程为真，于是一个同时三进其二、进三条不同子句的局面
—— 那正是一局实际正被输掉时看起来像的 —— 一条都不匹配、被读成完全健康。
正那样报：AI 在一个人早会打 gg 之后很久还玩下去，因为 *每个英雄死了且大厅被夷*
本身不是五条中任一条。Clause 1 被一个有另一座大厅钱的工人否决、
clauses 2、3 和 5 要有谁站在基地、clause 4 要里面有一个敌方**英雄**。

所以子句留作 **floor**、而 `despair()` 是它们之上的第二次读数：
每项是该部分局面自身所值、它们相加、而 `CONCEDE_AT`（1 —— 一次整败）是那条线。

| 项 | 权重 | |
| --- | --- | --- |
| `heroesDead` | **0.5** | 场上没有我们一个、且至少一个倒下（第二和第三个 +`heroEach` 0.1） |
| `heroesReviving` | 0.25 | ……同样，但一个在一个会完成的复活时钟上 —— 取代 `heroesDead` |
| `hallDown` | **0.5** | 任何地方没有镇中心、扩张折进来 |
| `armyGone` | 0.3 | 少于 `ARMY_REMNANT`（3）个士兵、场上与队列一起、英雄除外 |
| `invaded` | 0.2 | 有谁站在我们镇里 |
| `invaderHero` | 0.1 | ……且他们之一是英雄 |
| `workersShort` | ≤0.2 | 经济 —— 见下、唯一不是 boolean 的项 |
| `broke` | 0.15 | 没有一座大厅的金子、那是让丢一座永久的东西 |
| `teamGone` | **每人 0.5** | 每个不再玩的队友 —— 见下 |
| `heroDeathsBehind` | 0.25 | **仅 1v1：** 我们英雄比他们多死 `HERO_DEATHS_BEHIND`（2）次或更多 |
| `firstHeroBehind` | 0.25 | **仅 1v1：** 他们第一英雄比我们的高 `FIRST_HERO_LEVELS_BEHIND`（2）级或更多 |

**两个重的是被要求权衡的那两个。** 一个没活英雄的玩家和一个没站着大厅的玩家各自半只脚
出局，而合起来就出局了：那两个是 `CONCEDE_AT` 被校准所对的、也是*唯一*一对无援助抵达它的：
一次英雄与大厅仍在其中的夷平打 0.74 并玩下去。

轻的那一半不能**成对**到那里 —— 那样最大的一对是 0.64 —— 而不带一个重项抵达线
基本上要六项同时（1.16）：没军队、一个工人、空钱包、一场英雄带队的 raid 站在基地、
以及一个队友走了、只有大厅和一个英雄在名下。那按任何读数都是一局输掉的，
于是天花板在该在之处；权重排除的是其中*任一项或两项*扛着一次认输。

`heroesDead` 除场上无英雄外也问 `heroesLost > 0`、为 clause 4 的理由：
"我们没有英雄"描述每个还没造一个的玩家。

**祭坛上的一个英雄不是场上的一个英雄。** 加权读数以前像子句那样把一个复活算作我们有的
英雄、而那正是一局 1v1 被报为永不结束的方式：军队没了、每个英雄死了、大半工人死了、
大厅被夷 —— 而 AI 有金子按 Revive，于是它整段复活、又下一段复活都读
0.5（大厅）+ 0.3（军队）+ 一点经济、在线下。一个复活现在取代 `heroesDead`
打 `heroesReviving`（0.25）：它的一半，因为一个正回来的英雄比一个没了的好，
且仍是某物，因为那是一个场上什么都没有的玩家。它是轻的 —— 光大厅 0.75、
大厅和军队 1.05、大厅和一次对一份工作经济的 raid 0.95。
子句仍把一个复活算作一个英雄（`Standing.heroes`）；只有加权读数把两者分开。

且一个复活只在它会 **finish** 时才是复活（`SimWorld.revivalUnderway`）：
一座中途被夷的祭坛以前留下英雄的 `revivingAt` 指向空无 —— 没有祭坛会再提供它、
而 AI 余下对局把它算作在回来的路上（`releaseRevivals` 现在把它作为 merely dead 交回）
—— 以及一个为 **food** 卡在队列头的复活，对一个大厅和 farm 没了的玩家那是永远，
也不是一个。一个英雄的 Mirror Image 不是英雄（`isCopy`）。

**`workersShort` 是一条 ramp 而非一个 step**、且是唯一不是 boolean 的项。
它在低于 `WORKER_ECONOMY`（10、约一个 melee 玩家开局下去后所跑的）时活、
且只在完全没剩时值满 0.2、之间成比例 —— 九个工人是 0.02、两个是 0.16。
在 10 处一个 step 是显然的写法、且因同一理由错了两遍：`PlusProfile.workers` 在 Easy
是 **8**，于是一个 step 会对整个难度从它第一分钟到最后一分钟开着、且根本什么都没在读；
而以一个平权重它翻掉三个 melee 玩家明显能翻回来的局面、被夷的大厅带两个工人和 900 金
—— 上节自己的 *"it can rebuild"* —— 在内。一条 ramp 说出一个工人计数意味着什么：
九是个擦伤、两个是一个被采空的玩家。它数**身体**，于是一个因其 Wisps 进了 Ancients
而跑得更少的暗夜精灵白带一点 —— 0.02 一个 Wisp、那是一条 ramp 付得起、
一个 step 付不起的错的大小。

**`armyGone` 以士兵数、不以 food 数。** 它以前是 `armyFood === 0`，
而一次换掉的军队剩两个 Grunts 把它把在零 —— 掉队者解锁了恰为读军队损失而存在的那个项。
低于 `ARMY_REMNANT`（3）个单位、站着或排队、军队就没了；英雄被留外因为它们有自己的项、
召唤物因为不花 food 且反正一分钟就没。它是一个 step 而非像工人那样的 ramp
—— 三太短、分级不了 —— 且像每一项它只在过了 `CONCEDE_NOT_BEFORE` 后被读、不能单独扛一次
认输。五个子句仍问 `armyFood === 0`：它们每一个是一次整败、而"完全没有军队"是它们所意味的。

**两个 1v1 项读 FIGHT、不是 board** —— 开发者自己的要求、也是一个 1v1 玩家对其架一直
往另一边走的一局所做的读数。英雄死亡为整局计数（`SimWorld.heroDeaths`，
每次归档到祭坛名册一次，于是一次复活后的死仍算、而一次 Reincarnation 或一个 pop 的幻象不算），
而第一英雄从开局起在 manners pass 上按 TYPE 记下（`Brain.firstHero` ——
一个复活的英雄是新的 sim id）、其等级从场上或祭坛名册读。对手是大厅起始位置里那另一个
座位、且在任何别的对局两项都打 0。各是一次败的四分之一、于是合起来一半 —— 一座大厅的
重量 —— 且它们只在读基地的那些项旁边才会把一个局面 tipping：落后两次死、英雄低两级、
军队没了且镇里一次 raid 是 1.0 并说 gg；同样战绩在一支站着的军队后面玩下去。
它们也让轻半的"基本上六项全"天花板成为 1v1 例外：那是刻意的、因为两者只对一局正被输掉的
对局为真。

**`teamGone` 是唯一一个不关于这个玩家自己 board 的项。** 一个退出或认输的队友是为他们
俩而画的地图上我们这侧少一支军队、且那让留下的每个以一种没有别的项看得见的方式更难。
它是**按人头** —— 每个走了的队友 0.5（`goneCount`）—— 那是开发者的裁定：
每次离开让一个 computer 更想走。它曾是 0.7 × 队伍占比、
那把 4v4 里三去一放在 0.23、除了一个已输的局面什么也 tipping 不了。

于是一个 4v4 computer 三去一在它旁边任何重的东西一出错的那一刻认输
（它的英雄倒：1.0；它的大厅被夷：1.0）而什么都不出时玩下去；
且两次离开单独扛一次认输（一个 6v6 五去二）。一个 2v2 从不到这里：
`teamLost` 先结束它。一个 1v1 和一个 free-for-all 没有队伍、打 0。
"Gone" 把一个被 WIPED OUT 的队友与一个退出的都算 —— 反正没有人在那里并肩打。

让更低杆安全的是让 clause 4 安全的同一件事 —— **dwell**、而非读数。
每项在局面恢复的瞬间解锁：一座立回去的大厅、一个复活的英雄、一次死掉或走开的 raid、
或一个从 Barracks 出来的士兵都在一秒内重置 `hopelessSince`。
那也是为什么 `concedeAfter` 第二次降下来（24 / 14 / 8）：
dwell 只为付一个从未输掉的局面、而一局已定的半分钟是谁都不想玩的半分钟。

这些数没有一个是 Warcraft III 的 —— 安装里没有东西描述一个会认输的 AI ——
于是它们是我们的，且 `tools/tests/ai-plus-concede-test.cjs` 钉住两个方向。
"玩下去" 那一半是要紧的半：一个认输一局它仍能玩的 AI 比一个从不认输的更糟。

离开是 `EVENT_PLAYER_LEAVE`、在地图自己的脚本上抛：

```
ComputerPlusAi → PlusHost.leave → RtsController.onPlayerLeft
                → MapViewerScene → interp.firePlayerEvent(player, EVENT_PLAYER_LEAVE)
                → Blizzard.j MeleeTriggerActionPlayerLeft
                   ├ ShareEverythingWithTeam  (if an ally is still alive)
                   └ MakeUnitsPassiveForTeam  (otherwise — units go to Neutral Passive)
                   → MeleeDoLeave → MeleeCheckForLosersAndVictors
```

这是 issue #124 明确要我们**不要**从 AMAI 抄的一件事：
"when the AI leaves it destroys its buildings, which shouldn't be happening in our case"。
AMAI 没有选择 —— 一份 JASS 脚本结束自己玩家的唯一方式是满足失败条件、
而失败条件是 *your team owns no structures*。我们不受那样约束、因为引擎是我们的：
抛事件跑暴雪自己的 leave 路径、它把单位交出而非杀掉，
而随后的胜利是地图自己的裁定而非我们的。

注意这依赖什么：`MeleeInitVictoryDefeat` 必须已跑、即它是一张带 melee init trigger 的
melee 地图。在一张从没注册该事件的地图上认输仍被说、AI 仍停止玩 ——
它干脆站在那里、像一个 alt-tab 了的玩家。

### ……以及根本不是对 board 的一次读数的认输

**若队伍一半或更多走了，其余认输** —— 一个 2v2 在伙伴离开的那一刻
（开发者的裁定）、一个 3v3 二去一。`teamCollapsed`，且它被刻意不经过
`hopeless()`：那个读数是关于*这个*玩家的基地、军队和英雄，
而一个其两个队友走了的 computer 可能坐着一份完全健康的经济而对局已完。
一个现在是 1v3 的 3v3 不是谁会玩下去的一局。出于同一理由它豁免
`CONCEDE_NOT_BEFORE` —— 一个在九十秒离开的队友与一个在十分钟离开的同样彻底定了对局。

**"Left" 得被 ASK —— 场上不说它。** `MeleeTriggerActionPlayerLeft` 只在没有盟友剩时
把一个离开者的单位交给 Neutral Passive；有一个时它调 `ShareEverythingWithTeam`、
而单位仍是离开者的且仍共盟。这条规则以前把 "left" 读作 *地图上什么都没有*，
于是一个退出的队友看起来与一个仍在玩的完全一样、而它从不触发。
`PlusHost.playerOut` 是答案：`RemovePlayer` 已从对局取出的座位
（viewer 的 `playersOut`，由脚本的 `playerGameOver` hook 和 `peerLeft` 写入）
—— 离开与失败一样。`teamPass` 把它们从 `Brain.allies` 取出。

分母得被 **latched**。`Brain.team` 是曾为队友的每个座位、且它只增长
—— 包括一个在我们第一次看之前已离开的座位、因为它的单位仍站着说它曾在那里 ——
因为若名册每 pass 重新派生，离开的玩家会随分子一起离开分母、而比率永不移动。
一半或更多、对着队伍开局时数：二去一认输、三去一不。

### ……而 Insane 上，一张 MINED-OUT 地图以最后一架收尾

`PlusProfile.finalFight`（仅 Insane）。一旦**地图上没有一座金矿还有金子**
（`noteMinedOut` —— 一座干矿被从 `SimWorld.mines` 划掉并塌掉，
于是测试是一张空表、且从不在十分钟前），两边再没谁会被付钱，
而一波所等的每道门都是一道在等什么东西被 BOUGHT 的门。
报告：两个 Insane computer 在 46 分钟 Echo Isles 对局最后十分钟坐在 28–32 food、
在一个两者永付不起的 tier-3 波 36 之下（`attackFood` 16 + `attackFoodPerTier` 10 × 2）。

所以从那时起：

- **`waveReady` 抬起每道门** —— 军队 food、攻城、Town Portal、refill ——
  而一波在上一波结束后 `FINAL_REGROUP`（15 秒）带剩下的无论什么出去。
- **它去一个玩家的基地**（`pickTarget`，队伍的集火先）—— 不 creeping
  （`creepNext`）、无不死杆（`mayAssault`）、且一场赢架总被 press on（`rollWin`）。
- **它不中断。** `fightLost`、`retreatHp` 和 heal trip 为对一个玩家的一波被跳过，
  而 `contactPass` 接战它遇上的无论什么、而非走回家：
  一次撤退为一架更晚的架省一支军队、而没有那一架。
- **OUTCOME 决定对局**（`finalLost`，挨着 `hopeless`、经同一个 `concedeAfter` dwell）。
  `victoryPass` 一旦军队相遇就留一份最后一架的记录 ——
  我们带来的最多 power、和他们在最后一次 contact 时的。当我们仍站着的一切低于我们所带
  的 `FINAL_LOST_SHARE`（五分之一）、且他们剩的压过它时，它说 gg。
  一场它赢下的架把他们最后的读数留在它补掉的掉队者上、而军队走进他们基地。

矿从整张地图读、那不是雾作弊：一座金矿不是隐藏信息、
且关于敌人什么都没被读 —— 只有再没谁会被付钱。对局日志写
`AI final fight — the map is mined out` 且 STATUS 行带 ` final`。

## 队伍游戏：与盟友说话，以及侦察一次

[`src/ai/plus/teamchat.ts`](../../src/ai/plus/teamchat.ts)。全部在 **1v1 里惰性**
—— 每个分支先读盟友清单、而在一个 free-for-all 里它为空 —— 且全部走
**allies channel**（Ctrl+Enter 的、`ChatScope` `"allies"`），
经 manners 所用的同一条 `PlusHost.say` → `RtsController.onChatSaid` →
`MapViewerScene.deliverChat` 路径。没有第二条 channel：行由 `chatRecipients` 路由、
打 `[Allies]` 标签、着色、记录、中继给 LAN 客户端、并像一句打出来的一样抛给地图自己的
聊天 trigger。

一个盟友被问于**同盟矩阵**（`coAllied`、两个方向上的 PASSIVE）、绝不是队伍号
—— 一个单向 passive 授予不是同盟，而 `src/game/chat.ts` 长篇解释为什么那个区别承重。

### 它说什么

**问候说完之前什么也不说。** `OPENER_AT` 是十四秒地板、而 `greetingsDone` 是其余：
每个座位的 "glhf" 落在它为自己抽的时刻（`Brain.greetAt`），
于是最后一个比任何固定地板能知道的都晚、而开场白以前与它们交错成开局时一面墙。
它从实际抽到的时刻读、而非从窗口天花板，于是一个 1v1 —— 以及一个其 computer 全掷早了的
大厅 —— 不为没人还会说的问候压住它的开场白。

* **它的 OPENING，一次、靠开局** —— *"i'm going footmen"*。
  它即将训练什么、在十四秒那是 tier 1 且没有别的：`openingUnits` 取 strategy 自己的
  tier-1 行、最重的先，并为二十一个里十四个在 tier 1 不点名可造之物的 build 回落到本族的
  **opening soldier**（`openingUnit`，plus/plan.ts）—— 一座 Barracks 立起后 `buildableMix`
  将给的同样两个答案。由**游戏**自己的 `UnitDef.name` 点名、于是一个本地化安装说它所说的；
  只有复数是我们的（`plural`，teamchat.ts —— 对名册真发的复合词 Rifleman 和 Footman
  "-man" → "-men"，以 `ROOT_MAN` 留住那个 merely *ends* 那样的词：
  Shaman 是 shaman、且 Orc08 自己的 `war3map.j` 写 "shamans"）。

  它以前在这里宣布 **strategy**、而那是开发者自己的 bug 报告：
  一个盟友在第一分钟被告知 *"i'm going tauren"*、看了四分钟 Grunts，
  而那个 computer 下一行是 *"switching to grunts"* —— 一次切到开局、每一局。
  开局是它正以什么开局；build 在它成真时被陈述。
* **它正切到的 build，从 tier 2 起** —— *"switching to knights"*、
  *"going hippogryphs to counter their air units"*。精确说这是什么：
  不是一次策略切换（Computer+ 整局守住它掷的 build）而是真正挪生产的两样 ——
  tech tree 打开、以及 counter 重新加权。`STRATEGY_TIER` 是地板、
  且是 strategy 被陈述的地方：在一座 Keep 以下 mix 顶上*就是*已宣布过的开局，
  于是它下面唯一能产出的行是上面那条。它是地板而非一个时刻 ——
  行随 strategy `buildableMix` 实际能产出的第一行落地、于是出去的是正被训练的、
  而非被打算的。`switchReason` 只在这个难度确实 countering、
  且出于它相信的样本时才怪敌人，因为一个把自己 Castle 完工造成的切换怪到敌人头上的
  computer 是一个在胡说的 computer。`SWITCH_MARGIN` 是真滞回、且不是可选：
  `buildableMix` 是连续重新加权，于是两个近乎相等的行不停换位、而每次换位都会是一行。
* **"help me"**，两个条件之一。**多于一个对手**同时有单位在它镇里
  （`isInvader`，于是隔壁一个 creep 营地不是入侵）—— 同时两个按算术就是紧急。
  或**他们之一正在压过它**（`overrun`）：攻击者数不是让一次 raid 紧急的东西，
  而你基地里一个对手是一场普通 melee 游戏、直到站在那里的答不了走进来的。
  那是一个比较而非一个计数，于是它以 `powerOf` 定价 ——
  这个 AI 所决定的每场别的架的两侧所用的同一个 √Σ(dps × 当前 hp) ——
  对着我们站在镇里的一切、以 `OVERRUN_EDGE`（再一半）为杆。
`OVERRUN_BODIES` 是比率之下的地板、且做实事：一个其军队出去 creeping 的玩家
*没有* 家里防守，于是没有它一个走过 Ziggurat 的 Ghoul 以你喜欢的任何余量压过基地。

* **它即将打谁** —— *"im going to hit the undead"* —— 当那波朝一个 **player** 出发时。
  不是一次 creep run、也不是那波被拖进的一场野战（`contactPass` 的目标带 `id` 0）：
  一个队友不能加入已在宣布者没选的某处发生着的什么，于是目标得点名一个其 owner 是我们
  与之交战的座位的单位。对手以**种族**点名（`playerNames`），因为那是一个人所说的、
  也是一个队友无需查任何东西就能据以行动的 —— "the undead" 已说出 Ghouls 要来，
  而 "purple" 是一块得先在小地图上找到的色块。一个种族不唯一，于是它**只在必须时**被限定：
  两个玩同一种族的对手以他们坐的位置区分 —— *"the undead at the top"*、
  *"the human in the middle"* —— 而一种里只有一个就干脆 "the orc"，
  因为没人需要的位置是噪声。位置是**相对共享该种族的玩家**、而非相对地图自己的两半，
  那是让这些词对说者与听者意味同一件事的东西；轴取该组沿其更散的那个、
  三个取一个 middle、四个同时取两轴（`spotsFor`，+y 是北）。两端都对同样座位、
  把 **speaker 留在外**跑 `playerNames`（`line.from` 对每个听者已知），
  于是一个说 "the undead" 的不死 computer 意味另一个、而写出的每个短语解析回它被写关于的
  座位（`namedPlayer`）。种族是大厅的（`PlusHost.playerRace`）、且与起始位置有完全相同的
  地位 —— 一个 melee 大厅在一个单位动之前就把两者印在玩家名字旁。
  **颜色是兜底**，给一个没有已知种族的座位、以及给四者之一地图几何分不开的
  （同一象限里两个起始*两者都不*命名，因为一个适合两个玩家的名字比一块色块糟）。
  `COLOUR_NAMES` 是安装自己的清单、以安装自己的次序
  （`UI\TriggerData.txt` 的 `playercolor` 枚举，`Color00=…PLAYER_COLOR_RED…`
  到 `Color11=…PLAYER_COLOR_BROWN`），问 `PlusHost.playerColor` 而非把座位号拿来，
  因为 `SetPlayerColor` 能挪一个。读一句听到的话试两种词汇、因为一个*人*仍会打颜色。
  `attackSaid` 留的是 *player* 而非一个 flag，于是重新瞄向不同敌人是一次新宣布、
  而 `ATTACK_TELL_GAP` 内同一个不是 —— `attacking` 随建筑在它底下倒下重挑它的目标。
* **"im coming with you"**，然后它真的来：承诺靠把它自己的波指向那个玩家来守，
  因为差一点都会让那行成为谎话。**沉默是另一个答案。** 一个不感兴趣的盟友什么都不说
  —— 没人每次队友宣布一次攻击都打 "no"，而一次宣布被每个盟军 computer 同时听到，
  于是这里一句说出的拒绝会是频道上最吵的东西。不感兴趣恰是 `busyLines` 已点名的状态、
  加那波自己的时钟（`waveReady`）：一个因队友问了一句就带三个士兵走出去的 computer
  会用它自己已决定一次攻击所需的更少东西进攻。
* **对别人呼叫的回答** —— *"omw"*、*"coming, tping to you"*、或一条说出 **why** 的拒绝：
  *"i can't come there right now, i'm under attack too"*。拒绝与那支救援波一样是特性的
  一部分：一个被告知没人来的盟友可以据以打那场架，而一个什么都没被告知的盟友等一支
  永不来的军队。

### 它听到什么

`readAllyCall` 把文本折成小写、把每个非字母变成空格，然后按 **word** 匹配，
于是 "HELP!!"、"Help me."、"help-me" 和 "i'm dying" 是一条消息、
而 "helped"、"helping" 和 "helpful" 根本不是消息。

**读数的次序就是整个 parser**，而它的每一步是本文件自己说的一行被留在它下面那个读数之外：

1. `joining` 在 `coming` 前，因为 `JOIN_LINES` 里每一条都含 "coming" 一词 ——
   没有它 "im coming with you" 被第三个队友听成某人在回答一次没人发出的求助；
2. **拒绝**，因为它们每一条都含一次请求被认出的那个词
   （"i can't help right now" 不是一次求助）；
3. **被攻击**（`VICTIM`）先被搁一边 —— "im under attack by the undead" 和 "the orc is
   rushing me" 带攻击动词且点名一个种族、且两者都是 HELP 的呼叫；
4. **集合令** —— "attack"、"lets hit"、"push mid"、"lets attack the undead" ——
   一次对陪伴的 REQUEST，由其 SHAPE 认出（行以动词开头、或它是 "lets …"、"… with me"、
   "time to …"）而非由名字，因为 "attack!" 不点名谁、且是现有的最常见集合令。
   一个 computer 宣布的东西没有那些形状之一："attacking blue" 以主语开头、
   而 `attacking` 不是 `attack` 那个词；
5. **攻击宣布**，它额外门控在有一个**颜色**被点名上 —— 那道门正是让它不吃本文件自己的
   `HELP_CALLS` 的东西，其中一条读作 *"i'm under attack from multiple sides, need help"*。
   一次求助不点名颜色；一次宣布总点名、因为点名谁是它的要点。
   `namedColour` **最长优先**匹配，否则每次叫打 light blue 都被听成叫打 blue
   —— 一个不同玩家、通常在地图另一边；
6. 然后才 `help`。

**一次集合令欠一个回答；一次宣布不欠。** 一个不感兴趣的队友的 "im going to hit the undead"
得到沉默、那是一局队伍游戏读起来的样子。"attack!" 是一个问题、且每个盟军 Computer+ 玩家
都回答它 —— yes（`RALLY_ACCEPT_LINES`，且那波真去）、已在做（`RALLY_ALREADY_LINES`）、
或 no 且 WHY（`RALLY_BUSY_LINES`：基地被攻击、在一场架里、creeping、军队死了、
军队太小、太早、在帮别人）。一次 HELP 呼叫被拒的理由比一次集合令少、
且 creeping 不是其中之一（见下）。每 computer 每 `RALLY_ANSWER_GAP` 一次，
于是 "attack attack ATTACK" 被回答一次。一个未点名的集合令由每个听者瞄（`rallyFoe`）：
其基地离 CALLER 的军队最近的对手，那是一个打 "lets attack" 的人所站在其前的那个。
它 join 在难度最早一次进攻上、而非那波自己的时钟 —— 一个队友问就是自己去的一个独立理由。
每条回答行以一个 `BUSY` 或 `JOINING` 读的词开头、且测试钉住它：
一句被听成求助的 "can't join, my base is under attack" 会把下一个 computer 的军队行军到
一个没人叫它去防守的基地。

没有那个次序，两个 computer 余下对局会回答彼此的回答，那正是为什么
`tools/tests/ai-plus-teamchat-test.cjs` 把本文件自己的词汇跑过它自己的 parser、
并要求没有一条回答读成一次呼叫。

一次呼叫只在它 **addressed to this computer** 时被行动（`deliverChat` 已算出的收件人清单
—— 它读不到它不是收件人的聊天、正如它看不穿雾）、且只从一个它实际 **co-allied**
的玩家：一个在 all-channel 打 "help" 的敌人是在嘲讽。
在 `heard` 里什么都**不**做 —— 呼叫被停在 brain 上、由 manners pass 回答，
因为 `heard` 从聊天投递中途被调、在那里回答会从自己的路由内部重入 `deliverChat`。

### 来帮忙

**"被攻击"是关于它自己基地的事实**（`underAttack`）：
它在防守，或 `nearestThreat` 点名了某个人。
它以前是 `townThreatened()`，那是建造阶梯的一项顾虑，
数的是计划曾建立过或打算建立的每一个镇子，
于是一个丢掉的扩张恰好挨着盟友基地的 computer
会拒绝帮那个盟友：那些"在它基地"的敌人其实在盟友的基地里。
一个镇子只在那里还立着它自己的建筑时才算数
（`AiPlayer.townHeld`），主基地永远算。

**它因三个理由说不、且 creeping 不是之一。** 基地被攻击；它的军队崩了
（一次从 PLAYER 军队的撤退、或剩得太少）；在与一个玩家的一场架里。
"can't, i'm creeping" 曾是第四个、且它恰在要紧的那些呼叫上适得其反 ——
一个营地等得起、一个队友的基地等不起 —— 于是一支 creeping 队伍丢下营地就走，
而 `helpResume` 在救援结束后把它带回营地。"没军队" 杆是一支 CREEPING 队伍的
（`min(attackFood, creepFood)`，Normal 上 10 food）、不是一波的，
且它数 squad 里活着的一切（`rescueFood`）—— 伤员也来。
它以前是以 `squadFood` 量的 `attackFood`，后者漏掉每个被拉出线或在喝的士兵，
于是一个带一个英雄、四个 Grunts 和两个 Headhunters —— 二十一 food —— 的 orc
从一个 creep 营地中间告诉它的盟友它没有军队。

**它去盟友的 ARMY。** 三个答案、依次，而头两个都是"他们单位在哪" ——
因为那是 "help me" 的意思。**那场架**，若有一场可看：周围敌人最多的那个盟友单位，
那是帮助被需要之处、而非仅是盟友所在之处。否则**他们的军队**：他们战斗单位的质心、
工人和建筑留外。只当他们场上什么都没有时才落到**他们的基地**，
那时他们的基地确实就是他们在哪。

中间那档是新的、而次序以前只是 fight-then-base，那时错得比对得频得多：
`allyFight` 要他们那些 *我们* 能看见的敌人，跨一张地图那通常意味着 null ——
于是军队走到一个盟友并没站着的基地、救援哪儿也没到。
一个被求助的人走向小地图上的友方单位、而非友方建筑。

这一切都问 `AiPlayer.knows`，它在一局 melee 队伍游戏里通常完全不作弊就说 yes，
因为一个 force 授予 `ALLIANCE_SHARED_VISION`、而 computer 已在透过它队友的单位看。
只敌方 *players*：一个盟友选择走进的 creep 营地不是 "help" 的意思。
一个盟友*基地*在哪是公开的 —— 一个 melee 玩家从第一帧就被展示其队友的起始位置。

**帮助超过 2200 远时它 BY SCROLL 来** —— 开发者的规则和数：
*"if the help is needed far away (more than 2200 units) then the Computer+ AI must use a scroll
of town portal to teleport there if possible, otherwise it should walk there"*，
并先把军队集结在英雄上 *"to ensure that every unit is affected by the teleport"*。
那是把军队带回家防守的 recall（`recallPass`、`RECALL_FAR` = 2200）瞄向别人的镇，
而 `helpPortalPass` 以同样部件跑它：`recallGather` 把每个士兵走 **AT** 英雄、
而英雄被把住不动，`recallReady` 一旦整支队伍在 5 秒 channel 结束时将处于其 `Area1`
（1100）的 `RECALL_INNER` 内就读卷轴 —— 或在 `RECALL_PATIENCE`/`RECALL_QUORUM`、
或在 `RECALL_DEADLINE` 带到了的人 —— 而掉队者在 channel 里继续走进来，
因为卷轴收其等待 END 时站在圈里的无论谁。它从 `answerCall` 起拥有军队、
直到卷轴落地（在 `defendPass` 下、`contactPass` 上），随后把那波从它现在所站处指向帮助。

"If possible" 是两件事。英雄得握着一张它此刻能按的卷轴（`portalReach`），否则救援走过去。
且落地得真 **THERE**：一张 Town Portal 的目的地是一座 **town hall**
（[`items.md`](items.md)）、离它瞄向的点最近的友方那座，
于是 `portalLanding` 问那在哪、且卷轴只在省下至少 `RECALL_FAR` 走路时被花。
一个在地图中间、离任何大厅都远打着的盟友被走过去；
那个把卷轴花在 BASE 架且仅此的旧门（`PORTAL_WALK`，5400）没了，
因为开发者的规则是距离。

**他们哪座大厅是第二个决定、且它是卷轴的瞄准。** 一张 Town Portal 落在离它**被瞄向的点**
的 `nearestHall`，而它以前被瞄向的点是 `helpSpot` —— 他们的军队、或野地里一场架 ——
那常常离正被拆的建筑相当远。于是一个在*扩张*被围的盟友得到一支在*主矿*的救援军队、
离他们问的那场架整一座基地远。所以 `hallUnderAttack` 答那座大厅而非一个 yes/no，
而那座大厅既是卷轴所瞄、也是那波被派往之处。几座同时被围时它取**最忙**的一座、
以身体数（`fightSize`）而非按距离挑：一次已抵达两镇的 raid 正在更忙的那个被输掉，
而离我们最近的读数会把救援派到恰在我们这侧地图的那个。`allyBase`
—— 不花卷轴时军队*走*向哪 —— 仍偏好近的那个，因为两分钟到的走与现在到的传送门
是不同问题。

那次按本身在 sim 里需要一处修复：`SimWorld.nearestHall` 接受一座 **allied** 大厅，
那是物品被陈述的行为而非方便 —— 暴雪自己的页说卷轴
*"will automatically select the highest (allied) Town Hall as a transport destination"*
—— 没有它那趟落回我们自己基地。`PlusItems.portalTo` 被军队管理器调、
而非从腰带阶梯抵达，因为它根本不是对英雄危险的一次读数：
`escape` 档是瞄向英雄自己脚的一次撤退、而这是同一件物品瞄向整支军队需要在的一个地方。

**一次救援可以被 CALLED OFF。** 它以前是一次单向承诺：那波走到架曾在之处、
站到 `attacking` 判定那个点清空或 `HELP_TIMEOUT`（90 秒）跑完、
然后才想起它自己有一局游戏。`helpWave` 现在重问 `allyInDanger`
—— 任何 *我们能看见* 的、在该盟友任一单位或大厅附近的敌对东西 ——
且两个时钟让它是一个决定而非一次抽动：`HELP_GRACE`（20 秒），
因为危险经我们自己眼睛判、而走路的头一段没有东西可看；以及 `HELP_CLEAR`（8 秒），
因为一场架有起落。被叫停时 `dropHelp` 把那波**放回呼叫到来时它正走向的目标**
—— 一个 creep 营地、一个扩张、敌人的基地 —— 而非把它留在地图中间。
一支被拉回家 *defend* 的波是例外：`defendPass` 已给了它新工作、
不许把一个旧的推回它身上。

**每个 computer 在自己的轮次回答。** 一句 "help" 在同一帧抵达每个盟军 Computer+ 玩家，
而它们每个都把 "omw" 打到那一帧上 —— 三条同样的行叠在一起，
读起来像一个键卡住的玩家而非一支队伍。`heard` 现在给每个实际听到它的 computer
带一个 `HELP_ANSWER_STAGGER`（2.5 秒）偏移把呼叫停下、于是它们依次回答 ——
而第二个在第一支军队已在走时决定来不来，那也是决定所取诚实次序。

### 一起打

以明话要求：Computer+ 玩家 *"should also organize hits/attacks together (especially in 2v2)"*。
宣布一个目标并回答 "im coming with you" 早已存在，而它很少产出一次攻击：
加入者只在它自己的波时钟（`waveReady` —— 距上次推的 `waveGap`、军队集结、
英雄过了开局）恰在它听到那行的那一秒开着时才来、且来时从自己基地比宣布者晚一次行军
出发。两个 computer 相隔一分钟走向两个基地。三块（plus/teamchat.ts "hitting
together"，全是我们的）：

* **同一个玩家。** 一个盟友说出的每个具名攻击或集合令被记住（`Brain.allyFoe`），
  且 `TEAM_FOCUS`（120 秒）内我们自己下一波对一个玩家去 **THAT 玩家**的基地
  （`teamFocus` → `baseTarget(b, focus)`）、仅当那一个没有我们可去的东西时才任何人。
  被听到、绝不从另一个 computer 读出 —— 于是一个打 "hit blue" 的人也能操纵它。
* **加入它。** 一次宣布被以一次集合令的杆回答 —— 一支够大算一支的军队
  （`rallyBusy` 的 "small"）和难度的 `firstAttack` 地板 —— 而非以 `waveReady`。
* **一起到。** 听到 "im coming with you" 的宣布者（`readAllyCall` → `"joining"`）
  在其目标前 `ESCORT_STAGE`（1800）停住、等那个盟友的英雄、
  或 `ESCORT_BODIES`（4）个其士兵进入 `ESCORT_NEAR`（1200）——
  至多 `ESCORT_HOLD`（30 秒）、且一旦任何能伤到队伍的东西进入其 `ESCORT_CONTACT`
  （900）就绝不（`awaitEscort`、`escortContact`）。把住坐在 push 看门狗之上、
  并在结束时重新装弹它，于是刻意站着不动不被读作卡住。

### Scouting intelligence：队伍侦察一次

不是聊天、且它住在目击处（`ComputerPlusAi.scoutEnemy` / `teammates`）：
一个 Computer+ 玩家看见的每个敌对单位，**在它被看见时**被写进**每个盟军 Computer+
玩家**的 `EnemyMemory`。没有它队伍上每个 computer 为同一份侦察付账 ——
三个把一个工人走进同一个基地学同一件事、而 scout 死了的那个（它锁 `scoutDone`）
整局对着一个它从没看过的对手玩。

这也不是雾绕过、且是与上面相同的区别：被传递的目击是经某人**自己**的眼睛做出的
（`knows`，而 Computer+ 从不设 `bypassFog`），于是旅行的是一个玩家 *learned* 的事实、
恰如一句打出的 "they're going gryphons" 会是的。每个接收者仍以**自己**的难度判 pooled
目击 —— 自己的 `counterSample`、`counterShare` 和 `counterMemory` ——
于是一个对一个 Normal 盟友所见的作出反应的 Insane 盟友仍像一个 Insane 玩家那样反应。
Easy 既不分享也不接收、因为它完全不 counter、也没有可倒进去的记忆。

一个**人类**队友的侦察经引擎自己的路径而非这条抵达一个 AI 盟友：
一个 melee force 授予 `ALLIANCE_SHARED_VISION`，于是 `AiPlayer.knows` 已透过人类单位
以及它自己的在看。

### 那些数

没有一个是 Warcraft III 的 —— 安装里没有东西描述一个会说话的 computer ——
于是每个都是我们的，那是整个目录的长期规则。`TALK_GAP` 任意两行间 25 秒
（一局带三个 computer 的队伍游戏同时是三个、而消息区很小）、
`HELP_CALL_GAP` 60 秒、`HELP_ANSWER_GAP` 30 秒（其中第二次 "help" 是同一次紧急、
而军队已在走）、`HELP_TIMEOUT` 90 秒、`SWITCH_MARGIN` 1.25、`HELP_CALL_FOES` 2、
`OVERRUN_EDGE` 1.5 与 `OVERRUN_BODIES` 2、`ATTACK_TELL_GAP` 45 秒、
`JOIN_STAGGER` 2.5 秒、`JOIN_TIMEOUT` 75 秒、`TEAM_FOCUS` 120 秒、
`ESCORT_STAGE` 1800、`ESCORT_NEAR` 1200、`ESCORT_HOLD` 30 秒、`ESCORT_WAIT` 120 秒。

这里唯一*是*安装的东西是 `COLOUR_NAMES` —— 十二个词、在十二处、直接出自
`UI\TriggerData.txt` 的 `playercolor` 枚举。旁边的 `RACE_WORDS` 只是四个种族
以一个玩家打它们的方式写出。

## UI，以及 overrides 层

两个新控件、2003 年的 UI 都没有 frame。它们**不是**靠编辑安装加的
—— `UI\FrameDef\` 是玩家的、而 OpenWar3 随包发布零暴雪资产 ——
而是靠 [`src/overrides/`](../../src/overrides/) 里一层我们自己的 FrameDef 文件，
经 `mountFdfScreen` 的 `overrides` 选项在挂载时应用。加第三个之前先读那个目录的 README。

* **Custom Game → Advanced Options → "Computer+ (Improved AI):"** —— 整局一个开关。
  拨它也换每个 computer 行的 NAME 菜单所提供的东西，于是槽读作
  "Computer+ (Easy) / (Normal) / (Insane)"（`ui/playerSlots.ts` 里的 `slotOptionsFor`）。
* **Options → Gameplay → "Use Computer+ as default AI"** —— 那个开关被记住的默认值。
  它抵达由 **Game Port** 和 **Chat Support** 腾出的那一行、两者都由同一个 override 退役：
  没有端口可设（这里一局 LAN 游戏是一个 WebRTC relay）、也没有 Battle.net 聊天网关可选。

LAN 游戏大厅保留经典三个。它没有 Advanced Options 面板、且选择是对局的而非行的。

## 它在哪跑，以及怎么到它

仅 authority 侧、从 `RtsController.tick`、在一个冻结的 LAN 客户端从不进入的分支内
—— 且每个决定作为一道 `Command` 经 `RtsController.execute` 离开，
与一个人类玩家的点击所得的同一道门、同一份所有权/花费/tech/food 判定。

它被安在与经典 AI 完全相同的接缝上：`MeleeStartingAI` → `StartMeleeAI` →
`RtsController.startMeleeAIFor`，后者读座位自己的 `plus` flag 并把它交给两个对象之一。
于是仍是地图决定谁玩、作为什么；一章战役和一张 use-map-settings 地图没有 Computer+、
与它们没有经典 AI 出于同一理由。

```
?dev&map=EchoIsles&ai=plus-easy       # …&ai=plus-normal, &ai=plus-insane
```

……或真实屏幕：Custom Game → 选一张地图 → **Advanced Options** → 勾 **Computer+**。

## 混乱之治

每个种族表都在资料片上量过。在混乱之治（docs/editions.md）上
`ComputerPlusAi.add` 让它经 `tableForEdition`（plus/races.ts），
后者丢掉加载的 tech tree 缺的每个 id（第四英雄、种族商店、Spell Breakers、
Batriders…）并在 RoC 自己的 `Requires` 那么说处把一个单位往上挪一 tier
（Wind Rider → Fortress、Gargoyle → Black Citadel）。
`tools/tests/ai-plus-ladder-test.cjs` 以 `OW3_EDITION=roc` 在 RoC 数据上跑阶梯。
orc 在那里没有 `antiAir` 行：Batrider 不存在、而 Wind Rider 是 tier 3。

### 治疗药水：像卷轴一样买，按一条带喝

一个在一场架里的英雄在其生命低于自己的 `drinkBar` 时喝一瓶 Potion of Healing
（或 Greater Healing、或 `AIhe` 上别的任何东西）。那是 **45–60 %** 内的一个点、
开发者自己的数、从英雄的 id 选出、好让两个英雄不在同一击上喝、且每台机器得同一答案。
Potion of Healing 像 Town Portal 一样也是 **ESSENTIAL**。它从整份 purse 买
（`opening`）且过 `PlusProfile.shopping` 的 habit 上限，而一条上限在它之上拒掉的行
不再结束购物 pass（`shop` 以仅 essential 行重试）。这次改动前，
一个 Echo Isles 上的 Normal orc 存着 1258 金玩了十五分钟、从没买过一瓶。
货架自己的时钟仍是唯一等待：`[phea] stockStart` 是 440 秒、
于是没人能在 7:20 前买一瓶。

## 2026 年 10 月 Insane 复查的笔记

- **Sea Witch。** Frost Arrows 是她每个难度的 FIRST 技能，且其 autocast 只在触及内有一个
  敌对 PLAYER 的单位时 ON、对 creep OFF（`PLAYERS_ONLY_AUTOCAST`，
  `armAutocasts` 每 pass 翻开关）。
- **暗夜精灵 tier 3 永远是熊和 Dryads。** Druid of the Claw 对 Computer+ 是一个 TIER-3
  单位（它的数据说 tier 2；没有 Bear Form 的 druid 是近战线里的一个施法者），
  于是每个 build 把 Archers 和两座 Lores 的 Dryads 把住到 Tree of Eternity、
  然后长进 `lategrove` —— Chimaera build 进 `chimgrove`、它保留自己的 Roost。
  一个有 Bear Form 的 druid LIVES 在里面（`druidPass`）：它只为一个低于 60 % 的自己英雄
  离开它、每英雄 ONE 个 druid（`rejuvTask`）、且只在有两次按的魔法时
  （Bear Form 25 + Rejuvenation 125），然后径直回去。
- **路过时的 Moon Wells。** `wellPass(b, true)` 在军队不是 massing 或 defending 时跑：
  一个低于 50 % 的士兵或一个低于 `RECOVER_TO` 的英雄在 900 内一口井处停下、
  且 1200 内没有敌对东西（`WELL_PASS_*`）。
- **人类 tier 3。** 每个人类 tier-2 build 长进 ONE 支军队 `knightpriests` ——
  开发者的 *"knights + 2-3 flying machines + priests with master training (for inner fire
  on knights and heroes). if too many knights, gryphon riders can be bought as well"*：
  Knights 与 Priests 作 mix、三架 Flying Machines 作 COUNT（`lead`）、
  且 Gryphon Riders 只在六个 Knights 站着后（`waitFor`）。
  它取代了四个把 tier-2 线留作大半的过渡（`rifleknights`、`riflegryphons`、
  `sanctumknights`、`sanctumgryphons`）；`thenAt3Or` 和 `rollTransition`
  为点名不止一个的 build 留下。
- **腰带。** 一个 MELEE HERO（`MELEE_HEROES`，开发者的九个）从不被派去拿 Clarity
  Potion、而带一瓶 Potion of Lesser Invulnerability、一瓶 Potion of Healing 和一卷
  Scroll of Healing 代替（`MELEE_BELT`）；一个暗夜精灵的 Demon Hunter 买 Orb of Venom、
  其 `[oven] Requires=etoe` 是 tier-3 门（`HERO_ORBS`）—— 而 orc 的 Blademaster 和
  Far Seer 买 Orb of Lightning（`[oli2]`，Voodoo Lounge 的、`Requires=ofrt`），
  一个作为 build 的 carry 的 Tauren Chieftain 也买（`CARRY_ORBS`）。
  一个英雄也可以有自己的 GEAR（`HERO_GEAR`）：Blademaster 被派去拿 Gloves of Haste、
  Claws of Attack +6 和 Circlet of Nobility（Goblin Merchant 的、
  以及一个 Marketplace 掷出的无论什么），旁边是每个英雄都想要的 Boots。
  且一张 Town Portal 不被一个出了架、`ESCAPE_CHASE` 内没有敌对东西的英雄读
  —— `losing` 在整个走回家期间保持开着、那正是一个暗夜精灵如何在自己商店买了张卷轴、
  并在那里独自读了它。

### ……以及后续

- **熊在 tier 3 来得晚**，因为关于它们的一切都是串行的：Tree of Eternity 前没有 druid、
  Adept Training（`Redc` rank 1）等一个 druid 在场上、之后 Master Training、
  以及 druid 是 LAST 军队行的一份。现在 rank 1 在 tier 2 买
  （`[Redc] Requires=` 为空；只有 rank 2 点名 `etoe`），
  而 late grove 把 druid 点名为它的 `lead` 单位 —— 在技能解锁正下、
  扩张、第三英雄和塔之上问（plan.ts `leadUnits`）。
- **POWER SPIKE**（`PowerSpike`，仅 Insane，index.ts `spikeHeld`）：
  在它之前，一波去一个已知的敌方 EXPANSION 或 creep、绝不去 main。
  暗夜精灵的是 `Redc` rank 2 和四个 Druids of the Claw；
  人类 Riflemen-and-casters build 的是 tier 2 和 46 food 军队（英雄算在）。
  一旦达成即锁、并在 `SPIKE_LATEST`（18 分钟）放弃。
- **TANK ORDER**（`PlusProfile.tankFirst`，仅 Insane，`tankHold`）：
  召唤物、然后近战士兵、然后英雄、然后远程线。一个 rank 站开
  （`HOLD_BACK_HERO` 450、`HOLD_BACK_RANGED` 650、一道朴素 move）
  直到它前面的一个 rank engaged、且一旦有敌人瞄着它就绝不；每目标至多
  `TANK_HOLD_MAX`（10 秒）。攻城从不被把住。
- **召唤物从不被拉出**一场架（`pullPass`）、也不被送去 Moon Well ——
  挨打击正是它们所为了的。
- **Militia** 不被招进 squad、且一个变回 WORKER（`isPeon`）的 squad 成员被剪掉、
  从 `held` 释放、并 STOPPED，好让 `workIdleWorkers` 把它放回矿或树。
- **孤儿脚手架**（`AiPlayer.resumeOrphans`）：一座正在升、却 `ORPHAN_GRACE` 里没人建的
  建筑得到一个被以 `buildresume` 派去的工人、空闲先于伐木先于金、
  且不在有敌对东西处于其 `ORPHAN_DANGER` 内时。

### ……以及按时钟的 tier 3、作为 spike 的一支军队、和 Brewmaster

报告：一个带 80+ food 的 Insane 暗夜精灵只攻对手的 EXPANSION；
它在买了 Hunter's Hall 大半升级后在 16–17 分钟到 tier 3、
而它的熊本该在 10–12 是首要目标；且一个 Keeper 开局该能雇 Pandaren Brewmaster、
其 Drunken Haze → Breath of Fire 连招必须烧。

- **两份报告是一份。** 暗夜精灵的 spike（`Redc` rank 2 和四个 druid）坐在 Tree of
  Eternity 之后，于是 tier 3 在 16–17 分钟时它在 `SPIKE_LATEST`、然后 18 分钟前没被达成
  —— 而在此之前没有一波曾瞄向 main。扩张倒下后没有东西可 press，
  `objectiveDone` 把军队送回家。
- **一支军队是一个 spike**（`SPIKE_ARMY_FOOD`，60 food 的 squad）：
  一旦达成、不管 build 自己的子句说什么。`SPIKE_LATEST` 现在是 15 分钟。
- **tier-3 行坐在阶梯底部**（`tierUp`），在 tech 建筑、铁匠升级、攻城、扩张和第三英雄之下，
  而阶梯自上而下花一份滚动预算 —— 于是 Tree of Eternity 被用所有那些剩下的买。
  现在一个种族可点名一个 tier-3 时钟（`PlusRaceTable.tier3Clock`、一个 build 自己的盖过它），
  且从那里 `tier3Due` 直接在 tier-2 行之下要那座大厅、好让 loop 暂停并为它存钱。
  暗夜精灵的是 8:30（升级 140 秒）；`PlusProfile.tier3Delay` 把 Normal 晚三分钟。
  不在 REBUILDING 时 —— 一支低于 `TIER3_ARMY` 的军队、或一矿短五个的金矿班组；
  替换那些的行在它之上。Headless 量过（无架经济）、Insane：
  Tree of Eternity 之前 13:07–19:24、之后 11:22–12:27。
- **……而 Insane 上 EVERY 种族冲它**（`PlusProfile.tier3Rush`）。开发者的：
  *"the Computer+ AI (Insane) must ALWAYS try to reach tier 3 as fast as possible"*
  —— 人类的 Knights、Gryphon Riders 和 Inner Fire，orc 的 Berserkers、Bloodlust 和
  Taurens，不死的 Abominations，暗夜精灵的熊。时钟是零：`tier3Due` 在 tier-2 大厅
  站着的那一 pass 要那座大厅（其军队和矿班组门不变）。在它未付期间
  （`tier3Rushing`）核心军队一旦 `TIER3_ARMY` 站着就什么都要不了 —— 把住在它仍漏的
  那个数上、因为每个军队行是预算的一份单位 SHARE —— 铁匠的研究整个等（`upgrades`）、
  且大厅升着时每行只取 rank 1；技能解锁不被把住（军队正是为它们）。
  不死的木头是 GHOULS、而它的 Black Citadel 是其中 230，于是 rush 未付期间森林取
  三分之二（`LUMBER_SHARE_RUSH`）而非三分之一。Headless 量过、Insane、
  第三座大厅立起（前 → 后）：人类 never/12:35 → 9:29–9:31，
  orc never/12:29 → 9:12–10:04（Head Hunter rush 11:10、从它被把住的 Keep），
  不死 never → 10:46–12:09，暗夜精灵 11:22–12:27 → 9:23–9:30。
  `tools/tests/ai-plus-ladder-test.cjs` 把 rush 钉在第二座后 5½ 分钟内的第三座大厅。
- **orc 的 tier 3 是 Taurens、Berserkers 和 Shamans**（`taurens`，每个 orc tier-2 build
  现在都长进它）—— 开发者的标准：*"Taurens along with Berserkers and Shamans using
  Bloodlust on both"*。Berserkers 是 mix 的 Head Hunter 行：`[Robk]` 把每个 `ohun`
  换成 `otbk`、把 `ohun` 从 Barracks 拿掉，而两处 `AiPlayer` 修复让那行跟上它
  —— `setBuildNext` 数一个单位的其它形态（`TownCount` 的折；它把四个 Berserkers
  读作没有 Head Hunters、要了"一个"并被满足，于是一个更多都从没被训练 ——
  Bear Form 的一个 Druid of the Claw 同样），以及 `replacedBy` 训练一个 `rtma`
  升级放上货架、代替它撤下的那个的单位。Bloodlust 是 sim 的 autocast、
  落在正挥击的无论谁上、Tauren 和 Berserker 一样。
- **……而 Head Hunters 是它的头七个、不是全部**（`PlusRaceTable.mass`、
  plan.ts `massCap`）。一个 tier-3 Insane orc 报：*"it goes pretty much straight to
  berserkers, which is OK if some units like shamans or raiders (along with the ensnare
  upgrade) and kodos and/or wind riders were mixed from the spirit lodge/bestiary buildings"*，
  以及 *"after reaching a number of 7 headhunters/berserkers, its fine to mix some other units
  in as well"*。直到 Berserker Upgrade 落地 Taurens 等（`waitFor`），
  于是那一整段 tier-3 mix 是 Head Hunters 和 Shamans、没有别的。
  `taurens` 现在除 Kodo 与 Raider 计数外还带 Raiders（1.2）和 Wind Riders（0.8）作份额，
  且一旦七个 Head Hunters 站着（一个 Berserker 算一个 —— `TOWN_COUNT_EQUIVALENTS`）
  Head Hunter 的权重被把在 mix 的 45 %、对一个单位问的 `capCasters` 算术；
  七个以下什么都不变。且 **Berserker Strength**（`[Robs] Requires=ostr`、在 Barracks）
  —— 此前完全不在任何 Computer+ 清单上 —— 是一条在 tier 2、三个 Grunts 站着后取的解锁行
  （`UpgradeRow.forCount`，开发者的 *"if it has more than 2 grunts"*）。
- **tier 3 所 FOR 的现在在那里买。** Priest Training（`Rhpt`、rank 2 是 Inner Fire
  —— `[Ainf] Requires=Rhpt` ×2、`[Rhpt] Requires1=hcas`）和 Shaman Training
  （`Rost`、rank 2 是 Bloodlust —— `[Ablo] Requires=Rost` ×2、`[Rost] Requires1=ofrt`）
  是技能 UNLOCKS、一旦一个 Priest 或 Shaman 在场上就在阶梯高处被存钱；
  两个 autocast 都是 sim 的、由施法者上膛。orc 两个原本没有 tier-3 子句的 tier-2 开局
  长进 `taurens`，不死的三个长进 `fiendaboms` / `aboms` / `ghoulaboms`
  —— 各保留自己的线、把 Abominations 放在它前面；`frostwyrms` 也拿几个。
- **Pandaren Brewmaster** 是 Keeper 的第二个第二英雄选项
  （`combos`，挨着 Demon Hunter 和 Pit Lord）：Breath of Fire 先且先点满、
  Drunken Haze 在旁、Storm Earth and Fire、然后 Drunken Brawler（`TAVERN_SKILLS`）。
- **点燃**（sim/spells.ts `ANbf`）：一个 breath 够到、身上带 Drunken Haze（`haze`）的
  身体吃一个 `BNbf` 每秒 `DataE` 的燃烧、持续 `Dur` —— `[ANbf]` Ubertip 自己的规则、
  而 handler 从没读过。1.30.4 是 5/10/15、1.31.0 起 7/14/21。
- **连招**（plus/casting.ts `hazeFirst`）：两个按钮都好、且有两次的魔法时，
  一个 Normal 或 Insane Brewmaster **先**扔 haze、朝 breath 够得到的、至少两个尚未浸透的
  一簇；breath 为 flask 等 `HAZE_LAND`，然后沿一条浸透身体计 `SOAKED_WORTH`（2×）的线
  下去。一道后面没有 breath 的 haze 保留它曾是的 Insane 独有 `debuff`。

### ……以及召唤物、Lightning Shield、复活、腰带与远程英雄的 uptime

- **一个召唤物是为了一场会还手的架**（plus/casting.ts `foughtBack`）。Archmage 在他离开
  祭坛的那一刻在自己基地召唤 Water Elemental、站在它旁边直到它超时；
  实时追过，敌方侦察的 Peasant 是他 900 内唯一的身体。`engaged` 是触及内任何敌对身体，
  于是一个工人或一栋建筑是一场 "架"。现在一个召唤物要一个两者都不是的东西。
- **……而一次 creep run 上召唤物先 IN**（`summonAhead`、`tankHold`、Insane 的
  `tankFirst`）。开发者：*"it must first send the wolves to attack and then the rest of the army
  so that the wolves tank most of the damage"* —— Water Elemental、Beastmaster 的宠物和
  Treants 同样。召唤物在走上去的路上、一旦施法者进入队伍将去的营地
  （`CastCtx.creepAim`）`SUMMON_AHEAD`（800）内、且营地尚未 spent 时被按。
  一次 creep run 上 MELEE rank 现在也等在召唤物后面、以及英雄和远程线之后
  （`HOLD_BACK_MELEE`，400）、在同一个 `TANK_HOLD_MAX` 内。对一个玩家士兵不等。
- **一份 Healing Salve 从不倒进一个召唤物**（plus/items.ts `hurtest`）：
  一个召唤物、任何在定时生命上的东西和一个幻象都在自己的时钟上离开。
  Far Seer 的狼是每个营地最伤的身体。
- **一个 ENEMY 的 Lightning Shield 被从军队走开**（plus/index.ts `shieldPass`、
  `PlusProfile.shedShield`，Insane）。`[Alsh]` 伤其携带者周围的每个人、友或敌，
  于是一个由 creep Shaman 或另一个玩家放到我们 Grunt 上的会杀我们自己的线。
  携带者被走到离我们这侧每个人空间最大的可达点、并在拉出通道（`PullBack.shield`）
  上把住直到 buff 没了。盾是谁的决定它、即便施法者死后也问 sim
  （`SimWorld.shieldCaster`）；我们自己 Shaman 的是反过来玩的那个技巧、被放过。
- **一个死英雄是阶梯第一行**（plan.ts `reviveFirst`）、甚至在金矿班组之上。
  开发者：*"it must make it its number 1 (top) priority to revive them via their Altar"*。
  一次低于 7 级的复活比英雄便宜（`rowCost`）、矿工在那行存钱时继续挣、
  而一次连每个矿工也杀掉的 raid 是 `releaseStall` 让阶梯越过的死胡同。
- **orc 的第二英雄出来时买两份 Healing Salves 和一瓶 Lesser Clarity Potion**
  （plus/items.ts `SECOND_KIT`、`secondKitChance`，Insane）。在 `SECOND_KIT_WINDOW`
  （60 秒）内、进它 **OWN** 腰带、只在每行金子在手时。常设腰带规则仍立：
  一个近战英雄从不带 Clarity Potion（`suits`），于是第二位出来的 Chieftain 只买 salves。
- **每件物品给它是为的那个英雄**（`giveToItsHero`），一 look 一次转交、
  在 `SHARE_REACH` 内：
  - 一瓶 Potion of Invulnerability 去 CARRY（build 自己的、否则一个近战英雄）；
  - 一件单属性物品（`attrOf`，从 `AIab` 的 DataA/B/C 读）去一个该主属性的英雄；
  - 对 orc，Claws of Attack 和 Gloves of Haste 去 Blademaster。

  一本 TOME 去 `LOOT_WALK` 内、其属性最近的英雄、越过一个更近的（`tomeFor`）。
  一本提升一切的 tome 是任何人的。
- **远程英雄留在架里**（`backlinePass`）。
  - **Archmage。** 开发者：*"he is standing out of fights quite a lot, not doing anything
    … on some creep camps as well"*。实时追过，六分钟里 Archmage 的 96 道移动命令是
    backline 的：每个 `BACKLINE_GAP` 内的 creep 在一道朴素 MOVE 下把他又走 300，
    那不获取，而把住随后为他拒掉军队的命令。
  - **Far Seer 和 Shadow Hunter。** 然后 *"not having much uptime attacking from afar
    during fights"*：一次玩家架里 Shadow Hunter 的 58 道移动。
  - **现在规则：**
    - 仅对 creep 时，英雄只从一个正朝他挥的 creep 退一步；
    - 一次对触及内某物的 READY射击在任何退步之前发出（stutter-step：
      走步在武器冷却时被取）；
    - 每次退步后面排一次攻击。
- **第二英雄的第一份 salve 被存钱等**（`PlusItems.kitSaving` → plan.ts `kitReserve`，
  挨着卷轴的 reserve）。开发者：*"the second orc hero coming out must buy 1 healing salve
  if it cannot afford two"*。kit 已逐行买、可阶梯每 pass 清空钱包，
  于是一个少于 100 金出来的英雄什么都没带就走开。现在一瓶 salve 的价钱在新英雄一份
  都没带时被从阶梯扣住。kit **按次序**买它的行：一瓶付不起的 salve 停下 pass、
  把住其余购物，于是 80 金不先花在 clarity 上。
- **一次 Siphon Mana 的友方那端站着不动**（plus/index.ts `tetherPass`、
  `Brain.tethered`）。`holdsSiphon` 把 Blood Mage 留在他的 channel 里、
  可链在该行 `Area1`（800）之外时无论**哪端**走都断、而接收者随军队其余被重新命令。
  当我们一个 Blood Mage 把 `AHdr` channel 进我们自己的一个单位时、
  那个单位若在走就被放上 Hold Position、且 `issue` 为它拒掉军队的走。
  它以施法者自己的条件被放开（Blood Mage 健康、军队不撤退）
  且低于其自己生命 `SIPHON_LET_GO_HP`。
- **每个远程英雄、不只这三个。** `backlinePass` 问 `weapon.ranged`
  （每个投射武器和 `instant`、`isRangedWeapon`），于是 Blood Mage、Lich、Keeper、
  Priestess、Dark Ranger、Sea Witch 和 Tavern 的远程英雄都有上面的规则。

<a id="scouting-intelligence-the-team-scouts-once"></a>
<a id="the-harvest-split-is-interleaved-not-gold-then-wood"></a>
<a id="the-tour-is-the-enemy-start-locations"></a>
