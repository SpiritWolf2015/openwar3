# WC3 数据布局 —— 游戏把数据放在哪

[English](../wc3-data-formats.md) | 简体中文

Warcraft III（TFT）数据模型的一份野外指南：
哪些归档装什么、文件格式、
以及**某一样数据确切住在哪**
（目标标志、tooltip、名字、热键、图标、音效…）。
这里一切都对照 `Warcraft III/` 里的真实游戏数据核对过；
**游戏数据胜过任何参考**
（见 [`REFERENCES.md`](../REFERENCES.md)）。
消费每个文件的 OpenWar3 解析器就近注明。

下面的*路径*在每个版本上都一样
—— 这正是这份布局的要点。
字节物理上住在哪则不是：
1.30.4 把它们放在 CASC 内容存储里、
而非 MoPaQ 归档中。
动任何读它们的东西之前先读
[`casc.md`](../casc.md)。

## 归档

**1.30.4（目标）。** 三个虚拟归档，
在 CASC root 清单里被点名、
按**优先级从低到高**挂载。
`src/vfs/casc.ts` 的 `ARCHIVE_ORDER`：

| 归档 | 装着 | 注记 |
|---|---|---|
| `Deprecated.mpq` | 只有老自定义地图仍引用的美术 | 665 个文件；被一切覆盖 |
| `War3.mpq` | 一切共享的 —— RoC **和** TFT 数据、模型、贴图、特效音 | 1.30 合并了旧的 War3 + War3x 切分 |
| `<locale>-War3Local.mpq` | **本地化**内容 —— 单位语音、UI 字符串、过场、战役地图 | 每个安装一种 locale（`enUS`） |

**MPQ 时代的老安装（仍被挂载）。**
四个 MoPaQ 归档，同样的低者优先规则，
在 `src/vfs/profiles.ts`：

| 归档 | 装着 | 注记 |
|---|---|---|
| `War3.mpq` | 全部**《混乱之治》**数据、模型、贴图和基础音效 | RoC 单位/技能表 + PCM 语音 WAV |
| `War3x.mpq` | **《冰封王座》**模型、数据表、贴图、特效音 | TFT 新增的单位/技能/英雄住这里 |
| `War3xLocal.mpq` | TFT **本地化**内容 —— 单位**语音**、过场 | 按 locale（`enUS`） |
| `War3Patch.mpq` | 补丁归档 —— **覆盖**以上全部中的行/文件 | 最高优先级；总先查这里 |

一张给定的表（如 `AbilityData.slk`）
可能存在于若干归档；最后一个赢。
在 MPQ 安装上，
当某行/文件看着像缺了就探每个归档
—— 内部的 `(listfile)` 不完整，
但 `archive.has(path)` 可靠。
相比之下 CASC root 清单按构造是完整的。

**音频坑：** 每个 WAV 都以
**Huffman(+ADPCM)** 压缩存储。
`War3.mpq` 的 WAV 是 PCM、解码平凡；
**全部** `War3x`/`War3xLocal` WAV 是 Huffman，
需要一个专用解码器
（实现在
`patches/mdx-m3-viewer@5.12.0.patch` → `huffman.js`）。
见关于音频修复的 memory 注记。

## 文件格式

| 扩展名 | 格式 | 内容 |
|---|---|---|
| `.slk` | SYLK 电子表格（文本） | **数值**数据表（行 = 对象 id，列 = 字段）。行键不区分大小写。 |
| `.txt` | INI 式（`[ID]` 段） | 按种族的**美术 / 字符串**表（图标、按钮位置、名字、tooltip、热键）。 |
| `.mdx` | 二进制模型 | 单位、建筑、doodad、导弹、法术特效（`.mdl` 是文本形态；MPQ 附带 `.mdx`）。 |
| `.blp` | Blizzard 贴图 | 图标（`ReplaceableTextures\CommandButtons\BTN*.blp`）、皮肤、小地图（`war3mapMap.blp`）。 |
| `.wav` | Huffman+ADPCM 音频 | 语音、武器命中、UI 音。 |
| `.w3e/.doo/.w3i/…` | 地图分块 | 地形、摆放单位/doodad、地图信息（见下 Maps）。 |

解析器：SLK/TXT 经 `mdx-m3-viewer` 的
`MappedData`；
MDX/BLP/MPQ 经 `mdx-m3-viewer`；
由 `src/vfs/` 接线。

## 单位 —— 每个字段住在哪

一个单位的数据**散在若干张表里**，
全按 4 字符 rawcode 键控
（如 `hfoo`、`Hblm`）。
OpenWar3 在 `src/data/units.ts` 里合并它们：

