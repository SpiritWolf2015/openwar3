# 加载界面

[English](../loading-screens.md) | 简体中文

菜单与对局之间的界面：
`UI\FrameDef\Glue\Loading.fdf`，
由 [`src/ui/loadingScreen.ts`](../../src/ui/loadingScreen.ts)
绘制，
美术在 [`src/render/loadingScene.ts`](../../src/render/loadingScene.ts)，
表在 [`src/data/loadingScreens.ts`](../../src/data/loadingScreens.ts)。

关于它有四件事无法从 FDF 猜出，
且假定相反每一件都是一个 bug
—— 外加其文字与小地图里一些更小的坑。

## 1. 挑选界面的 w3i 字段是那个叫 "campaign background" 的

一张地图按**编号**点名它的加载界面
—— `UI\WorldEditData.txt` 里
`[LoadingScreens]` 的一行，
它自己写明了各列：

```
// Value 0: Game version in which this loading screen first appeared
// Value 1: Display text for editor
// Value 2: Integer indicating which animation sequence to use
// Value 3: Model file for screen graphics
46=1,WESTRING_LOADINGSCREEN_NIGHTELFX01,0,UI\Glues\Loading\Backgrounds\Campaigns\AshenvaleExpansionBackground.mdl
```

这个编号住在 mdx-m3-viewer 称作
`campaignBackground` 的 w3i 字段里
—— 加载界面块的**第一个** int
—— 而**不在**它称作 `loadingScreen` 的那个里，
后者是副标题之后的 int、
是 TFT 的 "used game data set" 字段。
直接从归档读出：

| 地图 | 第 1 个 int | 第 2 个 int | 第 1 个 int 所点名的行 |
|-------------------------|---------|---------|------------------------------------|
| NightElfX01（v25） | 46 | −1 | `WESTRING_LOADINGSCREEN_NIGHTELFX01` |
| HumanX01（v25） | 57 | −1 | `…HUMANX01` |
| Human01（RoC，v18） | 2 | −1 | `…HUMAN01` |
| WarChasers（RoC，v18） | 44 | −1 | `…CREDITS` |
| Echo Isles（melee，v25） | −1 | 0 | 无 —— 一张 melee 地图不点名界面 |

**sequence** 列和模型一样要紧：
一个背景服务整个战役，
而动画片段才是点亮该章地点的东西。
`AshenvaleExpansionBackground.mdx`
恰好带两个片段、
名为 `NightElfX01` 和
`NightElfXInterlude01`，
而行 46 要编号 0
—— 正是把红 X 放到 Azshara 上的那个。

一张 melee 地图根本不点名任何行，
因为它的界面是关于**你是谁**：
本地玩家的种族，
`UI\Glues\Loading\Multiplayer\Load-Multiplayer-<Race>.mdx`，
含 `-Random`。

## 2. 这些模型每一个都是 FDF 自己坐标里的平面 2D 美术

从归档 dump 出来，
每个加载模型
—— 四个多人用的、通用那个、
每个战役背景、`LoadBar.mdx`
—— 都是 handful 个**没有镜头**的四边形，
直接创作在 glue UI 的 0.8 × 0.6 盒里
（`Load-Multiplayer-Orc.mdx` 恰好跨
x 0…0.8、y 0…0.59999）。
所以它们不是需要取景的场景
（战役背景才是，`MenuScene.showBackdrop`）；
架在那个盒上的一个正交窗口**就是**被创作出来的画面。

随之两个坑：

- mdx-m3-viewer 的
  `Camera.ortho(left, right, …)`
  是镜头**自己的**视锥、
  从眼睛所在处量起 —— 不是世界坐标。
  把盒的世界边界喂给它，
  视图会落在美术右上方半个盒处。
- 盒子被**拉伸**到视口、
  不是加黑边。`Loading.fdf` 的 root 是
  `SetAllPoints`、其背景 sprite 随之，
  于是在宽屏上画面变宽
  —— 而小地图、名册和加载条必须随之变宽，
  否则它们不再坐在美术所说的位置上。
  这是唯一一个用 `stretchRoot` 挂载的界面
  （[`src/ui/fdf/layout.ts`](../../src/ui/fdf/layout.ts)
  的 `stretchBox`）；
  位置取 `scale × xScale`、
  文字只取 `scale`。
  对照 16:10 的参考截图核对过：
  小地图 frame 在文件里是正方形
  0.16 × 0.16，
  在那里画出来宽比高大 1.2×。

## 3. 加载条自己填充 —— 进度是动画的播放头

`LoadBar.mdx` 不是一条引擎得按某个宽度
去画的条。它的 `Loading Bar Fill`
和 `Loading Bar Glow` 骨头
各带一条恰好两个键的 `KGSC` 缩放轨：

