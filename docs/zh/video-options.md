# Video Options —— 面板每行实际做什么

[English](../video-options.md) | 简体中文

动 `src/render/videoQuality.ts`、
Video 面板、
或任何想在弱机器上更便宜的东西之前读本文。
界面本身是游戏自己的
`UI\FrameDef\Glue\OptionsMenu.fdf`、
由 `src/ui/fdfOptions.ts` 挂载；
设置像每个别的选项一样
由 `src/data/options.ts` 存、
由 [`src/render/videoQuality.ts`](../../src/render/videoQuality.ts) 应用。

面板在它们中任何一个做任何事之前
就存在很久了：
每行被绑定、被记住、被持久化，
而 `applied: false` 这么说过。
本文关于如今有后端的那一半，
以及同样重要地、
没有的那一半和为什么。

## 面板不是我们来设计的

附带的 1.30.4 文件里三样东西
决定这个特性的形状。

**标签是逐行的。**
每个下拉框点名自己的 MenuItems
—— `LOW_MODELS` / `MEDIUM_MODELS` /
`HIGH_MODELS`，
随后 `LOW_ANIM…`、
`LOW_TEXTURES…`、
`LOW_PARTICLES…`、
`LOW_LIGHTS…`
—— 而 GlobalStrings.fdf
给全部十五个同样的三个词。
GlobalStrings 里**根本没有**
通用 `LOW`/`MEDIUM`/`HIGH` 键，
这正是一份共享标签表
让每个 video 下拉框
显示自己大写原始 key 的原因。

**"Shadows" 是
`COLON_SHADOWS` = "Unit Shadows:"。**
它是属于 MODELS 的影子。
烘焙的 `war3map.shd` 层
不是其中一种
—— 它是地面怎么看起来的一部分
（docs/lighting.md）
—— 且在每个设置上都开着。

**没有 Spell Detail 行。**
整个
`SpellFilterBackdrop` /
`SpellFilterMenu` 块
在附带的 FDF 里被注释掉，
于是游戏没有这样的控件。
`OPTION_DEFS` 里
曾为它坐着的选项
绑到一个从未存在过的 frame。
（**游戏内**面板确实带一个
`SpellFilterValue`
—— 见下
—— 但作为 READOUT、不是控件。）
一个**更老**安装的文件
仍有它活着
—— 1.21a 的和 1.27b 的有、
1.28.5 的没有
—— 锚在 "Occlusion:" 下、
即我们自己的复选框行所坐之处，
于是 `OPTIONS_MENU_OVERRIDE`
移除
`SpellFilterLabel` /
`SpellFilterBackdrop`
（在 1.30.4 上是 no-op）、
而非让它画在那一行下面。

## 每行在这里做什么

| 行 | 后端 |
|---|---|
| **Gamma** | 一个盖在整页（`html`）上的 SVG `feComponentTransfer type="gamma"`。仅偏离中点时安装；**默认**是 46。 |
| **Renderer** | 我们的。桌面应用以哪些 Chromium 启动开关启动 —— 见下 "Renderer"。 |
| **Resolution** | 世界被画进的缓冲的尺寸。 |
| **Model Detail** | 我们自己的细节级别，每个模型加载时简化出来：High 画被创作的 mesh、Medium 用焦点以远 level 1、Low 处处 level 1、焦点以远 level 2 —— 见下。 |
| **Animation Quality** | 以 240 / 60 / 30 Hz 采样共享姿态（每档都走共享姿态路径 —— 见下），并 stride 地图 widget 的 stand 扫描（1 / 2 / 4 帧）。**Low** 还以 15 Hz 刷新远离镜头焦点的单位（距离 LOD，下）。 |
| **Texture Quality** | 每张 BLP 上传时从顶上丢 0 / 1 / 2 级 mip。 |
| **Particles** | 在 viewer 的 `SETTING_PARTICLES_HIGH` 之上缩放发射 ×1 / ×0.5 / ×0.25。 |
| **Lights** | 把 glue 场景上传的 omni 灯封顶在 8 / 4 / 0。 |
| **Unit Shadows** | 跳过单位和建筑影子 pass（及喂它们的批次重建）。 |
| **Occlusion** | 把一棵挡在镜头与一个可见单位之间的树或道具淡到 `UI\MiscData.txt` [Occlusion] 的半 alpha、历时 300 ms —— 见下。默认开。 |
| **Vertical Sync** | 我们的。桌面应用里一个 Chromium 启动开关 —— 见最后一节。 |
| **Antialiasing** | 我们的。对局世界 context 上的多重采样、默认开 —— 见下。 |

## 游戏内的孪生，与它五行只读

F10 → Options → Video 是同一套设置
架在第二个更小的面板上
—— 游戏自己的
`UI\FrameDef\UI\EscMenuOptionsPanel.fdf`、
由 [`src/ui/escOptions.ts`](../../src/ui/escOptions.ts)
作为 Esc 菜单栈的另四张脸挂载。
两个界面后面是一个模型和一个 store：
那里每行都是一个 `OPTION_DEFS` 行、
经同一张表绑定
（`escFrame` 点名两个文件
拼法不同的少数 frame
—— 游戏内下拉框是
`EscOptionsParticlesMenu` 及其同伴）。

游戏内面板所提供的是刻意**更小**的，
而形状是游戏的、不是我们的。
只有 Gamma 滑块
和四个下拉框
（Particles、Lights、
Unit Shadows、Occlusion）是控件；
**Resolution、Model Detail、
Animation Quality、
Texture Quality 和 Spell Detail
是只读值**
—— `ResolutionValue`、
`ModelDetailValue` 等等
在文件里是 `TEXT` frame、
附近哪儿都没有下拉框。
2003 年那是因为
改其中任何一个
意味着对局中途重置 D3D 设备。
我们把活值打印进其中每一个、
把下拉框留在 glue 界面，
因为文件说了这个面板
得以成为哪些行。

## Resolution 是唯一改变画多少像素的

面板上别的每档
都从 CPU 或顶点路径拿走工作。
这一档除以**填充**：
地面、水、迷雾纱、
天气、
和世界上每次半透明 pass。
1280×720 比 1080p 少 2.25× 像素、
800×450 少 5.8×。
在一台 GPU 是瓶颈的机器上
它是这个界面上最大的单项。

它一点取景都不花，
这正是为什么它能是一个普通数、
而非一个折中。
缓冲由 CSS 缩放到舞台，
于是镜头在 800×450
与在 1440p 看到
完全相同的世界
—— 而 HUD 是 DOM、
不在这个缓冲里、
且每档都保持锐利。
`ui/stage.ts` 里的
`GAME_WIDTH`/`GAME_HEIGHT`
仍是 **LOGICAL** frame；
这只是画进它多少像素。

**每档在 16:9 被命名，
而它定的是 HEIGHT。**
这是 WC3 在运行时构建、
而非写进 FDF 的唯一一份清单
—— `ResolutionMenu` 下的
`MENU` frame 在文件里是空的，
因为游戏枚举硬件提供的显示模式。
浏览器没有显示模式，
于是类比是缓冲尺寸的梯子。
舞台从 4:3 起取窗口的宽高比
（`ui/stage.ts`，议题 #151）。
真实客户端止于 16:9；
我们不（PR #326、
开发者的决定、无选项）：
一个 21:9 或 32:9 窗口
被边到边填满、
两侧看见更多地图、
而控制台侧板被重新排得更外
去够到它的边
（`ui/consoleUi.ts`）。
缓冲得取同样的宽高比、
否则世界被画得拉伸。
于是 `renderSize`
保留该档的高度、
取舞台的宽：
"1920 x 1080"
在 16:9 屏上是 1920×1080、
16:10 上是 1728×1080、
4:3 上是 1440×1080
（在 5:4 上也是，
其舞台被保持在 4:3 并加黑边）。
焦距是竖直的，
于是高度是决定世界多锐的那一维。
测试两者都断言：
每档恰在 16:9 被命名、
以及每种窗口形状画什么。

glue 界面把同一设置
作为一个**因子**而非一对数：
那张 canvas 是整个窗口、
取窗口任何形状、
而非一个游戏 frame，
于是带过来的是与 1080p 的比。
默认档是 1、
在任何地方什么都不改。

**它值多少被双向实测，
因为答案完全关于帧缺什么。**
在一个 **FILL-bound** 的帧上
—— 镜头在空地、
对局暂停、
屏上 13 个实例，
于是剩的是地形、水、
纱和天气：

| | ms/帧 | |
|---|---|---|
| 1920×1080 | 6.79 | |
| 1280×720 | 4.57 | −33 % |
| 800×450 | 3.14 | −54 % |

在一个 **CPU-bound** 的帧上
—— 同一张地图、
一支 180 的军队站在上面、
263 个实例
—— 同样三档给出
21.5、19.9 和 19.0 ms。
几乎什么都没有。
两个数都真，
而这一对是要点：
这个设置除像素外什么都不除，
于是对一台 GPU 是瓶颈的机器
值半帧、
对一台 CPU 是瓶颈的
几乎什么都不值。