| 数据 | 文件 | 关键字段 |
|---|---|---|
| 种族、移动、寻路 | `Units\UnitData.slk` | `race`、`movetp`、`moveheight`、`turnrate`、`pathTex` |
| HP / 蓝 / 成本 / 属性 / 碰撞 | `Units\UnitBalance.slk` | `hp`、`manaN`、`goldcost`、`lumbercost`、`fused`/`fmade`（人口）、`bldtm`、`STR`/`AGI`/`INT`、`primary`、`def`、`collision`、`realhp`/`realm`/`realdef`（预算好的英雄 1 级属性）、`level` |
| 攻击 | `Units\UnitWeapons.slk` | `dmgplus1`、`dice1`/`sides1`、`cool1`、`rangeN1`、`weapTp1`、`atkType1` |
| 模型、音效集、命中音、缩放 | `Units\UnitUI.slk` | `file`（模型路径）、`unitSound`（**音效集标签**）、`weap1`/`weap2`（命中/伐木音）、`armor`（被击材质）、`scale` |
| **名字、tooltip、热键** | 按种族 `Units\<Race>UnitStrings.txt` | `Name`、`Ubertip`（tooltip）、`Hotkey` |
| **图标、格位置、导弹美术** | 按种族 `Units\<Race>UnitFunc.txt` | `art`（BLP 图标）、`buttonpos`（`col,row`）、`missileart`、`missilespeed` |
| 授予的技能 | `Units\UnitAbilities.slk` | `abilList`（固有）、`heroAbilList`（可学、按槽顺序）、`auto`（默认自动施法） |

按种族文件对
`Human`、`Orc`、`Undead`、
`NightElf`、`Neutral`、`Campaign`
都有 —— OpenWar3 把六份各装进
一个合并的 `MappedData`（strings 与 funcs 各一）。

**分层怪癖：** 单位 `collision`
在资料片/补丁里住在 `UnitBalance.slk`、
在 RoC 基础里住在 `UnitData.slk`
—— 两者都读。
英雄显示的 1 级属性来自预算好的
`realhp`/`realm`/`realdef`
（基础 + 属性贡献），
而非原始 `hp`/`manaN`/`def`。

## 技能 —— 每个字段住在哪

在 `src/data/abilities.ts` 合并。
关键字段是 **`code`**
—— 一个对象所派生自的基础技能；
sim 按 `code` 派发行为，
于是一个自定义地图别名
（`A000`，`code=AHtb`）跑同样的逻辑。
全部按技能 id 键控。

| 数据 | 文件 | 关键字段 |
|---|---|---|
| 数字（逐等级） | `Units\AbilityData.slk` | `cost1..`、`cool1..`（冷却）、`dur1../herodur1..`、`rng1..`（施法射程）、`area1..`、`cast1..`、`dataa1..datai1`（按技能载荷）、`buffid1..`、`unitid1..`（召唤）、**`targs1`**（Targets Allowed —— 见下）、`hero`（可学）、`levels`、`reqLevel`/`levelSkip` |
| **名字、逐等级 tooltip、热键** | 按种族 `Units\<Race>AbilityStrings.txt` | `Name`、`Tip`/`Ubertip`（逐 rank）、`Hotkey` |
| **图标、特效美术、施法动画、格位** | 按种族 `Units\<Race>AbilityFunc.txt` | `Art`（图标）、`Missileart`/`Targetart`/`Casterart`/`Specialart`/`Areaart`（effect 模型）、`animnames`（施法者动画标签）、`buttonpos`、`researchbuttonpos` |
| **闪电特效** | 按种族 `Units\<Race>AbilityFunc.txt` → `Splats\LightningData.slk` | `LightningEffect=CLPB,CLSB` —— 一个技能在施法者与目标之间绷起的闪电 id。这些**不是模型**；见 [`spell-fx.md`](../spell-fx.md) |

一个法术的美术分五种独立风味
—— effect 模型、buff 美术、
闪电丝带、ubersplat 和音效
—— 各有自己的表和自己的寿命。
**[`spell-fx.md`](../spell-fx.md)
是"哪个是哪个"的地图**；
在找缺失特效之前读它，
因为五种里有两种没有模型可找。

### `targs1` —— Targets Allowed（目标标志字段）

一份逗号分隔的标志清单，
说明**一个需目标的技能可以施放在什么上**。
OpenWar3 把它解析成
`AbilityDef.targetFlags`，
并在 `World.targetAllowed`
（`src/sim/world.ts`）中强制。
两类标志：

- **阵营：** `enemy`、`friend`（盟友）、
  `player`（仅自己的单位）、`self`、
  `neutral`、`notself`（除施法者外任何）。
  *任何*阵营标志都缺席 = 不受限（如 Banish）。
