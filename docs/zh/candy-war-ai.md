# Extreme Candy War 上的 Computer+

[English](../candy-war-ai.md) | 简体中文

`src/ai/plus/extreme-candy-war/` —— 给暴雪自己的万圣节兵线地图
`Maps\FrozenThrone\Scenario\(10)ExtremeCandyWar2004.w3x`
玩的英雄玩家。动它任何部分之前先读本文。

## 它为什么存在

一个 scenario 完全不跑 melee 库，
所以没有脚本会调 `StartMeleeAI`，也没有东西给电脑入座。
在真实游戏里，这张地图上被放进英雄座位的一个电脑
整局都站在英雄选择器里。
Computer+ 能玩它：`MapViewerScene.startCustom`
按脚本认出这张地图
（`isCandyWarScript` —— 四个触发器
`Pick_Heroes` 和 `Crate_Detection_North/Middle/South`，
绝不是文件名），
并把大厅里十个**英雄**座位（0–4 部落、6–10 联盟）上的电脑
交给 `RtsController.startCandyWarAI`。
座位 5 和 11 是地图自己的**军队**电脑，永远不是我们的。

每个电脑英雄座位都拿到 Computer+，
不管 Advanced Options 开关怎么说：
经典 AI 是一套对战建造顺序，在这里没东西可玩。

与对战 Computer+ 相同的常驻规则（docs/computer-plus.md）：
仅权威侧、每个决定都经 `PlusHost.execute`
（点击所经的那道门）离开，
且**任何难度都不作弊**。
AI 自己文件里的每个数字都是**我们的**；
每个地图事实都在 `map.ts` 里对照
它所来源的触发器、rect 或对象引用。

## 一屏看懂这张地图

完整参考在 `map.ts` 的源码注释里；
塑造 AI 的规则：

- **赢就是护送。** 每条路有一只无敌的糖果怪
  （`hmtt` 上、`h001` 中、`h002` 下）。
  它只在**某一方**活着、未隐身的英雄处于它 **600** 范围内时行走
  （`Crate_Detection_*`，每秒一次）—— 朝远离他们的方向。
  兵从不推它。到达对侧尽头会杀死那条路的敌方 Candy Mage；
  三个 mage 都死会移除敌方 Candy Vault 的无敌，
  vault 的死亡即胜利（`Horde_Victory` / `Alliance_Victory`）。
- **治疗**只有购物区的 Fountain of Power
  （`nfnp`，500 内每秒 +2% 生命和魔法），别无其他。
  一个进入你购物区的敌方英雄会被传送出去。
- **死亡**不是祭坛。尸体留在倒下处
  （Neutral Passive、暂停、无敌），
  一个隐形鬼魂出现在墓地。
  计时器（5 + 2×等级）到点后，
  距其尸体 600 内的鬼魂得到 `AEsb`（免费、70% 生命），
  距 Spirit Healer 300 内得到 `ANbr`（全满、花等级×30 XP），
  或 10 级时 `AAns`（400 金币）。
  玩家得把鬼魂走过去并按下它。
- **物品**有由触发器强制的硬性槽位规则
  （1 武器、1 护甲、2 饰品、1 神器，
  外加仅 sapper 可用与禁用 sapper 的清单）。
  一次违规拾取会被销毁并退款
  —— 其中两个触发器退给了错的人
  —— 所以 AI 自己遵守它们（`mayCarry`）。
- **法术**是在无关基础上重建的
  （Fireball 是 Firebolt，Eviscerate 是 Finger of Death），
  所以 AI 把一切都键在地图自己的技能 id 上，
  并用各自的 `SimAbility.code` 施放
  （一条施法指令按 **BASE** 代码匹配
  —— `SimWorld.findAbility`）。

## 怎么玩（`index.ts`）

1. **选英雄**经地图自己的触发器。`Pick_Heroes`
   在 `EVENT_PLAYER_UNIT_SELECTED` 上触发、
   且没有 controller 检查
   —— 一个电脑从没拿到英雄的唯一原因就是它从不选中任何东西。
   于是电脑在 `udg_GameOn` 说过场结束后
   选中一个 costume 两次
   （`RtsController.selectForAi`，
   与本地玩家的一起在 `drainSelectionEvents` 里抬起），
   地图自己创建英雄并给它 Boots of Haste
   和 Scroll of Teleportation。
   它为**队伍**挑（`choosePick`）：
   没治疗就挑治疗、没前排就挑前排，
   若还有别的职业空着就绝不挑己方已有的职业。
