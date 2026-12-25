# WarChasers 上的 Computer+

[English](../warchasers-ai.md) | 简体中文

`src/ai/plus/warchasers/` —— 给暴雪合作地牢
`Maps\Scenario\(4)WarChasers.w3m` 的一名队伍成员。
动它任何部分之前先读本文。

## 它为什么存在，以及为什么是**跟随**

一个 scenario 完全不跑 melee 库，
于是没有脚本给电脑入座；
在真实游戏里，这张地图四个英雄座位之一上的一个电脑
就是整局站在选择器地板上的一只 wisp。
`MapViewerScene.startCustom` 按脚本认出这张地图
（`isWarChasersScript` —— `RoboX`、
`Skeletorus`、`Snap_Camera_to_Player`、
`Monster_Spawn_Sweep`，绝不是文件名），
并把大厅里 0、1、5、6 座位的电脑交给
`RtsController.startWarChasersAI`。
座位 11 是地牢的。

这张地图是一条由钥匙、拉杆、解谜圆、
传送门和一段坦克之旅组成的蜿蜒路线。
不把整张地图硬编码就没法教会一个电脑走这条路线，
而一个得等 bot 解完谜的人不是在和队员一起玩。
所以这里的 Computer+ 不打地牢
—— 它打**队伍**：
跟着一个人（**leader**）、在他旁边战斗、照吩咐做事。

常驻的 Computer+ 规则成立（docs/computer-plus.md）：
仅权威侧、每个决定经 `PlusHost.execute`、
**任何难度都不作弊**。
AI 文件里每个数字都是**我们的**；
每个地图事实都在 `map.ts` 里对照
它所来源的触发器、rect 或对象引用。

## 一屏看懂这张地图

- **选择器。** 八个基座各是一个 rect，
  其触发器移除进入的单位并在 `gg_rct_Start2`
  创建一个带 **Ankh** 的英雄。
  其中七个检查 wisp，`RoboX` 什么都不检查，
  且触发器名字与它们创建的东西对不上
  （`Skeletorus` 守着 `gg_rct_DreadKnight`，
  `Demonus` 造的是 Mumm-Rah）
  —— 所以 `PICKS` 键在触发器所创建的英雄上。
  基座排成两列：
  一只 wisp 直冲后排基座会挑到挡路的那个，
  这正是 wisp 先沿过道上去的原因（`PICK_AISLE_X`）。
- **没有 Ankh 死亡就是终局。** `Game_Over`
  为一个既不带 `ankh` 也不带 `IC17`
  （Ankh of Reincarnation Deluxe）而死的英雄触发：
  "Your soul is lost forever"。没有祭坛。
  Big Al's Shop（`nC04`）卖 Ankh。
- **死亡掉物品**（`Make_All_Items_Drop_on_Death`，
  Ankh 除外），且五件小饰品捡起时变成 +200 金币
  （`Convert_*`：`amrc stwp crys tels wswd`）。
- **钥匙**（`kymn`、`kysn`）在一个**携带**它的英雄
  走进门的 rect 时开门。
  它们归 leader 携带；电脑从不捡。
- **坦克之旅。** 进 `gg_rct_Tank_Enter_01`
  给每个玩家一辆 `hC25` 蒸汽坦克（并藏起英雄）；
  进 `gg_rct_Tank_Leave_02` 把英雄交还。
  一个玩家开着它时，坦克就是他的身体（`bodyOf`）。
- **传送门**（`nwgt`）由
  `CreateNeutralPassiveBuildings` 摆放并指向；
  sim 传送走进去的任何东西。
- **Fountains of Health**（`nfoh`）是治疗之处。
- **路障**（`LTba`，五处塞子 33 条记录）
  封住走廊且**没有东西**打开它们
  —— 没有触发器点名任何一个，所以它们是"被破坏"的。
  一个路障是 neutral passive、从不被自动索敌，
  于是一个战斗目标或 leader 被墙隔开的英雄
  （`canReachUnit`，网格的 region）
  改为攻击路上最近的够得到的路障
  （`barricadeToward`）：
  先塞子的近排，近排倒了再远排。
  门归拉杆管，不归这里。

## 怎么玩（`index.ts`）

1. **选人**（`pickPass`）：开局几秒后
   （好让人先选），为队伍挑
   —— 没治疗挑治疗、没坦挑坦、
   没施法挑施法、然后伤害；
   在有别的空着时绝不挑队员在玩的英雄。
   它说出自己拿了什么。
2. **leader**（`leaderBody`）：
   在它有身体时最后说 "follow me" / "i lead"
   的那个座位，
   否则第一个有身体的人；
   没人剩了就另一个队员。
   宣告一次（"right behind you"，
   不止一个人时 "following Optimus Primo"）。
3. **跟随**（`followPass`）：落后一步的 `follow` 指令，
   每个电脑各走自己的一步。
   leader 开车时进坦克 rect、
   重新走路时出 rect，
   并在走不到 leader 时进落在离他最近处的传送门。
