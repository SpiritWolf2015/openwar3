# 光照与阴影

[English](../lighting.md) | 简体中文

OpenWar3 里什么照亮一个场景，
以及什么在其中投下影子。
在添加任何阴影形状或光照形状的东西之前读本文
—— 最重要的一条事实在最上面。

## WC3 没有实时阴影

没有 shadow map、没有 shadow volume、
没有逐光源的深度 pass。
Warcraft III 里看起来像影子的一切
都是四种烘焙或贴花机制之一，
而造一套实时阴影引擎会让我们*远离*原版而非靠近它：

| 什么 | 从哪来 | 我们在哪实现 |
| --- | --- | --- |
| 单位阴影 | `Units\UnitUI.slk` 的 `unitShadow` —— 一张黑 RGB/alpha 的团块贴图，尺寸 `shadowW`×`shadowH`，由 `shadowX`/`shadowY` 偏移 | [`render/shadowOverlay.ts`](../../src/render/shadowOverlay.ts) |
| 建筑阴影 | 同一张表的 `buildingShadow`，每栋建筑一张烘焙的 1-bit 贴图，**首行朝北**，由文件定尺寸（Town Hall 是 13²），每 texel 32 世界单位，并向东北平移 (48, 32)，两者都是对 1.30.4 的拟合、没有任何文件陈述 | `mapViewer` 里第二个 `ShadowOverlay` pass |
| **静态地图阴影** | **`war3map.shd`** —— World Editor 为悬崖、doodad 与景物烘焙的掩码 | [`render/terrainShadowOverlay.ts`](../../src/render/terrainShadowOverlay.ts) |
| 昼夜明暗 | `Environment\DNC\*.mdx` —— 每个 tileset 一条带关键帧的方向光 | [`render/dayNight.ts`](../../src/render/dayNight.ts) + shader 补丁 |

三层阴影都是铺在地形自身角点网格上的地面贴花，
于是它们随坡道和斜坡变形、而非浮在其上。

**有多暗：**
`UI\MiscData.txt` [FogOfWar] 的
`ShadowImageColor` = 170,0,0,0，
乘进贴图的 alpha。
Shadow.blp 峰值 191，
于是裸土在一个 Peasant 下
从 145 走到约 72，
正是 1.30.4 所测。
早先这里的 0.32 让单位完全没有可见阴影。
团块坐在 `shadowX`/`shadowY` 放它的地方、
没有额外推挤。

一栋**建筑**不按那个数。
它的图是 1-bit 的，
于是 `ShadowImageColor` 会把 0.667 的黑
盖到整片台地上，
而真实客户端不这样：
在 Altar of Storms 以北那一列，
草从 (34,112,22) 到 (25,70,22)、
蓝不变。
`BUILDING_SHADOW` 是那个拟合，
alpha 0.44 盖在 (16,16,22) 上。
1.30.4 的读数是一个 tileset 上的一次测量，
两者为何不同未知。

在能测到的范围内，
重叠阴影在真实客户端上**叠加**：
一座 Farm 的阴影把已部分处在
Town Hall 阴影里的草乘以 ×0.76，
而旁边清亮的草乘以 ×0.80
（粗糙，从一帧读出）。
所以这里也把它们一层盖一层地混合、
而非取并集。

## `war3map.shd` —— 静态阴影层

这个文件**完全没有头**，
于是读它的唯一办法是
拿它的长度对照地图自己的地形网格。
在三张真实战役地图上实测：

| 地图 | 格 | `war3map.shd` | 字节/格 |
| --- | --- | --- | --- |
| NightElfX01 | 96×128 | 196 608 | 16 |
| NightElfX02 | 128×160 | 327 680 | 16 |
| OrcX01 | 192×192 | 589 824 | 16 |

所以它是**每地形 CELL 16 字节 —— 一个 4×4 子网格**
—— 行主序，
给出一张
(cells_x × 4) × (cells_y × 4) 的掩码。
三张图里每个字节都是**0 或 255**：
是 1-bit 掩码、不是渐变，
于是一处烘焙阴影读起来多暗
完全是我们的
`TerrainShadowOverlay.strength`（0.45）
而非文件所说的任何东西。
覆盖率占地图 13% 到 34%，
所以这是一张 WC3 地图观感里很大的一部分。

