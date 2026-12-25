# 用哪个 Warcraft III —— 几乎所有经典版本，同一个游戏

[English](../versions.md) | 简体中文

议题 #319。OpenWar3 过去只接受《冰封王座》**1.30.4**，别无其他。现在它能读取
**几乎所有带《冰封王座》的经典版安装，从 1.17 到 1.31.1**，并且在所有版本上玩的都是
*同一款游戏*：当前平衡性补丁。

**我们推荐 Warcraft III 1.29 —— 即 Battle.net 在重制版之外提供的 "Warcraft III (Legacy)"
安装**（`1.29.2.9232-legacy-tft`）。它就是原版游戏，任何拥有 Warcraft III 的人现在仍能下载，
而且需要做的处理最少。

| 版本 | 存储格式 | 挂载时做什么 | 对照基准 |
| --- | --- | --- | --- |
| 1.17a | MPQ，`war3 < war3x < war3xlocal < war3patch` | 归一化 3 182 个单元格，派生美术 | 由其补丁安装程序重建（见下文） |
| 1.18a | 同上 | 归一化 2 704 个单元格，派生美术 | 由其补丁安装程序重建 |
| 1.19a | 同上 | 归一化 2 617 个单元格，派生美术 | 由其补丁安装程序重建 |
| 1.21a（1.20a … 1.21b） | 同上 | 归一化 2 613 个单元格，派生美术 | Hive 的 "Files_1.21a" |
| 1.22a（1.22a … 1.24e） | 同上 | 归一化 2 571 个单元格，派生美术 | Hive 提供的零散 1.22a 与 1.23a `War3Patch.mpq`；1.24e 为重建 |
| 1.25a | 同上 | 归一化 2 530 个单元格，派生美术 | Hive 提供的零散 1.25a `War3Patch.mpq` |
| 1.27b-partial（德语与西班牙语 1.27b） | 同上 | 归一化 11 033 个单元格，派生美术 | Hive 的德语与西班牙语文件集：其 `War3Patch.mpq` 缺少大部分 `Custom_V1` |
| 1.28.5（1.25b … 1.28.5） | MPQ，`+ War3Local`，`+ War3Patch` | 归一化 2 514 个单元格，派生美术 | Hive 的 "Files_1.28.5" |
| 1.29.1 | MPQ，`Deprecated < War3 < War3Local < War3x < War3xLocal` | 归一化 2 452 个单元格 | Hive 的 "Files_1.29.1" |
| **1.29.2** | 同上 | 归一化 2 243 个单元格 | Battle.net 的 Legacy 安装，以及 Hive 的（表格完全相同） |
| 1.30.1 | CASC | 归一化 71 个单元格 | Hive 的 "Files_1.30.1" |
| 1.30.4 | CASC | 无操作 —— 引擎所针对的版本 | 开发者的安装 |
| 1.31.1 | CASC，`War3.w3mod` | 重命名回旧名 + 6 553 个单元格回退 | docs/casc.md "1.31.1" |
| 1.32+（Reforged） | CASC，另一种布局 | **不挂载** —— 改作对照基准 | — |

标成一个**区间**的行覆盖区间内的每个发行版：它们的对象表与文件所命名的版本相同（已实测
1.20a–e、1.21b、1.23a、1.24a–e、1.25b、1.26a、1.27a 和 1.27b；1.28.0 … 1.28.4 尚未见过）。
**1.25a 不是 1.25b**：有 16 个单元格不同。

**其余版本一律按名字在加载器处拒绝**（`SUPPORTED_BUILDS`，src/vfs/version.ts）。未实测的 MPQ
版本过去会借用最接近的已实测版本的修正；于是只有它改动过的单元格会保持该版本的原值 —— 与所有人
玩的都不是同一个游戏，而屏幕上没有任何提示。被拒绝的有两类：

- **早于 1.17。** 1.15 加入了地精修补匠，1.17 加入了地精炼金术士和火焰领主，而表格所描述的酒馆
  出售全部三位英雄：更老的版本没有可用来绘制它们的模型（它们会以编辑器里的名字隐形参战），也没有
  它们的图标和文字。它们的**表格**归一化得完全没问题 —— 1.07 和 1.11 … 1.16a 都已实测，但被排除
  在外（开发者的决定）。
- **从未实测：** 1.28.0 … 1.28.4、1.29.0、1.30.0、1.30.2、1.30.3 和 1.31.0，没人手上有这些
  版本的副本 —— 或者游戏文件被改动过的安装，看起来完全一样。修复其中某个版本的做法始终相同：拿到
  它，运行下面两条命令，提交生成的文件，并把它加进 `SUPPORTED_BUILDS`。