- **单位类型：** `air`、`ground`、
  `organic`、`structure`、`hero`、
  `nonhero`、`ancient`/`nonancient`、
  `sapper`/`nonsapper`、`vuln`/`invu`、
  `debris`、`item`、`tree`、`ward`，…

例子（在真实游戏数据中核对过）：
Storm Bolt `AHtb` = `…,enemy,neutral,…`
（仅敌人、绝不友方）；
Heal `Ahea` = `…,friend,self,neutral,…`
（盟友/自己、绝不敌方）；
Holy Light `AHhb` = `…,notself,…`
（除施法者外任何单位）；
Doom `ANdo` = `…,nonhero,…`
（不能以英雄为目标）。

## 游戏性常量（不属于任何单位或技能的数字）

转向速率、伤害表、XP 曲线、
野怪牵引距离、英雄物品栏触及、
一天长度、尸体腐烂
—— 这些都不住在单位或技能行里。
引擎把它们放在两份 INI 文件
（World Editor 在
**Advanced → Gameplay Constants** 下编辑它们），
而 melee 游戏设置在暴雪自己的 JASS 里：

| 文件 | 装着 |
|---|---|
| `Units\MiscGame.txt` `[Misc]` | 战斗（`DefenseArmor`、七个 `DamageBonus*` 清单）、经验（`GrantHeroXP`、`HeroFactorXP`、`…FormulaA/B/C` 外推）、英雄属性（`StrHitPointBonus`、`AgiDefenseBonus`，…）、野怪牵引（`GuardDistance`、`MaxGuardDistance`、`GuardReturnTime`）、物品栏射程、退款率、复活成本 |
| `Units\MiscData.txt` `[Misc]` | 时机与半径：`BoneDecayTime`、`DayLength`/`Dawn`/`Dusk`、`FollowRange`、`FoggedAttackRevealRadius`、`ChanceToMiss`、`SelectionCircleBaseZ`、`GoldMineMaxGold`，… |
| `Scripts\Blizzard.j` | `bj_*` melee 常量：`bj_MELEE_STARTING_GOLD_V1`（500）、`bj_MELEE_STARTING_LUMBER_V1`（150）、`bj_MELEE_HERO_LIMIT`（3）、`bj_MELEE_MINE_SEARCH_RADIUS`、`bj_MELEE_CLEAR_UNITS_RADIUS`、`bj_MELEE_STARTING_TOD`（08:00） |

**伤害表在 MPQ 里。**
`DamageBonusNormal=1.00,1.50,1.00,0.70,1.00,1.00,0.05,1.00`
及它的六个兄弟是攻击类型行；
文件自己的注释给出列序：
`SMALL, MEDIUM, LARGE, FORT, NORMAL, HERO, DIVINE, NONE`。
从这里读它们、
而非从经典 battle.net 图表
（它一致，但 Reforged 此后已偏离）。
注意 World Editor 在它的 UI 里
重命名了三列
—— Small 是 *Light*、
Large 是 *Heavy*、
None 是 *Unarmored*
—— 且 `Normal` 护甲存在于表中
但没有任何原生单位带它。

三份文件都被**一次**、逐键转写进
`src/data/gameplayConstants.ts`；
伤害表和 XP 曲线是从那些原始清单与公式
**计算**出来的、而非重新敲一遍。
`pnpm data:verify` 重读真实文件、
对任何漂移失败。

## 昼夜循环（光照住在模型里、不在表里）

时钟本身是 `Units\MiscData.txt` 里三个数
—— `DayLength` = 每 `DayHours` = 24 游戏小时
480 真实秒，
白昼在 `Dawn`（6）与 `Dusk`（18）之间。
玩家*看见*的循环的一切
都被创作为 **MDX**，
并在运行时由 `src/render/dayNight.ts`
和 `src/render/timeIndicator.ts` 读取：

| 什么 | 在哪 | 怎么驱动 |
|---|---|---|
| 世界光照 | `Environment\DNC\DNC<Tileset>\DNC<Tileset>Terrain.mdx` 和 `…Unit.mdx` | 一盏 `Directional` 灯，`FDirectSun` |
| 一张地图用哪一对 | `UI\WorldEditData.txt` `[TerrainLights]` / `[UnitLights]`，按 `war3map.w3e` 的 tileset 字母键控 | 字母缺席 ⇒ Lordaeron（文件这么说） |
| 顶栏时钟 | `UI\war3skins.txt` 的 `TimeOfDayIndicator` → `UI\Console\<Race>\<Race>UI-TimeIndicator.mdx` | 球 + 框环 + 8 个点 |