**这些数里只有一个是游戏的**，
且值得知道是哪个。
mdx-m3-viewer 的
`geometryemitterfuncs.js`
在自己源码里记了那个观察
—— *"The game scales the emission rate
of particle emitters depending on
the particles setting.
High seems to double the emission"*
—— 并附带
`SETTING_PARTICLES_HIGH = 2`，
每个发射器对象把被创作的速率乘它。
于是**写进 MDX 的速率
是 Warcraft III 的 Medium**、
而 High 是它两倍。
（真实客户端主菜单
在其最高档保持那个速率给的 0.45×、
trace 过，
所以这可能干脆是错的：
见 lighting.md。
迄今只有那个场景被挪过。）
我们把那个 2 留在原地并缩放它，
这让我们的 High
恰是 OpenWar3 一直画的、
而 Medium 是游戏自己的中间档。
文件里别的每档都是**我们的**
且在其定义处说明。
安装里没东西描述
一个质量设置做什么
—— 这些曾是引擎设置、
不是数据
—— 于是没有什么可对照核对它们。

**档是一个 CEILING、
永不比屏所示更多行**（`renderSize`）。
一个高于舞台自身 DEVICE 像素高度的缓冲
被完整画出、
又被 CSS 缩小丢掉，
于是高度被保持在
`stageSize().h × devicePixelRatio`。
发现它的例子：
一台 1366×768、
Intel HD Graphics 520 的笔记本
画默认的 1920×1080 世界
（其面板像素的 2.0×、
多重采样）
再把它缩掉。
一块 HiDPI 屏什么都不丢
—— 它的舞台本就是那么多 device 像素
—— 而一个无头测试、
没有窗口、
被告知舞台与任一档一样高。

## Antialiasing

"Vertical Sync" 行上最后一个框、
且是我们的：
1.30.4 的面板没有这样一行，
因为它的抗锯齿
是图形驱动强制的随便什么。
**默认开**，
因为那正是 OpenWar3
一直不说的画法
—— mdx-m3-viewer 仅以
`{ alpha: false }` 要它的 context，
而 WebGL 的 `antialias` 默认是 TRUE，
于是每局在每台机器上
都是 4× 多重采样。

它是一个 context **ATTRIBUTE**、
在 context 被造时定死，
于是 `loadMap`
在 viewer 要一个之前、
以 `antialiasing()` 自己造世界的 context
（一张 canvas 交回它已有的 context、
忽略第二次调用的属性）。
每局拿到一张新 canvas
（main.ts `freshMapCanvas`），
这正是为什么一次改动
落在**下一局**、
且无需重启；
菜单自己的 3D 背景不在其下。
最低设置预设清掉它
（`LOWEST_VIDEO`）：
在集显上
多重采样缓冲
是帧的很大一份、
其 resolve 和带宽
出自 CPU 读的同一份系统 RAM。

面板没有高度留一行，
于是它取 "Vertical Sync" 行上第三个位置、
在 "4:3 Menus" 之后、
由头两个之间站着的那个间隙（0.035）、
锚在 4:3 **LABEL** 上：
面板在 4:3 比在 16:9 窄、
而行不窄，
且一个固定第三列
在 4:3 屏上
把它的标签撞进右轨。

## 弱显卡提示

`src/ui/weakGpu.ts`。
一台其 WebGL renderer 串
点名集显或软件图形
（Intel HD / UHD 和 pre-Xe Iris、
Mali / Adreno / PowerVR、
SwiftShader / llvmpipe /
Basic Render）的机器
被问**一次**、在菜单自己的
盖在主菜单上的消息框里，
是否把每个 video 选项
设到最低并以 1280 × 720 画。
被问、从不应用：
画面是玩家的。
Yes 写 `withLowestVideo`
（src/data/options.ts）
—— 下面的预设
—— 并**降低**分辨率
（从不抬高玩家已挑的一个）。

**一次、不是每次启动。**
任一回答、
含 Escape、
都被对芯片的**名字**记住
（`weakGpuName`
→ `openwar3.weakGpuAsked`）、
从不对原始 renderer 串：
在 Windows 上 Chromium 的串
可带设备 id 和驱动版本，
于是每次驱动更新
都会再问一遍。
一台没有可用存储的机器
根本不被问
（一个它记不住的问题
会每次启动被问），
且一个已在预设的玩家
也不被问。
消息是两句，
因为 `DialogWar3.fdf` 的框
高 0.2、
而第三句跑到 Yes/No 对下面。
`?dev&weakgpu=<renderer string>`
在开发服务器上顶替真实 GPU。

## Low Performance Mode —— 已移除
—— 与最低设置预设（议题 #161）

Resolution 下**曾有**一个
"Low Performance Mode" 复选框：
一个开关、
在 apply 时**强制**
每个昂贵行到最便宜、
加上下面的共享动画
（它没有自己的行）。
一旦共享动画挪到
**Animation Quality: Low**
且 Antialiasing 成了自己的框，
这个模式所做的一切
都是普通行，
而一个把七行灰掉
去显示它们本可干脆**持有**的值的开关
是多了一个控件。
于是它走了，
而取代它的是一个**预设**
—— src/data/options.ts 里的
`LOWEST_VIDEO` / `withLowestVideo`
—— 由三道门作为普通值写进 store：
弱显卡提示的 Yes、
`?lowperf` 启动标志
（议题 #161 要一个），
以及一个来自那个框存在时的 store
（`loadOptions` 把一个存着的
`lowPerf: true` **一次**迁移进它当时画的那些行、
分辨率不动、
并丢掉那个 key）。

### 共享姿态缓存 —— 每个 Animation Quality 档

videoQuality.ts 里的
`SHARED_POSES` 和 `POSE_BUCKET_MS`。
它起初是 Low Performance Mode 独有的，
随后活在 Animation Quality: Low 上、
而 High 和 Medium 为"exact"动画
保留旧的逐实例 node walk。
**它现在是每档的路径，
而各档只在姿态被采样得多频繁上不同**：
High 在 1/240 s
（比任何显示器画的都细）、
Medium 1/60、
Low 1/30。

挪动它的是一次把推理翻过来的实测
（2026-11-23、
Bleach vs One Piece 上一次 300 单位混战、
屏上约 370 模型、
每段动画都去同步、
于是几乎没东西共享、
场景自身的 update 在循环里计时）：

| 路径 | 动画，ms/帧 |
|---|---|
| 旧的逐实例 walk（High 和 Medium 过去是） | 14.5–15.9 |
| 共享路径，每 1/240 s 采样（如今的 High） | 6.8 |
| 共享路径，每 1/144 s | 5.2 |
| 共享路径，每 1/60 s（如今的 Medium） | 5.3 |
| 共享路径，每 1/30 s（Low） | 5.6 |

代价不随桶动。
让这条路径便宜的东西
被假定为**共享**
—— 一段动画某一点的多个实例取一份姿态
—— 而一场真实战斗中它几乎不是；
是路径本身：
姿态在实例自己的空间合成、
而实例的矩阵在 shader 里被应用
（`u_instance`），
于是一个移动的单位
不再逼它整副骨架每帧被重新合成
（下面的 `forced` 坑）。
更细的桶只花缓存命中，
而命中便宜。
且路径直到桶是 exact 的：
停在一个桶边界，
shader 的乘积
`instance.worldMatrix × bones[i]`
与旧 walk 的
`worldMatrices[i]`
在混战的 16 个模型上
相符到 ≤0.00024 世界单位、
在原生英雄与建筑上 ≤0.001
（方法在下面
"How to verify a change here"）。

**姿态内核。** 在共享路径上，
一个实例的任何节点都不再被逐一走一遍。
一个模型的每个 clip 拿到一份扁平 **PLAN**（`ow3ClipPlan`）：
该 clip 永不移动的节点在那时就被合成，
而一次新姿态只跑会动的那些、直接进骨头数组（`ow3FillSkeleton`）。
只属于一具身体的东西
在同一组数组上合成、写进它自己的一份拷贝
（`ow3WearSkeleton`）：

- **一次 CROSS-FADE**（`ow3FadeSkeleton`）。
  它混进那具身体正离开的姿态，
  而它过去会为那 150 ms 把身体甩出共享路径：
  每个节点都走、每条 track 都采样，
  两次换路径还各付一次完整 pass。
  一场战斗的任意时刻约六分之一的身体在淡入。
  但只有那个**混合**是它自己的
  —— 它淡入到的姿态是桶的 ——
  于是剩下的只是逐节点一次 lerp 和一次 slerp。
  slerp 留在 CPU 上：
  在 vertex shader 里混合两份姿态的**矩阵**更便宜，
  但会让两段 clip 之间转得远的一条肢体缩短。
- **它的 billboard 与自有时钟部分**（`ow3RedoNodes`，见下）。

`render-pose-kernel-test.cjs` 把这一切
对着逐节点 walk（共享关掉）钉住，
穿过每个 clip、每次淡入、
以及被下一次打断的淡入：
27 个模型上 ≤0.0002 世界单位。
在一场 500 单位战斗、1080p 下
（GTX 1650、Ryzen 5 7600；交替构建），
把淡入、billboard 和 object 节点移出走法
从 **36.7 到 54.6 fps**。

