# Legion TD 上的 Computer+

[English](../legion-td-ai.md) | 简体中文

`src/ai/plus/legion-td/` —— Computer+ 作为 Legion TD 上的 **BUILDER**，
那张四对四的兵线防守图
（对着 **Legion TD 11.5-beta5 Team OZE** 写的，11.x 线里最新的一版）。
每个 builder 有自己的一条线；
两级之间它把 **GOLD** 花在塔上 —— 每一座在关卡开始时变成一名 **FIGHTER**、
关卡结束时被放回去 —— 以及自己的经济上；
把 **LUMBER** 花在 **SENDS** 上 —— 在 Barracks 买的单位加入敌方下一波、
并在余下的对局里给买家一份收入 —— 以及它的 King 上，
后者的生命就是这一方的命。

它关于怎么玩这张图的认知来自社区的指南：
legionladder.com 的新手指南与博客
（每级的兵线价值、"先守住、再经济"、wisp 的节奏、
"send for 3, 5, 7 and save on the levels between"、
干净的一条线打 "+"），以及三份更旧版本的游玩视频，
用来读一方聊天的节奏。
**其中没有一个是地图的数字**：地图什么都没写文档，
于是每个权重都是我们的，除非注释引了指南或一次观察到的对局。

## 入座

- 地图由它的 **w3i 名字**认出（`isLegionTdName`，map.ts）
  —— 在去掉颜色码的名字上跑 `/\blegion\s*td\b/`。
  11.5 的脚本是混淆过的 Lua、不带任何可供寻找的名字，
  于是这是唯一一张 "Computer+ Compatible" 绶带
  （`customMapForPlus`）按名字而非按脚本函数认出的自定义地图；
  名字检查在每地图缓存**之外**，缓存的答案来自脚本。
- Builder 座位是 **0–7**（`LEGION_TD_SEATS`）：West 0–3、East 4–7。
  座位 8–15 是地图自己的 "West/East Legion" 电脑，
  它们拥有每一名 fighter 并挪动它们 —— 一个 Computer+ 在那儿什么都不玩。
  一个 builder 座位以 `MAP_CONTROL_USER` 呈现给**脚本**
  （`runMapScript` 的 `onBoot`），和别的自定义地图一样，
  因为地图只把金子、builder 和排行榜行发给 users。
- 由 `MapViewerScene.startCustom` → `RtsController.startLegionTdAI` 入座，
  在 `thinkAi` 里被 tick，存为 `ai.LegionTdAi`
  （`game/save/classes.ts`，它的对象数据缓存是临时的）。

## 脚本告诉它什么

脚本里什么都读不出来，于是 AI 靠它**打印**什么和 `canMake` 答什么玩，
正如一个人所做的（`RtsController.heardScript`，来自场景的 display-text 钩子）：

| 行 | 读它的是 | 意思 |
|---|---|---|
| `You have 80 seconds until level 1 begins.` | `readPrepLine` | 第一次备战 |
| `You have 42 seconds to prepare for LEVEL 2: 100 Murlocs (170 hp, 10.0-14.0 Normal attack [0.90 as], 3 Unarmored armor …)` | `readPrepLine`、`readLevelLine` | **下一**级，连同它的数字 |
| `LEVEL 1: 100 Crabs (…)` | `readLevelLine` | 一级开始时（1 级唯一的描述） |
| `Units have been distributed` | `isLevelStart` | 塔现在是 fighter 了 |

攻击和护甲的**词**是 World Editor 和地图自己的
（`war3mapSkin.txt` 把 `divine` 叫 "Enchanted"、把 `hero` 叫 "King"），
由 `attackOfWord` / `armorOfWord` 映到伤害表上；
不认识的词是 `null`，绝不猜。

到底是不是备战由 `canMake` 回答：
每座塔都 `Requires` "Round In Progress" 令牌，
它只在两级之间存在，于是一手非空的牌**就是**备战。
random-builder 模式的手是同一个答案
（它那些 `SetPlayerTechMaxAllowed` 的 0 已经在里面了）。

## 一个 builder 的一轮

