# 版本 —— 《混乱之治》与《冰封王座》

[English](../editions.md) | 简体中文

1.30.4 是一个能玩两个游戏的客户端。
主菜单带着那个开关，
而关于它几乎没有什么是我们的：
按钮、它的两枚徽记、
另一个游戏所读的每张表
和它所披的每件 glue 美术
都已经在安装里、按版本键控。
动 `src/data/edition.ts`、`src/vfs/edition.ts`、
任何读 `_V0`/`_V1` 键的东西，
或两个游戏之间有差异的常量之前，先读本文。

---

## 按钮

`UI\FrameDef\Glue\MainMenu.fdf`
在 Single Player 背景里声明
`GLUEBUTTON "EditionButton"`
—— Single Player 右边那个方块。
它的三个 backdrop 点名
`UI\Widgets\Glues\GlueScreen-ROC-EditionButton-{up,down,disabled}.blp`，
而安装附带三者全部的 `-TFT-` 孪生。
该文件是资料片的，
而在资料片的菜单上这个按钮戴的是
**《混乱之治》**徽记
—— 它显示按下去会把你**带去**哪里。
在《混乱之治》菜单上
`ui/fdfMainMenu.ts` 把三个 backdrop 指向 TFT 孪生。

按下它（`switchEdition`，`src/main.ts`）
让整个菜单穿过黑场
（`GlueManager.crossWorlds`）：
屏幕就地淡出、版本翻转、
3D 场景/面板/logo 按另一个游戏重载
（`MenuScene.reloadEdition`）、
glue 主题与风声互换（`GlueAudio.swapEdition`），
而新的主菜单在黑抬起时
带着自己 chrome 的 Birth 到达。
选择被记住（localStorage 的 `openwar3.edition`）。

## 开关改什么，以及每块在哪被读

### 1. 对象表 —— 一层数据集，铺在活路径之上

