# Test of Balance 上的 Computer+

[English](../test-of-balance-ai.md) | 简体中文

`src/ai/plus/test-of-balance/` —— Computer+ 作为 "Test of Balance"
上的**英雄**，这是一个最多四人的社区英雄生存图：
一个竞技场、中央一根 **Sacred Pillar**、
每天一波从四面朝它走来的怪物，
而两天之间是一个奖励对话框和一家商店。
地图在英雄座位上不入座任何 AI
（它自己的电脑是那些怪物），
于是在真实游戏里那儿的电脑座位
就是柱子旁边一把空椅子。

在 `Test of Balance v1.24-4p.w3x` 和
`…v1.30-4p.w3x` 上研究过。
要求覆盖每个版本、过去的和未来的，
所以整个模块的设计规则是：**读词、不读 id**。

## 入座

- `isBalanceScript`（map.ts）向脚本的 **GLOBALS**
  要五个两份副本都声明的触发器
  —— `endpick`、`afterpick`、
  `Reward_Round`、`Reward_Chosen`、`wavesStart`
  —— 绝不是文件名。
  五个都刻意是标量：
  一个 ARRAY 全局（`udg_reward_dialog_Copy`）
  住在 `Runtime.globalArrays`，
  而 `globals.has` 看不见它，
  这正是第一版谁都没入座的原因。
- `startBalanceAI`（rts.ts）把大厅里每个电脑
  入座到一个英雄座位
  （`isHeroSeat`：在十二个经典座位之下
  —— 怪物是 Player(20) 及以上）。
- 该座位以 `MAP_CONTROL_USER` 呈现给**脚本**
  （`runMapScript` 的 `onBoot`），
  与 Extreme Candy War 和 Azeroth Grand Prix 上一样：
  draft 的结束、发英雄的计时器、
  奖励对话框和当天的难度都问 controller。
  引擎什么都不授予
  —— 选择器、英雄、烤肉和药瓶
  都来自地图自己的 init。
- **每个难度都打得一样**
  （开发者的规则，2026-11-29）：
  大厅的档被忽略，
  每个座位都以 Insane profile 跑施法者和腰带
  （`PLAY_AS`）。

## 它做什么

