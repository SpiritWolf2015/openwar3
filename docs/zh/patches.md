# 1.30.4 之后的补丁 —— 台账（议题 #160）

[English](../patches.md) | 简体中文

OpenWar3 读 **1.30.4** 的游戏数据
（build 11274、2019-01-14；
安装自己的 `.build.info` 说
`1.30.4.11274`）。
暴雪此后一直在给 Warcraft III 打补丁，
而议题 #160 是我们追上的方式：
**我们自己的**补丁文件、
铺在安装的表上，
于是一局 melee 能在更晚的平衡上玩，
而本仓库里没有暴雪后来数据的一个字节。

本文件是**记录**
—— 1.30.4 以来每个补丁、
它改了什么、
以及那写在哪
—— 以及把每个 release 变成一份补丁文件
（`src/patches/data/<version>.json`，
格式见
[`src/patches/README.md`](../../src/patches/README.md)）
的那条流水线的说明。
动 `src/patches/`、
`src/vfs/patch.ts`
或 `tools/patch-*` 之前先读它。

**范围规则：Forsaken Paladin 不存在。**
3.0.0 加了一个酒馆英雄（`Npal`）。
我们把游戏当作它从没发行过：
无单位行、无技能、
无 Tavern `Sellunits` 条目、
`MeleeStartingHeroLimit` 里无
`ReducePlayerTechMaxAllowed(…, 'Npal', …)` 行，
也无对他的任何 PTR 削弱。
任何导入补丁的工具
都必须**按名字**拒绝他的 id
（一份 DENYLIST）、
而非靠有人记得。
那是 `src/patches/index.ts` 的
`DENIED_IDS`。

## 一个补丁碰什么 —— 四个角

安装保留对象表的四份副本
（docs/editions.md）。
1.30.4 之后每次平衡改动
都瞄准其中**一个**：

|  | 《冰封王座》 | 《混乱之治》 |
|---|---|---|
| **melee** | **被打补丁** —— 下面每条平衡行 | 冻结（其 AI 脚本 1.32.0 → 3.0.0 逐字节相同；其 SLK 未核对） |
| **custom / campaign** | 冻结 —— 由 2.0.1.22490 证明，它丢了 `_balance` 集、让自定义地图读 melee 值；玩家列出的变了什么（Town Hall 上的 Call to Arms、Improved Masonry 20 %、Rod of Necromancy 75 g / 2 充能、Tomb 无 Wand of Negation）恰好是 `Custom_V1` 里缺的 1.30 后 melee 工作 | 冻结 |

所以一份补丁是**活 melee 表的一份更新拷贝**、
别的不动。
未验证：2.0.3 的
Piercing-vs-Heavy 改动
是否也到了 `Custom_V1\Units\MiscGame.txt`。

塑造流水线的另三个事实：

- **暴雪对新机制是加 NEW id、
  而非编辑旧行**
  —— Sundering Blades、
  Incite Unholy Frenzy 和
  Ritual Dagger（1.31.0）、
  `AIno`/`Bson` Orb of Slow（2.0.2）、
  `Amgi`/`AUa2`（2.0.3）。
  一份补丁文件需要整条新行、
  不只是改过的值，
  且一条新行可能需要
  1.30.4 安装没有的**美术**。
- **有些改动是引擎行为、不是数据**
  —— 法球效果在自动索敌上触发（2.0.3）、
  英雄物品栏物品不再被投射物摧毁（1.32.6）、
  Anti-magic Shell 从驱散吃伤害（1.35.0）、
  Defense Type Change 升级真的改护甲（2.0.2）。
  没有表带它们；
  它们需要按补丁等级门控的代码。
- **种族 AI 脚本从 1.30.4 到 3.0.0 没变**
  （`common.ai` 多了四个常量：
  `nftr`、`ndrb`、`ncta`、`ncte`），
  于是 `src/ai/` 里的移植
  在每个补丁等级都保持游戏的。

## 台账

官方说明在
`us.forums.blizzard.com/en/warcraft3/t/`
（给出路径）；
Liquipedia 每个补丁一页
`liquipedia.net/warcraft/Patch_<ver>`，
配按种族子页
（`/human`、`/orc`、`/undead`、
`/night_elf`、`/neutral`、`/item`），
以及 warcraft.wiki.gg 的
`/wiki/Warcraft_III/Patch_<ver>`。
小补丁作为 hotfix 帖 `28629` 的回复发布。

