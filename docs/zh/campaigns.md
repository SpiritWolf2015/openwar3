# 战役（issue #101）

[English](../campaigns.md) | 简体中文

TFT 的战役界面，以及真正启动一章需要什么。在动 `src/data/campaigns.ts`、`src/ui/fdfCampaign.ts`
或 `src/main.ts` 的战役部分之前先读本文 —— 下面大部分内容 *无法* 从文件格式里猜出来。

## 战役定义放在哪里

一个文本文件描述全部内容：**`UI\CampaignStrings_exp.txt`**（War3x，本地化字符串由 War3xLocal
覆盖）。它在自己的头部注释里自我说明，而那段注释决定了几件否则本代码库只能自己发明的事：

| 键 | 含义 |
| --- | --- |
| `[Index] CampaignList` | 战役 SECTION（分区），按它们在屏幕上出现的顺序（"The order of these values is significant"，这些值的顺序是有意义的）。TFT 的列表在 RoC 战役原来的位置留了空槽 —— 跳过它们。 |
| `Header` / `Name` | 战役行的两行文字："Sentinels Campaign" / "Terror of the Tides"。 |
| `DefaultOpen=1` | 新玩家可选。TFT 开放 Sentinels 与 Bonus 战役；Alliance 与 Scourge 在它们之后解锁。 |
| `Background` | 一个 **war3skins.txt 的 KEY**，"processed using the expansion naming convention"（按资料片命名约定处理）—— `NightElfBackdrop` + `_V1` → `UI\Glues\SinglePlayer\NightElf_Exp\NightElf_Exp.mdl`。 |
| `BackgroundFog*` | 屏幕的雾：样式、`A,R,G,B`（0–255）、密度、起始、结束。 |
| `Cursor` | "Human = 0, Orc = 1, Undead = 2, Night Elf = 3" —— 屏幕戴上该种族的光标。 |
| `AmbientSound` | `AmbienceSounds.slk` 的一行；屏幕下循环的环境音，取代主菜单的风声。 |
| `MissionN="Header","Name","File"` | 一章。最多 128；"more than 15 will make a scrollbar appear"（放超过 15 个会出现滚动条）。 |
| `IntroCinematic` / `OpenCinematic` / `EndCinematic` | 同样形状；它们在列表中把各章括起来。 |

混乱之治（Reign of Chaos）同名的 `UI\CampaignStrings.txt` 是**更旧的格式**（没有
`CampaignList`；并列的 `TitleN`/`MissionN`/`FileN` 键；战役是 RoC 的 `CampaignMenu.fdf` 里硬编码的
frame）。我们只解析 TFT 文件 —— RoC 是留待以后的内容档（content profile）。

### 那个文件里的三个陷阱，都对照归档验证过

1. **带引号的字段里可以有逗号。** `Mission8="Chapter Seven, Part One",…` —— 天真地按逗号切分，
   它之后的每个字段都会错移一位。
2. **一行可以有第四个字段。** Bonus 战役的第二章（`…OrcX02.w3x",1`）—— 读掉并忽略，而不是去猜。
3. **不是每个 `MissionN` 都是地图。** Legacy of the Damned 的终章 "A Long Time Coming" 写的是
   `Doodads\Cinematic\ArthasIllidanFight\ArthasIllidanFight.mdl` —— 一个 MODEL，在引擎内播放。
   正是这一行让 `CampaignEntry.playable` 有了存在的理由。

`.mdl` → `.mdx`：数据里按 World Editor 的方式拼写模型，而归档里放的是编译后的形式。背景图也一样
（`loadCampaigns` 做这个替换）。

`pnpm campaign:test` 用真实归档检查以上全部。

## 屏幕

由游戏自己的 `UI\FrameDef\Glue\CampaignMenu.fdf` 构建（`src/ui/fdfCampaign.ts`）。

**它是唯一没有面板 chrome 的 glue 屏幕。** sprite 层的面板模型对游戏里其它每个屏幕都带一组
`<Screen> Birth/Stand/Death` —— MainMenu、SinglePlayer、SinglePlayerSkirmish、Options、整套
Battle.net —— **唯独这个没有**，因为参照版把屏幕边缘藏起来，让战役的 3D 场景填满整个画面。于是
`GlueScreenDef` 多了一个 `backdrop` 字段：带它的屏幕完全跳过 chrome 剪辑，`MenuScene.showBackdrop`
换掉 3D 模型、应用战役的雾，并把两个 sprite 层 viewport 归零。

**Birth 只在真正的切换时播放。** 战役屏幕不停地导航到它自己 —— 从章节列表返回、选中你已经在的
那个战役、两种模式在同一个 FDF 上每次重新挂载 —— 而 `showBackdrop` 在被要求显示已经立在那里的
背景时会立刻返回。没有这一点，上述每一次都会把整个 3D 场景猛地一拽，再在玩家从未离开的屏幕背后
重新拼装一遍。Birth 是一个场景 *抵达* 的方式；如果它已经在那儿，它就已经抵达了。只有不同战役的
模型才会拆掉旧的、birth 新的。

**Birth 是一次镜头移动，而镜头属于模型。** glue 模型的镜头带 `KCTR`/`KTTR`/`KCRL` 轨道 ——
NightElf_Exp 在它的 `Birth [6633..9933]` 里横扫视线并滚转，同时 Maiev 转身迎上 —— 所以
`frameCameras` 每帧按实例当前帧采样镜头，而不是读静态姿势。静态姿势是镜头 *结束* 的位置；只读它
会把整个镜头运动丢掉，让一个带 Birth 的模型看起来像没有 Birth。

那下面还压着两个陷阱，两者都产生同样的"没有动画"症状：

* **glue 场景里任何东西都不做剔除**（`neverCull`，`render/menuScene.ts`），而战役背景正是原因。
  mdx-m3-viewer 只 STEP 它能看见的实例 —— `Scene.update` 跳过视锥外的网格单元，
  `ModelInstance.update` 是 `if (rendered && isVisible(camera)) { render; updateAnimations }` ——
  所以一个出画的实例不只是不被绘制，它的 CLIP 会停。在这里这就是 DEADLOCK：背景自己的动画正是
  *移动镜头* 的东西，所以扫镜一旦把布景推出画面，剪辑就停下，再也回不来。洛丹伦的天灾（Scourge
  of Lordaeron）是它暴露的地方 —— 它的 Birth 把视线上仰进洛丹伦的城门，在 2.7 秒扫镜走到
  1.7 秒时 BROAD 阶段把它丢掉了（`testCell` 在 z=0 读视锥平面，所以镜头俯仰足够大时其中一个平面
  近乎水平，无论单元多大，它的每个角都"在后面"）。于是战役画面冻在拱门内侧的黑色上，章节列表印在
  上面。两道门一次性为全部四个场景打开：单元永远可见，每个实例都给一个谁都不可能在外的包围球。
* **卡住的那一帧不能让剪辑快进。** 构建屏幕会阻塞主线程，之后的第一帧把整段卡顿作为自己的 `dt`
  带来。直接喂给动画时钟，一次 3.3 秒的卡顿会把 3.3 秒的 Birth 一步走完。场景的 step 被钳制
  （`MAX_STEP_MS`）。
* **交给 `Stand` 的交接是盯着看的，不是定时的。** step 被钳制后，剪辑比墙钟时间落后卡顿那么久，
  所以 `setTimeout(birthLength)` 会把抵达过程截断。`settleBackdrop` 在 Birth 最后一个关键帧到达的
  那一帧切换。

**换场景要穿过黑场**，两个方向都如此：从菜单自己的 Icecrown 进入战役屏幕、从一个战役的布景到
另一个，以及从背景退回菜单 —— 那是同一刀的反向（`FADE_MS` 在 `ui/glue.ts`）。其它每个 glue 过渡
都由面板 chrome 滑出再滑回承载，后面的 3D 背景不动；战役屏幕没有 chrome，所以那里的一次切换是
一整个世界切到另一个，接缝处没有任何遮盖。重新进入 *同一个* 背景不算切换，不能闪一下。

黑场**只在旧屏幕走掉之后**才落下 —— 在 chrome 的 Death 剪辑和它按钮的淡出之后，那些是游戏自己的
动画，本就该在画面里。先淡出会让点击 Campaign 看起来像瞬间硬切。新场景一存在它就抬起，好让背景的
Birth 在画面里播放，而不是在遮盖背后。

