# 手柄支持

[English](../gamepad.md) | 简体中文

议题 #162。Warcraft III 完全没有手柄支持，
所以**映射是开发者的、不是游戏的**。
而每个按钮*做什么*仍是游戏的，
因为一次手柄按下被转成
鼠标或键盘本会给出的输入、并过同样的门。
[`src/ui/gamepad.ts`](../../src/ui/gamepad.ts)
是整个子系统。
它从 `main.ts` 启动一次、
在页面整个生命周期里轮询，
因为一个手柄可以在任何界面配对。

## 映射（标准布局，PlayStation 命名）

| 按钮 | 做什么 | 怎么 |
| --- | --- | --- |
| 左摇杆 | 移动光标 | 一个画出来的虚拟光标 + 合成 pointer 事件（见下） |
| 左摇杆按下 | 居中到选中，在**释放**时 | `GamepadMatchHost.jumpToSelection` |
| 右摇杆 | 平移镜头，360° | `gamepadPan()`，与方向键一起被 `updateCamera` 读取，速度为其 `PAD_PAN_SCALE`（¾） |
| 右摇杆按下 | 居中到最后一条通知，在**释放**时 | **Space** 键，轻敲 |
| 两个摇杆同时按下 | 打开聊天行（键盘浮在它上面），或不发送地关掉它 | `GamepadMatchHost.toggleChat` → `GameHud.padToggleChat` |
| X | 左键（或按下命令卡选择器的按钮） | 光标处的 pointer/mouse 事件 |
| R1 | 右键 | pointer/mouse 事件，button 2 |
| O | 取消 | **Escape** 键 |
| Square | 在光标处攻击移动，无准星 | `padAttackMove`：命令卡自己的 Attack，一步内 armed 并瞄准 |
| Triangle | 选中的下一个子组 | **Tab** 键 |
| D-pad | 移动命令卡选择器 | `GameHud.padCardMove` |
| L1 | 选中下一个闲置工人 | **F8** 键 |
| L2 | 轮切你的建筑 | `RtsController.cycleBuilding` |
| R2 | 选中全部军队 | **"-"** 键（于是双击与按住跟随一并带来） |
| Start | F10 菜单（配对一个未配对的手柄）；跳过过场 | **F10** 键 —— 过场立着时（`inCinematic`）是 **Escape** |
| Select | Quest Log | **F9** 键 |

**打字。** 在一个文本域上按 X
（档案名、LAN 游戏名、聊天行）
会点进它并在旁边立起一个屏幕键盘
（[`src/ui/padKeyboard.ts`](../../src/ui/padKeyboard.ts)）。
它开着时 D-pad 走它的键、
X 打一个、Square 是 Delete、
Triangle 是空格、Start 是 Enter
（编辑框的提交、聊天行的发送
—— 它作为真实按键派发，字母不是），
而 O 收起它、保留文字。
左摇杆把 X 拿回给光标，
点一个键会打出它、鼠标或手柄都行。
文字以 `setRangeText` 加一个 `input` 事件
进到 caret 处，
那是每个编辑框所监听的，
且字段自己的 `maxLength` 生效。
它披着 tooltip 板的外衣（`dressAsGameTip`）
—— WC3 里没有一样东西是键盘
—— 并在字段失焦或离开页面时自行关闭。

一个有键的按钮**就是**那个键。
它作为真实 `KeyboardEvent` 派发到
被聚焦元素、按手柄按钮被按住多久就保持多久，
于是继承按键处理器本就有的每道门：
过场、停下的对局、模态、
正在被输入的聊天行。
只有没有键执行的动作
才经 `MapViewerScene.installGamepad` 装上的
`GamepadMatchHost`，
且其中每个先问 `canAct()`。
那是 `GameHud.acceptsInput()`
—— `onKey` 所问的同样那些门
—— 外加 `hardPaused`。

## 虚拟光标

页面挪不动 OS 指针，于是光标是画出来的。
两件事让它不至于变成第二套输入系统：

- **它在事件对事件的意义上就是鼠标。**
  `pointermove`/`mousemove` 发到该点下的元素，
  边界事件（`over`/`enter`/`leave`/`out`）
  像真实指针那样在祖先链上触发，
  而一次按下是
  `pointerdown`/`mousedown` →
  `pointerup`/`mouseup` →
  `click`/`contextmenu`。
  按住的 X 持续给它所按下处的元素发 move，
  即真实按下所具有的隐式捕获，
  于是按住 X 能拖出选中框。
  事件带 `pointerId: 1`，
  因为 Chromium 把鼠标的 id 视为始终活跃。
  任何别的 id 都会让 canvas 的
  `setPointerCapture(e.pointerId)` 抛错。