| 版本（build） | 日期 | 平衡 | 头条 | 官方说明 |
|---|---|---|---|---|
| 1.31.0 (12071) | 2019-05-28 | **大** | Lua、对象编辑 native、64 位、`.w3mod` 布局、RoC melee 下 Battle.net | `1-31-0-patch-notes/5721` |
| 1.31.1 (12164) | 2019-06-10 | 仅地图 | native 零索引；Terenas Stand 野怪 | `1-31-1-patch-notes/6290` |
| 1.32.0 (14481) | 2020-01-28 | 未记载的回退 | Reforged 发布；1.31 的 Necromancer 重做被撤回 | `warcraft-iii-reforged-patch-notes/14023` |
| 1.32.1 (14604) | 2020-02-06 | —— | bug 修复 | `…-version-1321-patch-notes/19379` |
| 1.32.2 (14722) | 2020-02-24 | —— | Bladestorm/Ensnare 修复 | `…-patch-notes-version-1322/21944` |
| 1.32.3 (14857) | 2020-03-18 | 地图掉落 | Market Square / Timbermaw Hold 掉落表 | `…-version-1323-patch-notes/22869` |
| 1.32.4 (15098) | 2020-04-28 | —— | 美术 pass | `…-version-1324-patch-notes/23855` |
| 1.32.5 (15129) | 2020-04-29 | 1 行 | hotfix；`ShowHideUnitsInTransport` 首次进它的表 | `hotfixes-april-29-2020/23979` |
| 1.32.6 (15355) | 2020-06-02 | **大** | 充能物品、按 tileset 的雇佣兵营地、Transport Ship | `…-patch-notes-1326/24578` |
| 1.32.7 (15572) | 2020-07-07 | 修复 | Frost Wyrm 幻象不减速 | `…-patch-notes-1327/25039` |
| 1.32.8 (15762) | 2020-08-11 | 1 行 | Carrion Beetles | `…-version-1328/25373` |
| 1.32.9 (16207) | 2020-10-21 | **有** | HU 对 UD、OR 对 NE | `…-version-1329/25912` |
| 1.32.10 (17165) | 2021-04-13 | **有** | 光环物品、物品转卖 60 % | `…-version-13210/26961` |
| 1.33.0 | 2022-08-17 | —— | 仅战役调参 | news.blizzard.com/en-us/warcraft3/23816417 |
| 1.34.0 | 2022-12-01 | —— |  clan、举报 | `patch-1340-arrives-december-1/29471` |
| 1.35.0 (19882) | 2023-01-19 | **大** | 祭坛英雄 400 g、`ReviveTimeFactor` 0.6 | `…-patch-1350-notes-january-19/29812` |
| 1.35.0a (20063) | 2023-03-21 | 有 | Immolation、Mirror Image、Anti-magic Shell | `28629/9` |
| 1.36.0 (20210) | 2023-05-09 | **有** | 观战者 UI | news.blizzard.com/en-us/warcraft3/23951676 |
| 1.36.0 (20214) | 2023-05-10 | 价格 | Ring of Protection +3/+4/+5、Ring of the Archmagi（一个 1.36.0 hotfix build） | `28629/11` |
| 1.36.1 (20719) | 2023-11-20 | **有** | Keep/Castle 人口、Spiked Carapace | `…-version-1361/31486` |
| 1.36.2 (21179) | 2024-06-04 | **大** | **Tomb of Relics：Scroll of Healing → Wand of Negation**；野怪 pass | `…-version-1362/32218` |
| 1.36.2 (21214) | 2024-06-17 | 有 | 转交时保留充能冷却；Rod of Necromancy 22 s | `28629/16` |
| 1.36.2 (21228) | 2024-06-18 | 有 | 撤回 21214 大部分 | `28629/17` |
| 2.0.0 (22365) | 2024-11-13 | —— | Classic HD、addons | `…-version-20/33148` |
| 2.0.1 (22474) | 2024-12-17 | —— | Reforged FOV（22490 丢了 `_balance` 集 —— 见上） | `…-version-201/33148/4` |
| 2.0.2 (22692) | 2025-04-16 | **大** | Orb of Slow 取代 Orb of Fire、守卫魔法免疫、野怪 pass | `…-version-202/35355` |
| 2.0.2 (22796) | 2025-04-29 | 有 | Siphon Mana、Sentinel、回退 | `28629/23` |
| 2.0.3 (22968) | 2025-07-17 | **有** | **Piercing 对 Heavy 90 %**；w3i v32/v33 | PTR `36314`、`36388`、`36490`（最终帖被覆盖） |
| 2.0.3 (23101) | 2025-09-15 | 有 | Ghoul 伤害 9；w3e v12（64 tilesets） | `36567/4` |
| 2.0.4 (23452) | 2026-01-26 | **有** | Master Training 时间、Wand of Negation 120 g | `…-version-204/36567/5` |
| 2.0.4 (23556–23745) | 2026-02-24 → 04-21 | —— | bug 修复 | `36567/6`、`28629/27` |
| 3.0.0 (24268) | 2026-09-12 | **仅 Forsaken Paladin —— 忽略** | 装备系统、约 142 个 native、`ITEM_TYPE_EQUIPMENT` 重编号 `ITEM_TYPE_UNKNOWN`/`ANY` | `…-forsaken-kingdom-patch-notes/38400` |

**所以我们能到达的平衡是 2.0.4
（build 23745）。**
3.0.0 除我们忽略的英雄外
没给 melee 平衡加任何东西；
其 PTR（3.0.1.24323）
迄今只改他。

## 逐补丁平衡，按记载

数字在被核对处取官方说明的、
否则 Liquipedia 的。
这些是**散文**主张；
每条在成为补丁条目之前
都必须对照打过补丁的数据确认
（见"数字从哪来"）。

**1.31.0** ——
*人族：* 新研究 Sundering Blades
（100/100、40 s、Barracks；
Castle + Lumber Mill + Blacksmith：
Knights 对 Medium +15 %）；
Knight、Gryphon Rider、
Dragonhawk Rider +50 HP；
Animal War Training +100 HP
（原 150）换 125 木材（原 175）；
Control Magic 目标 HP 的 45 %；
Orb of Fire +7、无 splash、
−35 % 治疗/回复 3 s。
*兽族：* Wind Walk 冷却从破隐起、2 s；
Critical Strike 乘算全部伤害；
Devour 对没有 Resistant Skin 的
Mountain Giants；
Pulverize 20 基础、
"Upgrade Pulverize" 到 60（225 木材）；
Spiked Barricades 两级（5 + 20 %、5 + 50 %）。
*暗夜：* Ultravision 上 Mountain Giant 和
两种 Vengeance；Mana Burn 50；bear 23；
Vorpal Blades 2000 速度、可 miss、圆形 splash；
Hippogryph Rider 785 HP；
Keeper 夜视 800、Int 18、
Tranquility 无敌 1 s、Treants 14。
*不死：* Gargoyle 375 速度、175 金；
Necromancer 重做
（Cripple 85 蓝；Incite Unholy Frenzy；
Skeletal Mastery 和 Raise Dead
需要 Adept Training）；
Ghoul Frenzy 35 %；
**新物品 Ritual Dagger 在 Tomb**
（125 g、2 充能、在 300 内治疗 100）。
*中立：* Alchemist Healing Spray 6 s 冷却、
Acid Bomb 5/3 和 10/6、Transmute 100 %；
Soul Burn 65 蓝、80/200/340；
Breath of Fire 灼烧 7/14/21；
Life Drain 施加 Dark Minion。
*物品/商店：* Boots of Speed 出掉落、
Goblin Merchant 存货 2；
Cloak of Shadows 白天可用；
Crystal Ball 等级 3、300 g；Periapt 325 g；
Lion Horn +2；Bone Chimes 20 %；
Warsong Drums 用 Kodo 光环；
Sentry Wards 3 min；
Tome of Experience 出掉落；
Ring of Protection +2 出、
+3 等级 2/125 g、
+4 等级 3/300 g、
+5 等级 6/600 g。
新物品字段 "Stock Initial After Start Delay"。

