# 回放

[English](../replays.md) | 简体中文

议题 #158。
每一局在本机 sim 上跑的对局都被记录，
而一份记录可以作为观战者、
在观战者 HUD 上、
带一个能暂停、变速、
并**往回**跳的回放面板再看一遍
—— 原版从未能做到。

| | |
|---|---|
| [`src/game/replay.ts`](../../src/game/replay.ts) | 文件格式、记录器、播放器 |
| [`src/game/replayHash.ts`](../../src/game/replayHash.ts) | 状态检查，及其背后（dev）的状态 dump |
| [`src/game/replaySink.ts`](../../src/game/replaySink.ts) | 文件落在哪 —— 桌面外壳或开发服务器 |
| [`electron/replayStore.mjs`](../../electron/replayStore.mjs) | 唯一写入方：数据文件夹的 `replays/`，或 `pnpm dev` 下仓库的 `.replays/` |
| [`src/game/replayUpload.ts`](../../src/game/replayUpload.ts) | 上传器（到收集服务） |
| [`replays-server/server.mjs`](../../replays-server/server.mjs) | 收集的门：检查文件、归档进 Railway bucket |
| [`src/game/replayState.ts`](../../src/game/replayState.ts) | 状态轨：每一游戏秒一次的对局 |
| [`src/ui/replayPanel.ts`](../../src/ui/replayPanel.ts) | 观战者 HUD 里的回放面板 |
| [`src/ui/fdfViewReplay.ts`](../../src/ui/fdfViewReplay.ts) | View Replay 界面 |
| [`src/ui/saveReplayDialog.ts`](../../src/ui/saveReplayDialog.ts) | 计分界面的 Save Replay 面板 |
| [`electron/dataDir.mjs`](../../electron/dataDir.mjs) | 回放所在的数据文件夹 |
| `MapViewerScene.beginReplay` / `replayApply` / `replayStepDone` / `closeReplay` | 场景那一半 |

## 一份回放是输入、不是画面

一份 Warcraft III 回放不存视频。
它存这局是怎么搭起来的
和玩家给它的每个输入，
而观看它就是重新模拟这局。
我们的相同，
且引擎本就为它而建
（docs/multiplayer.md Phase A）：
sim 以整步前进、每秒 20 步
（`simTick`、`src/game/simRate.ts`），
每次掷骰来自一条带种子的流、
id 来自地图而非加载顺序、
且任何座位采取的每个动作
都过**一道**门 `Authority.execute`。

一个 **INPUT** 是任何改变对局、
且不从对局里出来的东西：

| 种类 | 记录于 | 回放经 |
|---|---|---|
| `cmd` | `Authority.execute`（`onCommand`），每个座位 —— **AI 也算** | `RtsController.executeReplay` |
| `chat` | `deliverChat`，权威的路由 | `deliverChat`（地图再听见它；观看者读它） |
| `ping` | `deliverSignal` | `showSignal`（一个观看者看见所有人的） |
| `sel` | 脚本的选中泵（`pumpMapScript`） | 同一个泵，从文件里 |
| `dlg` / `frame` / `pev` | `Interpreter.inputTap` —— 对话框按钮、frame 事件、玩家事件 | 解释器自己的 `fire*` |
| `cheat` / `cheatsel` | `RtsController.onCheat` / `onCheatSelected` | `cheat(kind, player)` / `cheatSelected(kind, ids)` |
| `lock` | 仅旧录制：召唤物的 Birth 动画曾按住它，从它的**模型**读出 | 忽略 —— 召唤物立刻行动 |
| `ally` / `give` | F11 Allies 菜单 —— 它直接写到对局上、从不过 `execute` | `setPlayerAlliance` / `transferResources` |
| `settle` | `captureSave`，当取一份存档让一次 path search 提前落地（`SimWorld.settleForSave`） | 同一步同一相位 `settleForSave` |
| `file` | 每个路径的**第一次** `Preloader` 读、连同它找到了什么（`PreloadDisk`，game/preloadFiles.ts）—— 一张地图的存档码在玩家磁盘上、不在地图里 | 开头读：回放的 `Preloader` 从这些作答、从不读磁盘，且其 `PreloadGenEnd` 什么都不写（游戏会在回放上重写文件；那会把旧对局的码盖到玩家更新的码上） |

一条被权威**拒绝**的 `cmd`
也被记录、标 `no`
（回放时它再被拒一次）。
两种是 NOTES 而非输入、
在回放时什么都不做，
那里的节奏属于观看者：
`pause`（谁暂停或恢复）
和 `speed`（Game Speed，
以及开发工具的 Sim Speed）。

