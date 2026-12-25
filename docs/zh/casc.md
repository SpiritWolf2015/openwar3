# CASC —— 1.30.4 安装是怎么读的（议题 #102）

[English](../casc.md) | 简体中文

OpenWar3 瞄准 **Warcraft III: The Frozen Throne 1.30.4**。
那个版本的 UI 是为宽屏做的
（控制台侧板与顶栏能正确拉伸），
这正是选它作目标的原因
—— 但它也弃用 MPQ 改用了 **CASC**，
暴雪的 NGDP 内容存储，
于是整个资产层不得不学会第二种存储。
MPQ 路径保留着、仍原样挂载一个 MPQ 时代的老目录；
一个被选中的文件夹属于哪种，
由 exe 旁边的 `.build.info` 决定，
从不询问玩家。

动 `src/vfs/casc.ts`、`src/vfs/blte.ts`、
`src/vfs/mapArchive.ts`、
安装选择器或 `tools/extract-data.mjs` 之前，先读本文。

---

## 没有任何东西按名字寻址

一个 MPQ 是从路径到若干字节的哈希表：一次查找。
CASC 是内容寻址的，
路径与它的字节之间隔着四层间接。
在读到第一个文件之前，四层全都要走完。

```
.build.info            exe 旁边一张用 '|' 分隔的表。它的 Build Key 点名……
Data/config/xx/yy/…    ……一份 `key = value` 的 build config，按内容键（CKey）
                       点名 `root` 与 `encoding` 文件。
encoding               CKey（文件内容哈希成什么）→ EKey（其被存储的、
                       BLTE 编码形态哈希成什么）。
Data/data/*.idx        EKey（前 9 字节）→（数据文件、偏移、长度）。
Data/data/data.NNN     字节：一个 30 字节的记录头，随后是 BLTE 载荷。
```

内容寻址正是中间那一步的全部意义：
一个 1.30.4 安装带十一种 locale，
而两个字节相同的文件是**一个**存储文件，
于是它远便宜于一种 locale 的十一份。

坑，每一个产出的都不是错误、而是看似合理的垃圾：

- **字节序是混的。** BLTE 全程大端；
  `.idx` 条目和数据文件头是小端。
  一条 `.idx` 条目里的 40 位 span offset 是大端，
  而四字节之后的 size 字段是小端。
- **`.idx` 条目块从文件开头起按 16 对齐**，
  不是仅填充到头部自身的长度。
  `8 + headerSize` 落在 24，条目从 32 开始。
  弄错这个每次查找都落空，
  读起来是"这个安装是空的"。
- **十六个桶各有版本。** `0000000009.idx` 和
  `000000000a.idx` 是同一个桶；只有较高的那个有效。
  挂上一个陈旧的会把 key 解析到后来的补丁
  已复用的偏移 —— 是损坏数据，不是缺文件。
- **span offset 打包了两个字段。**
  高位是 `data.NNN` 编号，
  低 `segmentBits`（30）位是其中的偏移。

`tools/tests/casc-test.cjs`（`pnpm casc:test`）
拿真实存储核对以上全部，
其中包括一遍解码 root 提供的**每一个**条目
—— 唯一能抓到陈旧桶、截断的数据文件
或加密 BLTE 块的检查。

## BLTE

每个存储文件都包在 BLTE 里：
一个点名 N 个块的头，然后是各块，
每块以一个字节的模式开头
—— `N` 原始、`Z` zlib、
`F` 嵌套 frame、`E` Salsa20 加密。

`E` 是暴雪在补丁上线前发内容的方式；
一个已发行的 1.30.4 一个都没有
（解码全部 13,976 个预载条目核对过）。
`src/vfs/blte.ts` 遇到一个会抛、
而不是返回零，
于是一个真带着它的未来构建会说明白。

Inflate 用的是 **pako，不是 `DecompressionStream`**：
VFS 契约有一个同步的 `rawBytes()`
（`src/vfs/types.ts`），
而 web streams API 没有同步形态。

## root 是文本文件，且它保留了 MPQ 的名字

Warcraft III 的 root 不是 WoW 那种二进制表。
它是每文件一行：