**1.32.0**（未记载）—— Necromancer 重做被撤回：
Cripple 125 蓝 −50 % / −50 %、
Master Training；
Unholy Frenzy 50 蓝、1 s、+75 %、3 HP/s；
Raise Dead 和 Skeletal Mastery 不需要什么。

**1.32.6** ——
*人族：* Thunder Clap 7 s；Resurrection 150；
Rifleman 冷却 1.4。
*兽族：* Big Bad Voodoo 150；
Earthquake 20 s、对建筑 60/s、
125 蓝、无友军伤害；
War Stomp 7 s；Stasis Trap 9 s / 175 / 0.5 s。
*暗夜：* Roots 3 级射程 800；
Tranquility 无无敌、12 s、治疗 48；bear 24；
Druid of the Talon 135 g。
*不死：* Impale 不可打断、打空；
Crypt Lord cast point 0.5；
Carrion Beetles 45 蓝、
每次 2 只、上限 6、9 s；
Animate Dead 125；
Skeleton Warrior 180 HP；
Ritual Dagger 治疗 175。
*中立：* Summon Bear 100；Doom 减速 50 %；
Volcano 5 波 / 3 s、
对建筑 ×3、无友军伤害；
Tornado 不游荡、125 蓝、20 s、
对建筑 100 / 14/s。
*物品：* Greater Mana 250；
Potion of Mana 125 蓝、150 g；
Pendant of Energy +100；
Scroll of Restoration 150；Mana Stone 250；
5 级充能掉落 Blue Drake Egg + Idol of the Wild（新）、
6 级 Scepter of Avarice、
Engraved Scale、Scepter of Mastery（新）；
Inferno Stone 到 7 级；
**英雄物品栏物品不再被投射物摧毁（引擎）**。
*商店：* Transport Ship
（1 级、900 HP、Light、存货 2、
120 s 延迟、30 s 补货）。
*雇佣兵营地：* 大改、按 tileset 阵容、
延迟 120/220/440 s。

**1.32.7** —— Frost Wyrm 幻象不减速。
**1.32.8** —— Carrion Beetle HP 275/410、50 蓝。

**1.32.9** ——
*人族：* Castle 320 g；Peasant 230 HP；
Thunder Clap 60/110/150；
Rifleman 1.35；
Spell Breaker 护甲 2；Slow 55 %；
Siege Engine 赏金 85。
*兽族：* Great Hall 11 人口；
Mirror Image 80；
War Stomp 英雄眩晕 2/2.5/3；
Shockwave 90。
*不死：* Spirit/Nerubian Tower 修理 45；
Unholy Aura 10/17.5/25 %；
Carrion Beetles 300/440 HP、280 速度、
Burrow 需要研究、2 级碰撞 32；
Destroyer cast point 0.66；
Gargoyle "Prioritize" 对空开关；
Unholy Frenzy 2 HP/s；
Rod of Necromancy 26 s。
*暗夜：* Detonate 40 蓝；Archer 255；
Hippogryph Rider 780；bear 25；
Chimaera 无友军火力。
*中立：* Rain of Fire 1 级射程 700。
*物品：* Helm of Valor /
Medallion of Courage /
Hood of Cunning +5；
Claws +6 → +5；
Tome of Retraining 200 g；
Wand of the Wind 2 充能。

**1.32.10** ——
*人族：* Improved Lumber Harvesting 不需要什么、
Advanced 需要 Keep；
Knights 内建 Sundering Blades；
Dispel 射程 700；
塔修理快 5 s；
Thunder Clap 范围 300/325/350。
*兽族：* Scroll of Speed 70 g；
Serpent Ward 赏金 12.5/30/42.5。
*不死：* Acolyte 荒芜回复 3；Rod 24 s；
Ritual Dagger 100 g；
Impale 60/105/150 和英雄上 1/1.5/2 s；
Boneyard 无 Sacrificial Pit；
Frost Armor 减速 3/5/7 s。
*暗夜：* Druid of the Claw 125 起始蓝；
Mountain Giant 一次 Taunt、14 s；
Mana Flare 每蓝 4、上限 100；
Faerie Dragon 12。
*中立：* Brewmaster +1 Str/Int；
Breath of Fire 上限 480/800/1200。
*物品：* 光环物品削弱
（Alleria's Flute 7.5 %、Janggo 3/7.5 %、
Khadgar's Pipe 0.5、Doom-Horn、
Bone Chimes 15 %、Warsong Drums 7.5 %、
Lion Horn 1.5）；
Town Portal 325 g；
**物品转卖 60 %**
（推测 `MiscGame.txt` `PawnItemRate`）。

**1.35.0** ——
*通用：* **祭坛英雄 400 g**；
**`ReviveTimeFactor` 0.6**。
*人族：* Blacksmith 40 木材；
Peasant 240；Spell Breaker 护甲 3；
Control Magic tier 3；
Siphon Mana 15/25/40；
Polymorph 200；
Mechanical Critter 视野 500；
Barrage 16；Mass Teleport 30 s；
Staff of Sanctuary 200 g；
Orb of Fire +5、250 g。
*兽族：* Headhunter 22 s；
Mirror Images 15 % 伤害带按等级 XP；
Bladestorm 120 s；
Liquid Fire −75 % 修理；
Endurance Aura 10/15/20 %；
Stasis Trap 7 s；Brute Strength +125；
Great Hall 140 s；Feral Spirit 85；
Chain Lightning 110。
*暗夜：* Tranquility 120 s；
Roots 9/17/25；Thorns 15/30/45 %；
Starfall 120 s、150；
Mountain Giant +2 护甲、Hardened Skin 8；
Ultravision tier 2；
Immolation 每 0.5 s 8/12/18、
6 耗蓝、20 激活 / 10 需求；
Talon crow piercing 26、25 蓝；
Claw 100 起始蓝。
*不死：* **Anti-magic Shell 吃驱散伤害（引擎）**；
Unholy Aura 10/15/20 %；
活化尸体可杀、带 Disease Cloud；
Disease Cloud 75 s；
Obsidian Statue 3 级、2 蓝；
Haunted Gold Mine 110 s；
Dark Ritual 20 s、33/55/80 %。
*物品：* Wand of Illusion 2 充能；
Wand of Mana Stealing 65；
Doom-Horn/Janggo 速度 5 %。