2. **对脚本呈现为玩家座位。** 地图凡涉及玩家处
   都按 `MAP_CONTROL_USER` 过滤
   —— `Initialize_Players`（+300 金币、人口上限 10、
   `Incremental_Gold` 读的玩家数）、
   `Multiboard_Create`（排行榜行）
   —— 因为它从没设想过英雄座位上会有电脑。
   所以 `MapViewerScene.runMapScript` 在
   `onBoot`（全局变量存在之后、
   `config()` 与 `applyLobby` 之前）告诉脚本，
   这张地图上一个电脑英雄座位是 USER 座位，
   剩下由地图自己的 init 做：
   起始金币、人口上限、带击杀和死亡的排行榜行。
   引擎什么都没授予。
   用户做的 `ExtremeCandyWarAI.w3x`（Maps\Download）
   改了同样那些条件以接受电脑
   —— 并给它的电脑 550 金币、凭空创建物品；
   研究它是为了看清这张地图上一个电脑的形状，
   没有搬任何东西过来。
3. **分路**（`pickLane`）：己方人最少的那条路，
   计入其他电脑、聊天里人们**声称**的路
   （"im going top"），
   以及一个安静的人的英雄所站之处。
   离开基地时在 allies 频道说出自己的路。
4. **目标**（`laneMove`），按顺序：
   已失去护盾的敌方 vault；
   在它本会杀死的敌方 mage 还活着时本路的怪
   （护送它，站在它后方 600 内，
   收掉扑上来的东西，并在把它走到塔下之前等兵）；
   己方 mage 活着时位于**我方**半场的本路怪
   （守在旁边 —— 两方都在 600 内会冻住它）；
   否则去另一条还有事可做的路，
   或陪着兵去本路的建筑。
5. **交战**（`decide` / `chooseTarget` / `worthFighting`）：
   安全时对射程内英雄白打一下（骚扰），
   读数显示能赢时投入
   （己方对敌方按 √Σ(生命 × 伤害)，
   一座无人可射的塔算在它头上），
   以及一次接近得手的击杀。
   它宣告要上谁
   （"going in on Undead Warlock"，`heroCallName`：
   地图拼写的英雄名、仅此而已
   —— 绝不用给定名、绝不加冠词），
   并加入附近盟友明显正在打或已宣告的目标。
6. **撤退**在 `retreatHp`、一战已翻转、
   或（施法者）没蓝时 —— 去泉水，直到 `returnHp`。
   三个人都在上面且读数糟糕时，它叫队伍退开。
7. **法术**（`spells.ts`）按职业，
   键在地图 id 和地图触发器上
   （Charge 传送过 200，Frost Nova 在 500 内定身，
   Eviscerate 花连击点，Hellfire 烧施法者，
   Mana Burn 拒绝 sapper）。
   每遍一次施法，先过 `castError`。
8. **物品**：合法的职业出装（`BUILDS`），
   然后药水，然后队伍的野怪升级；
   药水、加速、闪烁匕首、回家或去叫支援的盟友处的传送卷轴。
9. **死亡**：不是陷阱时把鬼魂走向尸体，
   否则走向 Spirit Healer。

## 难度（`profile.ts`）

要求原文："reaction times, nuke capabilities/combos etc.
(easy should be easy, normal should be normal
and insane should be very hard/skilled)"。

| | Easy | Normal | Insane |
|---|---|---|---|
| 每多久看一次 | 1.1 s | 0.55 s | 0.2 s |
| 进战后的施法延迟 | 1.5 s | 0.6 s | 0.05 s |
| 误点 | 35% | 12% | 0 |
| 连招（控制 → 爆发、打断） | 无 | 有 | 有 |
| 为击杀留终结技 | 无 | 无 | 有 |
| 读战斗 / 骚扰 / 集火 | 无 | 有 | 有 |
| 补刀 | 无 | 无 | 有 |
| 撤退于 / 返回于 | 18% / 60% | 30% / 85% | 35% / 95% |
| 塔感、物品、职业出装 | 无 | 有 | 有 |

## 聊天（`chat.ts`）

Allies 频道：分路、接战、跟盟友一起上、
后退（为自己 —— 是消息；为队伍 —— 是一次呼叫）、
死亡、击杀、"careful, 3 heroes mid"。
All 频道：若干次击杀后一句带糖果味的轻松话
（开发者要求在这里开玩笑；
议题 #124 的不开玩笑规则是对战电脑的），
以及死时偶尔一句 "wp"。

它**听得见**求援（回答好或不好及原因，
并过来 —— 远时用卷轴）、
一次集结（"attack"、"lets push mid"
—— 会应答，并把那路接过去）、
对点名敌方英雄的接战（静默加入）、
"back!"（近时后退），以及分路声称。
**它自己的话绝不能读起来像呼叫**
—— `tools/tests/ai-plus-candy-test.cjs` 把它们逐句过
`readCandyCall`。