```
War3.mpq:Units/UnitData.slk|bd17648d524aaab3d54f4d3affe58613|
enUS-War3Local.mpq:UI/CampaignStrings_exp.txt|ebbf1847b41e65a03f38b06422eefbe5|enUS
```

1.30 弃用格式后，在**名字**里保留了 MPQ 的**分层**。
三个归档按优先级从低到高挂载
—— 与 `src/vfs/profiles.ts` 描述 MPQ 时代的同一形状：

| CASC 归档 | MPQ 时代对应 | 装着 |
|--------------------------|--------------------|-------|
| `Deprecated.mpq` | —— | 老自定义地图仍引用的美术 |
| `War3.mpq` | War3 + War3x | 一切共享的东西 |
| `<locale>-War3Local.mpq` | War3xLocal | 本地化文本、语音、战役地图 |

在零售构建上核对过：三份集合**除两个文件外不相交**，
于是顺序几乎不咬人
—— 但它是路径所暗示的顺序，
所以我们就按这个顺序挂。

locale 靠数哪个 `<locale>-War3Local.mpq` 的文件
确实在本地索引里来选
（一个安装恰好下载一种），
以 `.build.info` 的 `Tags` 列作平局裁决。
一个 tag 是关于*请求了*什么的主张；
索引才是*实际有*什么。

root 里还有两样东西被刻意忽略：
安装器自己的文件（exe、`.app` bundle
—— 它们不带 `<archive>:` 前缀），
以及数据表的 `Custom_V0/`、`Custom_V1/`
和 `Melee_V0/` 副本，
它们是 1.29 的游戏数据集变体。
不带前缀的路径才是引擎所要的。

## 一个 tileset 是一个归档、不是一个后缀（议题 #152）

Warcraft III **按 tileset** 附带一套悬崖面、
水帧和建筑 ubersplat，
而每一套都归档在*同一个*逻辑路径下：
Sunken Ruins 的悬崖和 Lordaeron Summer 的悬崖
都是 `ReplaceableTextures\Cliff\Cliff0.blp`，
而 `TerrainArt\CliffTypes.slk`
只有一个 `texDir`/`texFile` 可用来点名它们。
区分它们的是归档
—— war3.mpq 为每个 tileset 字母带一个嵌套 MoPaQ，
引擎把已加载地图所点名的那个挂在一切之上。
这正是 tileset 是**地图级**属性的*原因*。

root 也保留了它，比上面三个归档更深一层：

```
War3.mpq:Z.mpq:ReplaceableTextures\Cliff\Cliff0.blp|…|
```

于是在挂载里一个 tileset 自己的副本
可在 `Z.mpq:<path>` 到达，
而带前缀的路径是默认。
`src/vfs/tileset.ts` 就是整条规则；
`tools/tests/casc-test.cjs` 钉住全部十八个。

关于它有四件事容易搞错：

- **`L` 没有自己的悬崖也没有自己的水**
  —— 因为*不带前缀的默认就是 Lordaeron Summer 的*。
  这恰好解释了为什么它这么久没被发现：
  Echo Isles 是 `L`，
  于是那张标准测试地图正是唯一看起来对的地图。
- **它不只管悬崖。** 一个 tileset 归档装着
  两张悬崖贴图、45 帧水、
  一座城镇中心盖印的九个 ubersplat，
  以及游戏重新着色的两三张野怪皮肤
  （熊、战鹰、豪猪）。
  它是一层覆盖，不是一条带清单的悬崖规则。
- **`Deprecated.mpq` 里的 `<letter>_Cliff0.blp` 命名
  是另一份更老的副本。**
  它覆盖十二个 tileset、
  每次都与活的美术相差几 KB，
  且对《冰封王座》新增的每个 tileset
  （I、J、K、O、Z）都缺席
  —— 于是经它解析会恰好让资料片自己的地图
  渲染成 Lordaeron 的泥土。
  它留作最后一档，给老到只有它的安装。
- **并非每项资产都经 viewer 到达这层覆盖。**
  `src/render/mapViewer.ts` 里的路径求解器
  覆盖地图处理器加载的一切，
  因为 viewer 随那些加载把 tileset 字母传下去
  —— 但 ubersplat/阴影/天气加载器直接读挂载，
  得把 tileset 本身交给它。

## 什么留在内存里，什么不留

