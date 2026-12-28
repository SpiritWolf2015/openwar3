# 更新格式的地图：一个兼容层，以及它被允许住在哪里

[English](../map-compatibility.md) | 简体中文

在动任何读取 `.w3x`/`.w3m` 的东西、且对象是由比 1.30.4 更新的 World Editor 保存的地图之前，
先读本文 —— [`src/world/mapInfo.ts`](../../src/world/mapInfo.ts)、
[`src/world/map.ts`](../../src/world/map.ts)、[`src/world/terrain.ts`](../../src/world/terrain.ts)、
[`src/data/objectData.ts`](../../src/data/objectData.ts)，或
[`patches/mdx-m3-viewer@5.12.0.patch`](../../patches/mdx-m3-viewer@5.12.0.patch) 里的解析器 hunk。

OpenWar3 的目标是 **TFT 1.30.4**，这一点不变：[`src/vfs/version.ts`](../../src/vfs/version.ts)
里的版本门是关于 INSTALL 的，每个数字、表和资产仍出自 1.30.4 安装。本文讲另一半 —— **地图文件**，
玩家从 Hive 或 EpicWar 下载、由 1.31、1.36 或 Reforged 2.0 的编辑器保存的那些。它们仍然是
Warcraft III 地图：同一个归档、同样的 entry，其中四个自 2018 年起长了字段。

## 规则：门口的一层垫片，不是第二套引擎

这是一个**兼容层**，它全部的价值就在于标准构建不必知道它。四条约束，是这项特性的要点而非装饰：

1. **每个分支都是 `if (version >= N) { …新… } else { …与今天完全一样… }`。** 一个 v18 或 v25
   w3i、一个 v11 w3e、一个 v2 对象文件必须逐字节走当前代码路径。回归证据免费且庞大：安装自带
   161 张 stock 地图，其中任何一张连一个角高度都不许变。
2. **格式问题只在地图门口问一次，并回答成一个值。** 一个 `MapFormatProfile` —— w3i 版本、编辑器
   构建版本、地形版本、对象数据版本、脚本语言、以及地图想要而本安装没有的 base id —— 在归档打开时
   读出并从那里携带下去。引擎更深处没有任何东西重新推导它，sim、渲染器、AI 或数据表里没有任何
   东西问"这是不是一张 Reforged 地图"。
3. **这一层住在自己的目录里，没有特权。** 提议：`src/compat/` —— 宽容的 w3i 读取器、格式档、
   诊断面，以及后来的 Blz prelude 和 Lua 宿主。`src/compat/` 可以从 `src/world`、`src/data` 和
   `src/jass` 导入；**除具名接缝外，它之外没有任何东西可以从它导入**（`src/world/` 里的地图加载器、
   `src/data/objectData.ts` 里的对象数据加载器、以及 `src/ui/mapBrowser.ts` 里的地图行）。这与
   `src/ai/plus/` 所受的规则相同、理由也相同 —— 一个必须可移除的东西必须是可分离的。
4. **修不了的地方放进补丁，按版本门控。** 四个文件中有两个是 mdx-m3-viewer *自己* 为渲染而解析的
   （`handlers/w3x/map.js` 里的 `war3map.w3e`，经 `applyModificationFile` 的 `war3map.w3u`），
   我们自己的读取器会是第二份、且意见不同的拷贝。那些以小的版本分支进 viewer 补丁 —— 也是这项
   工作唯一没有收在一个目录里的部分。

这一层不是什么：一个 Reforged 模式。我们从 SD 安装里画 SD 美术，`conversation.json` 被刻意忽略。
`war3mapSkin.w3u` 和同类看起来也像一套该忽略的 HD 对象集，**并不是**：它们同样为 SD 携带每个对象
的美术和 NAMES，而且地图可能依赖它们（见下文 "Test of Balance"）。

## 量了什么

开发者点名的三张地图，跑过仓库自己的解析器：

| | Test of Faith Reborn v3.00 | Balanced Hero Survival v0.70 | Test of Balance v1.24 |
|---|---|---|---|
| 来源 | hiveworkshop 316329 | epicwar 336331 | wc3maps 398959 |
| 编辑器构建（w3i） | 2.0.4.23745 | 1.36.1.21015 | 2.0.3.23101 |
| `war3map.w3i` | **v33** | **v31** | **v33** |
| `war3map.w3e` | **v12** | v11 | **v12** |
| `.w3u/.w3t/.w3a/.w3d/.w3h/.w3q` | **v3** | **v3** | **v3** |
| 脚本 | **`war3map.lua`**，1.8 MB，压缩成一行 | `war3map.j`，1.1 MB | `war3map.j`，850 KB |
| 美术 | 23 BLP、2 MDX、4 FLAC、2 TGA | 71 BLP、47 MDX、22 FLAC | 70 BLP、59 MDX、23 FLAC |
| 解析失败的 MDX | 0 / 2 | 0 / 47 | 1 / 59（v1100 —— 现已能读，见长尾） |

我们能读 w3i ≤ v31（部分）、w3e v11、对象数据 v2、JASS。加粗的全部读不了。

有两件**不是**问题，因为看起来像问题才去查的：归档是普通 MPQ v1 且每个 entry 都能解码
（Huffman+ADPCM 补丁覆盖了音频），以及 `war3map.wts` 是带 BOM 的 UTF-8 —— 而
[`parseWts`](../../src/jass/wts.ts) 已经剥掉它、[`mapInfo.ts`](../../src/world/mapInfo.ts)
已经按 UTF-8 解码。

## 按咬人顺序排列的阻塞点

### 1. `war3map.w3i` v32/v33 —— 一次硬失败，且它门控其余全部

mdx-m3-viewer 的 w3i 读取器止于 v31。**v32 追加两个 int，v33 再追加第三个。** 用三个额外 int
重建两个 v33 文件，各自消耗到最后一字节并给出连贯的 players 和 forces；HiveWE 的
`src/base/map_info.ixx` 给它们命了名，还点出两个 viewer 弄错的：

| 在之后 | 字段 | viewer 叫它 | 是什么 |
|---|---|---|---|
| v28 | `lua` | `scriptMode` | 0 = JASS，1 = Lua |
| v31 | `supported_modes` | `graphicsMode` | 1 = SD，2 = HD，3 = both |
| v31 | `game_data_version` | `unknown1` | 0 = RoC，1 = TFT —— 读时挑表的版本（docs/editions.md，issue #428） |
| v32 | `default_cam_distance` | — | 三张地图里三个都读 1250 |
| v32 | `max_cam_distance` | — | |
| v33 | `min_cam_distance` | — | |

最后三个是地图自己的镜头距离，读出来后该归到 [`docs/camera.md`](../camera.md) 旁边，而不是塞进
临时字段。

今天这次抛错要付的代价：

* [`mapBrowser.ts`](../../src/ui/mapBrowser.ts) 捕获它并把行标为 **invalid —— 地图根本不出现在
  Custom Game 列表里**。这就是"我把地图放进 `Maps\Download` 然后什么都没发生"的全部。
* [`loadMapBytes`](../../src/world/map.ts) 直接抛，于是下游什么都不跑。
* `getBuildVersion()` 是门控 `war3map.doo` 和 `war3mapUnits.doo` 里 Reforged **skin id** 的东西。
  那套接线在 `map.ts` 里**已经正确** —— 它只是从来没收到构建版本，于是 doodads 和已放置单位也一起
  错解析。w3i 一能读就白送。

**同一个抛错还藏起安装自带 `Maps\Download` 里八张地图中的五张** —— Extreme Candy War、DotA、
Angel Arena、Custom Hero Survival、Bleach vs One Piece。它们是普通的 **v25**：w3i 被**地图保护器
截断**了（每个都在结构中间以一个孤零零的 `0xff` 结束）。`mapBrowser.readFolder` 的注释把它归咎于
"更新编辑器的格式"；那个诊断是错的，而修法是同一个形状 —— 见下一段。

所以 w3i 读取器需要**两个**性质，第二个和第一个一样值钱：版本感知，以及**部分宽容**。保留解析出来
的、其余的兜底，这正是 viewer 自己的 `loadMapInformation` 已经做的（`try`/`catch`，然后从部分填充
的解析器上读 `tileset` 和 `buildVersion`）。我们的是全有或全无，而那就是 bug。

### 2. 对象数据 v3 —— 每个自定义单位、技能和物品被静默丢掉

对象文件多了一层。在 `newId` 之后是 `int setCount`，然后每个 set 是 `int setFlags` 和
`int modCount`，再是 modifications：

```
v2:  oldId newId  modCount  mod*
v3:  oldId newId  setCount  ( setFlags modCount mod* )*
```

在三张地图全部六个对象文件上按字节验证 —— 每个文件消耗到最后一字节，`setCount` 恒为 1、
`setFlags` 恒为 0（这些 set 是 HD/SD skin 机制，一个只有 SD 的客户端从不需要在其中选择）。

当前解析器抛 `Modification: unknown variable type 6225920`，而
[`mapViewer.ts`](../../src/render/mapViewer.ts) 里每个加载器外面的 `try`/`catch` 把它吞了：
Balanced Hero Survival 加载时**少了 986 个自定义技能、622 行自定义单位和 284 个自定义物品**，
每一个都落回它的 base type。地图能跑，而且已经不是那张地图。

### 3. `war3map.w3e` v12 —— 每角八字节，不是七

地面贴图字段从 4 位扩到 6 位，因为 Reforged 取消了 16 tileset 上限（Test of Faith 用了 **42** 种
地面 tileset 和 **5** 种悬崖 tileset）。flags 跟着上移：

```
v12:  uint16 texture_and_flags   texture = &0x3F   ramp = &0x040  blight = &0x080  water = &0x100  boundary = &0x200
v11:  uint8  texture_and_flags   texture = &0x0F   ramp = &0x10   blight = &0x20   water = &0x40   boundary = &0x80
```

然后照旧是 `uint8 variation` 和 `uint8 cliffTexture<<4 | layerHeight`。先从字节推出来（6 位恰好
装下 42 种贴图，第 4 字节的两个空位扛着两个 RARE flags —— 66 049 个角里有 1377 个 ramp、52 个
blight），再对着 HiveWE 的 `terrain.ixx` 确认，它读的正是这个、并且默认写出版本 12。

这一个**不抛错**。`parseW3E` 每角读 7 字节，于是走出行尾 —— 静默的地形损坏，这份清单里最糟的
失败模式。

### 4. `reforged` flag，就躲在修复 1 背后

`loadMapInformation` 在 `buildVersion > 131` 时置 `solverParams.reforged = true`，那个 flag 把贴图
查找切到 **`.dds`**、要求 Reforged 的 `*Skin.txt` 对象表、并把 mdx handler 里的队伍颜色表从 16
扩到 28。1.30.4 安装里没有这些。

我们的地图是 build 136 和 200。所以 w3i 一解析，渲染器就翻进一个安装服务不了的模式 —— 阻塞点 1
的修复 *制造* 了这一个。**`reforged` 是 ASSET FLAVOUR 而 `buildVersion` 是 FILE LAYOUT，两者必须
不再是同一个问题。** 构建版本仍门控 doodad skin id；`reforged` 永远保持 false，因为我们从 SD 安装
里画 SD。

### 5. `Blz*` API —— 已经安全地降级，所以是质量问题而不是阻塞点

两张 JASS 地图上约 40 个不同名字，分三簇：

* **frame API** —— `BlzGetFrameByName`（一张地图里 ×258）、`BlzCreateFrame`、
  `BlzFrameSetText/Texture/AbsPoint/Size/Visible`、`BlzGetOriginFrame`、`BlzLoadTOCFile`、
  `BlzTriggerRegisterFrameEvent`。两张地图都自带 `.fdf` 和 `.toc`。
* **运行时对象字段** —— `BlzGetUnitRealField`/`IntegerField`/`BooleanField`、
  `BlzSetUnitIntegerFieldBJ`、`BlzSetAbilityRealLevelFieldBJ`、`BlzGetUnitAbility`、
  `BlzStartUnitAbilityCooldown`、`BlzGetItemAbilityByIndex`。
* **伤害引擎** —— `BlzGetEventDamageType`/`AttackType`/`WeaponType` 及其 setter。

解释器**对这一切已经宽容**：未知函数和未定义全局（`UNIT_RF_STRENGTH_PER_LEVEL`）各由
`warnOnce` 记一次并跳过。用安装自己的 1.30.4 `common.j`/`Blizzard.j` 跑 Balanced Hero Survival
的 `config()` **成功**，仅有的注记是三个不相干的 `Convert*` 桩。所以一张更新格式的地图在这一簇
未实现的情况下*能跑* —— 只是没有自定义 UI、字段不被修改、damage-type 读回是错的。

那些调用所带的常量（`UNIT_IF_LEVEL`、`ORIGIN_FRAME_GAME_UI`、`FRAMPOINT_CENTER`、
`FRAMEEVENT_CONTROL_CLICK`）住在我们没有、也绝不能随包发布的更新 `common.j` 里。**我们写自己的
prelude**，声明我们实现的 native 和它们所带的常量，在安装自己的 `common.j` 之后加载 —— 由我们的
代码陈述一套 API，就像六个 CASC native 已经做的那样。绝不搬暴雪更新的 `common.j`。

### 6. Lua

三张地图之一用 `war3map.lua`，`scriptMode` 1：一行 1.8 MB 的压缩代码，内含暴雪自己的 `__jarray`
helper。native 完全相同 —— 这是一个把已有 `registerNatives` 表绑进 Lua VM 的**宿主适配器**，不是
第二套引擎。

### 7. 长尾

* **每张地图 13–15 个在 1.30.4 里根本不存在的 base id** —— 单位 `Nmsr`、`Nswt`、`owad`、
  `nwzw`；物品 `war2`、`fgbd`、`engr`、`iotw`、`pdi2`、`scav`、`ritd`、`sxpl`、`vpur`、`ofr2`。
  安装的任何 SLK 或 txt 里都没有。base 缺失的自定义行建不出来、必须跳过 —— 但要**可见地**跳，
  因为猜一个"近似等价"正是 prime directive 禁止的那类发明。
* **MDX v1100** —— 三张地图 108 个模型里有一个解析失败，而且它不是 doodad：是 Test of Balance 的
  Sacred Pillar（`Obelisk.mdx`），整个抽签发生的地方。已在 viewer 补丁里修好
  （`parsers/mdlx/material.js`、`layer.js`）：v1100 material 没有 80 字节的 shader 名，而 layer 在
  shader-type id 之后带一个贴图 LIST —— `uint32 shaderTypeId, uint32 count`，然后每个贴图
  `int32 id, uint32 slot` 和一个可选 KMTF —— SD 渲染器只画 slot 0（war3-model 的
  `parseMaterials`，对着文件逐字节核过）。同时，模型 handler 不再把 v1000+ 文件变成 `.dds` 请求、
  也不再把 `reforged` 写进 SHARED solver params —— 阻塞点 4 在模型侧的孪生。由
  `tools/tests/render-mdx-v1100-test.cjs` 钉住。
* `war3mapSkin.txt`（地图自己的 war3skins 和 FrameDef 字符串覆盖）已读 —— 见下文 "Test of Balance"。

## 每个修复该住在哪里

| 修复 | 住在 | 为什么 |
|---|---|---|
| w3i v32/v33 字段布局 | **viewer patch** | 一个解析器：viewer 自己在 `loadMapInformation` 里读 w3i，为的是 tileset 和构建版本 |
| TOLERANT w3i 读取 | `src/compat/w3i.ts` | 只属于我们 —— viewer 已有自己的 `try`/`catch` 并依赖同样的部分填充 |
| `MapFormatProfile` + `unsupportedReason` | `src/compat/mapFormat.ts` | 在门口读一次，从那里携带下去 |
| 对象数据 v3 | **viewer patch** | viewer 自己为渲染应用 `.w3u` |
| w3e v12 corner | **viewer patch** | viewer 自己为地形解析 `war3map.w3e` |
| `reforged` ≠ `buildVersion` | **viewer patch** | 一行，在 `loadMapInformation` 里 |
| 1.31 声明 | `src/compat/prelude.ts` | 我们自己的 JASS，在安装 `common.j` 之后加载 |
| 1.31 frame API | `src/compat/frames.ts` | 1.30.4 里全不存在；经具名接缝注册 |
| 1.31 字段常量 | `src/compat/blzFields.ts` | 一张表，prelude 和 native 都从它生成 |
| 字段 GETTER | `src/jass/natives/blzFields.ts` + `game/jassHooks.ts` | native 就是 native；它读的行是注册表的 |
| hashtable | `src/jass/natives/hashtable.ts` | **不属于 compat** —— 1.30.4 自己的 `common.j` 声明了它们，只是没实现 |
| Lua 前端 | `src/compat/lua/` | 一个跑在 JASS runtime 之上的 Lua state；动态 import，所以是自己的 bundle |
| host functions | `src/jass/runtime.ts` + `interpreter.ts` | 6 行：native 与 JASS 函数之外的第三个注册表 |
| fengari 的 Node 假设 | **`patches/fengari@0.1.5.patch`** | 模块作用域里两处无保护的 `process` 读取 |

第一行在建的过程中挪过。宽容是我们的、版本知识是补丁的，因为 viewer **自己** 读 w3i —— 我们另写
一个读取器就是第二份、意见不同的答案，而那正是 w3e 和 w3u hunk 已经遵守的规则。

## 计划，以及已经落地的部分

每一步都能单独发布，每一步都不动 1.30.4 路径。Step 0–5 已进；step 6 没进，最后一段说明为什么。

**Step 0 —— 探针。DONE。** `pnpm map:compat`（`tools/map-compat.cjs`）：遍历一个文件夹，逐图打印
w3i / w3e / 对象数据版本、脚本语言、每个 entry 的解析状态、以及安装没有的 base id。
`pnpm map:compat:test` 让它变成测试 —— 任何 STOCK 格式地图（w3i ≤ 25、w3e v11、对象数据 ≤ v2）
停止可读它就失败。它是下面每一步的回归护栏、对"这张地图能跑吗"的诚实回答，也是本文所有数字的
量法。

**Step 1 —— w3i，以及它背后的 flag。DONE。** 解析器学会 v32/v33（viewer patch），读取变成宽容
（`src/compat/w3i.ts`）；`solverParams.reforged` 不再跟随 `buildVersion`。**这一步才让这些地图出现
并加载**，副作用是把开发者自己 `Maps\Download` 里五张地图放了出来。

**`war3map.w3i` 的每个读取器都必须是那个宽容的，一共有四个。** 先转了三个 —— `parseMapInfo`、
`classifyMap`、`loadMapBytes` —— 第四个漏了：跑在 `loadMap` 里的 `MapViewerScene.stampMapPathing`。
那里抛错既不藏行也不拒文件，而是在加载屏交棒*之后*中止整个 bring-up，于是玩家得到一块黑屏，
背后没有世界、也没有消息。Angel Arena Allstars 1.69f 的行一可见，做的正是这件事：列出、选中、
加载、黑屏。教训是通用的 —— 宽容读取只有在*每个*读取器都宽容时才宽容 —— 而找它们的 grep 是
`parsers/w3x/w3i`。

**Step 2 —— 对象数据 v3。DONE。** `w3u/modifiedobject.js` 里的一个版本分支，版本贯穿
`modificationtable`、`w3u/file.js` 和 `w3d/file.js`。三张语料地图的全部六个对象文件现已解析；
探针报告这里没有行的 base id。

**Step 3 —— w3e v12。DONE。** `w3e/corner.js` 里的版本分支，尺寸贯穿 `file.js`。安装里每张 v11
地图逐字节同样地读 —— 这正是 `--check` 断言的。

**Step 4 —— 地图跑不了时要说出来。DONE。** `unsupportedReason` 是唯一做决定的地方，行被 LISTED
并灰掉、悬停给出原因（`ListItem.disabled`/`title`、`.fdf-list-row.disabled`），地图搜索
（Ctrl+F，`ui/mapFind.ts`）跳过它。一张跑不了的地图现在是一句话，而不是一个消失的文件。