掩码存在与 `war3map.w3e` 同一张
左下角原点、行主序的网格上，
这正是覆盖层的 UV 是一个普通网格分数、
无需翻转的原因。
若你哪天看到烘焙阴影
坐在上方空无一物的开阔地上，
坏掉的就是这个假设。

未被遮蔽的格被从网格里丢掉
—— 多数都是 ——
并做一格膨胀，
好让双线性过滤在阴影边缘
仍有真实 texel 可混合。

### 不是阴影的硬黑方块

地面上硬边黑方块
（或不融合的绿块）**不是**这一层。
把它关掉（`terrainShadows.strength = 0`）
它们还在。
它们来自 viewer 的 **GROUND shader**、
在一张有十五种或更多地面贴图的地图上。
一次 pass 绑 15 个 sampler
（`u_tilesets[15]`），
但原生顶点 shader 声明了 `u_extended[14]`，
于是第 15 张贴图的
"这是不是一张 512×256 贴图" 标志
读过了数组末尾（ANGLE 把它钳到 [13]）。
那个槽里一张 512 宽的贴图
于是被当作 256 宽切、
其 UV 卷进透明的过渡挖空处、
而那些画成了不透明黑。
(2)SunhoofMesa_v1.4_ATR 的
Dalaran Grass 就这样盖了 1,339 个角点。
**第二**次 pass（贴图 15+ 与荒芜，
`u_baseTileset` 15）
有一个相关的毛病：
不管该格归哪个 pass，
它都从槽 0 起画每个格，
于是用未绑定 sampler 返回的东西
盖掉了第一次 pass 的地面。
两者都在 viewer 补丁里修好
（`ground.vert` 的 `extendedAt`、
`ground.frag` 的 `inPass`）。
每次 pass 现在只按覆盖度合成自己的槽，
而一个 base tile 在该 pass 里的格
与从前一样不透明。

## 悬崖与坡道：谁来给一块没有地面的格着色

