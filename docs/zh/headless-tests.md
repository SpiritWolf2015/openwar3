# 无头测试 —— 一次跑很多局，什么都不画

[English](../headless-tests.md) | 简体中文

**Headless Test Tool** 无人值守地跑一批真实 OpenWar3 对局：
游戏页面的隐藏窗口，每个按选定的种子和速度打一局。
每局被写成一份 replay、一份对局日志、
一份战斗日志（默认开）以及地图脚本的抱怨。
它是给地图作者用的（"我这图在这十二个种子上还打得下去吗，
两分钟而不是两小时"），也是给我们用的（AI 回归、确定性）。

工具自己的 README
（[`tools/headless-test-tool/README.md`](../../tools/headless-test-tool/README.md)）
讲怎么用。本页是引擎侧：一个无头实例是什么，
以及让它保持是**那场真实对局**的规则。

## 组成部分

| 部件 | 在哪 | 做什么 |
|---|---|---|
| 工具窗口 | `tools/headless-test-tool/ui/`（`headless-tests.html`，Vite 的第二个入口） | Setup 与 Runs 屏，由 `@openwar3/ui/dom` 和 `@openwar3/ui/dom/forms` 搭出 |
| runner | `tools/headless-test-tool/runner/` | 纯 Node：把一批展开成 job，一次打一**轮** `matches`、整轮结束才下一轮，跑 watchdog，随 run 完成写出输出文件夹，并提供 CLI |
| shell | `tools/headless-test-tool/shell/` | Electron 那一半：`ow3lab` 桥（`labPreload.cjs`）、隐藏实例及其 `ow3headless` 桥（`headlessPreload.cjs`） |
| 实例 | `src/headlessBoot.ts`、`src/headless/` | 游戏页面的第三种 boot（在游戏和 replay 窗口之后）：挂载安装、开起该 job 的对局、泵帧、上报，交回 replay 与分数 |
| 入口 | `electron/main.mjs` 的 `TOOL_MODE` | `--test-lab` 打开工具；`--headless-batch` 无窗口跑 CLI |
| 启动器 | `packaging/headless-tests-launcher.nsi` | Windows 安装文件夹里的 **OpenWar3 Headless Tests.exe**：启动 `OpenWar3.exe --test-lab` 然后退出。由构建的 `afterPack` 钩子（`packaging/after-pack.cjs`）用 electron-builder 自己的 makensis 编译，并由 `packaging/windows-installer.nsh` 放进 64 位安装。按开发者的选择没有 Start Menu 项、也没有快捷方式 |
| 图标 | `tools/make-icon.mjs` | 字标右下角缀 Lucide 的 `flask-conical`：给启动器的是 `build/headless-tests.ico`，给工具窗口的是 `public/headless-tests-256.png` |

runner 把"起一个实例"和"写一个文件"当作实参，
于是 `tools/tests/headless-runner-test.mjs`（CI，不需要游戏数据）
用假实例测它的全部。

## 一个无头实例就是那场真实对局

实例打的是玩家会拿到的那局：同样的 `startGame`、场景、sim、
地图脚本、两个 AI 和 replay 记录器。
只跳过**不是 sim 的输入**的那些工作：

- **什么都不画。** `MapViewerScene.setHeadless` 跳过 viewer 的渲染、
  HUD、小地图、迷雾覆盖层和音频。
  不解码贴图（`useHeadlessImages`、`render/assetSolver.ts`）。
  **模型仍会加载**，因为 sim 仍从它们读事实（见下面的"确定性"）。
- **帧来自一个计时器**（`src/headless/pump.ts`）：
  隐藏窗口的 `requestAnimationFrame` 会被节流或停掉。
- **速度就是 Sim Speed 作弊的**（`setSpeedBoost`）：
  每帧更多个固定的 1/60 s 步，绝不是更长的一步。
  任何速度下打出来的都是同一局。
- **起始按住自己抬起**，而这台机器看着它
  （`MeleeConfig.observer`）：每个座位都是一个电脑
  或一个从不行动的**闲置**的人。
  很多自定义地图只启动、或只统计它们脚本看作人的座位。
- **它结束于**以下最先发生的：
  - 对局已定胜负；
  - 地图脚本结束它；
  - 该 job 的游戏时间上限（`setHeadlessLimit`：sim 恰好在它处停止步进）；
  - runner 的墙上时钟上限；
  - watchdog：`HANG_MS`（120 s）内没有实例的消息。

## 确定性

工具能主张什么，实测于 Echo Isles、10 000 %、每局八个游戏分钟
（2026 年 12 月）。回放那一列是用工具自己的 "verify each replay" 选项量的，
它在自己的窗口里把每份 replay 播回来；该选项随后按开发者的要求被移除。
dev 构建的 `?dev&replaycheck=10` 仍能手工核一份 replay（docs/replays.md）：

| 座位 | 同一种子、局与局之间 | 每份 replay 播回同一局 |
|---|---|---|
| 两个 **Computer+ Insane**（兽族、人族） | 种子 99 和 4242：3/3 相同 | 是，48/48 次核对 |
| 两个**经典 Normal** | 种子 99 和 4242：3/3 相同 | 是，48/48 次核对 |
| 两个**闲置**座位 | 种子 99 和 4242：3/3 相同 | 是，48/48 次核对 |

一张 **Lua** 自定义地图也成立。
Legion TD 11.5-beta5（`war3map.lua`，
12 个闲置玩家座位对地图自己的 West/East Legion 电脑
和它们在两个 Kings 上的波次），10 000 %：

