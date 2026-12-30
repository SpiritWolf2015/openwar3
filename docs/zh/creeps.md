# 野怪 —— 一个 Neutral Hostile 营地如何表现

[English](../creeps.md) | 简体中文

动 [`src/sim/world.ts`](../../src/sim/world.ts)
里的 `tickCreep` / `threatTier` /
`creepScore` / `bestCreepTarget`、
[`src/ai/creeps.ts`](../../src/ai/creeps.ts)
里的野怪施法者，
或 `RtsController.trySeed` 里的野怪种下之前，
先读本文。
这里几乎没什么是调参值：
一个营地的行为是玩家测了二十年的
 handful 条**规则**，
且每条都引在承载它的代码旁。
检查是 `tools/tests/sim-creep-sleep-test.cjs`、
`tools/tests/sim-creep-spells-test.cjs`、
`tools/tests/sim-creep-behaviour-test.cjs`
和 `tools/tests/sim-creep-lab-test.cjs`
（`pnpm sim:test`），
后三者由安装自己的单位与技能行构建。

## 来源

**[Creep Lab](../../tools/creep-lab/README.md)** ——
我们自己的地图，在原版 1.30.4 客户端上玩：
melee 地图的 138 个营地和每一种野怪技能，
都记录并计数。
它与下面哪份指南冲突时，以实验室为准：
它是真实客户端，而指南只是玩家注意到的东西。

先游戏自己的数字
（`Units\MiscGame.txt` 的
`GuardDistance` 600 /
`MaxGuardDistance` 1000 /
`GuardReturnTime` 5 /
`CreepCallForHelp` 600；
`Units\MiscData.txt` 的
`BuildingPlacementNotifyRadius` 600、
`NeutralUseNotifyRadius` 900、
`CreepCampPathingCellDistance` 26；
`UnitData.slk` 的 `canSleep`；
`UnitAbilities.slk` 的
`abilList`/`auto`）。
对没有文件陈述的：

- **warcraft3.info, "Interacting With Creeps"（article 176, rechram）**
  —— 仇恨/威胁规则
  和五个"被触发"的野怪技能
  （Lightning Shield、Purge、
  Envenomed Weapons、Ensnare、
  Hurl Boulder）。
  JS 渲染；带浏览器 `User-Agent` 取文章 HTML。
- **warcraft-gym, "A summary on creep mechanics and how to abuse them"**
  （barren，2021）
  —— 改目标技巧、7 级目标选择、
  Frost Armor、Shockwave/Slam 计数、拉怪。
- **Wowpedia, "Creep"**
  —— 经典 battle.net 野怪基础文本
  加 1.03/1.10 补丁说明
  （6 级+ 抗性、7 级+ 智能、
  "creeps that are not in combat now ignore flying units"）、
  "500 or 200" 索敌注记和塔撤退行。
- **Ark 的 "AoW creeping" 视频** —— Concealed Hill（RJqyO69cm_c）、Last Refuge（mn1Lfdy4HQY）、
  Terenas Stand（KaJV2OnvsJ8）、Amazonia（iC2shWUy4Eg）、Echo Isles（GSyVOphFdMY）以及
  Ancient of War 专集（Ncnkl6u4e7U），外加一段慢放的 Echo Isles 录像（KaPPmaWIpgs）。
  他所说的、以及屏幕上营地逐帧所做的："用 Ancient of War 打野"一节。
- **Hive 15660 ("Creep Camp")**
  —— 编辑器的 "Camp (200)" 设置；
  Hive 193280（Boris_Spider）
  给施法者何时按按钮，
  与 melee AI 共用（docs/melee-ai.md）。

## 规则，以及各住在哪