这些模型各有一个 60 000 ms 的 `Stand` 序列
映射到**整个 24 小时一天**：
引擎从不播它，
它 seek 到
`frame = hour / DayHours × 60000`。
它们的关键帧落在 15 000 ms 和 45 000 ms
—— 即恰是 `Dawn` 和 `Dusk`。所以：

- 太阳的颜色取自灯的
  `KLAC`（Color）和 `KLBC`（AmbColor）轨；
  `KGRT` 只持一帧，
  于是太阳**从不移动**
  —— 只有它的颜色变。
  `q · (0, 0, 1)` 给出朝它的向量，
  室外是 `(-0.68, -0.41, 0.62)`
  （HiveWE 和 mdx-m3-viewer 把它硬编码为
  `vec3(-0.3, -0.3, 0.25)`）。
- **一盏灯的颜色以 BGR、非 RGB 存储。**
  与 MDX geoset 颜色同一个怪癖
  （mdx-m3-viewer 把那些 swizzle 成
  `u_geosetColor.bgra`），
  但它和 Warsmash 都不 swizzle *灯*颜色
  —— 于是两者把每个 tileset 的夜
  渲染成它自己的镜像。
  直接读，
  Lordaeron 的午夜太阳是深褐
  `(0.80, 0.53, 0.31)`；
  换过来，它是游戏实际画出的
  蓝色月光 `(0.31, 0.53, 0.80)`。
  Ashenvale 同样变蓝、
  Felwood 变成病态的绿。
  在真实客户端确认：
  Lordaeron Summer 上
  `daylightsavings 12` 对
  `daylightsavings 1`
  把平坦地面逐通道精确压暗
  `(0.385, 0.595, 0.840)`。
- 着色是 WC3 的固定功能：
  `clamp(ambColor·ambIntensity +
  color·intensity·max(N·L, 0), 0, 1)`，
  调制 texel
  —— 但**只在层不是 `Unshaded` 处**
  （标志 `0x1`）。
  暴雪把队伍色层
  （replaceable 1）、
  队伍光晕（replaceable 2）
  和特效光晕标为 Unshaded，
  于是它们在午夜仍亮着。
  地形与单位共享颜色
  但不共享 `ambIntensity`
  （Lordaeron：0.2 对 0.3），
  于是模型比地面坐得更平。
- 时钟的八个点是
  骨头 `"1"`…`"8"` 上的加性光晕四边形，
  各带一条**阶跃** alpha 轨，
  比上一个再往半周期里深
  1.5 游戏小时才点亮它；
  八个在 Dawn 和 Dusk 全部熄灭。
- `Scripts\Blizzard.j` 的
  `InitDNCSounds()`
  在 Dawn 叫 `RoosterSound`、
  在 Dusk 叫 `WolfSound`
  （`UI\SoundInfo\AmbienceSounds.slk`
  → `Sound\Time\DaybreakRooster.wav`、
  `Sound\Time\DuskWolf.wav`）。

一张地图可用 `war3map.w3i` 的
**Light Environment**
（World Editor → Scenario → Map Options）
覆盖 tileset 的选择；
当它只是跟随 tileset 时该字段为 NUL，
多数 melee 地图如此。

洞穴 tileset（`D`、`G`）
指向没有颜色轨、
太阳近乎垂直的 DNC 模型：
地下没有昼与夜。

> 要拿真实客户端核对这些：
> 在单人游戏里，
> `daylightsavings <hour>` 设时间
> （`0` 被读作"没有实参"而改为切换循环
> —— 用 `1`）。
> `PrintScreen` 往
> `Warcraft III/Screenshots/` 写一张 `.tga`。
> 固定镜头下两张截图
> 给你把贴图消掉后的逐通道比值。

## 按种族的 profile 文件（`*Func.txt` / `*Strings.txt`）—— 读这些，别只读 SLK

上面的 `.slk` 表装着**共享的、跨种族的引擎数字**
（每个单位/技能一份文件、按 rawcode 键控）。
但一个单位/技能/升级定义的很大一部分
—— 一切**呈现性或关系性**的
—— 反而住在按种族的 **profile** `.txt` 文件里，
分成 `Func` 一半和 `Strings` 一半：

| 族 | `<Race>…Func.txt`（美术 + 关系） | `<Race>…Strings.txt`（本地化文本） |
|---|---|---|
| 单位 | `Units\<Race>UnitFunc.txt` | `Units\<Race>UnitStrings.txt` |
| 技能 | `Units\<Race>AbilityFunc.txt` | `Units\<Race>AbilityStrings.txt` |
| 升级 | `Units\<Race>UpgradeFunc.txt` | `Units\<Race>UpgradeStrings.txt` |