| | |
|---|---|
| **选人**（`pickPass`） | 用一条普通 `train` 指令从柱子的货架上雇一个英雄 —— 该座位在柱子的 `h000` dummy 是顾客。在**人之后**：它等到队伍里每个人都有英雄，最多 `PICK_PATIENCE`（14 s），因为脚本自己的 30 s 计时器会给每个仍没有英雄的座位发一个。对局里没有人时没有谁要等，它立刻挑。一次一个电脑，各拿一个队伍缺的主属性。 |
| **Build**（`chooseBuild`） | `bruiser` / `striker` / `caster` / `summoner`，从英雄的主属性掷出，并避开另一个电脑已拿的 build —— 四个电脑是四个不同英雄。 |
| **对话框**（`dialogPass`，rewards.ts） | 脚本给该座位显示的任何对话框 —— "Choose Starting Spell"、"Choose a reward"、v1.30 的 "Vote for Difficulty" —— 被读上一会儿，并按按钮上的**词**作答。 |
| **战斗**（`fightPass`） | 先打在打柱子的，再打在打英雄的，再受伤的，再附近的。仍在走进来的怪物留着让它们到；一天里 22 s 视野内什么都没有后，它绕一圈去找掉队的。 |
| **守柱子**（`holdPass`，front.ts 的 `fromSeveralSides`） | 当视野内怪物多到塞不进柱子周围三分之一圈时，没人走出去迎它们：只有进到距它 850（`HOLD_RING`）以内、或在打柱子或本英雄时 1250 以内的才被英雄和其随从一起打。在那里柱子的治疗（800）够得到队伍，且没人看着的那一侧不会独占柱子（开发者，2026-12-14）。从一侧来的一波仍在路上被迎击。9 s 内没什么进到触及范围就放弃 20 s。四个种子上规则开对关：英雄离柱超过 850 的时间 12 % 对 22 %；每局仍输，天数 9、8、11、8 对 8、9、7、9。 |
| **求生**（`survivePass`，front.ts 的 `stanceOf`） | 是 **AGGRO** 决定、不是单看血量（开发者，2026-12-14）。低于 35 % 且**身上有东西**时，英雄撤退（下面的*逃跑*）直到 60 %；一旦每只怪物在 `CALM`（1.2 s）里都盯上了别人 —— 另一个玩家、召唤物、幻象、柱子 —— 它从 25 % 回去，而一只从没被追的怪物根本不让它离开。低于 10 % 它**逃离**它们正在打的那位。最后一个站着的英雄 50 % 退、75 % 回 —— 地图以它结束。远程英雄从近战怪身上退开、轮流射击；近战英雄只在低于 70 % 且怪物旁边有个随从可留给它时才这么做。 |
| **法师靠后站**（front.ts 的 `standsBack`、`mageWalks`） | 一个不是队伍里血最多的 `caster` 或 `summoner`（开发者，2026-12-24）在 55 % 离开、75 % 回来，从不打一场更壮的英雄能开的仗（`behindThem`，最多 5 s），并按自己武器的时钟风筝：射击没准备好时走，准备好且有余地时射，已开始的挥击要打完。被甩不掉的东西抓住时，一秒后它照样射。 |
| **逃跑**（steer.ts 的 `flee`） | 一次飞行，而不是每一刻钟重新猜一次（开发者，2026-12-24："runs back and forth … can get stuck"）。它留住一个目标直到抵达，为掉头付代价，问整条**路**是否通，丢掉一个没走出距离的方位，三次之后就是被堵死、开打。 |
| **路上施法** | 施法者在飞行中也跑。一次正在起手的施法绝不被走掉；不抛任何要走回去才能丢的东西（该座位唯一的命令门拒绝它），也不由一为逃命而离开的英雄开始 channel。 |
| **一个法术给谁**（spells.ts） | 绝不落在生命低于 10 % 的（一个 boss 的十分之一比该法术所耗还多时除外），绝不落在生命不到最强那个的 40 % 的 —— 除非它是一个蓝超过 30 % 的施法者，那几乎值它体型两倍。 |
| **Dispel Magic**（rewards.ts 的 `DISPEL`、casting.ts 的 `freeFriend`） | 每个 build 都想要**一个**。它落在怪物的召唤物上，以及被 Entangling Roots、网或蛛网困住的队友身上，先于其他每个法术。 |
| **它按的物品**（`activePass`，items.ts 的 `activeOf`） | 共用腰带没有卡片管的那些 —— 腰带的猜测是给和另一个**玩家**打的，而这里没有，于是 Vampiric Potion、法杖、护手和图腾都留在了包里。"On Use" 后面的词说明一次按下做什么，`pressNow` 说明何时：攻击加成在它挥击时、法术加成在有蓝可用时、投掷类对着触及内最强的、护甲在两个盯上它时、以命换伤的只在健康时、传送进它们堆里绝不交给法师。 |
| **召唤物与幻象**（`minionPass`、`lead`、front.ts） | 该座位能花的每具身体（`isMinion`：召唤物、幻象、"guardians" 奖励、Key of Balance 的生物 —— 从不含脚本的 dummy，它们都是 locust 或 `Avul`）。视野内没东西：它们**跟随**英雄，各在环上一个位置。一波在视野内但仍在走进来：它们站在英雄前方、朝它。战斗中：它们是前线 —— 先打在英雄身上的，再英雄正在打的。英雄在它们走进时**按住**，直到一只怪物接下其中一个，一次战斗最多 `LEAD_PATIENCE`（4 s），且英雄或柱子正被打时从不。Summons 和 Mirror Image 在战斗还隔着 800 时施放（`CastCtx.fightAim`），否则没谁可派。 |
| **物品**（`itemPass`） | Shimmerglaze Roast 和 Vial of Mana 在条容得下它们给的东西时按下（两者都不被消耗），烤肉在低于 45 % 时立刻。腰带上其余一切是 `PlusItems.beltPass`。 |
| **柱子治疗**（`pillarHealPass`） | 可指挥柱子的座位在触及范围内有英雄低于一半、或两个低于四分之三时按 Replenish。 |
| **商店**（`shopPass`，items.ts） | 柱子低于 60 % 时 "Repair Pillar"；堆叠落后于天数时补一份烤肉充能（`roastGoal`）；对一个花蓝的 build 同理补蓝；然后是最适合 build 的物品，为快攒够的贵货攒钱。 |
| **墙**（`wallPass`） | 离柱超过 2500 时 `Trig_Walls` 每半秒取走一个人的单位 5 % 生命（对脚本而言一个电脑座位就是一个）。没有任何移动越过 2080（`WALL_KEEP`），而一个被追到警告线（2200，`WALL_WARN`）的英雄在做别的事之前先转身。 |
| **终局 boss**（`bossPass`、`hazardPass`） | 结局移除柱子后，`udg_end_boss` 里的 boss 是目标（它的影子自己会死），传送出视野时绕柱子旧位置去找。它的 void trap 被按它们**是什么**来读 —— 一个不可触碰的、带着灼烧的单位（`hazardOf`：`ANpi` 自己的 `Area1`，100）—— 并保持距离：英雄在一个的触及范围里先走出来，没有撤退步落进一个，一次直线穿过一个的攻击绕开它。烤肉盖住每个英雄带着进入结局的 4 %。 |

