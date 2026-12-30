# 存档

[English](../save-games.md) | 简体中文

议题 #159。一局单人游戏 —— 对战、自定义地图或战役章节
—— 可以从 F10 菜单的 **Save Game** 保存，
再从 **Load Game**、或 Single Player 菜单的
**Load Saved Game** 读回。
文件是 `.o3s`，放在 OpenWar3 数据目录里与 `replays/`
并排的 `saves/`（`%APPDATA%\openwar3\saves`、
`~/.config/openwar3/saves`）；
`pnpm dev` 下是仓库自己的 `.saves/`；
纯 web 构建里是页面的 IndexedDB。

| | |
|---|---|
| [`src/game/save/graph.ts`](../../src/game/save/graph.ts) | 每份存档所用以写出的对象图 codec |
| [`src/game/save/classes.ts`](../../src/game/save/classes.ts)、[`gameClasses.ts`](../../src/game/save/gameClasses.ts) | 能成为一局对局状态的每个类，及其非状态字段 |
| [`src/game/save/matchSave.ts`](../../src/game/save/matchSave.ts) | 根，以及写成 **KEY** 的数据表行（externals） |
| [`src/game/save/saveFile.ts`](../../src/game/save/saveFile.ts) | `.o3s` 文件与版本检查 |
| [`src/game/save/saveSink.ts`](../../src/game/save/saveSink.ts)、[`electron/saveStore.mjs`](../../electron/saveStore.mjs) | 文件落在哪 |
| [`src/jass/interpreter.ts`](../../src/jass/interpreter.ts) 的 `Trace`、`captureThreads`、`restoreThreads` | 脚本睡眠中的线程，作为数据 |
| `MapViewerScene.captureSave` / `applySave` / `captureScene` | 场景那一半 |
| [`src/ui/escMenu.ts`](../../src/ui/escMenu.ts) | F10 Save / Load 面板（`EscMenuSaveGamePanel.fdf`） |
| [`src/ui/saveMenu.ts`](../../src/ui/saveMenu.ts) | 一个存档的右键菜单，在两份列表上：Open file location、Delete |

## 存档是对局的记忆，不是回放

Warcraft III 自己的 `.w3z` 是引擎的记忆写下来，
我们的也是：读一份的代价就是加载地图的代价，
不管这局跑了多久。
（回放是另一种做法 —— 输入、重新模拟
—— 用那种方式读一个 40 分钟的章节要几分钟。）

让这成为可能的是：一局对局的状态是纯数据。
一个单位按 id 点名它的目标，
JASS 句柄是一个数字，
触发器按名字点名它的函数，
随机流是数字（`SimWorld.rngState`、`Mulberry32`）。
所以存档不是手写的"每个类有哪些字段"清单
—— 那份清单会在某天加字段时落后、且是静默地
—— 而是从三个根可达的整个对象**图**：

- `sim` —— 世界：每个单位、物品、尸体、矿、树、
  弹体、钱袋、科技、时钟、随机流、
  带盖印的寻路网格、荒芜之地；
- `rts` —— controller 的账本：结盟、
  迷雾（每个玩家**看见过**什么）、编队与选中、
  每个电脑的大脑（melee、Computer+、
  战役 `.ai` 在自己 JASS VM 上、
  野怪的施法）、发放 id 的预置单位索引；
- `script` —— 地图的 JASS VM：全局、句柄、触发器、
  计时器、任务、对话框、multiboard、
  game cache，以及它睡眠中的线程。

每个对象按身份只写一次，
于是加载后指向同一条记录的两个引用仍是一条记录。
图里有三类东西不是状态：

- **externals** —— 这局所由以建成的静态世界
  （对象表的行）。一个单位持有它类型的武器行，
  即持有一个指向"加载后的游戏从同一安装读取的数据"
  的指针，所以它被写成一个 key
  （`unit:hfoo/weapons/0`）并重新查回。
  一个寻路 **FOOTPRINT** 同理
  （`fp:<path texture>`，`SaveRegistries.footprints`）：
  场景的 `footprintFor` 缓存把同一个只读形状
  交给同类每栋建筑和每棵树，
  于是加载交回同一个对象
  —— 若写成数据，加载后的建筑会持有
  与共享那份并列的副本，
  内容相同、却仍能被状态哈希与存档那一局区分开。
- **wiring** —— 函数：钩子、回调、采样器。
  存档被载入的那局本就已有它们。