| | |
|---|---|
| **兵线**（`frameFor`、`slots`） | 从 builder 被放下的位置量一次：可建造的那一列、波往哪走（`dir`）、从猜出的出生点往回 `FRONT_GAP` 的一排 **FRONT**，以及后面几排 `SLOT` 格、由中间向外填。真正的出生排从第一波重新量出（`LaneFrame.spawnY`、`learned`）—— 它在那一列尽头之外 —— 但塔留在第一次备战放下的那一块里。 |
| **放置**（`siteFor`） | 有 `formation` 时，近战 fighter 去前排、远程的去后排；没有时（Easy）取靠前的一个打乱的槽。建造拒绝过的点，本轮不再试。 |
| **塔**（`spendGold`、`pickTower`） | 到指南为这级给的兵线 **VALUE**（`laneValueFor`：700、1050、1450、1800、2200、2700，之后 +450），按难度缩放、并因一次漏怪抬高（`boost`），备战晚了就把剩下的一切都花掉。每次挑的是手里的一座新塔、或站着的一座的升级，看哪个为这些金子给兵线的 **STRENGTH** 加得最多 —— 见下。一条线最多站 `MAX_TOWERS`（48）座；过了只升级。 |
| **经济**（`economy`、`ecoNeed`） | Wisps（`wispPace`）和 Town 的伐木升级（`upgradePace`）到难度为这级定的节奏。"先守住"：兵线的缺口先于经济被付，除非钱袋两者都够 —— 但绝不比节奏落后超过 `ECO_SLACK`（2）个 wisp，因为一条一直漏的线**永远**是缺的，而先守住那时让 Insane 在 3 级、面对 6 的节奏只剩 2 个 wisp：没有木头、没有 send、没有收入。Wisp 不自动采集；`workWisps` 把一个闲置的派去没人占的最近的树。 |
| **Sends**（`spendLumber`、`sendPass`） | 只在这一方的 SEND 级、且只在这一方的号令说出之后，买 King 储备之上那部分木头能买的最贵的，每轮 5 个。一次 send 是 Barracks 的一件货，其 tooltip 写 "+N income"（`incomeOf`）；King 的货按名字认（`isKingWare`）。单队模式里绝不 send —— 那里地图把一次 send 折回它买家身上 —— 那种时候木头给 King，它的升级付同样的收入。 |
| **King**（`buyKing`） | 队友叫它时买它的生命升级，或 King 低于 profile 的 `kingHp` 时 —— 低于 30 % 买那件大货。 |
| **漏怪**（`watch`） | 一只在兵线出生排首次被看见的 creep 属于这条线，随后按它的 id 跟（两条线共用一列、从同一个缺口离开）。当它离开那一列往 King 去时才算 **LEAKED** —— 绕到后排并不算漏，fighter 会转身去追。 |

## 一条线的强度（lane.ts）

11.5 的一波是一**群** —— 一百只 Crabs、一百只 Murlocs、一百只 Scorpions
—— 那决定了一条线值多少。
最初观察到的几局显出它：两座 Steamrollers
（手里最硬的攻城、650 金）死时还剩 61 只 Crabs，
而四只 Wandigoos 加三只 Protons（660 金）把一百只全杀了。
按每名 fighter 单独定价（伤害 × 生命，Computer+ 别处给军队定的价）
买下的是 Steamrollers。

一条线按 **Lanchester 平方律**定价，
即两支同时开打的群体的经典聚合模型：
它的强度是 `(Σ 每秒杀掉的 creeps) × (Σ 有效生命)`
（`laneSums`、`laneStrength`）。
它是超可加的，于是第五具身体比第一具更值钱，
而且它自己会平衡 —— 一条有富余生命的线看重杀伤，
杀得快的线看重生命。
一次挑选值的是它给那个乘积加了什么、按金子算
（`strengthGain`；升级就是那次替换）。

