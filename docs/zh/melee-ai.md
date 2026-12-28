# 对战 AI

[English](../melee-ai.md) | 简体中文

> 动 [`src/ai/`](../../src/ai/) 里任何东西、
> `MeleeStartingAI` 路径、
> 或一个电脑玩家的行为之前先读本文。议题 #119。
>
> 这是**暴雪的**对战 AI，**从玩家自己的安装里运行**：
> OpenWar3 不带任何 `.ai` 文件的拷贝或翻译。
> OpenWar3 自己的第二个
> —— 由 Advanced Options 里一个复选框入座的 Computer+
> —— 是 [`computer-plus.md`](../computer-plus.md)。
> 两者共用 `aiPlayer.ts`（库与 native）、别无其他；
> 一个座位恰在其中一个里，
> 且 `src/ai/*.ts` 里没有东西 import 自 `src/ai/plus/`。

Warcraft III 的 melee 电脑玩家
不是带难度滑块的 C++。
它们是**随游戏自己数据附带的 JASS 脚本**
—— `Scripts\human.ai`、`orc.ai`、
`elf.ai`、`undead.ai`
—— 跑在一个库
`Scripts\common.ai` 上，
后者站在约 150 个引擎 native 上。
那是三层，
而知道一样东西住在哪一层是让这事可处理的大半。

| 层 | 在 WC3 里 | 这里 |
| --- | --- | --- |
| 策略 —— 建造顺序、升级优先级、采集切分、何时进攻 | `human.ai` / `orc.ai` / `elf.ai` / `undead.ai`（各约 650 行） | 玩家自己的文件，由 [`scriptAi.ts`](../../src/ai/scriptAi.ts) 跑 |
| 库 —— build array、`TownCount`、`OneBuildLoop`、`SingleMeleeAttack`、`PickMeleeHero` | `common.ai`（2582 行） | 玩家自己的文件，也照跑，除了 `OneBuildLoop`，它由 [`aiPlayer.ts`](../../src/ai/aiPlayer.ts) 应答 |
| Native —— `SetProduce`、`HarvestGold`、captain、`GetCreepCamp` | `Game.dll` 里的 C++ | [`aiPlayer.ts`](../../src/ai/aiPlayer.ts)（Computer+ 也建在它上面）+ [`scriptAi.ts`](../../src/ai/scriptAi.ts) 里的 `ScriptSeat`/`ScriptCaptain` |

脚本在安装里、
是顶行一切的真相源。
`pnpm data:extract` 把它们放在
`Warcraft III/ExtractedData/merged/Scripts/`。
它们原样运行，
于是每个安装跑自己那个版本的脚本，怪癖一并带上。

**本仓库里不属于任何种族脚本**，
不论 JASS 还是 TypeScript：像别的每一样资产一样，
它们在运行时从玩家自己的安装读取
（直到 0.4.60 为止它们是在这里重新实现过的）。

### 一个 melee 座位给脚本加了什么

`RtsController.meleeAi` 是它自己的一个 `ScriptAi`（`melee = true`），
与跑地图和章节脚本的那个并排。
一场 melee 对局有几样脚本里没有任何一行做的事，
因为那是引擎做的。全是**我们的**：

- **城镇被防守**（`ScriptSeat.defendTown`，在 `SetDefendPlayer(true)` 上）：
  每个能打的单位被 attack-move 到离某个城镇最近的敌人。
  绝不派 **PEON**（Peasant 有武装、仍不是士兵），
  也绝不派去一个只是歇在城镇旁的野怪营地
  （`AiPlayer.townThreat`、`ignoresRestingCreeps`；
  Computer+ 不被问，它的塔行自己读它）。
  两者都曾错过一次，而在 Twisted Meadows 上，
  一条 Red Drake 的营地就落在基地半径内，
  一个电脑把全班人马派过去、整局一点矿没采。
- **没有单位被给守卫岗位**，Ignore/Recycle Guard Position 到不了这些座位。
- **Entangle** 在每遍建造 pass 末尾施放（`entangleMines`）。
- **`HarvestWood` 问到一个不存在的城镇**时回退到第一个（下面的 RoC elf.ai）。
- **`GetCreepCamp` 在其窗口里什么都没有**时答一个更容易的营地，然后是敌方基地。
- **`GetAllianceTarget`** 答一个结盟的 melee 电脑的目标，绝不答提问者自己的。
- **没有大厅被为升 tier 而空置**（`AiPlayer.holdsHalls`，只属于 Computer+）。

它的命令像一个人的一样被**记录**进 replay，
且回放时它不思考（地图自己的 `.ai` 会再跑），
于是一份 replay 不依赖看它的安装是哪一个。

---

## build array 是整个策略层

一个种族脚本不下指令。
它每遍填一份清单一次，
而清单由一个循环读回。
那是 `build_sequence` → `OneBuildLoop`，
且两半都要紧：

```jass
call SetBuildUnit(  6, PEASANT      )   // "有至少 6 个农民"
call SetBuildUnit(  1, HUMAN_ALTAR  )   // "…和一座 Altar"
call SetBuildUnit(  7, PEASANT      )   // "…然后第 7 个农民"
```

三条规则，全都容易弄错：

1. **`SetBuildUnit(n, X)` 是"有至少 n"、
   不是"再造 n 个"。**
   它比较的计数是 `TownCount`，
   后者含在建中的结构、
   坐在生产队列里的活、
   完工但还没出生的单位，
   以及（我们的补充，
   因为原版在 `SetProduce` 自己内部预留）
   一个工人还在走向的建造指令。
   漏掉其中任何一个，
   AI 每遍重下同一座 Farm、
   把它基地铺满地基。
   `SetBuildNext(n, X)` 是相对形式：
   少于 `n` 时，要一个比已完工多一个。

2. **清单是一架优先级梯子，
   金子沿它往下预留。**
   `OneBuildLoop` 留一个滚动 `total_gold`、
   把它走过的每行完整成本减掉
   —— 不管那行是否真被启动
   —— 并在**第一个它买不起的 unit 行返回**。
   于是你在攒的 Barracks 之下
   没有东西能花 Barracks 的金子。
   一个买不起的 *upgrade* 行被跳过而非中止
   —— `StartUpgrade` 的 `false`
   被其调用方丢弃
   —— 而那个不对称是暴雪的。