写它时找到了上游一处毛病：一个 AXIS-billboarded 节点
把它临时旋转的 `w` 留成了上一个节点设的值，
于是它的朝向取决于在它之前合成的是什么。现在它被设好。

**Low 的距离 LOD。**
既然速率两边什么都不花，
Low 以另一种方式挣它的位置：
一个距镜头焦点
远于 `POSE_LOD_RADIUS` ×
镜头距离（0.35、
约屏幕中半）的单位
至多按它自己时钟的
每 1/15 s 刷新姿态、
并在刷新之间穿最后一份
（`POSE_LOD_MS`、
`aimPoseLod`；
补丁里的 `ow3LodSkip`）。
这是下面那节说做不到的 stride
—— 而它在这里能，
因为在共享路径上
一个单位的 **POSITION** 不在它的骨头里：
实例矩阵在 shader 里放置它，
于是一次被跳过的刷新
步进一段动画、
且从不让一具身体停住。
它仍每帧欠世界的
（发射器、事件对象、附着模型）
经 `ow3WorkObjectNodes`
被放到实例的新矩阵上，
恰如一次刷新所做；
在行走单位上实时核对、
那些点落在刷新路径放它们之处。
它从不跳过一次 cross-fade、
一次动画或姿态空间的改变、
或跳进一份缓存已放走的姿态
（`pose.dead`，
见下预算）。
在 300 单位混战上实测
（屏上约 380 模型）：
High 7.9 ms、
Low 6.3、
**Low 带 LOD 3.5**。
因为间隔是**时间**，
一台已在 15 fps 以下的机器
什么都不跳，
而一台 144 Hz 的
约每第 10 帧刷新外环。

**缓存的预算**
（`OW3_POSE_BUDGET`、
每 viewer 128 MB、
`__OW3_VIDEO__.poseBudget`
可量另一个）。
一份姿态是它的数组
加（对一个没有 billboard 的模型）
一张骨头贴图；
在 1/240 s
一个模型为它播的每段动画
每帧铸一份，
于是缓存得放手。
它过去用一个 **COUNT**（3 000 份）
加一次清空全部来做，
而那次清空总共只成功过一次：
一个被清空的模型留着空缓存、
而只有完全没缓存的模型
被登记给下一次清空，
于是此后除触发清空的那个模型外
什么都没被清。
二十分钟 Test of Balance
—— 一张每波都带来没人见过的模型的地图
—— 结束时持
**270,773 份姿态、
2.4 GB 堆、
138,669 张骨头贴图**。

它现在是带 least-recently-used 逐出的
字节预算：
每份姿态在每 **VIEWER** 一张表上
（`viewer.ow3Poses`，
于是它随对局的 viewer 死），
被问到的姿态挪到前面，
而铸一份从后面丢姿态
直到 viewer 在其预算内、
删掉它们的贴图。
最近 16 帧被问过的姿态
从不被丢
（`OW3_POSE_KEEP_FRAMES`）：
这一帧画的一个实例
可能正穿着它，
而 `Scene.update` 的 phone strides
画一些实例几帧不重新摆姿，
于是一群大于预算的东西
留住它穿的、
而非在自身底下丢一张贴图。
一份被丢的姿态被标 `dead`；
一个回到它的实例
（`ow3LodSkip`、strides）再问。
Least recently used、
而非一次全清，
因为一份**温**缓存值得有
—— 同一场景在泄漏对局后段
快 15–24 %、
纯因为它持有它需要的每段动画。
`render-pose-cache-test.cjs`
在六十波新模型里
把上界、表和贴图钉住。
普查把它作为
`poses`、`posesMB` 和 `posesEvicted`
带着，
于是那里一次泄漏
会是报告的一行。

在那次回放上实测
（`performanceTestofbalance`、
两个构建都以 1× 完整播完、
1280×720 上硬件 GL 无头、
High、
同一驱动；
2 分钟中位数）：

| 对局时间 | fps 前 → 后 | 动画，ms 一帧 | 堆 |
|---|---|---|---|
| 2 min | 234 → 573 | 1.84 → 0.66 | 1.1 → 0.9 GB |
| 10 min | 178 → 317 | 2.52 → 1.42 | 2.9 → 1.1 GB |
| 18 min | 94 → 179 | 5.09 → 2.83 | 4.0 → 1.3 GB |
| 20 min | 108 → 180 | 4.52 → 2.70 | 4.1 → 1.3 GB |

那大半是缓存，
且既在早段也在后段、
因为旧的那个是怎么坏的：
触发清空的模型
通常是最忙的那个，
于是对局里最热的动画
每几秒丢掉它每份姿态、
而冷的堆起来。
在 128 MB
这局每秒逐出约 1,400 份、
持 15–40 千。
一次 256 MB 跑被起过、
且两边都不是证据
（测试套件在旁跑）；
挪这个数之前
用 `poseBudget` 重测。

**稳态动画**
（videoQuality.ts 的 `steadyPose`、
实例上的 `ow3PoseMs`）。
那局后段
被动画的大半不是单位：
地上约 30 具尸体
和约 40 个在英雄脚边循环的
buff 模型，
对约 30 个单位
—— 而一具尸体
恰花一个活单位所花
（各 0.035 ms 一帧）。
两者都不需要每帧一份姿态，
于是都以**自己**更慢的速率
取距离 LOD 的跳过、
在每个档和每个距离：

| 什么 | 何时 | 速率（我们的） |
|---|---|---|
| 一具尸体 | 从它 Decay Flesh（或 bones）起 —— Death 动画、倒下，完整播 | 15 Hz |
| 一个 buff 或脚本 effect 模型 | 在它循环的 Stand —— 其 Birth 和 Death 完整播 | 30 Hz |

app 在启动这样一段动画的
`setSequence` 旁设它，
而下一次 `setSequence` 清掉。
它的帧**也**被吸附到那个 step
（`ow3SteadyFrame`），
于是三十个处于三十相位的光环
要三十份姿态的一圈、
而非各一份；
两个速率都除每档的桶，
于是 step 是那档自己的一个桶。
一段动画最后一帧从不被吸附：
一具尸体恰保持它倒进的姿态。
那需要自己的规则
—— 一段播完的动画
停掉实例**两个**时钟
（`ow3AdvanceClock`
把帧时间从 `counter` 拿回），
于是一次按它们计时的跳过
会永远等、
差一步到末尾；
`ow3LodSkip` 到达时刷新一次。
**不**被步进的：
身体站的地方
（实例矩阵）、
它的粒子、音效、
和挂在它上的任何东西
（`ow3WorkObjectNodes`，每帧）。
一个 carrier
—— Cyclone、Impale
—— 被留在全速率，
因为一个单位挂在它的骨头上。
`__OW3_VIDEO__.noSteadyPose`
为一次 A/B 关掉它。

以同样方式实测、
在一个时刻暂停、
场景自身 update 以
`noSteadyPose` 开/关交错计时：
后段它的 **−17 % 到 −30 %**
（88 % 处 1.24 → 0.87 ms、
屏上 24 具尸体和 30 个特效），
而 10 % 处 −17 %、
那里仅有的稳态动画
是六具尸体。
如下数值核对：
一具被步进的尸体或特效
在同帧与逐实例 walk
相符到 ≤0.0013 世界单位、
每个被吸附帧坐在它的 step 上、
且屏上没实例穿着被释放的贴图。

预设其余行
是它值的小半。
大半是这一处改动，
且它径直出自 profile：
257 单位、6× CPU 节流下
帧最大相位是 `anim`
（93 的 45 ms），
而其中 **MDX node walk
是全部 CPU 的约 41%**
—— `recalculateTransformation`、
`updateNodes`
和它们所做的 gl-matrix 调用
—— 对**绘制约 7%**
（`render` 加每次 GL 调用）。
蒙皮已通过骨头贴图在 GPU 上。
花代价的是
在 JavaScript 里、
每实例每帧
采样每个节点的轨、
并合成它的矩阵。

且大半是同一个答案。
在一次真实对局里探过，
**317 个可见实例
只持 60 个不同**
`(模型, 序列, ~33 ms 帧)`
**姿态**
—— 一个桶里 34 个 Footmen
—— 因为一个 RTS
画的是一群做一件事的单位。
于是姿态每桶采样一次并被重放：
迷雾缓存的教训
（`SightStamps`，src/sim/vision.ts）
在第二个地方。

**被共享的是 LOCAL 姿态、
不是骨头矩阵。**
这里一根骨头矩阵是世界空间的
（`worldMatrix =
parent.worldMatrix * localMatrix`，
而根的父亲是实例），
于是两个站开的单位
永不能共享一份。
可共享的是
轨被采样进的逐节点
translation/rotation/scale；
每个实例仍合成自己的世界矩阵
—— 这正是为什么
billboard、逐实例缩放、
发射器、附着、
和点击碰撞全未触碰。

两样让它成立、
都在补丁的
`viewer/handlers/mdx/modelinstance.js` 里：