- **opaque / transient** —— WeakMap、GPU 实例、
  DOM 节点；以及每个类里 `classes.ts`
  列出的字段（缓存、静态表、
  controller 的画面与输入状态）。

有一件在途中的东西根本写不下来：
一次分片 **PATH SEARCH**（其工作集是暂存缓冲、
可通行性测试是闭包）。
`SimWorld.settleForSave` 在取图之前把它落地，
于是被保存的那一局和它的每一次加载 alike，
单位都提前几步拿到路线。
这让"取一份存档"成为对局的一个**输入**，
并作为一条记入回放（`settle`，docs/replays.md；议题 #365）。

## 加载是写**进**一局对局

一份存档被载入地图自己的起点：
同一个文件、同一份已解析的 config（种子与掷出的种族）、
预置单位连身体一起被收养、脚本被解析
—— 但 `config()` 和 `main()` **不**跑
（`loadMapScript` 的 `restore`）。
电脑按座位日志重新入座
（`RtsController.aiSeatLog`，按顺序的每个 `StartMeleeAI`），
懒创建的对象被创建（`prepareForLoad`），
然后 codec 把保存的图**就地盖**在那局上：
当同类时，一个保存的对象被写进
站在同一位置的新对象里
—— 这正是一个重新加载的 VM 保住其引擎钩子、
迷雾覆盖层继续持有活视野网格的方式。
只有类实例、以及直接由某个实例所持有的容器被复用
—— 再往深一层一个值可能是**共享**的
（`JNULL` 是每个 null 全局背后同一个对象），
复用它会把一个保存的句柄写到其他每个全局的 null 上。

随后**画面**被对账（`RtsController.reconcileAfterLoad`）：
一条其单位不在存档里的条目被退役，
一条其单位变了类型的被换模型，
每个没有身体的单位得到一具。
枯竭的矿、倒下的树、打开的门、
地面物品、尸体、在途弹体、
脚本给单位改的外观和特效都以同样方式放回。
脚本放在**这个屏幕**上、别处谁也不记得的那些也一样，
因为它的 `main()` 不会被再跑一遍：
天空、水面、小地图自己的画面（`BlzChangeMinimapTerrainTex`）、
它的镜头（`ScriptCamera.snapshot`）、它的混音与音乐、
正在说的那句台词、doodad 动画、
它移除、隐藏或设为无敌的可破坏物（`destFlags`），
以及每一个开关（`ScriptSwitches`：选择、遮挡、控制台、
小地图的按钮……）。
**这类一个新的 native 需要 `captureScene` / `applyScene` 里的一行**，
否则读档后显示的是地图的默认值。

同样这些行也服务于一次 replay 的 keyframe
—— 就地盖在本局较晚的一刻之上 ——
所以每一行还必须能说**什么都没有**：
存档没有的那个外观要被拿掉、而不是留着不动。
不能撤销的（被移除的可破坏物、被改的地形）
由 `inPlaceRefusal` 拒绝，回放改为把对局重新铺一遍。

地图自己的 UI **FRAME**（`compat/frames.ts`）是图的第四个根，`frames`：
它们正是脚本句柄所指的对象，
于是与脚本一起按 identity 写下，
由 `restoreFrames` 挂回模型。

一份存档保留它所玩的那个 balance patch；
`exitToMenu` 把玩家的放回去。
一份读不进来的存档会说明原因，
在菜单上或消息区里（`loadOrExplain`，main.ts）。

文本标签、任务、排行榜、multiboard、
计时器对话框和对话框什么都不需要：
场景每帧从恢复的运行时重画它们。

## 线程

一个睡眠中的 JASS 线程是一串 JS generator，
而 generator 写不下来。
于是线程上每个 generator 都在该线程的 `Trace`
里把位置保存在一条纯记录上
—— 它在哪条语句、已求值的实参、
所取的分支、它的局部变量（`TraceRec`）。
一个挂起线程的 trace 说明它的每一帧等在哪。
加载时以该 trace 作为 `resume`
重新启动同样的 generator：
每个取回自己的记录并跳到原处，
而最内层那个 —— 等待 —— 像跑完了一样返回。
一层若没有自己的状态就不保留记录；
capture 与 resume 走同一棵树，
于是它们对哪些层有状态意见一致。

一个停在 **LUA** 协程里的线程无法被描述，
而一张 Lua 地图自己的状态住在 Lua VM 里，
所以 Lua 地图不能存档（`saveRefusal`）。