不是输入、自己会回放的：
地图的触发器、计时器和指令
（它们经权威自己的方法、
从不过 `execute`）、
野怪，
以及一张地图自己的 AI **SCRIPT**
（一个战役的 `.ai`、
Monolith 的野怪玩家），
它经与触发器同样的引擎钩子下令、
因此**在回放时运行**
—— 它经 `execute` 的东西不被记录
（`inScriptAi`）。

种族 AI 与 Computer+ 的电脑
在回放时被**入座**但从不思考
（`RtsController.replayAiInputs`）：
它们的决定在文件里、
在做出它们的那一步的点被交回。
于是对 AI 的一次改动
从不弄坏一份老回放。

### 何时：步与 **PHASE**

每个输入带着它落在的步
（`t`，从对局自己的起点数、
不是场景的）
和那一步的相位（`Phase`）：
帧之间、一步的开头、
controller 的 AI 块内、其后。
一步内部的顺序属于对局
—— 一个电脑在帧间到达的输入之后、
世界步进之前决定
—— 于是回放在同一点把每一个交回
（`replayInject`）。

## 为了让它精确，什么必须改

引擎里有两样东西依赖**这台**机器有多快，
各自让每份回放在几秒内
与它的记录分道：

1. **世界在加载界面期间步进。**
   搭设是地图美术流式进来的几秒，
   而帧循环一直在其中步进
   —— 一只小动物在它第一步上设的游荡时钟
   每次都不同。
   世界现在从 `loadMap` 造出它的那一刻起被按住
   （那个为 "press any key" 已存在的按住、
   提前取用）：
   被按住时建好并收养、
   在释放时开始。
   它最初是在 `beginMatch` 里取的，
   那留下了一道缝：`loadMap` 与 `beginMatch` 之间的搭设是 awaits，
   而那里的一帧让世界**多走了一步**。
   第 0 步于是晚了一步、
   世界的时钟（`elapsed`）也快了一步，
   这挪动了每个单位的索敌扫描（`acquireRearm`）。
   一次没走同样那多余一步的回放
   在第一次对野怪的战斗处分开
   （由无头测试工具发现，docs/headless-tests.md）。
2. **一个单位在它的**模型**到达时诞生。**
   一座建筑的地基、一个召唤物、
   一座缠绕或闹鬼的矿
   在 `spawnUnit` 的 `.then` 里被造
   —— 一次浏览器 fetch，
   在一帧带好几步时
   （加速 sim、慢帧）会晚几步落地。
   它们现在在步上被造
   （`spawnUnitNow`：记录、
   它的寻路盖印、它的贴花），
   身体随后流式进来，
   与训练单位和脚本单位本就一样；
   一栋脚本创建的建筑的盖印
   也在步上落下。
   召唤物再没有任何东西来自它的模型：
   它从自己存在的那一步就行动。

## 状态检查

每 `CHECK_EVERY` 步
（十游戏秒）记录器哈希世界
（`stateHash`：
掷骰计数、
每个单位的类型、所有者、位置、
生命、蓝与指令、
每个钱袋），
而回放在同一步比较。
一次不符被记一次
（`[replay] the match has parted…`）、
且面板时间线变红。
在一个 **DEV** 构建里，
记录还在每次检查后保留其背后的**状态**
（`DUMP` 段、`stateDump`），
而一次分道回放打印头几个不同的单位
（`diffDumps`）
—— 上面两个修复正是这样找到的。
`?dev&replaycheck=10` 改为每十步检查、
好找出回放在哪一步分道
（两次跑都必须用它）。

验证过：
Echo Isles 上两个 Insane Computer+、
16:51 游戏时间（4 669 个输入）、
以 100× Sim Speed 记录、
并以 100 项检查全过回放；
以及头 94 s 以每十步检查
（565 项）在 40× 下。

## 文件

`.o3r`。
一个 magic（`OW3R`）、
一个格式号
（`REPLAY_FORMAT`，
只在一个老读取器读不了新文件时抬升），
随后是带标签的段
`[tag:4][length:u32][gzip'd JSON]`：
`HEAD`、`EVTS`、`CHKS`、`INPT`
（输入轨，见下）、`STAT`
（状态轨，见下）、`ENDS`（结果），
以及 dev 构建里的 `DUMP`。
读取器跳过它不认识的标签，
于是新段不是新格式。
实测，两个 Insane Computer+
在 Echo Isles 上十分钟：
dev 构建里 186 KB
—— `STAT` 138 KB、
`EVTS` 21 KB（2 065 个输入）、
`DUMP` 25 KB、
其余不足 2 KB。