- **`forced` 意味两件不同的事**
  且它们得被分开。
  一次序列改变
  得重写每个节点的 locals、
  含新动画什么也没说的那些。
  一次 **MOVE**
  —— 实例上的
  `recalculateTransformation`，
  sim 对每个行走单位每帧做
  —— 出于一个与轨毫无关系的理由
  逼 node walk：
  世界矩阵挂在实例的，
  于是它们得在 local 姿态不动的同时
  被重新合成。
  没有那个拆分什么都不共享，
  因为*值得共享的单位
  正是那些在动的*。
  `ow3PoseReset` 是第一种。
- **条目活得过帧**，
  因为一个行走周期循环：
  一圈之后它的每个桶
  都已被采样、
  而一群人什么也不采样。

代价是**动画时间量化到 30 Hz**
—— 动画按桶率步进
—— 那是这个模式存在所做的交易、
也是为什么全质量时它关。
一个其 TRS 轨
由 **GLOBAL SEQUENCE** 驱动的模型
被排除：
那些对实例自己的 elapsed-time counter 采样，
于是两个实例真不同、
而 (序列, 帧) 上没有任何 key 能说明。

实测、同一场景、交错：
中位 **38.9 → 34.2 ms**、
**−12%**，
而各档单独只值 −2%。

### ……以及共享**骨架**，
大数所在

共享采样姿态
仍留每个实例合成自己的矩阵
—— 那 41% 的另一半。
当矩阵不再是世界空间时
那一半就没了，
而让它们停下的改动是一行：
**一根根骨头的父亲是实例本身，
于是把它挂在 identity 上
（`ow3LocalPose`、
viewer/skeletalnode.js）
把整副骨架合成在**实例**自己的空间里。**
一份里面没有位置的姿态
是一群人可共享的
—— 一个 `Float32Array`、
一张骨头贴图、
每桶填一次
—— 而顶点 shader
把每具身体自己的矩阵乘回去
（`u_instance`，
sd.vert.js 和 hd.vert.js）。
一个穿着它的实例
**完全不做 node 工作**：
不采样、不合成、不传贴图。

三样仍属于实例、
且为它被做：

- **作用于世界的节点**
  —— 一个粒子发射器、
  一个事件对象
  （一个脚步声、
  一摊血）、
  一个附着模型
  —— 得把
  `instance.worldMatrix × local`
  合成进它们、
  且仅它们（`ow3WorkObjectNodes`）。
  一个单位有大约一打，
  而给定一帧上几乎没一个真做事，
  于是一个节点只在有东西要读它在哪时才被摆好：
  挂着的或附着的模型、
  一条 ribbon 和模型空间粒子是每帧；
  其余发射器在粒子出来时；
  而一个事件对象只在它的 clip
  带着自己的键时才被问（`ow3EventsOf`）。
  OpenWar3 在运行时把一个 buff 或法术模型
  **PARENT** 到一根骨头上
  （`inst.setParent(node)`），
  于是这份清单按那些变化的计数保存
  （`ow3Hangs`）。
- **点击射线**
  （`src/render/modelCollision.ts`）
  为它测的两三个碰撞形状
  合成同一个乘积，
  否则一次点击落在
  一具站在原点的身体上。
- **翻转本身。**
  离开共享路径
  （`sharedPoses`、
  或一次 look-at 锁）
  改变矩阵**意味**什么，
  于是实例在那一帧
  逼一次完整 pass、
  并重新上传自己的贴图。

**BILLBOARDED 节点
被逐实例重做、
而非被关在外面。**
一个 billboarded 节点
经实例自己的逆世界旋转
面向**镜头**，
于是一段动画的一帧
两个朝不同方向的身体
真持不同矩阵
—— 而共享骨架里装的是错的那一个。
那试过并被拍下：
每个 Footman 在盾周围
长出一圈白光、
四边形随身体转而
不面向镜头。
改为把那些模型关在外面
也试过、
而它把主力士兵留在慢路径：
被采样的 69 个单位模型里
21 个带 billboard，
Footman、grunt、Archer、
Priest 和英雄在其列。

于是 `ow3RedoNodes`
把 billboarded 子树
重新合成进这具身体自己的一份骨架拷贝，
与其余一样留在实例空间。
镜头只通过一个节点的**旋转**够到它，
而父亲的世界旋转
是实例的乘以骨架持有的那个，
于是不必把矩阵送到世界空间再回来。
一个 Footman 重做
**五十七里的六**。
处理它们
对把它们排除
值低性能帧的 **16–29%**
（混合军队
62.6 / 61.7 → 42.6 / 45.5 ms）。

**OWN-CLOCK 节点
以同样方式逐实例重做。**
一条由 **GLOBAL SEQUENCE** 驱动的
translation、rotation 或 scale 轨
在实例自己的 `counter` 上采样、
而非动画的帧，
于是没有共享姿态能为所有人持有它
—— 而它过去把它整个模型关在外面。
那是 Knight 的情形
（不是 `dontInherit*`、
如本页曾说）：
三个带全局序列缩放轨的
叶附着点
让 **214 个节点**
每实例每帧被走，
那是一个 287 单位场景里
被合成的**每个**骨架节点的 **80%**。
Town Hall 的钟针和旗同样。
`ow3Billboards` 现在把
own-clock 节点和其下一切
放进逐实例计划，
而 `ow3RedoNodes`
在重新合成它们之前、
在实例自己的时钟上采样它们。
6× 下站立混合军队
值 **61.5 → 43–44 ms（−29%）**。

**只有 WORLD 共享。**
开关是页面上每个 MDX viewer
都能读的全局，
于是 `ow3SharePoses` 也问模型的
**VIEWER**
（`viewer.ow3SharePoses`，
仅由 `MapViewerScene`
在它自己的 viewer 上设）。
菜单背景、加载界面、
肖像和 HUD 时钟
没有可共享的人群、
只会得到 30 Hz 步进
—— 那在主菜单读成 judder、
像 vsync 关掉。

仍被排除的是
`dontInheritTranslation/Rotation/Scaling`
—— 一个越过其父亲
够到**实例**世界缩放的节点。
那些模型保留共享 **POSE**
并为自己合成，
且其中一个 own-clock 节点
仍把姿态关出去
（仅姿态路径
照原样重放 composer 的 locals）。

**这条路径上的坑。**
`worldMatrices` 和每一副骨架
都是 **NODE** 序，
`sortedNodes` 是 **HIERARCHY** 序
（`sortedNodes[i] = nodes[hierarchy[i]]`）。
索引一副骨架的一切
—— 内核、object 节点、点击射线
—— 都得用 node 序。
混它们会在每个其文件
不巧把对象按父先列出的模型上
把一个节点的矩阵交给别人的。
（第二个坑随那个走法一起没了：
一个桶过去是**穿过**某个实例的节点合成的，
其中任何仍持有世界矩阵的
会被捕获进人人穿戴的那份姿态。）

**这里怎么验证一次改动，
因为像素不能。**
一局活对局的两帧
自己就差 6% 的像素
（雨、闲置动画、fps 读数），
比被核对的东西还大。
`scratch/matrices` 改为**数值**比两条路径：
把一个实例停在桶边界、
在共享路径下读
`instance.worldMatrix × local[i]`、
翻 `sharedPoses` 关、
驱动同一段动画和帧、
并与 `nodes[i].worldMatrix` 比。
每个走这条路径的模型
相符到 **≤0.0011 世界单位**；
上面两个 bug 都这样找到、
且没一个在截图里可见。

实测，
259 单位、6× CPU 节流、
交错关/开。
比值取决于帧里多少是动画，
于是跨跑引为一个范围
（且后几次这台机器
与别的工作共用）：

| 军队 | 关 | 开 | |
|---|---|---|---|
| 每个模型可共享（Riflemen） | 54–74 ms | 18–30 ms | **2.4–3.1×** |
| 混合人族军队（Footmen、Riflemen、Knights、Priests） | 63–79 ms | 33–45 ms | **1.8–2.0×** |
| 全 Footmen —— billboarded，于是在这次 pass 前没东西共享 | 50–52 ms | 30–32 ms | **1.6×** |

### 把人群一次画出 —— 模型的一个部分一次 draw，不管每具身体是什么姿态

共享骨架省下了合成它。
每具身体过去仍是**各自**被画的：
它的骨头在一张自己的贴图里，
矩阵、染色和 clip 颜色在 uniform 里，
每个 geoset 的每一层一次 draw call
—— 一场 500 单位战斗约 1,750 次 draw、
每次二十个 GL 调用。
`mdx/ow3crowd.js`（在 viewer patch 里）
把它们一起画。
视野里每副骨架进一张 float 贴图、一次上传发出；
矩阵、颜色、贴图动画和"我的骨头从这儿开始"
都是逐实例 attribute
（`ANGLE_instanced_arrays`，一具身体一条记录）；
模型每个部分做一次 instanced draw，
只按真正属于状态的东西分开：
贴图（队伍色算一种）和细节级别。
同一次战斗只用 **49 次 draw**。
GTX 1650、1080p、交替跑次：**58 → 74 fps**。

什么能一起画，由画面能分辨什么决定：