**Step 5 —— 脚本 API。DONE，按数据要求的形状而不是计划猜的形状。** 三件事改了设计，全是发现：

* **1.30.4 已经声明 97 个 `Blz*` native** —— 单位属性族、技能和物品 tooltip 族、整个特效族、
  `BlzSetEventDamage`、鼠标事件。那些是标准构建里普通的未实现 native，不是兼容工作，而且都不是
  一张更新格式地图最先绊到的东西。
* **最先绊到的是 `InitHashtable`。** hashtable 声明在 1.30.4 自己的 `common.j` 里，却**完全没实现**，
  这根本不是兼容缺口 —— 是缺了一族标准 native，而约 2010 年后写的每张地图都把状态存在里面。
  发现它缺失的地图不会大声失败：每次 `Save` 是空操作、每次 `Load` 返回 0，于是地图跑着、悄悄忘掉
  它知道的一切。现在在 `src/jass/natives/hashtable.ts`，`tools/tests/jass-hashtable-test.cjs` 钉住它
  赖以建立的三条事实。
* **字段访问器对我们的形状不对，被刻意留在外面。** `BlzSetUnitRealField` 改的是 ONE unit，而仓库
  完整的 meta-id → 字段路由（`data/objectData.ts` 里的 `UNIT_SETTERS`）写的是 `UnitDef`，也就是
  TYPE。为搭桥往 sim 里写一张按单位覆盖表，正是这一层不许做的侵入，所以这一族仍是记日志的默认值。
  1.30.4 声明的 setter（`BlzSetUnitMaxHP`、`BlzSetUnitArmor`、`BlzSetUnitBaseDamage` …）是已经有
  hook 的按单位那一半，是自然的下一批。*（已被取代：setter 现在写一个单位 —— 见下文
  "Test of Balance —— 浪涛下的引擎"。）*

随 hashtable 一起落地的：我们自己的 **prelude**（`src/compat/prelude.ts`），只声明 1.30.4 缺的
东西 —— 1.31 伤害事件、三个本地镜头字段、起始位置优先级对、`BlzCreateUnitWithSkin`，以及 frame
API 的类型、枚举和 native —— 加载在安装 `common.j` 与 `blizzard.j` 之间；
`EVENT_PLAYER_UNIT_DAMAGED` 经 `pumpDamageEvents` 和 `syncEventCaptures` 接好；
`BlzCreateUnitWithSkin` 作为丢掉 HD skin id 的 `CreateUnit`；以及 **frame 对象模型**
（`src/compat/frames.ts`）—— frame 存在、按 (name, create context) 被找到、记住自己的 point、text、
texture、visibility 和 enabled-ness、并交回稳定 handle。它还**不画**，而这个分离正是要点：在它之前
`BlzGetFrameByName` 回答 null，地图 UI 代码里随后的每次调用都是打扮成空操作的 null 解引用，也就是
脚本如何静默跳过它所在函数余下部分的方式。*（它现在会画了 —— 见 "Test of Balance —— 地图自己的
frame"。）*

用安装自己的库跑 `config()` 和 `main()` 量出的结果：语料里两张 JASS 地图都**跑到结束**，分别只有
六条和八条不同的 "safe default" 注记，一条 "undefined variable" 或 "unknown function" 都不剩。

**Step 6 —— Lua。DONE。** 三张语料地图之一是 `war3map.lua`，现在它能跑。

让它可处理的是**语言不同而 API 不不同**。一张 Lua 地图调用的每个名字都是这套引擎已有的三类之一：
引擎 native、安装自己 `blizzard.j` 里的 BJ、或一个 common.j 常量。Test of Faith Reborn 调用
`IsUnitAliveBJ` **381** 次、`ForGroupBJ` **139** 次 —— BJ 层就是一张 Lua 地图的大半。所以
`src/compat/lua/` 是一个 FRONT END，不是第二套引擎：一个 Lua state（**fengari**，纯 JS，Lua 5.3
—— 1.31 发布的那个版本），其全局解析进正在运行的 JASS runtime。

五件事是设计，每一件都是 API 的形状逼出来的决定：

1. **未知全局解析进 runtime。** `_G` 得到一个 `__index`，先读 JASS 全局 —— **live，绝不缓存**，
   因为 blizzard.j 几乎每次 BJ 调用都写 `bj_lastCreatedUnit`，缓存的拷贝在脚本第二次看时就是谎话
   —— 然后是一个 callable，它被缓存回 `_G`。`__newindex` 写穿到一个已存在的 JASS 全局，于是地图
   的 Lua 和安装的 blizzard.j 永不持有同一个变量的两份拷贝。
2. **handle 是 light userdata**，按 handle id 驻留。Lua `==` 于是就是 JASS `==` 的 handle 身份，
   `type()` 像真实客户端那样答 `"userdata"`，而 handle 能作 table key。handle 表完全不变。
3. **交给引擎的 Lua 函数变成具名 host function。** `TriggerAddAction(t, Foo)` 把 `Foo` 注册进新的
   `Runtime.hostFunctions` 并给 JASS 一个普通 `code` 值，于是 trigger action、boolexpr、timer
   handler 和 `ForGroup` 回调都不变。身份放在一个以函数本身为键的 Lua table 里，所以同一个函数
   交两次是一项。
4. **wait 是一次 coroutine yield。** 每次进 Lua 都在一个 Lua coroutine 里跑，`TriggerSleepAction` /
   `PolledWait` 让它 yield。解释器的线程协议本就是 yield SECONDS 的 generator，于是两者精确嵌套
   —— 这就是为什么解释器里的接缝是六行而不是一个调度器。那是 trigger ACTION。Lua TIMER
   CALLBACK 或 trigger CONDITION 里的 wait 永不结束 —— 它后面什么都不跑 —— 因为 Reforged 就是
   这样（Hive "Facts Megathread" fact 58）；coroutine 在 wait 处被关闭（`Interpreter.hostTimerG`，
   宿主的 `call`）。JASS timer handler 仍能 wait：那条事实是关于 Lua 的，而 1.30.4 的 JASS 在那里
   未测量。
5. **地图自己的全局按 NAME 发布** —— `config`、`main`、以及每个 `Trig_*_Actions`。那才是让地图
   能启动的东西，也让 blizzard.j 的 `ExecuteFunc("…")` 能找到一个 Lua trigger。

**`CreateAllUnits` 在 Lua 里也仍是 record-only。** 引擎从 war3mapUnits.doo 放置地图预置的单位，
所以 JASS 解释器把 `Runtime.spawnDepth` 围在脚本自己的 `CreateAllUnits` 外，它的 `CreateUnit` 行
只 ADOPT 已经站在那里的东西。Lua 地图的 `main` 调用一个解释器从不进入的 Lua 函数，于是宿主把那个
全局包在同样的作用域里（`scopeRecordOnly`）。没有它，一张 Lua 地图**每个**预置单位都站两份 ——
Sunhoof Mesa ATR 开局有 231 个单位而不是 127：每个 creep 营地、金矿、Tavern 和 Mercenary Camp
都两份。

除此之外，还有两件 Lua 地图需要而 JASS 不需要的：**`__jarray`**（JASS 数组在 Lua 模式下是一张
table，未写过的下标读出该类型的默认值 —— 语料地图调用它 390 次，其 trigger 声明的每个数组一次）
和 **`FourCC`**（JASS 把 rawcode 写成字面量 `'hfoo'` 而 Lua 不能，所以每张编译过的 Lua 地图都通过
它转换 id）。`FourCC` 用 JS 写而不是写在 Lua prologue 里，好让它产生与词法器给 JASS 字面量的同一个
32 位值，连符号一起。

**不支持什么，并且明说：** 经 Lua 调用的 JASS BJ *里面* 到达的 wait。进解释器的桥是一次普通 JS
调用，Lua 不能跨它 yield（"attempt to yield across a JS-call boundary"），于是这样一次调用不睡
觉地继续下去并记一次日志 —— 与 JASS condition 里的 wait 得到同样的回答。正因为如此，要紧的两个
函数在宿主里被拦截而不是路由去 blizzard.j，守卫是 `lua_isyieldable`：否则 chunk 自身顶层的 wait
会抛 Lua error 并在加载时把整张地图的脚本带崩。

**安全。** 地图是玩家下载来的不可信内容。state 打开标准库，然后拿走沙箱的每一扇门 —— `io`、
`package`、`require`、`dofile`、`loadfile`、`collectgarbage`、`debug` —— 于是地图脚本能计算并调用
游戏 API，仅此而已。那是 Reforged 自己的清单（Hive "Facts Megathread" fact 2），它保留了我们以前
也拿走的两样：

* **`load`**，只用于 TEXT chunk —— 地图要的无论什么 mode 里的 "b" 都被划掉，于是一个精心构造的
  binary chunk（字节码能打破 VM 不变量的唯一途径）被 Lua 自己的消息拒绝。它的环境仍默认是沙箱化的
  全局。
* **`os.clock`、`os.date`、`os.difftime`、`os.time`** 以及 `os` 里没有别的，按 GAME 的时钟而不是
  机器的时钟回答（`src/compat/lua/osLib.ts`）：`os.clock()` 是游戏时间，`os.time()` 是一面挂钟，
  从一个由对局 seed 得出的日期起步（2020-01-28 加最多一年）并按游戏时间走，`os.date` 用 C locale
  的名字按 UTC 读它。真时钟在 lockstep 对局里会 desync、在它的 replay 里给出不同答案；带 seed 的
  起点让 `math.randomseed(os.time())` 每局滚得不同。

**确定性**，因为 sim 是 lockstep：`math.random` 和 `math.randomseed` 用的是 GAME 的流 ——
`GetRandomInt` 和 `SetRandomSeed` 所用的那个，与 Reforged 一致（Hive "Facts Megathread" fact 7：
`SetRandomSeed(42)` 之后 `math.random` 滚出 `GetRandomInt` 会滚的）—— 它从对局 seed 起步、是
runtime 的一个字段，于是每个客户端的 Lua 滚同样的数、replay 再滚一遍。
一个小数上界被截成整数，和每个 native 截 real 一样，
而标准 Lua 5.3 在那里是报错：Kobold Kingdom v2.0 用 0.85 的 scale 掷
`math.random(scale*100, scale*110)`，它五个挖掘点里有三个始终没加载完。
fengari 是确定性的纯 JS
解释器，宿主不加时钟、不加 locale、也不遍历顺序可能不同的 JS `Map`。要留意的一件事是遍历
`pairs(_G)` 并 ACT 于其顺序的地图；宿主自己在加载时做一次，并在使用名字前排序。

**上下界写反了也是一次滚动**，对 `GetRandomInt`、`GetRandomReal` 和 `math.random` 都一样：引擎把两者之间的
**距离**加到第一个上，于是 `GetRandomInt(5, 1)` 滚出 5 到 9（在真实客户端上测得，lep 的 jassdoc 关于
`GetRandomReal` 及其 issue 151）。标准 Lua 在那里抛 "interval is empty"，我们也曾如此：Kobold Kingdom 把一次
Gold Rush 挖掘的大厅放在 `math.random(0-360)`，本是 `(0, 360)` 的笔误，于是它的大厅、矿、塔和矿工从不出现，
计数器停在 0/200。

**一个 native 可以用过少的参数调用。** JASS 不能，Lua 能，缺的那些是 nil。桥把调用补到 common.j 所声明的
参数个数（`Runtime.nativeArity`），于是 native 读到 0、false 或 null；不够时它撞上 `undefined` 而什么也不做。
Kobold Kingdom v2.0 不带第三个参数调 `SetHeroLevel(unit, lvl)`，它 45 级的英雄一直停在 1 级。

**没有 NaN 或无穷进入引擎。** Reforged 的 Lua 不产生它们 —— `0/0` 是 1.0、`1/0` 是 2^127、
`100/0` 是 0、`math.sqrt(-1)` 是 0（fact 4）—— 而 fengari 按 JavaScript 的方式做除法。所以在
fengari 的 VM 里补丁了除法（`luai_numdiv`，patches/fengari@0.1.5.patch：零除数把被除数按 2^127
缩放、超出单精度浮点范围的结果是 0，`0/0` 是 1.0 —— 我们对三个量到答案的拟合），`math.sqrt`
被替换（负数为 0），而在每个 Lua 值进入引擎的唯一门口（`host.ts` 里的 `read`），由别的方式产生的
NaN（`math.huge - math.huge`）变成 1.0、无穷变成 ±2^127。`math.huge` 本身在脚本里仍是 inf，与
Reforged 一样。

**浮点是 SINGLE float，且算术朝零舍入**（issue #438）。Reforged 的 Lua 是 5.3，用 32 位整数和
单精度浮点构建（fact 1），它的 `+` 和 `*` 落在刚好 UNDER 该在的位置（fact 3）：`0.1 + 0.2` 是
0.299999982、`10 * 0.7` 是 6.99999952 且 floor 成 6、一个按 0.1 步进的 `t < 1` 循环跑十一次、
0.03 加 120 000 次是 3585。fengari 的整数本就是 32 位；它的浮点是 double，于是补丁在
`llimits.js` 里做两处改动。脚本 HOLD 的每个浮点是最近的 single（`luai_numf32`，经
`TValue.setfltvalue`、`lua_pushnumber` 和编译器的常量），每个浮点 RESULT ——
`+ - * / % ^ //` 和数值 `for` 的步长 —— 是精确结果朝零切到 single（`luai_numtrunc`）。只量过
`+` 和 `*`；其余取同样的舍入，因为舍入模式是整个 VM 的一项设置。fact 3 的每个数字都精确出自
这两个函数（`tools/tests/jass-lua-test.cjs`）。浮点按 Lua 5.3 打印 single 的方式 PRINT
（`luaconf.h` 的 `LUA_FLOAT_FLOAT`，`"%.7g"`），否则 `tostring(0.1)` 会读作 0.10000000149012。
JASS real 也是单精度（`jReal`，src/jass/values.ts），所以过桥的数在两侧都是同一个 single —— 但
JASS 算术舍入到 NEAREST single 而不是朝零：朝零舍入只在 Lua 里量到，在 JASS 里它会让 Blizzard.j
自己的 `PercentToInt(100, 127)` 变成 126。在 JASS 被量过之前，这留给开发者决定。

没有复现的：游戏的 `math.sqrt` / `SquareRoot` 结果略 HIGH（`sqrt(25)` 是 5.00006676，fact 5），
`sin`/`cos` 在第六位小数上偏（`sin(30°)` 是 0.499999851，fact 6）。那些是游戏自身某个近似的形状，
两个数据点定不住 —— 常见的位技巧和 Newton 步平方根都给不出 5.00006676 —— 所以在近似被更广泛地
量出之前，我们的是精确函数舍入到 single。

在语料地图上的结果：**发布了地图自己的 10 645 个函数，`config()` 和 `main()` 跑到结束，635 次
trigger 注册**，仅剩的注记是三个 `Convert*` 桩和两个 native（`SetSkyModel`、
`SetPlayerAbilityAvailable`），一张 JASS 地图以完全相同的方式缺它们。

`unsupportedReason` 现在只有一个子句而不是两个 —— 一张 Lua 地图就是普通的一行。

**Step 7 —— 对象 FIELD 访问器。** 端到端测两张 JASS 地图，只剩一个兼容缺口，而且它有玩法效果而非
观感上的：`BlzGetUnitIntegerField(u, UNIT_IF_PRIMARY_ATTRIBUTE)` 读成未定义全局，于是 Balanced Hero
Survival 的特质系统 —— 它问十二次一个英雄建立在哪个属性上 —— 把每份加成放在同一个地方。

修法正是先前注记预言的形状。**一张表**
（[`src/compat/blzFields.ts`](../../src/compat/blzFields.ts)）命名每个常量及它读什么；prelude 的
`globals` 块由它 GENERATED，native 的查找是同一个数组，于是两者绝不可能对某个 index 意见不同。
index 是我们自己的，理由与伤害事件相同：`ConvertUnitIntegerField(n)` 从不出现在地图文件里 —— 地图
写的是 NAME。

**这族里有一个值不是我们的**，因为地图把它当字面量比较。Balanced Hero Survival 在自己的特质
trigger 里定主属性，每个分支修改它刚测过的属性 —— `== 1` → `bj_HEROSTAT_STR`、`== 2` →
`bj_HEROSTAT_INT`、`== 3` → `bj_HEROSTAT_AGI` —— 所以 **1 = strength、2 = intelligence、
3 = agility**。这刻意不是 World Editor 自己的顺序：`UI\UnitEditorData.txt` 的 `[attributeType]`
读 `00=AGI, 01=INT, 02=STR`，那是下拉框的顺序，与 native 回答的值是不同的东西。Test of Balance
在同一字段上用同样三个值，佐证了这个集合但没能消歧。

**getter 读的是 TYPE 行**，出自其它一切都在读的同一个注册表 —— 于是地图自己的 `war3map.w3u` 编辑
按构造就在答案里。**setter 被拒绝**，只一次、只在一处：`BlzSetUnitRealField` 改 ONE unit 而我们的
对象数据路由写 TYPE（`UNIT_SETTERS`），搭桥需要在 sim 里一张按单位覆盖表，那是对标准构建而不是对
这一层的改动。*（已取代 —— 那张表现在存在了，`SimUnit.fieldOverrides`；见 "Test of Balance ——
浪涛下的引擎"。）* 一个我们声明却答不出的字段记一次日志并返回类型默认值 —— 声明了比缺失好，因为
未定义全局在 Lua 里是硬错误、在 JASS 里是静默 null。

`tools/tests/jass-blz-fields-test.cjs` 钉住这些值、默认值、拒绝，以及 prelude 与表仍共享 index。

## Step 8 —— native 积压

格式能读之后，一张更新格式地图剩下的问题是**运行时 API**，而它的规模是一次测量而非意见：

```
pnpm jass:coverage --maps "Warcraft III/Maps/Download" --calls
```

`--maps` 把覆盖率工具指向更新格式语料而不是整个安装 —— 安装自带那 200 多张地图是暴雪的，它们的
排名对今天从 Hive 下载的地图调用什么毫无发言权 —— 而 `--calls` 按 call SITES 排名，而不是按有多少
地图提过一次某 native，前者才说明一个东西有多承重。工具问的是真实注册表
（`buildInterpreter(['']).rt.natives`），不是源码文本，因为一族可以用源码从未拼出的名字注册：
`natives/hashtable.ts` 在循环里造四十对 `Save<Type>Handle`/`Load<Type>Handle`，字符串扫描把八十个
全报了 —— 光 DotA 就约 450 个 call site —— 报成缺失的、其实早已做完的工作。

基线，2026-09-21：**136 个 native，5019 个 call site**。一个缺失的 native 记一次日志并返回安全
默认值，所以地图 RUNS 而那一个系统静默什么都不做 —— 这就是为什么语料里两张 rebalance 地图能启动
却毫无生气，它们全部内容都是 `Blz*` 访问器。

工作按 pass 推进，最大的先做，每个自带测试、每个重新测量：