## 1.57：奖励选择器是 frame

1.57（"Season 1 Legacy"）把起始法术和每个奖励
画成地图自己的 **FRAMES**（`TobRUInit`）而非对话框，
且在 draft 前问 "Vote for Starting Mode"。

- **选择器被作为对话框交给 AI**
  （render/mapViewer.ts 的 `balancePort`、
  map.ts 的 `REWARD_PICKER`）：
  词是 `TobRULabel[p*10+i]`，
  而 AI 的点击是按其座位对该 frame 按钮的一次点击
  （`fireFrameEvent`），
  于是一次回放像听任何人的一样听到它。
  没有它，bot 的起始法术从不被选、
  `udg_ChoosePlayers` 从不达到 0、
  第 1 天从不来。
- **点击必须从点击者的机器发出。**
  `TobRUMouse` 以
  `if GetLocalPlayer() != GetTriggerPlayer() then return`
  开头，并在那个守卫下面发送选择；
  我们那一遍守卫返回了，
  于是没有人的机器发送它
  —— 包括一个 LAN 玩家的点击。
  `Interpreter.restAsOthers`
  把这样一个函数的余下部分
  作为其他每个玩家的机器跑一遍。
- **模式投票总是 Default。**
  `TobQBVoteResolve` 在它数到的半数座位上
  取 Quickstart，
  而它把电脑也数进去，
  于是一次掷硬币会让 bot 替它的人选了模式。

- **一次 Unlearn 拿走它点名的那个技能**（2026-12-24）。
  地图在一个技能日最多发五个 Unlearn 按钮、
  却把槽位只放在**一个**变量里，
  于是它们每一个都拿走了最后发出的那个
  —— 在真实客户端里也一样。
  `src/compat/scriptRepairs.ts` 在脚本被读入时把那个 trigger 修好。

## build 之上的规则（rewards.ts）

1. **绝不拿柱子付账**
   —— "-500 Pillar Health for +80 Strength"
   评分低于一切。
2. **不把英雄交易掉**
   —— "-50% Max HP for…"、"Spend All Gold for…"
   和 "Unlearn"（仅当一个满英雄整个对话框
   都是 Unlearn 才取，且取 build 最不想要的那个技能）。
3. **绝不让波次更难**
   （开发者，2026-12-14）
   —— "+6 Difficulty Level" 无论附带什么都不取，
   投票的 "Hard" 也不取（`raisesDifficulty`）。
   v1.30 给该座位的已用人口加了一次抬升，
   而每个这么做的奖励都在按钮上说明。

4. **重法术的 build 绝不带 Mana Shield**
   （开发者，2026-12-16）
   —— `caster` 和 `summoner` 用蓝打架，
   而护盾在每次打击上花它。
   从不学、不升级、不等冷却、
   满英雄第一个 unlearn 的就是它，
   且从不按：该座位唯一的下令门拒绝这次施放
   （`isManaShield`：`ANms`，
   或地图如此点名的任何技能）。

**技能不是一切**（开发者，2026-12-14）。
每天第一个按钮是一个技能的，
而整天（2、4、8、12、16、20）
除了 Learn 按钮什么都没有，
于是一个压过所有数字的 Learn
会让一个电脑在英雄满之前什么都不拿。
现在学习的价值随它已有的技能下降
（`LEARN_WORTH`），
且一行里每个技能奖励让下一个更不值
（`ABILITY_AGAIN`）。
四局 v1.30 实机上：
116 个有选择的天数里 44 天拿了技能，
而更难的波次在 67 次被提供中 0 次取用。