3. **`TownCount` 把升级形态折回它们的基础。**
   一座 Castle 满足"有一座 Town Hall"；
   一个 Berserker 满足"有一个 Headhunter"；
   一座 Spirit Tower 满足"有一座 Ziggurat"。
   只一个方向
   —— 见 [`ids.ts`](../../src/ai/ids.ts) 的
   `TOWN_COUNT_EQUIVALENTS`。
   这也正是为什么
   `SetBuildUnit(1, KEEP)` 必须读作
   "升级大厅"而非"建一座 Keep"：
   `setProduce` 先试 tier 路线，
   而一个跳过它的 AI 永不离开 tier 1。

## 一个死掉的英雄是一行 build，
且按**复活**定价

每个种族脚本的
"always rebuild heroes for defense" 分支
按 id 要那个英雄、
恰如它要一个新的
—— `GetUnitCountDone(hero_id)`
对一具尸体读 0
—— 而引擎把那个请求变成一次复活。
`setProduce` 做同样的事（`reviveFallen`）。
那行有两件事从调用点不明显，
弄错任一件产生同一症状：
*AI 从不复活它的英雄。*

1. **一次进行中的复活得**计入**。**
   一个 revive job 在 `unitId` 里
   带英雄自己的 type id，
   但其 `kind` 是 `"revive"`
   —— 于是普查的队列遍历跳过它、
   `count(hero)` 在一座祭坛把它带回来的
   整整一分钟里读 0，
   而梯子每遍再要那个英雄。
   `reviveFallen` 随后拒绝
   （尸体已被占、祭坛队列满）、
   `trainUnits` 也拒绝
   （WC3 给你复活按钮、
    从不以全价给第二份拷贝），
   而那行花掉整个复活
   为一个已在路上的英雄预留金子
   —— 饿死它下面的一切。

2. **它不按一个英雄的成本定价。**
   一次复活按英雄的**等级**定价
   —— `originalCost ×
   (ReviveBaseFactor +
   ReviveLevelFactor × (level−1))`，
   以 `HeroMaxReviveCostGold` 封顶
   （`heroReviveCost`，
   [`gameplayConstants.ts`](../../src/data/gameplayConstants.ts)）。
   对一个 425 金英雄
   那是 1 级 **170**、
   3 级 255、
   7 级 425、
   10 级 552。
   于是 `rowCost` 预留*基础*成本
   在**两个**方向都错，
   且每种方式产生同一症状：

   * *7 级以下它过度预留。*
     一个循环买不起的 unit 行**中止**它，
     于是整架梯子等 425 金
     去买一个花 170 的东西
     —— 而英雄下面每行
     饿死那段等待的整个长度。
   * *在其上它少预留。*
     该行被宣布买得起、
     下面各行花掉差额、
     `revive` 指令因缺真实价格被权威拒绝，
     而 `startUnit` 无论如何报成功
     —— 于是祭坛空立、
     梯子从不察觉。

   诚实定价后，
   `OneBuildLoop` 为一次复活攒钱
   恰如它为别的任何东西攒钱。

两个修复都在共享库
（[`aiPlayer.ts`](../../src/ai/aiPlayer.ts)）里，
于是经典 melee AI 和 Computer+ 一起拿到它们。

## 一个 town 是一座金矿

脚本按下标称呼 towns
—— `HarvestGold(T+1, 5)`、
`GuardSecondary(1, 2, WATCH_TOWER)`、
`MeleeTownHall(0, TOWN_HALL)`。
Town 0 是起始位置；
每个别的 town 是
`GetNextExpansion` 挑过的一座矿、
按它挑它们的顺序。
`TownHasHall` 要一个已完工的 **DEPOT**
而非一座大厅，
因为对两个种族
让一座矿成为你的是矿建筑本身
（一座 Haunted Gold Mine
在 Acolyte 跪处付它们；
一座 Entangled Gold Mine
付它里面的 wisps）。

## 采集切片是累加且**有序**的

```jass
call HarvestGold(T,4)      // 矿上四个…
call HarvestWood(0,1)      // …然后一个伐木工…
call HarvestGold(T,1)      // …然后第五个矿工…
call HarvestWood(0,15)     // …然后其余所有人进森林
```

它们相加，
而顺序就是优先级：
第五个矿工不如第一个伐木工值钱，
脚本用它坐的位置说出这点。
任何已在做对的活的人
在任何人人被挪动之前计入一个切片
—— 计划是一个目标、不是一条指令，
否则每个矿工的趟每秒重置一次。

**"去干那座矿"对每个种族是不同的指令。**
三个走进矿坑（`harvest`）；
暗夜精灵**爬进**一座 Entangled Gold Mine
（一次 `garrison`）；
不死族在一座 Haunted 的环里跪下
（一次 `harvest`，
但只在矿被 haunt 之后）。
AI 镜像 `SimWorld.issueGoldWork`
而非猜测。

## `SetPeonsRepair` —— 每个 melee 电脑都修、<a id="setpeonsrepair--every-melee-computer-repairs-at-every-difficulty"></a>
在每个难度

```jass
call SetPeonsRepair(true)          // common.ai 792, StandardAI 内
```

它坐在 `StandardAI` 的标志块里、
与 `SetGroupsFlee` / `SetHeroesFlee` /
`SetIgnoreInjured` 并排，
且**上面没有难度测试**，
而 `StandardAI` 是四个种族脚本都调的。
于是一个 melee 电脑修它的建筑
不是 Hard 及以上的行为：
两个 AI 都在入座时
设 `AiPlayer.peonsRepair`。
该标志改为在*战役*里分级，
那才是它根本是个标志的唯一理由
—— `CampaignAI` 仅在
`MAP_DIFFICULTY_HARD` 要它
（common.ai 2414），
而个别章节自己把它打开
（`u08x05.ai`、`n07_red.ai`、
`h05x07.ai`，…）。

**那个标志打开的是暴雪的 C++、
且不在安装里任何文件中**，
于是 `AiPlayer.applyRepairs`
和其中每个数都是我们的。
三个决定：

- **什么。**
  我们任何**已完工**
  且低于 `REPAIR_AT`（90 %）生命的。
  一栋仍在起的建筑是被*建*、不是被修
  —— 它本就有一个工人在上，
  而一栋在上升途中受伤的结构
  带伤完工、
  随后像别的任何一样被修好。

- **按什么顺序。大厅永远先**
  —— 先按*它是不是大厅*排序、
  再按*多伤*，
  于是十分之一生命的 Farm
  从不压过五分之四的 Town Hall。
  没有种族清单说是哪栋建筑：
  `UnitBalance` 自己的 `type` 列
  在全部十二座上带 **`TownHall`**
  （`htow`/`hkee`/`hcas`、
  `ogre`/`ostr`/`ofrt`、
  `etol`/`etoa`/`etoe`、
  `unpl`/`unp1`/`unp2`）、
  别处没有。
  与 `siteFor` 本就据以挑一座大厅工地的
  是同一列。