| pass | 族 | sites | 已落地 |
|---|---|---|---|
| 1 | 英雄属性 —— `Get`/`SetHeroStr\|Agi\|Int`、`SuspendHeroXP` | 452 | ✓ |
| 2 | `Get`/`SetWidgetLife`、`GetWidgetX/Y`、`UnitDamageTarget` | 196 | ✓ |
| 4 | `Is…` 谓词、`GetWorldBounds` | 1199 | ✓ |
| 5 | `GetTriggerEventId`、eval/exec 计数、`TriggerRemoveAction/Condition` | 562 | ✓ |
| 8 | `SetPlayerAbilityAvailable` | 420 | ✓ |
| 3 | `BlzGet/SetUnit…` 属性访问器 | 687 | ✓ |
| 9 | `Blz…` 技能 native —— 按单位 disable/hide、时钟、消耗、文字、图标 | 576 | ✓ |
| 6 | 召唤事件、`GetSummonedUnit`/`GetSummoningUnit`、`UnitApplyTimedLife` | 200 | ✓ |
| 7 | `ReviveHero`、`ReviveHeroLoc` | 72 | ✓ |
| 10 | 脚本往世界上画的东西 —— 自己的闪电、`BlzSetSpecialEffect…` 变换、ubersplat、image、地形贴图、水色；以及 `GetLocationZ` | 127 | ✓（`SetSkyModel` 此后，见下） |
| — | `GetUnitDefault…` 族、`GetUnitAcquireRange`、以及真正做点什么的 `SetUnitAcquireRange` | 303 | ✓ |
| 11 | 应用地图自己的 `war3mapMisc.txt`（无 native —— 每个系统读的常量） | — | ✓ |

5019 → 4371 → 3172 → 2610 → 2190 → 1503 → 927 → 655 → 528 → **225** 个 call site（36 个 native）。

那两批里比代码更值钱的两条发现：

* **英雄属性是 DERIVED，所以 setter 必须写 base。** `recomputeStats` 每 tick 从
  `baseStr + strPerLevel × (level − 1) + items + buffs` 重算 `u.str`，所以一个写 `u.str` 的
  `SetHeroStr` 会读回正确一次、下一帧就没了。它写 `baseStr`，按英雄已累积的成长解出来 —— 与一本
  tome 做的事相同。`includeBonuses` 这个 native 自己的第二参数，是那两个数之差，且是真区别：读
  unbonused 值的地图在问英雄裸体值多少，用另一个回答会让它穿戴的每件物品算两遍。
* **`attacktype` 枚举的头两项是交叉的**，而且安装把话说明了。`UI\TriggerData.txt` 用 World Editor
  在旁边打印的字符串给每个常量命名：

      AttackTypeNormal=1,attacktype,ATTACK_TYPE_NORMAL,WESTRING_UE_ATTACKTYPE_SPELLS
      AttackTypeMelee =1,attacktype,ATTACK_TYPE_MELEE, WESTRING_UE_ATTACKTYPE_NORMAL

  所以 JASS 的 `ATTACK_TYPE_NORMAL` 是伤害表的 **Spells** 行，`ATTACK_TYPE_MELEE` 是 **Normal**
  行。按显然的读法反过来，自定义地图里每个 trigger 的伤害对每一击都被错误的列评级 —— Spells 对
  除 Hero 和 Divine 外全是平 1.0，Normal 对 Medium ×1.5、对 Fortified ×0.7，两者从不同一个数。
  （顺便记清哪套甲是哪套：×0.7 那行是 FORTIFIED。Normal vs Heavy 是平 1.0；Heavy 真正的弱点是
  Magic ×2.0。）

`UnitDamageTarget` **不是** `applyDamage`。那是 ATTACK 路径，一击带着挥击滚出的 procs —— Bash、
法球、吸血、荆棘 —— 而 trigger 伤害一个都不带。它带的是伤害表和目标护甲，因为传 `attacktype`
就是为了这个，于是它带着两个已乘好的乘数落到 `landDamage` 上：与一个技能落下的同一个接缝。
`DAMAGE_TYPE_UNIVERSAL` 是唯一绕过两者、并连同绕过魔法免疫的 damagetype。

### Pass 4 —— 谓词

二十来个 `Is…` native，它们比体量更值钱，因为都是 CONDITION。一个未实现的 native 返回类型默认值，
而 boolean 的类型默认值是 FALSE，所以一个没被回答的谓词不会降级地图的行为 —— **它会反转它**。
DotA 把大半目标选择门控在 `IsUnitVisible` 上，没有答案时那 153 次调用全说"没人看得见它"：
一个其技能相信视野里永远什么都没有的 AoS。

那一族里三件不明显的事，每件都由证据而非口味定下：

* **`IsUnitInRange` 量到 COLLISION**，不是中心到中心 —— `distance + both radii` —— 因为在这套 sim
  里"in range"到处已经是这个意思（`distSkip`：武器射程、技能施法距离、获取扫描）。一个用第二种
  方式问同一问题的脚本，对站着不动的同样两个单位会得到与引擎不同的答案。
* **`IsTerrainPathable` 在地形 NOT pathable 时返回 TRUE。** 名字说的是反的，而安装直白地给出规则
  而不是留给传说 —— `UI\TriggerStrings.txt` 把包它的 BJ 命名为 "Terrain Pathing Is Off" 并解释：
  *"Terrain pathing is off if it is not pathable to the given pathing type. For example,
  'Buildability' is off if the pathing cell is unbuildable."* 按名字的字面读，自定义地图里每一次
  "我能在这儿放东西吗"的检查都反过来答，比什么都不答更糟。
* **`IsUnitVisible` 不是 `fogHides`。** 后者是关于 DRAWING 的，而绘制会把你侦察过的建筑作为记忆
  留在雾里 —— 对模型正确，对这个问题错，因为一个脚本在答案是一张五分钟前的画时问"这个玩家能
  看见它吗"，被告知了 yes 而它要的是 no。它要 NOW 的眼睛：单位自身位置上的 `fogBlocksAt`，加上
  两件会把单位从本该看见它的眼睛前藏起来的东西（`ShowUnit(false)`、未被侦测的隐身）。

视野那一半住在 `VisionSet` 上，经 `visionHooks` 而不是 `simHooks` 到达 JASS：答案属于一个
viewpoint，在别处回答它会让脚本相信某玩家能看见的东西与该玩家实际被展示的东西漂移。
common.j 对一个单位问五个不同问题（visible / fogged / masked / invisible / detected）、对一个点
问三个，它们是五个和三个问题而不是一个带变体的 —— 一个在 BLACK 里的单位是 masked 而非 fogged，
native 的存在正是为了区分它们。

### Pass 5 —— event id 属于 REGISTRATION

地图把同一个 trigger 注册到多个 event 上，再按 `GetTriggerEventId()` 分支 —— 语料里最常见的比较是
`EVENT_UNIT_DEATH`（114）和 `EVENT_UNIT_DAMAGED`（72），通常在同一个 trigger 上 —— 所以 id 取自
匹配上的那次注册，并交回地图注册时用的那个 handle。隐式注册器（timer、region、聊天行、dialog）
不带常量，它们通过在 runtime 自己的全局里 BY NAME 查 `common.j` 常量来命名（`IMPLIED_EVENT`），
于是不重打任何 index。

### Pass 8 —— `SetPlayerAbilityAvailable` 拿的是按钮，不是技能

两个 Hive 教程一致（hiveworkshop 225879、120518）：按 PLAYER，按钮离开卡片、技能不能用，但单位
KEEP 它 —— 冷却继续跑、进行中的施法不被打断、被动继续生效。所以只在一个技能被使用的地方
（`castUseError`、`issueCast`）和它按钮被画的地方问 —— 在那里 REMOVED，不是灰掉，后者是一个未研究
技能的样子。DotA 420 次调用里大半是 "disabled spellbook" 技巧，那还需要 `Aspb` spellbook，另说。

### Pass 3 —— 属性访问器是 1.30.4 的，而 index 是地图的

`BlzSetUnitBaseDamage` 及其一族在安装**自己**的 `common.j` 里：它们不是更新格式 native，只是没实现
的，而且不需要按单位覆盖表，因为单位本就拥有自己的 base（`baseMaxHp`、`baseArmor`、
`weapon.baseDamage/baseCooldown/baseDice`，由 `recomputeStats` 叠上去）。每个 setter 意味什么写在
`SimWorld.unitStat`：最大生命、最大魔法和护甲是 TOTALS，base 在今天的加成下解出（护甲有出处 ——
hiveworkshop 319734），生命池在新上限下保持 ABSOLUTE（317026），而英雄的 "Damage Base" 要把起始
主属性从 sim 的拷贝里拿回去。

这些写下的东西活得过一次 DEATH：复活的英雄是同一个单位，所以 `SimWorld.heroKeep` 把每一项随倒下的
英雄归档、复活再放回去。Test of Balance 每波复活倒下的人且不重新应用任何东西，于是它的 Base Damage、
护甲和冷却奖励以前只撑到英雄第一次死。

**武器 index 从 0 还是 1 数取决于 MAP**："in 1.30 or lower, the function is 1-indexed, but in 1.31
and newer, it is 0-indexed"（hiveworkshop 319334）。我们的 1.30.4 从 1 数；两张 rebalance 地图由
1.36 和 2.0 编辑器保存，108 次调用里 81 次传 index 0。一张 1.31+ 编辑器写的地图只可能在 1.31+
客户端上跑过，所以 `MapFormatProfile.blzIndexBase` 是 `editorBuild >= 131 ? 0 : 1`，并以一个普通
数字到达 runtime，好让没有 native 需要 import `src/compat/`。sim 还记录每个武器真正的 SLOT：SLK
解析器和 sim 都跳过未声明或无武器的槽，所以列表位置不是槽。

通用 `BlzSetUnit*Field` setter 看过并被刻意留作 REFUSED —— 理由写在 `natives/blzFields.ts` 的拒绝
处：它们是编辑器的 BASE 列而非 totals，对英雄无法还原；语料设置可路由的那些零次；而它确实设置的
两个（armor/defense TYPE，全是 Bribe's Damage Engine）是一次 save/restore 往返，其 getter 目前答 0，
路由它们会损坏护甲类别。

### Pass 9 —— 等级像武器一样数，disable 与 hide 是计数器

技能 LEVEL 按地图从 0 或 1 数，与武器一样：1.31 的 `BlzSetAbility…` 族 "require 0-indexed levels
instead of 1-indexed"（hiveworkshop 316163），在挪动武器的同一个补丁里，而这里每张更新格式地图都
传 `GetUnitAbilityLevel(u, a) - 1`。于是 pass 3 的 flag 变成 `blzIndexBase` 并服务两者。

`BlzUnitDisableAbility` / `BlzUnitHideAbility` 是 COUNTERS："increase/decrease counters on each usage
… switches … state only when moving over the 0 even line"（312477），所以禁用两次的地图必须启用两次
（312184），而且 "the counters reset when the ability is lost" —— 当它们住在单位自己的技能条目上时
这是白送的。被禁用的按钮留在卡片上、灰掉；被隐藏的（或带 `hideUI` 的 disable）离开它，且 "hide
also disables"。`hideUI` 把 hide 计数器随 disable 一起挪，这与语料里每次调用都吻合（它们成对出现）。

文字和图标是 PRESENTATION，合成在 `RtsController` 上而不是 `simHooks` 里，因为地图在
`GetLocalPlayer` 块内重写它们，而 world-writing 守卫在那里拒绝 `simHooks`。它们作为 CLONE 进入技能
注册表的 per-map overlay，于是不泄漏到下一张地图。做这件事找出一个 HUD bug：命令卡只在 per-button
key 变化时重画，而那个 key 从来不需要图标或标题 —— 以前它们不可能在对局中变化。标题现在在里面了；
图标（一个 data URL，每帧重建）改为按 slot 比较。

刻意没做的：`BlzSetUnitAbilityCooldown`/`…ManaCost`（对一个 per-type 值的按单位覆盖，调用零次），
所以它们的单位级 getter 答类型 —— 在没有什么能改过它时是精确的。

### Passes 6 和 7 —— 一个单位的生命周期

召唤事件的 SUBJECT 是召唤者：安装把它写为 "'Spawns A Summoned Unit'" 且把生成者当 "A unit"
（`UI\TriggerStrings.txt`；hiveworkshop 264641），所以 `GetTriggerUnit` 是召唤者、玩家事件归档在
召唤者的 owner 下。它在召唤 EXISTS 时抛出 —— 模型加载之后、它有 id 的第一刻 —— 且在幻象搭好之后，
于是 DotA 的 `IsUnitIllusion(GetSummonedUnit())` 答 true。一次 TIMED 抛出现在点名它的施法者；
Resurrection 不点名任何人，也不是召唤。`UnitApplyTimedLife` 是交给任意单位的召唤时钟，并不把它变成
召唤（Dispel 和召唤 XP 因子读 `isSummon`）。

`ReviveHero` 是拿掉祭坛的 ALTAR 复活：英雄带着它死去时的 id 回来（于是地图留着的 handle 又是这个
英雄），带着等级、rank、物品和名字，以及祭坛的 vitals —— MiscGame 恰好有两套，Revive 和 Awaken，
而一个 trigger 的是 Revive（满魔复活的标准建议是事后自己设魔法，hiveworkshop 115134）。祭坛从不会
面对的三件事：FOOD 门控它（"doesn't work if the food cost of the hero is higher than how much food
you have"，hiveworkshop 263960 / 241073）；一个在祭坛 QUEUED 的英雄，其祭坛任务经玩家自己的
`canceltrain` 命令取消、含退款，否则祭坛之后会以它现在活着所用的 id 再生成它一次；以及一个
trigger 不等尸体消散，所以还在场上的尸体会被从场上取走。

### Pass 10 —— 脚本往世界上画的东西

四族、一个想法：由 SCRIPT 拥有的表现，在宿主的屏幕上，就像 `AddSpecialEffect` 已经是那样（都不中继
给远端客户端）。下面每条规则都出自 lep.nrw/jassbot 的一页或一个 Hive 帖，在代码处引用。

* **Lightning**（`natives/lightning.ts`，70 sites）是没有寿命、没有淡出的 Chain Lightning 带子，
  串在脚本移动的 POINTS 之间。普通 `AddLightning` "attaches to the ground"（hiveworkshop 278746）；
  Ex 形式的 z 是 ABSOLUTE —— blizzard.j 自己的 `AddLightningLoc` 把 `GetLocationZ` 直接传进去。
  `checkVisibility` 为 true 时它在雾里隐藏。
* **`GetLocationZ` 到处答 0**，这是这一 pass 差点带着上线的陷阱：抬高地上的一道 GUI 闪电
  （Echo Isles 的基地在 z ≈ 590）被画到地下。它现在问 SURFACE —— 地形、可行走甲板、水面 ——
  而 `BlzGetUnitZ` 是那个加上单位的遮挡高度（unitUI `occH`），不是它的飞行高度。
* **Effect 变换**（`natives/effects.ts`）：每个位置是绝对量，X/Y/Z 各自只动自己的轴（jassbot 记了
  一个 "1.29-??" 的 bug 会重置另两个；调用这些的地图是为一个没有它的客户端写的）。没有一个作用于
  附着效果。`BlzPlaySpecialEffect` 按 NAME 挑 clip —— 先动画词，再取该效果 sub-animation tag 的
  最多数（`render/effectAnim.ts`）；`ConvertAnimType`/`ConvertSubAnimType` 从未注册，于是每个
  `ANIM_TYPE_`/`SUBANIM_TYPE_` 常量都是 null。TimeScale/Time 留在外面：文档没定下 normal 是 1.0
  还是 100。
* **Ubersplat、image、tile、水**（`natives/imagery.ts`）。一个脚本的 ubersplat 播它那行的
  Start → Middle → End 颜色包络；`SetUbersplatRenderAlways` 抬起雾规则。一张 image 同时需要
  `SetImageRenderAlways` 和 `ShowImage`，而 `SetImageRender` 什么也不做。`SetTerrainType` 的
  面积是 World Editor 的 BRUSH，从安装自己的笔刷图标读出来（`render/terrainBrush.ts`：尺寸 1–5 的
  圆覆盖 1、5、21、37、61 个点）；一个地图调色板没有的 tile 被 LOADED，最多 16 个
  （hiveworkshop 339901），viewer 把它放在 blight 贴图之后。`SetWaterBaseColor` 乘 tileset 的四种
  水色，顶住 viewer 异步读 Water.slk。

刻意没做：`SetUbersplatRender` 和 `SetImageAboveWater`（没有资料说它们做什么）。`SetSkyModel` 在这里
被押后，因为当时没有东西画天空；现在已经做了（`render/sky.ts`，下面的 Test of Balance 一节）。
测试：`tools/tests/jass-lightning-test.cjs`、`tools/tests/jass-effect-blz-test.cjs`、
`tools/tests/jass-imagery-test.cjs`、`tools/tests/sim-effect-anim-test.cjs`、`tools/tests/sim-terrain-brush-test.cjs`。

### `GetUnitDefault…` —— 类型，哪怕单位已经不在

单是 `GetUnitDefaultMoveSpeed` 就有 284 个 call site，其中 268 个是 Test of Faith 的 "can this move"
过滤器。这一族答 TYPE 的行（`unitTypeDefault`，以 handle 的 type id 为键 —— 正是 `GetUnitTypeId`
回答的那个），因为 Test of Faith 拿 `GetDyingUnit()` 问它，而一个将死单位在它的 trigger 跑之前已
离开 `sim.units`。`SetUnitAcquireRange` 之前注册了却完全没有引擎支撑 —— 覆盖率工具把它算作完成，
而每次调用什么都不做 —— 现在它替换那个范围（绝不碰 worker/cloak/hidden 门控）。

### Pass 11 —— 地图自己的玩法常量

`war3mapMisc.txt` 是 World Editor 的 Gameplay Constants 对话框，写在安装 `MiscGame.txt`/
`MiscData.txt` 所用的 SAME keys 下，所以它不过是 `miscGame()` 已经走过的链
（map → custom-map 拷贝 → Reign of Chaos → 文件）的最上层 —— 在地图门口
`setMapMiscOverlay`，由把它挂起来的场景取下来。在安装自带的地图上约 115 个不同 key。让它真正抵达
任何东西花了三件事：

* **每次读都走 accessor。** 约 65 处直接读 `MISC_GAME.X`/`MISC_DATA.X`，其中 23 处是 `world.ts`
  里 import 时捕获一次的模块级常量，任何地图都不可能挪动它们。现在是 `gameNum`/`gameList`/
  `dataNum`，每局解析一次成每行自己的形状。
* **派生表跟着走。** 伤害表（Balanced Hero Survival 重写全部五行）、XP 曲线、一天长度
  （DotA：450 秒）、ethereal 加成、复活开销、以及 frost slow —— 其 "engine-internal" 的 0.5/0.25
  一直就是 `FrostMoveSpeedDecrease`/`FrostAttackSpeedDecrease`（DotA：0.3/0.2）。
* **英雄类型重新折叠。** 一个英雄类型的 vitals 存的是 ALREADY FOLDED（`realHP` 含 strength × 25），
  sim 只加上出生后获得属性，于是地图的每点力量 15 hp 只挪动了后来获得的力量。
  `refoldHeroConstants` 把每类型的差值应用进注册表的 per-map overlay：在 Angel Arena 上 Paladin 是
  430 hp 而不是 650。

引擎完全缺了两条规则，而它们必须存在，地图的值才有意义：**`MinUnitSpeed` 下限**
（"If you have movement speed of 30, you probably hit the minimum limit … set to something like 150
instead of 30" —— hiveworkshop 335806；被钉住的单位和没有速度的类型保持 0，而拔起的 Ancient 是
structure，按 `MinBldgSpeed` 设下限）和 **`StrAttackBonus`**（每点主属性的伤害，隐含 1）。

`MISC_UNREAD` 列出这套引擎声明了却没有系统读的 29 行（交易、跟随范围、死后 decay …）；地图门口
把地图对其中一行的重述记成 "no system reads" 而不是应用它，`tools/tests/sim-map-misc-test.cjs` 从源码
重新推导这份清单使它不能漂移。Frost Nova 现在也读它们：它的 `BuffID` 每一级都是 `Bfro`，而 Data 列
只有它的两个伤害，所以减速属于那个 buff —— 0.5/0.25，也正是 Liquipedia 的 Frost Nova 卡上写的。
它以前是手打的 0.4/0.4。

有一件事刻意**没**做：`BlzSetEventDamage`（6 sites）。`pumpDamageEvents` 在 sim 已应用伤害之后才
触发，所以没有东西可改了，而要让它工作得先定下 1.31 的 `EVENT_PLAYER_UNIT_DAMAGED` 是应用前还是
应用后、以及它与 `_DAMAGING` 如何不同（315）—— 一个该问资料的问题，不是猜。*（已定下并做完 ——
见 "Test of Balance —— 浪涛下的引擎"。）*