## 版本

头里带 OpenWar3 版本、其 commit 和 **SIM FINGERPRINT**
（`tools/sim-fingerprint.mjs`，回放所带的那个哈希）、
游戏文件与 edition。
只有**游戏文件**被检查（1.30.4 —— 唯一目标，
但也照查）以及 edition（两者读不同的对象表）。
一份来自别的 OpenWar3 构建的存档原样加载，
不询问也不警告（开发者的决定）：
多数发行版不改变存档所持有的任何东西，
而真改了的那次只是载入一局不太对的
—— 头里仍写着哪个构建写的它。
一份存档还按路径和哈希点名它的地图、
它的战役章节（于是加载后的一次胜利仍被记功，
Continue 仍接着走），以及它的平衡补丁。
一份游戏在那之后新增的字段不在文件里；
某个类的字段保留一局新对局给它的值
（`decodeGraph`），
只有普通记录里缺的字段被当作不存在。

## 不可保存

多人游戏、一次回放、一局已结束的对局、
加载界面，以及一张 Lua 地图
（`MapViewerScene.saveRefusal`）。
一次回放不能被它的观看者保存，
但它**自己**保存自己：
一次 seek 往回加载所读的存档点
（`replayKeyframe`，docs/replays.md "Going back: keyframes"）
正是这个 codec 的输出，
在没有 path search 在途时取得，
于是没什么需要 settle。
一次加载的对局不记录回放：
回放是从**起点**开始的输入。

## 验证

无头，在 `pnpm sim:test` 里：

- `tools/tests/save-jass-test.cjs` —— 一个停在线程可等待的
  每种地方的脚本（带局部变量和局部数组的嵌套调用、
  循环中途、在一个左操作数已取值的表达式所调函数内、
  `if`/`else` 体、计时器处理器、
  触发器的第二个动作、`PolledWait`、
  被收养的 `ExecuteFunc`），
  经真实 JSON 在六个时刻保存并载入一个全新 VM：
  其整个运行时在之后十秒的每一步都等于保存那个，
  说同样的话，且移动了一个唤醒时刻的存档会被抓到。
- `tools/tests/save-ai-script-test.cjs` —— 一个战役电脑
  （Human02 的 `h02_red.ai`，跑在 common.ai 上，
  其自杀波睡在 `PrepSuicideOnPlayer` 里）
  在四个时刻保存并重新入座：
  同样的 119 条指令、同样的状态，到十分钟。
- `tools/tests/save-sim-test.cjs` —— 两个小队交战，
  在四个时刻存进一个空世界：
  回放状态哈希和整个编码世界到结尾每一步一致；
  一个被拨动的血量会被抓到。
- `tools/tests/save-file-test.cjs` —— 容器、
  只读头、版本检查，以及存储的规则
  （名字是一个文件、绝不是路径；写在旁边再移过去）。

实机，在针对真实 1.30.4 安装的无头 Chrome 里
（开发构建的 `devStateHash` —— 每个根、每个字段
—— 在被保存后继续跑的那局与从它加载的那局之间
按固定步比较）：

- Echo Isles，两个 Insane Computer+，
  在 0:30 和 3:00 保存：加载时一致，
  之后每个检查点都一致。
- Rise of the Naga，1:30 保存（跳过开场）：
  加载时一致，到 2:20 的十次检查都一致。
- Rise of the Naga 在 0:30、过场**中途**保存：
  加载时一致，信箱边与传输回来，过场的线程续上。
  一段过场随后每次跑都会漂，
  不管有没有被保存
  —— `TriggerWaitForSound` 等的是真实音频解码
  —— 这正是拿上面那次 gameplay 跑来做比较的原因。

- Echo Isles，两个 Insane Computer+，
  每秒 20 步，在 3:00 保存：
  加载时以及之后 45 s 的十次检查都一致，
  除了 `mapFlags` —— 它的 `MAP_RELOADED` 位
  说明它被加载过。

一份存档不携带步率：它的时钟以游戏**秒**计，
所以一份在规则跑 60 Hz 时做的存档
加载后按 20 继续打。

比较所略去的，因为它随**帧**而非步移动：
sim 的渲染队列（打击、爆发、挥击 —— 每帧 drain 一次）、
一个视角的 `visible` 层（迷雾 pass 按实时节流重采样）、
观战者 APM 窗口，以及已安装的钩子。