4. **战斗**（`fightPass`）：
   跟随时，leader 附近的东西和朝自己来的；
   攻击时，视野内的一切；
   等待时，朝它来的东西。
   先 leader 自己的目标，
   再正在打某个队员的（英雄优先于召唤物），
   再受伤的。
   一座刷怪屋只在 leader 去打它时才打。
   被拴在 leader 身上。
5. **法术与药水**是对战 Computer+ 的：
   `PlusCaster` 和 `PlusItems.beltPass`
   （只有腰带、没有对战购物）
   —— 并把队伍的**治疗**从施法者手里拿走
   （`heal.ts`、`healPass`），
   因为地牢队伍不是军队：
   - 一个**英雄低于 65 %**（`HERO_HEAL_HP`）被治疗，
     最伤的先 —— 早于治疗者自己的 Water Elemental
     或任何人的单位。
     对战施法者从不治疗队伍英雄
     （`CasterView.refuses`）；
     它那条 75 % 阶梯是给单位的。
   - **余蓝**是 `SURPLUS_CASTS` = 手里存着 3 次治疗。
     有它时，两次战斗之间也给英雄补满、
     且治疗者愿为一次走更远（`HEAL_WALK_SURPLUS`）。
     不够时，英雄只在战斗中才被治疗，
     且治疗绝不花在单位或 Holy Light 爆发上
     （`CastCtx.holds`）。
   - **Sleep 等一条满蓝。**
     一个有 Frost Nova 的英雄（Mumm-Rah）
     只在魔法高于 85 % 时按 Sleep
     （`SLEEP_MANA`、`CastCtx.holds`）
     —— 施法者把 hold 排在爆发之上，
     于是没有它每次拉怪都花在 Sleep 上、
     Nova 什么都不剩。
   - **一个开口请求的人**
     （"heal"、"heal me"、"hael"、
     "need heal"、"im low"、"heal optimus"
     —— `readHealRequest`）
     由能最快落地一次治疗的治疗者应答，
     若有人能在 `HEAL_CALL_WINDOW` = 10 s 内做到：
     "healing you" / "heal in 3 sec"，
     且从那时到落地，那次治疗和它的蓝归他，
     高于任何其他法术和任何指令（`healCall`）。
     否则说出原因：
     "my heal is on cooldown"、"no mana for a heal"、
     "my heal cant target you"
     （Holy Light 打在不死族英雄上）。
     提议、感谢和消息不是请求
     （"i heal"、"thanks for the heals"、"im healing"）。
6. **风筝**（`kitePass`）：
   一个放了**召唤物**且身上有近战怪的英雄，
   在一个召唤物贴着那只怪时后退 `KITE_STEP`，
   于是怪转向召唤物
   —— sim 自己对一个目标离开其打击范围的
   自动索敌追击者的规则。
   有时、不是每次：
   每 `KITE_GAP` 一次、最多 `KITE_TIME` 长、
   按该难度的 `kite` 概率。
   开战时召唤者还先让召唤物够到怪（`KITE_OPEN`）。
6b. **召唤物走前面**（`summonPass`）：
   一个没在打的召唤物被 attack-move
   送到队伍**前方** `SUMMON_AHEAD`，
   各在线的一侧
   —— 于是它既不站在队伍正走的走廊里、
   也不被落在上一个房间。
   "前方"是 `forwardOf`：
   前排身体行走时沿它自己的**路线**
   （`SimUnit.path`），
   否则沿它上次走过的方式
   （`trailPass`，在第一堵墙处截断）。
   靠近怪（或被怪打到）或靠近其英雄目标的
   召唤物被打发过去。
   一座刷怪**屋**是唯一把它从战斗中拉出来的仗，
   规则与英雄们已保留的相同：
   attack-move 会索敌建筑，
   而实机里一个 Water Elemental 站在两个房间外
   敲一座屋、队伍却往前走了，
   所以在屋附近这段行走是普通 move。
6c. **打头阵**（`leadAsksPass` / `leadPass`）：
   "go ahead"、"tank"、"take the lead"、
   "lead the way"、"you first"
   把领路交给**一个**电脑。
   是那句话点名的那个，
   否则 STRENGTH 或 AGILITY 英雄先于 INTELLIGENCE，
   再是坦，再是最健康的那个。
   它沿人的路线在他前方走 `LEAD_AHEAD`，
   并以无反应节拍接下他们 `LEAD_PULL` 内的每只怪。
   领路持续 `LEAD_HOLD` = 12 s，
   在它仍在自己走进的那场战斗里时
   拉长到 `LEAD_MAX` = 20 s，
   然后说 "your lead again" 并跟随。