- **它戴着页面所要求的那个光标。**
  每 100 ms 读它下方元素计算后的 `cursor:`
  并在该图自己的热点处画列表里第一张图。
  于是种族护手、armed 准星和着色的悬停手
  都来自已存在的规则
  （`applyRaceCursor`，`ui/cursor.ts`），
  而 `cursor: none` 恰好在
  边缘滚动人字标和所携带物品
  取代鼠标光标处把它隐藏。

**OS 指针由一层纱隐藏。**
页面既挪不动也去不掉 OS 指针，
于是手柄驱动期间，
一个透明全页层（`#gamepad-veil`，
在一个压过所有其他 cursor 规则的 ID 下带
`cursor: none !important`）坐在它与页面之间。
一条全局 `cursor: none` 规则不行：
画出来的光标从页面自己的 `cursor:` 值读图，
那样每个元素都会报 "none"。
手柄的事件穿透这层纱做命中测试
（`hit`，经 `elementsFromPoint`），
于是仍能到达下面的东西。
在一个静止的鼠标下升起这层纱，
会让浏览器从 OS 指针原先所在处
发出真实 `pointerleave`/`mouseout` 事件，
而那通常正是手柄刚进入的元素。
所以纱立着时这些事件在 window 处被拦住，
否则手柄的悬停 tooltip 会立刻又落下来。
一次真实鼠标移动、按下或滚轮格
会把纱拿走；
做到这件事的那次按下或滚轮格
就花在它上面了。

`:hover` 看不见一个合成指针。
那些向 DOM 问某样东西是否仍被悬停的地方
改调 `isHovered(el)`
（命令 tooltip、属性板、`gameTip`），
而样式表的悬停光晕有 `.pad-hover` 孪生。
若你加了一条要紧的 `:hover` 规则，
也给它一个 `.pad-hover` 孪生。
一次可信的鼠标移动把虚拟光标收起。

## 被锁定的鼠标（桌面应用里的全屏对局）

同一个画出来的光标，
正是桌面应用全屏对局期间**鼠标**所驱动的
（[`src/ui/mouseConfine.ts`](../../src/ui/mouseConfine.ts)）。
Warcraft III 在全屏时把指针限制在自己的屏幕内，
这正是往边缘一甩会停在边缘滚动带里的原因。
页面限制不了 OS 指针，
于是它把指针**锁**住（Pointer Lock）
并在这里画光标，
由移动增量挪动、钳制到窗口内。
每个可信鼠标事件在 window 的捕获阶段被拦住，
并经 `virtualMouse` 在画出的那个点重放，
带着它的修饰键和点击计数。
那些重放是不可信的，
于是它们跑在 `relayingMouse`
（`ui/inputSource.ts`）里，
而重放的输入轨迹仍写 "click"、不是 "gamepad"。

锁定特有的三件事：

- **锁定下 pointer capture 被拒绝**
  （Pointer Events 规范抛 InvalidStateError），
  于是锁定时
  `setPointerCapture`/`releasePointerCapture`
  什么都不做。
  画出来的光标自己的捕获
  （`captureEl`，从第一个按钮按下到全部抬起）
  干这份活。
- **Escape。** Electron 先把每个键发给
  Chromium 的 exclusive-access manager。
  在那里锁定下的一个 Escape 会释放锁并被吞掉，
  于是游戏永远看不到它的 keydown。
  keyup 确实到达。
  一个之前没有 keydown 的 Escape keyup，
  且发生在一次并非我们自己释放的锁之后
  不到 1.5 s 内，
  会把它的 keydown 重放出来。
- **仅在被要求时：** Options → Gameplay →
  "Confine Mouse"（两个面板上都在
  "Disable Mouse Scroll" 旁边；
  窄的 F10 面板上这一对是居中的一行），
  默认关闭。
  一个页面画出的光标只在游戏画帧时移动，
  于是它拖在鼠标后面，
  在 144 Hz 显示器上读起来像整个游戏变慢了。
  那行的 tooltip 说明了这点。