- **不透明层**：任意次序，深度测试说了算。
- **Skins**（`ow3IsSkin`）：
  盖在同样三角形的一层写深度的实心层之上的混合层，
  游戏正是这样把队伍色放在单位底下。
  它只能落在自己那层底子正显示的地方，
  于是那些也一起走
  —— 在半透明 pass 的**开头**、不与它们的底子同行，
  因为选择圈、splat 和水画在中间，
  而身体靠它们盖住自己的圈。
- **其余一切混合的东西**
  （光晕、一个 ghosted 的单位、
  一个淡出让路的道具）
  仍按自己的次序、从后到前、一次一具身体。
  它依然走人群的 **PROGRAM**，
  它的记录以常量 attribute 给出：
  盖在另一层之上的一层要靠 EQUAL 深度过去，
  而只有一个 program 的算术能保证给它。

**Splats**（足迹、血）
也随所有人的一起发出，
一行 SplatData 一次 draw、
在 pass 的开头
（`Scene.ow3DrawSplats`、`render-splats-test.cjs`）。
它们的混合确实在乎次序，
而这就是对的那个：
它们躺在地上，后面没有任何半透明的东西。
一只 Spider 用八只脚留印、
每个留七秒，200 只就是 1,300 次 draw。

在一帧之内按像素比较
（同一场景两种画法都画、中间什么也不动）：
那场战斗的不透明 pass 里
两百万个像素有 2–9 个不同，
而打开半透明 pass 时不同的地方
是一个身体的光晕穿过另一个之处，
那个次序本来就不 exact。
游戏的 380 个模型、
每个在随机 clip 下两种画法都一致。
`render-crowd-test.cjs` 钉住每次 draw 被交到什么。
`ow3Flags.nocrowd` 在跑着的对局里关掉它做测量。
手机保留它较老的、相同道具的分组
（docs/android.md）：没人在手机上测过这个。

### 显卡上的 clip

一段 clip 把骨架变成什么从不改变，
然而人群仍每帧合成它、再发一次。
`mdx/ow3clips.js`（viewer patch）
以每秒 120 个样本把它合成**一次**，
成一张留在卡上的 float 贴图。
一具处在 clip 中途的身体
于是只花页面一次查找：
它的记录（如今 28 个 float）
说它在哪个样本上、离下一个多远，
而 `sd.vert` 的 `fetchMatrix`
读这两个并把它们混合。
没有姿态桶、没有距离 LOD、
帧的上传里没有骨头。

- **仍归页面的**：
  一次 cross-fade（它混合两段 clip）、
  一个 billboarded 或 own-clock 部分
  （照旧逐身体合成；
  贴图在它的位置留一个 **MARK**，
  把 shader 送到那身体带来的少数矩阵），
  以及任何作用于世界的东西。
  一个发射的 emitter、
  挂在手上的模型和一个点击
  只算出它们问到的骨头
  （`ow3Need`、`ow3BonesAt`），exact。
- **分片**：一段 clip 一次上 128 个区间，
  在第一次被穿戴时；
  工作按帧配给（`WORK`），
  而分片还没到的身体仍按老办法摆姿态。
  一份相邻样本的混合结果
  就是其间样本的那些分片，
  保留每第二个或第四个（`thin`，0.15 单位）。
- **跳跃不混合**：
  一个带阶梯键的区间，
  或两个键近到采样显不出的，
  直接吸附（`jumpsOf`），
  否则会看见一支箭飞回箭袋。
- **内存**：12 MB，翻倍到 96，
  之后最久未被穿戴的分片走人。
- **Exactness**：
  在游戏的十个模型上，
  100 根骨头里 99 根与 track
  相差 0.2 个世界单位内、
  1000 根里 999 根在 1.1 内；
  页面自己的答案是 exact
  （`render-clips-test.cjs`）。
  一场 170 单位战斗的一帧停住的画面里
  1.8 % 的像素有任何变化、
  0.07 % 变化很大：
  老办法把 clip 显示在一个 1/240 s 的桶上，
  这个显示的是那一刻本身。

GTX 1650、1080p、250 单位战斗，
一局里每四秒切换两者：**51 → 67 fps**、
中位 18.3 → 14.5 ms、p99 52 → 41。
`ow3Flags.noclips` 在跑着的对局里关掉它。
它需要人群的 program，
于是手机和只有 12 个 vertex attribute 的卡
仍用共享姿态。

### 在人群里混合

处在两段 clip 之间的身体是贵的那个：
它的骨架不属于别人，
于是页面要算出它的每根骨头。
屏上单位多于 `BLEND_CROWD`
（**50**，开发者的选择）时
只有**英雄**混合；
其余从 clip 直接切到 clip，
这是我们自己的规则、不是游戏的。
这个计数不花钱：
`RtsController.syncEntries`
本就每帧递过每个单位，
并问它的模型镜头上一帧是否看见它
（`ow3OnScreen`）。
建筑与尸体不计数。
线被越过时正在进行的一次淡入会走完。
一个英雄的幻象像英雄那样混合。
肖像是一个自己的 viewer，
从不听说人群。

450 单位战斗、1080p、GTX 1650，
一局里每两秒切换一次：
**167 → 195 fps**，
中位 5.6 → 4.5 ms、
p99 15.5 → 16.2（噪声）。
`ow3Flags.crowdblend` 关掉这条规则。

**试过又拿掉：显卡上的淡入。**
一次进 float 贴图的 pass
把每个淡入身体的关节
与它新 clip 的混合、
并沿骨架走下去，
供 `sd.vert` 读取。
它画对了
（268,150 根骨头的 99.6 %
与页面自己的相差 0.1 个世界单位内）
却并不更快：
中位 5.2 → 4.8 ms，
但 p99 11.3 → 17.8、
184 → 179 fps，
因为每段 clip 的关节
都得在它的骨架旁边被合成并送上去。

### 一个在**全质量**试过又撤回的

"forced 意味两件事"的洞见
看着像该在这个模式之外也划算。
在每个质量设置，
sim 把一个行走单位的位置
写到它的实例上，
那调
`recalculateTransformation`、
于是对一切在动的
每帧设 `forced`
—— 而 `forced`
随后走过 `variants` 测试，
于是每个节点重采样全部三条通道、
含动画什么也没说的那些。
重新合成世界矩阵
是一次移动真需要的；
重读不可能变了的轨不是。

改问一个单独的 `resample`
（序列改变那种 forced）
被建出来并实测。
它是 **exact**
—— 节点世界矩阵
跨 19 个模型出来逐位相同、
对移动的身体
和跨一次序列改变都是
—— 且它**值不了什么可测的**：
6× 节流、257 单位交错，
旧 66.8 / 66.1 / 72.2 ms
对新 64.5 / 68.1 / 67.1，
且差的符号在跑之间翻转。

理由值得留着，
因为驱动它的估计
（CPU 的 8–12%、
从一份 profile 的
`getValue` 和 `slerp` 读出）
在**那些样本属于哪些节点**上错了。
采样一个其动画沉默的节点便宜
—— 查找落空或轨是常数、
写个默认值。
那份 profile 里贵的样本
属于真被动画的节点，
而那些无论如何每帧都采样。
且被一次 move `forced` 的实例
恰是 **UNITS**、
其动画动画了骨架的大半；
站着不动的
（一栋建筑、一个 doodad）
根本不被 forced。
于是几乎没什么可跳。

它被撤回而非保留：
viewer 补丁是承重的，
而一个什么都买不到的 hunk
是日后有人得推理的 hunk。

### 预设

[`src/data/options.ts`](../../src/data/options.ts)
里的 `LOWEST_VIDEO`：

| 行 | 设到 |
|---|---|
| Model Detail | Low（处处 level 1、焦点以远 level 2） |
| Animation Quality | Low（widget 扫描 stride 4、姿态 30 Hz 采样、及距离 LOD） |
| Texture Quality | Low（丢 2 mips；到达**下一张**地图） |
| Particles | Low（×0.25） |
| Lights | Low（无 omni 灯） |
| Unit Shadows | Off |
| Antialiasing | Off（从下一局起） |
| Resolution | 由 `withLowestVideo` **降低**到 1280 × 720 —— 提示和标志；从不抬高 |

**Gamma、Vertical Sync、
4:3 Menus 和 Occlusion 不在里面。**
Gamma 是画面的亮度、
而非同一画面的更便宜画法，
且一个在暗面板上的玩家
在哪儿都需要它设的；
另两样花不了什么值得交易的。

**它们是普通值。**
每行显示它持什么、
且每个可被一次一档地再抬高
—— 没东西灰、
没东西在 apply 时被强制、
且没有模式要勾回去。

**它值多少、实测**
（当它还是那个模式时
—— 同样的行、
同样的动画路径）。
Echo Isles、
无头 Chrome 6× CPU 节流、
交错 关/开/关/开、
中位帧时：

| 场景 | 关 | 开 | |
|---|---|---|---|
| 前期，110 单位 —— 仅各档 | 7.7 / 7.7 ms | 7.0 / 7.5 ms | −3…9 % |
| 一支军队站在上面，259 单位 —— 仅各档 | 40.1 / 40.0 ms | 39.2 / 39.3 ms | −2 % |
| …同一支军队，带共享 POSE | 38.8 / 39.0 ms | 34.1 / 34.3 ms | −12 % |
| 259 的混合人族军队，带共享 SKELETON | 63–79 ms | 33–45 ms | **1.8–2.0×** |
| …一支每个模型可共享的军队（Riflemen） | 54–74 ms | 18–30 ms | **2.4–3.1×** |