| 种子 | 局与局之间 | 回放 |
|---|---|---|
| 99 | 3/3 相同（脚本在 6:10 结束游戏） | 36/36 次核对 |
| 4242 | 3/3 相同（在 6:52 结束） | 41/41 次核对 |

一张 Lua 地图的 `math.random` 就是脚本的游戏流，
由该局的种子播种，
而它的 `os.time()` 从一个由该种子得出的日期起、按游戏时间走
（compat/lua/host.ts 的 `installRandom`、compat/lua/osLib.ts），
于是一个种子决定 Lua 地图的掷骰、和 JASS 地图一样精确。
这里没有**玩家**造的任何东西被检验：地图不给电脑座位任何事做。

不做回放核对时，另三个种子各一（7、4242、31337）
对两个 AI 也都是 3/3 相同。
在下面这些修复之前，Computer+ 的种子 99 在 3:00 局与局分开，
而每个电脑对局的 replay 在 2:00–3:10 分开。

三处修复把它带到这里。每一处都由这个工具找到，
后两处靠它的战斗日志和 dev 构建的状态 dump：

- **单位顺序。** 世界的单位 `Map` 按每个预置单位的模型到达顺序被填入，
  而 sim 遍历它，于是一份回放在 0:10 分开。
  `SimWorld.sortUnitsById()` 在起始按住抬起时、第一步之前跑一次。
- **多出来的第一步。** 新世界能在地图加载与
  `beginMatch` 取起始按住之间的缝里**走一步**。
  那道缝是搭设的 awaits，而帧会穿过它们跑。
  于是这局从世界的第二步数第 0 步，
  它的时钟（`elapsed`）快了一步。
  每个单位的索敌扫描按那个时钟定相位（`acquireRearm`），
  于是在第一次对野怪的战斗里，一个刚训练出的 Footman
  在不同的步上捡起目标。replay 的回放没走那多余一步，
  因为实时对局的时间上限停住了循环。
  闲置座位从不开打，于是它们的计时器从不显出这一点。
  世界现在从 `loadMap` 造出它的那一刻起被按住。
  这适用于**每**一局，不只是无头的。
- **召唤物的出生锁。** 两次实时 Computer+ 之间第一记不同的打击，
  是一枚召唤的 Water Elemental 的导弹晚了 0.2 s 落地。
  那把锁是 sim 仍从模型取的唯一一个事实：
  Birth clip 的长度，在身体**到达**时写下
  （`summonBirth` → `RtsController.beginSummonBirth`）。
  于是一次负载更重的运行在更晚的步上锁住它。
  一份 replay 把锁作为输入带着（`{k: "lock"}`，docs/replays.md），
  但两次实时运行各从自己的加载时机取它。
  一个无头世界现在等一具召唤的身体到了才再走一步
  （`MapViewerScene.bodiesOwed`），
  于是锁总是落在造出召唤那一步之后。
  一场屏幕上的对局不能等，仍在身体到达时取锁；
  它的 replay 把它作为输入保留。

一局手工打的也有种子：dev 工具（`/dev`）在每个 tab 下都带一个
**Copy** 按钮显示它（`DevToolsDrawer.buildSeed`），
而对局日志的头记下它，摇出来的那个也包括在内。
把它打进工具 Seeds 窗口的一个框里，重放那局的**掷骰**。
只有在没有玩家的手介入的地方，它才重放整局，
因为玩家的点击住在 replay 里、不在种子里。

同一个种子打不止一次是一次真正的检查。
如果两次运行分开，结果会说出在游戏第几秒，
而那就是引擎里一个确定性 bug。
打开战斗日志、diff 两次运行的 `.combat.log`：
第一行不同的那行点名单位和时刻。

## 一次能跑多少

每个实例是自己的 renderer 进程。
实测：四局 Echo Isles、每局两个 Insane Computer+ 座位、
八个游戏分钟、10 000 %，峰值：

- 每个对局 renderer **1.32–1.36 GB** 常驻；
- 整个应用 **6.4 GB**。

也就是固定的 1.3 GB（main、GPU 和工具进程）之外、每局约 1.3 GB。
工具按每局 **1.4 GB** 预算（`INSTANCE_BYTES`、`shell/tool.mjs`），
并建议 `min(cores − 1, free RAM ÷ 1.4 GB, 32)`。
在 8 核上，那四局的八个游戏分钟用 31 秒墙上时间跑完，
四个同时跑时每局约 15× 实时。

一个 32 位进程装不下，
于是工具在 `ia32` 上拒绝启动（i386 AppImage、32 位 Windows 应用），
而不是半跑半废。

## 战斗日志

对局日志（[docs/match-log.md](../match-log.md) 的 "Combat"）
在每局里把每一次打击数进一条 30 秒的 COMBAT 行。
打开工具的 **Combat log** 输出时，它还为每一次击打写一行 `HIT`，
runner 把那些行单独归档在
`run-NNN_seed-S.combat.log`、放在对局日志旁、
该局自己的 `run-NNN_seed-S/` 文件夹里。
diff 两次运行的战斗日志给出第一记不同的打击，
上面那把出生锁的 bug 就是这么找到的。

## 自己的数据、自己的引擎文件夹

工具把最近一次 setup 和近来的地图放在 OpenWar3 数据文件夹的
`headless-tests/` 里（`electron/dataDir.mjs` 的 `OURS`）。
它用自己那份 Chromium 文件夹（`headless-tests/Chromium/`）运行，
于是能和一个开着的游戏并存：
两个进程共用一个 Chromium profile 会争它的数据库。
它总是用软件渲染器，因为它什么都不画。