- **何时：** 仅桌面应用、
  窗口铺满屏幕时，
  从加载屏抬起直到对局被 dispose。
  锁在那时请求、
  并在每次可信 pointer 释放时再请求一次，
  这正是 Alt+Tab 之后它回来的方式。
  `?dev&confine` 在开发服务器的浏览器标签里
  强制它，供经 CDP 测试。

## 配对

Gamepad API 只在某个手柄的一个按钮
于页面聚焦时被按下过之后才暴露它。
看见一个手柄与配对它不是一回事：

- 若看见手柄而没配对任何，
  通知栈说 "press START to pair"。
  栈坐在 fps 条上方，
  条立着时被条的高度抬起。
- 一个未配对手柄上的 **Start** 配对它。
  那次按下被配对用掉，
  于是不会同时打开 F10。
- Options → Gameplay → **Detect Gamepad**，
  仅主菜单的 Options 上有
  （F10 面板把位置给了 "Maximum Zoom:"；
  Start 仍在对局中途配对一个手柄），
  监听十秒。
  任意手柄上第一个被按下的按钮配对那个手柄。
  按钮灰掉、在自己的标签上倒数
  （`bindGamepadButton`）。
- 有手柄配对着时，
  同一个按钮读作 **Unpair Gamepad**。
  按下它释放手柄所持的一切、
  拿走它的光标、纱和命令卡框，
  把游戏放回鼠标键盘。
  手柄保持连接，
  且不再为它抬起 "press START to pair" 那行
  （`quiet`）。
  START 或 Detect Gamepad 再次配对它。
- 一个**会话中途**打开的手柄无需特别处理。
  Chromium 盯着 udev、
  设备一连上就带进来，
  而游戏在每个界面每帧轮询 `getGamepads()`。
  这用一只蓝牙 8BitDo SN30 Pro+ 实测过：
  关掉时游戏说 "Gamepad disconnected."，
  再打开说 "press START to pair"。
  不过页面只在某个按钮按下之后才看见手柄，
  而第一份带着手柄的快照显示没有按钮被按。
  所以那第一次按下永远读不成 Start。
  因此 Detect Gamepad 监听期间，
  手柄的出现被算作它的按下、并完成配对。
- 一次只配对一个手柄。
  它断开时先释放每个按住的按钮，
  于是一个拖到一半消失的手柄
  不会留下卡住的选框或跟着军队跑的镜头。

## 命令卡选择器

D-pad 在 4×3 卡上移动一个金框，
而它当值时 X 按下它下面的按钮、
并显示其 tooltip。
动左摇杆把 X 交还给光标。
按下一个会 armed 某样东西的按钮
（一条指令、光标上的建筑）
也把 X 交还，
于是下一次 X 在世界上瞄准它。
选中或卡页变化时框重新起始：

- 在一个单位的卡上从**左下**槽起始
  （工人的 Build、士兵的 Hold）；
- 在一个建筑的卡上从**左上**槽起始，
  商店和酒馆同理；
- 一个子菜单（建造列表、技能页）
  也从**左上**起始。

## 菜单

每个菜单都能只用 D-pad 走遍。
一个金框（`.gamepad-focus`）
一次坐在一个控件上：
按钮、下拉框、复选框、滑块、
列表行或编辑框。
D-pad 把它移向该方向上最近的控件，
X 按下它（`focusStep` / `neighbour`）。
什么算控件是从**页面**读出来的
（`FOCUSABLE`）：
它必须可见、启用、
且在自己中心处位于最上层。
最后那项测试无需一份界面清单
就限定了这次行走。
一个对话框的 scrim 盖住它后面的屏幕，
一个正在淡出的面板点不到，
于是两者上都没有东西可被选中。
一个列表行改由它的 **LIST** 判定，
于是滚动出视野的行仍可到达、
并在框到达时被滚进来。
在滑块上，左右每次经滑块自己的方向键
转五步；上下不理它。

框与光标是同一指针的两种形态：

- 一次 **D-pad 按下**显示框、把光标收起。
  第一次按下只显示它，
  落在光标原来所在处最近的控件上；
- **左摇杆**收起框、在框原处把光标带回来；
- 一次**真实鼠标移动**把两者都收起。

框立着时手柄的 pointer 事件落在框的中心。
于是 X 是对该控件的一次点击、
R1 是右键，
而控件自己的悬停光晕和 tooltip 随之升起。
当控件消失（界面换了、对话框关了），
框移到取代它的东西上最近的控件。