| 规则 | 来源 | 代码 |
|---|---|---|
| 一个 **Camp** 野怪在 **200** 被惊动、一个 Normal 的在其武器的 `acquire`（几乎全是 500）。.doo 存 −1/−2/N；200 是编辑器的标签、从不在地图里。Camp 野怪也对建造充耳不闻。 | Wowpedia "500 or 200"；Hive 15660 | `CREEP_CAMP_ACQUIRE_RANGE`、`trySeed` |
| 一旦**在打**，一个野怪看的是自己武器的索敌距离、而非拉它时的 200。 | （推断：500 处的 Riflemen 像任何人一样被 fight） | `creepFightRange` |
| **威胁阶梯**（7 级以下）：**召唤物**优先、然后穿**野怪的 Slow** 的身体、然后正在**打这个营地**的（Ancient of War 也算）、然后武装单位、无武装、建筑、最后工人/守卫、**被网住的近战**单位和任何**仇恨被丢掉**的——而在所有这些之下、每个野怪等级里是一个处于 **Sleep** 下的单位（`CREEP_SLEEPER_TIER`）。一档内取最近。 | 176；warcraft-gym；Grubby；维护者（Sleep） | `threatTier`、`attackingCreeps`、`creepScore` |
| **丢仇恨技巧**：一个被下令攻击**自己一方**的单位不是威胁，且在指令被取消后**仍**不是威胁——只有一次刻意下回敌人身上的攻击指令才结束它。且一个在战斗中的营地只会在阶梯上**往上升**：它不重新决定，于是被丢掉的单位不被重新捡起。 | 176；warcraft-gym；Grubby 的视频 | `SimUnit.aggroDropped`、`issueAttack`、`threatTier`、`tickCreep` 里的重选 |
| **一个营地 FOCUS 着谁就留着谁**（7 级以下）：一个仍在营地内（野怪 **POST** 的 `creepFightRange`）的武装目标，不会为一个走进来开始打营地的单位被丢下——只为一个召唤物或一个营地已 **SLOW** 过的身体，或当目标掉下威胁档（那个技巧、一次网、一次缴械）或离开营地。被一个野怪能转身的三处都问：重选、还击（`provoke`）、和 `tickAttack` 里的"敌人就在这儿"切换。 | 维护者，议题 #171 | `creepHoldsFocus`、`inCreepCamp` |
| **7 级+**：召唤物 > 英雄 > **最低血量**，在武器触及内者中取；其余用阶梯。改目标技巧对它们无效。 | warcraft-gym；Wowpedia；176 | `creepScore`、`CREEP_SMART_LEVEL` |
| **6 级+** 取一个法术的 HERO 时长（"Hero magic resistance"）。 | 补丁 1.03 | spells.ts 的 `dur()` |
| 一个休息中的营地**忽略一次普通 move 下的飞行单位**；停在头顶上、或 attack-move 的，是合法猎物。 | 补丁 1.10；Wowpedia | `bestCreepTarget(idle)` |
| 一个**下毒者**（Envenomed Weapons / Slow Poison / Poison Sting）在每个受害者染上它的毒之后、在阶梯之前转向最近的未中毒身体——在其战斗范围内**一切**和无论站在哪正在打它营地的一切（对任一营地伙伴的攻击、或营地伙伴的目标）中取，仅以距其岗位 `MaxGuardDistance` 为界。一个它已下过毒的身体的还火不把它拉回去。 | Wowpedia；176（"all your units"）；维护者 | `unpoisonedTarget`、`fightsCamp`、tickCreep、`provoke` |
| **一株站起来了的 Ancient**（拔根完成、过渡结束）是"在打营地"之上一档，无论它有没有出手，且会令营地丢开正 focus 的目标；种着的、或还在拔根的，是营地跑过去不管的建筑。 | Ark 的 AoW 指南，议题 #480 | `uprootedAncient`、`CREEP_ANCIENT_TIER`、`creepHoldsFocus`、`creepTargetOver` |
| 一个野怪不会为**威胁不到任何人的东西**（一栋没在打营地的建筑、一个工人）放弃一次**追击**：只会为另一个威胁放弃。而一栋不会走的建筑，只有当野怪在它的**触及范围内**才算"在打营地"，不是仅仅被瞄准了就算。 | Ark 的 AoW 指南，议题 #480 | `worthTheChase`、`attackingCreeps` |
| 一个在**塔**上的野怪在自身生命 **60 %** 以下脱离、且走回家时不还火。 | Wowpedia | `CREEP_TOWER_FLEE_HP`、tickCreep、`provoke` |
| **Ensnare** 落在战斗开始后**进入**其 500 的非英雄上；原本已在里面的豁免，营地已网过一次的也豁免。它是一个 TARGET 法术（`[Aens]`/`[ACen]` 不带 `Orderon`），于是野怪施法者按它、并在其目标挑选里问规则（`CasterView.refuses`）。一条关于营地如何**选择**的规则——一条直接指令从不被它拒绝。 | 176；func 行 | `SimUnit.ensnareSeen`、`trackEnsnareSeen`、`noteEnsnared`、`creepNetRefused` |
| **Lightning Shield** 要穿戴者**碰到**另外两个（`Area1` 160 内三个、边对边、且一栋**建筑**算——Ancient of War）。**Slam**、**War Stomp** 和 **Howl of Terror** 要三个，几道波（Shockwave、Carrion Swarm）也要。 | 176；warcraft-gym；Creep Lab | casting.ts 的 `CAST_RULES`、`CREEP_QUORUM` |
| **多数被按下的技能是在应答一击**：每有一击落在施法者或营地伙伴身上，它就可能朝落这一击的人施法，每个技能各有一个概率（Purge 三分之一、Hurl Boulder 八分之一、Entangling Roots 十分之一）。少数也用来开打，对第一个上来的敌人：Cyclone 几乎总是，Purge 和 Shockwave 一半时候，Firebolt、Hurl Boulder 和 Roots 从不。没人打它这一方的施法者什么也不扔。 | Creep Lab `--blows`（114 次施法里 100 次在其目标一击的 0.13 s 内，其余里 13 次是开场） | `CREEP_ANSWERS`、`SimWorld.creepProvoked`、`CreepCaster.answerProvoked` |
| **全地图的野怪共用一口施法时钟**：那些施法里任意一次之后，一秒内任何地方的野怪都不再按另一个。同时打两个营地，各自只拿到一半。 | Creep Lab（1,285 次施法：18 次落在另一只野怪施法的 0.75 s 内，而按概率本该有约 490 次） | `CREEP_CAST_LOCK` |
| **其余被按下的技能是掷点等出来的**，各自在其能被施法的那些秒上有一个平均等待（Ensnare 110、Devour 17、Divine Shield 2）；概率不随它已就绪多久而增长。一个 AUTOCAST 从不等待 —— 除了 Raise Dead，它按行算一个，也一样靠掷点。 | Creep Lab | `CREEP_WAIT`、`CreepView.hesitates`、`CREEP_PRESSED` |
| **一个 Hurl Boulder 不找英雄**，不管指南怎么说：它落在打人的那个身上。一个 Purge 绝不落在**远程**单位上，除非它是召唤物，而 Cripple 只落在远程身上。 | Creep Lab（234 次 Purge 里 0 次落在远程单位，24 次 Cripple 里 24 次） | `creepPurgeRefused`、`CREEP_AIMS_AT_RANGED` |
| **一个被拉出触及的受害者会被放开**，换一个在触及内的敌人，无论有没有 focus，0.3 s 之后。若没别人在触及内，野怪就追他。 | Creep Lab | `victimAwayT`、`CREEP_LETS_GO` |
| **Parasite** 落在濒死的（35 % 及以下）身上，**Cyclone** 落在 85 % 以上的，**Charm** 在 90 % 以上，**Rejuvenation** 落在一具 35 % 及以下的身体上。 | Creep Lab（95 之 95） | `CREEP_AIMS_AT_LIFE` |
| 一个野怪**建筑**会施法（Forgotten One 的触手），一个 **Goblin Sapper** 或 Clockwerk Goblin 会朝进入其索敌范围的人跑过去。 | Creep Lab | `canAct`、`SimWorld.sapperPrey` |
| **Purge** 落在**在打营地**的谁身上、召唤物优先：一个没攻击就被挪进来的 Water Elemental 会让位给"你的其他单位之一"。它绝不落在穿着营地自己 Lightning Shield 的身体上（那会把盾剥掉），且盾在它**之前**被问，无论卡片顺序如何：一支箭、一面盾、没有 Purge。 | 176；Ark 的 AoW 指南（Amazonia，wizard 的蓝条；Terenas Stand） | `creepPurgeRefused`、casting.ts 的 `first` |
| **Lightning Shield 野怪技巧**：Renegade Wizard 从不给一个**自己一方**站在旁边的单位上盾、含它自己——盾会烧他们。所以必须"从远处攻击"（纯近战要"finesse"：攻击者碰到 wizard），随后把带盾单位走进营地。一个盾的击杀属于**拥有**盾的一方——wizard 的不给经验或赏金、玩家的 Shaman 的给——且**施法者死后仍如此**。 | 176；维护者 | casting.ts 的 `touching`/`spares`、`burnsOwn`；world.ts 的 `shieldCasters`/`killerUnit` |
| **Frost Armor / Inner Fire / Bloodlust**（任何非治疗的友方自动施法）落在**战斗中**的盟友上——先被攻击的那个、然后一个正在挥击的——且**只要还有别人就绝不落在施法者身上**：一个 Ogre Magi 给 Ogres 上 buff、作为最后一个站着的才拿自己的 Bloodlust。一个已穿上的 buff 不算活，于是第二次施法找到第二具身体。 | warcraft-gym；维护者对真实客户端 | `autocastTarget`、`fightSides`、`autocastWants` |
| 一个**藏着**的野怪在其营地被攻击时起身——meld 是埋伏，它把单位停在上面的 Hold Position 也是。 | Liquipedia（Hide）；维护者 | `unhideCreep`、tickCreep、`alertCamp`、`provoke`、`tickAutoMeld` |
| **Ensnare 的网按目标挑**：AIR buff 行或 GROUND 行（`Bena`/`Beng`，由它们的 `EditorSuffix` 区分），以及为它所落在的身体**尺寸**的 Birth/Stand/Death 套。 | `[Aens] buffid1`；模型自己的动画名 | spells.ts 的 `netFx`、`bodySize`、`AbilityRegistry.domainBuff`、`sizedSeq` |
| **Slow**（Kobold Geomancer 的 `ACsw`）在任何更近者之前落在营地的 **FIGHT** 上：施法者自己正在挥击的身体（走进来或对营地开火那个）、然后战斗里别的任何人、绝不落在一个已被减速的。被减速的身体随后是营地要猎的、直到 Slow 退去——"打营地"之上那一档、且它打破一个保持的 focus。 | 维护者，议题 #176 | `autocastTarget`（`campFight`）、`autocastWants`、`slowedByCreeps`、`CREEP_SLOWED_TIER` |
| 一个野怪（和一个电脑）的自动施法**全被 ARMED**——一次一个的规则是玩家的按钮。Geomancer 跑 Slow **和** Abolish Magic；两者从不被当作刻意施法按下。Abolish Magic 只在**带时钟**的 buff 里找活：一个光环的刷新时钟不算，于是一个面对 Paladin 的营地会驱散半秒后就回来的 Devotion Aura、直到蓝没了。一个驱散不掉的燃烧也不是活：Rain of Fire 的、几种吐息的（`survivesDispel`）。 | Hive 193280 post 20；议题 #176 | `SimWorld.armAutocast`、`AiCaster.armAutocasts`、`clockedBuff`、`worthDispelling` |
| 一个野怪**只在它营地在打时施法**；Heal 是它休息时跑的唯一自动施法。一个施法中的野怪算在打。 | （正是一个营地不 Cyclone 路人的全部理由） | `creepInFight`、`creepAggroed`、`tickAutocast`、`CreepView.engaged` |
| **一个玩家的闲置单位**任营地自处、直到营地打起来；一个**脚本设为与野怪为敌的城镇**（Neutral Passive，关掉 `ALLIANCE_PASSIVE`）不等：它的塔和守卫对触及内任何没睡着的野怪开火。 | 在原版上玩 Founders of the North 1.24 | `leavesCampBe` |
| ……而一个**在行军中**的野怪不算营地：在 attack-move 或 patrol 上（只有脚本会给一个 Neutral Hostile 这两者）它落下第一击之前就像任何敌人一样被捡起。 | （推断：Kobold Kingdom 的波次，它们打着时仍保持 attack-move） | `leavesCampBe` |
| **Sleep**、call for help、牵引与返回、放置与商店通知。 | MiscGame/MiscData；creep basics | `tickCreep`、`alertCamp`、`notifyCreepsOf*` —— 见代码 |
| 一个野怪只在其**营地安静**时才打盹：没有营地伙伴在攻击或施法（对任何敌人、不只是它自己能打的）、没有敌对者的攻击落在这个营地上、且没有成员在 `CREEP_SLEEP_CALM`（3 s）内被击中。一个**已经睡着**的不会被一次只是**下令**的攻击唤醒：它照睡、Zzz 俱全，直到一击落在它或它的营地上。一场战斗已结束的营地在那之后仍立刻睡。3 s 是我们的（维护者的）——没有文件陈述一个入睡延迟。 | 维护者 | `CREEP_SLEEP_CALM`、`campQuiet`、`SimUnit.struckAt`、tickCreep |
| **一次 attack-move 会放过一座睡着的营地**：玩家的军队既不选一个睡着的、也不吵醒营地，而对野怪本身下的一次攻击指令两者都做。一个电脑的座位除外，因为两个 AI 都用 attack-move 打野。 | 维护者（bug 报告） | `leftSleeping`、`attackMoveTarget`、`tickAttackMove` |
| **什么是一个 CAMP**：岗位按地图**摆放**时彼此在 **26 个寻路格（832）**内链起来的野怪——`CreepCampPathingCellDistance`，不是 `CreepCallForHelp` 的 600。在 Test Area.w3x 上真实客户端把 826 外的一个 Gnoll 营地拉进与 Forest Troll 营地的战斗（每只 Gnoll 距被击的 troll 827–1002；夜里录的，但这条链是关于岗位、不是时钟的事实）。小地图的营地标记是不同的分组：同一客户端把两个营地分别标出。 | `Units\MiscData.txt`；真实 1.30.4 客户端（开发者的录像，2026-12-18） | `CREEP_CAMP_LINK`、`sameCamp`、`SimUnit.campPostX/Y` |
| **一个营地像一 units 一样行动**：战斗里每个野怪为它的营地说话——对绕自己岗位的野怪是 originator、对**叫它**的岗位周围的野怪是 helper（于是 call 仍从不跳，议题 #55）。一个丢了目标的野怪滚到其战斗范围内下一个、而非收兵。 | Battle.net creep basics | `campFightAnchor`、`joinCampFight`、`SimUnit.campCallX/Y`、`reacquireOrStop` |
| **一个玩家的营地也 call for help**（`CallForHelp` 600，与野怪的 `CreepCallForHelp` 并排）：对玩家拥有的单位**或建筑**的一击，把该所有者在它 600 内闲置、武装、非工人的单位派向攻击者，作为一场它们自己挑的战斗被牵引。这正是 RPG 的 Player 12 "野怪"是何物——WarChasers 的 Gnoll Huts 生成 Player 12 Murlocs，而一个从其 400 外射小屋的英雄过去被晾着。不是受害者的盟友；不是一个在 Hold 或已在打的单位。 | MiscGame；Hive 119830 | `callForHelp`、`provoke`；`tools/tests/sim-call-for-help-test.cjs` |
| 过 `GuardDistance` 后，只有在其自己 600 **内**战斗的营地伙伴才按住一个野怪的牵引；在那之外每个野怪用 MiscGame 自己的时钟。 | MiscGame `GuardDistance`/`GuardReturnTime` | `tickCreep` 里的牵引 |
| 一张地图可以**关掉野怪睡眠**：`EnableCreepSleepBJ(false)` 是 Neutral Hostile 上的 `PLAYER_STATE_NO_CREEP_SLEEP`（25），随后 BJ 自己的 `WakePlayerUnits`。该状态只阻止一个野怪**打盹**；叫醒睡者是 BJ 的活。一个 `UnitAddSleepPerm` 睡者豁免。 | Blizzard.j；common.j | `SimWorld.setNoCreepSleep`、tickCreep、`jassHooks.ts` 的 state-25 臂 |
| 一个能 **Hide 的野怪从不睡**：夜里它改为 meld 并保持警戒，而任何进入其仇恨范围的东西触发埋伏——出隐、扑向目标、以及一声叫醒整个营地的喊。 | 维护者 | `hidesAtNight`、`creepMelded`、`creepAmbush`、tickCreep |
| 一个野怪的 meld 无论怎么结束（黎明、自己的挥击、一次推挤）都带走它的 **Hold**。 | （stance 是 meld 的、不是野怪的） | `breakInvisibility` |
| 重选从不丢掉一次**在飞的挥击**，也从不把一个下毒者带回一个已穿着它毒的身体。 | tickAttack 自己的规则；Wowpedia（下毒者） | `tickCreep` 里的重选 |