测试：`tools/tests/sim-hero-attr-test.cjs` 和 `tools/tests/sim-trigger-damage-test.cjs`（sim 算术 —— 伤害乘数
由游戏自己的表算出而非抄写，以及含碰撞的距离规则）、`tools/tests/jass-widget-damage-test.cjs` 和
`tools/tests/jass-predicates-test.cjs`（词汇表与接线，经真实解释器对着安装自己的 `common.j`；谓词桩对
每个 hook 答得 DIFFERENTLY，于是一个接到五个视野问题中错误那个的 native 不可能碰巧通过）。
`tools/tests/sim-jass-hooks-test.cjs` 钉住两张表上精确的 hook 名册，所以每个加 hook 的 pass 也把名字加进
那里。

### Test of Balance —— skin 对象文件、导入的美术，以及脚本备货的货架

一张地图、七份报告、五个根因。每一条都是通用的。

* **`war3mapSkin.w3u/.w3a/.w3t/.w3b/.w3d`**（1.33+）持有每个对象的 ART 和 WORDS —— `umdl`、
  `unam`、`uico`、`usca`、`utub` —— 在与主文件相同的 id 和字段码下，并且 AFTER 它们应用。主
  `war3map.w3u` 说一个类型 IS 什么；它的 skin 孪生说它 LOOKS 像什么、叫什么。不读，Test of Balance
  的隐形英雄选择器是 Peasant、它的 Sacred Pillar 是 Marketplace、每个技能带着 base 名 —— 这直接把
  地图弄坏，因为 dialog 的选择按 NAME 找技能（`GetAbilityName(a) == udg_Abilities[n] + " Q"`）。
  一次 skin pass 让每个对象从主文件建出的行起步，绝不从安装的行起步（`objectData.ts` 里的
  `ObjectLayer.skin`），而 viewer 补丁把同样的文件应用到它为 PRE-PLACED 单位保留的行上，那些行是
  它自己读的。
* **一张地图导入的模型只为地图 PLACES 的东西找到了。** viewer 的 map handler 先问地图归档；场景自己的
  solver 加载 trigger 创建或商店卖出的每个单位、以及每个脚本特效，却只问安装 —— 于是一个穿着
  `war3mapImported\Santa.mdx` 的抽中英雄没有模型、没有身体（`rts.byId`）、没有 `selectedInfo()`，
  因而是 EMPTY 命令卡。`render/assetSolver.ts` 把地图叠在 tileset 上、再叠在安装上，按 mount 做键；
  控制台半身像读同样的叠层（`assetFiles()`），而音频早已有它（`SoundBoard.mountMap`）。
* **`BlzChangeMinimapTerrainTex` 是真的**：一张 Reforged 时代地图的 `war3mapMap.blp` 常常是它的大厅
  SPLASH，地图从脚本里把真正的小地图放回去。
* **商店的货架也是 SCRIPT 备的货。** 抽签是 `AddUnitToStockBJ(hero, pillar, 1, 1)`，没有 `Sellunits`
  列点名它；卡片和 authority 的"这建筑卖不卖那个"同时读 live shelf 和数据
  （`World.stockedUnits`）。
* **没有 Hero Abilities 的英雄没有 Learn 按钮**，而由 TRIGGER 添加的英雄类技能不可学
  （"Abilities added through triggers will not show up in the skill level list" ——
  hiveworkshop 257081；hiveworkshop 139838），所以 `learnable()` 只问类型自己的 `heroAbilities`。
  而单位身上的 ITEM 技能除非带 on/off order 否则没有卡片按钮（hiveworkshop 134863）——
  Test of Balance 用一个零再生的 `AIgx` 把 `GeneralHeroGlow.mdx` 挂在英雄身上，它曾画成一个死掉的
  "Glow" 按钮。

测试：`tools/tests/sim-object-skin-test.cjs`（skin 层，地图在安装里时对着真地图）、
`tools/tests/render-asset-solver-test.cjs`（地图优先，按 mount）、`tools/tests/jass-imagery-test.cjs` 里的小地图
检查、以及 `tools/tests/sim-shadowmeld-test.cjs` 里的 trigger 添加技能检查。

地图记为缺失的三个 native，在它之后做完：

* **`TriggerRegisterVariableEvent`** —— "Value Of Real Variable"、"only … non-array variables of type
  'Real'"（`UI\TriggerStrings.txt`）。由 WRITE 同步抛出，经一道门（`Runtime.assignGlobal` —— JASS 的
  `set` 与 Lua 地图的 `_G` 写一样），并问 DECLARED type（`Runtime.globalTypes`），因为编辑器自己的
  `InitGlobals` 会把整数字面量写进 real 全局。一次让值留在原处的写什么都不抛（"you set variable
  with value 1 to 1 again which doesn't trigger the event" —— hiveworkshop 201641），这正是每个库在
  事件之间把变量重置为 0 的原因。任何资料都没定下的：在条件已成立时改变值的写（"greater than 0"
  下 1 → 2）—— 我们抛出；语料里每次调用都是 `EQUAL`，那里读法一致。在 THIS 地图上它没看起来那么
  要紧：Damage Engine 5 hook 了这个 native 并自己分派它的 20 次注册，所以它需要的是这个 native 存在。
* **`ConvertMouseButtonType`** 从来不属于这张地图：安装自己的 `common.j` 用它初始化
  `MOUSE_BUTTON_TYPE_*`（299–301 行），所以每张地图都记了它。它是 common.j 的 47 个 `Convert*`
  里 `CONVERT_NATIVES` 唯一缺的那个，而测试现在要全部 47 个。
* **`AddUnitAnimationProperties`** —— "Add/Remove Unit Animation Tag"：与一个类型的 `Animprops`
  持有的是同一个词，落在一个单位上（`unitAnims.scriptAnimTags`）。一个 tier/state 词（`alternate`）
  加入单位的 props；任何其它词（`work`）让带它的 clip 顶替同名但不带它的 clip。按 SIM id 保存，于是
  模型加载前设的 tag 在加载时就在，并且立即戴上，因为地图放置的中立单位不是每帧重新摆姿势的。
  Pillar 的三个站立（`stand`、`stand work`、`stand alternate`）就是它的三个状态。

测试：`tools/tests/jass-variable-event-test.cjs`、`tools/tests/sim-anim-tags-test.cjs`。

以及地图的界面层，站在它上面找出的四个 bug：

* **`war3mapSkin.txt`**（`src/data/mapSkin.ts`）—— World Editor 的 "Game Interface" 对话框。它的
  `[CustomSkin]` 是对 `UI\war3skins.txt` 在 EVERY race 上的一层，在 `skinValue` 内读取，于是 FDF
  `DecorateFileNames` 美术、控制台自己的 widget 和音乐播放列表都看得见它；它的 `[FrameDef]` 是对
  FrameDef 字符串表的一层、`TRIGSTR_` 已解析，在 `FdfLibrary.strings`（一个 `OverlaidStrings`）内
  读取。两者都属于地图：在地图门口挂起，只由挂起它们的场景取下。Test of Balance 把食物计数器改名
  "Difficulty Level:"、upkeep 标签 Balanced / Average / Not Balanced、闲置工人按钮 "Traits"。
  要让其中任何一项抵达 HUD，HUD 必须 BY KEY 读那些词和图标：upkeep 标签现在是
  `UPKEEP_NONE`/`_LOW`/`_HIGH`，带字符串自己的颜色（游戏的 "low" 是 `ffff00`，我们手挑的那个是
  橙色），而闲置工人按钮是 `IDLE_PEON`/`IDLE_PEON_DESC` 下的 `IdlePeon` 美术，三者 1.30.4 自己的
  数据都带。资源条四个读数也回应鼠标（`ConsoleUi.hoverZones` → `GameHud.showResourceTip`）：
  按 key 的 `RESOURCE_UBERTIP_*` 正文，以及 upkeep 浮板每档一行
  `RESOURCE_UBERTIP_UPKEEP_INFO`，取自本局所在的档（`gameplayConstants upkeepBands` —— 官方 basics
  页的 50/80 于 70 %/40 %、混乱之治的 40/70，或地图自己的 `UpkeepUsage` / `UpkeepGoldTax`）——
  于是地图的 "This map is Balanced." 和它三个改名的档都显示在那里。SIM 按同样的档对采出的金子征税
  （`SimWorld.upkeepShare`），这是它以前从没做过的；Test of Balance 的 `UpkeepGoldTax=0.00` 把税关掉，
  而它的 tooltip 在每一档都说 100 %。浮板 TITLES 是我们的（GlobalStrings 有 `GOLD`/`LUMBER`，
  没有 supply 的）；`COLON_FOOD` 是信息面板的 "Food:"，从来不是资源条的。
* **一个不存在的模型文件是 INVISIBLE 单位，不是不存在的单位。** 把 Art - Model File 指向一个不存在
  的路径是造 dummy 的标准做法（"NONE.mdx"、"Whatever.mdx" —— hiveworkshop 165420），而 viewer
  交付不了这样的单位，于是 `seedModellessPlaced` 现在播种任何模型不 EXIST 的已放置单位，而不只是
  路径为空的；`spawnUnit` 让训练或召唤出来的一个无身体而不是丢掉它。Test of Balance 的四个
  `umdl=none` Dummy 连同它们的起始物品一起消失了 —— 而一旦它们存在，它们仍什么都没拿，因为只有
  HERO 曾得到槽位。背包是一个 ABILITY：每一个的 base code 是 `AInv`，其 `DataA` 是 "Item Capacity"
  （`inv1` —— 英雄的 6、Pack Mule 的 `Apak` 4、各种族背包 2），所以一个单位的槽位取自它携带的
  背包技能（而 `UnitAddAbility` 一个会在运行时打开它们）—— 一旦该技能自己的 `Requires` 被满足。
  每个 stock Footman、Grunt、Archer 和 Ghoul 都列一个门控在 Backpack 研究上的种族背包
  （`[Aihn] Requires=Rhpm`，Kodo 的 `Apak` 在 `Ropm` 上），所以只按行定尺寸等于每个 melee 士兵
  开局就带两个槽（`SimUnit.backpacks` / `openBackpacks`，每 tick 都问，好让研究实时打开它们）。
  最后一个起始物品 `sxpl` 是 1.30.4 之后的 stock 物品，地图在它的 ORIGINAL 表里编辑它；没有行可编辑
  就被丢了。一个 base 在本安装缺失的物品编辑（设置 `i…` 字段的行）现在是地图的字段盖在 EMPTY row
  上（`blankItemDef`）：地图重述让它工作的东西 —— class、charges、price、ability、name —— 而它从未
  重述的图标取自 `LATER_ITEM_ART`（items.ts）：1.31–2.0.4 加的十个物品，其中九个的图标 1.30.4 已发
  （`BTNAcorn.blp` 在内），第十个是我们自己画的 Ritual Dagger。我们的补丁美术在 EVERY data set 里
  为同样的地图服务（`PatchDataSource`）：与 balance 表一起门控后，点名 `BTNSunderingBlades.blp`
  的地图的 Sundering Blade，恰好在要它的那张地图上没了图标。
* **一个没有身体的单位仍有面板和卡片**（没有 render entry 时 `RtsController.infoFor` 读类型行），
  带空半身像而不是上一个单位的头像；Attack 按钮问的是 ENABLED 武器，就像建筑卡片已经做的 ——
  一个 `uaen` 为 none 的单位类型仍带着它 base 的武器行，只是关着。
* **选择属于这块屏幕。** `selectUnit`/`clearSelection` 现在是 local-view hook：在 blizzard.j
  `SelectUnitForPlayerSingle` 的 per-recipient 重跑里（`if GetLocalPlayer() == whichPlayer`），其它
  每个座位的那一遍都写了这台机器的选择，于是 Test of Balance 的抽签结束时选中最后一个座位的英雄
  —— 别人的单位，加一张空卡。
* 地图导入的 ICON（`blpIcon`）和控制台条只读安装；两者现在因与 `assetSolver.ts` 相同的理由先读地图。

测试：`tools/tests/sim-map-skin-test.cjs`、`tools/tests/jass-audience-test.cjs` 里的选择用例。

**`SetSkyModel`**（"Environment - Set Sky"）—— `render/sky.ts`。除非脚本设一个，否则没有天空：GUI
默认是 `SkyModelNone`，一个 null 字符串（`UI\TriggerData.txt`），而 Test of Balance 的黑色地平线是
对的。一片天空是普通 MDX —— 编辑器提供 14 个，`Environment\Sky\<Name>`，直径三到四千单位的球 ——
其 layer 大多既不测试也不写深度，所以它 FIRST 画，在与世界共用镜头、以 EYE 为中心的自己的场景里
（在镜头之后、场景 update 之前移动，于是从不落后一帧）。它之后清除深度缓冲，因为 `SkyLight.mdl`
的条纹 layer DO 写深度，而围着眼睛的球比远处地形更近。Human01 自己的调用（`LordaeronSummerSky`）
能到达它。测试：`tools/tests/jass-imagery-test.cjs` 里的天空检查。

### Test of Balance —— 浪涛下的引擎

Test of Balance 和 Balanced Hero Survival 现在不引用引擎缺的任何东西 —— 它们脚本里的每次调用和每个
常量，以及（自从 gap walker 学会跟进一次进入 blizzard.j 的调用之后）它们调用的 BJ 所到达的每个
native。最后那个子句又找出十一个 native，其中一个正是从来没有一波刷出来的原因。按落地顺序：

* **技能实例**（`BlzGetUnitAbility`、`BlzGetItemAbility(ByIndex)`、八个
  `Blz{Get,Set}Ability{Integer,Real,Boolean,String}[Level]Field` 族）。一次写给 THAT 单位或物品它
  自己那份行拷贝（`SimAbility.def`、`SimWorld.itemAbilityDefs`），每个读者走 `abilityDefOf` /
  `itemAbilityDefOf`。一个字段常量带着它 `AbilityMetaData.slk` 的 id，于是脚本的写和对象编辑器编辑
  共享一套路由（`writeAbilityField` → `applyAbilityMods`）。等级按地图的方式数（`blzIndexBase`）。
  一个物品的技能 LIST 也是它自己的（`BlzItemAddAbility` / `BlzItemRemoveAbility`、
  `SimWorld.editItemAbility`）：首次编辑时从类型的 `abilList` 播种，被每道门经 `itemAbilitiesOf`
  读取，并被携带者立刻感受到 —— Test of Balance v1.30 就这样留住一把 Demonic Blade 的 `A0LJ`。
  列表变了返回 TRUE；它已经有了的返回 FALSE。被携带物品的技能以 CARRIER 的身份回答
  （`GetUnitAbilityLevel`、`SetUnitAbilityLevel`、英雄上的 `BlzGetUnitAbility`），各带自己的等级，
  而 LAN 客户端随单位收到全部（`UnitSnapshot.heldAbilities`）—— docs/items.md。一个单位自己的行以其
  写日志到达客户端（`AbilityDef.scriptWrites` → `UnitSnapshot.abilityWrites`），在那里由
  `SimWorld.abilityRowFromWrites` 重建并保留到宿主再次写，于是它的命令卡像宿主一样给按钮定价、计时
  和措辞。`tools/tests/jass-ability-fields-test.cjs`、`tools/tests/sim-ability-instance-test.cjs`、
  `tools/tests/sim-item-ability-list-test.cjs`。
* **按单位的单位字段**（`BlzSetUnit{Integer,Real,Boolean}Field`、武器字段）。ONE unit
  （`SimUnit.fieldOverrides`、`scriptWeaponsOn`、`nameOverride`），整数编码在 `data/unitFieldCodes.ts`
  里是地图当字面量比较的那些，每处都注明出处。单位的 CURRENT 值经其经典 native 所走的门回答：
  `UNIT_RF_HP` 是 `GetWidgetLife`/`SetWidgetLife`（写到 0.405 以下会杀死）、`UNIT_RF_MANA` 是
  UNIT_STATE_MANA、`UNIT_RF_FLY_HEIGHT`（`ufyh`）是 `Get`/`SetUnitFlyHeight` 的 snap，而
  `UNIT_RF_SIGHT_RADIUS` 读此刻在用的半径（白天或夜晚的，含升级）。一次视野 WRITE 白天夜晚都保持，
  直到再次被写 —— OUR reading，没有资料定下它 —— 存在 `fieldOverrides` 里好让存档和 LAN 客户端带着
  它。`tools/tests/sim-unit-fields-test.cjs`。
* **脚本能改的伤害事件。** 对一个注册了 DAMAGING 或写一击的脚本
  （`Interpreter.scriptModifiesDamage`），那一击同步交出两次：DAMAGING "before any armor, armor
  type and other resistances"，DAMAGED 就在 hit points 移动之前（jassbot、`BlzSetEventDamage`）。
  DAMAGING 里 ≤ 0 跳过 DAMAGED；负值治疗；嵌套有上限。其它每张地图保留排队的
  `EVENT_UNIT_DAMAGED`。`tools/tests/sim-damage-hook-test.cjs`、`tools/tests/jass-damage-event-test.cjs`。
* **一个 `Convert…` 常量上的 `GetHandleId` 是它的 INDEX。** Damage Engine 读
  `GetHandleId(BlzGetEventAttackType())` 并测 `== 0`（一个法术）和 `== udg_DAMAGE_TYPE_NORMAL`，
  后者由它自己的 config 设为字面量 4。我们驻留的 id（49、55、76）让每一击都成了没有已知类型的
  非法术。
* **`ChooseRandomCreep`** —— 每个波次 creep 都是
  `CreateNUnitsAtLoc(1, ChooseRandomCreepBJ(n), …)`，于是一波就是一轮 type-0 创建。池子是 World
  Editor 自己的 random-creep 池（`UnitRegistry.chooseRandomCreep`）：Neutral Hostile 调色板，
  不是 `special`、不是 campaign-only、不是建筑或英雄。
* **`SetPlayerState(p, FOOD_USED, n)` 落地。** 它曾以 "read-only" 被丢掉，但地图把它的波次
  DIFFICULTY 放在食物条上（它的英雄不耗食物；它的 trigger 写 `wave × 2` 并每波加 2），而此后死的
  一个单位 "will decrease its food from player"（hiveworkshop 252550）—— 与 cap 早已是的同一个累加器
  （`Authority.setFoodUsed`）。
* **玩家 16–23 是玩家。** 1.29 把表扩到 24，而两张地图把整个敌军坐在 `Player(20)` 上 —— 它们 w3i
  里一个自成 force 的 computer。三个 "≥ 12 is neutral" 的测试（脚本的出生 owner、`.doo` 读取器、
  玩家的默认颜色）把它变成了 Neutral Passive：波次出来是被动的、清波 trigger 数不到 Player(20) 的
  单位，每一波都如开局般结束。`isNeutralSlot` 现在是唯一的测试。而一张 1.31+ 编辑器保存的地图
  ON the 24-player table（`setWidePlayerTable`，在地图门口由 `editorBuild >= 131` 触发）：它的中立是
  24–27 —— 对它的脚本（`GetPlayerNeutralAggressive` 等，24 玩家、28 槽）、对 `.doo`（本就写在那里）
  以及对 sim 的中立 owner 交回 JASS 的每处（`jassOwnerOf`）都是 —— 于是 `Player(12)`–`Player(15)`
  在那里是第 13–16 个玩家，而不是与我们的相撞。一张 1.30 地图保留 12–15。