**1.35.0a** —— Mirror Image 20 %、
XP 上限 30；Immolation 7/12/18、
7 耗蓝、1 / 9；Anti-magic Shell 420。
**Hotfix 2023-05-10**
—— Ring of Protection +3/+4/+5 和
Ring of the Archmagi 价格。

**1.36.0** —— Arcane Tower 英雄 Feedback 16；
Sundering Blades 10 %；
Headhunter 350、Berserker 450；
Pulverize 研究 100/175；
Immolation 6/11/17；
Sentinel 研究 50/50；
Cannibalize 研究 50 g / 15 s；
Claws +5/+9 → +4/+8；
Greater Mana 和 Mana Stone 200；
Circlet 3 级；
Ring of Protection +3/+4/+5 等级 1/2/3；
Ring of Superiority 和 Ring of the Archmagi 进掉落；
Wand of Mana Stealing 60；
Wand of Lightning Shield 出。

**1.36.1** ——
*人族：* Archmage Str/级 2.0；
Bash 25/40/55；Devotion Aura 2/4/6；
Paladin 300 速度；Militia 42.5 s；
**Keep 14 人口、Castle 16 人口**；
Priest cast point 0.4、Heal 冷却 1.1。
*兽族：* Bladestorm 140/s；
Spirit Walker 35 s、50/65 s 训练；
Steel Armor 木材 +125、武器 +75；
Headhunter 375、Berserker 475；Tauren 39 s。
*暗夜：* Moon Well 回复 1.35；
Immolation 10/10；Blink 10/5/2.5；
Fan of Knives 5/6/7 目标；
Mana Flare 上限 80；
Mark of the Talon Adept Training。
*不死：* Spiked Carapace 15/30/45 %
和 +4/8/12 护甲；Dreadlord 300；
Cripple 100；Skeletal Mastery 150/100；
Nerubian Tower 1.3、英雄 3 s；
Abomination 转向 0.5；
Crypt Fiend 转向 0.6。
*中立：* Incinerate 3 蓝；
Lava Spawn 13 下；Volcano 125。
*野怪：* 一些 troll 和 Assassin 270 速度；
野怪 Frost Armor 3 s。
*物品：* Tome of Retraining 和
Staff of Teleportation 存货 2；
Crystal Ball 2 级充能、3 充能、无冷却；
Ring of Protection +3 出掉落；
Claws +4 → +5；Periapt 300 g。

**1.36.2** ——
*人族：* Polymorph 可上英雄（1.5 s）；
Arcane Tower 英雄 Feedback 14；
Knights 和 Sundering Blades 不需 Lumber Mill、
Sundering Blades 重新是 100/150 研究；
Flame Strike 0.8 cast；
Control Magic 0.35 × HP + 40；
Dragonhawk 19。
*兽族：* Headhunter 21（21228 回退到 22）；
Healing Ward 150；Tauren 290；
Serpent Ward 3 级 45；Demolisher 240。
*暗夜：* Searing Arrows 12/24/48；
Starfall 30 s 每波 60；
Vorpal Blades 45 s；Moon Well 1.45；
Well Spring +100；
Fan of Knives 6/6/6 在 70/130/200；
Wisp 125 HP；Glaive Thrower 240；
未记载的 Nature's Blessing 150 木材
（21228 后 200）、Tranquility 100 s。
*不死：* Anti-magic Shell 免疫 Devour Magic；
Haunted Gold Mine 105 s；
Nerubian Tower piercing；
Ghoul Frenzy 50 s；Curse 60/30 s；
Cripple 可上机械；
**Tomb of Relics：Scroll of Healing 出、
Wand of Negation 进**
（"2 Charges, 150 Gold,
5-second cooldown – Available at tier 2"）；
Meat Wagon 240；Frost Nova 减速 4/5/6；
Impale 90；Death and Decay 200；
Web 100/100；Boneyard 150/200；
Freezing Breath 225 木材；Abomination 34。
*中立：* Volcano 对建筑 ×2；
Soul Burn −75 %、英雄上 8/9/10 s；
Tornado 150 速度；Mana Shield 10 激活；
**Goblin Zeppelin 1 人口**。
*物品：* Ankh 延迟 5 s；
Gloves of Haste 18 %（Liquipedia 种族页说 20 %）；
Circlet 200 g。
*野怪：* Sleep 不上英雄、8 s、10 s、100；
Enforcer 和 Bandit Lord 失去 Shadowmeld、
Enforcer 600；
Dark Troll High Priest Abolish Magic；
Rogue Wizard 睡；Rune of Speed 20 s；
Infernal Machine 200；
野怪 Mana Burn 50；
野怪 Force of Nature 2 换 100；
Sea Giant Pulverize 30/15；
野怪 Cripple 20 s、125；
Centaur Archer、Impaler（400 HP）、
Sorcerer Medium 护甲。