背景的镜头**按作者所写使用**，只有一处修正：它严格框住 4:3 屏幕（Maiev 的废墟在边缘之外什么都没
画），所以更宽的 viewport 保留作者设定的 HORIZONTAL 范围，为此让出高度。把那个垂直 FOV 原样喂给
16:9，你会看见从未搭过的场景 —— 一侧一道黑色虚空。

### 调背景的镜头和雾（issue #105）

主菜单场景从 issue #54 起就有屏幕上的滑块，战役背景共用它们：用 **`?menudebug`** 启动（例如
`http://localhost:5173/?dev&menudebug`），左上角的面板驱动当前挂着的那个 3D 场景。在战役屏幕上
它的标题是 "Campaign backdrop — NightElf_Exp"，并且**只带 camera + fog**，因为这个屏幕没有
sprite 层 chrome 可作参照。"Log values" 打印本次会话碰过的每个背景，每个模型路径一行。

版本档不必点穿菜单就能到：**`?dev&edition=roc`**（`src/dev/devBoot.ts`），在安装门之前设置，因为
切换会重定向每张对象表（`docs/editions.md`）。一个 LOCKED 战役的背景从全新档案仍然到不了 ——
它的场景只在那个战役被选中后才挂起 —— 所以要看到它，要么玩到解锁，要么手动设置进度（localStorage
里的 `openwar3.campaigns.<profile>`，`data/campaignProgress.ts`）。曾试过在 debug 标志后面把它们
全解锁，又撤掉了：调参标志不该决定一个档案完成了什么。

镜头滑块是 dolly、pan X/Y、FOV ×，以及 —— 因为 pan 和 zoom 生不出它们 —— 三个用游戏自己词汇
说的 **orbit** 角（`docs/camera.md`）：**rotation**（绕世界 Z 的 yaw）、**angle of attack**（绕镜头
右轴的 pitch，正值抬高视线）和 **roll**（up 向量绕视线方向旋转，于是画面自转而不改变取景）。它们让
视线绕 MODEL 自己的镜头 target 转，这正是 WC3 镜头设置所描述的 —— 绕一个 target 的角度，不是
自由飞行的眼睛。主菜单那一块带完全相同的三个。

**现在什么都不再烘焙，滑块只是用来看的。** 一个背景按 0.6 × 其 field 渲染模型自己的镜头、其战役的
`BackgroundFog*` 原样、以及模型自己的灯光，这是真实客户端的 Direct3D 追踪显示它所做的
（`docs/lighting.md`）。本节曾描述的、按模型拟合的镜头/雾/调色表已经没了：雾看起来像是把布景埋了，
只是因为底下的灯光错了。每个背景 MODEL 仍留一块（`BackdropTuning`），所以切换战役会重新绑定滑块，
各自保留你留在它上面的值。

### 角落的 logo —— 目前关闭

**应要求被抑制**（`src/ui/fdfCampaign.ts` 的 `SCENE_SPRITES` 把这个 frame 列在此屏幕不绘制的那些
里）。参照版是戴着它的，所以这是刻意偏离而非缺口；把它带回来需要做的在下面。画它的代码已从
`src/` 删掉，所以这段里的常量是它曾用值的记录，不是要去查的名字：把 `WarCraftIIILogo` 从那个列表
里去掉，重新给 mount 一个 `sprites` 映射，并在 `buildCampaignRoot` 里应用尺寸和锚点：

```
const LOGO_W = 0.2235, LOGO_H = 0.1115;  // the CampaignLogo model's own extent, a 2:1 box
const LOGO_INSET = -0.012;               // TOPRIGHT of CampaignMenu, both axes
const LOGO_ART_TFT = "ReplaceableTextures\\WorldEditUI\\WarcraftIIIFTLogo.blp";
const LOGO_ART_ROC = "UI\\Glues\\SinglePlayer\\CampaignWarCraftIIILogo\\WarcraftIII-logo-alpha.blp";
```

`CampaignMenu.fdf` 把 `WarCraftIIILogo` 声明为一个既无 art 也无 size 的 SPRITE —— 引擎交给它一个
MODEL，`war3skins.txt` 的 `CampaignLogo`。那一个 frame 里有两个陷阱：

1. **`CampaignLogo` 是唯一没有 `_V1` 双胞胎的 skin key**，所以解析背景用的资料片命名约定在这里无物
   可解析，表里只给出 RoC 时代的模型，其贴图是混乱之治的 logo。冰封王座的美术反而挂在 *主菜单*
   的键下：`MainMenuLogo_V1` → `WarCraftIIILogo_exp.mdx` →
   `ReplaceableTextures\WorldEditUI\WarcraftIIIFTLogo.blp`。TFT 的战役屏幕戴的是资料片 logo，所以
   安装里有它时我们就用那张贴图。
2. **FDF 的 `SetPoint TOPRIGHT … 0.08, 0.04` 属于模型，不属于 art。** glue 模型是一个场景，其
   art 在远大于它的作者设定范围内部某处，那些偏移把范围推离角落，好让 art 落在角上。我们画的是
   填满整个盒子的平面贴图，照搬它们会把 LOGO 推出屏幕 —— 它必须锚在角落*内侧*（上面的
   `LOGO_INSET` 值）。

**行从哪来。** TFT 的 `CampaignMenu.fdf` 根本不声明行：它丢掉了 RoC 十四个手写的
`MissionNFrame`，改成运行时列表（内容全是一根滚动条的 `CampaignListBox.fdf`），好让自定义战役能带
128 个任务。原版 TFT 战役最多 14 个，所以没有滚动，而我们用来建行的几何是 **RoC 自己的**，出自
同一文件早一个版本：一行小标题、下面灰色的名字、以及挂在它左边的一个
`CampaignArrowButtonTemplate`（对不是可玩地图的行是 `CampaignCameraButtonTemplate`）—— 堆栈逐行
串接。是串接，不是算出来的偏移：一行的高度就是它文本的高度，而只有链才知道它，不必测量。

**但列表是 CENTRED 的，链从它的中间往两边走**，这是对文件的修正而非照抄。RoC 把 BOTTOM 行锚在
Back 按钮上方，让上面每一行都挂在下面一行之上 —— 对永远十四行的列表完全正确，对我们错，因为
未到达的行不再绘制（见上）：档案玩下去时变化的是列表的 LENGTH，而端部锚定的列表会随之在屏幕上
上下走。钉住 MIDDLE 是唯一不动的锚 —— 全新档案的两个战役和天灾的十五章是同样居中的同一列，
一章完成后新增的行一半落在上面一半落在下面，而不是把整列推走。两个列表共用它，所以进入战役
不会让列跳一下。

**它所居中的高度是算出来的，不是量出来的**，而这正是让它保持声明式的原因。单行 TEXT frame 恰好
等于它自己的字号、没有行距（引擎的 shrink-wrap —— `ui/fdf/layout.ts` 用 OptionsMenu.fdf 的两条
并行链证实了它），所以一行是 `headerFont + nameFont`，从一行顶到下一行顶的步长是
`headerFont + pitch`，即链自己的链节。`listSpan()` 就是这两个，第一行锚在 `LIST_CENTRE` 之上
它的半程处。在 1600×900 的运行屏幕上核对过：十五章量得 92→808 px，四个战役 296→604，两者都
精确居中在 450，最长的一列离 Back 按钮顶部（825）还留 17。

**而一行的高度是它的 TYPE SIZE，这就是行为什么自带字号。** 链在每行要求的高度上加固定 pitch，
所以字号决定一个战役到底放不放得进屏幕。Legacy of the Damned 把它定死了 —— 14 章加 2 段过场、
16 行，游戏里最长 —— 按模板自己的字号（标题上 `StandardSmallTextTemplate` 0.011，名字上
`StandardTitleTextTemplate` 0.015）它最上面三行跑出了屏幕上沿。于是行统一小一档（章节
0.0095 / 0.0125，四个战役行 0.0105 / 0.0135，它们从不拥挤）。参照版不会遇上这问题，因为它
*会滚动*：`CampaignListBox.fdf`，而索引说清了它何时介入 —— "putting more than 15 will make a
scrollbar appear to see the rest"（放超过 15 个会出现滚动条来看剩下的）。在那个列表框做出来之前，
是字号腾出了空间，超过 16 行的任何战役都需要滚动条而不是更小的字。