一个 1.30.4 存储在往下一层文件夹里
另存了**三**份完整的对象表副本，
路径相同、位于 `Melee_V0\`、
`Custom_V1\` 和 `Custom_V0\` 下。
它们是一个 2×2，而活路径是第四个角：

|  | 《冰封王座》 | 《混乱之治》 |
|---|---|---|
| **对战地图** | 活的 `Units\*`（没有 `Melee_V1\`） | `Melee_V0\` |
| **其他任何** | `Custom_V1\` | `Custom_V0\` |

每个文件夹带同一套：

| 孪生 | 是什么 |
|---|---|
| `<set>\Units\*`（85 个文件） | 每张单位/技能/升级/物品表 —— RoC 的是 469 行 UnitBalance，对资料片的 837，没有第四英雄、没有商店、没有酒馆 |
| `<set>\Scripts\{human,orc,undead,elf}.ai` + `*.pld` | 该数据集自己的对战 AI 脚本（V0 的与 V1 是不同代码库） |
| `<set>\UI\Framedef\InfoPanelStrings.fdf` | 描述该数据集伤害表的护甲提示 |

`EditionDataSource`（`src/vfs/edition.ts`）
是整条规则：**一个在 `dataSetFolder()` 所点名的
文件夹下有孪生的路径，读那个孪生。**
它在 `loadProfile`
—— 每份安装所过的唯一一道门
—— 处包住两种存储，
并在**每次查找**时问两个开关
—— 于是在切换**之前**解析过某张表的东西
仍持有另一套的副本。
一局对局 freshly 建表
（`MapViewerScene.syncDataSet`，
在脚下的数据集变了时重读五个注册表）；
两个活过一局的模块级缓存
（`mapBrowser` 的单位注册表、
热键编辑器的目录）
在 `onEditionChange` 上丢掉自己，
而**两个**开关都会触发它。

**为什么是两根轴。** 版本是显然的那根
—— 见下面护甲类别计数。
地图**种类**是容易漏的那根，
且不是表面文章：
对战数据集带着 1.29+ 所做的平衡补丁，
而自定义数据集冻结在各游戏发行时，
于是同一个单位在你打哪种地图时是两个单位。

| | 对战（最新） | 自定义（发行时） |
|---|---|---|
| Knight | 835 | 800 |
| Troll Headhunter | 375 | 350 |
| Archer | 260 | 310 |
| Flying Machine | 250 | 175 |
| **Grunt，《混乱之治》** | **700** | **680** |

资料片两套之间仅血量就有 70 个单位不同。
Grunt 是发现这件事的那一行：
Scourge of Lordaeron 里一个 Grunt
在参考客户端有 680 血、
而我们这里是 700，
因为一个战役章节是 **CUSTOM** 地图、
而除 `Custom_V0` 外每个数据集都说 700。

地图种类取自 w3i 的 melee 标志
（`world/mapKind.ts`），
与整个客户端本就用来
对一张地图自己的触发器裁定 melee 规则的
是同一个 bit；
`startGame` 在读地图任何一个字节之前设它，
`exitToMenu` 把它放回 melee，
好让外壳自己的表读取
（地图预览、热键卡、tooltip）
描述普通游戏。

一个 MPQ 时代的安装没有那三个文件夹，
于是它全程读同样的表。

**它挪动多少，正是它被测试而非假定的理由。**
两个游戏不是彼此的换皮：
**它们共有的 468 个单位里 232 个改变了
护甲类别**，
而据以读那些类别的伤害表随之改变。
一个 Footman 在《混乱之治》是 Medium、
在资料片是 Heavy；
一个 Raider 是 Light/0 对 Medium/1；
一个 Wind Rider 反过来、Heavy 对 Light；
一个 Knight 打 19+2d5 对 28+2d5。
读错数据集什么都不会坏
—— 只是每场战斗都被悄悄按另一个游戏平衡了。
`tools/tests/sim-edition-data-test.cjs` 拿安装钉住整条链：
覆盖层本身
（含 `UI\FrameDef\InfoPanelStrings.fdf` 的孪生，
它归档在文件夹的一种**不同拼写**下
—— `Melee_V0\UI\Framedef\`
—— 于是查找必须折叠大小写）、
`loadUnitRegistry` 由此构造的行，
以及据以给那些行分级的 `damageMultiplier`。

**开关在查找处被读，这是承重的**，
因为菜单是在一份已挂载的安装上翻版本：
一个在资料片上构造的 `EditionDataSource`
必须在按钮按下的那一刻
开始用《混乱之治》的表作答。
往上一层同理
—— viewer 的基础 SLK blob url 是**按对局**构造的
（`MapViewerScene.create`），
所以它们也是当前版本的。

**一张原生地图陈述种类、不陈述数据集。**
一张《混乱之治》地图的 w3i 是 version 18、
完全不带 "Game Data Set" 字段
（Human01 的 flags 是 `0x1C69`
—— 无 melee bit、无 dataset 字）。
一张 TFT（v25）w3i 有一个
—— 加载屏副标题之后的那个 int，
World Editor 的 Map Options → "Game Data Set"：
0 Default（按地图 melee 状态）、
1 Custom（TFT 1.07、RoC 1.01）、
2 Melee (Latest Patch)，
按 `UI\WorldEditStrings.txt` 所列顺序
—— 但每张原生地图都留成 Default
（0，或更老编辑器的 −1）。
所以对它们由引擎推导数据集，
而每张地图**确实**陈述的唯一一样是 melee bit
—— 正是上表所键控的。

**一张较新的地图可能陈述两半**（议题 #428）。
除 Game Data Set 外，
1.31+ 编辑器写一个 **Game Data Version**
（w3i v31+：0《混乱之治》、1《冰封王座》），
而 "Data Set + Data Version pick the balance tables"
—— Custom + RoC 读 `custom_v0`
—— 而两者都不设的地图保留 2×2
（Hive "Game & Editor — Facts Megathread" fact 67，
在 Reforged 3.0.x 上实测）。
`MapFormatProfile.dataSet`
（`statedDataSet`，src/compat/mapFormat.ts）读它们，
`setMapDataSet(kind, stated)` 把它们铺在
推导出的那个角之上：
此后 `mapDataSet()` 是表所来自的 **SET**，
而 `mapKind()` 仍是 melee 标志，
它仍裁定 melee 结局对自定义结局。
一个被陈述的 version 随之挪动对象表和
MiscGame 的行（`dataVersion()`），
从不挪动版本的引擎事实
（`VersionGet()`、人口上限、glue）。
安装 `Maps\Download` 里陈述了 set 的地图
全都陈述 Melee
—— 其中包括四张全随机英雄 "ATR" 对战地图中的三张，
它们按标志是自定义地图 ——
且每张由 1.31+ 编辑器保存的都陈述《冰封王座》。

安装在自己的字符串里说了同一件事：
`InfoPanelStrings.fdf` 保留一整套
后缀 **`_V0M`** 和 **`_V0C`**
—— 版本 0 的 Melee 与 Custom
—— 的护甲与伤害提示，
且它们不一致
（"Medium armor takes extra damage from Magic attacks"
对 "All attacks do full damage to Medium armor"）。
一个描述两者的文件，
是给一个会读两者的引擎的文件。

**有一列没活过覆盖层：**
`DestructableData.slk` 的 `selectable`
在 `Melee_V0\` 和 `Custom_V0\`
的全部 129 行上为 0
（资料片的表对同样 id 中的 27 个说 1：
每道门、板条箱、笼子）。
照字面读会让每个 RoC 门没有 sim 身体，
于是没东西能点或打破一个，
而 Exodus of the Horde 的
"You can attack gates to destroy them" 成了谎话
（议题 #226）。
所以一局 RoC 对局问 `Custom_V1\` 里同 id 的行；
那一列是可破坏物注册表跨开关借用的唯一一样东西。

**……还有一列把行取出去。**
Reign of Chaos 的 `AbilityData.slk` 和
`ItemData.slk` 是整张表，
仍列着资料片的行、标 `version` 1
（799 个技能里的 314 个、
226 个物品里的 95 个），
而它的卡片还点名其中五个：
`Adec` Dismount 在 Hippogryph Rider 上，
`ACfu` Frost Armor 在 Ice Troll High Priest
和 Rogue Wizard 上，
`Absk` Berserk 在两个战役兽人上。
原版这些全没有。
用一张触发器地图在
以 `-classic` 启动的 1.30.4 客户端上问过
（2026-12-25）：
95 个物品全被拒、其余 131 个造出来，
19 个标了记的技能里 19 个被拒、
另外 17 个里 17 个给了，
400 次随机里没出一件标记物品。
`rowInEdition`（`src/data/edition.ts`）
就是这条规则，两个加载器都问它。
`UpgradeData` 和 `DestructableData`
也有这一列，没被问。

### 2. `Units\MiscGame.txt` —— 被编译进去，所以重述

游戏性常量是
`src/data/gameplayConstants.ts` 里的字面量
（由 `pnpm data:verify` 核对），
VFS 覆盖层够不到它们。
`MISC_GAME_V0` 重述《混乱之治》副本
有分歧的那些行，
而 `pnpm data:verify` 拿
`Melee_V0\Units\MiscGame.txt` 核对它。

**这个文件也有两根轴，于是有第三块。**
`MISC_GAME_CUSTOM` 是一张 CUSTOM 地图的副本
就其与自己版本的 melee 副本有分歧的行所说的值，
而 `miscGame()` 先问地图种类、再问版本：

```
custom && key in MISC_GAME_CUSTOM  →  MISC_GAME_CUSTOM   （对两个版本的答案）
isRoc() && key in MISC_GAME_V0     →  MISC_GAME_V0
                                   →  MISC_GAME          （活文件：melee、资料片）
