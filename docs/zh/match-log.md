# 对局日志 —— 每一局都写下发生了什么

[English](../match-log.md) | 简体中文

开发者的原话：*"能不能让每一局（连发行版客户端上的也算）
都产出一份日志文件，记录对局里发生的一切……
这样我们才能真正测大量对局、记录它们的进展……
看看事情是否按计划走（这对测试 Computer+ AI 尤其好）。"*

于是每一局 —— 发行版构建和 `pnpm dev` 下 alike ——
都往 `.logs/` 文件夹写一份自己的纯文本记录：

| | 文件落在哪 |
|---|---|
| 桌面应用（发行版） | OpenWar3 自己数据目录里的 `.logs/`，与 `settings.json` 并排（Linux 上 `~/.config/openwar3/.logs/`，Windows 上 `%APPDATA%\openwar3\.logs\`；浏览器引擎的文件在其下的 `Chromium/` 里，electron/dataDir.mjs） |
| `pnpm dev` | 仓库自己的 `.logs/`（gitignored），与可选开启的 perf 记录器的会话并排（[perf-logging.md](../perf-logging.md)） |
| 纯 web 构建 | 哪儿都不写 —— 页面没有磁盘 |

文件名：`<本地日期>_<时间>_<地图>.log`，
例如 `2026-10-25_14-03-22_Echo-Isles.log`。

## 组成部分

| | |
|---|---|
| [`src/game/matchLog.ts`](../../src/game/matchLog.ts) | 记录器：它看什么，以及行格式 |
| [`electron/logStore.mjs`](../../electron/logStore.mjs) | **唯一**写入方 —— 大小上限、滚动、三天清扫 |
| [`electron/main.mjs`](../../electron/main.mjs) / [`preload.cjs`](../../electron/preload.cjs) | 发行版入口：`ow3native.matchLog` → `<DATA_DIR>/.logs/` |
| [`tools/vite-plugin-match-log.ts`](../../tools/vite-plugin-match-log.ts) | 开发入口：`POST /matchlog/*` → 仓库的 `.logs/`（`apply: "serve"`） |
| `MapViewerScene.tickMatchLog` / `closeMatchLog` | 起始门抬起时打开，在 `stop` 里随计分界面关闭 |
| `ComputerPlusAi.logReport` | 每个 Computer+ 座位的 build、mode、target 和侦察，只读 |

## 一份日志说了什么

一个头（`#` 行）：地图、版本、edition、补丁等级、
模式、游戏速度、种子，以及每个座位
—— `P1 Computer+ — orc, team 2, Computer+ (Insane)`。
然后每个事件一行，盖**游戏**时钟的戳，
且在涉及玩家处带 `P<n>` —— 于是 `grep ' P1 '`
就是那个玩家的整局：

```
[02:41] P0 hero Archmage "Antonidas" (level 1)
[03:12] P1 built Barracks
[06:05] P0 Town Hall -> Keep (upgrading)
[06:30] P1 trained 2 Grunt, 1 Peon
[07:40] P1 AI mode massing -> attacking (target P0 Town Hall)
[07:52] P0 lost 3 Footman, 1 Peasant (to P1)
[08:10] P0 lost hero Paladin "Uther" (level 4) — killed by P1 Blademaster
[08:11] P1 killed creeps: 3 Gnoll, 1 Gnoll Poacher
[09:30] P1 researched Berserker Upgrade
[09:30] STATUS P1 gold=310 lumber=140 food=54/70 workers=16 heroes=[Blademaster L5, Shadow Hunter L3]
[09:30] STATUS P1 army=[6 Head Hunter, 4 Grunt, 2 Shaman]
[09:30] STATUS P1 buildings=[…]
[09:30] STATUS P1 AI build=massgrunts>taurens mode=attacking squad=48food target=P0 Keep enemy=seen 14 air 0 ranged 6
[09:30] PERF fps=58 speed=Fast units=212
```

事件：建筑开始 / 完工 / 升级 / 损失（带击杀者）、
训练出的单位（按每玩家每秒求和）、英雄雇佣、升级、
阵亡（带击杀者）与复活、按等级的研究、
按击杀者每秒求和的单位损失、野怪击杀、
Computer+ 的 build 转换及 AI mode 或 target 的每次变化、
聊天行、作弊、游戏速度变化，以及每个玩家的
VICTORY/DEFEAT。每 30 游戏秒一个每玩家的 STATUS 块
（钱袋、人口、工人、英雄、军队、建筑），
每个 Computer+ 座位一个，以及一条 PERF 行
（帧率、速度、单位数）。
收尾是计分界面的文本版 —— 结果、单位/英雄/资源得分、
生产/击杀单位数、最大军队、金币、木材、
损失的维护费、科技 %、英雄。

## 它如何保持轻量

- **每游戏秒看一次，靠 diff。** 它走一遍单位表，
  与一秒前所见的比较 —— 诞生、建筑的
  `constructionLeft` 到 0、类型变化、英雄等级、研究等级
  —— 而不是钩住 sim 内部。**唯一**的钩子是死亡
  （`SimWorld.deathObserver`），因为只有死亡那一刻知道击杀者。
  它从不测帧；那是可选开启的 perf 记录器的活。
- **行被缓冲、每 5 s 冲刷一次**（以及 `pagehide` 时），
  于是一次崩溃最多丢五秒 —— 值得读的对局往往正是
  收场糟糕的那些。
- **每文件约 1 MB。** `logStore` 把写得更多的对局
  在行边界处滚到 `<name>.part2.log`、`.part3.log`…，
  每份以 `# continued from …` 开头。
  一场 40 分钟四人局是几百 KB，所以多数从不滚动。
- **不保留三天前的。** 应用（或开发服务器）启动时、
  以及每次对局开始时，`.logs/` 里最后写入早于三天的
  每个文件都被删除 —— perf 记录器自己的会话也包括在内。
- **只有权威记录。** 单人和 LAN 主机；
  一个 LAN 客户端的世界是受迷雾限制的副本，
  会记下一局它看不见的对局。

## 测很多局：Sim Speed 作弊

开发工具抽屉（聊天里 `/dev`）→ Cheats → **Sim Speed**：
游戏节奏按其 Game Speed 档位的**百分比**，
100 %（关闭）到 10 000 % —— 输入数字按 Enter，
或取预设（300 / 1000 / 3000 / 10000 %）。
与每个作弊一样仅限单人（`MapViewerScene.setSpeedBoost`）。
sim 仍走完整的固定步，于是加速的一局与 100 % 时
完全一致地演完 —— 只是更早 ——
且追赶上限随之增长；
一个加速帧花在步进上从不超过 `BOOST_FRAME_MS`（100 ms），
于是窗口保持应答，而真正的上限由机器而非数字决定。
日志记录这次变化（`sim speed 3000% (cheat)`），
且每条 PERF 行都带上当时生效的速度。

这个机制所为之建的循环：
`?dev&map=EchoIsles&ai=plus-insane&observe&seed=7`
（一局被观战的 Computer+ 对局），
打开抽屉、设好节奏、让它演完，然后读最新的 `.log`。