头里带 OpenWar3 版本、
其 commit 和它的 **SIM FINGERPRINT**（见下）、
挂载了哪些游戏文件
（`casc-1.30.4…`、
`…-downgraded`、
`mpq-1.29.2-normalized`）、
地图（其安装路径、名字、
以及其字节的一个哈希
—— 同名不是同一张地图）、
大厅 config **RESOLVED**
（它掷骰所用的种子、
每个 Random 种族已掷好）、
每个座位为 `human` 或 `computer`
（以及哪个 AI、什么难度）、
记录者是谁
（回放时 `GetLocalPlayer` 以它作答）、
edition 与补丁等级。

## 输入轨

一个人用手和眼做了什么、
而指令不说
（`game/inputTrack.ts`、
`ui/inputSource.ts`）：
镜头（target、zoom、rotation，
每秒六次）、
光标（十次）、
每次选中变化及**怎么**做的
（点击、框、双击、编队、Tab…）、
编队、
以及每条指令从哪来
（热键、卡、smart click、
小地图、语音、手柄），
连同键盘方案。
每人一条轨、
在各自机器上取；
一个 LAN 客户端把自己的
分批发给主机（MatchLink `inputs`）、
在那儿逐样本核对。
只在**多人**对局里取，
且总在（开发者的决定
—— 它让曾门控它的
"Share Replays" 选项退役）：
轨在 match link 附上时开始
（`MapViewerScene.attachMatchLink`
→ `beginInputTrack`），
也正是主机把自己的匿名安装 id
写到自己座位上之时。
其他每个人的 id 随其输入轨批次
同行（MatchLink `inputs`、
一个可选 `id` —— 无协议升级），
主机把它写到该批次所来自的座位
（`takeInputs`），
于是一份已上传回放里的每个**人**
都带一个。
一局单人对局不记录输入轨、也不记 id。

## 收集

每局**多人**对局的回放都进收集，
单人的一局都不进：
主机、
那台记录这局的唯一机器，
在对局关闭时把它交给上传器
（`replayNetworked`，
在主机的 match link 附上时设）
—— 与它交给每个 peer 的是同一份文件。
没有开关；
曾经询问的 "Share Replays" 选项没了。
客户端从不上传：
主机的副本就是这局的。

回放被 POST 到
`https://openwar3-replays-production.up.railway.app/replays`
—— 与三个中继在同一个 Railway 项目里的
`openwar3-replays` 服务，
从 `/replays-server` 部署
（它自己的 watch path，
于是对它的一次改动
从不重新部署一个中继、
弄掉一个大厅）。
它随一次 **RELEASE** 上线、而不是随 push 到 `main`：
Railway 跟随分支 `replays-release`，
只有 `.github/workflows/servers-release.yml` 会动它，
内容是已发布 tag 时的那个文件夹。
绝不要手工 push 到该分支；
要部署或回退到某个发行版，
`gh workflow run servers-release.yml -f tag=vX.Y.Z -f service=replays`。
它把回放归档进该项目私有的
bucket `replays`（Amsterdam）
为 `replays/<到达日>/<install id>_<version>_<random>.o3r`，
经 S3 API、
用引用到该服务的 bucket 自身变量到达它。
门是匿名的（没有账号可签），
于是它检查**文件**：
`OW3R` magic、
与 `x-ow3-replay-format` 头相符的格式号、
把文件恰好铺满且 `HEAD` 在前的
gzip 段、
一个 UUID 安装 id、
至多 8 MB
—— 以及每地址每小时至多存 60 份。
它的状态告诉上传器拿这个文件怎么办：
除 408/429 外的 4xx 是 **FINAL**、
文件被丢（队列按顺序排空，
于是一个永远被拒的文件否则会卡住它），
其余任何状态让它排队等下次启动。
一个 dev 构建（`pnpm dev`）
除非 `VITE_REPLAY_UPLOAD_URL` 点名一扇门
否则什么都不发，
于是测试对局不进收集；
本地用
`node replays-server/server.mjs` 跑那扇门
（没有 bucket 变量时它在检查后答 503）。
Railway 只按存储给 bucket 计费
（$0.015/GB-月；
S3 调用和 bucket 出流量免费）；
服务到 bucket 的上传流量
是普通的服务出流量。

### 取回：Download Replays