**2.0.2** ——
*人族：* **Orb of Slow 取代 Orb of Fire**
（325 g、+5、25 % / 英雄 10 %、
−25 % 攻击 −55 % 移动、10/5 s；
新 id `AIno`、`Bson`）；
Flame Strike 125；Siphon Mana 700 射程；
Banish 4/2/0 s；Holy Light 5.5 s；
Devotion Aura 2/3.5/5；
Militia 护甲 3；
Defend 50 % piercing、25 % 偏折、
125/75、40 s；Slow 45 s；
Invisibility 400 射程；Heal 350 射程；
Flying Machine 375；
Dragonhawk 和 Cloud 不需 Arcane Vault。
*兽族：* Orb of Lightning 对召唤物 200；
Mirror Image 5 s；Great Hall 135 s；
Wind Rider 3 级、Envenomed Spears 3/tick、
310 速度；守卫魔法免疫；
Sentry Ward 1200 视野、50 HP；
Stasis Trap 25 HP、350、4/2 s；
Healing Ward 25 s、450；
**Tauren Resistant Skin、300/100**。
*暗夜：* Orb of Venom 8/tick；
Keeper Str 成长 2.0；
Treant 冷却 1.65；**Wisp 木材循环 7 s**；
Huntress 340；
**Moon Glaive 让 Huntress 变 Heavy 护甲**、
125/175、60 s；
Chimaera 270；Vorpal Blades +10。
*不死：* Wand of Negation 4 充能、
单体、对召唤物 200；
Ritual Dagger 75 g、1 充能、治疗 200；
Frost Nova 700 射程；
Carrion Swarm 75/135/200；
Nerubian Tower 1.15；Burrow 30 s；
Gargoyle 350；Cripple 90；
Anti-magic Shell 300；
死亡云无碰撞；
**Frost Wyrm 375 射程、splash 打空**。
*中立：* Rain of Fire 800 射程；
Life Drain 可上盟友。
*物品：* Sentry 和 Healing Wards 魔法免疫
（2 充能、25 s、450）；
Ring of Protection +4 出、+3 回到 125 g；
**Backpack 不需要什么**；
Orb of Darkness 满 Dark Minions；
Janggo/Doom-Horn 7.5 %。
*野怪：* 大 pass
（Poison Treants、Spitting Spider Medium 350、
Giant Spider 500、Satyr Hellcaller 8 级、
Giant Wolf 延迟 440、Shadowdancer 190 g、
野怪 Immolation 5、Roots 6/3、
许多施法者 cast time 0.599、
十来个野怪属性改动）。
*引擎：* **Defense Type Change 升级改护甲类型**。
**2.0.2 (22796)** —— Siphon Mana 25、8 s；
Ultravision 45 s；Sentinel 120 s；
Ritual Dagger 补货 75 s；
Infernal/Fire 的 permanent Immolation 回到 10；
Life Drain 忽略施法者抗性。

**2.0.3** ——
*通用：* 地面 splash 打 Wards；
**Piercing 对 Heavy 90 %**
（`DamageBonusPierce`、Heavy 列 —— 推断）；
**法球效果在自动索敌上触发（引擎）**。
*人族：* Bash 带法球可眩晕魔法免疫空中。
*暗夜：* Wisp 循环 7.5 s；Archer 275；
Hippogryph Rider 800；
拾取/上骑冷却 5 s；
Huntress 月刃不从建筑弹（新 `Amgi`）；
Moon Glaive 50 s。
*不死：* Animate Dead 保留技能（新 `AUa2`）；
Frost Nova 750；Prioritize 对组修复。
*中立：* Cleave 打 Wards；
Drain Life 自伤 Universal
（蓝有争议 —— 见下）；
Pocket Factory 4.5/4/3.5/3 s；
Cluster Rockets 200/250/300；
Breath of Fire 80/130/180、
上限 600/900/1200、宽 175、
灼烧 10/15/25；
3 级 Skeletal Orc 失去 Vampiric Aura 和 Death Coil。
**2.0.3 (23101)** —— Ghoul 伤害 9；
Drain Life 不能以自己为目标。

**2.0.4** —— Rifleman 1.4；
Sorceress/Priest Master Training 60 s；
Water Elemental 2 级 30；
Shaman/Witch Doctor/Spirit Walker
Master Training 60 s；
**Healing Salve 40 s**（总量相同）；
Druid of the Talon Master Training 60 s；
Glaive Thrower 42 s；
Ghoul 在 1.35 是 10；
Banshee Master Training 60 s；
**Wand of Negation 120 g、3 充能、5 s**；
Frost Wyrm 60 s、英雄 4 s；
Abolish Magic 对召唤物 150；
Troll Shadow Priest 延迟 180；
Breath of Fire 起始宽 90；
Beastmaster、Tinker、Pit Lord +2 Str；
Life Drain 30 蓝、600 施法、700 系绳。

### 来源不一致处

- 1.35.0 Immolation：
  Liquipedia 主页混了发布和 1.35.0a 的值；
  官方发布值在上面。
- 1.36.2 Gloves of Haste：
  官方 18 %、
  Liquipedia 种族页 20 %。
- Drain Life 蓝：
  2.0.3 PTR 说 50 → 25、
  2.0.4 说明说 35 → 30。
  2.0.3 究竟发了什么未确认。
- 2.0.3 最终说明帖被 2.0.4 的覆盖；
  Liquipedia 的 2.0.4 链接指向
  2.0.3 的 build-23101 帖。
- 存在未记载改动
  （1.32.0 的 Necromancer 回退、
  1.36.2 的 Nature's Blessing 和
  Tranquility）
  —— 散文不是完整账目。

## 流水线

议题 #160 上选定：
**铺在安装自己文件上的一层**（方案 A）、
补丁按说明**手工写成 JSON**、
游戏**总在最新 release**、
以及一个读真实构建的表
来核对转写的工具。

```
 src/patches/data/<version>.json      一个 release，用游戏自己的说法（文件、行、列、值）
          │  src/patches/index.ts     链：顺序、等级、denylist、`patchAtLeast`
          ▼
 PatchDataSource (src/vfs/patch.ts)   把被碰到的表重写一次、提供我们自己的图标
          ▼
 EditionDataSource (src/vfs/edition.ts)   挑数据集；只有活 melee 角被补丁
          ▼
 每个读者，不变 —— 注册表、viewer 的 SLK、tooltip、热键、Blizzard.j
```

**为什么是一层、而非 object-editor 覆盖。**
一张地图的对象编辑
（`applyMap*Data`）
到达五个注册表、别处不到；
被打补丁的表还被 viewer 自己的
`UnitData.slk`/`ItemData.slk` 拷贝、
tooltip 编排器和热键目录读。
在它们全体之下重写文件
是 everybody 本就走的唯一一道门
—— 与 edition 覆盖所用的同一道
—— 于是没有读者需要知道补丁存在。

**从数据里落出的规则：**

- **只有活 melee 角。**
  `PatchDataSource` 坐在 edition 覆盖**之下**：
  一个战役章节的 `Custom_V1\…` 路径
  和《混乱之治》的 `Melee_V0\…` 路径
  永不匹配一份补丁的 `Units\…` 路径，
  且对一个没有孪生的文件也问 `dataSetFolder()`。
  `MISC_GAME` 被编译进去，
  于是 `miscGame()` 在同一角
  向链要同样的行
  （`patchedMiscGame`）
  —— 这正是 1.35.0 的
  `ReviveTimeFactor`
  和 2.0.3 的 Piercing-vs-Heavy
  到达 sim 的方式。