一块悬崖或坡道格**没有地面**
—— viewer 在它位置画一个
`Cliffs\`/`CliffTrans\` 模型、
并把该格四个贴图槽留零。
那些格上出过三件事，
合起来就是"坡与地面相接处的缝"
和"悬崖上的锐利黑线"
（Lost Temple 一次展示全部三件）：

1. **两层画了一张穿过岩石的平面。**
   战争迷雾纱和 `war3map.shd` 层
   都是地面角点网格上的 mesh；
   在一块悬崖格上，
   那张网格是一张从低角斜向高角的平面。
   悬崖 shader **本就**按迷雾掩码给自己压暗，
   于是那张平面落在坡道或崖顶处
   就被压暗了两次
   —— 已探索迷雾里一段坡道
   以旁边草地的四分之一亮度画、
   是一个带坡道轮廓的硬边暗矩形
   —— 而它切过一道弯曲崖面处
   就涂出一块锯齿黑楔。
   现在两层都跳过那些格
   （`FogOverlay.skipCells`、
   `TerrainShadowOverlay.skipCells`，
   由 `MapViewerScene.syncGroundless`
   从 viewer 自己的 `cornerTextures` 驱动），
   而悬崖 shader 自己采样阴影掩码
   （`cliffs.frag` 的 `u_shdTexture`），
   正如它本就采样迷雾。
   两层也都不再被**抬起**：
   一条被抬起的边骑上屏幕，
   挂在它下面的四边形一没，
   就让悬崖上方每块台地格的最后三像素
   留在未迷雾状态。
   单靠 polygon offset 就赢
   （任何缩放下未探索迷雾里都没有斑点）。
2. **地面按悬崖层给自己打光。**
   `ground.vert` 从**最终**角点高度
   （地面 + 悬崖层 + 坡道的半层）
   取法线，
   于是悬崖或坡道旁每块格
   都被当作 27° 的山丘打光。
   在 Lordaeron 低垂的西南太阳下
   （地形光方向 −0.68, −0.41, 0.62）
   那大约是半亮度
   —— 沿每道悬崖边一条带、
   每个坡道一圈轮廓，
   夜里近乎全黑。
   HiveWE 和 Warsmash 都从**原始**地面高度打光、
   从最终高度定位；
   高度图现在带两者
   （red = 原始、alpha = 最终）。
3. **悬崖模型的法线是平滑过的。**
   网格与草相接处，
   它的顶点朝自己的坡或墙倾斜
   （坡道的平边框离垂直约 25°），
   于是缝的两侧被打光得不同。
   一个在格边缘、处于地面层级的悬崖顶点
   （x 或 y 在 128 网格上、z 在半层上）
   现在取该处地面自己的法线
   —— Warsmash 的想法，研究而非照搬。
   `nz > 0.6` 守卫来自
   对全部 253 个原生悬崖/坡道模型的普查：
   自然悬崖或坡道与地面相接的每个顶点
   都在 nz ≥ 0.6，
   而那些线上每个墙顶点在 0.3 以下，
   而 City 悬崖刻意拆分顶点
   （墙在 0、倒角在 0.45）
   并保留它们的折痕。
4. **悬崖 shader 把迷雾读偏了半格。**
   迷雾掩码是**每角点**一个 texel，
   而 LINEAR 过滤下一个角点
   住在它 texel 的中心 `(i + 0.5) / width`；
   世界 → UV 映射把它放在
   `i / (width - 1)`，
   在地图中央恰好对、
   到边缘（不可游玩边界所在）
   几乎偏出半格。
   纱精确携带每个角点的值，
   于是边界渐变上每块悬崖格
   都是另一亮度的硬方块
   （Human09 的开场）。
   `cornerTexParams` 是现在的映射，
   由悬崖、水和模型 shader 共用，
   而 `tools/tests/render-fog-uv-test.cjs`
   把它钉在纱的角点上。
5. **悬崖没够到地面。**
   坡道的入口把它的低角抬起半层去接坡道模型，
   而一道坡撞上悬崖时，悬崖自己的角留在下面：
   两道边界分开、虚空透出来，
   一道高达 111 单位的黑楔。
   在一个安装的 325 张地图上数过：
   57 张地图里 1193 条这样的边，
   其中 424 条在 Founders of the North，
   另有 3087 条在 203 张地图上沿地图的**外圈**
   —— 那些格不论层级都画地面，
   于是以直边去接悬崖的曲边。
   一个在角上、或在地面被画到的边上的悬崖或坡道顶点，
   现在取**地面**在那里的高度
   （`cliffs.vert`；高度图的绿与蓝说明是哪些边）。
   这把全部都合上了，而它挪动的每一块原本都有缝。
   未覆盖：少量悬崖到坡道的边（最多 47 单位）。

测这些时有一个坑：
`MapViewerScene.ensureFog`
在 `fog` 为 null 时重建纱，
于是从页面设 `mapScene().fog = null`
**并不**把迷雾关掉。

**悬崖**墙**几乎不回应太阳。**
在 1.30.4（Booty Bay）上逐墙采样，
模型法线给出 N·L 从 0 到 0.56 的墙
都读岩石贴图约 0.3，
而完整的 `ambient + 1.3·N·L`
把它们带到 1.0 和 0.17、
在一条格缝两侧交替：
一面山坡上亮褐与黑相间。
Terrain 光本身是对的
（一次 trace 读到方向
0.675, 0.406, −0.616、
diffuse 1.29、
ambient 0.168, 0.168, 0.195），
原生模型的法线也对。
所以 `cliffs.frag` 在 `n.z` 低处
把 N·L 换成 `0.16 + 0.07·N·L`，
并在 0.75 处融回真实 N·L，
好让与草相接的那道唇
像地面一样被打光。
那两个数字是一次**拟合**。
真实客户端为何如此未知：
`SetMaterial` 的值读不出来
（见下"未定"），
而悬崖的 material 大概就是答案。

**它们旁边那块地面穿哪块 tile** 是它自己的一条规则
（`cornerTexture`，viewer patch）：
悬崖旁的角取悬崖类型的 `groundTile`，
但地图标为 **RAMP** 的角保留那儿画着的 tile，
除非上面立着一个坡道**模型**（HiveWE `real_tile_texture`）。
上游没有坡道测试，于是一条上坡的路在坡脚断掉、到坡顶才重新开始
（Founders of the North）。由 `render-ramp-tile-test.cjs` 钉住。

### 洞口也是一块悬崖格

`war3map.doo` **第二个**列表里的 doodad
（`YCr1`……、`YCc3`：
一个洞穴入口、一座地牢的洞口）
被嵌进悬崖、取代它自己的 tile
（`ow3PlaceCliffDoodads`，viewer patch），
于是它们是用模型画出来的地形。
当作普通模型打光时，
其中一个取了**单位**的灯、且没有战争迷雾：
灰里立着一块亮方块
（Founders of the North）。
它的模型被标 `ow3Terrain`，
`sd.frag` 随后逐 fragment 给它
`cliffs.frag` 的墙面贴合、
地形的昼夜光和迷雾掩码。
`mapViewer.fogSpawnedInstances`
出于同一理由不去碰它们。

它的**边界**也是它自己的。洞穴是 **CITY** 块，边缘直上直下，
而地图可能把一个放进 **NATURAL** 悬崖里，那种块会提早转弯；
两种轮廓之间在口的唇边和脚下各有一个洞，
口的两侧都有（Founders of the North 的地牢出口，`YCc3`）。
现在一个边界顶点会吸附到它旁边悬崖块最近的顶点
（`ow3CliffSeams`），距离在 32 单位以内；
两种样式一致的地方，它本来就在那儿。
把这个洞合上是我们的决定：原版是否也露出同样的洞没有核对过。

## Glue 界面光照（议题 #105）

主菜单和战役背景是 3D 场景，
且**每个 glue 模型在自己的 MDX `LITE` 块里
带着自己的灯**：

| 模型 | 界面 | 灯 | 类型 | attenuation | intensity |
| --- | --- | --- | --- | --- | --- |
| `NightElf_Exp` | Sentinels | 4（`Omni01`–`Omni04`） | omni | 80 → 200 | 6 / 250 / 15 / 7 |
| `Alliance_Exp` | Alliance | 4 + `FDirect01` | omni + **1 方向光** | 80 → 200 | 400 / 1000 / 1000 / 800，方向光 0.1 |
| `Undead3D_Exp` | Scourge | 4（`Omni01`,`03`,`04`,`05`） | omni | 80 → 200 | 120 / 111 / 222 / 40 |
| `Orc_Exp` | Bonus | 4 | omni | 80 → 200 | 80 / 75 / 80 / 35 |
| `MainMenu3D_Exp` | 主菜单 | 5 | omni | 80 → 200 | 170 … 280 |

**`Type` 不总是 0**，
而 Alliance_Exp 是证明它的模型：
`FDirect01` 是 `Type 1`、
一盏 identity rotation、
`Intensity 0.1` 的**方向**光。
MDX 不给它可读的方向，
所以它被跳过而非被猜。

**`KLAV` 把一盏灯关掉。**
一次闪光是一盏带可见性轨的灯：
`Omni10`，Exodus of the Horde 上的闪电
（intensity 350），
以及 `Omni05boom`，
《混乱之治》菜单上的流星。
忽略它，
一道闪电会每帧点亮整个布景。
viewer 没有取一盏灯轨道的 getter，
而一盏灯的 `getVisibility` 读通用的
`KGAO` 并答 1，
于是 `updateLights` 按名字要 `KLAV`。

若一个 glue 场景看起来比真实客户端*更噪*，
那是**光照**而非贴图：
见下一节，
那正是主菜单上这件事的真相。

### 真实客户端实际做什么：一次 Direct3D trace

**资料片主菜单不再猜这里任何一样。**
Wine 记录游戏所做的每个 Direct3D 调用，
于是真实客户端的数字可以被读出来而非拟合。
这张表里一切都从 1.30.4 读出
（配方在下）、
1920×1080、Particles 在最高档：
《冰封王座》与《混乱之治》主菜单、
Sentinels 与 Prologue 战役界面，
以及一章在玩。

| 什么 | 真实客户端 | 我们凭眼拟合的 |
| --- | --- | --- |
| 流水线 | **固定功能**：帧里没有 shader，`SetFVF` + CPU 蒙皮动态缓冲 | 逐像素 |
| 光照 | 逐**顶点**、随后插值 | 逐像素 |
| 光颜色 | **所存的**颜色 × intensity（Omni：`90.35, 240, 184.47`，青） | BGR 互换，给出黄绿 |
| Attenuation | **1 / (1 + 0.0005·d²)**，range 10000（从内存读出的 `D3DLIGHT9`） | 线性 80→200 窗口 |
| 基础 ambient | 无：`D3DRS_AMBIENT` 从不被设，且每盏灯自己的 ambient 是 0 | 0.65 |
| 雾，战役界面 | 战役自己的 `BackgroundFog*` **精确**：Sentinels 0→1700 `0x664D4D`、Prologue 0→2000 `0x00334D` | 按模型替换、并分级 |
| 雾，主菜单（不在任何文件里） | Icecrown 0→7000 `0xB2B2CC`；《混乱之治》100→5500 `0x0B140B` | 拟合 |
| 加性层与粒子 | 雾**关**着画 | 淡到黑，或从不加雾 |
| 混合粒子 | 加雾，除非发射器被标 `Unfogged` | 从不加雾 |
| `Unfogged` 层 | 雾关 | 忽略 |
| 贴图过滤 | 双线性、**POINT** mip 过滤、LOD bias **-0.5** | 三线性、无 bias |
| Eye、target、near、far | 模型的镜头**精确**，无推轨、平移或环绕 | 按界面拟合 |
| 投影 | **垂直 FOV = 0.6 × MDX field**（60→36°、90→54°、70→42°），x-scale = y-scale · 3/4 | 按界面拟合 |
| 色彩分级 | 无 | 每界面一个 CSS filter |
| 粒子数 | 每个稳定发射器上 viewer 速率的 **0.45×**（809/1800 雪、61/135 雾片、27/60 云） | 1× |

那张表就是整个"噪"：
一层平坦的 0.65 洗色
让每个 texel 以全对比度显示，
而真实场景由几个彩色点按平方反比打光、
并坐在一条从眼睛就开始的雾里。
这也是 Icecrown 的水发青的原因：
那盏青色 omni 就悬在它上方。
没有任何贴图模糊参与，
而真实客户端的 bias 让它的表面
比普通三线性**更锐**。

路径是 `scene.ffp`
（`render/menuScene.ts` 的
`FixedFunctionLights`，
viewer 补丁里的 `sd.vert`）
和 `DistFog.honourFlags`。
**每个 glue 场景都在它上面，
且按模型调参表没了。**
只有 Sentinels 和 Prologue
（加两个主菜单）
能在不解锁任何东西的情况下到达，
于是其余背景由上述规则推出、
它们自己还没与真实客户端对照过。

一局 **MATCH** 是同一条流水线配别的输入，
且**还不在**这条路径上：
`0x112`/`0x152` FVF、无 shader，
于是单位逐顶点打光、
由**方向**光
（diffuse 1.29、
`D3DLIGHT9.Ambient` 0.17…0.29，
那里也没有 `D3DRS_AMBIENT`）、
配来自地图的线性雾。
我们的单位逐像素打光。

未定：

* **Material。** `SetMaterial` 传一个
  trace 不解引用的栈指针，
  用断点读它没成。
  Emissive 0 是一次拟合
  （Icecrown 上边缘相关性 0 处 0.74、
  0.3 处 0.61），
  在对照的另外三个界面上也成立，
  不是一次观察。
* **哪些灯。** Sentinels 的
  `Omni01` 和 `Omni04`
  （intensity 6 和 7、无轨道）
  从不被真实客户端设，
  找到的任何东西都解释不了它。
  我们留着它们；
  界面无论如何都对得上。
* **0.45 是否全局。**
  它在 Icecrown 的雪、雾片和云上成立，
  Prologue 的雨是 658 对 594，
  但 Prologue 第二大的 draw 是
  246 个粒子对我们的 33，
  而一局对局根本没对照过。
  它与 `SETTING_PARTICLES_HIGH`
  （docs/video-options.md）矛盾，
  于是它被应用到 glue 发射器、
  而非 `PARTICLE_SCALE`。
* **另一个窗口上的投影。**
  这一切都在 1920×1080 下读出。
* **飞溅。** 真实客户端一次画
  **更多**飞溅粒子
  （一次 draw 里 90 对我们的 48）
  且它们读起来暗得多，
  于是差距不在计数；
  我们的爆发仍能饱和到白。

**配方。**
`flatpak run --user --filesystem=home --env=WINEDEBUG=+d3d9 org.winehq.Wine "Warcraft III.exe" -launch -windowmode windowed`，
在私有 Xephyr 内、经 `gzip` 管；
`+d3d9,+d3d` 会加灯与矩阵**值**、
把日志放大 30×
（4½ 分钟 2 GB gzip，
到菜单仍只约一分钟），
所以要带着客户端走各界面时，
把流过滤到最新一帧而非存下来。
trace 下一个在玩的界面
仍响应到能点。
取最后两个 `d3d9_device_Present` 之间那帧。
Attenuation 不在任何 trace 行里：
从**同一个** `flatpak run` 内的 shell
用 `winedbg --file <script> 0x<pid>`
读 `SetLight` 行所指的 `D3DLIGHT9`
（每次 run 有自己的 wineserver）。
偏移 84 是 Attenuation0；
attach 会结束游戏，
于是一次 attach 里把一切读完。

### 一个 glue 场景的影子是画上去的，其中一个被画了 178 次

这些界面上没有可接的 shadow *pass*
—— 一个 glue 模型的影子在它的美术里。
从每个模型的 `TEXS` 块读出，
五个里四个根本没点名阴影贴图
（NightElf_Exp 88、Alliance_Exp 26、
Orc_Exp 23、MainMenu3D_Exp 49
—— 无一以 shadow 命名），
而第五个是值得知道的例外：

**`Undead3D_Exp` 把它 248 张贴图里的 216 张
作为烘焙阴影 FRAMES 附带**
—— `UI\Glues\SinglePlayer\Undead3D_Exp\shadowMap0000…0354.blp`
（178，偶数）
和 `Textures\shadowMapHair0000…0074.blp`
（38）。
它们是 Arthas 自己的自阴影，
按动画帧烘焙、
并作为翻页动画回放：
两个材质层（22 和 29）带一条
**`KMTF` texture-id 轨**，
在 `Birth` 和 `Stand` 里都有动画，
以 alpha 0.35 和 0.5 混合盖在模型上
—— 第二层是 `Unshaded` 且 `Unfogged`，
因为他的头发投到脸上的影子
不该被场景自己的灯或雾碰。

**这已经能用，
且能用是因为 mdx-m3-viewer
按实例按帧采样 KMTF**
（`modelinstance.js`，
`layer.variants['textureId'][sequence]`
→ `instance.layerTextures[i]`，
即批次所绑的东西）。
OpenWar3 不必为它加任何东西。
在运行的界面上验证过：
全部 248 张贴图中安装里都能解析、
且全部 248 张都加载，
而在一个冻住的帧上
把那两张缓存的层贴图强制换成别的，
会改变 Arthas 身上 68k 像素
—— 他的脸和头发变平、
铠甲上的造型消失。
若你哪天测这个，
注意第一次让它看起来是死的那个坑：
**渲染路径读的是缓存的
`instance.layerTextures`、
不是 `getTextureId`**，
于是在一个停住的场景上 monkeypatch
那个 getter 什么都证明不了
—— 直到一次 update 跑起来才有东西调它。

屏幕边缘的 sprite 层
（`scenePanel` / `sceneLeft`）
刻意不拿灯。
它们是经正交镜头画的平 UI chrome，
用海景的那些灯去照金属边框
不是这一切的用途。

**MDX 的 80→200 attenuation 窗口什么都没照亮。**
真实客户端的衰减是上表那个常数，
在迄今读过的每个模型上。

那些 uniform
（`u_ffp*`、`u_dnc*`、
`u_distFog*`、`u_boundary*`）
都由 `patches/mdx-m3-viewer@5.12.0.patch` 加入。
那里住着两个坑，
都花过真实时间：

**编辑完那个补丁后，
重启开发服务器并删掉 `node_modules/.vite`**
—— Vite 会预打包该依赖，
于是一个正在跑的服务器
会一直提供补丁前的副本、
你的 shader 改动看起来什么都不做。

**shader 源码是一个 JS 模板字面量。**
你在它里面加的注释里一个反引号
会结束字符串，
后面的一切落进 JS
—— 那里一个反斜杠就是 esbuild 语法错误、
以及一个启动后什么都不提供的开发服务器。
所以不要给 `UI\MiscData.txt`
或某个常量名加反引号，
不管代码库其余部分多爱那么写；
且把保留的每个反斜杠翻倍，
因为字面量会吃掉一个。
失败看起来是
`✘ [ERROR] Syntax error "\"`
指着一条**注释**，
在注意到这个文件究竟是什么之前
读起来像不可能（议题 #117）。

