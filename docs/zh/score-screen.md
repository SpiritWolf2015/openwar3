# 计分界面（议题 #199）

[English](../score-screen.md) | 简体中文

介于**已结束**的一局与菜单之间的东西：
羊皮纸上四页数字、本地种族的胜利图（或战败图），以及 OK。
由游戏自己的 `UI\FrameDef\Glue\ScoreScreen.fdf` 建成；
代码分在三处 ——

| 部件 | 在哪 |
|---|---|
| 对局进行中的计数 | [`src/sim/matchStats.ts`](../../src/sim/matchStats.ts)，钩进 `SimWorld` |
| 完成后的表（行、Tech Percentage、Heroes Used） | [`src/game/scoreTable.ts`](../../src/game/scoreTable.ts)，`RtsController.scoreRowFor` |
| 美术（0.8 × 0.6 盒中的平面模型） | [`src/render/scoreScreenScene.ts`](../../src/render/scoreScreenScene.ts) |
| 界面（FDF + 盖好的行） | [`src/ui/scoreScreen.ts`](../../src/ui/scoreScreen.ts) |
| 何时出现 | `MapViewerScene.leave` → `onExit(scores)` → `main.ts` 的 `exitToMenu` |

## 何时出现 —— 以及何时不出现

**每次退出都显示它**（开发者的规则），
连一局还在打的对局也算 ——
只是把数字按它们当下的样子给玩家看。
`MapViewerScene.leave(scores)` 是唯一一道门：

- 对战胜利/战败对话框的 **Quit Game**：
  `DialogAddQuitButton(d, true, …)`，
  且 `doScoreScreen` 标志按每个按钮被尊重
  （地图自己一个带 `false` 的退出按钮会跳过它）；
- `EndGame(doScoreScreen)` 同样尊重该标志
  （战役的 `bj_changeLevelShowScores` 是 false，
  于是一个章节直接回战役界面）；
- **F10 → End Game → Quit**，
  对局中途或 Continue Game 之后；
- 不包括 Exit Program（它离开的是游戏、不是这局）、
  Restart，或一个章节的 ChangeLevel。

**离开它。** OK 是唯一出路，
且它应答 **Enter** 和 **Escape**
以及自己的 "O"（按键按的是按钮本身，
于是声音和行为与一次点击完全一样）。
界面随后就地**淡出至黑**
（edition 切换的 700 ms —— 我们的，没有文件写明它），
菜单在那片黑之下被建好，
`Glue.show` 随面板落下把它揭开。
界面位于加载层、在菜单自己的淡入**之上**，
于是它带着自己的一层纱淡出，
并在全黑时交给 `Glue.cover`。

**对局一旦被裁定就什么也不再计数**
（`MatchStats.freeze`，在 `RemovePlayer` 裁定它处
以及线路结束它处调用）：
一个按下 Continue Game 继续拆家的胜者
已经不在打界面所记录的那局了，
Elapsed Time 也停在裁定那一刻。

## 每一列数什么