```
KGSC  frames [3333, 26800]  values [[0.012, 1, 1], [1, 1, 1]]   (linear)
```

那两帧恰好是模型自己 "Birth" 序列的边界，
而两根骨头都在 x ≈ 0.1992
—— 填充四边形的左边缘 —— 处转轴。
所以那个片段*就是*条从空走到满，
而进度只是你把播放头停在哪：
`instance.frame = start + p × (end − start)`，
每帧重新应用，
因为 `updateAnimations` 会自己推进它。

改为手工驱动 `localScale`
看着像该行、其实不行：
你所模仿的那条轨会在下一次 update 覆盖这次戳，
而条完全无视 `setProgress`、
按片段自己的 23.5 秒慢慢爬。
（也当心解析器 ——
这些轨住在 `bone.animations`、
不在某个 `scalings`/`timelines` 字段上，
于是一份找错地方的 dump 会报这个模型
完全没有关键帧。）

## 3b. 关于它的文字与小地图的两件事

**标题在两根不同的轴上测量。**
一个 shrink-wrap 的 TEXT frame 以像素测量、
被交回一个世界宽度
—— 但在被拉伸的加载界面上，
字形按 `scale` 排
（文字从不拉伸），
而它们落进的框按 `scale × xScale` 画。
一个数字给两者，
会让框比它自己的文字宽出 `xScale`，
而配上文件的 `JUSTIFYLEFT`，
这把 "WAITING FOR OTHER PLAYERS"
停在了它的条左边 45px 处。
旁边还坐着两个坑：
被测量的串必须保留**空白**
（`wc3StripMarkup`，不是 `wc3ToPlain`
—— 标题是字面量 `"L  O  A  D  I  N  G"`，
而它折叠后的孪生窄了六个空格），
且一个被测量的框是我们*近似*做的
shrink-wrap，
于是像继承来的一样，
它的对齐取自**锚点**而非文件。

**大写字母在居中的行盒里坐得偏高。**
WC3 把字形串在条里居中；
CSS 居中行盒，
而行盒带着一串全大写永不占用的
descent 空间。
720p 下实测：大写跨 y 636…646，
而条以 643 居中。
`BAR_TEXT_NUDGE` 把它们下移字号五分之一
—— 是 FONT 的一个分数，
于是在任何分辨率都成立。

**小地图带地图自己的标记**，
与大厅预览所画的同三种：
每个金矿上一个球、
单位表标出（`nbmmIcon`）的每个中立建筑上一座房子、
每个起始位置一个该玩家颜色的十字。
它们从地图字节读出，
于是界面在挂载后一拍才拿到它们
（`setMinimapPreview`）、而非在构建时。

## 3c. 简介的长度是**地图**的事，所以要拟合而非相信

`LoadingText` 是界面上唯一一个
有 `Width` 而无 `Height` 的 frame：
它折行到 0.36、
高度由折行决定，
从副标题往**下**长。
文件里没有任何东西为它设界，
而它装的东西来自地图
—— 于是一个啰嗦的章节会跑出画面底部、
直穿加载条。

`fitBlurb`（`src/ui/loadingScreen.ts`，
从 `onBuild` 跑，于是一次 resize 会重新决定）
把字号从文件自己的 0.013
一步步**降**到段落不压条为止：

- 条的上边缘是一个**实测**常量
  `BAR_TOP` —— 没有 frame 带着它，
  因为条是美术
  （`LoadBar.mdx`，画进 canvas），
  而 `Loading.fdf` 的 `LoadingBar` sprite
  既不声明 Width 也不声明 Height。
  在 1600×813 的运行界面上，
  条的金属框从 y ≈ 705 开始、
  对 1355 px/unit 的 scale：
  (813 − 705) / 1355 ≈ 0.0797。
- 框先拿 `height: auto` 和
  `align-items: flex-start`。
  没有这两样，
  更小的字会在布局按文件字号测量出的框里
  **居中**（`StandardValueTextTemplate` 是
  `JUSTIFYMIDDLE`）、
  并从上面副标题处漂走。
- 它按小步进而非一次按比例跳，
  因为折行文字在字号上是阶梯、
  不是过原点的一条线
  —— 一次猜测会朝最后一行恰好断开的方向过冲。
- 超过 `BLURB_FONT_MIN` 后
  改为把框裁到可用空间。
  两个承诺里，
  *条永不被写到*是无条件成立的那一个；
  不可读的字两个都保不住。
  没有已发行的章节到达任一分支
  —— Rise of the Naga 的简介，
  它们中最长的，
  在文件自身字号下仍放得下
  —— 但一个自定义战役的可能。

## 3d. 简介的前导空格是**布局**，且标题可以为空

