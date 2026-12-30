# 暂停

[English](../pause.md) | 简体中文

关于"停下一局 Warcraft III"的一切：
"停下"意味着什么、谁有权这么说，
以及一局停下的游戏看起来是什么样。
动 `src/render/mapViewer.ts` 里的 `paused`、
F10 面板的 Pause 按钮、
或 Quest Log 的 Done 按钮之前，先读本文。

## 游戏自己的词汇

这里没有任何东西需要猜
—— `UI\FrameDef\GlobalStrings.fdf` 把整个功能都写明了：

```
KEY_PAUSE_GAME                  "Pause Ga|Cffffffffm|Re",
KEY_PAUSE_GAME_SHORTCUT         "m",
KEY_RESUME_GAME                 "Resume Ga|Cffffffffm|Re",
KEY_RESUME_GAME_SHORTCUT        "m",
PAUSE_GAME_NOTIFY               "%s paused the game. <%u timeouts remaining>",
PAUSE_GAME_NOTIFY_NO_TIMEOUT    "%s paused the game.",
RESUME_GAME_NOTIFY              "%s has resumed the game.",
OUT_OF_TIMEOUTS                 "Out of pause timeouts",
```

从那一块里落出四件事，四件都已实现：

1. **一个槽位，两个按钮。** `EscMenuMainPanel.fdf`
   恰好声明一个 `PauseButton`，
   带 `Text "KEY_PAUSE_GAME"` 和
   `ControlShortcutKey "KEY_PAUSE_GAME_SHORTCUT"`，
   而 `KEY_RESUME_GAME` 带**同一个**加速字母，
   于是两者共用面板上的一个位置。
   它们**不**共用一个功能。
   一个玩家的暂停开着时，
   `resumeButton`（escMenu.ts）把这个 frame
   变成一个带自己 handler 的 `ResumeButton`：
   Pause Game 只管停下对局、
   Resume Game 只管启动它。
   当成一个开关时，两个玩家几乎同时按 Resume
   会把对局又停下：第一次按下已经启动了它，
   于是第二次把它切了回去。
   对局已经回答过的一次按下在这里、
   也在 host 上被忽略。
   若另一个玩家在菜单开着时停下或启动对局，
   按钮在原地被换掉（`EscMenu.syncPause`），
   且新的那个在一秒内是死的
   （`PAUSE_SWAP_GUARD_MS`），
   于是对准旧按钮的一次点击
   落不到它的反面身上。
2. **暂停被计数，且它们叫 TIMEOUTS。**
   每玩家每局三次。只有暂停花掉一次；恢复免费。
3. **任何人都可以恢复。** `RESUME_GAME_NOTIFY`
   点名一个玩家，而不一定是暂停的那个
   —— 这也是唯一安全的规则：
   一个暂停后掉线的玩家不得把对局挟持住。
4. **单人游戏没有计数。** 第二条 notify 行正是为此；
   只有在别人等你时才会查 timeout 账本。
5. **单人游戏根本没有 Pause 按钮**
   （开发者的规则：玩家的暂停是**多人**功能）。
   单人时（`bj_isSinglePlayer`，一个人族座位
   —— 战役、遭遇战、自定义游戏）
   `EscMenuActions.canPause` 为 false，
   `rootFrame` 构造不带 `PauseButton` 的 MainPanel：
   Save Game 接过它的锚点、
   面板去掉那部分高度（`dropPause`
   —— 布局是我们的），
   语音 "pause" 路径也拒绝。
   打开菜单本就停下单人世界，
   那是一个单人玩家所需的全部。

## 三个来源，不是一个布尔

`MapViewerScene` 把暂停放在三个独立字段里，
因为它有三个独立的持有者，
把它们折成一个标志会让它们互相踩：

| 字段 | 谁写 |
|----------------|-------------------------------------------------------------------------|
| `panelPaused` | 有**模态**开着，单人下：四个控制台面板之一，或脚本的对话框 |
| `scriptPaused` | 地图自己的 `PauseGame` native（`CustomVictoryDialogBJ` 用它） |
| `playerPaused` | 一个**玩家** —— Pause Game 按钮，以及 LAN 对局里过线而来 |