* **BJ 到达的其余东西**：`UnitStripHeroLevel`（`SetHeroLevelBJ` 往下走 —— 波次 boss 被练到玩家食物的
  一半）、`Get/SetPlayerHandicapXP`、`UnitPauseTimedLife`、`UnitAddType`/`UnitRemoveType`
  （只有 9–20 可改 —— "0 - 8 can't be added, 9 - 20 can be added and removed, 21 - 26 can't be
  added"，KnnO，hiveworkshop 218444 —— 于是波次自己的 `UnitRemoveTypeBJ(UNIT_TYPE_FLYING, …)` 什么
  都不做，与游戏一样）、`UnitRemoveBuffs(Ex)` / `UnitCountBuffsEx`（jassbot 的判据；polarity 是谁把
  buff 放在那里的）、`UnitDamagePoint`（到达谁是我们的读法 —— 来源的敌人 —— 并明说）、
  `CreateCorpse`、`GetTerrainCliffLevel`、`PauseCompAI`、`UnitId`/`UnitId2String`。
  `UnitDamageTarget` 现在把它的 damage 和 weapon type 也递过去，好让 DAMAGING handler 看见它们。

现场验证：第 1 波以 Player(20) 刷出、与英雄交战，Damage Engine 从那一击读出 Pierce / Normal / Hero。
测试：`tools/tests/sim-script-natives-test.cjs`（各自做什么）、`tools/tests/jass-script-natives-test.cjs`
（每个参数经真实 blizzard.j BJ）、`tools/tests/sim-jass-hooks-test.cjs` 里的食物写。

### Test of Balance —— 地图自己的 frame

frame 模型现在 DRAWS（`ui/scriptFrames.ts`），而且由画游戏自己面板的代码来画，不是第二套渲染器：
`ui/scriptFrameTree.ts` 把模型变成 ONE FDF tree —— 尺寸是 `Width`/`Height`、锚点是 `SetPoint`、
脚本贴图是 `BackdropBackground` —— 而 `mountFdfScreen` 从地图归档叠在安装之上布局并绘制它。

* **模板连子代一起盖章。** `BlzLoadTOCFile` 在 SCRIPT WAITS 期间从地图读 `.toc` 和它的 `.fdf`
  （`readMapFile`，同步），于是下一行的 `BlzCreateFrame("BoxedText", …)` 找得到模板，而里面每个
  NAMED frame 都变成脚本能找到的 frame —— Test of Balance 在创建后立刻用
  `BlzGetFrameByName("BoxedTextTitle", 0)` 取 tooltip 的标题。绘制按实例克隆模板
  （`cloneNamespaced`）并把脚本的改动叠上去。
* **东西落在哪里。** ABSOLUTE point 从居中的 0.8 × 0.6 盒的左下量起、且可以离开它（面板在宽屏上
  到 x 0.936，挂在 `ConsoleUIBackdrop` 上 —— 地图用它跳出 4:3，据 Tasyen 的 UI 教程）；
  `BlzFrameSetScale` 缩放尺寸、字体和 point 偏移，子代随之；`SetAllPoints` 覆盖一个 frame 而
  WITHOUT 改父（它以前会改父）。
* **文字打补丁，其余重建。** 地图每一次攻击都重写一个玩家的伤害总数；文字改动写进屏幕上的 frame，
  而只有挪动或显出什么的变化才重建屏幕（节流，新的上来才换）。
* **鼠标。** 一个 BUTTON 经 `Interpreter.fireFrameEvent` 抛 `FRAMEEVENT_CONTROL_CLICK`
  （`BlzGetTriggerFrame`、`GetTriggerPlayer` 在作用域内）—— Info 开关；带 tooltip 的 frame 只在悬停
  时显示它；mouse enter/leave 在 trigger 注册它们的地方抛出。
* **它带出的两个通用修复。** 布局求解器给一个钉在两个水平点（TOPLEFT + TOPRIGHT）且无 Height 的
  TEXT 高度为 ZERO，而文字框会裁剪，于是每个 tooltip 标题都是空的 —— 它现在像单锚点 TEXT 早已做的
  那样 shrink-wrap 到自己的行（同样形状的 stock 屏幕早已声明自己的 Height，所以它们一个都没变）。
  以及 `BlzGetAbilityIcon` 回答任何带 Art 字段的对象：地图用
  `BlzGetAbilityIcon(GetUnitTypeId(u))` 填满它的英雄列。
* **游戏自己的 frame。** `BlzHideOriginFrames(true)` 拿走 ORIGIN frame —— HUD 的 socket 和系统按钮
  —— 连控制台美术和资源条一起带走，只留下黑色的 `ConsoleUIBackdrop`，地图按名字隐藏后者（其上的
  `BlzFrameSetVisible` 到达 `ConsoleUi.setBackdropVisible`）；两者据 Tasyen 的 "UI: OriginFrames"
  （hiveworkshop 316034），其截图显示只剩那个盒子。只有 2.0 的控制台美术能在该调用后存活。
  `ORIGIN_FRAME_WORLD_FRAME` 是**整块屏幕**、不是 4:3 盒：挂在它上面的 frame 挂在窗口边缘
  （Kobold Kingdom 的标题画和队伍面板）。
  `BlzFrameIsVisible` 答的是**屏幕**、不是 frame 自己的标志：藏在一个被隐藏 frame 里的 frame 不可见
  （hiveworkshop 320238，"The concept of Parent-Frames"）。Kobold Kingdom 的商店拿一个藏在隐藏面板里的
  窗格问它，用来在打开与关闭之间选，于是拿标志作答时，Shinykeeper 的按钮关掉了一家从没开过的商店。
  而一个被隐藏的 frame 仍有一个**位置**：钉在它上面的东西就站在那儿（`placeOfHidden`，
  ui/scriptFrameTree.ts）。那张地图亮着的 "craft" 按钮就压在灰掉的那个之上，而后者是隐藏的。
  一个从鼠标底下移走的 frame 是 **LEFT**（`FRAMEEVENT_MOUSE_LEAVE`），
  尽管浏览器对此一言不发：那张地图就只靠该事件隐藏它的 tooltip
  （`ScriptFrames.leaveGone`）。悬停是 **FRAME** 的、不是 DOM 元素的：
  frame 一变元素就重建，而一个被某元素打开的 tooltip
  过去在它底下的元素被换掉时仍挂着不落。
  重建两侧的一次按下与抬起仍算一次点击。
* **`BlzGroupAddGroupFast(whichGroup, addGroup)`** 把**第一个**组的单位加到**第二个**里、
  并回答加进去了多少，`BlzGroupRemoveGroupFast` 是它的孪生（jassdoc）。
  读反了，Kobold Kingdom 在循环前复制的每个组都变空、没有一个范围技能命中。
  FRAME 组里一个挂在 `ConsoleUIBackdrop`/Leaderboard/Multiboard 之外任何
  父上的 frame 被约束在 4:3 盒内（"If a part of them leave it, they become malformed"），裁剪着画；
  SIMPLE frame 自由，而一个 `Texture` 块上的脚本贴图就是它的 `File`。

测试：`tools/tests/jass-frames-test.cjs`（模型经真实解释器，以及它变成的树）。现场验证：Info 开关打开
面板，悬停一个已学技能显示它的 `BoxedText`。

### 一张自带表的地图

WC3 把地图归档挂在自己的 ABOVE，于是一个处在游戏读取路径上的地图文件整份替换游戏的拷贝 —— 其中
包括对象表。一张 OPTIMISED 地图就是这样定义它的对象：Vexorian's Optimizer 和 W3x2Lni 的 "slk"
模式把 w3u/w3a/w3t 折进地图自己的 `Units\UnitData.slk`、`Units\AbilityData.slk`、
`Units\ItemData.slk`、其它 SLK 和 `*Func.txt`/`*Strings.txt` profiles，让 w3 文件几乎或完全空着。
安装自带 `Maps\Download` 里三张地图是那样造的（DotA v6.77b AI、Uther Party、Angel Arena
Allstars；BleachVsOnepiece 发一个 `UpgradeData.slk`），而 DotA 是极端：完全没有 w3u、一个 w3a 的
769 个 ORIGINAL 行只命名它自己 `AbilityData.slk` 才定义的 id、以及 50 个自己的表文件。

读过地图之外，每个自定义 id 都是一个谁都不认识的类型。在 DotA 上那是一个 **56** 个单位的世界
（脚本的 CreateUnit 为一座塔、一个 Ancient、一个 creep 或一个商店什么都造不出）、w3a 里 **2** 个技能、
以及一个没有英雄可选的 Circle of Power；透过地图读则是 **243** 个单位、**1110** 个技能和 258 个英雄。

`MapTableSource`（[`src/vfs/mapTables.ts`](../../src/vfs/mapTables.ts)）就是那一层，限定在交给它的
读取器上 —— 五个注册表和命令字符串（`syncDataSet`，当地图遮蔽任何表时重读它们、并在下一张不遮蔽的
地图时再重读一次）、`stampMapPathing` 读的可破坏物表、以及 viewer 自己的 `unitsData`/`doodadsData`
（`layMapTables`，在 `resetObjectData` 之后、viewer 把 w3 文件叠上去之前 —— 游戏应用它们的顺序）。
它从读取器自己身上学 WHICH files 是表（`shadows` = 读取器问过且地图携带的每个路径），于是一个开始
多读一个文件的加载器不需要更新任何清单。它守着两条规则：地图的拷贝 REPLACES 安装的而不是并入，
以及一个 ZERO-byte 拷贝也是一个答案 —— DotA 空的 `CampaignUpgradeFunc.txt` 意味着 "no campaign
upgrades"，不是 "问安装"。

`tools/map-compat.cjs` 把一张地图自己的表定义的 id 算作地图的，于是这样一张地图不再读成上千行在修改
"this install has not got" 的 id。

**这样一张表里省略的格子是 ZERO。** stock `AbilityData.slk` 在不属于该技能的 Data 列里写 `-`
（3344 个格子），几乎从不留空（13 行）；优化器对一个 0 根本不写格子。加载器以前把两者都读成 "not
stated"（NaN），而一个技能 handler 的 `d(lvl, i, default)` 于是拿 STOCK 技能的数字作答 —— 所以
DotA 的 Decay（`[A15S] code = AHbz`：DataA 10、别的什么都没有、没有 `EfctID`）在一秒六片的波次下
打出 Blizzard 的 30 点伤害，那张地图为其目标圈建立在 Blizzard 上的另外 37 个技能也一样（Torrent、
Crystal Nova、Shrapnel、Smoke Screen…）。`dataCell`（`src/data/abilities.ts`）把破折号留作 NaN、
把省略的格子读成 0，针对 SLK 有列的四级。`src/sim/spells.ts` 里随它两件事：一个波次字段只画它行
点名的美术（`fieldArt` —— "该 code 已知使用的模型"表没了，因为 stock 行通过 `EfctID1 = XHbz`
点名自己的），以及一个没有伤害、没有燃烧、没有美术的字段干脆不注册，于是它不为地图自己的伤害
trigger 落下零伤害的波次去应答。

**波次技能各波之间的间隔是它的 Casting Time（`Cast1`）**，不是引擎常量。stock 行说不出是哪个：
Blizzard 和 Rain of Fire 是仅有的 Cast 1 波次技能，每级都是，而它们各波相隔一秒。DotA 的表能 ——
Upheaval（`A06P`）是十波带 Cast 1 和真正的十秒持续施法，Decay / Vacuum / Smoke Screen 是十波无 Cast
且在真实客户端里是瞬发 —— 于是 `waveSchedule`（`src/sim/spells.ts`）读那一列，而没有 Casting Time
的波次技能不是持续施法：施法结束施法者就自由了。它只是间隔，没有别的：第一波之前的起手是施法者
裸的 Cast Point（docs/spell-fx.md "Field channels"）。

**界面美术也是地图的。** HUD 自己的贴图和模型在问安装之前先问地图归档（HUD driver 上的
`blpCanvas` / `modelBytes`），正如每个世界资产早已如此。找出它的用例是小地图的英雄标记：
`MinimapHero` 是一块裸四边形，引擎用 `MinimapHeroTexture`（`UI\Minimap\minimap-hero.blp`，stock
归档里一个白色圆盘）填它唯一的贴图槽并按英雄颜色着色，而 DotA 自带它的一份拷贝 —— 一个点外面
一圈环。我们把四边形平填，于是每张地图上每个英雄都是菱形（`src/ui/minimapModel.ts`）。

### Channel，以及地图的 trigger 执行的技能

`ANcl`（Channel）是自定义地图在其上搭 SCRIPTED 技能的那个技能：游戏施放它 —— 瞄准、射程、魔法、
冷却、后续动作 —— 而地图的 trigger 在 `EVENT_PLAYER_UNIT_SPELL_EFFECT` 上做它实际做的任何事。
DotA 在它上面搭 **183** 个英雄技能，code 不认识时它们每一个都从英雄身上被丢掉。它的瞄准、按钮和
order 是 ROW 的（`shapeChannel`，data/abilities.ts；字段含义出自 `UI\UnitEditorData.txt`
[channelType] / [channelFlags]）：DataB 是目标类型（instant / unit / point / unit-or-point）、
DataC bit 0 "Visible"（清掉 = 无按钮，仍可由脚本或 AI 施放）、DataA 是施法者为之持续的后续动作、
DataF 是脚本据以施放它的 order 字符串。

因为一个英雄可能带好几个 Channel，在 code 含糊处技能按 ROW ID 寻址：`SimWorld.findAbility` 解析一个
ID 或 code、施法门带着行 base code 继续、当单位两个技能共享 code 时卡片按 ID、而脚本按字符串的
order 施放精确的那行（`Authority.castOrder`）。

DotA 搭建英雄所用的其余部分，是地图用作 BASE 的 stock 技能 —— stock 效果跑着、trigger 补上其余 ——
而每一个当时都只是未知 code，从英雄身上被丢掉：

| code | stock 技能 | 引擎现在做什么 |
| --- | --- | --- |
| `Amls` | Magic Leash / Aerial Shackles | 一次持续的控制：`stun` + 每秒 `mls1` 伤害 + `LEAS` 系链，随持续一起拆掉（drain 记录，`tickDrains`） |
| `Aspb` | Spellbook | 一个打开 `spb1` 技能页的按钮，单位有书期间拥有它们（`syncBookAbilities`、`SimAbility.book`、卡片页 `book:<id>`） |
| `Agho` / `Apiv` | Ghost / Permanent Invisibility | 永久隐身；一次攻击或施法暴露它，并在 `Dur1` 后淡回（`PERMANENT_INVIS`） |
| `Apig` | Permanent Immolation (Graphic) | Infernal 的 `ANpi` 灼烧（`PERMANENT_IMMOLATION`） |
| `Apsh` | Phase Shift | 一个由**一击**触发的自动施法（`tickStruckShifts`），Faerie Dragon 从出生起就开着：无敌、不被画出、退出行动 `Dur1`，它的 `Specialart` 在她离开处、也在她回来处再来一次；她的 Mana Flare 烧着时禁用 |
| `AI**` | 单位 OWN 列表上的物品技能 | 被动像在携带者身上一样生效（`AIdd` 是 Elune's Grace 的 `pierceTaken`/`magicTaken` —— Spell Shield）；从列表施放的主动物品 code 跑物品的效果（`AIct` = Moonstone 的夜晚 —— Darkness） |
| `AUfa` `ANbr` `ANpa` `AIha` `AIda` `AIde` `AIsb` `Amgl` `ANic` `ANde` `Aphx` | dummy base | 按 stock 行的瞄准可施放 / 被动；效果由地图的 trigger 做 |

`tools/tests/sim-map-tables-test.cjs` 断言每个 DotA 英雄技能的 base code 都已知。

还有两个地图脚本赖以分支、而引擎从不读的数字：一个单位类型的 **Point Value**（`UnitData.slk points`、
`upoi`；`GetUnitPointValue[ByType]`）—— DotA 的商店卖 dummy UNITS，而它的出售 trigger 只在卖出单位
值 200–499 时把它变成物品 —— 以及一个过期的一次性 timer 恰好读 **0**（见 timer 测试）。测试：
`tools/tests/sim-map-tables-test.cjs`（source 的规则，以及地图在安装里时 DotA 的类型经它）。

### 地图发放的 stock 技能

"Bleach vs One Piece" 和 "Balanced Hero Survival" 保留安装的表，给它们的单位和英雄发 STOCK 技能
—— 而它们用到的大半当时也是未知 code，这意味着携带它们的 STOCK 单位在每一场 melee 里也一直缺着
它们：Mountain Giant 的 Taunt 和 War Club、Huntress 的 Sentinel、Spell Breaker 的 Spell Steal、
Faerie Dragon 的 Mana Flare、Phoenix 的火、每个 critter 的 Wander。每一个都是行自己的列
（AbilityMetaData 给它们命名）；某一列没有资料说明它量什么时，就留着不花、注释说明。