- **仅 1.30.4 存储**（vfs/loader.ts）。
  值是针对 1.30.4 陈述的；
  一个 MPQ 时代安装更老。
- **总是最新。**
  `setPatchLevel()` 把链回滚到任一 release、
  仅供开发者
  —— 测试、`?dev&patch=1.32.10`
  —— 玩家够不到任何东西。
- **无暴雪文本。**
  一个值是一个数、一个 id、
  一条路径或我们自己的词。
  一个 tooltip 拼出的数
  用一次替换修正
  （`{"replace": [["300", "150"]]}`）、
  在玩家自己的文件里运行时做，
  而一个**新**对象的名字和 tooltip 是我们的。
- **我们自己的美术。**
  补丁所加、带 1.30.4 安装所缺美术的对象
  带 OpenWar3 自己的图标
  （`src/patches/art/*.png`，
  Ritual Dagger 和 Sundering Blades），
  由 `node tools/patch-art.mjs` 转成 BLP
  并在后来游戏所用的路径上提供
  —— `BTNSacrificialDagger.blp`、
  `BTNSunderingBlades.blp`、
  `PASBTNSunderingBlades.blp`
  —— 于是一张由更晚编辑器保存、
  点名它们的地图能找到它们。
- **Forsaken Paladin 按名字被拒**
  （`DENIED_IDS`、`DENIED_WORDS`）；
  `pnpm patches:check` 对任何提及失败，
  且链会丢掉一条以他 id 键控的行，
  即便一条溜了进来。

## 拿游戏核对一次转写