## 一张地图的距离雾

完全按地图所陈述铺：
1.30.4 在 Bandit Ridge 上的一次 D3D trace
读到 FOGTABLEMODE linear、
FOGSTART 2000、FOGEND 4000、
FOGCOLOR 0x808080，
与它的 w3i 和 `main()` 逐位一致。
这里曾有一个自家的
`MAP_FOG_STRENGTH` 0.65，
因为雾看起来太重。
它太重是出于另一个理由：
我们开在距离 2400（docs/camera.md）、
真实客户端在 1650，
这把 2000 之后的每块地面
都放到了真实客户端几乎没有的位置。
所以 `fogForZoom` 随**玩家**缩放
把斜坡按超过 1650 的部分缩放、
让每条屏幕行保持它在 1650 处的值。
Bandit Ridge 屏顶的草：
真实 (26,98,23)；
我们曾是 (48,108,46)。
一个脚本的镜头不被缩放，
因为它的雾是为那个镜头配的。

这一点只有 Bandit Ridge 与真实客户端对照过。
一张斜坡起点落在视野内的地图
（低起点，或像 Extreme Candy War 的暗时钟）
现在比 0.65 给它的雾更重，
而那还没对照过。

## 一栋已放置但尚未开工的建筑

`UI\MiscData.txt` [Placement]：
`PaidStructureColor` 96,128,128,255
和 `UnpaidStructureColor` 96,255,128,128，
ARGB。
模型戴整行
（半透、队伍色在 1.30.4 上透成暗红），
而它的地基贴花以满 alpha 戴那个颜色。
这个切分是从真实客户端读出的、
没有文件陈述。
价也在那儿于点击时付
（两座 Barracks 在任一座开工前
500 → 180 金币），
于是真实的队列只会显示 Paid。