**底部居中的标题必须在 BUILD 时交出去。** `MissionName` 和 `MissionNameHeader` 没声明 `Width`
—— 引擎把 TEXT frame 自动缩放到它的字符串 —— 所以布局测量它能看见的任何文字，而 FDF 给它的是
`EMPTY_STRING`。事后用 `setText` 写进去，"Legacy of the Damned" 落进一个按"什么都没有"量出来的
盒子里，渲染成一列单字。它走 mount 上的 `textOverrides`，那才是测量那一遍真正读的输入。

一个 FDF 上两种模式，与参照版一致：战役列表，然后那个战役的章节。`CampaignSelectFrame` 和
`MissionSelectFrame` 都保持挂载（RoC 的 glue 脚本隐藏的是单独的行，从不隐藏两个容器），所以
logo、难度框和底部居中标题在两种模式下都属于屏幕。

## 进度与难度

WC3 把战役进度存在 PROFILE 里（"Each profile will hold information for your campaign progress"
—— GlobalStrings `PROFILE_MESSAGE`），我们也一样（issue #80）：`src/data/campaignProgress.ts` 的
两个键都由 `profileKey`（`src/data/profiles.ts`）按在玩的档案加后缀，删掉那个档案会连带删掉它们。
档案内部用的是游戏的规则：第 N 章完成后开放第 N+1 章，一个战役在列表顺序里前一个完成后开放。

"完成"用的是地图自己的说法：`RemovePlayer(p, PLAYER_GAME_RESULT_VICTORY)`，`CustomVictoryBJ` 在
显示任何东西之前调用它 —— 以 `MapViewerScene.onLocalVictory` 浮出。

**锁住的东西根本不在屏幕上。** 这个档案还没开放的战役、还没到达的章节不是灰掉的行 —— 它们不被
构建，屏幕也没有给它们的占位：全新冰封王座档案的战役列表就是 Sentinels 和 Bonus 战役，全新混乱
之治档案是 Prologue 和 Human 战役，而每个章节列表是玩过的章加下一章。参照版就是这么做的，这也
正是扣住一个战役的意义 —— 一个仍写着 "Legacy of the Damned" 的锁住行会点名屏幕正在藏的东西。
屏幕据以构建的两个列表是 `openCampaigns` 和 `openRows`（`src/data/campaignProgress.ts`）；
**因此行索引是 SCREEN 上的一个位置，不是 `campaigns` 或 `campaignRows` 里的位置**，所以每行自带
它所代表的东西（`CampaignRow.mission`，过场为 −1），而不是从列表里反数出来。
`tools/tests/campaign-progress-test.cjs` 用一个桩档案存储把解锁链和逐渐变长的章节列表都钉住。

战役自己的过场不是章节，也不像章节那样被门槛挡住：Intro 和 Open 从前面把战役括起来，第一次访问
就列出（你可以在玩第一章之前看 "The Awakening"，也可以不看），而 End 是它最后一句，最后一章完成
时才出现。一个过场行在安装和浏览器支持时会 PLAY 它的片子（见下文 *Cinematics*），在不支持时
列出但不可用。

## 过场动画

过场行的第三个字段命名一个 MOVIE（`OpenCinematic="Cinematic","The Awakening","IntroX"`），而
1.30.4 为它发三个文件，都以该字段命名：

| 文件 | 是什么 |
|---|---|
| `Movies\<name>.avi` | RIFF AVI 里的 **VP9** 视频，800×368、24 fps，**无声音**（ffprobe：单流，`VP90`） |
| `Movies\Audio\<name>.mp3` | 整条音轨 —— 配乐、人声和音效 |
| `Movies\Captions\<name>.srt` | 台词，在 Options → Sound → **Subtitles** 打开时显示 |

`src/video/avi.ts` 解复用 AVI（只取第一个视频流的帧块；EMPTY 块是丢帧但仍占它的 tick）并读取
SRT；`src/ui/moviePlayer.ts` 把帧交给浏览器自己的 VP9 解码器（WebCodecs `VideoDecoder`），在
SOUNDTRACK 的时钟走到它时把每帧画到 canvas 上（mp3 是主时钟，和电影的声音一样），并把字幕放进
游戏自己的 `UI\FrameDef\Glue\MovieScreen.fdf` 的 "Caption" frame。什么都没有随包发布。
`tools/tests/video-avi-test.cjs` 用安装里的 IntroX 钉住容器和字幕。

- **主动要求的软件解码。** Chrome 的默认路径把片子交给 GPU 的 VP9 解码器，在 libvpx 能从头播到尾
  的机器上它约 25 帧后放弃（"EncodingError: Decoding error."）；`hardwareAcceleration:
  "prefer-software"` —— 800×368 的片子对 CPU 不算什么。
- **两个方向都穿黑场**（我们的，开发者的决定）：第一帧之前，屏幕在版本档切换的
  `WORLD_FADE_MS` 上淡出；跳过或片子结束时，画面与音轨一起淡下，然后黑场才从章节列表上抬起。
  菜单主题和战役环境音在片子期间停下，之后回来。
- **跳过**是 Escape、Space 或左键点击（开发者的三个）。黑场抬起之前按键被吞掉，所以底下的屏幕
  不会把 Escape 听成 Back。
- **音量**用 Sound 滑块的（我们的）：片子既是配乐也是对话和音效。
- **播放不了的地方**，行保持不可用：MPQ 时代安装把电影存为 `Movies\<name>.mpq` —— 暴雪 `BLZ0`
  fourcc 下的 MPEG-4 Part 2 AVI，没有浏览器能解码 —— 而没有 WebCodecs 的浏览器没有解码器。
  `movieAvailable` 只问一次文件的 NAME 和浏览器的 codec 支持，因为每部片子几十 MB，而这个问题
  是对整个战役列表问的。Legacy of the Damned 的 "A Long Time Coming" 命名的是 MODEL 而不是电影，
  保持不可用。

屏幕在进入一章的来回里也 REMEMBER 它的战役，而它底下的档案可能在此期间变掉（Single Player
屏幕切换档案）。`openCampaignScreen` 用当前在玩的档案重新核对记住的战役，落回第一个 —— 它总是
开放的。

**难度不是摆设。** 屏幕的下拉框经 `MeleeConfig.difficulty` → `GetGameDifficulty` 到达地图
（common.j：EASY 0 / NORMAL 1 / HARD 2 / INSANE 3）。Terror of the Tides 直接按它门控三波，而
blizzard.j 的 "Reduce Difficulty" 经 `SetGameDifficulty` 把它写回去。

## 启动一章