`pnpm patches:check` 证明每个 release **APPLIES**：
每个文件、行、列、`$base` 和替换
对照 1.30.4 加它之前的 release 都能解析，
且重写本身在全部 64 张 `Units\` 表上无损。

`tools/patch-extract.mjs` 证明值是**对的**。
它读一个真实构建的数据表
—— 从暴雪的 CDN（`--cdn`）
或磁盘上任意 1.30+ CASC 安装
（`--install <folder>`，
1.30 的 `War3.mpq:` 布局
或 1.32+ 的 `War3.w3mod:` 树）
—— 以 1.30.4 的布局放进
`.cdn-cache/extract/<version>/`，
随后 `--diff` 拿它与安装比、
`--verify` 拿**我们的链**应用到安装比。

**CDN 只留当前构建。**
从 1.30.0 到 2.0.4 的每个 build config
都答 404
（1.30.4 安装自己的
`7c45731c…` 在内），
于是 CDN 只能服务 LIVE 构建和 PTR、
别无其他。
那仍是要紧的那次核对：
live 构建是 3.0.0，
而 3.0.0 除我们忽略的英雄外
没改 melee 平衡，
于是它的 melee 表
恰是我们的链必须 **END** 之处。
对它 `--verify`
只剩三类行
—— 一条我们没转写的说明、
一个我们弄错的值、
或一次说明从未提及的改动。
一个中间 release 只能从某人对它的
安装（`--install`）以同样方式核对。

diff 比的是**表**、不是文件，
并略去 1.32 重构**挪动**而非改动的：
只有一侧 SLK 有的一列
（`stockInitial`、`DataK`–`DataT`）、
较新构建在每行清空的一列
（美术与音效去了 `*Skin.txt`）、
以及一条没东西指向的新行
（Reforged 的战役对象）。
除 `--strings` 外 tooltip 措辞被略去。

## 核对每个 release，不只核对终点

live 构建只证明链在**哪里 END**。
证明沿途每个 release 的
是一个 **CHECKPOINT**
—— 一个已知等级上真实构建的表
—— 而 `tools/patch-audit.mjs`
一次对它们全体走链：
对一个 release 改的每个单元格
它打印前后值，
并当一个在该 release 或其后
（中间无更晚编辑）的 checkpoint
持有别的东西时 **FLAG** 它。
`.cdn-cache/audit/<release>.txt`
是一个 release 的工作表：
说明、随后它挪动的每个单元格。
另一个方向
—— 一个 checkpoint 里
**没有**任何 release 做出的改动
—— 是
`patch-extract.mjs --verify <checkpoint> --level <release>`。

暴雪的 CDN 只服务 live 构建，
于是中间 checkpoints 是社区提交到 GitHub 的拷贝、
各在 `tools/patch-checkpoints.mjs` 里
钉到其 commit
（它把它们取进 `.cdn-cache/extract/`、
gitignored，
并逐字节复现它们）：

| checkpoint | 等级 | 来源 | 版本怎么知道 |
|---|---|---|---|
| install | 1.30.4 | `Warcraft III/ExtractedData/merged/` | `.build.info` |
| `1.31.1-community` | 1.31.1（对表 = 1.31.0） | sumneko/w3x2lni `data/zhCN-1.31.1` | 文件夹名 |
| `1.32.1-community`、`1.32.5-community` | 1.32.0 | sumneko/w3x2lni history | 文件夹名 |
| `1.32.7-community`、`1.32.8-w3x2lni` | 1.32.7、1.32.8 | sumneko/w3x2lni history | 文件夹名 |
| `1.32.9-community` | 1.32.9 | flowtsohg/war3-objectdata | 对链的指纹 |
| `1.32.10-community` | 1.32.10（或 1.33/1.34 —— 无表不同） | rhazarian/warpack | 指纹 |
| `2.0.2-community` | 2.0.2（build 22692） | rhazarian/warpack | 指纹 + commit 日期 |
| `2.0.3-community` | 2.0.3 | rhazarian/warpack | commit message |
| `2.0.4-community` | 2.0.4 | tdauth/wowr + voces/wc3data，彼此逐字节相同 | 指纹 |
| `2.0.4.23745` | **2.0.4，零售** —— 链的终点 | 磁盘上一个 Reforged 安装（`patch-extract.mjs --install <folder>`） | 其 `.build.info`；压过上面每份拷贝 |
| `3.0.0.24268-retail` | 3.0.0（= 2.0.4 平衡） | 暴雪 CDN（`patch-extract.mjs --cdn`） | CDN |

**任何地方都没找到 1.35.x 或 1.36.x 的拷贝**，
于是那六个 release 只对照说明
和下一个 checkpoint（2.0.2）核对。
w3x2lni 拷贝带中文字符串；
反正按规则文本从不比较
—— 我们的是我们的。

读 checkpoint 时两个坑，
都让正确的行看起来错：
那些拷贝以 LF 行尾、
或最后一行一个裸 `\r` 保存 TXT，
而 mdx-m3-viewer 的 `IniFile`
只按 `\r\n` 切、
其 `.*$` 在一个 `\r` 处停
—— 于是整个文件、或它最后一个键读作缺席。
抓取和两个工具都归一化行尾。

### review 改了什么

随后每个 release 都被一个**没写过它**的 agent
逐行对照官方说明与 Liquipedia 复审，
以 audit 工作表和 checkpoints 为证据。
数据以读多少说明都做不到的方式
更正了转写：

- **是新物品、不是重做过的。**
  1.31.0 没重做 Orb of Fire
  或 Warsong Battle Drums：
  它加了 `ofr2` "Orb of Fire v2"
  （在 `AIf2` 上）和 `war2`
  （一个 War Drums 光环、`AIwd`），
  并把原件从商店和掉落里拿走、
  留给自定义地图
  —— 而 1.32.0 对 Potion of Divinity
  （`pdi2`、`AIvg`）做了同样的事。
  Ritual Dagger 从 1.31 起
  在它再生的行 `AIg2` 上、
  从不在它旁边被创建的瞬时 `AIdg` 上。
- **说明是错的。**
  Castle 在 1.36.1 之前给 12 人口
  （"from 14"）；
  Cripple 的 1.31 伤害削减是 0.25
  （"35 %"）；
  Life Drain 在 2.0.3 花 25、
  在 2.0.3.23101 又 35。
- **未公告的改动，
  如今由其周围的表定日期。**
  Militia 的 230 HP
  和 Siege Engine 的等级
  （1.32.9、1.32.10 回到 3）、
  Frost Wyrm 带图标的 Frost Attack
  （1.32.1 进、
  在塔的代码上直到 1.32.7）、
  暗夜 Shipyard 的 Transport Ship
  和一个雇佣兵按钮布局（1.32.1）、
  Mana Flare 的关闭开关（到 2.0.2）。
- **未记载改动被放在 checkpoints 夹住它们之处**：
  每条 `"source": "undocumented"` 说明
  如今说哪些表显示它、哪些不显示。

### checkpoints 仍刻意不一致的

- **live 构建，3.0.0 自己改的四个单元格**
  —— `ACd2 DataB1`
  （野怪 Abolish Magic 对召唤物）、
  `ANbf Area4`、`ANdr Cost4`
  （未用的第四级）
  和 Plague Ward 光环的 `Requires`。
  一份**零售** 2.0.4.23745 安装
  自己的表
  （`patch-extract.mjs --install`、
  `2.0.4.23745` checkpoint）
  在四者上都与链一致，
  于是它们是 3.0.0 的、超出范围。
- **Cloak of Shadows 的白天图标**
  —— 游戏点名
  `BTNAmbushDay.blp`，
  一个 1.30.4 安装没有，
  于是我们的穿 Shadowmeld 自己的
  `BTNAmbush.blp`（议题 #202）：
  按钮**就是** Hide、
  在卡上 Hide 的位置，
  而斗篷的图标在那儿读起来像一个不同技能。

## 链现状

二十一份文件、
每个改过一张表的 release 一份：
`1.31.0`、
`1.32.0`（未记载的 Necromancer 回退
和 Ritual Dagger 挪到再生）、
`1.32.5`
（一条新 `MiscGame.txt` 行、
`ShowHideUnitsInTransport`）、
`1.32.6`、`1.32.7`、`1.32.8`、
`1.32.9`、`1.32.10`、
`1.35.0`、`1.35.0.20063`、
`1.36.0`、`1.36.0.20214`、
`1.36.1`、`1.36.2`、
`1.36.2.21214`、
`1.36.2.21228`、`2.0.2`、
`2.0.2.22796`、`2.0.3`、
`2.0.3.23101`、`2.0.4`。
1.31.1、1.32.1–1.32.4、
1.33.0、1.34.0、
2.0.0、2.0.1 和 2.0.4 hotfix 构建
不改任何 melee 表、没有文件。

**说明与游戏不一致处，游戏赢**
（AGENTS.md 的规则），
且每个这样的改动在其 `note` 里说明：
Ritual Dagger 的 1.31 冷却
无论说明怎么说都是 20 s、
Sundering Blades 在 1.36.2 后
仍要 Lumber Mill、
Gloves of Haste 是 18 %。
一次说明从未提及、
但 live 表显示的改动
以 `"source": "undocumented"`
记在它所属的 release 里
—— 或没什么说哪个时，
记在 2.0.4 并带一条说明。
那只对一次 **ROLLBACK** 要紧；
在最新等级，链就是游戏。

**对 3.0.0 `--verify` 仍报告什么，
以及为何一样都不应用：**

- **布局与呈现**
  —— 附着点、导弹弧、
  HD 美术路径、
  destructable 和 meta 表、
  仅编辑器列、
  `*Skin.txt` 移动、
  tooltip 改写。
- **3.0.0 自己的内容**
  —— Forsaken Paladin
  （Tavern、`[HERO] DependencyOr`）、
  Definitive Edition 天赋与装备
  （`ATal`、`AHsw`、`AHap`、`AHmc`、
  `AUwc`、`AIs2` 物品），
  以及 3.0.0 和 3.0.1
  加进 `MiscGame.txt` 的引擎设置
  （议题 #444）：
  `AICallForHelp` 900、
  `BaseMeleeCritDamage`/
  `BaseSpellCritDamage` 150，
  和 3.0.1 的
  `IllusionsGetHealingBonus`、
  `IllusionsGetMagicResist`
  和 `CanInterruptByZeroDurationBuffs`、
  全是 1。
  六者都在 `MISC_ENGINE`
  （src/data/gameplayConstants.ts）里、
  经 `engineNum` 读，
  好让一张地图自己的 war3mapMisc.txt
  够到它们，
  且没有一个需要链行。
  两个命名了引擎一直有的行为
  且被 **WIRED**：
  `AICallForHelp`
  —— "a gameplay constant for AI call for help
  range"、3.0.0 的说明
  —— 是一个 **COMPUTER** 座位
  被攻击的单位叫其闲置单位进来的距离
  （`callForHelp`，
  对人的 600），
  而 `CanInterruptByZeroDurationBuffs`
  是一个其 **OFF** 位置才是新东西的开关
  （"upon disabling any buffs added with
  zero duration no longer interrupt channels"、
  3.0.1 的说明），
  于是一个零时长 buff 如今
  打断它所落上的 channel
  （`applyBuffInternal`）。
  它们的 melee 值是引擎自己的
  （每个冻结数据集里也是 900；1），
  于是一条链行什么都不会改。
  另外四个属于 Definitive Edition 的
  crit / 治疗 / 魔抗 **STATS**，
  这个引擎没有：
  声明了、
  列在 `MISC_UNREAD`、
  没有任何东西读
  （Critical Strike 带自己的乘数、
  `DataB`）。
- **未用的技能等级**
  —— 一个三级英雄技能上的第四级
  （`AHtc DataE4`、`ANso DataA4`，…）：
  没有东西能到达的数据。
- **升级显示图标**
  如今**在**链里
  （1.32.0、十五个 `APai` 徽章、
  由 `rlev` 分级），
  其 PASBTN 美术在挂载时派生
  （docs/icons.md）。
- **两次没有行为跟在后面的代码交换**
  —— Moon Glaive 的行挪到代码 `Aaab`
  （弹跳是武器槽的 `targCount`、
  不是技能的
  —— docs/artillery.md）
  和 `[utod] Researches`，
  后者 1.30.4 用两行陈述、
  而科技树本就 union 它们。

## 新 base code，以及引擎拿它们做什么

一个较晚补丁引入的 code
在引擎认识它之前是惰性的
—— 一个单位**只**带着
code 在 `KNOWN_ABILITIES` 里的技能生成
（`RtsController.buildInitialAbilities`），
这正是 Knight 最初从 Barracks 出来
没有 Sundering Blades、
而每个数据检查都通过的原因。
`tools/tests/patch-effects-test.cjs`
对每个要紧的 code 断言这点。

| code | 行 | 状态 |
|---|---|---|
| `Aaab` | Sundering Blades `Ahsb` | 完成 —— `SimWorld.armorClassBonus`、DataB × DataC 所点名的护甲类别、门控在 `Rhsb` |
| `AIdg` | Ritual Dagger `AIdg`/`AIg2` | 完成 —— 献祭、随后按其自己的 Dur1 瞬时或倾倒治疗（`applyItemAbility`） |
| `Aosl` | Orb of Slow 的 `AIno` | 完成 —— Slow 的 handler（Sorceress 的行形状） |
| `Aprg` | Wand of Negation `AIpw` | 已实现（Purge） |
| `AUa2` | Animate Dead (New) | 在 SLK 边界折到 `AUan` 上（`LATER_CODE_TWINS`）；保留技能是一个引擎条目 |
| `Afra`→`Afrb` | Frost Attack (New) `Afrc` | 已实现（塔的代码直到 1.32.7、此后 Frost Breath 的） |
| `Aakb` | Warsong Battle Drums v2 `AIwd`（物品 `war2`） | 已实现（Kodo 的 War Drums 光环，被带着） |
| `AIvu` | Potion of Divinity v2 `AIvg`（物品 `pdi2`） | 已做 —— 无敌药水；它们新的 DataA 是在此之上的法术免疫（`case "AIvu"`，tools/items-lab B 233） |
| `Amgi` | Glaive Bounce Filter（Huntress） | 已实现 —— 一次弹跳既不**去**也不**从**的种类（`SimWorld.bounceFilter`） |
| `Aatp` | Prioritize（Gargoyle，1.32.9） | 已实现 —— 一个自动施法 stance：除非另有指令否则飞行优先（`SimWorld.prioritizesAir`） |
| `AIhu`、`Auuf` | Orb of Fire v2、Incite Unholy Frenzy | 未实现 —— 在 2.0.4 两者都不用 |

每个别的行为改动
都是其 release 里一个
`implemented: false` 的 `engine` 条目
—— `patchAtLeast()` 的待办清单。

## 仍要画的美术

链所加的每个对象
都复用一个 1.30.4 安装已有的图标，
除下面这些。
我们自己的版本放在
`src/patches/art/`
游戏所用的文件名下
（随后 `node tools/patch-art.mjs`），
恰如 Ritual Dagger 的和
Sundering Blades 所做
—— 一张更晚编辑器的地图
点名那条路径于是找到我们的。
暴雪原图只是画它们的**参考**：
一个 Reforged 安装把它的 SD 图标
作为 `.dds` 留在
`War3.w3mod:ReplaceableTextures\…` 下，
可用 CASC reader 读，
且它们的任何东西都不被提交。

| 给 | 文件 | 状态 |
|---|---|---|
| Gargoyle Prioritize（`Aatp`，1.32.9）—— 开 / 关 | `BTNAirAttackOn`、`BTNAirAttackOff` + `DISBTN…` 孪生 | **完成** —— 我们的、在 `src/patches/art/`；按钮坐在 Patrol 右（1,1） |
| 升级指示被动、1.32.0 起在游戏里 | `PASBTNDwarvenLongRifle`、`…AnimalWarTraining`、`…Berserk`，…（十六个）+ `DISPASBTN…` 孪生 | **没画 —— 派生**：各是其 1.30.4 `BTN` 去掉倒角（docs/icons.md）、挂载时计算；徽章在链里（1.32.0） |

没有剩下要画的了。
一个 PASBTN 由其 BTN 派生、
而 DISPASBTN **就是**其 DISBTN，
于是一个较晚补丁的被动徽章
只要它的命令图标附带
就永不需要我们的美术
—— 而一个既找不到也派不出的图标
被画成一块平涂品红方块
（docs/icons.md）。