## 为什么一个营地在战斗中途散了

两份报告
—— "一只野怪打、它营地其余站着不动"，
以及 "Murloc Nightcrawler 在其营地打架时冻住"
—— 是四个 bug，
各自先无头复现
（`tools/tests/sim-creep-behaviour-test.cjs`、
`tools/tests/sim-creep-spells-test.cjs` 钉住）：

1. **只有 originator 锚定营地。**
   `campFightTarget` 跳过每个 helper
   以阻止 call 在营地间跳。
   但当一只野怪拉一个营地时，
   战斗里**每个**其他野怪都是 helper，
   于是 originator 一停打
   （被杀、目标倒下、被牵引）
   这场战斗对营地就不可见：
   一个没听见喊的野怪从不加入、
   一个打完目标的走回家、
   而一个两次挥击之间的 Nightcrawler
   重新 meld（`tickAutoMeld` 问 `creepInFight`）。
   helper 现在也锚定
   —— 对它应答的 call 的岗位测量，
   那恰是那次 call 能够到的集合，
   于是什么都不跳。
2. **一个杀了目标的野怪收兵**
   并问 `tickAcquire` 它的 Camp 200，
   而其余敌人在 300 外。
   它现在滚到 `creepFightRange` 上
   下一个目标，
   即表中第二行已对一个战斗中的野怪
   陈述的规则。