`<Race>` 是
**`Human`、`Orc`、`Undead`、
`NightElf`、`Neutral`、`Campaign`** 之一
—— OpenWar3 把每种的**六份全**
装进一个合并的 `MappedData`
（`src/data/techtree.ts` 的
`FUNC_FILES` / `STRING_FILES`；
由 `src/data/units.ts`、`abilities.ts`、
`techtree.ts` 消费）。
段是 `[rawcode]` INI 块。

**为什么这要紧 —— 反复出现的坑：**
你*以为*在 SLK 里的字段
常**只在** `Func.txt` 里，
于是只读 SLK 的代码静默地什么也拿不到。
已确认的情形：

- **导弹美术**
  —— 一个单位远程攻击的
  `Missileart`/`Missilespeed`
  在 `<Race>UnitFunc.txt` 里、
  **不在** `UnitWeapons.slk`
  （其 `Missileart` 列是空的）。
  不读 profile 就不会渲染投射物。
  （Orc Burrow 的箭是
  `OrcUnitFunc.txt` 里 `otrb` 的
  `Missileart`。）
- **命令卡布局**
  —— `art`（BLP 图标）和
  `buttonpos`/`researchbuttonpos`
  （`col,row`）
  对单位和技能都只住在这里。
- **科技树关系**
  —— `Builds`、`Trains`、`Requires`、
  `Upgrade` 和分层建筑的 `Animprops`
  在 `<Race>UnitFunc.txt`、
  **不在**任何 SLK（见下科技树一节）。
- **技能 effect 模型与施法动画**
  —— `Missileart`/`Targetart`/
  `Casterart`/`Specialart`/`Areaart`
  和 `animnames` 在 `<Race>AbilityFunc.txt`；
  常驻 buff 视觉是 **buff 对象**自己
  在同一文件一个 `[B…]` 段里的 `Targetart`。
- **名字、tooltip、热键**
  —— 所有显示文本
  （`Name`、`Tip`/`Ubertip`、`Hotkey`）
  在 `Strings` 那一半、从不在 SLK。

经验法则：
**SLK = 引擎拿来计算的数字；
`Func.txt` = 它长什么样、连到什么；
`Strings.txt` = 玩家读到什么。**
当一个值在 SLK 里缺了，
先查种族 profile 再假定它不在数据里。
要 dump 一份，
`pnpm data:extract` 把合并后的 profile
写到磁盘（见下）。

## 科技树（谁建造/训练什么）

建造/训练/研究/升级图
直接从按种族的 **`*UnitFunc.txt`**
profile 读出（见上一节）、
**不是** SLK
—— 每个关系字段都是 INI 段上的一个
`Profile` 字段：
`Builds`（`ubui`）、
`Trains`（`utra`）、
`Researches`（`ures`）、
`Upgrade`（`uupt`，一栋建筑变成什么）、
`Requires`/`Requires<N>`
（`ureq`，分层前置）、
`DependencyOr`（`udep`），
以及商店清单
`Sellunits`/`Sellitems`/`Makeitems`。
`src/data/techtree.ts` 把它们全解析成
一张跨越单位、升级（`*UpgradeFunc.txt`）
和物品（`ItemFunc.txt`）id 空间的图
—— 例如
`[hpea] Builds=htow,hhou,hbar,…`
给农民它的建造菜单，
`[halt] Trains=Hpal,Hamg,Hmkg,Hblm`
给祭坛它的英雄。
这取代了一份更早的人工整理表。

## 音效

语音/命中/UI 音从
**`UI\SoundInfo\*.slk`** 解析，
按单位的 `unitSound` 标签
（来自 `UnitUI.slk`）加一个类别键控。
在 `src/audio/sounds.ts` 解析
（行查找**不区分大小写**
—— WC3 的数据不一致，
如音效集 `AltarofKings`
→ ack 行 `AltarOfKingsWhat`）。

| 文件 | 行键 | 内容 |
|---|---|---|
| `UI\SoundInfo\UnitAckSounds.slk` | `<label><Category>` | 语音应答：`What`/`Yes`/`YesAttack`/`Pissed`/`Warcry`/`Ready` |
| `UI\SoundInfo\AnimSounds.slk` | `<label>Death` | 死亡叫声 |
| `UI\SoundInfo\UnitCombatSounds.slk` | `<weap><armor>` | 武器命中 + 伐木当啷（如 `MetalMediumSlice`+`Flesh`） |
| `UI\SoundInfo\UISounds.slk` | `<name>` | 界面音（按钮点击、集结、错误、建造循环） |
| `UI\SoundInfo\AmbienceSounds.slk` | `<name>` | 环境 bed + 黎明/黄昏叫声（`RoosterSound`、`WolfSound`） |