头两行是面板自己的各档、
且只值几个百分点：
它们多半是闲置簿记
和一个影子 pass，
而贴图档够不到一张已加载的地图。
259 单位那行说得锋利
—— CPU 节流 6×，
拿走单位和建筑影子 pass
在一个 40 ms 帧里值不到一毫秒，
于是那不是一台弱机器的时间去处。
第二行以下都是动画路径、
而那才是价值所在：
先是姿态缓存、
随后共享骨架、
那把弱机器帧从 63 ms 变成 29。
**议题 #161 的实质
仍是那个标志背后的渲染器工作**
—— 更便宜的粒子和丝带
（从不是没有：
Particles: Low 仍画它们、
以更低质量
—— 开发者的规则）、
迷雾覆盖层和烘焙阴影层
取 terrain-cull 的 run
（docs/terrain-culling.md）、
蒙皮挪离主线程、
单 pass 地形、
按贴图批处理
—— 每一件该议题
都以自己的 Step 0 profile 门控。
每一件都该作为
它所属行的**一档**落地
（比如一个更便宜的
Particles: Low）、
而非作为盖在面板上的一个开关。

## Occlusion —— 游戏的、
出自 `UI\MiscData.txt`

[`src/render/occlusion.ts`](../../src/render/occlusion.ts)。
这一行过去在这里被记为
"一个单位透过悬崖显示的 x 光剪影"、
没有后端。
那是错的。
安装在它自己的 [Occlusion] 段
说了它是什么
（`gameplayConstants.ts` 的
`OCCLUSION`、
由 `pnpm data:verify` 核对）：
一个遮挡者淡到
`OccluderColor` =
128,255,255,255
（ARGB，
于是半 alpha 的白）、
历时
`OccluderFadeTime` = 300 ms。
什么构成遮挡
是一个逐类型 **HEIGHT**：
DestructableData `occH`
（每面树墙 230、
门 400、
桶和树桩 0），
和 88 个中立建筑上的
unitUI `occH`，
由 `BuildingsOcclude = 0` 关掉。
`EnableOcclusion` 现在是真的：
Blizzard.j 的 `CinematicModeExBJ`
为一段过场关掉它、
随后开回来。

**我们的**是什么、
每个选择在文件里被标出：

- **普通 doodad 也遮挡**
  （开发者的决定）。
  `Doodads.slk` 没有 `occH`，
  于是一个 doodad 的高度
  是其模型 bind-pose 盒。
- **测试是每单位一条射线。**
  它从单位自己盒的中部
  跑到镜头、
  并对道具的盒核对、
  随道具转和缩放、
  在 X 和 Y 上收窄到 0.7
  （树冠是圆的）。
  一条只擦到线的道具保持实心，
  那正是 "discreetly" 所求的。
- **仅单位、
  且仅这台机器能**看见**的。**
  建筑不算、
  迷雾里、
  矿里或舱里的任何东西也不：
  一棵在迷雾中一个敌人上方
  淡去的树会是一次侦察。
  **SIM** 说一栋建筑是什么：
  一张地图放置的中立建筑没有画出来的 footprint，
  按那个问，Founders of the North 立在一座喷泉里的方尖碑
  让喷泉永远淡着。
- **一个 WALKABLE 道具从不遮挡。**
  一座桥的甲板
  在站在它上的单位下方。

淡去不骑顶点色。
迷雾 pass、采集闪烁
和一个法术的目标染色
全重写那个颜色，
且各自会在淡去中途
把一棵树放回实心。
于是 viewer 补丁
留第二个逐实例乘子
`ow3Fade`
（modelinstance.js），
`isFaded()` 和 SD 批的
`u_instanceAlpha` 都含它。
一个淡去的道具被画成**一整片窗格**，
在半透明 pass 和迷雾纱之后
（`Scene.ow3RenderFadedProps`）：
它实心的身体先写进深度缓冲，
再在那之上被混合过去。
在它过去走的 ghosted-unit 路径上（混合、不写深度），
道具**内部**被创作的一切都透了过来，
比如一座喷泉石头里的方形水片，
且纱在它自己的迷雾染色之上又压暗了它一次。
最后画它，就不挡住它后面发光的任何东西。
代价是淡去道具**前面**的一处辉光被道具半遮住。
测试在道具 footprints
的一张网格上以 20 Hz 跑，
在 Echo Isles 的 2,278 个遮挡者
和 30 个单位上
实测每次 0.04–0.07 ms。
它默认开。
一个在它有后端前写下的 store
把它的 `occlusion` 丢一次
（`saveOptions` 的
`occlusionOn` 标记），
因为 OK 按钮、
弱 GPU 提示
和 Low Performance Mode
都在那行什么都不做时
写过 "off"。

## Model Detail —— 我们自己的细节级别

[`src/render/modelLod.ts`](../../src/render/modelLod.ts)。
WC3 的各档
在不同复杂度的被创作模型间挑。
一个 SD MDX 带一份 mesh
（一个 geoset 的 `lod` 字段
是 Reforged 的增补），
且安装里没东西
附带一个低细节孪生。
于是这些级别被**造**出来、
在对局的世界 viewer 加载它时
每模型一次、
由 meshoptimizer 的 simplifier
（MIT）做。
它在一个硬误差界下塌缩边、
对模型 **BODY** 的
bind-pose 对角量、
并返回一份更短的
**INDEX** 清单
指向同样的顶点。
viewer 补丁把那些清单
追加到模型的 element buffer
（setupgeosets.js），
而一个 geoset 被要求时画一份
（geoset.js）。
SD 批从实例的 **DEPTH**
挑级别、
即场景为排序本已算的距离
（batchgroup.js `ow3LodLevel`）。
因为顶点缓冲未触碰，
蒙皮、UV、队伍色
和共享骨架路径
在每个级别都是被创作的那些。
每个级别从它前一个简化，
于是一个更远的模型
永不比更近的
保留更多形状。

**五道守卫**
让一个级别不弄坏一个模型。
头两道都在一张自定义战役的
Khadgar
（Warcraft: the Beginning）上找到，
其斗篷走了空、
而脚随他走时忽有忽无：

- **绑定缝被锁。**
  界在 **BIND POSE** 里量、
  但一个单位被动画着画。
  两个在不同骨头上的顶点间的边
  在 bind pose 里短、
  而骨头一分就任意长，
  于是塌缩它是一道
  界从没定过价的撕裂。
  每个其三角形
  够到另一个 binding
  （它的 matrix group、
  或一个 HD 模型的骨头与权重）的顶点
  被作为 **LOCKED**
  交给 simplifier
  （`bindingSeams`）。
  只有一块刚性片的里面被简化、
  而那片作为一个整体动，
  于是 bind-pose 误差
  在每个姿态都成立。
- **尺寸是身体、不是光晕。**
  一个英雄的队伍光晕
  是几倍于其宽的平面：
  Khadgar 下 311 单位
  对 209 单位身体，
  Archmage 的 287 对 475。
  把它框进来
  把每个英雄的容差松了 1.5–2.2×。
  尺寸略去
  被标 Unselectable
  （selection flag 4）的 geosets，
  那些平面正是它们。
  `model.ow3Aabb`、
  即遮挡测试读的盒、
  仍持一切。
- **尺寸是**站着**的身体。**
  一个模型还带
  单独一段动画才显示的 geosets：
  一栋建筑的施工脚手架、
  一张由 Birth 或 Death
  淡入的卡片或碎片 mesh。
  它们也撑宽 bind-pose 盒。
  Orc Watch Tower 的盒
  是 741 单位、
  对其 Stand 动画的 375，
  于是它的远级别能挪一个顶点 15 单位、
  而它的腿（约那么粗）塌了：
  兽人序章里一片屋顶浮在地上。
  第一个 Stand 动画自己的跨度
  （`Sequence.ow3Diagonal`）
  因此**封顶**尺寸；
  它从不撑宽它。
  `tools/tests/render-model-lod-test.cjs`
  把塔的腿钉在远级别。
- **挖空贴图不许滑。**
  一次保住形状的塌缩仍会挪动它上面的画，
  而那画被 alpha 挖空处就是一个洞。
  Founders of the North 的干草堆（`LOhb`）
  保住了轮廓、却丢了 36 % 所画的东西，
  且随镜头移动又裂又合，
  因为级别在焦点处切换。
  于是一个第一层**不**不透明的 geoset
  交出它的贴图坐标，
  按一个贴图单位覆盖多少世界单位加权
  （`texelDensity`），
  而该级别的那一份容差也管住那幅画。
  不透明的 geoset 不交：
  那里滑动只是抹花，
  而到处给它定价会让远级别留下 96 % 的全部三角形。
- **一个级别保住它 geoset 表面的 90 %**（`MIN_SURFACE`），
  否则画前一个级别。
  一片薄片能在界内塌到自己的轴上，
  城市建筑那些木梁就是。