`rawBytes()` 是同步的，
而引擎有一半经它读取
—— SLK 表、字体、光标、
战斗中解析 `.mdx` 的 `resolveModelSounds`。
一个 `Blob` 只能异步读，
于是字节必须在第一个调用方来问之前就驻留。

所以挂载做一次顺序扫描，
把每个非流式条目**压缩着**拉进内存、
按需解码。对一个 1.30.4 安装：

| | 压缩后 |
|---|---|
| 预载（slk、txt、fdf、j、blp、mdx、ttf，…） | **291 MB** |
| 按需流式（wav、mp3、avi） | 1281 MB |

这*少于*四个 MPQ 本就花掉的约 1 GB，
因为音视频 —— 按体积算 5 个文件里的 4 个
—— 留在磁盘上。
它们每一个都走**异步**的 `read()`
（`audio/sounds.ts` 解码进 `AudioBuffer`），
所以没有任何同步的东西会来要它们。
`rawBytes()` 对一个流式路径刻意返回 null，
而 `casc:test` 断言的正是这个切分。

解码后的字节是一个有界 FIFO 缓存（约 96 MB），
不是存储：一个完全解码的安装约 585 MB，
比它所来源的压缩形态还大。

## 战役地图不再是一个文件了

这是这次迁移中唯一没能原样活下来的东西。
`Maps\FrozenThrone\Campaign\OrcX01.w3x`
在 CASC 里不是一个 blob
—— 安装器把它和其余一切一起摊平进了存储，
于是它是约 22 条形如
`…OrcX01.w3x:war3map.j` 的 root 条目。

战役界面下游的一切都要一张地图的原始字节：
地形、w3i、触发器、小地图，
以及 mdx-m3-viewer 自己的 `loadMap`。
所以 `src/vfs/mapArchive.ts` 把归档重新拼回去
—— `readMapBytes(vfs, path)`
在有存储着的 `.w3x` 时返回它，
没有时返回被摊开条目的**重新打包**。
真实 1.30 客户端做的是同一件事
（它的 TVFS 把那些条目作为一个已挂载归档
呈现给引擎），
而且它保留引擎一直拥有的那一条地图路径，
而不是长出第二条只有战役走、
也只有战役能弄坏的路径。

重新打包里有一个坑：
一个新的 `MpqArchive` 的哈希表**只有四**个条目、
且从不增长。超过它再 `set()` 会返回 false，
文件被静默丢掉，
显示出来是"这一章没有地形"而非一个错误。
表的大小是预先定好的。

## 工具

| 命令 | 做什么 |
|---|---|
| `pnpm casc:test` | 挂载本地存储并端到端核对；MPQ 安装上跳过 |
| `pnpm data:extract` | 从**任一**存储重建 `ExtractedData/` |
| `pnpm data:verify` | 拿解出的数据复检 `src/data/gameplayConstants.ts` |

它们每一个都驱动**引擎自己的**读取器
—— 由 `tools/tsconfig.casc.json` 编译成 CommonJS
并跑在 `fs` 上的 `src/vfs/casc.ts`
（`tools/install.cjs`）。
给工具写第二个解析器，
只会多出一个以自己方式出错的解析器。

`by-archive/` 不为 CASC 安装写出：
共享字节就是一个存储文件，
于是合并视图*就是*按归档的视图。

## 除存储外 1.30.4 还改了什么

- **六个常量变成了 native。** 1.29 抬高了玩家上限
  （1.30.4 的 `common.j` 声明 24 种玩家颜色），
  于是 `bj_MAX_PLAYERS`、`bj_MAX_PLAYER_SLOTS`、
  `bj_PLAYER_NEUTRAL_VICTIM`、
  `bj_PLAYER_NEUTRAL_EXTRA`、
  `PLAYER_NEUTRAL_AGGRESSIVE` 和
  `PLAYER_NEUTRAL_PASSIVE` 现在是
  `GetBJMaxPlayers()` 式的调用而非字面量。
  由我们从 `src/data/enums.ts` 的 `PlayerSlot`
  （`src/jass/natives/config.ts`）来应答。
  不实现时每个返回一个带类型的零，
  而那些零没有一个无害：
  `PLAYER_NEUTRAL_PASSIVE = 0`
  会把每个金矿和商店交给第一个玩家，
  `bj_PLAYER_NEUTRAL_VICTIM = 0`
  会让 `InitBlizzard` 的第一个动作
  把玩家 0 从自己队友里解除结盟。