每行给出
`DirectoryBase` + `FileNames`
（逗号分隔的随机变体）、
`Volume`、`Pitch`、标志。
导弹发射/命中音**不在**这些表里
—— 它们作为 WAV 附带在
导弹模型自己的文件夹内
（如
`Abilities\Weapons\BloodElfMissile\BloodMageRangedAttack.wav`），
按关键词匹配。

## 地图（`.w3m` / `.w3x`）

一张地图**本身就是一个 MPQ 归档**
—— 与 `War3.mpq` 同一容器格式，
只是装一张地图自己的分块文件、
而非游戏的。
用同一个读取器打开它（`src/vfs/`）。
两种扩展名唯一的区别是
它们所瞄准的游戏版本：
**`.w3m` = 《混乱之治》**地图
（TFT 里也可玩）；
**`.w3x` = 《冰封王座》**地图
（仅 TFT、可用资料片内容）。
两者内部布局完全相同。
这份清单一一张地图可包含的
全部分块文件，
按 thehelper.net 的
*"Explanation of w3m and w3x files"*
帖（#35292），
与附带地图交叉核对；
**OpenWar3** 一栏点名我们读它的解析器
（全在 `src/world/` 下、
经 `src/vfs/` 接线）。

### 地形、寻路与小地图

| 文件 | 内容 | OpenWar3 |
|---|---|---|
| `war3map.w3e` | **地形**：逐角点贴图、悬崖/坡道层、高度与水 —— 地面本身 | `terrain.ts` |
| `war3map.wpm` | **寻路图**：逐格可走/可建/可飞位（红 = 不可走、蓝 = 不可建） | `map.ts` → `PathingGrid` |
| `war3mapPath.tga` | 某些更老 RoC 地图替代/伴随 `.wpm` 附带的图像形态寻路图 | —— |
| `war3map.shd` | **阴影图**：一张粗（16 px/tile）静态地形阴影掩码 | —— |
| `war3mapMap.blp` | 渲染出的**小地图**图像（BLP） | `map.ts`（预览） |
| `war3mapMap.b00` | 小地图图像的一份 mip/变体 | —— |
| `war3map.mmp` | **菜单小地图**：画在大厅预览上的起始位置与图标位置 | —— |
| `war3mapMap.tga` | 作者自己的小地图画；一张地图两者都有时游戏显示它**而不是** `.blp` | `mapInfo.ts`（`minimapPicture`） |
| `war3mapPreview.tga` | 加载界面 / 大厅预览图 | `mapInfo.ts` |

**一张地图的贴图调色板点名
`TerrainArt\Terrain.slk` 的行，
且大小写不可信。**
`war3map.w3e` 带最多 16 个地面贴图 id
和 16 个悬崖类型 id；
各按 id 在 `Terrain.slk` /
`CliffTypes.slk` 里查
得到其贴图的 `dir`+`file`。
那里住着两个坑，
且两者都是原生暴雪地图、
而非坏掉的自定义地图：

* **悬崖贴图**
  —— 一个 tileset 为崖顶与崖下地面
  拿到的那些行
  —— 是 `Terrain.slk` 里唯一一族
  以**小写首字母**拼写的
  （`cAc1`、`cAc2`、`cCc1`，…
  每 tileset 一对）。
  RoC 编辑器把它们写成大写，
  于是 `(6)SwampOfSorrows`、
  `(8)Plaguelands` 和
  `(3)Nighthaven`（全是 Felwood）
  列出 **`CAc2`**、
  而表里说 `cAc2`。
  WC3 自己的表查找不区分大小写，
  于是我们的也必须。
* 一个 id 可以**干脆缺席**：
  `(2)HillsOfGlory`、`(4)Legends`、
  `(4)Deadwaterdrop` 和
  `(4)TurtleRock` 上的 `CLno`，
  以及 `(10)DustwallowKeys` 上的
  四个 NUL 字节。

两者都不该致命。
地形加载不被 await，
于是一个返回 `undefined` 的
`getRow(...)` 会抛进一个被丢弃的 promise、
干脆把地图留成**全黑**
—— 这正是 `CAc2` 修好前所做的
（`patches/mdx-m3-viewer@5.12.0.patch`，
`map.js`）。
先不区分大小写地解析、
随后兜底
（地面贴图取 tileset 自己的土、
悬崖类型取 `CLdi`），
而非丢掉地图。
一个调色板槽也可以被列出却从不使用
—— 那三张 Felwood 地图上
没有东西真的用 `CAc2` 画。

### 摆放对象