## 水与岸线

从 `TerrainArt\Water.slk` 读出、
并在 Booty Bay 上对照 1.30.4 核对：

* **`cells`**（每行都是 2）
  是一帧水覆盖多少地形格。
  原生 viewer 每格重复一帧，
  那在整个海面上铺了一张一格网格。
* **`texRate`** 是每秒帧数，
  于是 `advanceWater(dt)` 按真实时间滚
  （真实客户端：45 帧、15 fps 的约 3 s 循环）。
  原生的每帧 `texRate / 60`
  在 144 Hz 屏上跑快 2.4×。
* **`lighting`** 为 0
  （地牢式的行 D、C、G）
  不取昼夜光。
* **泡沫不在地图里。**
  `shoreDir` + `shoreSFile`/`shoreOCFile`/
  `shoreICFile`
  点名引擎自己沿岸摆放的
  纯粒子模型，
  而 [`render/shoreline.ts`](../../src/render/shoreline.ts)
  按角点的水标志做同样的事：
  两个湿角取直模型、
  一个取内角、
  三个取外角，
  各以其格为中心。
  规则是**从模型读出**的
  （每个发射器都朝陆地游），
  因为没有文件陈述它。
  光有标志不算岸：干地下也被设，
  于是一个格还需要一个**在水面之下**的带标志角
  （`coastMask`；Last Refuge 的草上曾长出泡沫）。
  `shoreInFog` 0 只在视野内地面显示泡沫。
