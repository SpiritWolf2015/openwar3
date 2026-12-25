# 观战者 HUD

[English](../observer-hud.md) | 简体中文

议题 #168。一个观战者（Custom Game 界面的 Observer Mode，
或一局 LAN 游戏 Observers 板凳上的座位，
`MeleeConfig.observer`）不再拿到玩家的控制台。
它拿到的是 [`src/ui/observerHud.ts`](../../src/ui/observerHud.ts)，
由 [`src/game/observerView.ts`](../../src/game/observerView.ts) 供数。

## 布局是开发者的；零件是游戏的

1.30.4 除了 `UI\FrameDef\UI\ObserverPanel.fdf` 的三个控件
（视野下拉框以及 Fog of War 和 Auto Camera 复选框）
之外没有附带任何观战者 HUD。
所以安装里没有任何东西说明什么该放哪儿。
布局是从盖在一局真实对局上的三份草图里选出来的
（"B, Scoreboard"）：

| 位置 | 是什么 |
| --- | --- |
| 左上 | **Menu (F10)** 与 **Log (F12)**（`KEY_MENU` / `KEY_LOG`，与按键相同的门），然后是**生产面板**：一个下拉框在 *Production*（每座建筑手上的活和每座正在起的建筑，秒数像冷却那样打在中间）、*Units*（`SCORESCREEN_TAB1`，按类型统计的现役军队及数量）和 *Upgrades*（已研究的，按到达的等级）之间切换。 |
| 上中 | **计分板**，勋章石桥两侧各一张表：颜色、种族、名字、金币、木材、人口、APM。两个队伍时每侧一队；其他任何分法把座位的前一半放左边。对局时钟坐在勋章下方 —— 而一个**玩家**在除战役章节外的每种游戏里、在同一位置拿到同一个时钟（`hud.ts` 的 `matchClock`，不按本文件的 `OBS` 数字）。 |
| 左下 | **小地图**，其选项按钮排成一列。这些是控制台自己的元素，被*收养*而非重建，于是每次点击和热键的行为与从前一致。 |
| 下中 | **英雄面板**：最多四个玩家并排。每列的下拉框挑它显示谁的英雄，挑一个已在另一列显示的玩家会交换两列。每个英雄行放肖像及其等级、HP 与魔法条、按等级排的已学技能、六格腰带。面板高度够放三个英雄。 |
| 右下 | 一个**极简选择**读数：名字、等级和职业、HP/魔法条、英雄的紫色 **XP 条**（条上带数字：本级已得经验 / 本级跨度）、图标、Damage/Armor、英雄腰带 —— 然后是 **Status** 行，按控制台信息面板的画法：游戏自己的 `COLON_STATUS` 标签（"Status:"）与 buff 自己的 `Buffart` 图标排成一行，每个在悬停时自报名字（`HudSelection.buffs`，即 hud.ts 的 `renderStatus` 所画的列表）。该行在面板里始终占位、只在单位什么都没带时隐藏，于是一个 buff 落地不会在观战者眼前把腰带挪位。一座在干活的建筑改显示它的**活**：正在造的东西的图标、带动词和秒数的建造条（`CONSTRUCTING` / `TRAINING` / `RESEARCHING` / `REVIVING`；一次层级升级读它将变成的名字），以及排在后面的活。观战者正是靠这个看出一座祭坛在带哪个英雄、以及那是雇佣还是复活。**Auto Camera** 立在它上方、没有面板，因为它所属的回放面板是给回放用的，而目前还没有回放。 |

HUD 所*由以建成*的材料是游戏的：

- **每个面板**都是 tooltip frame
  （`ToolTipBorder` / `ToolTipBackground`，
  hud.ts 的 `TOOLTIP_BOX`）。
  填充即元素本身。金色描边坐在一个被
  `--tt-bg-inset` 拉到它外面的伪元素上，
  于是石板躺在描边后面。
  把填充裁到边框的 padding box 反而会在两者之间
  留出一圈地图；草图就有那个 bug。
- **每个下拉框和按钮**用
  `EscMenuButtonBackdropTemplate`，
  按 `ObserverVisionMenu` 自己的尺寸
  （0.024 高、`BackdropCornerSize 0.0125`、
  insets 0.004、`PopupButtonInset 0.01`、
  `EscMenuTextFont` 0.011）。
  填充画在 insets 之内、边缘文件盖在整个 frame 上，
  即 FDF 的两层。
- **种族标记**是计分界面的
  `UI\Glues\ScoreScreen\scorescreen-player-<race>.blp`，
  一幅横跨 64² 纹理中部的 2:1 带框肖像，
  画成 2:1 的横幅。