战役地图住在**归档里**（War3x/War3xLocal 的 `Maps\FrozenThrone\Campaign\*.w3x`），不在 Custom
Game 屏幕浏览的安装 `Maps\` 文件夹里 —— 所以字节来自 VFS，`startGame` 收 `File | Uint8Array`。
从那里起就是普通的自定义地图路径：地图没有 melee 标记，所以由它自己的触发器把任务搭起来。

`.w3n` 战役归档（打包成单个文件的自定义战役）是另一回事，**尚未**实现 —— 原版战役作为 MPQ 里的
散装地图发布，MPQ 时代安装里唯一的 `.w3n` 是 War3x 的 `DemoCampaign.w3n`。

为了 DRIVE 一章 —— 通过 dev boot 的 `?map=` 到不了章节，它的 manifest 列的是安装的 `Maps\`
文件夹而不是归档 —— 有 `?dev&chapter=NightElfX01`（`&difficulty=easy|normal|hard`）。它拿名字
到战役索引里解析，并在 `campaignConfig` 上启动该章，与战役屏幕所做的完全一致。见
`src/dev/devBoot.ts`。

**ESC 跳过开场过场**，与游戏里一样 —— 引擎在界面隐藏期间为本地玩家抛出
`EVENT_PLAYER_END_CINEMATIC`，剩下的由该章自己的 `Intro Skipped` 触发器做。过场到底能不能跳由
地图决定（`gg_trg_Intro_Skipped` 创建时是禁用的），所以这是一行引擎、一大堆地图。见
[`docs/triggers.md`](../triggers.md) §7.24。

**……而且屏幕在它落地之前就熄灭。** 一次 skip 所做的事很暴烈：混乱之治的第一张人类章节把
Arthas 和四个步兵传送到终点位置、移走村民、重置天空并切镜头，全在一个动作里 —— 而且与 TFT 的
暗夜精灵章节不同，它没有自己的淡出（`Trig_Intro_Cancel_Actions` 对
`Trig_Intro_Skipped_Actions`）。落在活帧上就是硬切到另一个场景，所以 ESC 现在先把屏幕淡到黑，
在 FULL BLACK 时触发事件，再从那里淡上来（`MapViewerScene.beginCinematicSkip`）。

关于它有三点值得记住：

* **遮盖不是 cine filter。** 地图的淡出是脚本的（`DisplayCineFilter`，画在世界之上、界面之下，
  因为地图自己把界面关了）；这个是引擎的，也盖住界面，因为 skip 落在黑场上，而控制台正是在那里
  回来 —— 任何没被盖住的东西会在暗屏幕上以全亮度突然出现。它们还必须能同时跑：一章在 skip 时
  淡出的，从按键那一刻开始淡出，也就是在这个*底下*，而我们的从上面撤走时露出的正是它的黑，
  而不是一闪的世界。
* **地图不会回应的按键不遮盖。** `Interpreter.playerEventAnswered` 先问有没有任何 ENABLED 触发器
  注册了该事件 —— 一章只在一段过场期间启用它的 skip 触发器 —— 否则 ESC 会把屏幕黑掉一秒四分之一
  而什么都没变。
* **时序是我们的**（0.5 秒出、黑场 0.25 秒的停顿、0.5 秒回）。安装里没有任何东西描述引擎侧的
  skip 淡出；0.5 秒是每个战役章节自己的 skip 触发器淡入所用的
  （`CinematicFadeBJ(…, 0.50, …)`），所以两者都做时读起来像一个动作。

### 第一张章节发现的两个引擎 bug

两者在真正启动一张战役地图之前都看不见，而且都属于让地图*看起来坏了*而不是抛错的那种：

1. **doodad 对象表有两种布局。** `war3map.w3d` 的 modifications 带一个可选的 level/data-pointer
   对；mdx-m3-viewer 对 w3d/w3a/w3q 硬编码"有"。这对 w3a（捆绑地图 43/43）和 w3q（15/15）
   成立，但 44 个 `w3d` 文件里只有 12 个带它 —— Bonus 战役的，暴雪最后写的那批地图。另外 32 个
   抛 "unknown variable type" 并把整个地图加载带崩。现在按文件逐个检测
   （`patches/mdx-m3-viewer@5.12.0.patch`）。
2. **触发器 QUEUE 内部的 wait 被丢掉了。** blizzard.j 的 `QueuedTriggerAttemptExec` 通过在 `if`
   内部调用 `TriggerExecuteBJ(...)` 来跑队列 —— 一个表达式，JavaScript 无法在此挂起。于是每个
   排队的触发器都死在它的第一个 `TriggerSleepAction`。战役过场*正是*排队的触发器：第一章淡到
   黑、排队它的续篇、然后永远黑着。解释器现在把这类回调的余下部分接为自己的线程（`runSync`）；
   conditions 和 filters 保持严格行为，因为 WC3 同样禁止在那里 wait。

## 可破坏物是 widget，不是布景

第一章用一座 Elven Gate 封住它的开场路径，而当时没办法攻击它 —— 可破坏物只是地图几何、一份
寻路占地和一个 JASS handle，没有可消耗的生命、没有可站在旁边的身体、也没有武器能匹配的身份。
它现在是 sim UNIT（`RtsController.addDestructible`），WC3 也是这么看的：destructable 和 unit 往上一
层在 `CWidget` 相遇。三件事让它成为可破坏物而不是 unit —— `neutralPassive`（于是谁都不会
AUTO-acquire 一个箱子）、`targetKey`（它的 `targType`，与武器的 Targets Allowed 匹配）、以及没有
自己的身体（doodad 那一遍已经画过它了）。

数据决定是哪些，而且毫不含糊：

| `DestructableData` | 在这里意味着什么 |
| --- | --- |
| `selectable` | 点击能不能选中它 —— 地图成百上千铺下的隐形平台上是 0。**混乱之治表的全部 129 行都是 0**，连门也是，所以一场 RoC 对局改问 `Custom_V1` 里同 id 的行（issue #226：Exodus of the Horde 的门） |
| `targType` | 武器目标类别。`debris`（77 类）和 `wall`（15）可攻击；**每个**近战单位的 Targets Allowed 都是 `ground,structure,debris,item,ward`。`bridge`（100）和 `decoration`（28）不在任何人的列表里 |
| `HP` / `radius` | 生命，以及单位要站开距离的碰撞体 |
| `armor` | 被击中的 MATERIAL（Wood/Stone/Flesh）—— 是撞击 SOUND，不是伤害类别。伤害表里没有 destructable 行，所以一击不打折地落下 |
| `portraitmodel` | 选择面板显示的半身像；doodad 自己的模型是地形的一块 |

Rise of the Naga 用这种方式播种它 2698 个可破坏物里的 17 个（其余 2502 棵是树，有自己的采集
路径，以及布景）。

**生命在两个方向上都过桥。** sim 在门被击中时把记录的 `life` 往下推，而脚本自己的
`SetDestructableLife` / `DestructableRestoreLife` / `KillDestructable` 推 sim 单位的 hp —— 这一章
开场就把门敲到五分之一（`SetDestructableLife(gg_dest_LTe1_1140, 0.20 * life)`），没有这个玩家
要面对全部 500。死亡沿同一个 `killDestructible` 回到外面，也就是触发器走的那个，所以被斧子
劈开的门与 `ModifyGateBJ` 打开的一模一样：death clip 停在最后一帧，碰撞体降到 `pathTexDeath`
保留的两根柱子上。

两个陷阱，都是做出来才发现的：

1. **在 `setPlacedOrder` 之后播种。** 那个调用把 sim id 1..N 预留给 `.doo` 自己的单位并把计数器
   重置到它们之上。先播种会把 1–14 号 id 给可破坏物，然后已放置单位又拿回同样的 id —— 一座门
   悄悄变成了 Watcher。
2. **身体要晚挂。** 寻路一确定就创建 sim 单位；viewer 在那之后才构建它的 3905 个 doodad 实例。
   用 null 身体播种让每座门都可下令但不可*点击*，因为 picking 走的是 Entry 列表，而 Entry 正是
   身体买来的东西。它按帧重试，与脚本生成的单位用的是同一种晚挂。

`pnpm sim:test` 钉住这些规则（`tools/tests/sim-destructible-test.cjs`）。

## 一章不是遭遇战

战役路径从 Custom Game 屏幕继承来、却本不该继承的四件事，都在 `campaignConfig` / `beginMatch`：

**它以 BLACK 开场。** `fog: "explored"` 是大厅图方便的默认值；从没有战役地图把地形直接交给你。
这不止是观感 —— 章节自己的脚本才是把遮罩拨开的东西，Rise of the Naga 的开场甚至在过场被跳过时
把地图擦回 `FOG_OF_WAR_MASKED`，这只有对一张从未被探索过的地图才说得通。

**各方有 NAMES。** 战役地图在它的 w3i 玩家记录里给每个出场的玩家命名 —— "Watchers"、
"Illidan's Naga"、"Illidan's Servitors"、"Ferocious Beasts"、"Wild Mur'guls"、
"Night Elf Villagers"、"Prisoners"、"Illidan" —— 而 WC3 在悬停敌人时打印的正是它。它们是地图
自己 `war3map.wts` 的 TRIGSTR 键，在 `parseMapInfo` 里解析并沿 `PlayerSlot.name` →
`SlotConfig.name` → 悬停 tooltip 传递。只有地图没命名的槽位才落回 "Computer (Normal)"。

**……包括大厅里没有座位的那些方。** w3i 玩家 TYPE 是 1 user / 2 computer / **3 neutral / 4
rescuable**，而 `parseMapInfo` 只留了前两个 —— 它下游的一切都是关于大厅 ROWS 的问题，而中立
玩家没有行（真实客户端也不给 "Prisoners" 显示行）。但它们是玩家：拥有单位、持有一个颜色、坐在
地图某个 force 里，而且地图给它们起了名。Rise of the Naga 派出三个 —— Watchers 的追踪者（1）、
Night Elf Villagers（2）和 Prisoners（9）—— 于是你被派去救的村民、被派去放的笼中囚犯都悬停成
光秃秃的 "Player 3" / "Player 10"，而地图上每个敌对方都读着自己的名字。它们现在作为
`MapInfo.neutralPlayers` 随槽位同行，并以 MAP 给它们的 controller 追加到对局的
`MeleeConfig.slots` 里，这也让 `applyLobby` 不会把 `MAP_CONTROL_USER` 盖到章节自己的 `config()`
刚跑过的 `SetPlayerController(p, MAP_CONTROL_NEUTRAL)` 上。

**而玩家的颜色是 MAP 的。** 第一章把 Maiev 的槽 0 重新着色为 `PLAYER_COLOR_BLUE`；HUD 半身像
之前把 owner 的 SLOT 传给 `setTeamColor`，于是在蓝色单位上显示一个红色半身像。凡给队伍着色艺术
上色的都问 `RtsController.playerColor(owner)` —— 单位问了，半身像和建造幽灵没问。

**它由 CAMPAIGN 命名，不是地图。** 任务日志的标题读成 `NightElfX01`，而这不是解析上的 bug：
地图自己的 w3i 名是 `TRIGSTR_003`，其 `war3map.wts` 的第 3 串就是字面文本 "NightElfX01"。
一章由战役索引命名（"Chapter One" / "Rise of the Naga"），所以战役启动处声明它
（`MeleeConfig.mapName`）。

## 队伍不是同盟，同盟也不是共享视野

与你结盟的每一方从开场第一帧就点亮了第一章自己的角落：Watchers 的追踪者、Night Elf Villagers
和 Prisoners 各自坐在一片已探索的地面上，小地图上有它们的点，而玩家还没走过这张地图。两个
独立的成因，以及两者中同一个错误步骤 —— 把 TEAM 当成视野共享组。

**force 的 flags 说明它授予什么**，而 World Editor 通过把它们编译进 `InitCustomTeams` 证明了这个
映射。逐 force 读过战役地图：flags `1` 只发出 `SetPlayerAllianceStateAllyBJ`（NightElfX01、
OrcX01、NightElfX05）；`8` 只发出 `SetPlayerAllianceStateVisionBJ`（NightElfX07 的第三个
force）；`9` 两者都发；`57`/`59` 加上 `…ControlBJ` 和 allied victory；`0` 什么也不发
（NightElfX06 的第一个 force —— 五个成员、彼此之间没有任何约定）。所以 `0x01` allied、
`0x02` allied victory、`0x08` shared vision、`0x10`/`0x20` shared (advanced) control。第一章的
两个 force 是 **1**：结盟，而你仍然得自己去看。播种现在采纳那些授予
（`MapInfo.ForceGrants` → `MeleeConfig.forces` → `AllianceTable.seedFromTeams`）；melee 大厅不
声明 force，保留自己的承诺：盟友结盟并共享视野。

**而一个 viewpoint 自己的单位是它 OWN 的那些。** `revealsFor` 在 `u.team === this.team` 上短路，
这在 melee 对局里与正确无法区分 —— 那里的盟友反正共享视野 —— 而一旦地图只与你结盟不共享就错了。
`fogHides`、`fogBlocksClick` 和小地图的点同理。你自己的单位永远揭示、永远被绘制、永远在小地图上；
别人的需要 `ALLIANCE_SHARED_VISION` 或者你自己的一双眼睛。（一个 TEAM-ONLY viewpoint ——
`player: -1`，为 creep 队铸造 —— 仍然指 team，因为它没有槽位可拥有任何东西。）

## 绿色是你拥有的

`UI\MiscData.txt` 的 `[SelectionCircle]` 块只定义三个颜色，没有第四个：

```
ColorFriend=255,0,255,0     // green
ColorNeutral=255,255,255,0  // yellow
ColorEnemy=255,255,0,0      // red
```

盟友不是你：它们的单位和建筑圈的是中立 **yellow**，与商店、小动物或金矿相同，也与地图当作中立
来扮演的每个玩家相同。我们之前读 `owner === local || team === teamOf(local)`，把整个结盟 force
涂成绿色 —— 这一章里那几乎是屏幕上的全部。颜色在同盟表那里挑
（`RtsController.ringAllegiance`），渲染器只是花掉它。

**一个放置的 AI 单位守住自己的地。** `Units\MiscGame.txt` 为 *unit* 而不是 creep 写明规则：
"After a unit has strayed 'GuardDistance' from where it started, that unit begins thinking about
heading back to its start position"（600，`MaxGuardDistance` 1000、`GuardReturnTime` 5 秒）。没有
它，一次自动获得的追击会 RATCHET —— 在 600 外杀掉什么、从新位置再获得、重复 —— 放置单位就
一路走过地图。所以 computer 玩家的单位只带守卫行为的 LEASH 那一半（`SimUnit.guarding`），别的
都不带：不睡、不扎营抱团、不给赏金 —— 那些是 Neutral Hostile 自己的。岗哨在 `holdWorld(false)`
释放世界时一次扫过固定下来，因为地图有好几种放下单位的方式（`.doo` 的收养、`CreateAllUnits`
内部的 `CreateUnit`、init 里的 `CreateNUnitsAtLoc`），而"地图搭完时它站的地方"覆盖了全部。任何
*命令*该单位的东西都清掉岗哨，而 ORDERED 的攻击永不被套上 —— 脚本化的攻击波是认真的。

**门按它的 `selcircsize` 被点中。** `radius` 是 "Elevation Sample Radius"（WorldEditStrings
`WESTRING_BEVAL_BRAD`），游戏里每座门都是 50；`selcircsize` 是 "Selection Size - Game"
（`WESTRING_BEVAL_BGSC`），全部 45 座门读 **512**，树 128、箱子 60。按 `radius` 定选择尺寸让
640 单位的 Elven Gate 只能在离中心一步之内点到。

## 写成生命 0 的门不是开着的门

`.doo` 的 `life` 字节是该类型 HP 的 PERCENT，0 通常意味着"放置时已死" —— 地图成百撒下的伐倒的
树和碎石。在门上它**不**是这个意思，而 `DestructableData` 指出是哪些类型：`canPlaceDead`
（"Editor - Can Place Dead"）在全部 27 种树上为 1，在全部 15 种墙、全部 100 种桥和**游戏里每座门**
上为 0。

在 97 张捆绑地图中，`canPlaceDead=0` 类型上的 life-0 记录有十八条，每一条都是门或门扇。
NightElfX07 定下了它们的含义：它的笼门 `gg_dest_DTg3_0739` 写成 life 0，而地图后来把它
OPEN ——

```
call SetDestructableLife( gg_dest_DTg3_0739, 0.00 )   // "Player Kills Paladin Guards"
```

—— 如果门一开始就开着，它不可能这么做。按死的读，Rise of the Naga 在 (384, -4352) 的竖向
Elven Gate 丢掉了它的血条和 `pathTexDeath` 保留的两根柱子之外的一切，而 doodad 那一遍照样在
路中间画一扇关着的门：一扇你看得见、打不到、还能走过去的门。所以不能被放置为死的类型永远不
是死的，并按满生命站立。（`pnpm sim:test` 钉住它。）

一个 *能* 被放置为死的类型也要画成死的，而那是渲染器的活不是 sim 的：viewer 的 doodad 那一遍
忽略 life 字节，把每个 doodad 都站立着构建。`MapViewerScene.poseDeadPlaced` 在每条此类记录的
模型和它的 canopy 覆盖流进来之后，把它的模型放到 `death` clip 的最后一帧 —— 树桩，因为树模型
没有自己的 "dead" clip —— 在它精确的位置上匹配。(4)LostTemple 在基地旁有 36 个。

## 船是能站的地方，海是能航的地方

第一章把 Illidan 放上一条船，结束它的港口过场：

```
call IssueTargetOrderBJ( udg_Illidan, "board", gg_unit_e000_0034 )
...
call TriggerRegisterUnitEvent( gg_trg_Ships_Sails, gg_unit_Eevi_0030, EVENT_UNIT_LOADED )
```

要让那段播出来，有三样东西必须存在，而当时一样都没有。

**货舱是同一套机制的两个成员。** 我们只有 Orc Burrow 的（`Abun`，仅工人，四个），没有别的。
`AbilityData.slk` 把两者都放在我们到处用来分派的 `code` 列下：`Abun` 是 "Cargo Hold (Burrow)"，
`Acar` 是运输船的 —— 别名 `Sch5` "Cargo Hold (Ship)"，每艘运输船（hbot/obot/nbot/etrs/ubot）
的 `Dataa1` = 10，而 Goblin Zeppelin 和空中驳船的 `Sch3` = 8。其它名为 "Cargo Hold" 的行*不是*
这个，被刻意排除：`Advc` 是 Devour，`Sch2`/`Amtc` 是 Meat Wagon 的尸体箱，`Aenc` 是金矿的
crew。地洞仍然只装工人；运输船装任何不是建筑、不是飞行器的地面单位（`Acar` targs：
`ground,friend,vuln,invu`）。乘客随载体同行 —— 一条把乘客落在岸上就开走的船，会把他们放回
上船的那个码头。

**"board" 是一个 order，而它漏到了 `follow`。** order 字符串是游戏自己的：`Slo3`/`Sloa` 带
`Order=load`，`Sdro`/`Adro` 带 `Order=unload`（NeutralAbilityFunc.txt）—— 那些在 CARRIER 上，
而 **`board`** 是乘客的，不出现在任何 ability 行。没被处理时它撞上通用目标 order 规则
（"not hostile → follow"），Illidan 就绕着船永远转圈。`Authority.cargoOrder` 现在收下全部三个，
并且要在 `castOrder` *之前*收，否则一条被命令 "load" 的船会被要求施放自己的 `Slo3`。

**运输船在 WATER 上寻路。** `movetype=float` 是标志，而寻路图已经带着答案的另一半：
`war3map.wpm` 的 `0x40` 位是 "no water"。在本章自己的 wpm（384×512）上数过：67,768 格是裸的
`0x40`（开阔陆地），46,304 格是 `0x0a` —— Unwalkable + Unbuildable 且 `0x40` CLEAR，就是海洋 ——
而 40,328 个 `0xce` / 12,516 个 `0xca` 是带 `0x40` 的 Unwalkable：悬崖，不是水，也没有船会
从上面驶过。所以地面单位问 "Unwalkable 清了吗?"，浮行的问 "NoWater 清了吗?"，在同一张网格上，
而浅滩（`0x00`）对两者都答是，与 WC3 完全一致。那就是 `src/sim/pathing.ts` 里的
`PathDomain`，贯穿 `findPath`/`smoothPath` 以及 mover 做的每次可走性测试。它还修好了出生：
`createScriptUnit` 把在阻塞格上创建的单位挪到最近的可容位置，问的是地面那个问题，于是港口
每一个 `CreateUnit(p, 'etrs', …)` 的船都被挪到了最近的沙滩上。

**而乘客不在那里供碰撞。** 货物坐在载体精确的位置上，所以分离那一遍把两者读成一个单位站在
另一个里面，在航程开头几百单位处把船推离航线。`resolveCollisions` 现在跳过 `isOffField` 说不在
场上的任何东西 —— 挖矿的农民和被吞的羊此前只是因为坐在建筑占地里才幸免。

`EVENT_UNIT_LOADED`（88，以及它的玩家孪生 51）由 sim 抛出，在 PASSENGER 上匹配 —— 地图自己的
注册定下了这点，因为它注册在 Illidan 上而不是船上 —— 并回答 `GetLoadedUnit` /
`GetTransportUnit`。`pnpm sim:test` 钉住整条路径（`tools/tests/sim-transport-test.cjs`）。

## 一只没有 "Attack" 的 creep 在挥它的 War Stomp

`Owlbear.mdx` —— Wildkin、Enraged Wildkin 和 **Berserk Wildkin**（`nowb`/`nowe`/`nowk`），第一章
在自己的支线任务过场里摆出它挥向一名 Watcher —— 按这个顺序编写它的攻击 clip：

```
"Attack Spell Slam" | "Attack Slam" | "Attack Slam -2"
```

没有朴素的 `"Attack"`，而选取器的最后兜底规则是"名字里 CONTAINS attack 的第一个序列" —— 于是
是 War Stomp。于是 Berserk Wildkin 每一击都播一次双臂砸地，一次也没用过它真正的两次 slam。

835 个单位模型里有 102 个没写朴素的攻击 clip，而修法按 token 的 MEAN 限定范围：`spell` clip 是
施法，而施法由 `seqNames` 上的 cast-tag 匹配器挑，不由挥击选取器挑 —— 与 `defend`（一个姿态）、
`swim`（一个我们从不进入的状态）和 `gold`/`lumber`（搬运姿势）已被排除在 carry-attack 列表外
是同一个道理。跑过每个单位模型，它只把恰好六个模型家族的挥击改掉 —— Owlbear、sasquatches、
furbolgs 和 jungle bear —— 各自从 `Attack Spell Slam` 改成 `Attack Slam`，别的一概不动。一个
*唯一*攻击 clip 是 spell 的施法者（Priest 的 `"Spell Attack"`，12 个模型）仍然落到它上面，因为
在那里它 IS 攻击。`pnpm sim:test` 用模型自己的序列列表钉住全部三种情况。

## ……而一张空白不在其中

下面那条规则有一个必须尊重的例外，而过场面板正是它咬人的地方。`CinematicPortraitCover`
—— 画在 3D 半身像 *之上* 的 frame —— 把 `EscMenuBlankBackground` 命名为它的背景，那解析到同一张
`blank-background.blp`：全零 alpha，以及（这正是区别）从头到尾单一平色。强制不透明后它变成
半身像上的一块黑板，每段过场里的每次通讯都对着空框播放。所以规则既读图也读 alpha：画出来的
美术（按钮面有 32–50+ 种不同颜色）画成不透明，单一平色的贴图原样留着 —— 什么都没有。

## 四张 alpha 通道死掉的按钮面

在暗夜精灵（和不死族）皮肤下，游戏内每个按钮 —— F10 菜单的、任务日志的 "Done" —— 都显示成
一道光秃秃的金色边框，世界从里面透出来。

美术在那儿，skin 表也指着它：`[NightElf] EscMenuButtonBackground =
UI\Widgets\EscMenu\NightElf\nightelf-options-button-background.blp`，一张画出来的 256×256、
50+ 种不同颜色。它的 **alpha 通道全为零**。整个安装里只有六个 BLP 这样解码，其中四个就是这些
按钮面（暗夜精灵 + 不死族，normal 与 pushed）；另外两个是 `ShadowBuildingNull.blp` 和
`blank-background.blp`，两者都 *本该* 不可见，分别用作阴影和"这一行不高亮"的标记。

Human 和 orc 把同一个键指向 alpha 活着的美术（191 平色 —— 参照截图里那块半透明石板色），所以
通道只要说了什么就照办。这里是它完全什么也没说、而游戏照样把它画出来的情形。于是一个 alpha
全为零的 UI 贴图被画成不透明 —— BLP 解码器的 `reviveDeadAlpha` 选项（`src/render/blputil.ts`），
由 FDF 渲染器请求（`src/ui/fdf/render.ts`）。它在 DECODE 时生效，因为 canvas 会预乘，等到背景
合成时颜色已经没了。从头到尾单一平色的贴图保持原样，于是空白高亮继续不可见，null 阴影也从来不
请求它。

## 完成一章：Continue 播下一章

WC3 没有"下一章"屏幕，也没有游戏运行时的引擎侧章节列表。一章以它自己的触发器指名后继、然后
宣告胜利而结束 —— Human01 的 `Next Level Run` 就是全部：

```
call SetNextLevelBJ( "Maps\\Campaign\\Human02.w3m" )
call CustomVictoryBJ( udg_AAAP_Arthas, true, true )
```

`SetNextLevelBJ` 只写一个 `Scripts\Blizzard.j` 全局（`bj_changeLevelMapName`），而
`CustomVictoryBJ` 弹出胜利对话框。**要紧的分支在 Continue 按钮里面**，在 `CustomVictoryOkBJ`
（那个按钮）和 `CustomVictorySkipBJ`（一章要求不弹框）里都是同样三行：

```
if (bj_changeLevelMapName == null) then
    call EndGame( bj_changeLevelShowScores )
