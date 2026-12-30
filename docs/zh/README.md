# OpenWar3 文档

[English](../README.md) | 简体中文

每个子系统一篇深入剖析。每个文件都在靠近开头处说明"动什么之前该读它"，所以从与你的改动相匹配的
那一组开始。给贡献者的长期指引在 [`CONTRIBUTING.md`](../../CONTRIBUTING.md)，长版在
[`AGENTS.md`](../../AGENTS.md)。

有四个文件**不是**当前代码的 how-it-works 参考：
[`abilities-audit.md`](abilities-audit.md) 是生成的（不要手改），
[`phase7-triggers-jass-plan.md`](phase7-triggers-jass-plan.md) 和
[`sim-kernel-plan.md`](sim-kernel-plan.md) 是设计记录，
[`perf-research.md`](perf-research.md) 是一次测量工作的记录。
下面它们的条目也这么说。

## 数据、格式与安装

- [`REFERENCES.md`](REFERENCES.md) —— 精心整理的参考项目与研究来源清单，以及每一份该信到什么程度。
- [`wc3-data-formats.md`](wc3-data-formats.md) —— 游戏把每份数据放在哪里（归档、文件格式、Func/Strings 文件、SLK 列）。
- [`casc.md`](casc.md) —— 如何读取 1.30.4（CASC）安装，以及更旧的 MPQ 布局如何仍被挂载。
- [`editions.md`](editions.md) —— 混乱之治 vs 冰封王座：同一客户端、版本档切换、`_V0`/`_V1` 键。
- [`patches.md`](patches.md) —— 1.30.4 之后暴雪补丁的台账，以及我们铺在安装表上自己的补丁文件。
- [`map-compatibility.md`](map-compatibility.md) —— 面向由比 1.30.4 更新的 World Editor 保存的地图的兼容层。
- [`icons.md`](icons.md) —— 一个命令按钮图标从哪来，以及派生图标和兜底图标。
- [`reverse-engineering/`](reverse-engineering/) —— 本地存档的引擎内部资料：[`game-dll-thread.md`](reverse-engineering/game-dll-thread.md)（`Game.dll` 字符串转储）和 [`tinkerworx-repos.md`](reverse-engineering/tinkerworx-repos.md)（逆向出的引擎类布局）。

## 渲染、镜头与 UI

- [`camera.md`](camera.md) —— 镜头透视、缩放、贴地跟随以及地图自己的镜头，对着真实客户端量过。
- [`auto-camera.md`](auto-camera.md) —— 观察者的 Auto Camera，平移到一局里最值得看的部分。
- [`lighting.md`](lighting.md) —— 什么点亮场景、什么投下阴影（WC3 没有实时阴影）。
- [`terrain-culling.md`](terrain-culling.md) —— 只画你看得见的地形。
- [`unplayable-area.md`](unplayable-area.md) —— 可玩地面周围的黑边与被挖掉的区域。
- [`walkable-destructibles.md`](walkable-destructibles.md) —— 桥、坡道与二层：`walkable` 列和地面高度。
- [`surrounds.md`](surrounds.md) —— 对着单位下 Move 就是跟随、什么能把一圈围死、以及一个敌人的身体能挡住行走者多久，来自游戏数据和在真实客户端录下的三份教程。
- [`turning.md`](turning.md) —— 转向速率、推进窗口以及身体怎么转过来，从真实客户端量出（以及如何静默跑一个去量别的东西）。
- [`spell-fx.md`](spell-fx.md) —— 一个技能显示自身的五套独立机制。
- [`loading-screens.md`](loading-screens.md) —— 菜单与对局之间的加载屏。
- [`campaigns.md`](campaigns.md) —— TFT 战役界面，以及启动一章需要什么。
- [`score-screen.md`](score-screen.md) —— 一局结束后显示的结算屏。
- [`tooltips.md`](tooltips.md) —— 命令卡的 tooltip 和世界内的悬停浮板。
- [`video-options.md`](video-options.md) —— Video 面板每一行做什么、最低设置预设和弱 GPU 提示。
- [`observer-hud.md`](observer-hud.md) —— 观战者拿到的是这套 HUD，而不是玩家的控制台。