一座新塔按"手里的金子全买它、能买多少座"来定价。
一次只买一座时，空线的第一挑是**最大**的那个
—— 单独一名 fighter 值它的击杀 × 它的生命，
随它尺寸的平方增长 ——
而头几条 Insane 的线开在一座 Steamroller 或 Sea Giant 上、
漏了 40，而四座 Knights 一只没漏。
按"填满"定价时，一个候选的分数是它每金的击杀 × 每金的生命，
正是 Lanchester 自己关于金子买到什么的量。
那也是最便宜的 fighter 砌成一堵墙可能中选的原因：
六十只 10 金的 Hatchlings 放过了六只 Crabs。
失误时（`pickSkill` < 1），从较好的那一半选项里抽，
Easy 则从全部里抽。

- **一次击杀**是击杀所需的命中数、向**上**取整、× 冷却
  —— 一记 140 的打击打一只 100 血的 creep 杀一只，一记 120 的也一样
  —— 过地图自己的伤害表、对着该波的护甲。
- **生命**是生命值过 fighter 的护甲、对着该波那种打击。
- 波是脚本打印的那个（`waveFor`），
  或在 1 级被描述前用 `defaultWave` —— 它的描述随级一起来。

怎么选出来的：从两次观察到的对局取十六条 1 级线，
按各自放过多少 Crabs 排名。乘积对它们的 Spearman 相关是 **0.69**。
先做过一场逐步的战斗模拟
（每具身体周围的空间、前排先于远程线、creeps 七秒内陆续到达），
只做到 **0.06**，被拿掉了。
法术和光环不定价：数据里没有东西说一个对一条线值多少。

## 队伍说话（chat.ts）

一方**一起**做的唯一一件事就是花它的木头，
于是那就是这些话的用途。
一方的几台电脑共用一块板（`Board`），
于是它们从不互相解析；这一方一个**人**的话被读（`readCall`），
只在 allies 频道上：

| 一个人说 | 这一方做 |
|---|---|
| `send for 5`、`s5`、`snd 5`、`send4 5` | 在 5 上 send（"ok"） |
| `send`、`send now` | 这一级 send —— 一波期间则是下一级 |
| `save`、`dont send`、`save for 7` | 把木头留到那时 |
| `up king`、`king hp pls`、`mb` | 买 King 的生命（"upped king"） |
| `eco?` | 每台电脑答自己的 wisps/升级：`10/3` |
| `+?` | 各自答 `+`、`-` 或 `leaked 4` |

一次拒绝在其中的 send **之前**被读
（`dont send` 是一次 save —— plus/teamchat.ts 的教训），
而对一次 send 的**报告**（"i sent wolves"）不是号令。
它自己主动地，这一方 `calls` 的最小 Computer+ 座位
随节奏说 `send for 3` / `save for 5`，
在脚本备战行之后几秒；
任一台电脑可以说自己 send 了什么（`sending 3 wolves`）、
干净的一条线说 `+`、说 `leaked 12`，
以及 `king is low, upgrade king`（一分钟最多一次）。

## 难度（profile.ts）

| | Easy | Normal | Insane |
|---|---|---|---|
| 思考间隔 | 2 s | 1 s | 0.5 s |
| 兵线价值 | 指南的 75 % | 95 % | 100 % |
| 读公告的波 | 不 | 是 | 是 |
| 最优挑选 | 从不（随机） | 60 % | 总是 |
| 升级塔、近战在前 | 不 | 是 | 是 |
| 每级 wisps | 1, 2, 3, 4, 5, 6 | 2, 3, 5, 7, 9, 10 | 2, 4, 6, 9, 10, 10 |
| 先守住 | 不（轮流） | 是 | 是 |
| Sends | 3 级起在 120 木时 | 与一方一起，留 15 % 给 King | 与一方一起，留 20 % |
| 叫 send | 不 | 是 | 是 |

每个难度都答一个人的号令。

## 测它

- `tools/tests/ai-plus-legiontd-test.cjs`（`pnpm sim:test`）：
  名字、脚本的那些行、队友的号令、阶梯和一条线的强度。
- 实机：`?dev&edition=tft&map=Legion_TD_11.5&observe&ai=plus-normal`
  起一局被观战的对局、每个 builder 座位都是 Computer+；
  Sim Speed 作弊（dev drawer → Cheats）让它跑快些。
  脑子在 `mapScene().rts.legionTd`。