同一扇门把收集交出来，
给 View Replay 界面的地球按钮
（标题旁
—— glue 的小插座和一个图标按钮，
像 Options 界面的热键编辑器按钮那样建，
`src/overrides/ui/ViewReplayScreen.fdf`）
以及它打开的 **Download Replays** 对话框
（[`src/ui/replayBrowser.ts`](../../src/ui/replayBrowser.ts)、
`ReplayBrowserDialog.fdf`）：
一张表、
对每样可据以找回放的东西
（地图、玩家、种族、OpenWar3 版本）
有过滤、
每页九行、上一页/下一页。
点一行一次把回放下载到
回放文件夹顶层
（`ReplaySink.add`，
从不覆盖已有文件；
名为 `<map> <date> <time>`），
而 View Replay 列表跳到它。

- `GET /replays?map=&player=&race=&version=&page=&size=`
  → `{ rows, total, versions }`，
  最新在前。
  一行是回放自己 `HEAD` 所说的
  （地图、每个座位的名字、
  种族、队伍、颜色、版本）
  加 `ENDS` 的时长。
  `race` 是四种之一或 `random`
  —— 一个大厅说 Random 的座位，
  记录器把它作为
  `config.slots[].random`
  留在已掷种族旁
  —— 且在 `player` 旁
  它关乎**那个**玩家的座位。
  对话框把已掷种族显示为
  其符号前带一颗骰子
  （"Random — rolled Orc"）。
- `GET /replays/<id>` → 文件。

列表是内存里的一份 **INDEX**、
并作为一个对象存到 bucket
（`index/v1.json`）：
一次重启读它、
随后只读它没见过的回放。
bucket 本身保持私有，
且两样东西从不从门出去：
bucket **KEY**
（它带上传者的安装 id；
一行的 `id` 是它的哈希）
和逐座位的匿名 id，
后者从每份交出的副本的 `HEAD`
里被拿掉（`forDownload`）。
回放里其余一切
—— 玩家输入的名字、
他们的聊天 ——
本就是一份回放之所是。
一个 dev 构建读真实收集
（浏览不往里加东西）；
`VITE_REPLAY_BROWSE_URL` 点名另一扇门，
而 `LOCAL_DIR=<folder> node replays-server/server.mjs`
用一个文件夹顶替 bucket，
那是不靠它测两个方向的办法。

## 状态轨

没有它一份回放也精确，
但靠重新模拟每一局
去读一千局、找出军队在哪
是慢办法，
而很后来的 OpenWar3
可能不能精确重模拟一份老回放。
所以每一游戏秒
（`STATE_SECONDS`，我们的）
记录器还写下这局**看起来**什么样
（`StateTracker`）：
每单位
`[id, type, owner, x, y, facing°, hp, mana, order, target, hero level, seenBy, items]`、
每玩家
`[gold, lumber, food used, {upgrade: level}]`、
每次死亡
`[victim, type, owner, x, y, killer, killer type, killer owner]`
和每个 Computer+ 玩家的
`[build, mode, target, squad food, creeping, final]`。
`seenBy` 是每玩家一位
—— 谁有眼睛在这个单位上
—— 于是读者能从玩家**知道**什么
而非什么是真的来学。
它是一条 **DELTA** 轨
—— 一份样本装着自上次以来**变过**的行
和已消失的 id、
取整到整数，
于是一个单位漂了一丝不算新闻
—— 而 `expandStates` 把它还原成完整画面。
它是文件的大头（上）：
一对一里每游戏分钟约 14 KB。

## 它落在哪

桌面应用把它们放在
OpenWar3 自己数据文件夹的 `replays/`
（`%APPDATA%\openwar3`、
`~/.config/openwar3`），
与 `settings.json` 和对局日志并排，
且从不放在 Warcraft III 的里
（开发者的决定）。
那个文件夹只装 OpenWar3 自己的文件；
浏览器引擎的
—— 包括选项和档案所在的
Local Storage ——
在其下的 `Chromium/` 里
（`electron/dataDir.mjs`，
它在首次启动时把一个更老安装的文件
挪到那儿）。
每局记录过的对局留下
`LastReplay.o3r`
（WC3 的 `LastReplay.w3g`）、
被下一局覆盖。
一个战役章节不被记录。

**一局 LAN 游戏**只由**主机**记录
—— 那台完整模拟这局的机器
—— 而游戏**结束**时、
且只在那时，
其他每个玩家拿到主机的文件
（开发者的决定；
没人在对局中途能要它）。
对局被裁定时，
主机给它所转发的 "over" 对话框
盖上 `replay` 章、
随后发送文件
（MatchLink `replaypart`，
48 KiB 片、
寻址好让它们各走 peer 的直连通道）；
客户端在收到之前保持线路
（`awaitPeerReplay`，至多 30 s）
并把它作为**自己的** `LastReplay`
—— 以及自己选项下的 `Autosaved/`
—— 留下，
好让它的计分界面 Save Replay 保存它。
一个中途离开的主机
为所有人结束游戏，
于是它按当时的样子把文件发出去。
一个中途退出的客户端什么都拿不到。
只有主机的副本被交给上传器。