`LoadingText` 是 `JUSTIFYLEFT`，
而作者手工把一段短简介居中：
《冰封王座》credits 的文字是
`TRIGSTR_736`，
44 个空格加 "Credits"，
真实客户端把它画在副标题下、
恰好是那些空格所放之处。
所以这个串保留缩进
（`resolveName` 的 `keepIndent`），
且因为框被拉伸而空格是文字，
缺掉的宽度以首行 `text-indent`
补回去（`stretchIndent`）。
同一张地图填了副标题和简介、
没有标题 —— 而真实客户端不显示标题。
地图**名字**只在三者一个都没填的地图上顶上。

## 4. 它是一个全**窗口**界面，而 `#ui` 在加载中途不再是

`body.in-game` 给 `#ui` 加了一个
**`transform`** 把它重框到游戏 frame
—— 而一个 transform 会让元素成为
它下面每个 `position: fixed` 东西的包含块。
加载界面恰好横跨那个 class 被设上的一刻
（`enterMap` 在条还在动时设它），
于是它自己挂在 `#ui` 里的任何东西
会在加载中途被静默重框：
它的 DOM 保留按全窗口排出的像素位置，
却待在一个如今更窄且偏移的盒里。
在 1920×962 窗口上，
这读起来是一切坐在美术右侧约 105px、
并被画宽了 12 %
—— 加载条的标题偏心、
小地图挂在它画好的框外、
名牌过长。

所以这个界面有自己的一层
`#loading-layer`，
是 `index.html` 里 `#ui` 的兄弟。
它是浏览器的 frame、像菜单一样，
不是游戏的。
（Options → Video → "4:3 Menus"
刻意把这层与菜单一起加框：
docs/video-options.md。）

且它**不显示光标**：
`mountLoadingScreen` 在它立着期间
给 body 加 `loading-screen`，
而 `style.css` 为它把指针拿走。
那个界面上没有任何可指的东西，
而在一个战役章节上它会一直立到一次 **KEY**。
这条规则必须在特指度上压过两条
`!important` —— 菜单的手
（`ui/cursor.ts`）
与游戏内种族光标
（`applyRaceCursor`，
加载期间因 `body.in-game` 已设而活着）
—— 而那两个 style 元素都在运行时
被 append 到 `<head>`，
即在 `style.css` **之后**，
于是一条同特指度的规则会因源序落败。
因此是 `html body.loading-screen`。

## 而菜单在它到来之前先离开

参考不是从 Custom Game 界面
硬切到加载界面：
它播的是与任何其他转场相同的离场
—— 每个按钮死掉、
面板内容就地淡出、
空面板在 chrome 自己的
"<Screen> Death" 片段上滑上去离开，
whoosh 音一并带上。
那是 `GlueManager.leave()`
（`goTo` 的离开那一半、单独用），
由 `startGame` 在加载界面被构建之前 await，
且在菜单音乐被切掉之前 await，
好让离场不静默。

## 谁到了，以及对局实际何时开始

每座位的绿色
`LoadingPlayerSlotReadyHighlight`
是参考里的"这位到了"灯，
而 `LOADING_WAITING_FOR_PLAYERS`
是条在等掉队者时所说的话。
两者都由我们自己的一条消息驱动，
[`src/game/loadGate.ts`](../../src/game/loadGate.ts)：

- 从第一帧起为本机能担保的每个座位点亮
  —— 一个 **COMPUTER**、我们自己，
  以及任何背后没有中继 peer 的人族座位（单人）。
- 其他每个座位是另一台机器，
  在其 `ready` 到达我们时点亮。
  我们的条一填满就宣告自己，
  并一直等到所有人应答
  —— 期间条读 "WAITING FOR OTHER PLAYERS"，
  且只前进：最后一位到达不会把
  "L O A D I N G" 重新放上去。
- `LoadGate` 在读地图**之前**构造，
  因为一个磁盘更快的 peer 会在
  我们仍在 `loadMap` 里时完成，
  而它的消息会落在空处。
  它在 match link 被附到它之上后存活
  —— `MatchLink` 的构造函数链到
  它所找到的 handler 上
  —— 所以没什么要缓冲、也没什么要恢复。
- 它在 `LOAD_GATE_TIMEOUT_MS`（一分钟）后放弃，
  而非把一个对手关了标签页的玩家晾着。
  参考会提议丢下他们；我们没有那样的对话框。

随后在完成后的界面上刻意**保持 3 秒**
对局才出现。
那一项是**我们的**、且不依据任何实测
—— 一次条填满即结束的加载
从不让玩家看到他们刚在等的那个界面。

## 单人游戏改为等玩家