7. **休息**（`restDecision` / `restPass`）：
   低于 `restHp` 时停下
   （绝不为**蓝** —— 缺蓝的施法者跟着队伍继续走），
   在正在挥击的东西够不到处，
   手边有 Fountain of Health 就在那儿，
   并**说**出来 —— "wait i need a bit more health"
   —— leader 继续走远时再说一次。
   一个不等的队伍不被等：
   每个人都越过 `REST_TRAIL` 后它放弃休息去追
   （`rejoining`，在回到 leader 的
   `REJOIN_NEAR` 之内前不再新休息）；
   恢复时说 "right behind you"。
8. **拾取**（`lootPass`）：
   够得到的、对**它**的英雄最有价值的物品
   （`items.ts`），
   腰带满时丢下所带最不值钱的。
   绝不在战斗中、绝不是钥匙、
   绝不是人正走过去拿的、绝不是它刚丢的。
9. **购物**（`shopPass`）：
   在一个走得到的商店、且 leader 在近处：
   没 Ankh 时**先买 Ankh**
   —— 且买不起它时别的什么都不买 ——
   然后是最值得占一个槽的货，
   卖掉（或在不收的商店处丢掉）
   最不值钱的那样腾位置。

## 聊天里的指令（`chat.ts`）

只有队伍里的**人**被服从；
一个电脑自己的话（"wait i need a bit more health"）
是关于它自己的消息、绝不进解析器。
一句点名某个电脑英雄的话（"optimus wait"）
只给那个电脑。

| 指令 | 说法 | 做什么 |
|---|---|---|
| wait | wait、lets wait、hold on、stop、stay、one sec | 原地停住、打朝它来的 |
| back | back、b、go back、fall back、retreat、run、get out | 离开战斗到 leader 一侧，然后等待 |
| go | lets go、go、come on、move、push、dont wait、stop waiting | 重新跟随 |
| follow | follow me、follow、come、come back、on me、i lead | 跟随（"me"/"i lead" 拿下领路） |
| attack | attack、hit、hit them、kill them、get them、charge、fight、help（hlep、hepl） | 打视野内一切 40 s |
| lead | go ahead、tank、take the lead、lead the way、you lead、go first、you first、after you | 一个电脑走前面并接仗，12–20 s |

**拼写错误**按人们真会犯的方式读
（`typoDistance`）：
相邻键或元音换元音算一次失误，
其他字母算两次，
三个字母以内的词必须精确或只交换两个字母。
"wiat"、"folow"、"fallow"、"atack"、
"bakc"、"lets goo" 是指令；
"what"、"shop"、"yellow"、"hot" 不是。
"im back"、"be right back"、"nice hit"
和单独成句的 "-ing" 形式（"im waiting"）是消息，
"thanks for the help"、"i help"
以及地图自己的蒸汽坦克
（"get in the tank"、"the tank"）也是。
关于**说话者**说的领路词
（"i lead"、"ill take the lead"、
"i tank"、"ill go first"）
是一次替他拿下领路的 follow、不是 lead 指令。
一句里最后一条指令赢，
而一次否定把它翻一轮（"dont go" 是 wait）。

**一条指令压过它自己的决定。**
对正在休息的电脑说 "lets go" 会结束休息
—— "ok, but im still low" ——
并在 `OBEY_HOLD` 内不再开始下一次。
唯一不会被命令进去的事，
是在没有 Ankh 剩下去送死
（`NO_ANKH_FLOOR`），
因为这张地图上那就是英雄的终点。
一次 leader 随后走远的 wait 不会被永远保留
（`WAIT_ABANDON`）。

## 难度（`profile.ts`）

| | Easy | Normal | Insane |
|---|---|---|---|
| 每多久看一次 | 1.0 s | 0.5 s | 0.25 s |
| 休息于 / 就绪于 | 22% / 60% | 33% / 80% | 40% / 90% |
| 集火（leader 的目标、打队伍的） | 无 | 有 | 有 |
| 进战第一下 | 1.2 s | 0.5 s | 0.1 s |
| 带召唤物时风筝 | 从不 | 一半时候 | 90% 的时候 |
| 法术 | `PLUS_EASY` | `PLUS_NORMAL` | `PLUS_INSANE` |

## 它所倚靠的引擎事实

- `ShowUnit` 是一个**世界**标志（`SimUnit.hidden`）：
  一个其所有者开着蒸汽坦克的英雄不在场上
  —— 不画、不可选、不可瞄准、不与任何东西碰撞
  —— 直到 `Player_N_Leaves_Tank` 再次显示它。
  `sense` 跳过 hidden 单位；
  无论哪种坦克都是身体。
- 地图的物品价格（`ankh` 3000、
  Deluxe `IC17` 5000）在它的 `war3map.w3u` 里，
  从那里读（`applyMapItemData`）。
  AI 从注册表定价，于是与商店一致。

`tools/tests/ai-plus-warchasers-test.cjs` 钉住解析器
（指令、错拼、非指令、名字、治疗请求）、
物品价格、选择器几何，
以及 —— 在一个经 `WarChasersAi.tick` 的桩世界上
—— 一次治疗给谁、蓝的规则、
一次已许诺的治疗、风筝、
谁领路及多久，以及召唤物去哪。