else
    call ChangeLevel( bj_changeLevelMapName, bj_changeLevelShowScores )
endif
```

所以一张从不调用 `SetNextLevelBJ` 的 MELEE 地图经 `EndGame` 离开，而一章 CAMPAIGN 经
`ChangeLevel` 离开 —— 一个按钮背后两个不同 native，而 `ChangeLevel` 在这里是空操作。这就是
Continue 看起来什么都没做的原因：对话框关掉，玩家留在刚赢下的那章里。

这也是为什么战役里对话框两个按钮的措辞不同。melee 屏幕（`MeleeVictoryDialogBJ`）写
**Continue Game** / **Quit Game**；战役的（`CustomVictoryDialogBJ`）写 **Continue** /
**Quit Campaign** —— `GAMEOVER_CONTINUE` 和 `GAMEOVER_QUIT_MISSION`，不同的
`GlobalStrings.fdf` 键，读出来而不是重打。（后者是那个文件里的小陷阱之一：KEY 说 mission，
STRING 说 "Quit Campaign"。）

`ChangeLevel` 以 `MapViewerScene.onChangeLevel` 到达，在 `src/main.ts` 里被回答（`changeLevel`）：
对局按 End Game 拆它的方式拆掉（`endMatch`），从归档里读出被点名的地图，普通的章节路径启动它。
路径先在战役索引里查，而那次查找一次做三件事 —— 给加载屏幕它的 "Chapter Two / Blackrock & Roll"
（战役地图自己的 w3i 名就是文件名）、把玩家最终会退回的战役屏幕移到新章节的列表上、以及把 NEXT
章的胜利记到下一章头上。索引没点名的地图照样能玩，用它自己的文件名，什么都不完成。

这里不动进度：一章由 `RemovePlayer(p, PLAYER_GAME_RESULT_VICTORY)` 完成，那是
`CustomVictoryBJ` 在显示任何东西之前抛出的，而它已经是在战役屏幕上开放下一章的东西
（`data/campaignProgress.ts`）。Continue 和 Quit Mission 都在身后留下已记录的那一章；不同的只是
接下来发生什么。

## 英雄会带过去：game cache

一章战役是一张独立地图、一个独立世界，所以两者之间唯一能旅行的东西就是脚本写下来的东西。
WC3 的机制是 **game cache**，而 `Scripts\common.j` 在创建它的 native 上方注释里说明它住在哪：

```
// Creates a new or reads in an existing game cache file stored
// in the current campaign profile dir
native  InitGameCache    takes string campaignFile returns gamecache
```

所以 cache 是一个 FILE，而且属于一个 **profile**。两半在这里都是真的
（[`src/data/gameCache.ts`](../../src/data/gameCache.ts)）：存储是 `profileKey` 下的
`openwar3.gamecache`，列在 profiles.ts 的 `PROFILE_OWNED` 里，于是同一安装上的两个玩家有两条
各带自己英雄、等级、经验和腰带的战役 —— 而删掉一个档案会连带它的 caches，这正是 Single Player
屏幕上 `PROFILE_MESSAGE` 承诺的。**文件名是两个版本档之间隔离的全部**，而且是游戏自己的：
RoC 的章节都说 `InitGameCacheBJ("Campaigns.w3v")`，TFT 的都说 `"Campaigns.w3x"`。

一章以把英雄归档到将要用到它的那一章名下结束……

```
call InitGameCacheBJ( "Campaigns.w3v" )                                   // Human01, Next Level Prep
call StoreUnitBJ( udg_Arthas, "Arthas", "Human02", GetLastCreatedGameCacheBJ() )
call SaveGameCacheBJ( GetLastCreatedGameCacheBJ() )
```

……而下一章以把它要回来开场，找不到时有一段手写的兜底：

```
call RestoreUnitLocFacingAngleBJ( "Arthas", "Human02", GetLastCreatedGameCacheBJ(), … )  // Human02
set udg_Arthas = GetLastRestoredUnitBJ()
if ( udg_Arthas != null ) then
    return