`paused` 是它们中任意一个，
也是停下世界、升起那层纱的东西。
`hardPaused` 是除 `panelPaused` 外的**全部**
—— 那个鼠标不再下指令、镜头不再移动、
HUD 自己的热键退下的状态（`body.game-paused`）。

随掉线玩家来了第四个持有者：`waitPaused`
—— 对局在**等**某个连接断掉的人
（`waitingFor`，主机的 "Waiting for players..." 倒计时）
或本机自己的线路断了（`linkDownAt`）。
它同时计入 `paused` 和 `hardPaused`，
由**主机**过线裁定（`suspend`），
与玩家的暂停完全一样，且不花任何人的 timeout。
见 [multiplayer.md "有玩家掉线"](multiplayer.md#a-player-who-drops)。

过去有另一个第四项 `matchPaused`，
给一局从我们脚下结束掉的对局（主机离开）。
它没了：那种结局现在是普通的胜利界面
（`showMatchOver`），
而 `MeleeVictoryDialogBJ` 从不调 `PauseGame`
—— Continue Game 把玩家留在世界里。
玩家的暂停在同一刻被丢掉，
因为没人剩下来裁定它的恢复。
那一项里把 panel pause 排除在外，
因为一个面板本就用自己的
`.fdf-dialog-scrim` 盖住屏幕，
它自己就吞掉同样的输入。

这个拆分所要防的 bug，防了两次：
`syncPanelPause` 按屏幕上实际有什么重算，
于是用一个标志时，任何面板一关
就把玩家自己的暂停抹掉
—— 而关掉 Quest Log 会把一局**地图**停下的游戏恢复。

## 一次一个模态，且在你面前的东西才是应答者

`deadPanels()` 是"四个控制台按钮此刻哪几个是死的"
的唯一答案，界面的**两半**都问它：
条带据此把自己灰掉
（`ConsoleUi.refreshEnabled`，原地应用
—— 重建一次会为两个 CSS 类重新解码条带纹理），
`togglePanel` 据此拒绝 F 键。
一个答案，于是一个灰按钮与一个死键永不可能意见不合。
三种理由把一个面板放进名单：

- **一个战役章节** —— 没有盟友、没人可聊，整场任务都是；
- **有模态立着** —— 四个面板之一、脚本自己的
  `DialogDisplay`、对局结束界面。
  四个全灰、开着的那个也灰：
  它的按钮坐在那个面板的 scrim 后面、根本点不到，
  把它画成活的会是撒谎。
  （这一条**不**按单人门控：
  模态盖住控制台，不管还有谁在玩。）；
- **对局被停下** —— 条带上每样东西都是游戏跑着时做的事。
  仅因这一条 Game Menu 得以幸存，
  因为 `KEY_RESUME_GAME` 住在它里面。

**在一局被停下的对局里 Enter 仍打开聊天行。**
说话不是指令，玩家隔着暂停聊天，
而一张地图可能正**等着**它：
Warhammer: Eternal Strife 在 0.01 s 调
`PauseGame(true)`，
只在每个玩家都输入了想要的种族时才解除。
当 HUD 的按键处理器在 `game-paused` 处返回时，
那张地图根本启动不了
（`GameHud.mayTalk`，由 Enter 和手柄的按钮询问）。

**盖在一个对话框上也可以**（开发者的要求）：
F10 菜单、Allies、Chat、Quest Log、
脚本自己的对话框、"Victory!"。
聊天行开着时它抢在对话框之前回答
Enter、Escape 和 Tab，
于是 Escape 把行收起、把面板留着。
只有盖在对局上的 **GLUE** 框
（热键编辑器、保存回放提示、一次更新）
才把 Enter 留给自己。

**一个对话框会清空手上的东西。**
鼠标在世界里正做的任何事
在对话框立着期间都被取消：
正拿着的物品、瞄准中的法术或命令、
光标上的建筑、一个选择框
（`MapViewerScene.emptyHand`，
由 `anyModalOpen` 每帧询问）。
它不会因此下达任何命令。

一个面板自己的键仍然**关闭**它
—— `togglePanel` 在查名单之前测这个，
而一个已立起的面板绝不能变得关不掉
—— 但**没有任何键把一个模态换成另一个**。
在开着的 Quest Log 上按 F11 什么都不做；
它既不关日志、也不开 Allies 对话框。
触发器对话框在屏上时每个 F 键同理。

而一个界面的两道门**声音相同**。
WC3 不区分它们，
于是 F9 用 Quests 按钮那次完全相同的点击
打开 Quest Log，
Escape 用 Done 的点击关掉它
—— `UISounds.slk` 给游戏内那行
（`MenuButtonClick`）和菜单那行
（`GlueScreenClick`）
同一个 `Sound\Interface\BigButtonClick.wav`。
键盘路由调 `playFdfClick`，
即按钮自己本就经其播放的那一个钩子，
于是两者永不可能漂移。
上面名单**拒绝**的一个键保持静默：
什么都没按、什么都没动。
`togglePanel` 返回它是否行动了，
F 键据此知道；按钮不需要这种测试，
因为一次到达活按钮的点击总是做了点什么。

**离开一个面板的每道门都得说出来。**
Quest Log 有两道主机否则从不会听说的门
（它自己的 Done 按钮和 Escape），
这正是"Done 让游戏冻着"那个 bug 的全部：
`QuestDialogOverlay.hide` 现在调
`QuestModel.onClose`，主机重算。

## 一个 PANEL 停下什么，以及为什么只在单人

`CustomVictoryDialogBJ` 用六行把这条规则的两半
都写了出来：

```jass
if (GetLocalPlayer() == whichPlayer) then
    call EnableUserControl( true )
    if bj_isSinglePlayer then
        call PauseGame( true )
    endif
    call EnableUserUI(false)
endif
call DialogDisplay( whichPlayer, d, true )
```

- **`DialogDisplay` 自己不暂停**
  —— 若它暂停，上面那个 `PauseGame` 就多余了。
  WC3 的惯例是脚本在每个点上都问，
  而多数地图从不写这个守卫。
- **守卫是 `bj_isSinglePlayer`**，
  而这里取的就是这道门。
  LAN 游戏里一个玩家读自己的 Quest Log
  不得停下其他人的对局
  —— 为此存在的是 F10 面板的
  Pause Game 按钮，带着被计数的 timeout。

**这条规则画得有多宽是一次偏离，且是刻意的。**
WC3 只在脚本要求处停下世界，
而 Allies 和 Chat 对话框尤其是
对局跑着时你**会做**的事
—— 真实客户端在它们后面继续玩。
这里每个模态界面都停下单人世界：
四个控制台面板和脚本的对话框 alike。
所以 `panelPaused` 就是
`singlePlayer && modalUp`，
取自 `deadPanels` 灰化控制台所用的
同一个谓词，
于是"有东西在你面前"对整个界面
意味着一件事，而不是一份要记住的例外清单。

`bj_isSinglePlayer` 数的是**人族座位**，
不是线路、也不是槽位数。
Blizzard.j 在 init 时算一次为
`userControlledPlayers == 1`，
数同时是 `MAP_CONTROL_USER` 且
`PLAYER_SLOT_STATE_PLAYING` 的槽
—— 于是对三个电脑的遭遇战是单人。
`MapViewerScene.singlePlayer` 就是同一个计数。

**脚本的 wait 活得比它自己的暂停久。**
jassbot 的 `TriggerSleepAction` 注记说，
一次 wait 在 `PauseGame` 停下游戏时继续计数
—— 与计时器不同，计时器停住
—— 而在一个**玩家**暂停时不计数。
所以当 `scriptPaused` 是**唯一**撑住世界的东西时
（没有面板或对话框、没有玩家 timeout、
没有断掉的线路、不是暂停的回放），
`advanceSim` 以整步量子
喂 `Interpreter.advanceWaitsOnly`：
停着的线程靠近它们的唤醒时刻，
`rt.gameTime` 和每个计时器原地不动。
在此之前，"暂停、等 5 s、恢复"
—— World of Angel Arena 整个 `-ar`
—— 是一次没有任何东西能解除的暂停。
用量子而非帧的 `dt`，
于是一个线程在每台机器上和一次回放里
都在同样的计数后醒来。

**留了一条保留意见**：一个停下的世界不泵脚本其余部分
（计时器、事件），
于是一个没有点击能关掉、
本该由一个 TIMER 收走的对话框永远不会下来
—— 而一个脚本对话框是面板，也会停下 wait。
我们弹出的每个对话框都能被**任何**点击关掉
（引擎自己的规则），所以点击路径安全；
纯定时的是要留意的形状。

## 一个停下的世界是一张静物画

`advanceSim` 在暂停时一直提前返回。
那停下了 SIM、别的什么都没停：
单位守在原地而 Stand 动画继续播、
水在滚、天气在吹，
以及一段 Death 动画在半坠冻住的尸体上自己跑完。

所以帧循环计算 `wdt`（`paused ? 0 : dt`），
而每个让**世界**老去的时钟读它、
而非读帧自己的 delta：
`baseUpdate`（所有模型动画、节点与粒子发射器）、
特效、贴花、闪电、投射物、树摇、
法术贴花、昼夜勋章和天气。
`map.update()` 被整个跳过
—— 它所做的一切就是滚水纹理、
并把一段播完的 Stand 动画交给下一段。

**肖像从不被暂停**（开发者的规则）。
控制台里的半身像是界面、不是世界：
它有自己的 rAF 循环和自己的 viewer，
任何暂停都不碰它，
于是被选中的那个在一局停下的对局上
仍继续播它的肖像动画。
它过去和其余一切一起被停下。

在零处什么都没**重置**，这正是要点：
恢复从它停下的确切那一帧继续。
`dt` 本身仍到达界面
（HUD 自己的动画、metrics 计数器）
和调试覆盖层
—— 冻住那些只会让一局暂停的游戏看起来坏了。

`wdt = 0` 时场景仍被**走一遍**。
那一遍为渲染器收集本帧可见实例；
跳过它屏幕就黑了。

## 那层纱

`.pause-veil` 是 prepend 到 `#ui`
的单个元素（`mountHud`）。
`#ui` 是地图 canvas 和世界覆盖层之上的层
（z-index 3 对 0 和 2），
于是一个停在它底部的元素
把地形、单位、浮动血条和战斗文字一起压暗，
而在它之后建进 `#ui` 的每件界面
原样画在它上面。
它刻意不带自己的 z-index
—— DOM 顺序才是让它待在控制台、
面板及其 scrim 之下的东西
—— 也不带 pointer events，
因为面板自己的 scrim 才是让暂停成为模态的东西。

它在**两个方向**都是瞬时的
（`display`，不是透明度过渡）。
暂停是一条硬边
—— 世界在相邻两帧之间停下
—— 而一次淡入淡出会让停下和开始
感觉像界面在犹豫。

注意这是一次刻意的偏离：
WC3 **不**把 Esc 菜单下的地图压暗
（见 `EscMenu` 那个不可见 scrim 上的注释）。
压暗系于世界被**停下**，而非系于一个面板立着。

## 过线

两条消息，在 `src/game/matchLink.ts`，
且拆分与聊天和指令所做的相同：

- `pausereq` —— 客户端 → 主机，
  `{ on }` 而已、别无其他。
  没有发送者字段：
  一个客户端掌控它发的每个字节，
  于是主机从中继的 `deliver.from` 盖上询问者。
- `pause` —— 主机 → 整个房间，
  `{ on, by, left, denied? }`。
  广播，因为暂停是唯一一件所有人同时身处其中的事。

**权威式，从不乐观式。**
一个比主机早一个往返停下自己世界的客户端，
会用那个往返去偏离一个它已不再被发送的世界
—— 而一次**被拒**的暂停会让它独自冻着。
所以 `askPause` 只发送；
停下游戏的是 `takePauseRuling`。
一次拒绝（`denied`）只寻址给询问者、
带着未变的状态，
于是它读起来像消息而非指令。

由于主机的 `advanceSim` 驱动
`MatchLink.tickHost`，
一个被暂停的主机一份快照都不发
—— 而每个客户端也被暂停，
所以没什么可落后的。

由 `pnpm loopback:test`
（"暂停由客户端请求、由主机裁定"）覆盖。