| 文件 | 内容 | OpenWar3 |
|---|---|---|
| `war3mapUnits.doo` | **摆放单位/建筑** —— 野怪、金矿、商店、起始位置、玩家单位，带掉落表/物品栏 | `mapUnits.ts` |
| `war3map.doo` | **摆放 doodad/可破坏物** —— 树、岩石、装饰道具 | `doodads.ts` |

两份 `.doo` 共用
"doodad object" 容器格式、
但记录布局不同。

`war3map.doo` 以第二份清单结尾，
即**悬崖 doodad**
（解析器里的 `terrainDoodads`；
`Doodads.slk` 类别 `C`：
洞穴 `LCc*`/`YCc*`/`YCr*`、
坍塌与滑坡的崖壁、
废墟地板 `YCx*`）。
那里一条记录是一个 **TILE、不是一个点**
—— 两个 uint32、别无其他
—— 且它是 footprint 的**左下**格；
footprint 是模型的跨度
经该行 `fixedRot` 旋转
（每行都是 270）。
像悬崖一样，
模型站在 footprint 最低层上、
随其下地面弯折，
而它的可替换贴图 11 是
它被切进的悬崖类型。
原生 mdx-m3-viewer 把它在
z = 0 处往里放了一格
（credits 地图的洞穴成了营火下
一盒悬崖贴图）；
viewer 补丁 `w3x/map.js` 里的
`ow3PlaceCliffDoodads`
带着规则以及读出它所用的地图。

### 地图信息与配置

| 文件 | 内容 | OpenWar3 |
|---|---|---|
| `war3map.w3i` | **地图信息**：名字、作者、玩家、force/队伍、起始位置、camera bounds、科技树调整，以及 **flags** 位域（melee 对自定义，见下） | `mapInfo.ts` |
| `war3mapMisc.txt` | 逐地图的**游戏性常量**覆盖（一张地图对 `MiscGame`/`MiscData` 值的编辑） | —— |
| `war3mapSkin.txt` | 逐地图的**界面/皮肤**覆盖（自定义 UI 美术、命令串调整） | —— |
| `war3mapExtra.txt` | 额外地图属性（天气、音效环境默认值） | —— |
| `war3map.imp` | **导入清单** —— 记录每个用户导入的资产（`war3mapImported\…`），好让重新保存留住它们 | —— |

### 触发器与脚本

| 文件 | 内容 | OpenWar3 |
|---|---|---|
| `war3map.j` | **编译后的触发器脚本**（JASS2；Reforged 上是 Lua）。引擎实际跑的东西 | `triggers.ts` |
| `war3map.wtg` | GUI **触发器树**：分类、变量、事件-条件-动作定义（编辑器源） | 在 `triggers.ts` 中扫描 |
| `war3map.wct` | 附在那些触发器上的**自定义文本**（编辑器源） | —— |
| `war3map.wts` | **触发器字符串表**：`.w3i`/对象数据所引用的 `TRIGSTR_###` 值 | `mapInfo.ts`（串解析） |

编辑器把 `.wtg`/`.wct`
作为真相源、
并*编译*成 `war3map.j`；
运行中的游戏执行 `.j`、
从不执行 `.wtg`。

### 音频、镜头与区域

| 文件 | 内容 | OpenWar3 |
|---|---|---|
| `war3map.w3s` | **音效定义**：地图声明的音效/环境（路径、音量、3-D 标志） | —— |
| `war3map.w3r` | **区域**：具名矩形 + 它们的天气特效 / 环境音绑定 | —— |
| `war3map.w3c` | **镜头**：被创作的镜头预设 | —— |

### 自定义对象数据（World Editor "object editor" 编辑）

每个都是一张叠在基础游戏数据上的
*修改*二进制表
—— 只在地图确实定制该类对象时才出现。
OpenWar3 经 `src/data/objectData.ts`
读它们
（及它们的 `war3mapSkin.*` 孪生，
docs/map-compatibility.md）
—— `war3map.w3h`（buff）也算，
由 `Units\AbilityBuffMetaData.slk`
路由到 AbilityFunc/AbilityStrings 文件
所持的同样那些 `[B….]` 列上
（`applyMapBuffData`），
在 w3a **之前**加载，
好让一个指向地图 buff 的技能穿上它的美术：

| 文件 | 类 | | 文件 | 类 |
|---|---|---|---|---|
| `war3map.w3u` | 单位 | | `war3map.w3d` | Doodad |
| `war3map.w3t` | 物品 | | `war3map.w3h` | Buff/特效 |
| `war3map.w3a` | 技能 | | `war3map.w3q` | 升级 |
| `war3map.w3b` | 可破坏物 | | | |