最后两道由把 1,142 个库存模型
按游戏自己的角度在每档画一遍、数丢掉的像素找到：
之前 53 个在远级别有可见缺口，之后 4 个（碎石）。
远级别为此保留 88 % 的全部三角形而非 71 %，
近级别 94 % 而非 88 %。

| 级别 | 目标 | 误差界 | 在哪 |
|---|---|---|---|
| 1 | 索引的 50 % | 模型对角的 0.75 % | Medium：焦点以远。Low：处处 |
| 2 | 25 % | 2 %，带 `Prune` | Low：焦点以远 |

距离以镜头距离计、
每帧重缩放
（`aimModelLod`），
于是一次缩放保持屏幕的
同样部分在每个级别。
一个肖像和一个菜单背景
从不用级别
（`viewer.ow3Lod`
仅设在世界 viewer 上）。

**它值多少、实测、
不大。**
Warcraft III 的模型本就低模：
一个 Footman 372 三角形、
一棵夏树 53、
一座 Town Hall 3,220
跨 36 个 geosets。
于是一个不 visibly 挪动剪影的误差界
拿走 10–40 % 的三角形、
且几乎从不拿整个 geoset。
Echo Isles 上
大厅处一群人
（屏上 77 模型、
24,418 三角形），
在最后两道守卫拿回一部分之前，
Medium 画 96 % 三角形、
Low 80 %。
这在 GPU 上省顶点工作、
不省 draw call。
CPU 在绘制里的份额
是按 draw call 的，
而 CPU 大项是 node walk 和迷雾，
于是这是给弱 GPU 顶点阶段的一档。
不实测一次就别引它为帧时胜利。

**一个坑花了三个模型。**
hook 跑在 viewer 的模型加载里，
于是一次抛错
意味着模型根本不加载。
`Prune` 能把 level 1
带得低于 level 2 的目标，
而 simplifier 在目标比输入长时
**ASSERTS**。
Workshop、Lumber Mill 和
Gryphon Aviary 直到目标被钳住
才加载成功。
hook 也 catch，
于是日后的任何失败
留一个模型按被创作的画、
而非缺掉。

## 两个坑

**一个地形 tileset 是一张 ATLAS，
所以它得留住它的 mips。**
一个 "extended" tileset
是四种变体在一张图里并排
—— 那恰是地面 shader 的
`u_extended` 测试
（`width > height`）在问的。
一张 atlas 在它的格之间没有 padding，
于是每往下一级 mip
都更跨它们的边界混合；
把一个粗级别提升到 level 0
在地图上**每个地形格周围
画了一道暗缝**。
于是宽图被免于 drop。
什么都不因它丢：
内存在几百张单位和 doodad 皮肤里、
而那些是方的。

**Animation Quality 不能
在逐实例路径上 STRIDE 骨架，
且那不是疏忽。**
（如今每档反而走上面的共享姿态路径，
那里位置不在骨头里
—— 恰是让 Low 的距离 LOD
跳过一个远处单位刷新的东西。）
动画一个模型贵的那半
是 node walk
和逐实例骨头贴图上传
—— 而 sim 靠把单位位置
写到实例上挪动它、
由骨头矩阵把它带到屏幕。
一个其动画被跳过的实例
是一个**停止移动**的实例。
于是被 stride 的是
纯闲置簿记那部分：
`map.update()` 走遍每个 doodad
和每个地图摆放单位
（Twisted Meadows 上 3 300 棵树）
问一个 stand 动画是否播完。
同一次调用里的水滚动
在扫描跳过的帧上
被手工步进，
否则 Low 上海以四分之一速度跑。

## 设置够到 vendored viewer 之处

Texture Quality 和 Particles
都从 mdx-m3-viewer 内部读，
而那是我们不拥有、
也不能把我们的模块 import 进去的
JavaScript。
它们走在一个全局
`__OW3_VIDEO__` 上，
其形状是 videoQuality.ts 的
`VideoBridge`；
读它的两个 hunk
住在
`patches/mdx-m3-viewer@5.12.0.patch`
（`viewer/handlers/blp/texture.js`
和
`viewer/handlers/mdx/particleemitter2.js`）
并点名它。
Model Detail 也骑它：
`modelLod`
（两个深度、
由 `batchgroup.js` 读）
和 `lodBuild`
（`setupgeosets.js` 调的
simplifier hook）。
Occlusion 不、
因为它的淡去是逐 **INSTANCE**
（`ow3Fade`）。
编辑完那个补丁后、
重启开发服务器并删
`node_modules/.vite`、
否则 Vite 提供补丁前的 bundle
（AGENTS.md）。

**各自何时生效。**
Particles、Unit Shadows、
Lights、Animation Quality、
Model Detail、Occlusion 和 Gamma
是实时的
（级别为每模型而建、
不论档，
于是 Model Detail 只在它们中挑）
—— Options 界面每次变化
应用工作副本，
于是面板后的场景跟着下拉框。
**Texture Quality 在贴图上传时被读**，
于是它到达下一张地图、
而非屏上这张。

## Gamma 够到整个屏幕

WC3 的 gamma 是**硬件** ramp，
于是它同抬菜单、
控制台和世界。
我们的过去单独挂在世界 canvas
（`#map`）上，
那让滑块看着是死的：
Options 界面是一个菜单、
它下面没有世界、
而拖它时屏上没东西动。
它现在坐在 **ROOT** 元素
（style.css 的
`html { filter: var(--ow3-gamma, none) }`）。
那是唯一一个 `filter`
不把它下面一切 fixed 的
containing block 的元素
—— CSS Filter Effects 1
按名字豁免
"the document root element"
—— 于是把它挡在页面之外的坑
（ui/stage.ts）不适用；
在一局里核对、
1600×900 下 HUD 盒未动。
它仍仅在偏离中点（50）时安装，
于是一个想要画面不被碰的玩家
不为它付一次 pass。
不过**默认**是 **46**
（指数约 1.06）
—— 开发者的挑选、
从面板一张截图读出：
滑块在 FDF 自己的
`GammaNotch` "1.0" 稍右、
而 1.30.4 把它画在
0.260 滑块的 0.077 处（约 30）、
不在它的中点。
它在每个此前写下的 store 上
被 **FORCED** 一次
（`loadOptions` 的 `gamma46`、
`computerPlusOn` 模式），
因为 OK 写每行、
而一个存着的 50
说明不了它的玩家
是否曾碰过滑块。

## Renderer（仅桌面应用）

Resolution 上面那行
**"Renderer:"** 是**我们的**
—— 1.30.4 以 Direct3D 画、
且要么启动要么不。
每档是一组 Chromium **LAUNCH** 开关，
于是像 Vertical Sync 一样
**SHELL** 把它留在
`settings.json`
（`electron/main.mjs` `RENDERER`），
OK 提议重启
（Vertical Sync 也变了时
一个问题，`RESTART_BOTH`），
而一个浏览器标签页
把这行在 WebGL 灰着显示。

| 档 | 开关 | 是什么 |
|---|---|---|
| **WebGL**（默认） | 无 | Chromium 的选择：它信任的 GPU，或自 Chromium 139 起根本无 WebGL。 |
| **Software** | `disable-gpu` + `enable-unsafe-swiftshader` | SwiftShader，**FORCED** —— 每个像素在 CPU 上。哪儿都能用，一局在 Core 2 Duo 上几 fps。 |
| **Experimental** | `ignore-gpu-blocklist` | Chromium 拒绝的 GPU（Mesa crocus 上 T500 的 GM45），照样用。 |

Software 那一对
在一块正常 GPU 上
对 Chrome 158 核对过：
两者一起报
"SwiftShader driver"、
单独 `disable-gpu` 不留 WebGL、
而单独 `enable-unsafe-swiftshader`
仅**允许**回退
（旧 no-WebGL 界面的
`softwareGl` 开关，
一个仍带它的 store
被从中迁移）。

**一个玩家总得能在不翻文件的情况下
把游戏再跑起来**，
而 Experimental 是能把窗口弄倒的档。
两道门覆盖它：

- 探测失败
  （一个缺的特性、
  或一个 Chromium 放弃了的 GPU 进程）：
  no-WebGL 界面说
  Experimental renderer 失败、
  并提议 **Restart with Software Rendering**；
- 启动根本没到菜单
  （一次挂、一次崩、
  一个玩家退掉的黑屏）：
  每次 Experimental 启动
  被记为 **TRIAL**
  （`rendererTrial`）、
  且仅当主菜单起来并在画时
  才清掉
  （`ow3:renderer-ok`、
  main.ts `showMenu`）。
  一次发现 trial 仍开着的启动
  回到 WebGL、
  把那个写进文件、
  并告诉 no-WebGL 界面
  好让它说为什么。

而文件是最后手段：
`renderer` 在每次启动
按**名字**写进 `settings.json`
（`"webgl"`、`"software"`
或 `"experimental"`），
于是它在那儿可手工编辑。

## Vertical Sync，
与 300 fps 上限（仅桌面应用）