3. **一个 meld 的 Hold 活得比 meld 久。**
   只有 `unhideCreep` 把 Hold 取回；
   一个在**黎明**结束的 meld
   让 Nightcrawler 余下整局留在 Hold 上，
   而一个野怪做的任何事都不解除 Hold
   —— 喊声唤起闲置者、
   `tickAcquire` 从不为 Hold 跑、
   还火只从闲置或攻击作答。
4. **毒的扩散与重选互相撤销。**
   扩散把一个下毒者移开一个已中毒身体；
   重选每当那身体在更高一档
   （召唤物是最顶那个）
   就把它移回去。
   十二秒里十五次转身、八次挥击、
   那个 Footman 从没中毒。

后来一份报告
"夜里野怪在战斗中途回去睡"，
是睡眠测试单用 `campFightTarget`，
后者只看一个在睡者自己能打的敌人上的
营地伙伴：
一个被 Gryphon Rider 射击的纯地面营地
被每一下打醒、下一 tick 又睡。
`campQuiet` 是现在的测试（表中的睡眠行）。

再后来的又一份，
"睡着的目标在被指中时、挨打之前就醒"：
`campQuiet` 也被拿来问那些睡着的，
于是隔着地图的一次右键
在军队到之前很久就把营地叫了起来、Zzz 也没了。
现在一个敌人的指令只阻止一个野怪**打盹**。

helper 锚定之后，
牵引需要一次收窄：
两只都被拖过 600 的野怪
把彼此的时钟按在零、
一起把一个风筝的英雄追到 1000。

## 让"野怪少了它们的技能"的三个接线 bug

效果一个都不缺
—— 每个野怪技能都是一个已实现代码的别名
（`ACbb`/`ACbl` → `Ablo`、
`ACen` → `Aens`、`ACvs` → `Aven`）
除 Hurl Boulder 和 Slam，
它们有自己的代码
（`ACtb`/`ACtc`，现已处理）。
错的是：

1. **地图摆放的野怪被种下时根本没有卡。**
   `trySeed` 建了武器与属性、
   没传 `abilities`；
   进 sim 的每条别的路都建它们。
   于是一张 melee 地图的野怪身上
   没有任何东西可施法
   —— 也没有 golem 是 spell-immune，
   因为 `recomputeStats` 从卡上读
   `Amim`/`Arsk`。
2. **`auto` 列在野怪上点名 BASE CODE**
   （`nomg auto=Ablo`、`abilList=ACbb`）、
   在玩家单位上点名槽 id
   （`hmpr auto=Ahea`）。
   当槽 id 读它不给任何野怪
   arm 自动施法
   （`autoArmed` 在 data/units.ts）。
3. **野怪拷贝保留种族 `Requires`**
   （`[ACen] Requires=Roen`），
   而一个中立玩家什么都不研究。
   让它们自由的是它们自己
   `AbilityData.slk` 的 `checkDep`，
   即 World Editor 的 "Check Dependencies"：
   拷贝上是 0、种族行（`[Aens]`）上是 1，
   且只有带 1 的行才被问
   （`AbilityDef.checkDep`、`SimWorld.techMeets`）。
   它跟着**行**走、不跟着所有者走。
   一个被雇佣或被魅惑的 Trapper
   保留它的 Ensnare，
   而一个中立的**种族**单位像玩家的那样需要研究
   （实测：tools/creep-lab/README.md）。
   一个脚本用
   `SetPlayerTechResearched(Player(PLAYER_NEUTRAL_AGGRESSIVE), …)`
   给它，记在中立自己的槽下
   （`SimWorld.unitMeets`）。
   带这样一行的库存中立单位是 naga
   （`nnsw`、`nmyr`、`nwgs` ……）
   和少数战役单位，
   TFT melee 地图的营地里一个也没有。
   Reign of Chaos 的表给两只野怪各带一行：
   Ice Troll High Priest 和 Rogue Wizard 身上
   naga 的 Frost Armor（`ACfu`），
   而那个客户端根本没有这个技能
   （docs/editions.md、`rowInEdition`）。

且没有东西按一个野怪的**非自动施法**按钮：
melee AI 为它的座位施法、
而 Neutral Hostile 没有。
`src/ai/creeps.ts` 就是那个施法者
—— 同样的 `AiCaster` 和
同样那些出自帖子的规则、
门控在营地在打、
经权威上的 `issueCast` 离开。

## 野怪技能本身