## 模拟与机制

- [`selection.md`](selection.md) —— 光标命中什么，以及一个拖拽框可以带走什么。
- [`creeps.md`](creeps.md) —— 一个 Neutral Hostile 营地如何行动。
- [`items.md`](items.md) —— 物品与物品技能。
- [`orbs.md`](orbs.md) —— 法球效果：附着在普通攻击上的攻击修正。
- [`illusions.md`](illusions.md) —— Mirror Image、Wand of Illusion 与共用的幻象机制。
- [`artillery.md`](artillery.md) —— Mortar Team、Demolisher、Meat Wagon、Glaive Thrower 及其它攻城武器。
- [`transports.md`](transports.md) —— Goblin Zeppelin 与船：会移动的货舱。
- [`night-elf.md`](night-elf.md) —— 暗夜精灵经济。
- [`undead.md`](undead.md) —— 不死族经济。
- [`pause.md`](pause.md) —— "暂停"意味着什么、谁可以暂停、以及一局暂停的游戏长什么样。
- [`save-games.md`](save-games.md) —— 单人游戏存档（`.o3s`）。
- [`replays.md`](replays.md) —— 录像的录制与观看，包括回到过去。
- [`rules-thread.md`](rules-thread.md) —— 一个人玩的对局把规则放进 worker 里跑，以及一个 LAN 客户端的屏幕需要从中拿到什么。
- [`sim-kernel.md`](sim-kernel.md) —— 寻路器内层循环的 Rust/WebAssembly 移植，以及让它成为一次移植的 exactness 规则。
- [`sim-kernel-plan.md`](sim-kernel-plan.md) —— sim 内核最初的分阶段计划。一份设计记录：已落地的阶段写在 `sim-kernel.md`。

## 触发器与 JASS

- [`triggers.md`](triggers.md) —— 触发器/JASS 引擎的活进度跟踪，以及每一块如何被验证。
- [`phase7-triggers-jass-plan.md`](phase7-triggers-jass-plan.md) —— 运行地图自己脚本的原始架构与执行计划。一份设计记录：当前状态在 `triggers.md`。

## AI

- [`melee-ai.md`](melee-ai.md) —— 移植过来的暴雪 melee AI。
- [`computer-plus.md`](computer-plus.md) —— Computer+，那个从不作弊的改良 melee AI。
- [`candy-war-ai.md`](candy-war-ai.md) —— Extreme Candy War 上的 Computer+。
- [`warchasers-ai.md`](warchasers-ai.md) —— WarChasers 上作为队伍成员的 Computer+。

## 多人

- [`multiplayer.md`](multiplayer.md) —— 权威、传输与通往多人的路；同时也是进度跟踪。
- [`voice-chat.md`](voice-chat.md) —— LAN 对局中的按键通话语音（issue #133）。

## 输入与无障碍

- [`hotkeys.md`](hotkeys.md) —— 哪个键按下哪个按钮，以及热键编辑器。
- [`gamepad.md`](gamepad.md) —— 手柄支持。
- [`voice-control.md`](voice-control.md) —— 语音命令（按住句点键，说出一个命令）。

## 平台与打包

- [`windows.md`](windows.md) —— Windows 安装程序，以及应用在哪里找到游戏。
- [`linux.md`](linux.md) —— Linux AppImage，包括 32 位那个。
- [`macos.md`](macos.md) —— 通用 Mac 磁盘镜像的安装、构建与发布。

## 日志、测量与生成文件

- [`match-log.md`](match-log.md) —— 每局都写的纯文本日志。
- [`perf-logging.md`](perf-logging.md) —— 每局的性能记录。
- [`perf-research.md`](perf-research.md) —— 性能研究台账（issue #161）：量了什么、落地了什么、撤回了什么。是一份流水台账而不是 how-it-works 页面。
- [`abilities-audit.md`](abilities-audit.md) —— 由 `node tools/audit-abilities.mjs` **生成**；不要手改。