本地化安装属于同一版本：捷克语、法语、意大利语、韩语、波兰语、俄语、繁体中文的 1.27，以及
简体中文的 1.29.2，都通过同样的文件读取为 1.30.4。

## 版本为何不再重要

一局游戏的单位、技能和花费都从每台机器各自的安装里读取，因此处于不同补丁的两名玩家本会玩到两款
不同的游戏（src/vfs/version.ts）。过去的解决办法是一道门槛，现在则是**归一化**：加载器在每份安装
必经的唯一入口处叠起三层（`loadProfile`，src/vfs/loader.ts）：

    the install's own archives        MpqEraDataSource / CascDataSource
      → its object tables AS 1.30.4's   NormalizeDataSource     src/patches/normalize/<build>.json
        → the later patches             PatchDataSource         src/patches/data/*.json  (docs/patches.md)
          → the edition's data set      EditionDataSource       (docs/editions.md)
            → art the build lacks       DerivedArtDataSource    (docs/icons.md, and below)

中间那层正是议题 #319 加入的。`src/patches/normalize/<build>.json` 保存该版本所有不同单元格的
1.30.4 值，覆盖**全部四个数据集**，而且不是手写出来的：

    node tools/version-survey.mjs --install <folder> --label 1.27b
    node tools/patch-extract.mjs --normalize .cdn-cache/extract/1.27b

第二条命令写出该文件，然后把修正**应用**到该版本自己的表格上，再按表格（行 → 列 → 值）与 1.30.4
安装的结果逐格比对。它必须不留下任何一格差异；除 1.31.1 外，上表每个版本都做到了零差异。
`pnpm versions:test` 用引擎自身的类、对着真实安装再证明一遍：

    node tools/tests/version-normalize-test.cjs "1.29.2=/path/to/Warcraft III (Legacy)" "1.21a=/path/…"

每个版本 168 张表、1 254 004 个单元格，全部读作 1.30.4 的样子（1.30+ 的存储以 CASC 挂载，标签
沿用其归一化文件的名字）。只有 1.31.1 自己的存储多留下一行
`Custom_V0\Units\UpgradeEffectMetaData.slk [sppb]`，这里没有任何代码会读它。

**只以补丁安装程序形式留存下来的发行版** —— 1.15 到 1.27b 之间的大多数如此 —— 就是由它重建的：
.exe 里保存着该版本 `War3Patch.mpq` 的全部文件，或完整文件、或相对光盘归档的增量；而那三个归档在
1.28 之前从未变过：

    node tools/patch-mpq.mjs --patch War3TFT_118a_English.exe --base <any install ≤ 1.27b> --out <folder>

用此法重建的 1.21a，在全部 575 个文件上与真实版本逐字节一致（`--check`）。未读取的是 1.11 … 1.14b，
其增量属于更老的一种格式。

**对照基准是重制版（Reforged），不是 1.30.4。** 1.30.4 只是补丁链所依据的路标。每个版本最终应该
**落在**现役游戏上，因此补丁链的末端是拿一份真实重制版安装来校验的
（`node tools/patch-extract.mjs --install <Reforged> --verify`）：对 3.0.1.24371，它只留下
docs/patches.md 已经说明过的残余项（被遗忘者圣骑士、装备系统、引擎设置），没有任何对战平衡单元格。

## 什么是 MPQ 时代的安装（src/vfs/mpqEra.ts）

由 `tools/version-survey.mjs` 实测得到；五件事，每一件最初都是一个 bug：

- **三代归档名合成一个顺序。** 文件夹里出现的每一个 `MPQ_ERA_ORDER` 名称都会挂载，从最低优先级
  开始。1.29 把 `War3Patch.mpq` 并进了它所修补的四个归档，并把老自定义地图的美术挪到
  `Deprecated.mpq` —— 这个名字和职责在 1.30.4 的存储里仍然保留。
- **归档优先于 `.build.info`。** Legacy 安装两者都有，还带一个 `Data\` 文件夹；那些是启动器用的。
  三个入口都会先问 `isMpqEraInstall`。
- **一个 tileset 的两半分处两个归档。** `War3.mpq` 与 `War3x.mpq` 各带一个嵌套的 `<letter>.mpq`。
  它在两者之上统一以 `Z.mpq:<path>` 应答，这正是 1.30.4 存储的写法（src/vfs/tileset.ts）。
- **listfile 只是附赠。** MPQ 靠文件名哈希查找文件。1.21a 的归档里有 1.30.4 的 333 个文件没有任何
  listfile 提到 —— 更糟的是，它的 `War3Patch.mpq` 覆盖了 `Units\AbilityData.slk` 却**没有列出它**，
  于是按 listfile 遍历会抽出它下面那份过期副本。挂载过程完全不查 list；`list()` 是给枚举用的工具
  准备的。
- **数据集是一层覆盖。** 1.30.4 把每张表都完整存了四份。1.21–1.29 只存某个数据集改动过的表 ——
  没错，`Custom_V0`/`Custom_V1` 在 1.21a 的补丁归档里就已经有了 —— 所以某个数据集缺失的表**以**
  该版本的现行表**为起点**，修正针对它来写，即便自身没有修正，`NormalizeDataSource.exists` 也要为它
  应答（旁边的现行表正在被改写成别的东西）。

一个文件夹属于哪个版本，是从它的**表格**读出来的（`buildFingerprint`：单位与技能平衡的哈希，再加上
只有靠它才能区分某些版本对的那两个数据集表的哈希）—— MPQ 安装不会自己说明，而修正本来就是针对
表格写的。清单在 src/patches/normalize/index.ts 的 `FINGERPRINTS`。

## 不做归一化的部分

- **文案。** 名称和提示文本用安装自带的 —— 那是暴雪的文字，不属于游戏数据。补丁链里四处提示文本
  `replace`（docs/patches.md）是按 1.30.4 的措辞写的，在 1.29.2 上会记 "has no … to replace"
  （致命一击、宁静）；在 1.21a 上是七处。这些技能所用的**数值**是对的，描述它们的句子仍是旧的。
- **脚本。** `common.j` / `Blizzard.j` 用该版本自己的，
  在读入时被摆成 1.30.4 的 **SHAPE**
  （`src/jass/scriptShape.ts`；表在 `src/jass/scriptShapeData.ts`，
  由 `tools/gen-script-shape.mjs` 从 1.30.4 安装和一份
  Luashine/jass-history 的 checkout 生成，
  后者存着每个构建的 `Scripts\`）。
  把每个被接受的版本比一遍，找出三种差别，
  每一种都是静默失败：
  - **数字挪过位置。** 1.29.0 … 1.30.1 把三个鼠标事件编在 269–271，
    于是 SELL、SELL_ITEM、CHANGE_OWNER、每个 SPELL_*
    和 PAWN_ITEM 在那里比引擎抛出的 1.30.4 数字高三个
    —— 地图注册的每一个这类 trigger 都是聋的
    （Founders of the North 的 Location Obelisk）。
  - **字面量变成了 native。** ≤ 1.28 把玩家表写死在里头：
    `PLAYER_NEUTRAL_AGGRESSIVE = 12`、`bj_MAX_PLAYERS = 12`
    及各自相邻两个、`JASS_MAX_ARRAY_SIZE = 8192`。
    它们变成 1.29 改成的那些 native（和 32768），
    后者也答 24 玩家的桌子。
  - **一个版本缺的东西。** ≤ 1.23 没有 hashtable、
    没有 `agent`（35 个类型缺失或改了父级，
    251 个 native 和 115 个 Blizzard.j 函数，按 1.17a 数），
    ≤ 1.28 没有鼠标事件、24 种玩家颜色、动画枚举。
    类型、native 和常量被声明；函数是**我们的**
    （`src/compat/legacyBj.ts`），
    在安装的 Blizzard.j 之后为它缺的名字载入。
  `common.ai` 没有差别。一个 1.30.4 文件逐字节原样通过；
  `JASS_HISTORY=<checkout>/war3extract node tools/tests/jass-script-shape-test.cjs`
  把每个构建的真实脚本经解释器载入，
  并核对其每个 1.30.4 常量都取 1.30.4 的值。
- **UI 文件。** FrameDef 用该版本自己的。见下文的缺口。
- **美术。** 各版本绘制自己的模型和贴图。较新补丁**新增**的美术会被派生（下一节）或缺省。

## 各版本缺什么，以及兜底方案

`node tools/version-survey.mjs --compare <label>` 会列出该版本没有对应文件的所有 1.30.4 路径。
相比 1.30.4 的 20 385 个：1.29.2 缺 258 个，1.28.5 缺 575 个，1.21a 缺 621 个 —— 其中大多是
引擎根本不会去取的（Battle.net 聊天图标、过场影片字幕、1.30 重新归档的过场贴图，老版本自己的模型
并不引用它们）。

一局游戏真正会取用的，以及由什么来应答（src/vfs/derivedArt.ts —— 挂载时从安装自带的美术派生，
绝不随包分发）：

| 缺失 | 版本 | 兜底 |
| --- | --- | --- |
| `TeamColor16…27`、`TeamGlow16…27`（24 人，1.29） | ≤ 1.28.5 | 色块就是它的颜色（`TEAM_COLORS`，从 1.30.4 的读出）；光晕用安装自带的 `TeamGlow00` 染成该色。12–15 也一并**替换**：这类安装的 12 号是中立黑色 |
| `<Race>UITile05/06` 及其四个边框（宽屏控制台，1.29） | ≤ 1.28.5 | 边框在代码里按 1.30.4 的数值补出（`ConsoleUi.rootFrame`）；美术取自控制台首块自带的石墩，横向铺开（`wallFromConsole`） |
| `PASBTN*` / `DISPASBTN*` 补丁所命名的 | 全部 | docs/icons.md |

**需要重制的美术**（议题 #319）—— 游戏会取用，目前由替代品应答、或干脆没有。共 14 个文件，
别无其他：老版本自己的模型只引用该版本拥有的贴图（在 1.21a 和 1.29.2 上核对过 —— 3 234 个模型、
8 089 处引用），所以 1.30.4 有而它们没有的那约 360 个 `Doodads\Cinematic\*` 与 `Textures\*` 文件，
都是 1.30 重新归档造成的。

| 文件 | 尺寸 | 缺少它的版本 | 现状 |
| --- | --- | --- | --- |
| `UI\Console\<Race>\<Race>UITile05.blp`、`…06.blp` × 4 个种族 | 512×512 | ≤ 1.28.5 | 我们的重制（src/fallback/），按种族绘制并贴合它相接的控制台瓦片；只有把重制移除才会走到派生的石头（`wallFromConsole`） |
| `UI\Widgets\Glues\GlueScreen-ROC-EditionButton-{up,down,disabled}.blp`、`…-TFT-…` | 64×64（down 为 32×32） | ≤ 1.27b | 我们的重制，放在自己的 frame 上（src/overrides/ui/EditionButton.fdf），被收进原本没有它的 `MainMenu.fdf` —— 用的是 1.28 自己的布局。在 1.21a 上它会切到《混乱之治》，连 glue 界面一起换 |

**重制文件放在哪：** `src/fallback/art/`，按游戏自身路径存成 PNG
（[`src/fallback/README.md`](../../src/fallback/README.md)）。`node tools/patch-art.mjs` 把它转成
BLP，由 `FallbackArtDataSource`（src/vfs/fallbackArt.ts）提供给那里没有文件的任何安装 —— 它排在
派生层之前，所以画出来的面板一就位，派生的那份便自动退役。目前十四个都在
（`pnpm fallback:draw` 可重新生成）。

`TeamColor16…27` 是精确的（色块即颜色本身），`TeamGlow16…27` 是安装自带光晕的重新着色；两者都
不需要重制。

**1.30 新增的字符串**由旧表来应答（`FdfLibrary.laterString`）：视频面板逐行的档位
（`LOW_MODELS` → 该版本的 `LOW`），以及按钮的快捷键字母（`KEY_START_GAME_SHORTCUT` →
`KEY_START_GAME` 中高亮的那个字母）。1.29.2 缺少 1.30.4 GlobalStrings 的 129 个键，除八个之外
都属于这两类。这八个里，我们的代码只点名了一个 —— `DOWNLOADING_MAP`，其调用处有兜底；其余
（`COLON_REGION`、`UPDATE_REQUIRED`、`FAST_SCROLL`、`SLOW_SCROLL`、`KEY_BROWSER`、`RESERVED`、
`TAIWAN_LEGAL`）我们的代码都不会取用。

**改写后的表格所点名的美术。** 归一化会把 1.30.4 的模型与美术路径写进老版本的表格，因此逐个版本
核对过：1.21a 和 1.29.2 各有 30 个路径解析不到文件，而它们在 1.30.4 上也一样解析不到 —— 要么是以
带编号变体存放的树（`AshenTree0.mdx`），要么是游戏自己从未附带的引用（`RifleTankMissile`、
`NatureTouchTarget`、`SpawnData.slk` 的 `NightElfBloodHeroMoonPriestess`）。归一化没有新增任何缺失。

**已知缺口** —— 已经看到的，或由 survey 列出但**尚未**在运行中的游戏里查看过的：

- `UI\FrameDef\UI\ObserverPanel.fdf` 是 1.30 新增的：包括 Legacy 在内，**没有任何**老版本有它。
  观察者 HUD 从它读取复选框和下拉框；在老版本上还没跑通过。
- 1.21a 没有 `Glue\Dialog.fdf` / `Glue\ListBox.fdf`（1.28.5 未检查）。
- 1.29.2 上只跑过主菜单、选项 → 视频和一场对战；1.17a、1.18a、1.21a 和 1.30.1 上只跑过菜单和
  一场对战。老版本上的战役、局域网游戏、观察者 HUD 及其他界面均未验证。
- MPQ 挂载会把每个归档整个读入 —— 1.29.2 约 1.1 GB 文件 —— 而 CASC 挂载按片读取。空间紧张的
  32 位 Linux 外壳（docs/linux.md）里没有测过。