* **海只被加雾一次。**
  水面不写深度，
  且它按迷雾掩码给自己压暗
  （必须如此：一块悬崖或坡道格
  下面没有纱）。
  最后画的那层纱
  直接穿过水面通过深度测试、
  又把它压暗一次，
  于是地面上的每个水格被压暗两次、
  悬崖上的每个一次
  —— 两者交替处就是两种亮度的
  硬矩形，
  即一张地图边界沿线的深水
  （(2)MysticIsles 的南缘）。
  所以水面立在地面之上的那些格
  （`FogOverlay.waterCells`，
  水 shader 自己的
  `waterHeight + offset > height` 测试
  —— 单看 w3e 水**标志**在干地下也被设）
  由 `renderUnderWater`
  恰在**水 pass 之前**加纱，
  而最后那层纱跳过它们。
* **……透视的布景也一样。**
  一个混合的 prop（瀑布）把迷雾当作自己的染色戴着、
  也不写深度，于是在水面和悬崖上它被压暗一次、
  而在两者之间一块干燥的平格上被压暗两次：
  Founders of the North 的 `LWw0` 夜里就把这样一格
  戴成了一块暗方块。
  这样一具 prop 底下的干格（`FogOverlay.seeThrough`）
  在水下那层纱里入伙，
  条件是该 prop 也触及水或悬崖。
  只有带 **BLEND** 层的模型才算：
  一盏灯的辉光是加色的，
  它的火焰除最后那层纱外不被任何东西压暗。
  把 prop 本身画在纱**之后**是反了
  —— 那会把瀑布的网格放到它自己的泡沫之上。