[Wowpedia 的 "Warcraft III creep abilities"](https://wowpedia.fandom.com/wiki/Warcraft_III_creep_abilities)
是一个野怪能带的六十来个技能的归档、
带各自的数字。
经 wiki 自己的 API
（`api.php?action=parse&prop=text`）取
—— 渲染页在 Cloudflare 后、
而 wikitext 全是模板展开。

它上面每个技能现在都已实现。
多数本就作为 **ALIAS** 在
（一个野怪行的 `code` 是某个种族技能的：
`ACbb`/`ACbl` → `Ablo`、
`ACen` → `Aens`、`ACvs` → `Aven`）。
不在的分两组，
且两组都值得再认出来：

**一个野怪行有自己**的**代码、
与我们已有的某个成对。**
从调用点看不见，
因为效果存在、
而 id 根本没到达它。

| 野怪行 | 孪生 | 缺了什么 |
|---|---|---|
| `ACtb` Hurl Boulder | `AHtb` Storm Bolt | golem 什么也没扔。同形状：`Ctb1` 100 伤害、`Dur1` 2 s 眩晕、`Rng1` 800、`Cool1` 8、`BPSE`。 |
| `ACtc` Slam（Thunder Lizard 上是 `ACt2`） | `AHtc` Thunder Clap | 70 伤害、0.25/0.25 减速、`Area1` 250、`Dur1` 4 s、`BCtc`。 |
| `ACdv` Devour | `Adev` Kodo Devour | 龙、Dragon Turtle 和 Salamander Lord 谁也没吞。它触及 100、它们从 500 吐出，于是野怪**走到**受害者跟前（`CREEP_WALKS_UP`，src/ai/creeps.ts），约每 17 s 战斗一次，Kodo Beast 每 8 s 一次（Creep Lab）。 |
| `ACad` Animate Dead | `AUan` Death Knight 的 | Death Revenant 和 Satyr Hellcaller 谁也没复活。250 蓝、120 s，被复活的可以被杀（`Hre2` 0）。触及内有**六**具尸体时立刻按下，正是它能复活的全部（`DataA1`），四具或五具时从不（Creep Lab，八场各八具的战斗）。 |
| `ACrn` Reincarnation | `AOre` Tauren Chieftain 的 | Centaur Khan、Ancient Sasquatch 和 Ancient Wendigo 从没站起来 —— 且 `tryReincarnate` 还要一个 HERO，而没有任何 `ACrn` 携带者是。 |
| `ANin` Inferno | `AUin` Dreadlord 的 | 野怪/Pit Lord 行什么也没召。 |

**完全没有实现的技能**，
各自现在读自己被命名的列
（`Units\AbilityMetaData.slk` 字段组经
`UI\WorldEditStrings.txt`
—— 绝不推断）：

- **Frenzy** `Afzy`（豪猪）。
  Bloodlust 自己的字段组：
  `Blo1..Blo3` 被声明
  `useSpecific = "Ablo,ACbl,Afzy"`，
  于是 DataA 0.4 攻速和
  DataB 0.25 移动是
  Bloodlust 的列。
  它是一个 **SELF** 目标自动施法
  （`targs1` "air,ground,self"、
  无 `friend`），
  一个 `tickAutocast` 没有的形状：
  友方搜索找别人、谁也没找到。
  它在 buff 没挂着且有战斗时开火
  —— 战斗那一半是我们的。
- **Hardened Skin** `Assk`
  （Mountain Giant；
  Dragon Turtle 上是 `Ansk`、同代码）。
  `Ssk1..Ssk5` =
  概率 100 %、
  **Minimum Damage 3**、
  **Ignored Damage 12**、
  include ranged 1、
  include melee 1。
  它住在 `applyDamage`、别处没有，
  这正是把它限于 **ATTACKS** 的东西
  —— 一个法术直接到 `landDamage`。
  **这一刀最先落下**，
  按这一击所致、
  在伤害表与护甲值缩放它之前
  —— **实测**、非推断：
  Xander Dorn 的
  "Warcraft III - the Math of Hardened Skin"
  （YouTube `kcj8b-Xpwoc`）
  打一只 1600 血 Giant
  （Medium class、那次测试 4 护甲）
  100 Piercing，
  读 1546.774，
  即 53.226
  = (100 − 12) × 0.75 × 0.80645
  —— 不是 48.484（最后切）、
  也不是 51.484 / 50.807
  （两个乘数之间切）。
  所以 `Minimum Damage` 给**这一刀**兜底，
  而表仍可能把那个 3 放大或缩小：
  一个 Footman 的一击落在 Giant 上约 3.6。
  一击本已低于 3 从不被抬到它。
  （我们过去**最后**切，
  依据是 tooltip 的
  "cannot be reduced below 3"
  是一个关于最终数字的承诺。）
  它相对 Defend /
  Arcanite Shield / Elune's Grace
  的顺序未测；
  没有一样曾在携带者上。
- **Permanent Immolation** `ANpi`
  （Infernal；`Apig` 是同代码）。
  拿掉开关的 Immolation
  —— `Cost1` 和
  DataB "Mana Drained per Second"
  都是 0
  —— 于是它是既有机器
  **从出生就亮着**
  （在 `recomputeStats` 点亮），
  而非第二份拷贝。
  它需要的唯一守卫：
  缓冲蓝测试会读到 "mana ≤ 0"、
  把一个根本没有蓝池的单位浇灭。

**两处错误或缺失的列读取**，
都由问元数据而非问行为找到：

- **Devour 的消化速率不在 Devour 按钮上。**
  `Dev1` 对
  `useSpecific = "Adev,ACdv"`
  是 **"Max Creep Level"**
  —— 两者都是 DataA
  —— 而伤害在承载猎物的 HOLD、
  `Advc` "Cargo Hold (Devour)" 上，
  其 `Dev2` 是 "Damage per Second"（DataB）。
  两者都读 5，
  于是读 DataA 从错的列给了对的数；
  野怪自己的 Ubertip 引
  `<Advc,DataB1>` 把它定了。
  （Kodo 的说 `DataC1`，
  那是 `Dev3` "Maximum Creep Level"
  —— 暴雪的笔误，
  因两者都是 5 而不可见。）
- **Max Creep Level 从没被强制**，
  于是一只 Kodo Beast 能吞一条 10 级龙。
  它是 `TARGET_RULES`
  （src/sim/targetRules.ts）里
  一条 `creepLevel` 规则，
  后者点名那一列
  因为 Transmute 把它的上限留在
  DataC、Devour 在 DataA。
  拒绝是游戏自己的
  `Creeptoopowerful` 行。
  （一条龙在问等级之前
  先因魔法免疫被拒。）
- **一顿饭是 OFF THE FIELD，
  由此落出四件事**
  （开发者对真实客户端的报告，
  `Adev` 和 `ACdv` 同样）。
  一次一顿：
  一顿在消化时
  Devour 按钮整个离开卡、
  且每道施法门拒绝它
  （`SimWorld.bellyFull`）。
  这顿饭本身**什么都不做**：
  每 tick 循环跳过它、
  `castLocked` 拒绝对它的每条指令
  （脚本的、电脑的以及玩家的），
  且它不是任何光环的来源
  —— 留给它的 `idle`，
  它自动索敌了它正站在里面的 Kodo、
  并从肚子里一直打它。
  没东西可以继续挥向它：
  `canSee` 对每个自动挑选
  拒绝一个 off-field 单位，
  `tickAttack`/`tickSwing` 丢掉
  一个已被持有的
  —— Devour 施法把 Kodo
  径直交回它正在对这顿饭做的攻击，
  而这顿饭如今骑在 Kodo **里面**，
  于是它是那儿最近的"敌人"。
  它跟着走
  （`tickDevour` 把它移到食者）
  因为它的**所有者**从肚子里保留它的视野；
  一枚已在空中的导弹
  仍落在它被吃掉的地点
  （`boardedFrom`）。
  而食者的控制台把它显示为
  一座一座位的货物面板
  —— 图标、下落的血条、
  一层红洗色、
  以及悬停时自己的名字 + Ubertip
  —— 这正是快照把一顿饭
  发给**食者**一侧及其所有者的原因
  （`visibilityFor`），
  且一个客户端从猎物的
  `devouredBy` 推导出 `devouring`。
  一个被杀的食者
  在它倒下处把它吐出来
  （`freePrey`）。

## 三个只做了一半的技能

- **Inferno**（`AUin`，
  野怪代码下是 `ANin`）
  从没施加它的 **STUN**，
  而那正是大招的大半意义：
  `Dur1`/`HeroDur1` 4/2
  配 `BuffID1 = BNin` 是那个眩晕，
  而 handler 把它们读作完全没有。
  它也在按下时把一切落地，
  而 `Uin3` **"Impact Delay"** = 1 s
  说流星先在空中
  —— 于是伤害比它的画面早一秒到。
  `SimWorld.startInferno` 现在在按下时
  播 `Effectart`
  （`InfernalBirth.mdl`，一次），
  并在一秒后把伤害、
  眩晕和恶魔一起落地。
  站起来的 Infernal
  是上面那个 Permanent Immolation 载体，
  于是两者在同一次 pass 里到达。
- **Reincarnation** 瞬间复活，
  这让 `Ore1` "Reincarnation Delay"
  （英雄行 5 s、
  野怪的和 Ankh 的 7）
  没花掉、
  且特效没什么可标记。
  单位现在在那一窗口里 **DOWN**
  —— `vanished`，
  即一个 Blademaster 在 Mirror Image 中途、
  一个英雄在 Soul Gem 内所处的状态，
  于是它不在场上、
  不可瞄准、不可下令
  —— 而 `ReincarnationTarget.mdl`
  立在那个点上方：
  Birth、随后 Stand 保持那一窗口、
  然后它的 DEATH 动画随单位起身。
  那个生命周期是新的 `"hold"`
  `EffectAnim`（world.ts）
  及其在 `spawnEffect`/`updateEffects`
  里的处理。
  Ankh of Reincarnation
  带着自己三列经同一道门
  （`AIrc` DataA delay 7、
  DataB restored life 500、
  DataC restored mana −1 = 保留）。
  屏上身体播自己的 Death 动画、
  在整个延迟里以那个姿态躺着
  （议题 #179，
  `REINCARNATION_BODY` 标记），
  而 sim 保持它 `vanished`。
  **坑：** 一个无敌 buff 加一个眩晕
  **不是**把一个单位按住的办法
  —— 一次无敌**升起**会剥状态效果
  （Divine Shield 自己的规则），
  于是眩晕在它上去的同一口气里脱落。
- **Hide**（`Ashm`）是一个没人按的按钮。
  它现在自己拿自己：
  一个能 meld 且只是**站在那儿**的单位
  —— `idle` 或 `hold`、
  不动、不挥、不施法
  —— 夜里自己 meld，
  这正是实际遇到该技能的方式
  （没人每晚对每个 Archer 点 Hide）。
  **淡入**是该行自己的
  `Shm1` **"Fade Duration" = 1.5 s**，
  Liquipedia 的 Hide 页印着它、
  且它本就是 buff 的 `delay`。
  Cloak of Shadows
  （`[clsd] abilList = Ashm`）
  是同一行被带着，
  且在 1.30.4 上它也仅夜里
  —— 它自己的 Ubertip 说
  "invisibility at night"，
  白天版是 1.31 的改动。

  **……且它在营地被攻击时起身。**
  一次 meld 在被 meld 单位**做什么**上破
  —— 它移动、它挥击、它施法
  —— 而一个埋伏的野怪一样都不做，
  于是发生在**别人**身上的任何事
  都够不到它：
  营地在一只隐形 Murloc Nightcrawler
  周围死光了。
  `SimWorld.unhideCreep` 是那次破，
  从营地得知自己在打的两处
  （`alertCamp` 的喊
  和 `tickCreep` 的站立检查）
  以及从 `provoke`
  为一个被人发现并打到的埋伏者调用
  —— 在 `provoke` 读 `passive` 之前，
  因为一个隐身单位从不还火。
  它随 meld 把 **HOLD** 一起取回
  （meld 是把单位停在那儿的东西），
  否则营地自身的凝聚力和 `tickAcquire`
  挪不动它；
  且 `tickAutoMeld` 拒绝
  给一个营地在打的野怪重新 meld，
  否则它下一 tick 站着不动就又消失。
  仅野怪：
  一个暗夜精灵玩家 meld 的 Archer
  不因她邻居被射而起身。

## 丢仇恨技巧，以及它为什么老是失效

"你用被攻击的单位对你另一个单位
下达一次攻击来做到这点。
你最初的单位将不再被视作威胁，
于是野怪会改目标"
（warcraft3.info 176；
warcraft-gym 和 Grubby 的视频说同样的话）。
该指令随后在一秒的几分之一后被**取消**
—— 一次 Stop、一步、或一个 Hold
—— 于是这一下从不落到你自己的 Peasant 上。

有两件事错了，
各自单独就把营地径直放回
玩家刚救下的那个单位上：

- **丢仇恨是从 LIVE 指令读的**
  （`attackingCreeps`），
  于是它恰好活到玩家按住指令为止。
  取消在这个技巧里不是事后想法、
  它是第二步。
  `SimUnit.aggroDropped` 改为记住它，
  且只有一次**刻意**下回敌人身上的攻击指令
  才清掉它
  —— 从不是单位自己挥的一下，
  因为攻略推荐的取消常是一个 HOLD，
  而一个 holding 单位会继续打
  走进其射程的任何东西。
  （引擎自己的读法从另一边同意：
  把一个单位放到 "attacking us" 档上的
  是对一个野怪持有一条攻击 **ORDER**，
  而一个 holding 单位根本没有攻击指令。）
- **那半秒一次的重选是一次重新决定、
  而非一次升级。**
  它比较整个 `creepScore`，
  后者带着档内平局裁决 `- gap`
  —— 从人群里挑目标时对、
  重新打开一场已加入的战斗时错，
  因为一个营地正啃着的单位
  几乎总是离它最近的东西。
  于是任何漂近几单位的同档邻居
  每秒两次把营地挪开目标，
  而被技巧过的单位
  —— 在丢失效那一刻回到普通武装档
  —— 是它们中最近的。
  7 级以下重选现在需要一个**严格更高**的档：
  一个开始打营地的盟友、
  一个走到它前面的召唤物、
  或当前目标掉一档。
  7 级+ 野怪保留完整比较，
  这正是技巧对它们"不总是有效"的原因。

## 为什么一个受伤单位走回来把营地拉离了坦克（议题 #171）

"一旦野怪聚焦（攻击）某人，
它们不改目标，
除非目标走出营地追击范围
或用了什么技巧"
（维护者，对真实客户端）。
上面的档规则仍让营地走掉、
经三道门：

- **重选把 4 档压过 3 档。**
  坦克只在它持有一条对野怪的攻击指令时
  读作 "attacking us"，
  于是它被微操的一刻
  —— 退一步、一个 Hold
  —— 它只是 "armed"，
  而刚右键一只野怪的受伤单位压过它。
  attacking 档是一个营地如何**选择**；
  一旦它选了，
  `creepHoldsFocus` 说
  只要目标武装、在视野、
  够得到且仍**在营地内**就保持聚焦，
  且只有一个召唤物把营地挪开它。
  从野怪的 **POST** 量而非从野怪量：
  从野怪量，
  被拉出战斗的受伤单位会被追到牵引边界。
- **还火。** `provoke` 把一个不在其打击带内的野怪
  转向打它的那个
  （议题 #24 的规则，
  给卡在够不到的目标上的单位）
  —— 而一个正追着退了一步的坦克走的野怪
  恰是那样。
  一个保持聚焦的野怪不是卡住。
- **`tickAttack` 里的"敌人就在这儿"切换**，
  为同一次走，
  以及其下一个近战 bug：
  `gap < deadZone(w)` 在一个死区为 0 时
  每当两具身体被**挤进**彼此就为真
  （gap 变负），
  于是一个坦克走进的野怪
  径直丢下坦克、
  重新索敌它旁边那个。
  现在只有有最小射程的武器才有死区。

于是丢仇恨测试的最后一步随之改变：
被下令回来，
被技巧过的 Footman 重新是威胁，
但营地在它移上去的那个 Footman 上、
并留在那儿。

## 用 Ancient of War 打野（议题 #480）

暗夜精灵的开局：一株 Ancient of War 立在营地旁、一个 Archer 去拉怪、一个 Wisp 凑够三个给
Lightning Shield。它之所以成立全靠营地怎么挑目标，所以是对阶梯的一次好检验。
录像所示、以及我们改成了什么：

* **种着的 Ancient 被跑过去不管。** Archer 射一下跑回家；营地跟着她，近战沿着 Ancient、
  远程野怪进了它的触及范围。"The reason why they moved up… is because that AOW is not lifted.
  If that AOW is lifted and had an attack that I could control, it basically meant that the
  trappers would focus the AOW"（Last Refuge 0:47）。我们的为它停了两次：一株种着的 Ancient
  看着 500、触及 128，于是**被瞄准**营地就算在打它；而一个 Archer 已经离开的营地会改拿
  触及内任何一栋建筑。
* **它在拔根结束那一刻转向 Ancient**，不是开始那一刻：Concealed Hill、Last Refuge 和
  Ancient of War 专集里，2.5 s 跑完后的半秒内、Ancient 还没打到任何人时就转了。
  那正是指南要在"那一下攻击出手时"按 Uproot 的原因。一株处于两态之间的 Ancient
  两边都不出手（`changingRoots`）：我们的让它保留种着时被瞄准的目标、并在路过时砸了
  Ogre 一下，于是营地停了下来。
* **一株事先拔好、 idle 站着**的，在第一支箭时就被盯上，而它旁边的 Archer 被晾着
  （Terenas Stand、Amazonia、KaPPmaWIpgs）。我们的去追 Archer，因为一株闲置的 Ancient
  只是一栋建筑。
* **它留得住它们。** 整场战斗 Archers 都从它后面射过去，受伤的野怪死在它身上：
  60 % 撤退是从塔来的，不是从它来的。
* 录像里有一处例外（Echo Isles 的雇佣兵营地）：两只野怪跟着 Archer 跑过了一株已经在打的
  Ancient。那营地有个 Geomancer，而一个被它 **SLOW** 过的身体在这里高一档（议题 #176）。
  视频里看不清 Slow 本身，所以把这当作我们的解读。
* **一株在训练中的种着的 Ancient 不攻击**："they might start building a wisp so that the tree
  of life can't attack anymore"（Ncnkl6u4e7U 5:01），为的是把最后一击留给英雄，
  因为一栋建筑的击杀不给经验（`busyAncient`；另一半在 `awardKillXp`）。

**金矿是更硬的营地**，因为射程而非阶梯。从 130 张库存 TFT 地图上读出：矿 700 内的野怪
97 % 摆成 Normal（它们在自己武器的 500 处醒来，并回应 600 内放下的一座地基），
其余所有野怪 94 % 是 Camp（200，对施工充耳不闻）。于是一株 Ancient 能在一个普通营地旁
安安静静地立起来、再走到离它 200 内，而这两件事在矿上都行不通。

## 那张网：一个法术、四个模型、三种尺寸

Ensnare 是唯一一个美术**按目标**挑两次的法术，
且两半都在数据里、不在 handler 里：

- **哪个模型。**
  `[Aens] buffid1 = Bena,Beng`
  —— 一个 AIR 行
  在目标的 `chest,mount` 上穿
  `ensnare_AirTarget.mdx`，
  和一个 GROUND 行
  在其 origin 穿 `ensnareTarget.mdx`。
  数据里唯一说哪个是哪个的
  是 strings 文件的 `EditorSuffix`：
  " (Air)" 和 " (Ground)"
  （`AbilityRegistry.domainBuff` 读它）。
  **AIR 行列在最先**，
  于是每个别的技能想要的普通
  "buffs[0]" 读法
  —— `buffIdOf` 仍这么做
  —— 给每个被网住的 Footman
  穿上了飞行单位的网。
  Web 是同一形状
  （`Bwea,Bweb` →
  `Web_AirTarget.mdx` / `WebTarget.mdx`）
  且取 **GROUND** 行：
  Web 落在一个飞行单位上、
  把它留在地面，
  而它正是在那儿度过这个 buff。
- **哪些动画。** 两个模型都把
  Birth/Stand/Death 附带三遍
  —— 普通、`Medium` 和 `Large`
  —— 因为罩 Peasant 的网和罩 Kodo Beast 的
  是一个模型三种尺寸。
  （`ensnare_AirTarget.mdx`
  把 "Death medium" 写成小写；
  匹配不区分大小写。）
  普通那套**就是**小号。
  一次施放要哪套是
  `SimWorld.bodySize`、
  并作为 `BuffFx.anim` 骑在 buff 上；
  渲染器在 `sizedSeq` 里花掉它，
  一个只有一套的模型回退到它。
  尺寸**等级**在数据里：
  UnitFunc `Attachmentanimprops`
  （"Art - Required Animation Names - Attachments"）
  点名每个附着特效所带的限定词
  —— Peasant、Footman 和 Grunt 上
  什么都没有（小号套）、
  Tauren、Knight、Gargoyle 和
  Gryphon Rider 上 `medium`、
  Kodo Beast 和 Frost Wyrm 上 `large`。
  它过去按碰撞尺寸和模型缩放猜，
  那把每个 Footman 放进 **MEDIUM** 网
  —— 为 Knight 的高度创作、
  于是挂在腰上而非脚边。
- **网下的身体继续活着。**
  一个被网住的单位保留它的移动指令、
  速度 0；
  渲染器不得把这读成在走
  （它在 walk rate 0 处冻在半步、
  而网 —— 挂在其附着节点、
  于是按主机的 dt × timeScale 更新
  —— 随它一起冻）。
  且一个被钉住的单位**打架**：
  它只在其打击触及内索敌、
  从不追（`SimWorld.pinned`、
  `tickAcquire`、`engage`），
  于是一个被网的 Grunt 朝旁边的东西挥。

**导弹不需要什么**：
`[Aens] Missileart = EnsnareMissile.mdl`
在 `Missilespeed` 1500，
于是 `resolveCast` 像任何别的
带导弹的单位目标法术一样抛出它，
而渲染器本就在其 `Stand` 动画上
飞一枚导弹（`missileSequence`）。

**野怪何时按这些**
是 `src/ai/creeps.ts`
加 `CAST_RULES` 里那些有来源的规则。
Hurl Boulder 在那儿是 `heroMana`，
如今它只属于**电脑玩家**的 golem：
野怪的朝打它的那个人扔
（`CREEP_ANSWERS`，实测）。
它当初所出的指南：
"The Golem will prioritize to target hero
units that are attacking it"
（warcraft3.info 176）
加 "often prioritizing Heroes or casting units"
（Wowpedia 摘要）
—— 而第二档刻意**不**给
Storm Bolt，
后者自己的来源说英雄、别无其他。

## 一个脚本造出的野怪也是一个营地

营地清单
（`CreepCamps`、src/game/minimapView.ts）
是小地图的圆圈**和**
melee AI 的 `GetCreepCamp`
所由以读取的东西。
它过去在第一次问时聚类一次、
且只为**地图**摆放的野怪重造
—— 于是一张中立全是 `CreateUnit` 调用的地图
整局没有营地：
DotA 在 30 秒时生成它的野区、
此后每当一个营地空了每分钟再生成，
而它的小地图哪儿都不显示圆圈。
`RtsController.createScriptUnit`
现在说 `arrived()`，
且清单只会被 **ADD**
（一个营地的索引就是它的名字
—— 逐视角"看着它倒下"记忆
以它键控）：
一个在 `CAMP_LINK` 内的新来者
加入一个有活人的营地、
其余聚成新营地、
而一个在一个死营地地面上的新营地
**取代**它，
那正是一次重生是什么。
是否给玩家**显示**圆圈
仍是大厅的 Visibility（议题 #71）：
它们是地图公开知识、
需要把地图交出去，
而 Default 在任何 w3i 这么说的地图上这么做
—— DotA 的说了。

## 一个野怪**建筑**也是一个单位（议题 #463）

`trySeed` 只收养一个摆放的
Neutral Hostile 单位**如果它能走**；
任何静止的被留给 viewer 当布景。
那是每张地图上每个野怪槽建筑
—— 一个背后没有 sim 单位的模型：
没东西能选中它、瞄它或伤它，
而脚本自己给它的 `CreateUnit` 行
（在 `CreateAllUnits` 内、
它绑定到摆放单位而非生成一个）
回来绑定到空处（`simId` −1），
于是在它上注册的每个触发器都是死的。
Human03 "Ravages of the Plague"
靠 Grain Warehouse（`ngwr`、
归 `PLAYER_NEUTRAL_AGGRESSIVE`
—— `TriggerRegisterUnitEvent(
gg_trg_Ending01, gg_unit_ngwr_0074,
EVENT_UNIT_DEATH)`）的死亡**取胜**，
于是这一章根本完不成；
它的 Infected Granary 的
`SetUnitInvulnerable` 调用
也落在空处。

这样一处摆放现在是 `seedHostileStatic`：
像一栋摆放的玩家建筑那样建
（预留 id、viewer 的 widget 作其身体、
loader 的 footprint 作其碰撞），
并由 `makeCreep` 变成野怪，
即 `createScriptUnit` 为
`CreateUnit(Player(PLAYER_NEUTRAL_AGGRESSIVE), …)`
所用的同一个 helper
—— 无论地图用哪道门都是一个单位。
它**不是**营地：
`CreepCamps` 只数生物，
否则一栋孤零零的 0 级建筑
会是小地图上一个圆圈、
和一个 `GetCreepCamp(0, …)` 目标。
在一个已用的 melee 起始位置附近
它与其余一起被清掉，
正如 blizzard.j 的
`MeleeClearExcessUnit`
移除 "any Neutral Hostile units"、
含结构。

## 开放、且值得对真实客户端实测的

- **给一个中立玩家的研究只解锁它的技能、
  别的还都没有**：一项属性升级
  （`SetPlayerTechResearched(Player(12), 'Rhme', 3)`）
  到不了中立单位的伤害或护甲
  （`sumUpgradeBonuses` 问的是所有者 -1）。
  没在原版上测过。
- [Creep Lab](../../tools/creep-lab/README.md)
  看到而我们没做的：
  Barbed Arachnathid 受伤时钻地、
  上来时已治好；
  一场战斗的第一次挥击比我们的晚约一秒；
  且**夜里**一个走到睡着的营地旁停下的 Footman
  很快就被打，而我们的规则是靠近不吵醒任何人。
  在一个中立的**种族**单位手里，
  原版还用 Spirit Link、Corporeal Form、
  Phase Shift、Possession 和甲虫的 Burrow。
  它为电脑玩家和为英雄技能（8 到 11）
  的那些阶段还没读过。
- "Camp" 标志除 200 之外是否还做什么
  （对建造充耳不闻是推断），
  以及野怪 Shockwave 的法定人数
  （hiveworkshop 帖说 2、
  warcraft-gym 说 Ogre Lord 是 3；
  保留帖里的 2）。

## 一个被夺走的野怪就不再是野怪

Charm、Scepter of Mastery、Control Magic 和 Possession
都经**同一扇门** `SimWorld.takeUnit` 交出一个单位，
而一个夺取单位的技能也必须经它。
它丢掉该单位曾有的一切命令，
排队的和进行中的一次施法都算（开发者的规则），
而 `takeSide`（脚本的 `SetUnitOwner` 也走它）
结束其中的那个野怪：没有岗位可走回去、没有睡眠、没有营地。
它的**战利品**当场掉落、且只一次：
地图自己的 `Unit000NN_DropItems` trigger
在 `EVENT_UNIT_DEATH` 旁边也注册在
`EVENT_UNIT_CHANGE_OWNER` 上、跑过一次就销毁自己，
于是 `takeUnit` 抛出那个事件
（`captureOwnerChanges`；`tools/tests/jass-change-owner-test.cjs`），
而 `takeSide` 为一个没有脚本认领的野怪
掷 `.doo` 的表。
单是 `changeUnitOwner` 只改颜色、别的什么都不改。
Charm 曾经就这么裸用它，
于是一个被魅惑的 Troll 放开它被下令攻击的每个目标，
却仍听一次移动。反过来，
一个野怪魅惑的单位（`ACch`）就地进入警戒。
`tools/tests/sim-taken-units-test.cjs`。

## 坑

- `creepInFight` 走营地
  （`campFightTarget`）；
  在边缘上或为少数需要它的野怪问它
  （trapper 的快照）、
  而非每单位每 tick。
- 一个野怪的死为它的营地伙伴结束战斗；
  `ensnareSeen` 重置、
  并在下一场战斗开始时连同
  **那时**在 500 内者豁免重新取。
  一个让拉怪者死掉的测试
  读起来像 "Ensnare 从不开火"。
- `t.building` 是 BuildingState 对象、
  不是标志：
  一个在那里带 `null` 生成塔的无头测试
  生成了一个碰巧看着像塔的单位。
- Reddit 和 YouTube 从开发机不可达
  （HTML 壳 / 无 data 块）；
  任务里列出的视频攻略
  （carsonnn 的三部 creeping 指南、
  Grubby 的）
  按其自述与 article 176 重叠。
  Liquipedia 对普通抓取在 Cloudflare 后、
  但以 `curl --compressed` 答其 API
  （它 outright 拒绝未压缩的 API 请求）。
- 一个 DoT 字段的无头核查
  想要施法者 **DISARMED**、
  受害者在 **HOLD**：
  一个同时也在拳击的 Infernal
  让自己的灼烧读不出来
  （每秒 10 读成 45），
  而一个闲置盟友会赶来参战
  （`acquireOrAssist`）、
  走进它被放在外面的那个圆。