**一个被按下的按钮立刻把框收起**
（`focusPressed`）。
一个菜单按钮通常会把它整个界面送走，
而面板滑出时框站在一个死按钮上
读起来像手柄还指着它。
所以它在 X 按下的那一帧消失，
并要么在 X 抬起 `FOCUS_SETTLE_MS`（250 ms）后
回到**同一个**按钮（若它仍活着），
要么在下一界面落地且可按后
回到其上最近的控件
（到达的界面在那之前是
`fdf-screen-inert`）。
实测：Single Player 上 X 后 7 ms 隐藏，
档案界面落地后 50 ms 回来。
一个死**界面**
（overlay 上的 `fdf-screen-disabled`/`-inert`）
也会在两次 200 ms 全量检查之间把框收起，
于是用 O 退出也不会把它留下。

**摇杆按下和弦。** L3 和 R3 在**释放**时触发、
不是按下时，
因为两者同时按是第三个按钮：聊天行。
属于和弦的一次释放什么都不触发，
于是打开聊天既不跳镜头、
也不居中到一条通知。
任一摇杆都可以先按。

**D-pad 驱动哪一个：** 一个开着的下拉框最先。
此后它在每个 glue 界面上走菜单，
且在对局中 F10 面板或对话框立着时也是
（`menuNavigation`）。
否则，在对局中，它驱动命令卡。

## 下拉框

一个打开的下拉列表是一个
`.fdf-popup-menu`（`ui/fdf/widgets.ts` 的
`buildPopup`），
且任何时候只有一个开着。
于是手柄从页面找到它、
而 widget 对手柄一无所知。
每个 pulldown 得到同样待遇：
大厅的种族、队伍、颜色和 handicap 菜单、
Options 各行，以及脚本的对话框。
配对手柄时，一个打开的列表
在已选中的那项上戴命令卡的金框（`.pad-sel`）。
然后：

- **D-pad** 上下走框、按住重复，
  于是长列表能滚；
- **X** 以那一项自己的点击选中框住的选项；
- **O** 不选地关掉列表。
  它在这里**不**充当 Escape，
  那还会从下拉框所在面板退出去。

左摇杆把 X 交还给光标，
与命令卡那里一样。

## 建筑轮切（L2）

它先访大厅、再祭坛、
再按层级逐个单位生产建筑、
再升级建筑、再塔、再商店、
再其余每栋建筑（农场、Moon Wells、
Ziggurats、burrows），
每按一次一栋。
一组内顺序是层级、
再建筑落成的顺序。
每组都从数据读出
（`RtsController.buildingRank`）：

- **hall：** `TownHall` 分类；
- **altar：** `Revive`；
- **producers：** `Trains`；
- **upgrade buildings：** `Researches`；
- **towers：** 一次攻击（`weapsOn`），
  或一份带攻击的建筑的 `Upgrade` 清单
  （Scout Tower）
  —— 但不含 Orc Burrow（它的 `Abun` 驻守）
  也不含 Ziggurat（它产人口）；
- **shops：** `Makeitems`/`Sellitems`
  （在攻击之前问：Ancient of Wonders 有一个）；
- **其余：** 其他一切。

层级来自 `Requires`，
经大厅链和 `TWN2`/`TWN3` 伪科技。

## 通知（R3 / Space）

Space 环（`noteSpacebarPoint`，
八个点、最新在前）
本就装着小地图 ping，
其中包括每次对你基地的突袭，
以及脚本的 `SetCameraQuickPosition`。
议题 #162 加上你的**完成项**：
一栋建筑起来、一个单位训练完、
一次研究或结构升级完成（`noteCompletion`）。
右摇杆按下是 Space，
于是键盘走同一个环。

## 没有手柄时怎么测

在页面加载前打桩 API
（CDP 的 `Page.addScriptToEvaluateOnNewDocument`）：
定义 `Navigator.prototype.getGamepads`
返回一个
`{ index: 0, connected: true, mapping: "standard",
axes: [0,0,0,0], buttons: [{ pressed }, …] }`
对象，
再由测试翻它的字段。
那会驱动真实的轮询、配对、光标和每条映射。
一次可信的 CDP `Input.dispatchMouseEvent`
接一个很小的摇杆推动，
就把虚拟光标精确放到你要的位置。