把它送到那儿
发现了直连里的一个 bug：
`RTCPeerConnection.close()`
丢掉其数据通道仍排队的东西，
于是每当通道是直连时、
挂断前的最后消息会丢。
`DirectChannel.close` 现在
在拆掉它们之前
等通道排空
（`DRAIN_MS`，
然后 `CLOSE_GRACE_MS`）。

用两个无头客户端在 Echo Isles 实机验证：
三局已裁定对局三局都交了回放
（排空修复前 2/3 失败），
而一个在 2:31 退出的主机
给两台机器留下同样的
8 537 字节文件，
以 15/15 检查通过回放。
记录含两个座位的指令与聊天。
自定义地图：
六分钟 DotA v6.77b AI
（它的电脑英雄是地图自己的触发器，
于是只记录一个输入）
通过 36/36 检查，
六分钟带 Computer+ 队伍的 WarChasers
通过 37/37。
`pnpm dev` 下文件夹是仓库的
`.replays/`（gitignored）；
`?dev&replay`
（或 `&replay=<name>`）看一份、
挂载它的地图。

游戏自己的两个界面保存与找到它们：

- 计分界面上的 **Save Replay**
  打开游戏的 `SaveReplayPanel`
  （ScoreScreen.fdf）：
  已保存的回放、一个名字框、
  Save / Delete / Cancel，
  在覆盖或删除前询问
  （`OVERWRITE_REPLAY_MESSAGE`、
  `DELETE_REPLAY_MESSAGE`）。
  它等那份文件写好后
  把对局的 `LastReplay` 拷到该名下；
  按钮随后读作 "Replay Saved"。
  它只在对局被记录过时显示。
  给出的名字是地图名与游玩时间
  （`Bandit Ridge 2026-11-13 03-37-19`），
  于是同一张图的第二次保存
  不落在第一次上。
- **View Replay**（Single Player）
  列出该文件夹
  —— `LastReplay`、
  已保存的、
  以及游戏的 `Autosaved` 文件夹
  作为一个文件夹行
  —— 并在摘要窗格里显示
  高亮回放的地图与玩家数。
  一张地图按其在安装里的**路径**命名
  （`startGame` 的 `mapPath`）
  并在任何文件夹下按文件名重新找到；
  0.3.84 记录的是遭遇战地图的
  **显示**名（"Bandit Ridge"），
  `replayMapPath` 仍按它的词匹配它。
  一份其地图未安装的回放
  显示记录的名字、
  并如游戏所做的那样
  保持 View Replay 可用、
  以点名该文件的
  `NETERROR_CANTFINDREPLAYMAP` 应答。
  一份由别的 OpenWar3 记录的
  先以游戏自己的话询问
  （`REPLAY_CONFIRM_DESC`，
  记录的和正在跑的构建）。
  在 "Number of Players" 下，
  回放的 **PLAYERS** 从其头里被列出
  （我们的
  —— 2003 界面没有放它的 frame；
  `src/overrides/ui/ViewReplayScreen.fdf`
  加了那个框）：
  像加载界面那样按队伍分组
  （`TEAM_FORMAT`，
  单队伍对局无标题）、
  各带其颜色与
  Allies 对话框所戴的种族符号，
  随后是 "Observers" 下的观战者。
  放不下的在 glue 自己的
  `StandardScrollBarTemplate` 下滚动
  （FRAME 被交给一条 SCROLLBAR，
  `buildScrollFrame`）。
  高亮行最右端带一个垃圾桶
  （Lucide 的 `trash`、
  列表的行动作），
  在游戏自己的
  `DELETE_REPLAY_MESSAGE`
  —— 即计分界面 Save Replay 所问的那个问题
  —— 之后从本机删掉文件。
  在任意回放上**右键**
  弹出 "Open file location" 旁的
  同一个 Delete
  （[`context-menu.md`](context-menu.md)），
  而不选中该行。

## 看一份