- **用谁。永远两个工人**
  （`REPAIR_MAX`），
  大厅是唯一允许两个的。
  一个被袭的基地**到处**受损，
  于是一份没有上限的逐建筑工人
  会把整个经济走进瓦砾
  —— 且一个已停止挣钱的电脑
    付不起它已下令的修理，
  因为 `tickRepair`
  按每恢复一点生命收金和木、
  并在钱袋空时放弃这活。
  在那两个之内，
  一个**闲置**工人先于伐木工、
  先于**矿工**：
  金子是 build 梯子上别的每行
  所由以购买的东西。

两样它刻意不替自己决定：

- **这个工人能不能修那栋建筑。**
  每条修理行都列 `nonancient`、
  除 Wisp 的 Renew，
  于是只有 Wisp 修 Tree of Life；
  一个 Ghoul 根本不带修理行
  （`ugho` `abilList` = `Acan,Ahrl,Aiun`），
  于是不死族用 Acolyte 修、
  或者根本不修。
  两者都从 `SimWorld.repairRefusal` 落出，
  该 pass 按 (工人, 建筑) 问它、
  且不事后质疑。

- **何时停。**
  sim 自己在满血或钱袋空时结束这活，
  而工人回落到闲置
  —— 下一次采集 pass 把它捡起。
  一个已在修理活上的工人
  在这里从不被重新派活，
  否则行走每遍重启。
  这也正是为什么它从不**启动**
  一份钱袋供不起的：
  一个工人仅当钱袋
  以 sim 自己的 `repairRates`
  覆盖 `REPAIR_FUND_SECS`（3 s）的修补、
  金木两者皆是、
  大厅也算在内时才被雇。
  没有它，
  一个只剩几金的电脑
  在它大厅每遍重雇同一个 Acolyte，
  而它跪一帧又站起来。
  它在两个 AI 的 build pass 里
  都跑在采集切分**之前**，
  于是一个被派去修东西的工人
  在切片被填时已被占
  （`applyHarvest` 跳过一个在修理活上的工人），
  而其余那队人围绕它被重新分配。
  由 [`tools/tests/ai-repair-test.cjs`](../../tools/tests/ai-repair-test.cjs) 钉住。

## 暗夜精灵的金子是一次**施法**、
不是一条建造指令

`egol`（Entangled Gold Mine）是 `Aent` 所*创建*的。
它在任何 build array 里都不出现、
且必不能交给摆放代码，
于是 `AiPlayer.entangleMines`
每遍走玩家自己已扎根的 Trees、
并对 `Rng1` = 500 内一座空闲矿施 Entangle。
那个界正是为什么
`EXPANSION_HALL_RANGE` 是 460：
一棵种得比那更远离矿的 Tree of Life
永不能缠上它。见 [`night-elf.md`](../night-elf.md)。

## Captain

`common.ai` 一次编一个攻击组。
`SetMeleeGroup(id)` 要你拥有某类型的四分之三
（英雄、一个、永远），
`FormGroup` 在家召集它们
直到每行有它的最小值，
而 `SingleMeleeAttack` 按此顺序
挑这波是**为**什么：

1. town 受威胁 → 根本不进攻；
2. `needs_exp` → 杀掉蹲在下一个扩张上的；
3. 拒止敌方扩张
   —— 门控在 `IsTowered`
   和一个 `exp_seen` 耐心计数器上，
   后者对 easy 电脑是 3 遍、
   对 hard 是 0；
4. 有攻城（且是*白天*，
   除非你有空军）→ 敌方主基地；
5. 一个总等级在 `force_level` 开的窗口内的野怪营地；
6. 都不成，一个小营地
   （`GetCreepCamp(0, 9, false)`）。

`CaptainRetreating()` 是真的且承重的：
每个种族脚本的攻击循环卡在它上，
而一个低于其生命 35% 的组
回家、并一直"retreating"
直到它恢复到 70%。

## 引擎侧不做的

这些各自是引擎机器、
而非一行脚本，
且各自在其位置标了：

- **`GetMegaTarget` / `GetEnemyPower`**
  —— 一次以引擎对对手军队强度的
  滚动估计为键的全力进攻。
- **Zeppelins**
  （`PurchaseZeppelin`、`LoadZepWave`）
  —— 买一架 Goblin Zeppelin、
  把一波空运进一个基地。
- **`SetHeroesBuyItems`、`SetHeroesTakeItems`、
  `SetSmartArtillery`**
  —— `StandardAI` 其余的行为开关。
  （`SetPeonsRepair` 不再在其中
  —— 见上。）

- **`MergeUnits` / `ConvertUnits`**
  —— Hippogryph Riders 和
  Obsidian Statues → Destroyers。

## 难度分布

一个槽从两个构建玩家行的界面上
同一个菜单里挑三个电脑之一
（`SLOT_OPTIONS` 在
[`src/ui/playerSlots.ts`](../../src/ui/playerSlots.ts)
—— 自议题 #124 起
也装着 Computer+ 的三个，
而 `slotOptionsFor` 挑一个界面显示哪组三）。
标签是游戏自己的
—— `UI\FrameDef\Glue\GlobalStrings.fdf`
写 `COMPUTER_NEWBIE "Computer (Easy)"`、
`COMPUTER_NORMAL "Computer (Normal)"`、
`COMPUTER_INSANE "Computer (Insane)"`
—— 而经大厅到 `ScriptAi.add` 的值
就是 `MeleeDifficulty()` 自己：
common.ai 的
`MELEE_NEWBIE` 1 /
`MELEE_NORMAL` 2 / `MELEE_INSANE` 3。

**有意思的部分是每个难度实际住在哪、
因为它不是一个地方。**

**Easy 完全在**脚本**里，
且是唯一一个如此的。**
`MeleeDifficulty()` 在五个文件里
被调用 40 次
（common.ai 7、human.ai 7、
orc.ai 10、elf.ai 10、undead.ai 6），
而**其中每一次都测 `MELEE_NEWBIE`**。
它们买到的：