`war3map.w3u` 和 `war3map.w3t`
是同一份字段表上的一种格式
—— 安装里没有 `ItemMetaData.slk`；
`Units\UnitMetaData.slk`
自己声明物品字段
（`useItem` = 1、
`slk` = ItemData 给
`igol`/`ilev`/`iabi`）。
一张《混乱之治》时代的地图
把它**物品**编辑留在**单位**文件里：
`(4)WarChasers.w3m` 没有 w3t、
而在一份 version-1 w3u 里有 35 行物品。
一行属于其 BASE id 的类
（没有原生 rawcode 同时是单位和物品），
这正是 `applyMapItemData` 读两份文件的方式。

### MPQ 归档元数据

不算地图数据本身
—— 容器自己的簿记、
对每个 MPQ 都一样：

| 文件 | 内容 |
|---|---|
| `(listfile)` | 内部文件名目录（常不完整或缺失 —— 见上面的探测注记） |
| `(attributes)` | 逐块 CRC32 校验和 + 修改时间戳 |
| `(signature)` | 老的弱归档签名 |

玩家 **15** 是 Neutral Passive
（商店、酒馆、喷泉、小动物）；
中立敌对野怪用别的槽。

### Melee 对自定义（`war3map.w3i` flags）

w3i 的 **flags** 位域
（Map Properties）区分 melee 与自定义。
Bit **0x0004 = "melee map"** 是地面真相：
World Editor 当且仅当
地图是标准 melee 地图时设它。
`src/world/mapKind.ts` 读它来决定
跑我们的标准 melee 设置
（`startMelee`：城镇大厅 + 工人 + melee 规则）
还是把设置留给地图自己的触发器
（`startCustom`）。
对照**全部 161 张附带地图**核对过：
每张原生 melee 地图都设了该标志
*且*其 `war3map.j` 里
有全部 8 个 `Melee*` init 函数
（`MeleeStartingUnits`、
`MeleeStartingResources`，…）；
每张 Scenario 地图都清着它。
唯一一张 TFT 改动 melee 地图
`(4)Monolith`
调用了 5/8 个 `Melee*` 函数、
却把标志**关着**
—— 于是**标志**、
而非脚本扫描，才是权威
（Monolith 按自定义跑）。
`src/world/triggers.ts` 仍扫描
`.j` 里那些 `Melee*` 调用，
作为佐证/诊断信号、
并为未来的 JASS pass 留着源。

## 自己读

从一个 Node CJS 脚本
**在仓库根跑**
（好让 `node_modules` 解析）
复用 app 的解析器，
按补丁顺序加载 MPQ、
经 `MappedData` 读行。
确切配方见 memory 注记
*"Verify WC3 asset paths"*
（以及反斜杠转义的坑
—— 用 Write 工具写这些脚本、
别用 bash heredoc）。

### 把数据表解到磁盘

```bash
pnpm data:extract    # 解归档
pnpm data:browse     # 构建 + 打开数据浏览器
```

把每个文本/数据文件
（`.slk`/`.txt`/`.j`/`.ai`/`.fdf`）
写到 `Warcraft III/ExtractedData/`，
它与 `Warcraft III/` 其余部分
一起被 gitignored。
你会得到 `merged/`
（有效的、补丁胜出的副本，
每份 `.slk` 旁带生成的 `.csv`）、
`by-archive/`
（逐字节原件，
看清谁覆盖什么），
和 `_index/`
（**全部** 17,362 个文件的文件名清单，
于是无需解二进制资产
就能 grep 一个模型/图标/音效路径）。
生成的 `ExtractedData/README.md`
说明每个文件是什么、
以及数据**不给**你的引擎哪些部分
—— 它的真相源是
`tools/data-readme.md`，
因为该文件夹在重新解包时被清空。

`ExtractedData/index.html`
是一个架在合并数据上的
自包含浏览器
（可过滤的 SLK 网格、
可检索的 JASS/FDF 源码、
逐文件文档）。
它把每个文件作为 gzip blob
嵌进去而非 fetch 它们，
因为 `fetch()` 在 `file://` 上被挡
—— 而那正是你打开它的方式。

那个工具不得不处理、
且在你写自己的之前值得知道的两个 MPQ 事实：

- **`War3Patch.mpq` 不附带
  `(listfile)`。**
  它全部 576 个块都是匿名的，
  于是列举工具给你看空。
  哈希表仍能解析名字，
  于是用在其他三个归档里找到的名字
  探它来恢复内容
  （列举不可用时 `archive.has(path)` 可靠）。
- **MPQ 名字哈希不区分大小写**，
  于是大小写变体拼写
  （`…\Orc\Earthquake\…` 对
  `…\EarthQuake\…`）
  别名到同一个块
  —— 探补丁得到 576 个块的
  578 种名字拼写。