观战者 HUD
（docs/observer-hud.md），
把 **REPLAY PANEL** 放在
Auto Camera 原来站的地方
（`src/ui/replayPanel.ts`、
选择面板上方一个面板、
其宽度是开发者从三种布局里挑的）：
暂停、
游戏自己的速度按钮
（`ReplaySpeedUpIcon` /
`ReplaySpeedDownIcon`，
键 `+`/`-`，¼× 到 16×）、
重开、
前后各十五秒跳、
一条可点可拖的时间线，
以及 Auto Camera 旁游戏的
`ReplayFogCheckBox`
—— 开着，
是如它玩家所见的对局
（一个观看者的视角计入每个玩家的视线，
`Viewpoint.revealsForOwner`）、
关着，是整张地图。
每条记录过的聊天行与 ping 都被显示。
回放在记录结尾停下：
过了它，没有人的输入存在。

一次向**前** seek 是竞速
（`advanceSim`：
到目标所欠的步、
一次一帧的预算、
静默）。
一次向**后** seek
把对局重新摆出来、
并从回放沿路给自己取的一个 **SAVE POINT** 竞速
（见下），
把镜头、速度、雾、暂停和
Auto Camera 带过去
（`MeleeConfig.replayResume`）。
一个**暂停**的回放仍跑 entry sync
（`settleHeld`），
好让血条、悬停和雾
在观看者平移时跟着镜头。

### 往回：关键帧（议题 #454）

一局只向前跑，
于是往回意味着把它重新摆出来
—— 而它过去是从**起点**摆出、
再竞速整段
（6:00 → 3:00 花 11.6 s）。
现在，当一份回放播放或竞速时，
它每三十游戏秒取一个 **KEYFRAME**
（[`src/game/replayKeyframes.ts`](../../src/game/replayKeyframes.ts)、
`MapViewerScene.replayKeyframe`）：
如一份存档所写的对局
（docs/save-games.md），
世界、controller 和地图的
JASS VM 连同其睡眠线程。
一次向后 seek 载入目标处或之前
最近的一个、
只竞速余下部分
—— 且**就地**载入
（`MapViewerScene.loadKeyframeInPlace`）：
写在正被观看的那局之上，
地图、它的模型、音效与音乐
留在原地，
于是根本没有加载界面。
只有那做不到时
回放才重新摆出地图
（`main.ts` 的 `rewindReplay`）
并像 Load Game 载入存档那样
把关键帧压上去，
或没有关键帧时从起点竞速。

一次向**前** seek 进入
回放已播放或竞速过的地面
也这样做：
它跳到目标之前、
至少领先 `KEYFRAME_JUMP_MIN`
（5 游戏秒）的最后一个关键帧、
只竞速余下部分
—— 0:50 → 5:33 在 0.46 s、
对一段 19.4 s 的竞速。
进入从未播放过的地面
还没有关键帧，
于是它竞速（一路取它们）。
且一次只有**一个** seek：
`seekReplay` 在一次竞速进行中
拒绝另一个，
而回放面板在此期间
给它的 transport 行蒙纱、
让时间线不收点击
（`.rp.seeking`），
仍显示进度。

- **步与相位。**
  一个关键帧取在一步**末尾**
  （`replayStepDone`，
  在该步最后一个输入与状态检查之后），
  那恰是一步的输入停下、
  下一步的开始处。
  载入时步计数从那儿起
  （`replayTick0`）、
  输入也从那儿起
  （`ReplayPlayer.seek`），
  于是每个输入落在它被盖章的
  同一步同一相位。
- **从不在忙步上。**
  一份存档会让一次分片 path search
  提前**落地**（`settleForSave`），
  那会改变正被观看的对局，
  于是一个该取在有一步在途
  （`SimWorld.pathSearchInFlight`）
  的关键帧等下一个安静步。
- **记录没做过的什么都不做。**
  关键帧载入不抬
  `EVENT_GAME_LOADED`，
  且关键帧自己的镜头和
  Fog of War 复选框被观看者的取代。
  迷雾**纱**吸附到载入的视野
  （`FogOverlay.snap`）：
  它在世界时钟上缓动，
  于是一个**暂停**回放 seek 回去后
  会把地图开局的黑纱
  留在观看者本可看见的地面上。
- **内存。**
  每个被保存为它所编码出的 JSON
  （一个活对局无法别名的串）：
  一对一在 2:00 约 9 MB、
  4:40 约 13 MB。
  超过 256 MB（`KEYFRAME_BUDGET`）
  间距翻倍、
  且不再需要的关键帧被丢，
  于是一局长对局仍能一路往回都有它们、
  只是隔得更远。
  它们在 `main.ts` 里
  （一次 rewind 会重建场景）
  活到回放被看完为止。
  两个数都是我们的。
- **不在 Lua 地图上**，
  或脚本持有一个写不下来的线程时
  （`saveRefusal` 的理由）：
  这样一份回放如从前从起点 rewind。