一次 **SINGLE-PLAYER** 加载不自行开始。
它的条填满、标题变成
`LOADING_PRESS_A_KEY`
—— "PRESS ANY KEY TO CONTINUE"，
`GlobalStrings.fdf` 本就带着的
加载标题之一，
与 `LOADING_LOADING` 和
`LOADING_WAITING_FOR_PLAYERS` 并排
—— 而对局在玩家的按键上开始。
这覆盖了进入单人游戏的两种方式：
一个战役章节（其标题和简介就在那个界面上供阅读），
以及从 Single Player 菜单进的 Custom Game。

测试的是 **`link`**、
不是"这是不是战役"
（`LoadingScreen.waitForKey`，
在 `startGame` 里按 `!link` 选定）。
一份 `MatchLinkSetup` 是对局在线路这一端，
于是一局有它的游戏，
在线路另一端就有别的机器
—— 而它们没有一个能被按在一个玩家的键盘上。
所以多人保留上面的 load gate 和 3 秒节拍；
单人两者都不用，
因为一个等键的界面不需要自己的计时。

由此落出两件事，跳过任一个都是 bug：

- **世界随界面一起被按住**
  （`MapViewerScene.holdAtStart`）。
  到那时对局已经立在加载界面后面
  —— 地图建好、其脚本 init 跑过
  —— 而一个章节以 **CINEMATIC** 开场，
  参考不会把它播给一个加载界面。
  （它对每局都按住、多人也算；
  只是等的是一个玩家时等得更久。）
  按三秒没人察觉；
  按一个玩家读完所需那么久，
  开场在他们看到前已过了一半
  （在 Rise of the Naga 上实测：
  sim tick 在整个等待中静止，
  随后从它停下处继续步进）。
  它是自己的一个标志而非 `paused`，
  因为地图自己的 `PauseGame` 写那一个，
  而章节确实会在 init 里暂停自己。
  不过"被按住"不等于"未 settle"：
  每个被按住的帧都跑
  `RtsController.settleHeld`
  —— 收养、init 的移除和死亡从屏幕上取走、
  迷雾重建（从不 tick，
  于是没有 stagger 相位移动）、
  每个模型同步
  —— 因为 init 自己的工作否则只在
  释放后第一步被**画出来**。
  `MeleeClearExcessUnits` 是一页
  `RemoveUnit`，
  而在 (4)LostTemple 上
  每个起始位置四只野怪
  在最后一个被按住的帧站在金矿上，
  那正是玩家在那个沉重的第一步
  所花的整段时间里得到的画面。
- **按键被吞掉**
  （捕获阶段，`preventDefault` +
  `stopPropagation`）。
  对局自己的 window 级处理器
  已在界面后面活着
  —— HUD 的热键、镜头的方向键、F10
  —— 而关掉加载界面的那个键
  不得同时也是给游戏的键。
  一次点击也算：
  浏览器只在页面有焦点时给我们发键，
  而一次点击既是焦点回来的方式、
  也是玩家首先会试的东西。

gate 还按住**模拟**、不只是界面：
世界在界面立着时被建好、
其预置单位被收养，
但它直到界面抬起才 **STEP**
（`beginMatch` → `holdAtStart`，
`render/mapViewer.ts` 的 `startHeld`）。
一次回放从那个起点数步，
于是一台加载慢的机器不得已经多走了几步
（docs/replays.md）。

## 5. 一张地图的美术先从**地图**里读，且默认界面是种族界面

界面经"叠在安装之上的地图归档"
读自己的美术
（`main.ts` 的 `showLoadingScreen`），
与一局对局的其他每项资产一样。
一张导入自己模型的地图需要这个
—— 只从安装读，
`loadingScreenModel` 永远找不到
—— 自定义地图不点名却拿到加载界面
最常见的方式也需要它：
它在库存种族界面的四块上导入贴图
（`UI\Glues\Loading\Multiplayer\Loading-TopLeft.blp`、
`…-Human-TopRight.blp`，…）。
Bleach vs One Piece 正是这么做的，
而真实 1.30.4 客户端
（参考截图，2026-11-07）显示：

- 对一张既不点名界面也不带模型的地图，
  melee 或**不是**，
  显示本地玩家的 **RACE** 界面
  （此前一张自定义地图拿到 `Load-Generic`，
  而地图并不覆盖它）；
- 在那个默认界面上的 **PLAYER** 面板
  （地图名、图、入座玩家），
  同样 melee 或不 melee
  —— 自定义面板的标题/副标题/简介
  只随战役界面或导入界面出现，
  那是 World Editor 提供那些字段的唯一情形
  （BvO 的 w3i 仍带一个陈旧标题
  "Credit : Kurogane."，
  而真实客户端从不显示它）；
- 自定义地图的玩家面板上没有
  "Game Type:" 行；
- 地图自己的 `war3mapPreview.tga`
  （当它附带一份时）
  在图框里取代小地图
  （且没有起始/金矿标记，
  那些只有 melee 地图才有）。