各列及其顺序来自 `GlobalStrings.fdf`
（`OVERVIEW_COLUMN0..3`、`UNIT_COLUMN0..4`、
`HEROES_COLUMN0..4`、`RESOURCES_COLUMN0..4`）。
它们的含义不在任何文件里；
规则是 AlbZ 的、在 201 620 张计分界面上实测
—— [warcraft3.info 394, "Warcraft 3: beyond APM, A brief exploration of in-game statistics"](https://warcraft3.info/articles/394/warcraft-3-beyond-apm-a-brief-exploration-of-in-game-statistics)。
该页是 JS 渲染的；其文本在
`https://warcraft3.info/api/v1/articles/394`。

- **Unit Score** = 该玩家所曾拥有的一切的金币 + 木材
  （训练、雇佣、建造、**升级成** —— 一座 Keep 计整个价格、
  脚本创建、随地图摆放）
  + 每个被杀的敌方或中立单位 / 被夷平的建筑的同值。
  一次英雄击杀值 1005 × 其等级。
  召唤物不计分。
  **这条规则的证明：** 文章里四个起始分
  （Undead 1005、Human 965、Orc 945、NE 825）
  从 `UnitBalance.slk` 精确算得出，
  不死族那份还包含 Haunted Gold Mine
  —— `tools/tests/sim-score-test.cjs` 钉住它，
  而一局真实 Echo Isles 以 945 / 965 开局。
  **未复现：** 文章里未解释的逐对象加成
  （Altar 270 对它的 230、
  首个英雄 550 对 525、
  "tier 2 or greater comes with a larger bonus"）。
  没给规则，所以我们只计成本。
- **Hero Score** = 获得的经验 × 10
  （条所移动的，`gainXp`
  —— 野怪掉落溢出的部分不算）。
- **Resource Score** = Gold Mined + Lumber Harvested。
  赏金和卖物品不是采矿。
- **Units Produced** 含起始单位和召唤物
  （不含 illusion、不含复活）。
  **Units Killed** 是敌方**与**中立；
  一次反补不是击杀；野怪不算任何人的击杀者。
- **Largest Army** = 使用中的人口峰值，
  每 sim 秒采样一次。**我们的** —— 没有东西定义它。
- **Heroes Used**：图标 + 等级，按经验排序
  （"不是按时间顺序"）。
  **Mercenaries Hired**：从中立建筑买来的非英雄单位
  （酒馆英雄是英雄）。
  **Items Obtained**：买到或捡起（powerup 也算）；
  英雄之间转交不算。
- **Gold Mined** 是**入账**的那些；
  **Gold Lost to Upkeep** 是被区间扣下的那些。
- **Resources Traded** 打印 `sent / received`
  （金币 + 木材）。**我们的** ——
  界面打印两个数字而没有任何来源说明是哪两个。
- **Tech Percentage** = 已研究等级 /
  该种族科技树提供的等级，向下取整。
  分母是从该种族起始单位**走**表走出来的
  （`researchableFor`）：
  Orc 29 和 Undead 27 与文章一致；
  Human 35 和 NE 31 比它的 36/32 各少一
  （它读的是 1.32 时代的界面；
  我们在最新的平衡性发行版上）。

## 多人

只有**权威**计数（LAN 客户端的 sim 从不步进）。
主机构造表，并把它塞进结束每个客户端游戏的
那条被转发的对话框里
（`DialogMessage.scores`，外加每个退出按钮一个 `score`
标志）—— 不放在快照里，
因为客户端在那个对话框到达的那一刻就挂断，
而一个对局中途对手的活数字属于侦察情报。
一个在**对局中途**退出的客户端没有过这样的对话框，
于是它**问**（`scorereq` → `scores`，
像聊天一样由中继盖章），
最多等 3 s 后就不带它走
（自己的座位事实、数字为 0
—— 一次退出绝不能挂在一条死线路上）。
表是纯数据；接收方自己盖 `viewer`。

经真实中继用两个无头客户端验证
（`?dev&map=EchoIsles&lan=host|join`）：
一个对局中途退出的客户端约 1.5 s 后拿到主机的数字；
一个战败客户端的 Quit 显示主机的表、
自己的行是金色、并配战败美术；
主机在 Continue Game 后继续采矿、杀了三只野怪，
而它的表没动。

## 美术，实测过

每个模型都是 FDF 的 0.8 × 0.6 盒中的平面四边形、
**没有镜头**（与加载界面一样），
于是场景就是一个正交窗口、界面挂在 `stretchRoot` 上：

- `ScoreScreen-Background.mdx` —— 剪
  `Scorescreen-5Button` / `Scorescreen-4Button`：
  表头**框**是被画上去的
  （`scorescreen-background-sort4.blp`）；
  FDF 的表头复选框只是盖在其上的热区 + 说明。
  Overview 是四框布局。
- `ScoreScreen-Tabs.mdx` —— `Tab1`…`Tab5`，
  选中的那片翻页。
- `ScoreScreen-TopBar.mdx` —— **一行**，
  0.0373 高（去掉边框 0.032）；
  其颜色是一条按动画
  `TeamColor00 Stand`…`TeamColor23 Stand`
  键控的 geoset 颜色轨。
  第一行挂在 FDF 的 TOPLEFT −0.11；
  行距 0.032（参考图里 675 下 36 px、768 下 40 px）。
- war3skins 的 `[Race] ScoreScreenVictory_V1` /
  `[Default] ScoreScreenDefeat` —— 那幅画；
  `ScoreScreenBannerWin/Loss` —— 名牌的金/银边框
  （0.19 × 0.0475，在条上居中）；
  `ScoreScreenPlayer<Race>` —— 种族标记
  （纹理 0.0282 × 0.0284，
  其 frame 在两种比例下都是 0.026 × 0.016）；
  `VictoryMusic_V1` / `DefeatMusic_V1` —— 音乐。
- 队伍号坐在标记的 frame **里面**
  （它暗色的右端）；
  名字从 0.031 开始；行文字是 0.012。
  你自己的行用 `StandardLabelTextTemplate` 金色打印。
- 英雄图标是 **GLYPH**：任何比例下都是像素上的方形，
  于是它们的宽度要从拉伸里减回去。
  其余一切拉伸。
- 排序高亮是 `scorescreen-tab-hilight.blp`，
  在**不透明**黑上带 `HighlightAlphaMode "ADD"`
  —— `fdf/render.ts` 的 `addedLight`
  把它变成光，否则它画出一根黑条。
- FDF 在面板上挂了一条 **SCROLLBAR**；
  它被移除，否则渲染器会把整个面板做成
  一个带屏幕边缘滚动条的滚动 frame。十二个座位装得下。
- 没有 Save Replay 按钮：
  OpenWar3 目前不记录回放，于是两个回放按钮都隐藏。

参考图以**第一列**从高到低排序打开
（没有一张截图点亮 Teams），
跨标签页保持该列的位置，
Teams 按队伍排序。
盟友颜色按钮用 `ALLY_FILTER_COLOR`
给条重新着色（你蓝、队友青、其余红）。

`window.openwar3.scoreScreen(table?)`（开发用）
把界面按上一张表或传入的一张重新立起来
—— 不必每次打完一局就能排版；
`lastScores()` 读上一张。