- **游戏性常量没动。** `gameplayConstants.ts`
  里全部 148 个仍然吻合。
- **有些模型被重新导出。**
  `Footman.mdx` 丢了 `Attack Slam`、
  添了 `Stand Defend` / `Walk Defend` /
  `Attack Defend`。
  任何断言某个具体动画的东西
  都得对照 1.30.4 的美术核对，
  而不是凭更早补丁的记忆。

## 1.31.1 —— 当作 1.30.4 来玩

一个 1.31.1 安装（在 **1.31.1.12164** 上实测）
被接受，而它与我们所玩的游戏之间隔着两件事：

**布局。** 1.31.0 弃用归档名、
换成一棵 `War3.w3mod` 子 mod 树。
对照两个 root 实测，那是一次纯粹的**重命名**，
在读 root 处完成
（`src/vfs/casc.ts` 的 `legacyRootName`）：

| 1.31.1 | 1.30.4 |
|---|---|
| `War3.w3mod:<p>` | `War3.mpq:<p>` |
| `War3.w3mod:_Locales/enUS.w3mod:<p>` | `enUS-War3Local.mpq:<p>` |
| `War3.w3mod:_Deprecated.w3mod:<p>` | `Deprecated.mpq:<p>` |
| `War3.w3mod:[_Locales/…:]_Balance/Melee_V0.w3mod:<p>` | `War3.mpq:Melee_V0/<p>`（及该 locale 的） |
| `War3.w3mod:_Tilesets/Z.w3mod:<p>` | `War3.mpq:Z.mpq:<p>` |
| `_Low` / `_Med` / `_Teen.w3mod` | `War3_low.mpq` / `War3_med.mpq` / `T.mpq` |
| `War3.w3mod:Campaign/[FrozenThrone/]X.w3x` | `War3.mpq:Maps/[FrozenThrone/]Campaign/X.w3x` |
| `War3.w3mod:Maps/…` | 安装的 `Maps\` 文件夹（`storeMaps`） |

两条地图行是唯一不是重命名的：
1.31 把地图保留为 **一个** blob、
而 1.30.4 把它摊开了，
这已由 `readMapBytes` 处理；
且它把对战地图留在存储**里面**、
而 1.30.4 的安装器把它们拷了出去
—— 于是存储替一个安装可能没有的
`Maps\` 文件夹作答。
地图 blob 是流式的、从不预载。

**游戏数据。**
`src/patches/normalize/1.31.1.json` 陈述
1.31.0 和 1.31.1 在全部四个数据集的
每张对象表里改过的每个单元格的 1.30.4 值
（105 张表、6553 个单元格
—— 多数是图标路径，
1.31 在同样的 `.blp` 文件上把拼写改成了 `.tga`），
而 `src/vfs/normalize.ts` 把它铺在补丁**之下**，
于是补丁链精确落在 1.30.4 的表上，
与在一个 1.30.4 安装上一样。
它由提取工具生成并核对：

    node tools/patch-extract.mjs --install <1.31.1 folder> --normalize

应用到 1.31.1 的表上，
它相对 1.30.4 只留下**一个**单元格差异：
`Custom_V0\Units\UpgradeEffectMetaData.slk`
里重复的 `sppb` 行，
一个没有任何东西读的 World Editor 元数据。

刻意**不**回滚的：**措辞**
（`*Strings.txt` 文件
—— 1.31 改写了 tooltip，
那不是游戏数据、是暴雪的文字；
补丁链按 1.30.4 措辞写的 tooltip `replace`
因此在这个存储上记 "has no … to replace"
且什么都不改）、
**美术**（1.31 重新编码了约 3 000 张贴图；
它们画出来一样）
和**脚本**（1.31 的
`common.j`/`Blizzard.j` 是超集
—— `Blz*` 对象字段 native 及其 BJ、
三个镜头字段 ——
而一个未知 native 会被跳过）。
把其中任何一个发回去都意味着
交付暴雪的字节。