- **资源图标**是 tooltip 的花费图标
  （`ToolTipGoldIcon` 等）。
  资源条自己的 `ResourceGold.blp` 没有 alpha 通道，
  在石板上画出一个黑方块。
- **每个计数**（军队规模、技能等级、升级等级、
  充能、英雄等级）都用控制台的数字框
  （`.hud-count-badge`）。
- **每个图标在悬停时自报名字**经 `setGameTip`。
  技能和升级读 "Name (Level N)"（`INFOPANEL_LEVEL`），
  英雄读 "Proper Name — Level N Class"
  （`INFOPANEL_LEVEL_CLASS`）。
- 点一个英雄、一座在干活的建筑或一个单位类型
  会选中它并把镜头居中到那里
  （`HudDriver.observerFocus`）。

石制控制台的去处：`ConsoleUi.setObserver`
只保留勋章和它的桥（`.fdf-observer`），
而 `.hud-observer` 隐藏控制台的各区。

## 数据，以及唯一一条过线的通道

`observePlayer` 从单位记录里读出一切：
英雄（按雇佣顺序，即 sim-id 顺序）、已学技能、
腰带、队首、建造中和军队。
这在 LAN 客户端上也成立，
因为一个观战者的视角揭开地图，
于是它的载荷携带每一个活着的单位。
人口由那些单位推导（`Authority.foodFor`）。

有三项读数不在单位记录上，
而一个玩家的快照刻意只带接收者自己的：
**钱袋**、**研究**和**阵亡英雄**。
另一个玩家的那几项属于侦察情报。
这个理由不适用于对局之外的人，
所以观战者的载荷带第四条通道
`WorldSnapshot.watched`。
主机只为板凳座位构造它
（`RtsController.watchedFor`，
经 `HostSources.watchedFor`）。
客户端按发来的样子保留它，
并在 `observerView` 里读它、而非写进自己的账本。

**APM** 在 `Authority.execute` 处计数，
那是每个座位被接受的动作都要过的唯一一道门，
所以人和电脑按同一条规则衡量。
一个动作是一次**手势**、不是一条指令：
选中十二个单位后右键会发十二条 `order`
却只算一次（每玩家每 sim 步一次）。
**选中**也算 —— 一次点击、一个框选、Tab、
英雄栏、F8、设置或召回一个编队
—— 作为无状态的 `select` 指令发给权威
（`RtsController.selectionAction`），
它什么都不改、也不是一个被应用的输入，
于是主机和一次回放按选中机器那样数它们。
这个数字是游戏时间上一分钟的滚动窗口
（`src/game/apm.ts`），是我们的。
LAN 上是主机的读数，随通道同行。

## 颜色

一个座位的色块（计分板、生产标签、英雄下拉框）
是它单位**此刻穿着**的颜色
`RtsController.unitColor`，而非其槽位颜色。
盟友颜色过滤器处于模式 3 时，
观战者的世界按每队一种颜色涂装
（`observerTeamColors`），
而一个取槽位颜色的色块于是会点名
一个场上没有任何单位穿着的颜色。

魔法蓝（`#2a6cf0`，hud.ts 的 `STATBAR_TINT.mana`）
是开发者从这些草图里挑的。
它现在给每条魔法条着色：
单位上方的浮动条、英雄条和编组网格。
游戏自己的 `ManaBarConsoleSmall.mdx` 紫色
在石板上读起来近乎黑色。

金币和木材按整数打印（`observePlayer` 向下取整）：
钱袋在 sim 里是浮点。

## 指针下的重绘

每项读数每秒刷新四次，
于是指针下的图标从一次刷新到下一次
必须是同一份活。
生产条按最早优先，
而它过去按所打印的**整**秒排序：
显示同一个数字的两份活打平，
平局由谁先跳过那一秒打破，
于是两者每秒交换位置。
指针下的图标、及其悬停名字随时钟翻转。
它现在按精确的剩余秒数排序（`productionOf`）。
每个队首按同一速率跳秒，
于是那个顺序只在一项活开始、结束或停滞时改变。
槽位也按各自的活做 key（`syncKeyed`），
于是列表真重排时槽位仍保住自己的活，
且只有位置不对的元素才被移动。

## 测试

- `tools/tests/observer-view-test.cjs`（在 `pnpm sim:test` 里）
  钉住各项读数（雇佣顺序、带复活秒数的阵亡英雄、
  三英雄上限、队首最早优先、
  按等级的研究、军队的排除项）和 APM 窗口。
- 实机：`?dev&map=TwistedMeadows&observe&ai=insane`
  入座四个电脑、本机为观战者，
  会把四列英雄全跑一遍。