| code | stock 技能 | 引擎现在做什么 |
| --- | --- | --- |
| `ANdc` | Dark Conversion (Mal'Ganis) | 一个 `commoner`（DataA）睡 `Dur1`，然后变成施法者的 `UnitID1`（`nzom`），除非先被杀（`conversions`） |
| `ANsl` | Soul Preservation | `UnitID1` 的身体离开地图 —— 不死、无尸体 |
| `ANmo` | Monsoon | 一个字段：每 DataB 落 DataA、持续 `Dur1`，DataC 给建筑，其上 `XNmo` 雨、每个被击中的单位上 `ANmd` 的闪电 |
| `Atau` | Taunt | `Area1` 内最近 DataA 个敌人被放到施法者身上，DataD 次脉冲、相隔 DataE（`taunts`） |
| `Agra` | War Club | 触及范围内的树出来；槽 DataC（0-based）落下、DataD 抬起，共 DataE 击 —— Giant 的 "Upgrade" clips（`SimUnit.warClub`） |
| `Aesn` | Sentinel | 猫头鹰落在最近站着的树上，DataB 的侦测视野持续 DataE |
| `Asps` | Spell Steal | 目标自己一方挂的 buff 去施法者一方、curse 反向、绝不落到魔法免疫单位（含 Spell Breaker）；无接收者时是普通驱散；order、接收者和例外在 `spellStealPlan` |
| `Apos` | Possession (RoC) | 无控制的 `Aps2`：灵魂在施法时离开，身体在落点换手 |
| `ANsu` | Submerge | morph 开关（DataA ⇄ `UnitID1`） |
| `Amfl` | Mana Flare | 一个 CHANNEL（+DataE 护甲）；`Area1` 内敌方一次施法由**一条**龙应答、随后等 `Cast1`：施法者及他一方 `Rng1` 内每个用蓝者付出 cost × DataA/DataB、上限 DataC/DataD，溅射按**施法者**的抗性抵挡，全在法术出手之前（`flareStrike`、`sim-mana-flare-test.cjs`） |
| `Apxf` | Phoenix Fire | 每 `Cool1` 抛向附近敌人（绝不是一个魔法免疫的）：DataA，然后每秒 DataB、持续 `Dur1`/`HeroDur1` |
| `Assp` / `Aspd` | Spawn Spiderlings / Spiders / Hydra | 在它死的地方 DataA 个 DataB（`deathSpawns`） |
| `Asac` | Sacrifice | Acolyte 走进坑里（`TARGET_COMES_TO_CASTER`）并消失；坑随后在自己的队列上按 `bldtm` TRAIN Shade（Cancel 把 Acolyte 还回来） |
| `Acoi` / `Adec` | Mount / Dismount | 飞行器与步行者相会，一对是 `UnitID1`；骑手分回 DataA + DataB |
| `Afrz` `Aflk` `Afsh` `Abof` | 研究门控的攻击被动 | 被击中的建筑冻结 `Dur1`；flak 环对空；在一层壳下对 Unarmored/Medium 额外；Flame Strike 落点处的灼烧 |
| `Alit` | Lightning Attack | 那一击串起行的 `LightningEffect` |
| `Agyv` | Detect (Gyrocopter) | `Rng1` 的 True Sight |
| `Awan` | Wander | 一个闲置 critter 在它的岗哨附近溜达 —— 距离和步调是 OURS（没有列） |
| `Acha` | Berserker / Chaos / Tank Upgrade | 行的 `Requires` 满足后单位变成 `UnitID1` |
| `Acor` `Aimp` | 徽章 | 效果是研究自己的（`renw`、线溢出） |
| `Ahid` | Shadow Meld (Akama) | 在 SLK 边界折到 `Ashm` 上（`LATER_CODE_TWINS`） |
| `ARal` | Rally | 给一个不训练任何东西的建筑 rally 按钮（`carriesRally` —— Pocket Factory） |
| `Arng` | Revenge | 携带，无效果：没有 tooltip、数据或美术说明它做什么 |

一个瞄准 TREE 的技能量到树干边缘，带单位目标的一格容差（`tickCast`）—— 量到中心时，树丛边缘的
Giant 永远进不了 War Club 的 32。

一片天空（`SetSkyModel`）作为 WHOLE sphere 画，地平线以下也画（render/sky.ts）。它曾被裁到地平线
以上的行，以藏起 DotA 的 `FoggedSky.mdx` 在地形网格边缘之外露出的部分（我们最宽缩放时酒馆角落一块
淡紫矩形），但地平线以下也是超出镜头 FarZ 的一切：冰封王座片尾透过一座远桥的拱看向 FarZ 4964
之外的地面，而那次裁剪把它画成黑洞，真实客户端那里显示天空和白雾。淡紫角落是代价。

`tools/tests/sim-stock-abilities-test.cjs` 用安装自己的行跑每一个；`tools/tests/sim-map-tables-test.cjs` 断言
两张地图的 stock code 都已知。

### Bleach vs One Piece —— dummy、受保护地图，以及一个早早给单位穿衣的脚本

`Maps\Download` 里十一张地图有六张是 PROTECTED 且**不带 `war3mapUnits.doo`**。游戏从不读那个文件
（那是 World Editor 的）；它通过跑脚本自己的 `CreateAllUnits` 造出每个预置单位。我们从 `.doo` 收养
单位，因而把 `CreateAllUnits` 保持为 record-only —— 没东西可收养时，那些地图就一个预置单位都没有
（BvO 的两个 "Other Tavern"、它的传送门）。`.doo` 没放置单位时 `loadMapScript` 抬起那道门，而
`MapViewerScene.loadMap` 把 viewer 的单位标为就绪，否则每张这样的地图都要在加载屏上耗掉 30 秒的
`waitForMapUnits` 上限。

**Locust（`Aloc`）** 是每个 dummy 施法者都戴的技能，且它的一切都不在数据里：不可选、不可指向、
无碰撞、无血条，并且被每个按 PLACE 的枚举排除（`GroupEnumUnitsInRange`/`InRect`），而按 owner/
按 type 的仍返回它。`SimUnit.locust` 携带它（来自类型的 abilList 及 `UnitAdd/RemoveAbility`），
`RtsController.isLocust` 把它挡在点击、框选和血条之外。

**buff 是单位上的一个技能。** Blizzard.j 的 `UnitHasBuffBJ` 是 `GetUnitAbilityLevel(u, buff) > 0`，
`UnitRemoveBuffBJ` 是 `UnitRemoveAbility(u, buff)`；两者现在都看 `SimBuff.buffId`。没有它，BvO 的
基地治疗（"no `B00A`? 让 dummy 放个 Base Heal"）每秒在基地里每个英雄身上生成一个 dummy。

**脚本在模型加载之前就给单位穿衣。** `CreateUnit` 下一行的 `SetUnitColor`、`SetUnitVertexColor`、
`SetUnitScale`、`SetUnitTimeScale` 和 `SetUnitAnimation` 以前找不到 render entry 而被丢掉（BvO 的
酒馆保持 Neutral Passive 的黑屋顶；Hitsugaya 的冰龙，一个唯一 clip 是 `Death` 的模型，什么都没播）。
它们等在 `pendingLook` / `pendingAnim` 里，在 `attachInstance` 里戴上。一个 `SetUnitAnimation` 的
clip 在单位站立期间也被保持（`castAnimHeld`）—— 以前在任何非施法单位上只撑一帧。

同一张地图还有两件：一个 ITEM 商店无论它的 `Aneu` 是否显示 Select User 按钮都收养一位顾客
（BvO 设 `Neu3` = 0，于是每次购买都是 "A valid patron must be nearby."），以及 multiboard 的角落
按钮在折叠时戴 skin 的 `MultiboardMaximizeButton*` 下箭头。不该由我们修的：Neliel 和 Grimmjow 的
模型与图标（`!Neliel!.mdl`、`BTNneliel.blp` …）根本不在归档里，于是按缺模型情形画。

**界面也是地图的。** 在它上面打一局翻出四件事，每件都是通用规则：

* 引擎 OWN 的按钮按 KEY 命名自己的美术：`Units\CommandFunc.txt` 说 `[CmdSelectSkill]
  Art=CommandNewSkill`，而该 key 经 `UI\war3skins.txt` 解析、其上是地图的 `war3mapSkin.txt`
  `[CustomSkin]`。卡片自己点名 `.blp` 文件，于是 BvO 的
  `CommandNewSkill=…BTN_cr_RIGHTbooK.blp` 从未抵达 Hero Abilities 按钮（`buildCommandCard` 里的
  `cmdArt` / `skinPath`）。同一文件的 `[Errors]` 段是对 `Units\CommandStrings.txt` 的一层
  （`mapErrorString`）：为它改名的 lumber 给出 "Not enough Medal."。
* 一个 ITEM 的商店按钮是它与单位共享的三个字段 —— `utip`、`uhot`、`ubpx`/`ubpy` —— 而
  `applyMapItemData` 一个都没读，于是每个自定义物品都在它 BASE 的标题下出售（一份 Tip 是
  "Katen Kyokotsu" 的配方上面写着 "Purchase Tome of Experience"）。半个按钮位置就是整个位置：只写
  `ubpy`=2 的地图意思是 (0,2)。
* tooltip 里一个 REAL 换行就是换行（`wc3ToHtml`）。编辑器的文本框为每次 Enter 写 `\r\n`，而地图的
  配方用它们排版，哪里都没有 `|n`。
* 一个人按自己的名字被称呼，而大厅安在地图类型为 "user" 的槽里的 computer 按大厅标签称呼
  （`slotLabel`、`SlotConfig.mapController`）。BvO 把它的十二个玩家座位命名为 "Computer [1]"…
  "Computer [12]"。

**……以及在那里找出三项随自定义地图增长的成本**（docs/perf-logging.md 的报告，在开发者自己的
replay 上；同一段 22–37 fps → 无头 113–141 fps）：

* `Runtime.regsFor` —— 把事件注册放进 BUCKETS。BvO 造 8,085 个并跑约 200 个 timer，其中四十个周期
  0.02–0.05 秒；每次到期扫描整张列表，而每个单位事件先把它拷一遍。CPU 的 12% → 4%。
* 一个无法比一具身体宽度更靠近岗哨的 creep 已经 ARRIVED（`CREEP_POST_TAKEN`）。
  `CreateNUnitsAtLoc` 把十几个 creep 堆在一个点上，于是它们的岗哨相隔一具身体，被挤开的那些每
  tick 重跑一次失败的地面搜索、持续 GuardReturnTime、放弃、再开始：每秒约 60 次失败搜索。
* 两处每帧 LAYOUT 读：飘字那一遍的 `clientWidth`（HUD 写入之后的一次强制回流 —— 在每次攻击都飘
  一个数字的地图上占 6% CPU）和 `anyModalOpen` 的 selector-list `querySelector`（在 5,700 节点页面上
  每次 115 µs；现在用 live collection）。

### 受保护的归档 —— MPQ 读取器容忍什么

保护器除了脚本也损坏 ARCHIVE，用的是 Storm（游戏的读取器）不予理会的方式。读取器是
mdx-m3-viewer 的、打了补丁（`patches/mdx-m3-viewer@5.12.0.patch` 里的
`dist/cjs/parsers/mpq/{archive,hashtable,blocktable,file}.js`），而
`tools/tests/mpq-protection-test.cjs` 手工造出每种花招并断言每个真实文件仍能读回 —— 未打补丁的读取器
在前 9 个用例里失败 7 个：

- **跑过 EOF 的表**（或声称 2^28 个 entry）：按文件实际持有的整个 entry 数读取，用不存在的 EMPTY
  slots / blocks 补齐到声称的尺寸，于是 hash mask 是归档自己的；超过 2^20 的声称被砍到文件持有的量。
- **同名诱饵**：一次查找按探测顺序走过带该名字的 EVERY entry，取第一个 block 存在的
  （`FILE_EXISTS`，数据在文件内），优先 locale-neutral 的那个 —— 旧读取器停在第一个名字匹配处就说
  文件缺失。
- **"MoonLight" 位置**：一个文件的位置像表那样在 32 位里回绕，于是数据可以位于 header 之前
  （`block.offset` 本身不动 —— `FILE_OFFSET_ADJUSTED_KEY` 以它为键）。
- **一个解不出来的 `(listfile)`** 是没有列表，不是致命错误。
- **塞满垃圾的空槽**（Bleach vs One Piece 把全部 173 个填成 `0xEEEEEEEE`，让探测永不提前结束）
  一直都没问题：查找扫描整张表。
- header 经 `DataView` 读取，所以一个奇数偏移处的 buffer view 能工作。
- **带前导反斜杠的名字**不是保护器的花招，但读起来像：MPQ 没有文件夹，文件按它 WHOLE name 的
  hash 查找，于是 `\Naruto.mdx` 和 `Naruto.mdx` 是两个 entry。Angel Arena Allstars 以这种方式导入
  66 个文件（它的 `UnitUI.slk` `file` 是 `\Naruto`），而 `MpqDataSource` 以前剥掉反斜杠、一个都找不到
  —— 没有身体的英雄、效果和从不播放的连杀音效。它先按写出来的名字问（`nameOf`，
  `src/vfs/mpq.ts`），只在归档没有该 entry 时才问剥掉的形式（case 10）。

没处理的：**bzip2** 压缩文件（Storm 能解；读取器抛错 —— 语料里没有保护器用它），以及一个 sector
表本身损坏的文件（那个文件抛错；归档和每个其它文件不受影响）。这次补丁改动之后，dev server 必须
连同删掉 `node_modules/.vite` 一起重启，与任何 viewer 补丁改动一样。

### 1.31、Reforged 和 3.0 的 native —— 已声明，并以三种方式回答

为更新客户端造的地图会调用 1.30.4 `common.j` 从未声明的 native。对着 jassdoc 带注的 `common.j`
量过（github.com/lep/jassdoc，到补丁 3.0 —— wc3jass.com 服务的那个数据库），**331** 个 native 在这里
没有答案，现在全都有了。最后两个是 `BlzSetSpecialEffectTimeScale` / `BlzSetSpecialEffectTime`，
被押后是因为 jassdoc 的行文称 100.0 为正常速度；而 Blizzard.j 自己的 `SetUnitTimeScalePercent`
（`percent * 0.01`）和每个调用它们的地图都说 1.0，`src/render/specialFxClock.ts` 摆出了证据。

- 由 `src/compat/preludeLater.ts` **声明** —— prelude 的后半，按 prelude 自己规则属于 OUR file：
  它命名 API（318 个 native、16 个 handle 类型、那些 native 所带的枚举类型和事件的 318 个常量），
  不带任何暴雪代码。一个 `oskeytype` 是 Windows 虚拟键码、一个 event id 是 `GetTriggerEventId`
  比较的东西，所以那些保留更新游戏的数字；别的都不必。
- 由 `src/jass/natives/later.ts` **回答**，frame API 那份由 `src/compat/frames.ts` 回答。
  `tools/tests/jass-later-natives-test.cjs` 断言 prelude 声明的每个 native 都已实现。

每次注册都声明自己是三者中的哪一种：

| 种类 | 意味着什么 | 例子 |
| --- | --- | --- |
| BEHAVIOUR | 引擎有这个东西 | `BlzQueue…OrderById`（立即开始，旧命令接在它后面 —— 不是 shift 队列）、`BlzGetUnitAbilityCooldownPercent` 及其 setter、`BlzUnitHeal`、`BlzPauseUnitEx`（计数）、`BlzTriggerRegisterPlayerKeyEvent`、`BlzSendSyncData`、`BlzGetNumDoodads` / `BlzGetDoodadX…`、28 个 `BlzCreate…Destructable…` 创建器、`BlzIsTerrainPathableEx`、`BlzBitAnd/Or/Xor`、`MathRound`、像素 ↔ frame 换算、`BlzFrameSetParent` / `GetChild` / `AddText` |
| STORED | 一个这里没东西消费的设置；getter 答 setter | HUD 缩放、镜头类型和标签、两个新 handicap、英雄光晕、绘制还没读的 frame 属性（`FrameObj.extra`） |
| ABSENT | 一套这套引擎没有的 SYSTEM | Reforged HD skin（一个单位的 "skin" 就是它的类型）、面部动画、HD 水和雾样式、以及 3.0 的 equipment / bag / loadout 背包 —— 什么都不会被装备，每次 equip 被拒绝，"extended" 背包就是那六格 |

容易弄错的事：

- **键盘是脚本 INPUT。** `Interpreter.firePlayerKey` 像一次 dialog 点击那样被接入，于是 replay 带着它
  （game/replay.ts 里的 `key`）。宿主只在有键事件注册时监听。meta 集必须 EXACTLY 匹配 —— 一个在普通
  A 上的 trigger 不为 Shift+A 触发。LAN 客户端的键还到不了宿主的解释器。
- **排队的 order 是 "after"，绝不是 "instead"。** 引擎自己的 order 会排队；一个 ABILITY 的 order 没有
  排队形式，且在单位忙时被 REFUSED，而不是取代它本该跟随的那个 order 发出。
- **`BlzIsTerrainPathableEx` 按名字的字面读**；经典的 `IsTerrainPathable` 答相反的。
- **Sync data 刻意哪儿也不去。** 解释器在 authority 上跑一次，于是 `BlzSendSyncData` 被投递给发送者
  自己注册的 trigger。

仍不是 behaviour 的：minimap icon 和命令按钮效果是画不出东西的真实 HANDLE；命令按钮点击事件和
物品堆叠事件被注册但从不抛出；技能等级 ARRAY 字段答类型默认值。Reforged 3.0.1 `common.j` 的每个
对象字段常量都 DECLARED（issue #443）：一个技能和一个物品的带着更新游戏自己的 metadata id，于是一个
技能字段读写 1.30.4 AbilityMetaData 中该 id 点名的任何列（707 个；另 134 个命名后续补丁加的技能，
读它们的默认值），六个物品字段走经典物品 native，单位和武器字段在 sim 保存值的地方回答
（`src/compat/blzFields.ts` 列出哪些）；`BlzGetMouseFocusUnit` 和 `BlzGetLocale` 没有宿主，答 null /
"enUS"。完全没声明的：`RACE_PREF_FORSAKEN`（docs/patches.md）和 `ITEM_TYPE_EQUIPMENT`，后者的
index 是 1.30.4 自己的 `ITEM_TYPE_UNKNOWN`。

### 一条 SIMPLESTATUSBAR 的填充

地图为自己画的每一条 bar（血、蓝、Kobold Kingdom 的烛蜡、Risk Europe 的 "Fight Bonus"）都是一个
`SIMPLESTATUSBAR`：一张 `BarTexture` 从左起显示到 `BlzFrameSetValue` 所说的那么远，在 0 到 100 之间，
除非 `BlzFrameSetMinMaxValue` 点名别的端点，并由 `BlzFrameSetTexture` 换掉（hiveworkshop 316254）。
那张图在该值处被**裁断**、不是被压扁，盖在文件的 BACKGROUND 层之上、其余一切之下
（`fillBar`，`ui/scriptFrameTree.ts`）。一个值像文字一样就地打补丁
（`FrameModel.valueRevision`），从不重建：地图一秒写好几次它的 bar。我们过去只画背景。

### Gaias Retaliation —— 用游戏自己的控制台搭出的 HUD

Gaias Retaliation ORPG（`GaiasORPG_v1_3A`）不在控制台旁边画一个 HUD：它把控制台**拆开**。一个函数
隐藏一切（`BlzHideOriginFrames(true)`，然后按名字隐藏 `ConsoleTopBar`、`ConsoleBottomBar` 和
`ConsoleUIBackdrop`），一件件拿回来、各放到它要的位置 —— 十二个 `CommandButton_<i>` 以 0.77 缩放
排成 ONE row、六个 `InventoryButton_<i>` 成 2 × 3 块、小地图在左下角、Quests / Menu / Allies /
Log 按钮成它自己的一列圆按钮 —— 而且它也 READS 控制台：它的血条是每 0.04 秒解析半身像的
"657 / 657"。

`src/compat/stockFrames.ts` 是那些 1.32 frame 名字与我们控制台所由构成的 widget 之间的字典，
`GameHud.applyStockLayout` 摆放 widget。规则：

- **显示与否从结果读出。** 一个 stock 部件在屏幕上，当它链上每个 frame 都 visible AND（若
  `BlzHideOriginFrames` 生效）其中有一个是在它之后被显示或改父的。这正是让一张只是隐藏的地图
  （Test of Balance）仍失去一切的原因。
- **挂在地图自己某个 frame 上的部件随之去来。** Kobold Kingdom 隐藏控制台、按名字找到小地图
  （`MiniMapFrame`，与 `ORIGIN_FRAME_MINIMAP` 同一个 frame）、把它改父到自己的技能条上。它随后把
  两张图和它的目标计数器钉上去：钉在小地图上的 frame 站在我们的之上，而被给了 0 以上 LEVEL 的
  画在它上面。
- **只有脚本钉住的才被摆放。** 一个 absolute point 钉边；一个带角落和缩放的部件是我们自己的 cell ×
  那个缩放、从角落量起。脚本给命令行的间距 0.0305，正是我们的 cell（0.0396）× 0.77 —— 这就是
  尺寸吻合的校验。
- **锚在地图自己某个 frame 上**的，按那个 frame 被画出来的位置求解（`ScriptFrameOverlay.rectOf`），
  于是 frame 模型变化后控制台再布局 400 ms。一个被两个这样的锚钉住的文字部件是 `worn`：地图自己
  画那段文字，我们的不画第二遍。
- **半身像一旦被挪走就不画。** 引擎把它渲染在每个 frame UNDER，而一个自定义 HUD 把它塞在面板背后；
  我们的控制台堆在地图 frame 之上。
- **HUD root 保持挂起。** 聊天、游戏消息和错误行住在里面，不属于控制台；在此之前
  `BlzHideOriginFrames` 把它们也带走了。
- **系统按钮**跟随地图自己的 `UpperButtonBarFrame`（它的 TOC 重定义了那个文件）：尺寸与间距出自该
  FDF、角落出自脚本在第一个按钮上的锚、表面出自它按名字涂的贴图（`SystemColumn`）。
- **一个没有 backdrop 的 leaderboard 不画** —— "full-screen parent" 惯用法。

地图找出的两个引擎 bug，都与 stock frame 无关：

- **额外一次 `GetLocalPlayer` 遍里的 frame setter 抵达了这块屏幕。** 解释器为每个其它观者重跑一次
  local-player 块、拒绝世界写（`Runtime.presentationOnly`）；frame 模型是这台机器的屏幕，于是在那里
  setter 写那个玩家自己的拷贝（宿主为他们留着一份），此外什么都不写
  （[multiplayer.md](../multiplayer.md)，"The map's screen"）。没有它，一个按玩家搭一次、在
  `if Player(i) == GetLocalPlayer()` 里显示的 HUD 会把六份拷贝叠在一起画。
- **SIMPLEBUTTON 的内联 `Texture` / `String` 块从未被画** —— 只有四个具名的表面模板被画。一个
  脚本在那个子代上设美术的自定义按钮什么都没有。

选英雄又找出四个：

- **商店不必是建筑。** 职业选择器是一排 Neutral Passive HEROES，每个的 `Sellunits` 点名自己的英雄；
  Brave Soul 买一个。命令卡以前只在商店是建筑时才提供别家商店的货，且 `train` 要建筑的队列。
  一个作为单位的商店现在显示它的货架，而它的出售 —— 本来就不花时间（`SHOP_HIRE_TIME` = 0）——
  从卖家所站之处立刻交出（`SimWorld.enqueueTrain`）。
- **`BlzFrameSetLevel` 决定什么画在上面**，不是 frame 被造出的顺序。血条的填充（level 1）造在它的
  文字（level 3）之后，盖住了 "657 / 657"；一个 level 现在是 frame 的 CSS `z-index`。
- **`BlzFrameSetTextAlignment` 哪儿也没到。** 它按每个值自己的轴读取（TOP / MIDDLE / BOTTOM 垂直，
  LEFT / CENTER / RIGHT 水平），因为常见惯用法把 `TEXT_JUSTIFY_CENTER, TEXT_JUSTIFY_MIDDLE`
  "反着"传并画出居中的文字。
- **按类型造的 TEXT 以 0.010 绘制**，从录像量出（`DEFAULT_TEXT_HEIGHT`）；按我们此前假定的 0.013，
  威胁计的标题换行并被裁掉。

而且地图把它的 "Allied Forces" computer 的控制权给每个玩家，这把我们引擎画的 Team Resources 板推上
屏幕；它画在 multiboard frame 里，于是地图的 `MultiboardAllowDisplayBJ(false)` 现在也隐藏它。

以及加载本身：地图在 989 个导入模型上有 71 110 个 doodad，而每个 doodad 都重新取并重新解析一遍它的
模型，因为交给 viewer 的字节不按路径缓存。每次字符串加载现在走场景的缓存 solver（`mapViewer.ts` 里
的 `viewer.load` wrapper），doodad 点击搜索和可行走甲板查找是空间哈希，而 script-frame overlay 在重建
之间保留它解码的美术。

一个安装没有的贴图（地图点名 Reforged 的 `_hd.w3mod:textures\…`）被画成平的 GREY ——
`greyMissingTexture` 重新上传 viewer 的替代贴图，它原来是白的。

### W3Champions 的 Legion TD —— 诱饵 header 背后的 Lua 地图

Legion TD 11.4c（Team OZE，出自 W3Champions 地图包）是一张 1.32 Lua 地图，脚本经
Luraph 混淆、藏在保护器之后。它所需的一切都是通用缺口，而每个修复在它所在处点名缺口：

- **一个诱饵 MPQ header。** 归档在 512 带一个假 header、在 1024 带真的；viewer 的 `searchHeader`
  取了第一个。它现在取第一个其 hash 和 block 表位于文件之内的（`isarchive.js` hunk；
  `tools/tests/mpq-protection-test.cjs` case 11）。
- **来自 Lua 的 JASS 数组全局。** `bj_FORCE_PLAYER[i]` 对 Lua 是一张 table —— 一个代理，其
  `__index`/`__newindex` 读写 live `JassArray`（`compat/lua/host.ts`）。
- **`Player(i)` 越界是 null**（28 个客户端槽，`CLIENT_PLAYER_SLOTS`）：脚本循环 `Player(i)` 直到
  什么都没拿回来。
- **游戏自己的 FrameDef 模板。** `BlzCreateFrame("ScriptDialogButton", …)` 点名
  `UI\FrameDef\FrameDef.toc` 里的一个模板，游戏启动时加载它；地图的 frame 现在在那里找到它们，而
  每个模板背后的文件随地图的屏幕挂载（`compat/frames.ts` 的 `gameTemplates`、
  `FdfLibrary.loadSync`/`filesBehind`）。
- **它的加载屏**是地图模型（`war3mapImported\LoadingScreen.mdx`）盖在一张 1672×941 DXT5 `.dds` 上。
  三件事让它一直黑着：加载场景没有 DDS handler；S3TC 拒绝一个边不是完整 4×4 块的 level-0 图像
  （INVALID_OPERATION，WebGL 1 和 2 皆然 —— `dds/texture.js` hunk 改为在 CPU 上解这样的图像）；
  以及模型 states min = max = 0，于是 viewer 的球测试把它剔掉了（加载场景从不剔除）。它的平面横跨
  x −0.1333…0.9333 —— 为宽 16:9 UI 做的美术 —— 并且以盒中心为基准不拉伸地画，如那个客户端所示；
  stock 屏幕继续拉伸。
- **一个什么都不采集的 builder。** builder `u00T` 是一个 Acolyte，带 91 项 "Structures Built" 列表
  而没有采集行；一个带 `Builds` 列表的单位就是 worker（`BUILDER_ONLY`，data/races.ts），于是它得到
  自己的 Build 按钮。
- **一个不点名任何 kind 的武器 Targets Allowed 不限制任何 kind。** 每个波次 creep 是
  `ua1g=enemies,vulnerable`、每个战士 `ua1g=enemies`；读成 kind allow-list 时它们谁都打不到，每一波
  都站在出生点（`weaponVs`、`WEAPON_KIND_WORDS`；`tools/tests/sim-attack-order-test.cjs`）。
- **`IsNoVictoryCheat`/`IsNoDefeatCheat`** 回答游戏的 `itvexesme`/`strengthandhonor`。

**W3C 锁被原样留着。** 在 8.68 秒，脚本经 `Preloader` 读
`\Legion_TD_TeamOZE\Player 1\W3C\DataW3C.txt`、同步它，并击败每个文件不带 token 的玩家
（"This Game Version is for W3C ONLY"），除非 `IsNoDefeatCheat()`。那个文件由 W3Champions 客户端
（`launch_preload_write`）从它的服务器写出，所以伪造它等于绕过作者的平台锁 —— 拥有地图的玩家在
W3Champions 上玩它，而在这里测试用 `strengthandhonor`（dev drawer 的 **No Defeat**）。dev boot
`?dev&edition=tft&map=Legion&close=1,2,3,4,5,6,7` 给脚本一个座位去同步；开放、无客户端的座位让
它的同步循环等着。

尚未定下：它 `-pracmix` 模式里的第 1 波是 100 只 Crab 进一条路。数量定在混淆过的 Lua 内部，没有公开
资料说真实游戏刷什么。

### W3Champions 的 Direct Strike —— 会重新应用自己的 frame UI

`5335_Direct Strike 6.5.13f.w3x`（w3i v39，无 listfile）是一张 JASS 地图，整个前端都是 script
frame：模式投票（Classic / Draft / Mixed）、种族选择、Menu、Ability A.I. 和 Move Army 按钮。八件事
挡在它与打出一波之间：

- **一个以错误扩展名命名的贴图。** 它的加载屏模型点名 `FullScreen.tga`，而归档里是
  `FullScreen.dds`。1.32+ 客户端在三种扩展名中任一种下都能找到图像，于是 asset solver 和加载场景
  都试孪生（`imageTwins`，render/assetSolver.ts）。viewer 从字节读格式。
- **文字按钮的文字是它 label 的。** `BlzFrameSetText(button, "Menu")` 落在它 `ButtonText` 点名的子代
  上（`ScriptDialogButtonText`），字母画在那里。在做到之前每个按钮都是空盒子（`textNames`，
  ui/scriptFrameTree.ts）。
- **主人隐藏的 tooltip 永不显示。** 地图在游戏 UI 上停八个选项 tip，并在其选项面板打开前隐藏它们的
  按钮。不加区分地画出来，它们叠成一行读不出来的东西。
- **一个什么都没改的 setter 不是重建。** 地图每游戏秒重新应用约 450 次同样的 frame 状态。每次
  `BlzFrameSet*` 都顶 revision，于是面板无休止地重新挂载，一次点击落在最新 tree 不认识的按钮上。
  setter 只在 frame 状态移动时才顶（`stateOf`，compat/frames.ts）。一个锚被 IN PLACE 替换，因为
  重新推一个 point 会重排列表并被读成变化。
- **模板上指向不存在 frame 的 point 永不被设置。** 它的镜头滑块是
  `BlzCreateFrameByType("SLIDER", …, "QuestMainListScrollBar", 0)`，给了尺寸和一个 point，而模板把
  它的 TOPRIGHT 钉在 `QuestMainContainer`（QuestDialog.fdf）上。求解器把未知名字读成父，于是一个
  隐形滑块盖住大半屏幕并吞掉世界里每次点击。脚本 tree 丢掉这样的 point（`dropDanglingPoints`）。
- **doodad 的缩放沿地图的轴。** 建造区由压扁到 0.01、拉伸 18.5× 或 28×、转四分之一圈、四角带
  cap 的 `City_LowWall_ShortEndCap` 勾边。它的长度只有在旋转之后沿 WORLD X/Y 拉伸才贴合那个矩形。
  mdx-m3-viewer 在模型自己的轴里缩放，于是把勾边画成穿过建造区的白色十字
  （`render/doodadScale.ts` 有算术）。

- **它自己的 skin 也点名孪生。** 地图的 war3mapSkin.txt 把 `EscMenuButtonBackground`、控制台贴片和
  上方按钮送到 `UI\HUD_Override\*.blp`，而地图发的是 `.dds`。UI 的图像加载器也收孪生
  （`imageBytes`，render/assetSolver.ts），否则每个脚本按钮都是一圈金框围着空。
- **Script frame 画在控制台之上。** 它们是 FRAME 组，而控制台是游戏画在底下的 SIMPLE frame。控制台
  条曾盖住 Move Army Front / Back 的下半（style.css `.script-frames`）。

一个按钮的表面是安装自己的美术、并非完全不透明：`human-options-menu-background` 和
`quest-normal-background` 都带 alpha 191。在世界之上，一块 Legion TD 面板本该透出一点背后的东西。

待查问题：地图给每个座位 0–5 一个基地和一个 builder（没人选的座位随机种族），尽管
`GetPlayerSlotState` 正确地答 EMPTY。真实游戏在一个短大厅里是否同样做，还没查。Dev boot：
`?dev&edition=tft&map=5335_Direct&close=1,2,3,4,5,6,7`，然后 Classic → 一个种族；食物盒里倒计时到
0 时第一波出发。缺的美术是 Reforged-only 且在预期之内。

### W3Champions 的 Castle Fight —— Reforged 布局的表、bzip2，以及出生即隐藏的 builder

`5329_Castle_Fight_DE_beta10.12_w3p.w3x` 是一张 Wurst 编译的 Lua 地图，经 W3P 保护器：字符串被加密、
对象数据以游戏自己的表按 REFORGED 的布局写出，而归档用的是 stock 读取器没有的压缩。六件事挡在
它与打完一轮之间（抽签 → 建造 → 刷兵 → 兵线交战）：

- **bzip2 sector。** Storm 的 mask bit 0x10。viewer 补丁加了一个按格式写出的解码器
  （`parsers/mpq/bzip2.js`）并 FIRST 撤销它，因为 Storm 最后才应用它。在它之前，地图的表根本打不开。
  `tools/tests/map-reforged-tables-test.cjs` 对着 `bzip2` 工具自己的输出检查它，含三块流和
  bzip2-over-deflate。
- **Reforged 的 profile 布局**（`src/data/reforgedProfiles.ts`）。美术从 SLK 搬进了 `*Skin.txt`
  （`UnitUI.slk` 根本没有 `file` 列，于是每个单位都被当作无模型跳过），一个 skin 字段可以按 FLAVOUR
  写（`walk:sd`/`walk:hd` —— 这里 `:sd` 是普通字段、其余丢掉），而在 w3x2Lni 的约定中
  `Name`/`Tip`/`Ubertip`/`Hotkey` 字段坐在 Func 行里，没有 Strings 文件。`backfillStrings` 从它们
  填一行 Strings，而 Strings 值永远胜出，于是安装读到的与以前完全一样。
- **地图脚本里的 common.ai 价格 native。** `GetUnitGoldCost`、`GetUnitWoodCost` 和
  `GetUnitBuildTime` 也为地图回答（natives/world.ts）。留 nil 时，一轮的搭建立止在
  "attempt to call a nil value"。
- **一个被创建的单位在 `CreateUnit` 内部就进入它的 region。** 回合开始造出 Ultimate Builder 并在
  下一行就隐藏它，而 builder 抽到的建筑由它的 enter-region trigger 发放。在 tick 末尾泵出时，
  builder 已经隐藏，而一个隐藏的单位什么也不穿越：开局是一个空的建造菜单。脚本的 `CreateUnit`
  现在记录这次穿越、并在返回之前跑注册的 filter（地图的 indexer）（`Interpreter.enterRegionsNow`；
  trigger 的 action 在创建线程放手之后，docs/triggers.md），而引擎 OWN 的新生者（computer 立的一座
  建筑、一个训练出的单位）在脚本泵的 TOP 进入它们的 region，早于它们的 order 和 construct 事件
  （`Interpreter.enterNewUnits`）。地图的单位 indexer 建在那个事件上，而它的 order handler 对一个
  未索引就遇上的建筑打印 "error - E40"。region 泵把两者都记录，于是不重复抛
  （`tools/tests/jass-region-pump-test.cjs`）。
- **地图自己的字体。** 它的 war3mapSkin.txt 点名 `MasterFont=universal.ttf`（13 MB、47 060 个字形），
  而它的 tooltip 把属性图标（攻击、建造时间、生命、护甲）写成只有那个字体有的 Private Use 字符
  U+E000…U+E008。它进入字体栈、紧跟在 Friz Quadrata 之后（`setMapFont`，ui/gameFont.ts）：文字保留
  经典字面，地图的回答补 Friz 做不到的。Chromium 的 sanitizer 在 glyph 47050 上拒绝该文件，那个字形
  的 point flags 设了保留位 0x80。Windows 忽略那位，而每份字体走的拷贝会清掉它（ui/unhintFont.ts、
  `tools/tests/font-unhint-test.cjs`）。
- **兵线是刻意不可建造的。** 地图自己的寻路（`war3map.wpm`）把鹅卵石兵线标为 0x08，于是一个放置
  幽灵在那里变红、在旁边草带上变绿。那是地图，不是 bug。

* **它按文字的大小布局 UI。** 每个表行与其中文字的 `BlzFrameGetHeight` 一样高，一串标签按它们的
  `BlzFrameGetWidth` 居中。两者都答 0，于是行和标签叠在一起。一个 TEXT 现在答它的字所占的
  （`compat/frames.ts` 里的 `sizeOf`，由 `ui/fdf/render.ts` 的 `measureUiText` 以我们画的字面量出），
  而脚本设为 0 的一个维度保持自动而不是把文字裁没。
* **它的记分板挂在游戏自己的 multiboard 上**：一个单列、格子里什么都没有的 board，
  `MultiboardTitleBackdrop` 和 `MultiboardBackdrop` 按表定尺寸，表的 frame 在
  `MultiboardListContainer` 上。那三处现在是真实位置：脚本的尺寸抵达 `ui/multiboard.ts`，而 frame
  钉在 board 被画的位置并随它来去。
* **`SubString(name, 0, -1)` 是整个名字。** 脚本在 `#` 处切一个 battle tag，而对没有 `#` 的名字搜索
  答 -1。一个早于 start 的 end 跑到字符串末尾（jassdoc 量到的
  `SubString("abcdef", 2, 0) == "cdef"`）；我们答 ""，于是每个名字都是空白。

Dev boot：`?dev&edition=tft&map=5329_Castle`，然后 OK → Ladder Modes → I'm ready → 六次抽签。

### W3Champions 的 Survival Chaos —— 11 号座位以上的人、每人一块屏幕，以及 condition 里的启动

两张地图：`5076_SurvivalChaos4.33w3c.w3x`（混淆 JASS）和
`5473_SurvivalChaosReborn_v1.59c.w3x`（Wurst 地图）。四个玩家的基地互送波次；拥有波次的 computer
坐在自己的座位上。两者都从第一次投票玩到一座基地倒下。

- **保护器可以藏起哪个编辑器保存了地图。** 4.33 的 w3i 说 v25 且没有 build，可它的人坐在座位 10、
  12、13、15，那是只有 24 玩家表才有的：在 12 玩家表上读，四个基地里三个是中立方的。w3i 没写
  build 时，`mapFormat.ts` 读脚本：一个 frame native 意味着更新客户端（`LATER_CLIENT`），而一个对
  12–23 座位的 `SetPlayerController`（`scriptSeats`）意味着宽表（`widePlayers`）。
- **每个玩家有自己的记分板。** 四块同时挂着，最后画的那块被读成我们的。在这台机器唯一屏幕上画的东西
  忽略另一个座位对 `GetLocalPlayer` 块的一遍（`natives/ownScreen.ts`）。
- **脚本按单位 id 命令一个建筑 UPGRADE。**
  `IssueTrainOrderByIdBJ(foundation, …)` 给没选的人随机奖励。它以 "train" 发出，而 Foundation 不做
  这个（`Authority.objectOrder`）。
- **Reborn 把整个启动跑在一个 condition 里**（Wurst 的 `TriggerEvaluate`），而那个启动读
  `GetLocalPlayer`。per-seat 的遍让它每玩家跑一次，游戏在最后一个玩家的拷贝里继续：模式投票从不
  显示、屏幕上的种族面板是玩家 3 的，于是在它上面没有一次点击算数。一个在地图自己全局里存东西的
  condition 是 work，只跑一次；而一遍为另一个座位写到变量的东西在它结束时被放回
  （docs/multiplayer.md 7b）。
- **它的面板站在控制台之上。** 半身像的空 socket 曾被涂黑盖在它们上面；它现在什么都不画（控制台
  背衬本来就是黑的）。地图的 frame 留在 socket UNDER：Gaias Retaliation 的 HUD 美术躺在它的小地图
  和命令按钮之下，把层上移会藏起它们。比盒子高的文字从上面溢出而不是被从字母中间切断；这是我们的
  选择，没有资料说客户端怎么做。
- **一个短一字节的 JPEG mip。** `RogFoot.blp` 和 `Frost2.blp` 声明的 mip 尺寸把结束标记切掉一半；
  viewer 补丁补一个字节。

Dev boot：`?dev&edition=tft&map=5076_Surv&player=10`、
`?dev&edition=tft&map=5473_Surv`。

### W3Champions 的 Mini Dota —— 由库搭出的英雄选择器

`5438_Mini_Dota_Reforged` 是一条路上的五对五，军队 computer 在座位 5 和 11。双方队长各禁选、所有人
选人，Castle 或 Black Citadel 倒下结束。它的脚本是可读的 GUI 和 vJass，而选择器是 Tasyen 的
HeroSelector、HeroInfo 和 TeamViewer，许多地图共用的库。它们要的东西：

* **一个按类型造、没人给尺寸或位置的 frame 没有面积。** HeroSelector 在它整个盒子上方留一个
  "indicator" 按钮，只在选中英雄时才给位置。我们的布局用未放置的 frame 填满父，于是那个按钮吞掉
  每次点击、一个英雄都选不了（`scriptFrameTree.ts` 写 width 和 height 0）。
* **`BlzFrameSetText` 在 TEXTAREA 上设置它的行。** 它以前找一个 label，于是英雄的描述框一直是空的。
* **一个 SPRITE frame 可以是游戏自己的自动施法闪光。** 选中的英雄用 `UI-ModalButtonOn` 标记，
  被禁的用地图重新着色的那份拷贝。`modalRampOf` 从模型的四个发射器读出颜色，
  `ModalButtonFx` 画它，与命令卡用的是同一套绘制。还没画别的 sprite 模型。
* **`BlzGetAbility…Tooltip` 收的是 "Unit/Item/Ability/Tech Codes"**（jassdoc），其 `<ID,Field>`
  引用回来时已填好。英雄自己的文字按 unit id 问。
* **一个谁都没有的 id 的 `GetObjectName` 是 `""`。** HeroSelector 在提供一个英雄之前正好问这个。
  地图的第 25 个是 Forsaken Paladin，这里不存在（[patches.md](../patches.md)）；以原始 id 回答时，
  他进了随机池，抽到他的玩家没有英雄。
* **`GetLocalPlayer` 块里的一次查找不被拒绝**（[multiplayer.md](../multiplayer.md)，item 7b）。

* **base 表省略的武器槽。** 它的塔由 MAP 自己的单位编辑声明为有武装（在一个没有武器的类型上设
  Targets Allowed）。`declareSlots`（objectData.ts）按任何一次编辑所述、以任意顺序给槽装武器；
  只从 base 行读，没有一座塔开过火。
* **"All players" 不装不在场的人。** 45 秒选人阶段结束于 `ForForce(GetPlayersAll(), …)`，它给每个
  没英雄的人强加一个、只问该玩家是不是十个英雄座位之一。我们的 `ForceEnumPlayers` 走过 `config()`
  声明的每个槽、连空椅子也算，于是一场 3v3 在基地里多出四个英雄（`enumSlots`、
  `src/jass/natives/forces.ts`）。

Computer+ 玩它，每个版本都玩（[mini-dota-ai.md](../mini-dota-ai.md)）。更老的版本要得更多：

* **一个零字节归档 entry 是空文件，不是缺失**（`vfs/mpq.ts`），而被清空的 `*Func.txt` 用它
  `*Strings.txt` 孪生所带的字符串回答（`vfs/mapTables.ts`）。
* **`realHP`、`realM` 和 `realdef` 是电子表格的答案，不是数据源。** 优化器丢掉它们，于是一个
  0.49 的英雄生来 90 点生命、没有魔法。`loadUnitRegistry` 从 base 列和他的属性算出英雄的生命、
  魔法和护甲；安装自己的派生列在它发的每个英雄上都一致。
* **一个死了的单位仍有一方。** 死亡 trigger 里的 `IsUnitAlly(GetTriggerUnit(), p)` 问一个 sim 已放手的
  单位；答 "no" 时双方的复活 trigger 都拒绝、没人回来。handle 自己的玩家回答（`isUnitAlly`，
  jassHooks.ts），就像它的类型为 `IsUnitRace` 所做的那样。

### W3Champions 的 melee 地图 —— 挡在游戏前面的一层库

每张天梯地图（1v1、2v2、4v4、FFA、ATR 和 RoC 那套）都是普通地图，把一个 w3ts 库编译进它的 Lua：
`-commands` 列出它加了什么 —— 一个时钟、每个矿上方的工人计数、被拒单位头上的 "!"、自己的小地图
图标、一个 creep 可能的掉落在命令卡上、缩放、`-draw` 和 `-gg` 投票。几乎全部 w3i melee flag 是
CLEAR，于是它们经 `startCustom` 进来，而 Computer+ 把它们当作 altered melee 地图来玩
（docs/computer-plus.md）。

- **所有人挤在地图正中一个点上**，是库在地图自己的 `config()` 之前调用 `os.clock()`。当时没有
  `os`，`config()` 死在第一行，起始位置从未定义，每个基地建在 0,0。`os`（`compat/lua/osLib.ts`，
  v0.4.29）是解药。`Runtime.applyLobby` 是下一个的兜网：一个 `config()` 没给起始的座位取地图自己
  文件里的那个（`LobbySlot.start`），控制台会说明。
- **它的设置是 preload 文件里的 Lua。** w3ts 的 `File` 合上 `Preload` 调用并写
  `//! beginusercode … //! endusercode`，游戏在 Lua 地图上把它当 Lua 跑。当 JASS 读时它解析不了，
  于是没有一项设置活过一局（`compat/lua/preloadLua.ts`，在自己的环境里跑，因为该文件给 `Preload`
  赋值）。
- **被派去矿或树的工人是一次 ORDER**（`smart`，瞄准它），Return Resources 也是；两者都没通报给
  trigger（`Authority.notePlayerOrder`）。矿是脚本认识它的那个单位（`mineAsUnit`）。工人计数不听别的。
- **一个文字标签只在被挂起时才接受新的 ALPHA。** 工人计数对一个正在跑的标签要 100 % 透明度，
  并被读到。
- **`print` 是每个玩家屏幕上的一行**，因为每个客户端都跑脚本；draw 投票没有别的行。`main()` 期间
  打印的文字等加载屏抬起，否则它的十二秒花在加载屏背后。
- **掉落预览钉在命令卡上**：每个 `CommandButton_n` 一个图标，于是那些在 frame tree 里站在控制台画
  它们的地方（`Hud.consoleButton`），而钉在它们上面的东西画在控制台之上。它的 tooltip 被注册它们的
  脚本隐藏：一个 tooltip 的可见性属于引擎。
- **Minimap 图标**（`CreateMinimapIcon…`）是在一个点上或一个单位上的小模型，各带它仍能显示的最深雾
  （FFA 地图还带一个由它们画出的收缩环，当前版本没有东西启动它）。
- **刚死单位的 `IsUnitVisible`** 问的是它倒下的位置（`natives/predicates.ts`）：死亡事件被听到时它
  已离开 sim，而 "no such unit" 把被拒单位头上的 "!" 从旁观玩家那里藏了起来。
- **RoC 地图的攻城器械**点名 `catapultold.mdl`、`ballistaold.mdl` 和 `warwagonold.mdl`，是更新构建给
  本安装以 `Catapult.mdx` 等持有的混乱之治模型的名字（`RENAMED_MODEL`、`vfs/derivedArt.ts`）。
- FFA 和 4v4 地图的 `Lua error: … attempt to index a nil value (upvalue 'owner')` 是地图自己的：
  它的 "unit denied" trigger 查一个没人杀过的单位的杀手。

矿还带 OUR 的 crew 标签（`worldOverlays.ts`），于是这里一个矿显示两种计数；`-workercount` 把地图的
关掉。

### W3Champions 的 Risk Europe —— 一张自己画小地图的地图

`Risk_Europe_4.09-rc_1v1_w3c.w3x`（w3i v33，由 TypeScript 出的 Lua）。233 座城市的欧洲：两名玩家
各分到 22 座、在它们那里训练、把一个士兵走上城市的圈去占领、每 60 秒一回合按整国领钱、在 140 座
城市时获胜，三局两胜。没人坐的座位就是没人：只有一个玩家时它立刻说 "Victory by default!"，所以
需要两个。

- **`rawget(_G, name)` 必须看见引擎的名字**（`installRawget`，`compat/lua/host.ts`）。在游戏里
  native 和 blizzard.j 是 `_G` 的 raw entry；我们的出自 metatable，而 `rawget` 按定义跳过它。
  Total Initialization 这个常用的启动库就那样找 `MarkGameStarted`，把 "no such function" 读成
  "already started" 并扔掉自己的 API，于是地图什么都没跑。它随后在上面包一层 wrapper，所以
  blizzard.j 自己的调用必须抵达 wrapper、wrapper 的调用抵达原件（`callFunction(…, engineOnly)`）。
- **`getmetatable(_G)` 必须回答 nil**（`installMetatableDoors`，`compat/lua/host.ts`）。
  同一个事实从另一面看：游戏的 `_G` 没有 metatable，而我们的有一个。
  Legion TD 11.5（Team OZE，一坨 Luraph 混淆块、整个游戏 init 都在里面）
  带着一个完整性守卫：给 `getmetatable(_G)` 和它期待的每个全局函数拍快照，
  四秒后再查一遍，不一致就同步一个 kill switch、
  其 handler 对每个玩家调 `EndGame` —— 地图"崩"在模式选择处、哪里都没有报错。
  桥的 metatable 被藏起来，而**地图**设在 `_G` 上的那个被放在旁边、
  在引擎的名字之后被问，于是靠 `__newindex` 抓晚来全局的守卫
  表现得和游戏里一样。靠在携带那个开关的 `BlzSendSyncData` 处
  dump 混淆块自己的 VM 寄存器（`lua_getstack`/`lua_getlocal`）找到：
  守卫的那张表就坐在一个 local 里、字段名完好。
- **一个没有长度的雾是它距离处的一堵墙。** `SetTerrainFogEx(0, 100000, 100000, …)` 把雾放到看不见；
  除以零时它把世界涂黑（`render/fog.ts`）。
- **小地图属于地图。** 每个单位类型都有 `Hide Minimap Display`（`hideOnMinimap`，没有 stock 单位设
  它，由 `minimapView.ts` 尊重并带给 LAN 客户端），而脚本每秒五次在小地图上挪动多达两千个裸
  BACKDROP。那些不是 tree 的 frame 而是 MARKS，画在一张 canvas 上（`FrameModel.marks`、
  `ui/minimapMarks.ts`）；让它不止于一张图的第一样东西（一个子代、一个锚、一个 tooltip、一个事件）
  就又把它变成 frame。
- **`ConsoleUIBackdrop` 的宽度是 HUD scale**：100 % 时 0.8，与窗口形状无关。脚本除以 0.8 来找
  小地图。我们答了窗口宽度。
- **资源条是一面钟。** 木头的文字被清空，upkeep 行挪到它新图标旁边数秒；supply 是回合；三个提示经
  `BlzFrameGetChild(ResourceBarFrame, 1…3)` 被关掉（`resourceReadouts`、`compat/stockFrames.ts`）。
  一个脚本写下的数字一直留到引擎自己的值变化。
- **锚在游戏 UI 上**（`ORIGIN_FRAME_GAME_UI`，或地图自己 .fdf 里的 `"ConsoleUI"`）是锚在 4:3 盒上；
  丢掉它们时八个选项按钮挤在一个角落。一个没有尺寸、锚和对齐的 `String` 写在它那条的中间。
- **一个事件以它 NOW 的样子命名单位的 owner。** 脚本把一个单位送人然后命令它；order 的事件用旧
  owner 写下、在被听到时把那个旧 owner 放回 handle，于是一个被夺的刷兵点继续为没人工作
  （`unitForSim`、`getUnitOwner` hook）。
- **货舱的按钮是 order 和技能。** Load 是瞄准乘客的 852046、乘客槽上的一次点击 852047、
  Unload All 是它位置上的 852048，各自（Load、Unload All）后面跟着按钮自己 rawcode 下的 SPELL 事件
  （`readyHoldCast`，sim/world.ts）。这里的船只在港口的卵石上能装卸，而脚本通过从那些事件里拦住船来
  说明这点，于是它们在任何人移动之前一步抛出。它的船在同一个 base code 上带两个 Unload 按钮，而
  一对曾被当成技能施放而不是卸货。
- **任务日志的要求框可以缩小**（`questItemsBox`）：它的任务是几页文字、没有要求，描述挂在那个框下。
- **对友方货舱的 `smart` 会上船**，与右键一样。Auto-Load 不过每秒一次、对附近每个人发那个 order。
- 一个玩家的军队摊在空座位上（归玩家 2、3、4… 的士兵，完全共享控制），框选和编组 order 早已把
  它们当作自己的。

没回答的：`UNIT_BF_USE_EXTENDED_LINE_OF_SIGHT`（1.30.4 里没有这东西）；它排名统计按钮点名的
`BoxedText` 模板，地图自己的文件从未定义；以及它对 Allies 和 Escape 窗口的编辑（前者上面一列命令，
后者没有 Save、没有 Exit Program），这里保持游戏自己的。

### W3Champions 的 Warhammer: Eternal Strife —— 十六个种族，靠打字选

`(2)WHEternalStrife_2026-11-14_{AL,LR,NIS,ST,TH}.w3x`（w3i v39、JASS、92,000 行，五张同样的对象
数据）：在五张天梯地图上 melee，十六个 Warhammer 种族与 stock 四个并列。地图在 0.01 秒停住游戏、
列出种族，等每个人都打出一个（`emp`、`skv` … 或原始种族用 `no`）后继续；computer 拿一个 stock 种族。

- **停住的对局里聊天仍工作**（docs/pause.md）。没有它地图根本启动不了。
- **`war3mapMisc.txt` 在 `[Misc]` 之外还有段**：`[TWN2] DependencyOr=hkee,ostr,…,h017`，连同
  `[TWN1]`、`[TWN3]`、`[TALT]` 和 `[HERO]`，是编辑器的 "Dependency Equivalents"，地图对
  `Units\ItemFunc.txt` 里同名行的替换（`MapMisc.equivalents`、`applyMapEquivalents`）。不读时没有
  自定义大厅是 town hall 或 tier、没有自定义祭坛是 altar。
- **`Requirescount` 为 0 拿走英雄的 tier**（`applyTechMods`）：它的吸血鬼领主是 "Tiers Used" 0 的
  Blood Mage 和 Death Knight，由脚本配给。那个计数以前只增长天梯，于是第二个吸血鬼要一座 human Keep。
- **一个死了的单位保留它的类别。** 对局结束于 `IsUnitType(GetDyingUnit(), UNIT_TYPE_TOWNHALL)`，
  而一座被毁的大厅在它的死亡 trigger 跑之前已离开 sim：`deadTypeIs`（jassHooks.ts）现在从类型自己
  的行回答 giant、sapper、townhall、ancient 和 tauren，对 `IsUnitType` 和 `IsUnitIdType` 都一样。
  以前没人能赢。（地图在 180 秒后才给那个 trigger 装弹，所以更早的一次击杀什么都不决定 —— 那是它
  自己的规则。）
- **升级也有 skin 文件**：全部 953 个的名字和图标在 `war3mapSkin.w3q`，而一个升级的热键可以像任何
  别的那样是 `TRIGSTR_`。
- **一个图标可以是归档里的 `.tga`。** 每个路径进来时按 `.blp` 读，于是最后问的名字是 `.dds` 和
  `.tga` 孪生（`iconFileCandidates`）。

## 3.0 编辑器的地图（w3i v39、war3map.doo v13）

在 **Test of Balance v1.30-4p.w3x**（编辑器构建 3.0.1）上，对着同一地图的 v1.24（w3i v33、doo v8）
逐字段量过 —— 两个文件持有同样的 doodad 和同样的玩家，所以每一处差异都属于格式。还没有公开笔记覆盖
任一种布局；新字段 MEAN 什么未知，它们被读过去并按读到的保留。

* **`war3map.w3i` v39** —— 多 69 字节 header、每个玩家多一个 int：加载屏编号之后一个 int；全局天气
  与声音环境之间 24 字节（一个 int、三个 float、两个 int）；三个镜头距离之后十个 int；每个玩家的
  race 之后一个 int。带上全部这些，文件消耗到最后一字节。门控在 `version > 38`：33 到 39 之间没见
  过任何东西，在那里猜会误读一个今天能读的文件。
* **`war3map.doo` v13** —— 每个 doodad 记录长 20 字节：flags 前一个 int、item sets 后一个 int、
  editor id 后十二字节。那十二字节的第三个 int 是一个 COUNT，数着记录之后 36 字节的条目：
  Test of Balance 每条记录都是 0，但 W3Champions 的 **Fading Autumn v1.3.3b**（同一个 3.0.1 编辑器）
  给它 4686 个 doodad 中的 52 个各一个条目 —— 一个颜色、三个 float（20、5、1000）和三个 int，
  读起来像一盏灯。不带 count 读，第一条这样的记录挪动后面每一条、文件跑出末尾；带 count 读，
  遍历精确落在 terrain-doodad 段上。
* **`war3mapUnits.doo` v13** —— Fading Autumn 有一个（Test of Balance 没有）：每个已放置单位长出
  doodad 的两块，flags 前一个 int 和带 count 的同样十二字节尾巴，在 creation number 之后 ——
  v8 是 115 字节而它是 131，全部 102 条走到文件最后一字节。没有一条带条目，所以对单位而言 count
  是按 doodad 的方式读而非已被证明。两个读取器都是 viewer 补丁的（`doo/doodad.js`、
  `unitsdoo/unit.js`），门控在 `version > 8`。
* **一张宽度不是 16 tile 倍数的地图**（这里是 84×84）。viewer 的剔除 `Grid` 把地图宽度除以它
  2048 单位的 cell 并留下小数，于是它的 cell 被归到小数键下、第一帧在数组的一个洞上抛错。它现在
  向上取整。
* Test of Balance **没有 `war3mapUnits.doo`** —— 它唯一一座建筑由脚本造。
* 两个脚本函数：`UnitAlive`（common.ai 的 native，由地图自己声明 —— 它答类型默认值 false）和
  `UnitHealBJ`（3.0 Blizzard.j 的函数，在 `src/jass/natives/later.ts` 里按我们的回答）。

## 陷阱

* **改完 viewer 补丁后，重启 dev server 并且删掉 `node_modules/.vite`**，否则 Vite 供的是补丁前的
  bundle、改动什么也没做。见 [`docs/lighting.md`](../lighting.md) 里那要花掉的一小时。
* **`pnpm patch-commit` 从 edit 目录重新生成 WHOLE patch，于是一个过期的 edit 目录会静默删掉
  hunk。** `node_modules/.pnpm_patches/mdx-m3-viewer@5.12.0` 可能早在之前的会话里就存在、且比 git
  里的 patch 文件更老 —— 从它提交会一声不响丢掉三个 Video-options hunk（`blp/texture.js`、
  `mdx/particleemitter2.js`、`mdx/handler.js`）。删掉该目录、跑 `pnpm install`，再 `pnpm patch` 得到
  一个从 CURRENT patch 建出的，之后核对：把 `node_modules/mdx-m3-viewer/dist/cjs` 拷到一边，用之前的
  patch 重装，再 `diff -rq` 两棵树 —— 允许不同的只有你本想改的那些文件。
* **一张更新格式地图是对着 1.30.4 DATA 玩的。** 读文件不等于跑那个补丁。安装门保持原样，而 Step 0
  的缺 base-id 行正是让这个不匹配可见而不是神秘的东西。
* **w3e flags 必须一模一样地出来。** 一个悄悄给 `water` 或 `boundary` 重新编号的 v12 分支，是每张
  Reforged 时代地图上的寻路和雾改动，而且什么都不会抛。
* **别让这一层漏出去。** 一个玩法文件问起地图的编辑器版本那一刻，这就不再是兼容层而是引擎的一个分支。
* **compat prelude 是 TEMPLATE LITERAL，所以里面一个反引号就结束字符串。** JASS 没有反引号，但一条
  想引用标识符的注释有 —— 而失败是离肇事那行一百行开外的一处 TypeScript 语法错误。
* **fengari 在它自己的浏览器守卫之前、模块作用域里读 `process` 两次** —— 在 `luaconf.js` 和
  `liolib.js` 里 —— 于是仅仅在浏览器里 import 它就抛 "process is not defined"。打补丁而不是做 shim：
  定义一个全局 `process` 会把 `lbaselib`、`lauxlib` 和 `loadlib` 翻到它们的 NODE 路径
  （各自测 `typeof process === "undefined"` 来选），它们随后会去够 `process.stdout`。

## 来源

* 三张地图本身，用仓库自己的解析器读 —— 按 prime directive 是 ground truth，上面每个数字都出自
  它们。
* [HiveWE](https://github.com/stijnherfst/HiveWE) 的 `src/base/terrain.ixx`（w3e v12 corner 布局，
  确认一个从字节推出的读法）和 `src/base/map_info.ixx`（w3i v28/v31/v32/v33 字段名）。仅作交叉
  核对 —— 见 [`REFERENCES.md`](../REFERENCES.md) 关于不要盲目建基于它。
* mdx-m3-viewer 自己的 `parsers/w3x/*` 和 `viewer/handlers/w3x/map.js`，`buildVersion`/`reforged`
  的混淆和宽容读取的先例都住在那里。
* 安装自己的 `Scripts\common.j` 和 `Scripts\blizzard.j` —— 像每个别的资产那样在运行时读，绝不随包。
  是它们告诉我们 1.30.4 已声明 97 个 `Blz*` native 和整个 hashtable 族，也是一张 Lua 地图的 BJ
  调用所解析进的东西。
* [fengari](https://github.com/fengari-lua/fengari) —— JavaScript 里的 Lua 5.3，1.31 发布的版本。为
  浏览器打了两处 `process` 读取的补丁；别的没动。