## 战争迷雾：淡入与染色

两者都来自 30 fps 的 1.30.4、
在 Wine 下驱动真实客户端：

* **它会淡。**
  一个 Peasant 停下后图像还变一秒，
  而一次 `iseedeadpeople` 揭开的慢段
  是一条一秒长的直线。
  所以视野图仍按 10 Hz 采样，
  而 `FogOverlay.fade` 在一秒内
  把**被画的**从黑到清移向它
  （`FOG_FADE_PER_MS`），
  最多每 33 ms 重传一次、
  稳定后完全不传。
  Widget 按同样速率步进（`fadeWidgets`）。
  一个单位行走时最大单步：
  之前 0.16、之后 0.033。
  它读世界的 `dt`，
  于是一次暂停把迷雾按住。
  视线本身不受影响：
  玩法和单位隐藏门仍读硬的
  `vision.stateAt`。
* **remembered 地面是 `FoggedTerrain`**
  170,16,16,32、
  而非 0.5 的黑：
  亮着的陆地 (20,71,22)
  在其下是 (12,31,26)、
  蓝反而**上升**。
  `cliffs.frag` 融到同一个染色，
  否则每块悬崖和坡道格
  在蓝灰地面旁是纯暗绿、
  且每格有一条硬线。
  水只乘同一个 1/3，
  正是真实客户端所测。
  一栋 remembered 的建筑或树
  是 `FoggedObject` 64,64,96、
  不是平坦的一半。
* **一栋建筑是按它整个身体被记住的**
  （`VisionMap.hasSeenAny`，半径就是 `noteSeenBuildings`
  看见它时所用的那个）。
  只问中间那一格时，
  一座悬崖上的塔、英雄只见过它的边，
  会在他站在那儿时被画出来、他一退回去就消失。