面板最后一行
**"Vertical Sync"**
是**我们的**：
1.30.4 的面板
没有帧率或 vsync 行。
它**默认开**。
在桌面应用里
它是一个 Chromium **LAUNCH** 开关
（`electron/main.mjs` 的
`disable-gpu-vsync` +
`disable-frame-rate-limit`），
于是选择被 **SHELL** 留着、
在它自己的 `settings.json`、
在窗口存在之前被读
—— 页面的 localStorage
为它读得太晚。
Options 界面在挂载时
向外壳要存的选择
（它压过 localStorage）。
OK 且框变了时
它先把选择存给外壳、
随后在菜单自己的 Yes/No 框里
问 `VSYNC_RESTART`：
**Yes 重启游戏**
（`ow3:relaunch`）、
No 把这个选择留给下次启动。
一个浏览器标签页
保留浏览器自己的 vsync、
且没有页面能关它，
于是那里框被显示勾着并灰掉。

**为什么不是实时的。**
Electron 里没东西
在运行中的窗口上改 vsync：
`setFrameRate` 只给离屏渲染、
`commandLine.removeSwitch`
够不到一个已在跑的 GPU 进程，
而重启 GPU 进程去重读它的 flags
会丢游戏持有的每个 WebGL context。
一个把页面封在显示器刷新率的
实时 "vsync" 被否决：
它匹配速率、
却不匹配刷新的相位，
于是它 judder、
且默认开时
那会是每个玩家得到的。
重启是安全的、
因为 Options 只从菜单可达。
一个 AppImage 重启
`APPIMAGE`
而非 `execPath`，
后者坐在它自己的 squashfs 挂载里。

一个玩家为什么会关它：
一个 vsync 的页面
至少比硬件指针落后一个刷新。
关掉后页面把自己封在
**300 fps**，
而那个数是**我们的**。

Chromium 没有
"不封顶、但不快于 N" 的开关，
于是 [`src/render/frameCap.ts`](../../src/render/frameCap.ts)
补丁 `requestAnimationFrame` 自己。
这样页面里每个循环和 poll
都看见一块 300 Hz 显示器、
且没有调用点得记住上限。
里面的坑花了一次跑：
限关闭时，
**一个什么都不画的真实帧
后面跟一次约 16 ms 的暂停**。
一个轮询真实帧直到一份到期的上限
因此把一局按在约 110 fps。
这个上限改为睡在计时器上，
而它要的每个真实帧跑批次。
Echo Isles 上
1280×720 窗口实测：
vsync 开 144 fps、
不封顶约 530、
封顶 301。

准星和着色的悬停手
出于同一理由是真实 `cursor:` 图像
（`mapViewer.ts` 的
`overlayCursor`）。
一个挪到指针的 DOM 元素
在任何帧率都拖它一两帧。
脉动是 8 张烘焙帧
按墙上时钟步进，
而 Chromium 重读一个变了的
`cursor:` 而鼠标不动。

**被携带物品**是例外、
刻意是 DOM  again
（`updateCarriedItem` /
`placeCarriedItem`、
在 pointermove 和帧上都挪）。
作为一张合成 cursor 图
它不拖，
但每次在物品上右键
都建一张新 canvas
加它十来个边缘裁切、
并把它们写进 `<body>` 上
一个自定义属性
—— 一次全文档 style 重算
—— 而拾取可见地顿。
准星和手被烘焙一次并复用，
于是它们不付那个。

Chromium 拒绝任何
超过 32 px 且
其 rect 伸出视口的 cursor、
并挪到清单下一项，
而底部物品栏行
坐在离底边约 5 px。
于是 `cursorImageValue`
在图像和它的 ≤32 px 孪生之间
列出 **EDGE CROPS**、
每侧相隔 8 px。
近边时 cursor 看着被裁、
而非缩小
（63×53 → 45 → 37 → 29 接近底部）。
普通手套（`cursorValue`）也过它：
身后只有那个孪生时，
手沿屏幕四条边从 40 px 掉到 32。
一个至多 48 px 的图像连角也有裁切，
于是缩小的孪生只会在更大的那个身上见到。
要量它，
用 Electron 的 `cursor-changed`
在一个**无框**窗口：
这台桌面上的一个带框测试窗口
藏掉约 25 px 的、
`innerHeight` 仍算进去的页面，
于是每个边缘读数
恰好错那么多。

## 4:3 Menus

**真实客户端做什么。**
对 1.30.4 自己核对过
（Wine 下跑、
以
`HKCU\Software\Blizzard Entertainment\Warcraft III\Video`
里设好的
`reswidth`/`resheight`
在 1920×1080 启动）：
主菜单和 Single Player Profiles 界面
填满**中间 1440×1080**、
其余是黑。
glue 从不被加宽
—— 它在它的 FDF
和 chrome 模型
被为之创作的 4:3 盒里画。
OpenWar3 默认反而把菜单
摊到窗口边缘，
而 `src/ui/widescreen.ts`
接下多出的宽
（议题 #151）。
这一行是回原版之路。
它**默认关**，
于是没人的菜单在他们底下变形。

真实客户端的第二个细节：
同一注册表键带
`fixedaspect`（0），
而附带的 `OptionsMenu.fdf`
有一行被注释掉的
`FixedAspectRatioCheckBox`
（"Disabled for 1.29,
needs some work"）、
带串 `COLON_FIXED_ASPECT_RATIO`。
没东西说那行本会定什么，
而这一行只定菜单，
于是这里的串是我们的
（`MENUS_4_3`、
"4:3 Menus"）。

**不是对局。**
对局保留舞台自己的宽高比
（`src/ui/stage.ts`），
那也是 1.30.4 对一局所做的。
开关两半在
`body.in-game` 设着时都退下：

- **盒**是 CSS：
  `body.menus-4x3:not(.in-game)`
  把 `#ui` 和 `#menubg`
  放进窗口能容的最大 4:3 盒、
  在黑上。
  这是一个比 4:3 窄的窗口
  本就已得的规则。
  它需要自己的一对长度，
  因为不在对局里、
  宽窗口上
  `--stage-w` 是 16:9 那个。
- **宽高比**是
  `windowAspect()`、
  它在开关开着时读盒的宽高比。
  `widescreen()` 问它，
  于是 chrome 拉伸、
  按钮宽度
  和 map-info nudges
  以它们的 4:3 值（无）出来、
  而没别的东西知道这行存在。

**实时。**
`applyVideoOptions`
调 `setFixedMenuAspect`。
那翻 class 并触发一次
`resize`，
因为 FDF 界面在 `resize` 上重排、
而一次 class 变化不触发。
于是勾这个框
重排玩家正看着的 Options 界面、
如 Gamma 预览自己。
F10 面板没有这样一行：
一局里没东西是菜单。

**它坐在哪。**
面板没高度留了，
于是这行**共享**
Vertical Sync 行、
站在下拉框列。
它的框锚在
`OcclusionBackdrop`
（内缩 0.012、
即下拉框自己的文字 inset、
向上 0.00275
—— Vertical Sync 框的顶、
它坐在其标签下 0.0185）。
它不锚在 Vertical Sync 框上、
因为两列之间的间隙
是一个标签的文字宽。

**4:3 下两个面板。**
chrome 在其被创作的宽时，
LAN 界面
（`BattlenetCustom` chrome）
和 Custom Game
（`SinglePlayerSkirmish`）
上右面板的左轨
**落在**左面板的右轨上。
[`src/render/menuScene.ts`](../../src/render/menuScene.ts)
的 `RIGHT_SQUEEZE_43`
在 4:3 把那些界面的右层
画在其宽的 0.975
（由 16:9 融回 1、
那里它们本就站开）。
该层是右锚的、
于是那把它的左边拉进来、
留几像素的缝。
值是我们的。
它在一个界面的 Death
与下一个的 Birth 之间变化，
于是从不在屏上跳。
Single Player 界面的档案名
反过来有同一问题：
它的 0.016 nudge
在 16:9 量出、
如今在 4:3 融到 0.002
（`NAME_NUDGE_43`）。

**加载和计分界面**
与菜单一起被加框、
出于开发者的决定
（两者都没对真实客户端核对）。
它们共享 `#loading-layer`、
在 `#ui` 之外
（docs/loading-screens.md），
于是规则在那层上、
且**不**门控在 `.in-game`：
一次加载横跨那个 class。
两张图都量自己的元素，
于是它们自己按 4:3 排版。
黑边是 canvas 自己的
`box-shadow`，
因为对局在一次加载下被建、
而 body 的黑在它后面、
且它得是 canvas 的、
因为它的 `hidden`
才是一张图立着的所说之物。

## 验证一次改动

`tools/tests/sim-options-test.cjs`
（由 `pnpm sim:test` 跑）
钉住 applier：
每档的数、
含来自一个更老或手工编辑 store 的
未知值回落到默认、
而非把垃圾串放进梯子
—— 且对最低设置预设，
钉住它设其表里每行、
降低但从不抬高分辨率、
不动 gamma、
只点名 Video 面板有的 key
配那些行实际提供的值、
够到 `?lowperf` 两道门、
且把一个旧的勾上的
Low Performance 框迁移一次。
这里别的每样都是可见的、
于是截它
—— 在启动导航前
把选项种进 `localStorage` 的
`?dev&map=EchoIsles&ai=easy`
就是整个测试。