```

**一块服务两个版本，且这是被核对过的主张。**
在 `MISC_GAME` 所建模的行里，
凡某个自定义副本陈述得不同的，
`Custom_V0` 与 `Custom_V1` 都陈述得**相同**
—— 所以 `pnpm data:verify` 拿*两个*文件核对这块。
（两个自定义副本真正分歧的那些行
—— `CycloneStasis`、`MorphLandClosest`、
四个 `*Cluster` 行
—— 是 `MISC_GAME` 根本没建模的；
RoC 的自定义副本在那里是更老的快照。）
块里有三行：

| key | melee | custom | 做什么 |
|---|---|---|---|
| `DamageBonusSpells` | …,**0.70**,… | …,**0.75**,… | 对 HERO 护甲的法术。只有资料片的对战表说 0.70 |
| `AbolishMagicDispelSmart` | 1 | 0 | 自定义地图的 Abolish Magic 自动施法是**普通**驱散、会带走召唤物 |
| `UnitSaleAggroRange` | 600 | 0 | 自定义地图上从商店雇佣是无声的 —— 没有野怪听见 |

`DamageBonusSpells` 正是这块存在的原因：
一个按 melee 数字分级的战役章节，
悄悄给每个瞄向英雄的法术砍掉五个百分点。
`DAMAGE_TABLE_CUSTOM` 把它展开，
且没有第四张表
——《混乱之治》在它两份副本里
把全部五个 `DamageBonus*` 行陈述得相同，
于是一张 RoC 自定义地图按 `DAMAGE_TABLE_V0` 分级。

`ItemSaleAggroRange` 看着像属于这里、其实不：
`Custom_V0` 把它拼成
`ItemSaleAggroRanges`，带个 s，
而两份副本都说 0
—— 活文件说的也是 0。

**XP 规则只属于版本。**
`HeroFactorXP`、`GlobalExperience`、
`MaxLevelHeroesDrainExp` 和
`BuildingKillsGiveExp`
在一个版本的 melee 与自定义副本间完全相同，
于是一个章节按它版本的规则挣经验。

`pnpm data:verify` 还核对**形状**而不只是值：
对 `MISC_GAME` 建模、
而 `MISC_GAME_CUSTOM` *不*重述的每一行，
它断言自定义副本与自己版本的 melee 副本一致。
正是这项检查本会在第一时间抓到
`DamageBonusSpells`，
也是为什么后来补丁里出现的第四行
不可能悄无声息地通过。

sim 所读的那些：

| key | TFT | RoC | 读它的 |
|---|---|---|---|
| `DamageBonus*` | 1.0/1.5/1.0/0.7… | 1.5/1.0/1.0/0.5… | `damageTable()` / `damageMultiplier`（+ Computer+ 克制） |
| `HeroFactorXP` | 80,70,60,50,0 | 100 | `creepXpFactor` —— 野怪从不停止付费 |
| `GlobalExperience` | 1 | 0 | `awardKillXp` —— 射程内无英雄则无 XP |
| `MaxLevelHeroesDrainExp` | 1 | 0 | `awardKillXp` —— 满级英雄不是分享者 |
| `BuildingKillsGiveExp` | 0 | 1 | `awardKillXp` —— 夷平有赏 |

其余差异
（`MagicImmunesResist*`、`DefendDeflection`、
`Ensnare/WebIsMagic`、`MinUnitSpeed`、
`DisplayEnemyInventory`、唤醒系数）
覆盖的是 sim 在两个版本里都尚未建模的行为。

**人口上限是引擎的**、不是文件的：
资料片 100、《混乱之治》**90**
（`MISC_ENGINE.FoodCeiling_V0`、
`engineFoodCeiling()`）。

### 3. `common.j` 的 `VersionGet()`

从开关作答（`src/jass/natives/melee.ts`），
这正是 Blizzard.j 自己据以挑
`bj_MELEE_STARTING_GOLD_V0`/`LUMBER_V0`
（750/200 对 500/150）、
一次三英雄随机英雄抽取，
以及 `bj_MELEE_MAX_TWINKED_HEROES_V0` 的方式。
`VersionCompatible(VERSION_FROZEN_THRONE)`
在《混乱之治》上为 false。
`mapViewer.ts` 里无脚本的 melee 兜底
镜像同一对。

### 4. 每个带版本的 war3skins 键

`UI\war3skins.txt` 给键加 `_V0` 或 `_V1`
后缀（`skinVersionSuffix()`）：

| key | 用于 |
|---|---|
| `GlueSpriteLayerBackground/TopLeft/TopRight` | 菜单的 3D 场景与面板 chrome（`MenuScene.load`） |
| `MainMenuLogo` | logo |
| `GlueMusic`、`GlueScreenLoop` | 菜单主题与风声（`GlueAudio`） |
| `CampaignFile` | 战役索引 —— RoC 上是 `UI\CampaignStrings.txt` |
| `*Backdrop` | 每个战役的 3D 背景 |
| `Music`、`VictoryMusic`、`DefeatMusic` | 一个种族的游戏内播放列表 |

1.30.4 流式读 mp3，
而一个存储不必持有《混乱之治》的那些
—— 这个有 `War3XMainScreen.mp3`
却没有 `Mainscreen.mp3`。
两个音乐读取方都兜底到资料片的列表、
而非沉默。

菜单的**镜头**是每个场景自己的、
按真实客户端的 0.6 × 其 field，
其雾也是真实客户端的
（`TFT_SCENE_TUNING`、`ROC_SCENE_TUNING`；
两者都描过，docs/lighting.md）。

战役**背景**更是如此：
每个 RoC `*Campaign3D` 集都是一座小立体布景，
只建到它所为之创作的 4:3 画面那么宽。
于是一个更宽的屏幕在这些布景和这个菜单上
保持那个水平跨度、放弃高度
（`frameCameras`），
而不是给每个模型带一个拟合过的镜头：
镜头是模型自己的，
正如真实客户端所画（docs/lighting.md）。

### 5. 战役

`UI\CampaignStrings.txt` 在 1.30.4 上
与 `_exp` 是**同一格式**
（本仓库早先一条注记说相反 —— 它错了）：
一个五节的 `CampaignList`、
`MissionN` 行点名 `Maps\Campaign\*.w3m`。
其中四个节名也是资料片的
（`Human` 在一个文件里是
The Scourge of Lordaeron、
在另一个里是 Curse of the Blood Elves），
于是一个 RoC 战役的 key 带 `RoC.` 前缀
—— key 正是进度存于其下之名。
`pnpm campaign:test` 拿存储核对两份索引。

### 6. 地图与多人

`.w3x` 是资料片的地图格式，
而《混乱之治》从来打不开一个：
它的 Custom Game 和 LAN 界面只列 `.w3m`
（`main.ts` 的 `editionMaps()`）。
一个 LAN 房间带主机的 `edition`
（`RoomInfo.edition`，
由 `server/rooms.mjs` 原样传递），
而每个客户端只列自己版本的游戏
—— 两者读不同的表，
于是一场混合对局第一下就会 desync。
一个比该字段更老的中继不报 edition，
读作资料片。

### 7. 对战 AI

经典电脑玩**各**版本自己的脚本：
在《混乱之治》上一个座位跑
`Melee_V0\Scripts\*.ai`，
由版本 overlay 在活路径上供出，
在《冰封王座》上跑资料片的
`Scripts\*.ai`。两者都从安装里运行
（`src/ai/scriptAi.ts`）。
两者是同一个 common.ai 上的不同策略
—— 安装里没有
`Melee_V0\Scripts\common.ai`
—— 于是它们共用 captain 和建造循环；
docs/melee-ai.md 的 "Reign of Chaos" 列出差异。
两者仍丢掉任何 id 不被已加载科技树造出的
建造行（`AiPlayer.makeable`），
并从三个里抽英雄
（`PickMeleeHero`，common.ai 自己的
`VersionCompatible` 分支）。
Computer+ 没有 RoC 脚本可循：
它把每个种族表过一遍 `tableForEdition`
（`src/ai/plus/races.ts`），
后者移除科技树所缺、
并挪动那些 RoC `Requires`
把它们放到晚一级的单位。

## 已知缺口

- 计分界面用 `skinVersionSuffix()` 读
  `ScoreScreenVictory`/`VictoryMusic`/`DefeatMusic`，
  于是《混乱之治》拿到自己的 `_V0` 图；
  那条路径还没在 RoC 客户端上看过。