endif
// If the hero data wasn't found, create a default hero
call CreateNUnitsAtLoc( 1, 'Hart', Player(1), GetRectCenter(gg_rct_ArthasStart), 90.00 )
call SetHeroLevel( udg_Arthas, 2, false )
call SelectHeroSkill( udg_Arthas, 'AHhb' )
```

**未命中是一个被支持的答案，不是失败** —— "If the label is not found, no unit will be created,
and 'Last Restored Unit' will have the value 'No Unit'"（`UI\TriggerStrings.txt`）—— 这就是为什么
一个全新档案就用默认英雄玩第二章，与参照版完全一样，也是为什么这条路径上什么都不抛。

### 一个被存下的单位由什么组成

安装里没有任何东西写明字段列表，所以由战役拿它 DO 什么来定（`SimWorld.storeUnitState`）：

| 携带 | 为什么 |
| --- | --- |
| 英雄等级、经验、未花的技能点、每个技能的 RANK | 这正是机制的意义：Human02 自己的兜底手写 `SetHeroLevel(…, 2, false)` 加两次 `SelectHeroSkill`，即玩家本该带着到达的东西的一份副本 |
| INVENTORY，逐格，带充能 | 由 TFT 战役共享的 **stash** 证明：`OrcX02` 造一个一次性的 `Obla`，把 stash 建筑的物品移进去，`StoreUnit` *那个*，并在下一章恢复它。那个 dummy 没有等级、没有经验、没有技能 —— 背包是它唯一携带的东西，所以没有这个，整个 Rexxar stash 就是空操作 |
| 永久 TOME 增益，作为单位类型自身数值之上的 DELTA | 玩家挣到的旅行；章节说英雄是什么（它自己的 `war3map.w3u`）留在章节这边 |
| 英雄的给定名 | 它在出生时掷出，Arthas 不能被重掷成别人 |

以及两个刻意不带的：

* **生命值和魔法。** 被恢复的单位完整到达。游戏里没有一章在恢复英雄之后给它补满，一个带伤到达
  的英雄会逼它们全都这么做 —— 而旁边那条兜底分支造的是一个新鲜、满血的英雄，否则两种到达会以
  没有任务设计者考虑过的方式不同。
* **升级 nova。** `applyStoredUnit` 是把等级*写下去*，而不是把英雄升级到它：`setHeroLevel` 让
  英雄一级一级走，每级都触发 nova 和一次 `EVENT_PLAYER_HERO_LEVEL`，在一章开场的那一帧上 ——
  对着一张触发器已经注册的地图 —— 就是各五次。一次 restore 不是一次晋升。属性仍然正确，因为
  `recomputeStats` 从等级 DERIVE 它们（`baseStr + strPerLevel × (level − 1)`），而不是每次升级
  累加。

`RestoreUnit` 是一次 create，状态盖在它上面，走普通的门
（`RtsController.restoreScriptUnit` → `createScriptUnit`），所以一个被恢复的 Arthas 从存在的那一刻
起就是他那个类型的普通单位，下游没有任何东西需要知道他从哪来。
`tools/tests/sim-game-cache-test.cjs` 钉住上表的每一行。

## 失败：Restart，以及被抬回去的难度

失败对话框是胜利那个的孪生，也同样是纯 JASS（`CustomDefeatDialogBJ`），单人下有四个按钮：
**Restart**、**Reduce Difficulty**（除非你已经在 Easy）、**Load**、**Quit Campaign**。前两个是
同一套机制：

```
function CustomDefeatRestartBJ takes nothing returns nothing
    call PauseGame( false )
    call RestartGame( true )