| 一个 easy 电脑放弃什么 | 在哪 |
|---|---|
| `SetGroupsFlee` / `SetHeroesBuyItems` / `SetSmartArtillery` / `SetTargetHeroes` / `SetUnitsFlee`，全是 `not isNewbie` | `StandardAI`，common.ai 781。那些开关本身[未被应答](#引擎侧不做的)，于是这一行是 easy 尚非差别的唯一一处 |
| 1 级以后的每个升级 —— `SetBuildUpgr` 干脆丢行 | common.ai 1024 |
| 它的第二个英雄，直到一座 Keep/Stronghold/Castle/Tomb 立起（暗夜还要四口 Moon Wells）—— 加上暗夜的第三个英雄 | 四个种族文件的 `heroId2`/`heroId3` 行 |
| 它的塔、tier-2/3 生产和额外兵营 —— 40 次里的大半，各是一个围着一 build 行的 `!= MELEE_NEWBIE` | 同样那四个文件 |
| 及时拒止扩张：它得先看见三次（有盟友的 normal 一次；其余立刻行动） | common.ai 2220 |
| 它开局的头四分钟，以及此后每波之间一分钟 | common.ai 的 `Sleep(240)`/`Sleep(60)` |

**Insane 完全在**引擎**里。**
`MELEE_INSANE` 在五个文件里
恰好出现**一次**
—— 声明该常量那行
（common.ai 664）。
没有东西测它。
那就是破绽：
一个 insane 电脑跑与 normal 同样的建造顺序、
同样的攻击梯子。
它得到的一切都在脚本之外，
且有两样
—— 两者都由社区长期记载、
而非由安装里任何文件
（见 [`INSANE_HARVEST_FACTOR`](../../src/ai/ids.ts)
处的引用）：

1. **它被付双倍。**
   一趟它的工人搬回家的货被记两次
   —— `SimWorld.setHarvestBonus`、
   在**存放**处应用。
   不在拾取处：
   矿给出它惯常的十金、
   并按所有人的时间表枯竭。
   一个 insane 电脑为同样的挖掘
   被付双倍、
   它并不挖得更快。
2. **它无视战争迷雾。**
   `AiPlayer.knows` 是那道门，
   而一个 insane 玩家无条件通过它、
   其余每个人此刻都得让那个地点
   在自己视角的眼睛下。
   经它问两个问题：
   *地图从未许诺过大厅的地方
   是不是冒出了一座敌方大厅*
   （`enemyExpansion`）
   和*那座大厅在不在塔下*
   （`isTowered`）。
   **没**被门控的不是疏忽
   —— 敌方**主**基地和野怪营地
   是每个 melee 玩家被交到的地图数据，
   这正是为什么每个电脑从第一分钟就打野、
   且它的波次一直知道往哪走。

**Normal 是两者的缺席**，
这正是为什么它是中间一档、
也是为什么它曾是很久里唯一被入座的。

## 法术 —— 唯一没有脚本可移植的部分

**一个电脑的单位会施法。**
[`casting.ts`](../../src/ai/casting.ts)
是挑选器，
在 2s build pass 和 1s attack pass 旁
自己的半秒时钟上，
而它是 `src/ai/` 里唯一**不是**转写的一线
—— 因为没有东西可转写。
四个种族文件决定一个英雄**学**什么
（`set skill[1] = HOLY_BOLT`，
由 `SetHeroLevels` 花掉），
随后对使用它什么也不说。
施法是引擎的：
[`tinkerworx-repos.md`](../reverse-engineering/tinkerworx-repos.md)
把它记为一个挂在 `CUnit` 上、
与 `attackAbility`/`moveAbility`/
`buildAbility` 并排的
`heroAbility` 对象，
即 `Game.dll` 里的 C++。

所以它由对真实客户端的**观察**重建，
而那份观察有一份系统记录：

> **Boris_Spider,
> "Base Abilities for Custom Spells used by AI Casters"**
> —— <https://www.hiveworkshop.com/threads/base-abilities-for-custom-spells-cast-by-melee-game-ai-units.193280/>
> （已批准教程，
> 最后更新 2014-08-16，
> 十一位具名贡献者）

`CAST_RULES` 的每行引它来自的那句。
**这是比 `src/ai/` 其余部分更弱的来源**
—— 一串仔细的观察、
而非暴雪自己的文件
—— 且代码在每个位置说明，
于是一次后来的更正知道
它在更正什么。

### 那帖确立了什么，
以及为什么文件被塑成这样

1. **AI 施放一个 BASE ABILITY、不是一个法术。**
   那是那帖的全部主题：
   一张自定义地图基于 Carrion Swarm 的
   "Thunderwrath"
   恰在 Carrion Swarm 被施时施放，
   因为引擎只看见 `code`。
   于是 `CAST_RULES` 按 `code` 键控
   —— 与 `SPELL_HANDLERS` 和
   `KNOWN_ABILITIES` 本就用的同一接缝，
   也是一张自定义地图
   免费得到 AI 施法的原因。
2. **一个引擎没有规则的技能从不被施放**
   —— "the AI will never cast spells
   based on Channel-Special"。
   一个到 `classDefault`
   却没什么可推导的 code
   被放着不管、而非猜。
3. **自动施法是同一条代码路径。**
   "Autocast spells have the same
   'event for firing' for their autocast
   and for their AI use
   (which means their autocast doesn't
   have to be enabled for IAs)"
   （post 20）。
   我们本就有那条路径
   —— `SimWorld.tickAutocast`，
   一份有效的、数据驱动的
   "这个单位此刻该不该施法"
   —— 于是 AI **arm** 它拥有的每个自动施法、
   让 sim 跑它们。
   那是 Heal、Inner Fire、Slow、
   Bloodlust、Curse、Faerie Fire、
   Frost Armor、Abolish Magic、
   Ensnare、Web、Raise Dead、
   Get Corpse 和每个箭 orb，
   这里一样都不重述。
   三个被扣住、
   且各自在 `HAND_AUTOCAST`/`NEVER`
   说为什么。
4. **变形技能是唯一的一揽子排除**
   —— "except for transform abilities
   like Destroyer Form/Bear Form/Crow Form"，
   而 post 44 给理由：
   一次 morph 是一个不同的单位类型，
   而 AI "would think he lost a unit"。

### 那些坑，全都是真的

- **一个已在施法的单位被跳过。**
  Blizzard、Starfall、Tranquility
  和 Death and Decay 是 CHANNELLED，
  而一条新指令正是取消一次 channel 的东西
  —— 一个没有这个、
  每秒跑两次的挑选器
  会永远启动 Starfall、
  永不完成它。
- **一个已生效的 buff 不被重施**，
  对施法者
  （Immolation、Divine Shield、
  Avatar、Mana Shield）
  或对别的任何人
  （Shadow Strike，
  那帖的条目把规则直说出来）。
  这是 sim 自己的自动施法学说
  （`autocastWants` → `findBuffFrom`）、
  按该技能自己的 `buffid` 清单匹配。
  **Immolation 是为什么它在施法者身上要紧**：
  `AEim` 是一个 **TOGGLE**，
  于是再按一次把它关掉。
- **Force of Nature 瞄的是**树**。**
  `[AEfn] targs1` 是 **"tree"**、别无其他
  —— 游戏里唯一一个目标不是身体的点技能。
  按区域 nuke 打分让它落在
  碰巧套住最多身体的敌人上，
  那是个只是碰巧有树的地方：
  `SimWorld.fellTrees`
  每砍倒一根树干升起一个 Treant，
  于是 `Area1`（150）内没有树的点
  什么也不召、
  却仍花 `Cost1` 100 和 `Cool1` 20。
  `treeAim`/`treeSpots` 是答案，
  且与 Computer+ 共用
  （`src/ai/plus/casting.ts`），
  因为该技能的形状对两者相同：
  `Rng1` 800 内的一条树线，
  其中离**战斗**最近的那条
  —— Treants 活 `Dur1` 60 秒、
  若在英雄身后的森林里被升起
  就把那 60 秒花在走路。
- **工人是经济的。**
  `isPeon` 和任何采/建/修到一半的
  被放着不管。
- **合法性问 sim。**
  `castUseError`/`castError`
  —— 点击时刻的门
  —— 裁定蓝、冷却、
  升级需求、Targets Allowed、
  法术极性和"到底有没有尸体"。
  挑选器只决定合法目标中的**哪一个**，
  于是它永不可能比按钮更宽松，
  且每次施放仍经
  `RtsController.execute` 离开。

### 两个判断，是论证而非猜的

- **一个 AoE 要多少身体：2**（`CLUSTER`）。
  那帖对它描述的每个区域技能都这么说、
  从不变
  —— "at least 2 to 3 units in a group"、
  "2+ enemies standing in the AoE"、
  "2 or more enemy units close"。
  取**低**端，
  因为同帖报告单体施法会溜过去
  （"I've had breath of fire casted
  when I was fighting 1 unit vs 1 unit"）。
- **一个施法者得多伤才慌：不用多伤。**
  "~Divine Shield - Casts when attacked …
  The health of the unit isn't a factor
  for it's casting"，
  于是触发是*挨打*、
  不是一根血条。
  那帖确实给的唯一一个生命数
  是 Cannibalize 的
  "usually around 50% HP or less"，
  而那是 `NEAR_DEATH`、
  与 Wind Walk 的 "near death" 共用。
  治疗用单独的 `HURT` = 0.75，
  那**是**我们的
  —— 那帖只说 "significant/moderate damage"。

### 刻意不施放的

`NEVER` 各带一条理由列出它们：
变形、Far Sight（"Unused"）
和 Death Pact（"Never"）、
属于 `src/ai/` 别处的经济差事
（Entangle 是 `AiPlayer.entangleMines` 的、
Renew 是工人的活），
以及
—— 标为**我们的**决定、
而非那帖的 ——
那些拿一整个单位换一次施放的技能
（Kaboom!、Unstable Concoction）
和那帖什么都没记的军队后勤法术
（Blink、Mass Teleport、那些法杖）。
**Sentry Ward**（`Aeye`）在开发者的决定里也在此列：
经典 AI 的、地图脚本的或野怪营地的 Witch Doctor
只插 Healing Wards 和 Stasis Traps。
**Absorb Mana**（`Aabs`）出于同一决定：
免费、无冷却、且被推导成一个治疗，
它让一个 Destroyer 一遍遍吸取自己的军队。
Devour Magic 仍会施放。

**Unholy Frenzy**（`Auhf`）落在施法者自己一方、
正挥向敌人的某一个身上，
绝不落在施法者自己、也绝不落在敌人身上（`fighterBuff`）。
它的行没写阵营，于是过去一个 Necromancer
或一个野怪营地的 Darkweaver 给正与它交战的一方加速。
一张地图写明 `enemy` 的拷贝仍照那里瞄。
**Anti-magic Shell**（`Aams`）在其行未指名一方处同理
（`[Aams]`、`[ACam]`；TFT Banshee 的 `[Aam2]` 写 `friend,self`）。
两种 buff 都不落在一个已经穿着它的身体上、
或同一方另一个施法者正准备给它上的身体上（`buffOnItsWay`）。

### 验证它

[`tools/tests/ai-casting-test.cjs`](../../tools/tests/ai-casting-test.cjs)
（`pnpm sim:test`）
在一个真实 `SimWorld` 上驱动挑选器
—— 合法性门必须是真的，
否则测试什么也没测
—— 且每个用例引它核对的那句。
实机，
`?dev&map=EchoIsles&ai=insane`
加一场摆好的战斗
展示 Purge、Healing Ward、
Shock Wave、War Stomp 和
Feral Spirit 在头几秒内发出，
且几秒后每个施法者干涸：
**蓝是给这件事定节奏的**，不是时钟。

## 谁给电脑入座：**地图**做

引擎里没有东西决定
一个槽自己玩。
`MeleeStartingAI`
—— 一张 melee 地图的
*Melee Initialization* 触发器的
第七个动作
—— 走那十二个槽、
留下那些
`PLAYER_SLOT_STATE_PLAYING` **且**
`MAP_CONTROL_COMPUTER` 的，
并经 `PickMeleeAI`
→ `StartMeleeAI(p, "orc.ai")`
把各自种族的脚本交给每一个。
那个 native 是我们的接缝
（[`natives/melee.ts`](../../src/jass/natives/melee.ts)
→ `EngineHooks.startMeleeAI`
→ `RtsController.startMeleeAIFor`），
而**文件名点名种族**
—— `elf.ai`，不是 `nightelf.ai`
—— 因为我们的四个种族文件
就是那四个文件的移植。

大厅仍拥有脚本不可能知道的：
座位从哪开始、什么难度、
从哪个对局种子。
`RtsController.prepareMeleeAI`
在对局搭设期间记录那个、
且不入座任何人；
脚本做入座。

这不是簿记。
它是让 melee AI 成为一条 **melee** 规则
而非引擎规则的东西：
一张把那个动作从 init 触发器里省掉的地图
拿不到电脑对手，
一张自定义（use-map-settings）地图
—— 它不跑 melee 库 —— 也拿不到，
而一个战役章节拿不到、
因为它的脚本从不问。
我们过去在 `beginMatch`
对每张非战役地图启动 AI，
于是一张自定义地图的电脑槽
被交了一份真实游戏
从不会给的 melee 建造顺序。
唯一一处仍无脚本入座电脑的是
`MapViewerScene.startMeleeFallback`，
且只因它整体顶替一张
缺脚本的 melee 地图
（名册、钱袋、英雄上限等等）。

## 一张地图自己的 AI 脚本

`StartMeleeAI(p, name)` 接任何文件名，
而四个种族文件只是
Blizzard.j 的 `PickMeleeAI` 传的名字。
一张地图可点名自己的：
(4)Monolith 把它的四个
"Monolithic Creeps" 玩家
入座在
`war3mapImported\Murloc_AI.ai`、
`…\Spider_AI.ai` 和另六个上，
导入地图、
用 World Editor 的 AI Editor 写的。
那些过去落到该座位的大厅种族
—— 一个 Murloc 玩家跑 `elf.ai`、
什么 Murloc 能建的都不建、
并以未动的起始金结束每局。
现在一个不是四个种族文件之一的名字
（按 **basename** 匹配，
于是 `Scripts\human.ai` 是一个 melee 电脑）
被作为地图自己的**运行**
（[`src/ai/scriptAi.ts`](../../src/ai/scriptAi.ts)），
而一个哪儿都找不到的文件
不入座任何东西、而非一个种族 AI。

每个这样的电脑
得到一个自己的 JASS VM
（真实客户端也把 AI 的全局按玩家留）。
装入安装的 `common.j` + `common.ai`
和脚本
—— 先地图的 import、
随后安装的 `Scripts\`。
三处接缝：

- **线程。**
  `main()` 是
  `StartThread(WorkerAssignment)`、
  `StartThread(AttackAssignment)`、
  `PlayGame()` —— 会 `Sleep` 的循环。
  一个 AI VM（`Interpreter.aiScript`）
  把那两个作为线程 native 拥有：
  `StartThread` 立刻把函数跑到它的
  第一个 `Sleep` 并 **RETURNS** 给调用方，
  `Sleep` 停在游戏时间上。
  一张地图自己的 VM
  从不对这两个名字特殊对待。

- **build 循环。**
  common.ai 的 `OneBuildLoop`
  以 `SetProduce` 收尾
  —— 摆放与训练
  —— 而那次遍历**就是**
  `AiPlayer.runBuildLoop`。
  于是 `OneBuildLoop`
  由一个同名的 native 应答
  （一个 native 在每个调用点
  压过脚本函数），
  它把脚本的 `build_*` 数组
  逐行交过来
  （`AiPlayer.setBuildRow`）、
  并跑那个循环。
  它上面的一切
  —— 编辑器的优先级、
  `SetBuildAll`、`HarvestGold`
  —— 留给脚本的 JASS。
  同一个库应答计数、
  采集切分和目标，
  于是两个 AI 意见一致。

- **captain。**
  `AddAssault`/`CaptainIsFull`/
  `AttackMoveKill`/`CaptainRetreating`…
  在 WC3 里是引擎状态；
  `ScriptCaptain` 就是它，
  在自身生命的 35 % 处拆开、
  70 % 处重组。
  何时编队、打什么、何时放弃
  留给脚本
  （`FormGroup`、`AttackMoveKillA`、
  `LaunchAttack`）。

`CommandAI(p, command, data)`
落到那个电脑的指令栈
（`GetLastCommand` /
`GetLastData` / `PopLastCommand`）。
Monolith 的 "Attack Enemy" 触发器
是它的野怪被告知去追玩家的方式
—— command 1、
一旦一个野怪英雄到达地图的
`aiAttackEnemyHeroLevel`
—— 而到那之前编辑器脚本只打野
（`GetCreepCamp(0, 6, false)`），
于是一个其营地已被玩家清掉的野怪玩家
坐在家防守：
那是脚本、不是卡住。
这暴露并补上的两个引擎缺口：
`GetPlayers()` 未实现
（common.ai 的 `StaggerSleep`
除以它，
于是每个 AI 线程永远睡），
且 `CommandAI` 曾是 no-op。
`tools/tests/ai-script-test.cjs`
无头跑真实的 `Murloc_AI.ai`。

### 一个**没有**脚本的电脑仍会施法

`StartMeleeAI(p, "")` 不入座任何人，
而一张波次图恰这么做：
Test of Balance 用一个空名字
启动它的敌方一侧（Player 20）、
随后仅靠指令驱动它。
没东西按它单位的技能，
于是一个 Satyr Trickster 从不 Purge、
一个 Geomancer 从不 Slow。
这样一个座位是一个 `CasterSeat`
（`src/ai/scriptAi.ts`）：
对它拥有的单位跑 `AiCaster`、
别无其他：不建造、无 captain、无指令。
它不是野怪施法者
（`src/ai/creeps.ts`），
后者只属于中立营地。
引擎自己为无脚本电脑做什么
只由玩家描述
（hiveworkshop 302024）、
未被实测，
于是它系于地图做过那次调用。

### 战役章节

一个**没有脚本给过 AI** 的电脑仍会施法
（`RtsController.seatIdleCasters`）：
在 1.30.4 上它的 Blood Mage
朝靠近的人扔 Storm Bolt、Silence 和 Sleep，
并保持它那些友方自动施法开着，
而 `StartMeleeAI` 从没被调过
（`tools/abilities-lab` D、F、G）。
我们的只是个施法者、别无其他：
它不建造、不训练、不行军，
且一局里后来入座的 AI 会取代它。
客户端从它技能里挑哪些，只读了一部分。

一个章节以同样方式给它的电脑入座：
`StartCampaignAI(Player(1), "o03_blue.ai")`
（RoC/TFT 章节的 30 个）
或，在几个《冰封王座》章节里，
`StartMeleeAI(Player(2), "h02x03.ai")`
（HumanX02）。
两者都到 `startMeleeAIFor`
和同一个 runner；
207 个文件住在安装的 `Scripts\`。
一个战役座位通常是
大厅电脑槽之一
（`campaignConfig` 留着 w3i 的 controllers）；
一个大厅从未武装的
—— 任务后来交给 AI 的
中立或可救援方
—— 从它自己的建筑入座
（`unseatedComputer`），
而一个**人**在玩的座位从不。

每个战役脚本在 common.ai 的
战役库上是同一形状：
`CampaignAI(farm, heroes)`
（难度来自 `GetGameDifficulty()`、
`SetGroupsFlee(false)`、
`CampaignBasics` 线程）、
`CampaignDefenderEx` 行、
随后每波
`InitAssaultGroup` + `CampaignAttackerEx` +
`SuicideOnPlayer(Ex)`，
常挡在地图 `CommandAI` 释放的
`WaitForSignal()` 之后。
所有那些都是脚本的 JASS；
引擎欠它的
由在一个桩世界上无头跑每个文件、
列出它到达的桩或缺失 native 实测：
`FillGuardPosts`/`ReturnGuardPosts`
（204 文件）、
`GetFoodMade`
（204 —— 一个没有地图需要的
common.j native）、
`AddDefenders`（150）、
`IgnoredUnits`（128）、
`SetReplacementCount`（120）、
`SuicidePlayer`（117）、
`SetCaptainHome`（30）、
`SuicideUnit`/`Ex`（26）、
`Cheat`（8）。
只有 `demo.ai`
（没有地图点名它）
仍到达一个未知。
应答它们的是：

- **一个从表达式调用的函数可以 SLEEP。**
  波次循环是
  `if not PrepSuicideOnPlayer(seconds) then`
  和 `exitwhen SuicidePlayer(p, …)`，
  各自睡几分钟。
  一张地图的 VM
  把这样一次调用领养为独立线程、
  交给调用方一个 null
  （`runSync`），
  于是每波在同一瞬间"失败"、
  循环转到它的上限。
  在一个 AI VM 里，
  `Interpreter.evalG`
  把一个到达 SCRIPT 函数的表达式
  作为 generator 求值，
  而线程真的等
  —— JASS VM 自己的行为。
  地图 VM 未被触碰。

- **`total_gold` 由 native
  `OneBuildLoop` 写。**
  JASS 循环第一行设它，
  而 `BuildAttackers`
  （波次自己的训练、
  在 `CampaignBasics` 线程里）
  对着它给自己定价。
  被 native 应答后
  循环从不写它，
  于是一个波次单位都没训；
  它现在写 `runBuildLoop` 留下的
  （`AiPlayer.budgetLeft`）。
  `SetProduce`/`SetUpgrade`
  为别的线程的 `StartUnit` 被应答。

- **两个 captain。**
  `CaptainInCombat(attack_captain)`
  点名它们；
  **DEFENSE** captain
  （`AddDefenders`）
  把 `CampaignDefender` 单位按在家、
  对 town 里一个敌人 attack-move、
  随后走回。
  `SetCaptainHome(
  ATTACK_CAPTAIN | DEFENSE_CAPTAIN, x, y)`
  挪任一个的家；
  `TeleportCaptain`
  把攻击组经地图的
  `setUnitPosition` 送过去。

- **Suicide 波。**
  `SuicidePlayer(p, check_full)`
  把已编好的组
  （满，或 common.ai 迟一分钟
  传 `false` 后带着它有的一切）
  发向 `p` 最近的建筑、
  随后每一个倒下时发下一个、
  从不逃跑
  —— `SuicideOnPlayerWave`
  等 `CaptainIsEmpty()`。
  目标从世界读、
  不是从这个电脑的迷雾：
  一个战役 AI 径直走向玩家基地
  （**我们的**，
  在 `suicidePlayer` 处说明）。
  `SuicideUnit(Ex)`
  一次一个送出某类型的空闲单位、
  并向 build 要更多。

- **Guard posts**（`GuardPosts`）。
  编辑器自己的提示
  （`UI\TriggerStrings.txt`）
  说每个预放置的非英雄、非 peon 单位
  有一个；
  "Ignore"（`RemoveGuardPosition`）
  告诉 AI "neither use nor replace" 它，
  而 Hive（帖 104831、357079）
  补上其余：
  攻击 captain **DRAFTS** 守卫、
  且岗位被回填到
  `SetReplacementCount` 次；
  "Recycle" 把单位交给防守组。
  触发器创建的单位也拿到岗位
  （HumanX03 ignore 一打
  `GetLastCreatedUnit()`）。
  `IgnoredUnits(id)`
  数 ignored 单位**和** defenders
  —— 攻击 captain 不能有的
  —— 因为 `BuildAttackers`
  对一个把它们全数进去的 `TownCount`
  训练 `harass_qty + IgnoredUnits`；
  没有 defenders 在里面，
  h02_red.ai 的 wave 1
  会等它自己防守的 Head Hunter。

- `Cheat("showmap")`、`"dg"`…
  —— 八个脚本仍带着设计者的调试开关，
  且它们被拒绝。

`tools/tests/ai-campaign-script-test.cjs`
跑真实的 `h02_red.ai`
（defenders、guards、Ignore、
两次 suicide 波）
和 `o03_blue.ai`
（被 `WaitForSignal` 按住
直到 `CommandAI`）。
实机，
在 Human02 上 Normal、
没人玩人族一侧时，
Blackrock 的 Grunt 与 Head Hunter 波
从 3:13 起走向 Uther 营地、
并在 28:23 夷平它。
在 Orc03 上
四个 Alliance 基地坐在
`WaitForSignal` 里
直到玩家杀了 Blue 的一个 Footman，
而地图的
`PlayerAggrosBlue`
→ `CommandAI(Player(1), 0, 0)`
把 Blue 第一波
（Footmen、Riflemen、Archmage）
穿图送向 Thrall；
Thrall 独自走进 Blue 基地
被它的守卫和 defenders 杀掉，
而它损失的每个守卫 Footman
被重训
（`SetReplacements(1,1,3)`）。
在 HumanX02
（经 `StartMeleeAI` 入座）上，
那些前哨按
`h02x03.ai`/`h02x05.ai`
的行建起自己的
Haunted Gold Mine 和 Necropolis，
而一旦地图释放 `h02x04.ai`，
它的 Gargoyle 和 Frost Wyrm 波
打到了 Kael 的营地。
一个战役从不拿到 Computer+
（docs/computer-plus.md）。

一个章节可能比它的 AI 启动
更晚把 TOWN 交给一个电脑：
HumanX02 的 P5
从一个远离其 w3i 起始位置的
Acolyte 开始、
并在 3:41 收到那里的一座基地
（`took … from P11`）。
起始位置是对的；
AI 等那个 town、
而非在别处另建一个。

## 它在哪跑，以及为什么它不能作弊

`RtsController.tick` 在
一个冻结 LAN 客户端从不进入的
分支里驱动 `meleeAi`，
于是 AI 每局想一次、
而非每台机器一次，
且它的决定作为普通快照状态到达客户端。
**每个决定都作为一个 `Command`
经 `RtsController.execute` 离开**
—— 与一名人类玩家的点击
所得的同一道门、
同一份所有权/成本/科技/人口裁定。
没有一条路能让一个电脑
买到它买不起的东西、
或造出它没科技到的东西，
因为根本没有第二条路。

两个值得留着的后果：

- AI 从不碰 `SimWorld.random()`。
  那条流是对局身份的一部分；
  一个 AI 从它取数
  会只在主机上推进它。
  它有自己的 Park–Miller 流、
  由对局种子加槽下标播种。
- 一个战役章节**没有** melee AI
  —— 且如今出于游戏自己的理由、
  而非我们的：
  它的脚本从不调 `MeleeStartingAI`
  （见上）。
  它的电脑是任务的：
  它自己的触发器、
  和章节自己的 `.ai` 脚本
  （见上"战役章节"），
  从不是一个种族脚本
  —— 那会让 Illidan 的 Naga
  架起 Moon Wells。

## 测它

`?dev&map=EchoIsles` 让你对一个电脑入座。
Custom Game 界面上
Advanced Options → Visibility →
**Always Visible**
（`src/ui/fdfSkirmish.ts`）
把整张地图打开，
那是不侦察就看着一个基地起来的办法。

## 《混乱之治》

活着的种族文件是**资料片**的。
在《混乱之治》上（docs/editions.md）
一条为**本版本造出**的 id 的 build 行
永不进 build 清单
（`AiPlayer.makeable` →
`TechRegistry.produces`：
它被训练、建造、研究、
升级成、或由什么东西出售？）。
那个问题不是 `TechRegistry.has`，
后者只说该 id 有没有一个科技 **NODE**，
而一个 node 只为带科技字段的行存在
—— 于是 RoC 的 Orc Burrow 和 Moon Well
（什么都不研究）没有。
经 `has` 问，
两个 AI 都丢了自己的供给行、
卡在 10/10 人口、
银行里两千金，
同时排着永不弹出的单位。
`PickMeleeHero` 从三个英雄里抽
—— common.ai 自己的
`VersionCompatible(VERSION_FROZEN_THRONE)`
分支，它问 edition。

一个 **LUMBERJACK** 从不被派往
一个野怪营地正站着的那棵树
（`AiPlayer.safeTree`）。
一个基地的森林会用完、
随后最近的树一格一格向外走，
而计划把整支工人队伍
派去站在其中一个里：
在 Lost Temple 上**两个**版本都看到，
一个兽族的十四个 peon
一路砍到离大厅 4,400 单位、
在那儿被吃掉，
而该座位以 0 人口、
22 金、
且没有工人可替换它们结束对局。

### RoC 自己的脚本

一个《混乱之治》座位
**不是**把上述种族文件
去掉缺失单位来玩：
它玩
`Melee_V0\Scripts\human.ai` /
`orc.ai` / `undead.ai` / `elf.ai`，
RoC 自己的四个，
由版本 overlay（docs/editions.md）在活路径 `Scripts\` 上供出。
它们跑在与资料片相同的 common.ai 上
—— 没有 `Melee_V0\Scripts\common.ai`
—— 于是上面关于 build 循环、
captain 和采集计划的一切都成立，
而不同的是策略：

- **军队是一个 FOOD POOL、
  不是一个单位计数。**
  `FoodPool(food, weak, id1, use1,
  strong, id2, use2)`
  （common.ai 1193）
  一旦被允许就把 `food`
  花在强类型上、
  此前花在弱的上
  —— 一座 Bestiary 立起前 Grunts、
  此后 Raiders，
  Black Citadel 和 Slaughterhouse 前 Ghouls。
  每行要的是**另一**类型的份额
  被拿走后池里剩下的，
  于是池随强类型进来而挪过去。

- **科技门控在 SUPPLY 上。**
  每个 `forces_sequence`
  数它的 Farms / Burrows /
  Moon Wells / Ziggurats
  （加大厅）
  并在第一个它没到的 tier 返回：
  一个人族在九座 Farms 买 Knights、
  十座买 Mortar Teams、
  十一座买 Priests。

- **一波等它的**英雄**和一条前线。**
  每个 `setup_force` 以
  `AwaitMeleeHeroes()` 开头
  （common.ai 2510：
  一旦第二个英雄曾站过，
  波也等它、
  除非想要扩张）
  随后一个计数
  —— 五个 Footmen、
  四个 Grunts/Raiders/Taurens。
  不死族的是它的 ghoul 切分：
  第一波带四个 Ghouls、
  第二波五个、不论站着什么；
  此后超过那五个（200 木以下）
  或它一直砍的三个的一切，
  一旦那个和 Abominations
  （按两个计）到四。
  `AG` 在一波后从不被放回，
  与资料片不同。

- **没有 `force_level`。**
  `min_creeps` 留 common.ai 的 −1，
  于是 `SingleMeleeAttack`
  改由它的第三实参挑营地
  —— `major_ok`
  （两个 Riflemen、
  两个 Head Hunters 或一个 Wind Rider、
  一个 Crypt Fiend、两个 Huntresses）
  —— 它把波送向一个 **MAJOR** 营地
  （等级 10–100）、
  而非一个小营地。
  资料片的四个在那里总传 `false`。

- **波周围没有 easy 电脑的
  `Sleep(240)`/`Sleep(60)`**。

- 文件自己的更小几样：
  human.ai 的 `startup` latch
  （开局在十个 Footmen 人口的
  食物处把持、
  直到五个站起、
  一次）；
  `basic_ranged` 读
  `GetUnitCount(COPTER)`
  而它意指 Riflemen（保留）；
  第二个英雄在 tier-up 之后、
  买得晚；
  暗夜的 "Ancient of Wind" 升级
  门控在 Ancient of LORE（保留）。

一处读过了文件：
elf.ai 最后一行采集是
`HarvestWood(1, 20)`
—— **第二**个 town 的森林
—— 而一个单基地 elf 没有 town 1，
于是照字面读、
头三个之后的每个 wisp 会闲置。
在 town 1 不存在期间、
那个切片被问 town 0。
那个兜底是我们的。
`tools/tests/ai-melee-script-test.cjs`
跑全部八个文件、并钉住这一处和
"什么是一个 melee 座位给脚本加了什么" 的其余部分。