- **就地是同一次载入。**
  `applySave` 对两者只有一个函数体；
  不同的是它对什么做 diff
  （较晚的对局而非地图的起点）
  以及三样一次全新摆出
  从不会有的东西。
  较晚对局的**画面**
  —— 它的地面物品、导弹、
  脚本的特效、splat、
  image 与 bolt、它的尸体
  —— 被取下来、
  从关键帧重做
  （`clearPictureForLoad`）；
  一个单位的身体在其单位在两者中都存在时被**保留**、
  并放开它正持有的动画
  （`RtsController.releaseClips`）。
  树与矿两个方向都走：
  一棵在关键帧之后被砍、
  或一座被采空的
  从地图所摆出的重新立起
  （`layoutNodes`、
  `standTreeModel`、`standMineAgain`）。
  而一个仍在为较晚对局**流式**的模型
  在到达时被丢
  （`loadEpoch`）、
  而非挂到被载入的那个上。
- **没有东西写网格。**
  寻路网格是存档的、
  整份写入、
  其中每棵砍倒的树和
  采空的矿都已移出；
  画面的簿记（`nodeFootprints`）
  被放回与它相符、
  且从不盖印。
  （全新摆出的载入
  曾给一个脚本升起的矿盖第二次印、
  并两次释放一个采空的；
  它不再这样。）
- **较晚对局的缓存被忘掉**：
  视野 footprint
  （`VisionSet.forgetFootprints`、
  投射在载入已改变的森林上）
  和区域泵的位置
  （`Interpreter.forgetRegionCaches`）。
  两种载入都做。
- **就地被拒**（`inPlaceRefusal`）
  —— 改为重新摆出
  —— 当载入将不得不**撤销**
  它做不到的东西：
  脚本自己的可破坏物、
  关键帧以来一次地形编辑、
  一局已裁定的对局、
  一张 Lua 地图。
- **代价。** 取一个就是编码对局，
  在 niced 无头跑上 4:40 约 0.2 s
  —— 观看时每三十游戏秒一次顿，
  即一份存档的代价。

验证：
`tools/tests/replay-keyframes-test.cjs`
（在 `pnpm sim:test` 里）
把一份记录过的无头对局的每个关键帧
载入一个空世界、
继续以每项检查通过播放，
且当玩家被 seek 错时分道。
实机，
一份 5:15 两个 Insane Computer+
Echo Isles 回放以
`?dev&replaycheck=10` 观看
（每十步一检查）：
竞速到 4:40、
回到 2:15 和 1:58
（各从其关键帧）、
再向前
—— 没有一项检查失败。
SwiftShader 下无头，
每次 rewind 花约 6.5 s 摆地图
（老路径也一样）；
此后回到 2:15 的关键帧 rewind
在约 1.7 s 里竞速 15 游戏秒，
而从起点 rewind 竞速 135 用约 10.4 s。

**就地**，
在一份 6:35 两个 Insane Computer+
Echo Isles 回放上带
`?dev&replaycheck=10`：
载入本身 100–130 ms
（解析和解码一份 9–13 MB 关键帧、
对账画面），
于是 6:33 → 2:30 用 0.1 s、
6:33 → 3:25
（从 3:00 关键帧一段 26 秒竞速）
1.7 s，
对同一次 seek 重新摆出约 10 s
—— 且四次向后 seek
及其上的向前播放
没有一项检查失败。
5:33 的状态
由从起点普通竞速、
由一次向前跳、
和由一次向后 seek 后的竞速到达，
三条路是同一个 `devStateHash`。
在 step 12345 就地到达的
整个对局状态
（`devStateHash`、每个根、每个字段）
与摆出地图并载入同一关键帧
所到达的**完全相同**；
每次载入后每个单位恰好一具身体、
画出的尸体是 sim 的、
且砍倒的树重新立起又再次倒下。
`tools/tests/replay-keyframes-test.cjs`
也把每个关键帧
压在无头对局的最后一步上
并播放到同一个结尾。

## 版本

一份回放只有在一个
以同样方式模拟的构建上
才精确回放。
`tools/sim-fingerprint.mjs`
把每个能改变一局的源码文件
（刻意宽：sim、data、jass、
patches、ai、game、compat、
world、vfs、scene）
哈希进头里；
View Replay 在版本**或**指纹相符时
原生播放一份回放，
于是一个只碰了菜单的发行版
什么都不需要。

否则桌面应用**在记录版本里**观看它
（`electron/replayBundles.mjs`）：