**地图能提供什么、何时**
（`Trig_Reward_Round_Actions`，v1.30；
每一种都被造出来在运行中的引擎里出现过）。
`udg_reward_trigger_list` 里坐着二十一种
（1–19、21、22；槽 20 空）。
看着像缺的那些是脚本自己的条件：
**Upgrade All Abilities**（22）永远只是**第一个**按钮、
从第 11 天起、已取的少于已过的整周数、
在该周掷出的那天（其第 4、5 或 6 天）
或 1/8 概率
—— 且在英雄少于七个技能时
从不在全 Learn 日（4 的倍数）。
**−20% Mob Difficulty** 需要难度等级至少
天数 + 15、直到第 42 天；
**Spend All Gold** 需要第 15 天和
1000 + 25 × 天数的金币；
**−50% Max HP** 那些交易需要第 11 天。
**v1.24 更简单**：十九种、无第 11 天门，
且 Upgrade All Abilities 是
Upgrade Ability 按钮自己那次掷骰的
另一半（`Trig_Upgrade_Ability`，
`GetRandomInt(1, 2)`）
—— 于是它可以是任何非全 Learn 日的**第一个**按钮
（第 2 天及 4 的倍数，
七技能以下总是、此后 1/2，
而第 22 天起只留第一个按钮给 Learn）。

rewards.ts 和 items.ts 里每个权重都是**我们的**；
地图说一个奖励做什么，从不说哪个好。

## 坑

- **一个被卖出的单位属于它的买家**，
  不管商店归谁。
  柱子是 Player(0) 的建筑，
  而 `SimWorld.completeTrain` 只在
  Neutral Passive 商店处把雇佣给买家
  —— 于是一局四座位里四个英雄全生为 Red 的。
  单人里不可见，
  那里那一个人**就是**柱子的所有者。
  在引擎里修好、不在这里绕。
- **一天的怪物是 `ChooseRandomCreep(level)`**，
  而预算是队伍的**已用人口**
  （`Trig_wave_units_spawn`：
  对有英雄的座位求和，
  等级 `GetRandomInt(1, budget mod 11)`），
  于是第 4 天可能抽到 8 级。
  让波次公平的是 native 的 **POOL**
  （`UnitRegistry.chooseRandomCreep`）：
  race `creeps` **且**地图的 tileset
  （Northrend，`N`）或 `*`。
  race 正是作者用来引导的东西：
  每个本该进波的原生单位都被编辑成 `creeps`
  （Footman、Knight、普通 Mortar Team…），
  而脚本化的怪物保留 hostile palette 标志、
  是 `undead`
  —— `h01M`，一只有 1100 伤害的 2 级 Mortar Team，
  在第 1 天走了进来，而 pool 忽略了它。
  Infernal（一个 demon，v1.30 把它放到每个 tileset 上）
  同样被排除在外。
- **单人对话框暂停游戏**，
  于是一个人的奖励对话框立着时电脑不思考；
  它们在那人之后一会儿才答。
- **谁可以按柱子的治疗**由地图说了算
  （v1.24：只有 Player(0)）。
  每个座位都问、而 `execute` 拒绝；
  被拒的座位一分钟后再问、
  而非每秒四次。
- 迷雾里看不见的东西它不瞄准。
  某一天**在打**不是秘密
  —— 脚本向所有人宣告 ——
  但怪物在哪只有被看见的部分。
- **v1.30 能玩。** 它由 3.0 编辑器保存、
  需要先教会引擎它的文件格式才加载得了
  （docs/map-compatibility.md "A 3.0 editor's map"）；
  它跑在同一个模块上，
  其中任何地方都没有版本检查。

## 墙与结局（map.ts）

- **墙是被强制的、不是画出来的。**
  `Trig_Walls` 每半秒问每个
  `MAP_CONTROL_USER` 座位所拥有的每个单位：
  离柱 2500 时每 tick 失去 5 % 生命、
  在二十分之一处被直接杀死；
  2200 时队伍被警告。
  v1.24 画出那条线
  （100 个 `BarkSkinTarget` 特效，
  在 2500 处每 3.6° 一个）；
  v1.30 的 `Trig_start_Actions`
  在 `udg_PP`、柱子自己的位置造同样一百个，
  于是那个版本里根本没有东西标出它
  —— AI 待在**警告**线内、绝不碰致死线。
  两份副本都为结局关掉墙，
  而那也正是柱子被移除的时候，
  于是"柱子立着"就是整个条件。