endfunction
```

而 Reduce Difficulty 就是它前面加一档 `SetGameDifficulty` 往下。所以 `RestartGame` 必须带 **live**
难度，而不是对局开始时的那个 —— 那正是两个按钮全部的差别。它在同一个大厅上用新种子从头重跑
同一张地图（restart 是这地图的一局新游戏，不是倒带），并且不碰战役：同一章、同样的进度，之后
退出的玩家仍落在正确的章节列表上。`src/main.ts` 的 `restartMatch`。

`GetDefaultDifficulty` 是它的另一半，很容易漏。它回答的是 CAMPAIGN SCREEN 自己的下拉框，
blizzard.j 用它在一章退出时把 live 难度放回去（"Bump the difficulty back **up** to the
default"，在 `CustomVictoryOkBJ` 和 `CustomDefeatQuitBJ` 里都有）。没实现时它返回
`gamedifficulty` 的类型默认值，即索引 0 —— **MAP_DIFFICULTY_EASY** —— 于是每次 Continue 都
悄悄把战役余下部分降到 Easy。

那个 "up to" 正是让它与对局运行时的那个数分开的原因（`MeleeConfig.defaultDifficulty` 挨着
`difficulty`）。两者恰好在一处分开 —— 一次 Reduce Difficulty restart —— 而如果 restart 让这个
让步变成默认值，玩家真正选的那一档就在战役余下部分里没了。

## 自定义战役：一个 `.w3n` 是一个归档（issue #457）

一个自定义战役是 Campaign Editor 写出的 ONE MPQ，安装把它们放在 `Campaigns\`、挨着 `Maps\`
—— 1.29.2 发一个，`DemoCampaign.w3n`（演示的 "Exodus of the Horde"）；1.30.4 已经没有这个
文件夹。从那个文件读到的内容：

| entry | 是什么 |
|---|---|
| `war3campaign.w3f` | INFO：名字、难度行、作者、简介、flags、展示它用的屏幕、小地图和环境音、雾、种族、以及章节列表 |
| `war3campaign.wts` | w3f 和对象数据命名的 TRIGSTR |
| `war3campaign.w3u` / `.w3t`（用到时还有 `.w3a`/`.w3h`/`.w3q`） | 每章都从这里起步的对象数据 —— Demo 的 murlocs 在这里换别的模型和数值 |
| `war3campaign.imp` + `war3campImported\…` | 导入：各章的 AI 脚本（`d03_blue.ai`）、它们的加载屏模型（`DemoLoad03.mdx`） |
| `Demo03.w3m`, `Demo04.w3m`, `Demo05.w3m` | 各章，用章节列表给出的名字 |

`src/data/customCampaigns.ts` 读它。它花了五件事：

- **w3f 的布局**写在 `parseW3f` 上铺开。它的三个 INDICES —— 背景、小地图、环境音 —— 是 World
  Editor 自己 `UI\WorldEditData.txt` 里预设表的行（`[CampaignScreens]`、`[CampaignImages]`、
  `[AmbientSounds]`），所以从安装里读。一个预设屏幕还被 TAG 上它所属的暴雪战役
  （`[CampaignScreenTags]`，`00=0,Tutorial`），而一个不要雾的 w3f（Demo 的）就用那个战役的
  `BackgroundFog*` 来画；没有 tag 的画成清朗。
- **一章的 visible flag 是 32 位槽里的 BOOL**，上面带栈垃圾 —— Demo 的三行读
  `0x0012F8E5`/`E4`/`E4`。Bit 0 是那个 flag。
- **显示哪些章节不是进度。** w3f 说开头哪些按钮可见（Demo：第一章），而战役自己的脚本显示其余
  —— Demo03 以 `ShowCustomCampaignButton(true, 2)` → `SetCustomCampaignButtonVisible(1, true)`
  结束。游戏把它存在 profile 里，`campaignProgress.ts` 也一样（`openwar3.customCampaignButtons`，
  在 `PROFILE_OWNED` 里）；native 在自定义战役的章节运行期间经
  `EngineHooks.customCampaignButton` 写入它。
- **一章把战役的文件当作自己的来命名。**
  `StartCampaignAI(Player(1), "war3campImported\\d03_blue.ai")` 和 `SetNextLevelBJ("Demo04.w3m")`
  指的都是地图外面那个 `.w3n`。所以归档被铺在地图*底下*（`MpqDataSource.fallback`，由
  `MapViewerScene.loadMap` 从 `activeCampaign()` 设置），在加载屏的地图层之下，而 `ChangeLevel`
  先从它里面读下一章（`main.ts` 里的 `chapterBytes`）。
- **战役的对象数据铺在章节的底下**，在两个持有它的地方都是：sim 的注册表
  （`loadCampaignObjectData`，在地图的 `war3map.*` 之前）和 viewer 的已放置单位表
  （`layCampaignObjects`，在 viewer 铺地图的 `.w3u` 之前，于是一个放置的 `nmsc` 画出战役给它
  的 Murloc）。章节自己的行于是盖在战役的之上而不是安装的之上（`ObjectLayer.over`）：Demo03 的
  `war3map.w3u` 只重调 `nmsc` 的技能，从 stock 行施加会丢掉战役的 "Murloc Seacultist"、画出
  安装的 Mur'gul Shadowcaster。
- **战役屏幕也透过战役来读。** 它的背景可能是 `.w3n` 自带的模型（"TROLL CAMPAIGN" 的
  `Campaign Screen 16.mdx`、WCtB 的 `war3campImported\MainMenu3d.mdx`），而一个 stock 背景可能
  戴战役的贴图（DwarfCampaign 的 `Banner_orc2.blp` 盖在主菜单场景上），所以
  `MenuScene.showBackdrop` 收下归档（`main.ts` 里的 `campaignArchive`）并按归档 AND 路径给模型
  做键。只从安装读，两个屏幕都是黑的。
- **一个战役能装比章节更多的地图。** w3f 留两个列表 —— 它屏幕显示的章节、以及它携带的每张地图
  —— 而 SUB-MAP 只在第二个里："TROLL CAMPAIGN" 的 Chapter 3 用
  `SaveAndChangeLevelBJ("Ch3Main.w3z", "Ch3Sub1.w3x")` 走进 `Ch3Sub1.w3x`，用
  `SaveAndLoadGameBJ("Ch3Sub1.w3z", "Ch3Main.w3z")` 回来。三件事让这个来回成立，缺任何一件
  都会让章节卡住：`changeLevel` 为一张 `.w3n` 持有、章节列表没点名的地图保留战役（以及带它到
  那里的那一章）；紧跟在 `SaveGame` 后面的 `ChangeLevel` 要等到保存被 CAPTURED
  （`pendingScriptLevel`），否则对局在它被写出之前就没了；而一个载入的游戏带 `MAP_RELOADED`
  （`applySave`），那正是主地图的 `EVENT_GAME_LOADED` 触发器在恢复支线地图存进 game cache 的
  英雄之前测的东西。
- **战役通过把文件导入到 STOCK 路径来给 stock 单位重新配音**（TROLL CAMPAIGN 在 `Units\…`
  下导入 135 段 clip，WCtB 429）。声音板先透过地图、再透过战役来读 —— 而它解码的 clip 按路径
  缓存，所以 `SoundBoard.mountMap` 丢掉出场或入场地图持有的每个缓存 clip。没有它，在较早一局里
  解码的嗓音会在战役里应答，而战役的会在下一局 melee 里应答。
- **第二个 user slot 是 EMPTY，绝不是 computer。** 一章是独自玩的，所以没人坐的 user slot 用
  EMPTY 回答 `GetPlayerSlotState`（`campaignConfig` 把它留在座位之外；它预置的单位照样被收养，
  与每个没座位的 owner 一样）。暴雪 37 章里没有一章有，但合作战役有而且据此分支：
  DwarfCampaign-v7 的 Chapter 3 在 slot 1 不是 PLAYING 时把它的单位和金币交给 player 0，否则
  让 `udg_PlayersInGame` 的每个成员投票难度。坐成 computer 后 slot 1 从不投票，那一章就停在
  黑屏上。
- **一段过场的演员阵容可以属于 w3i 从未列出的玩家。** TROLL CAMPAIGN 的开场过场只给 player 0
  安排座位，却为玩家 12、20、22、23 构建整个阵容；24 玩家表按脚本的 `CreateUnitsForPlayerN`
  以及任何字面量 `Player(16…23)` 来选（`scriptOwners`，src/compat/mapFormat.ts），否则那些单位
  会穿着中立方的黑色。

屏幕是 `ui/fdfCustomCampaign.ts`（按文件名的列表、w3f 的详情和小地图、Play Campaign），Play 在
普通 Campaign 屏幕上、在战役选中的背景上打开章节列表；Back 回到 Custom Campaign 屏幕，一章
调用 `ForceCampaignSelectScreen` 时也回去。在自定义章节里做的存档按战役键（`w3n:<文件名>`）
重新打开它的 `.w3n`。安装门在同一张地图列表里以该前缀列出 `Campaigns\*.w3n`，`mountInstall`
把它们分出来。`tools/tests/campaign-custom-test.cjs` 用手写的 w3f 钉住读取器，并在 `OPENWAR3_W3N`
（或 1.29.2 版本归档）存在时用真实的 `DemoCampaign.w3n` 钉住。

## 还没做完

- MPQ 时代安装的战役**电影**（`Movies\*.mpq`，`BLZ0` MPEG-4 Part 2）不能播，而 "A Long Time
  Coming"（在引擎内播放的模型）没有编排。1.30+ 的片子能播（*Cinematics*）。
- 自定义战役 IMPORTED 的环境音（`ambient = -1`，`.w3n` 里的文件）和自定义背景路径都读了，但
  前者不播：Campaign 屏幕按 `AmbienceSounds.slk` 的 LABEL 播环境音。Custom Campaign 屏幕的
  暴雪徽章（`AuthIcon`）从不显示 —— w3f 除了作者行之外，没有任何东西说明战役是谁做的。
- 存档已完成（docs/save-games.md），失败对话框的 **Load** 按钮（`CustomDefeatLoadBJ` →
  `DisplayLoadDialog`）打开 Load Game 屏幕。