- 每个发行版发布
  `replay-bundle-<version>.zip`
  （去掉语音运行时的构建页面，
  约 9 MB）
  和一份带其 SHA-512 的 manifest
  （`tools/replay-bundle.mjs`，
  由 `pnpm release` 跑）；
- 外壳从 OpenWar3 自己的 releases 下载它、
  拒绝哈希不符、
  并解到
  `<tmp>/openwar3-replay-<version>-<random>`
  带一个标记文件；
- 它在自己的 localhost 端口上被提供、
  开在一个带内存 session
  和仅 `ow3replay` bridge 的窗口里
  （`electron/replayPreload.cjs`：
  回放的字节、退出、别无其他）；
  玩家的选项在其第一段脚本跑之前
  被写进那个窗口的一次性存储；
  页面直接启动进回放
  （`src/replayBoot.ts`）、无菜单；
- 回放被交出去时
  把运行中构建所找到的**地图路径**
  写进它的头
  （`withMapPath`，electron/replayBundles.mjs）：
  窗口的页面是记录版本的、
  且只以那个版本的方式找地图，
  于是一份 0.3.84 回放
  （它以显示名点名遭遇战地图）
  在 0.3.84 自己的页面里曾是黑窗口，
  直到外壳做了这次查找；
- 关窗删掉沙箱，
  且每次启动清扫残留
  （只清带我们前缀**且**有标记的文件夹、
  从不清一个其宿主进程还活着的）；
- bridge 有一个契约号；
  一个需要更新号的 bundle
  答 "update OpenWar3"。

没有 bundle 可得时
（web 构建、
一个没发布过 bundle 的版本、
离线），
是游戏自己的 "Incompatible Replay" 问题、
回放在这个构建上播。
来自另一个 edition 的回放
会说明并不被播放。

在真实外壳里对照本地镜像验证：
找到、带进度下载、核对、
沙箱化、以 10/10 检查播放、
窗口关闭、沙箱消失、
主窗口回来。
`pnpm app:test` 覆盖 bundle、
名字检查与清扫；
`pnpm sim:test` 有
记录 → 文件 → 回放往返
（`tools/tests/replay-roundtrip-test.cjs`）。

## 尚未做

- 一次被 `inPlaceRefusal` 谢绝的
  向后 seek 仍重新摆出地图
  （一张脚本造了可破坏物
  或编辑过地形的自定义地图，
  或一局已裁定的对局）。
- 一条被拒的指令记录它被拒、
  不记录为什么：
  权威回答一个布尔值。
- web 构建没有带版本的路径：
  没有外壳可把另一个版本的 bundle
  下载进去，
  于是来自别的构建的回放
  是 "Incompatible Replay" 问题。

## web 构建

一个纯 web 构建没有磁盘，
于是它的回放住在页面自己的 IndexedDB
（`browserReplays`、
game/replaySink.ts
—— 数据库 `openwar3-replays`），
以外壳本会给**文件**的名字键控，
并按 `electron/replayStore.mjs`
保存它们的同样规则保存：
每局记录过的对局覆盖
`LastReplay.o3r`、
Options → "Automatically Save Replays"
在 `Autosaved/` 下加一份拷贝、
Save Replay 在某个名字下留一份拷贝、
收集的 Keep 从不覆盖
（" (2)"、" (3)"…），
且什么都不被清扫。
它过去根本不记录
—— View Replay 是空列表、
计分界面没有 Save Replay 按钮。

## 它被记录时的速率

一局对局每秒跑 20 次规则，
而一份回放按它被**记录**时的速率播放：
头里的 `simHz`。
没有这个字段的文件是在每局都跑 60 时做的，
就按 60 播放
—— 它的命令盖着步号，
而第 3 000 步在另一个速率下是另一个时刻。
于是凡以步计数的都从**回放自己**的速率推导，
绝不从构建的：
每 `CHECK_SECONDS`（10）一次状态检查、
每 `STATE_SECONDS` 一份开发者状态、
每 `KEYFRAME_SECONDS`（30）一个 keyframe、
面板的时钟和它的 seek。
回放服务也读 `simHz` 来算文件时长。
在 Echo Isles 上实机验证，
两个 Insane 电脑、20 Hz 下 8:20：
50 次状态检查全过，
seek 到 35 %、80 % 和 10 %
都落在同一局对局上。

## 不在手机上

Android 应用里一局单人对局不被记录：
它 sim 的每步都切片到若干帧上，
而落在两次切片之间的一个输入
在一个回放能把它放回去的步里
没有位置
（[`android.md`](android.md)，
"手机上的性能"）。