- **结局。** 最后一天后
  `Ending_start` 把每个英雄设到 4 %
  并问 "Give up your SOUL?"；
  AI 答 NO（rewards.ts），那就是这一战。
  `Ending_pillar_channel` 移除柱子、
  在它位置立一个 void tear、
  并在那里造出 end boss（`h01T`）。
  boss 所有者的任何东西落在一个人单位上的
  每一击都是其**最大**生命的 20 %
  （`end_boss_deals_dammage`），
  所以这里没有东西故意对拼；
  被打到 10 或以上，
  boss 八秒后传送到地图中心 3000 内、
  并用十个 void trap 围住新位置
  （`end_boss_takes_dmg`），
  而它自己的计时器在英雄们周围撒更多。
  一个 void trap（`h01U`：
  `Aloc`、`Avul`、`A0PH` = Permanent Immolation，
  area 100）被它对一个英雄的第一次 tick 消耗
  （`void_trap_effect`）
  —— 所以它被躲开、从不被打。
- 地图只为这一战向 Player(0) 揭开
  （`CreateFogModifierRectBJ`），
  于是另一个座位的电脑靠**找**来发现传送过的 boss、
  而非被告知。

`tools/tests/ai-plus-balance-test.cjs` 钉住检测、
两个版本措辞下的奖励规则与物品读取、
姿态、谁领头、法师的风筝、逃跑、
一个法术给谁以及何时按下一件物品。
实机：`?dev&map=Test of Balance v1.24&ai=normal&observe`
入座四个电脑。

## 柱子的命令卡

柱子是一家带**自身技能**的商店
—— Essence of Blight
（`A0PD`，一个 Replenish：
`[Arpl] Buttonpos=0,2`）
—— 而脚本在它上面存了一本
`Buttonpos` 同样是 0,2 的 Tome。
真实客户端把技能留在角上、
把 tome 放在它旁边（开发者的截图）；
我们做反了，因为货物先入座了。
同一张截图定下通用规则
—— 两个想占同一格的按钮，
**先在那儿的那个**留住它：
一瓶没有自己格子的 Vampiric Potion
在一颗之后进货、要求 0,0 的 Acorn 面前
仍留在 0,0。
`src/data/shopSlots.ts`、`tools/tests/shop-slots-test.cjs`。

## 说话（chat.ts）

开发者的要求：说一点、
告诉玩家点**有用**的、简短、并回应他们。
在 allies 频道每个座位说自己玩什么（一次）、
"low hp, backing off"、"im down"；
**一个**座位替全体在柱子掉到 50 % 和 30 % 时
（每天各一次）以及 boss 起来时警告。
它从不说自己**学了**什么或拿了哪个奖励
—— 地图本来就打印两者
（开发者，2026-12-16）。
它只回答**人**（从不回自己的座位
—— 它自己的话可能被解析成请求）：
打招呼、感谢或称赞（一个座位、轮流）、
"status" 和 "what build"（每个座位），
以及 "help"/"defend the pillar"
—— 它也**照做**，守柱子 20 s。
一句点名某电脑英雄的话只给那一个。
每个词和数字都是我们的。

一个 **CASTER** 最堆 Acorn
（`manaGoal`：两个、此后每隔一天多一个、到十二）
并持续买法术伤害堆叠
—— 1.57 的 Shadow Orb Fragment，
每充能 +5 % 法术伤害，
按它的词读出（`isSpellStack`）
—— 直到 `spellStackGoal`；
summoner 每种要几个，
而一个英雄绝不卖掉 fragment 堆叠来腾位置。

一个 **ITEM 奖励需要空间**
（开发者，2026-12-16；
index.ts 的 `rewardRoom`）。
`Trig_Cheap_Item` 把充能加到
英雄已带着的一份拷贝上，
否则在柱子旁地上造出物品。
所以它在能堆叠、有空槽、
或所带某件对 build 更不值且柱子肯收时才取
—— 那个槽随后在拾取前**在柱子处卖掉**
（`claimSell`、`lootPass`）。
三者都没有时它评分低于除陷阱外的每个奖励
（`NO_ROOM`）。

一件通过英雄的**召唤物**起作用的物品
—— Battle Standard、Dog Food、Horn of Doom、
Blue Flag、Warsong Battle Drums…
（`summonSupport`，从 tooltip 读出）
—— 只被 **SUMMONER** build 买
（开发者，2026-12-16）：
任何其他 build 给它的口味是 0，
于是它从不被买、且是第一个被卖的。
一件自己召唤东西、
或伤害敌方召唤物的物品不算这一类。
