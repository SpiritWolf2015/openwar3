# `.w3ga` —— 一份 Warcraft III 录像的状态，由真实游戏所报

[English](../w3ga.md) | 简体中文

一份 `.w3g` 装着大厅和玩家的输入、**没有状态**
—— 没有钱袋、没有生命、没有任何东西的计数
（[`src/w3g/README.md`](../../src/w3g/README.md)）。
于是在 OpenWar3 里重演一份会漂移，
而文件里没东西说漂了多少、漂在哪。
一份 `.w3ga`（"advanced"）是缺的那一半：
**原始**引擎拿那些输入做了什么，
在真实客户端播这份录像时读出来。

    testReplay2.w3g  ──(真实 Reforged 客户端 + 它的 Observer API)──►  testReplay2.w3ga
         输入                                                          状态

| 部件 | 状态 | 它是什么 |
|---|---|---|
| API reader | **done** | [`tools/replay-converter/observe.cjs`](../../tools/replay-converter/observe.cjs)：游戏的 Observer API，在 Linux 上经 Wine 的 shared section 读 |
| recorder | **done** | [`tools/replay-converter/record.cjs`](../../tools/replay-converter/record.cjs)：围着真实游戏里一次回放的 `prepare` / `watch` / `restore` |
| 格式 + reader | **done** | [`src/w3g/w3ga.ts`](../../src/w3g/w3ga.ts)：writer（快照 → 变化行）和 `parseW3ga` |
| 无人值守录制 | **done** | [`docs/w3ga-recording-workflow.md`](../w3ga-recording-workflow.md)：一个有 computer use 的 agent 播这份录像 |
| 转换 | **done** | [`tools/replay-converter/convert.mjs`](../../tools/replay-converter/convert.mjs)：`.w3g` + `.w3ga` → `.o3r`，即被**引导**到原始状态（下）的重演 |

## 它从哪来：Observer API

Reforged（1.32 及以后）把观战 overlay 所显示的东西发布进一个命名共享段
`War3StatsObserverSharedMemory`，
并在一场对局或一次**回放**运行期间刷新它。
它是游戏自己提供给旁边工具的门（直播 overlay 就读它），
于是没有从它的进程里读、打补丁或搬出任何属于游戏的东西，
地图或录像里也没有任何东西被改动
—— 游戏打的正是玩家打过的那局。

- **那段是游戏的。** 只要客户端在跑它就存在
  （3.0.1.24371 上版本字段 3001），刷新率为 0：关闭。
  一个 reader 写一个速率把它打开。
- **在 Proton 下它是一个文件。** Wine 把一个命名段保存成 wineserver
  （和游戏）开着的 memfd，于是同一用户的 Linux 进程
  把它当 `/proc/<pid>/fd/<n>` 读写
  —— 靠它的链接名 `wine-mapping` 和大小（181,219,642 字节向上取整到一页）找到。
  不需要 Windows 程序，也不需要编译器。
- **布局**是社区对它的读法
  （MIT 的 `warcraft3-stats-observer` crate 和 war3observer 背后的 `war3structs` 包），
  对着活动客户端逐字段核对过：
  一个紧凑的头（版本、刷新率，然后 in-game flag、时钟、座位数、游戏名、地图路径）、
  28 个各 6,416,738 字节的座位
  （钱袋，然后是英雄、建筑、研究、单位种类、队列与物品的 999 项列表），
  以及 999 家商店。`tools/replay-converter/observe.cjs` 是偏移量的唯一一份拷贝。
- **刷新按墙上时间。** 客户端最快取 200 ms（更低的速率会被抬到 200）。
  实测：1X 时两次刷新间时钟走 200 ms，8X 时 1,600 ms。
  于是回放速度就是分辨率 —— 4X 给每 0.8 游戏秒一个样本
  —— 而一个样本的时钟永远是引擎 25 ms 步的倍数。
- **一份回放加载时游戏写下自己的速率**（2000 ms）、
  盖掉 reader 设的那个，并在回放中途再接受一次 reader 的速率。
  所以 recorder 在每次 tick 把 200 放回去；
  只在回放前设一次，让头一次运行成了每 8 游戏秒一个样本。
- **一次读可能撕裂**，因为游戏边写我们边读：
  recorder 只保留时钟在读取期间没有动过的样本。

`node tools/replay-converter/observe.cjs --on` 打印 API 此刻装着什么。

## 为什么不用一份地图脚本

第一版把我们自己的一份 observer 脚本铺进地图的一份拷贝
（Lua：在每个单位事件上挂 trigger，`Preload` 文件导出），
在那上面播回放。它记录的多得多 ——
每一击连同它的伤害、每条命令和施法、位置 ——
但**回放打的是另一局**：在 testReplay2（W3Champions，25:18）上，
被观测的那次以 6 次死亡结束，
而真实那局约有 111 次击杀。
2026-12-20 二分、每次运行都对着未改动地图自己的结局核对
（447 金、992 木、63/82 人口；得分 104,027 对 85,519）：

| 地图的脚本 | 游戏 |
|---|---|
| 未动，重新存了归档 | 真实那局 |
| 加了一行注释 | 真实那局 |
| 加载时造 20,000 个一次性的 Lua table | 真实那局 |
| `main` 链到一个什么都不做的 observer | 真实那局 |
| `main` 链到那个 observer | 2:00 起不同（无英雄，12/12 人口） |

所以是脚本的**工作**改了那局，不是它的存在。
回放的命令按引擎内部对象 id 点名单位
（起始单位是 15,724 … 16,193，约隔 23），
而 observer 的 trigger、事件、计时器和 region 都是 agent，
多半从同一个计数器取号
—— observer 启动之后造出的每个单位，
于是都成了与命令所点名不同的对象。
一个地图 observer 只有在某个已知时刻一次性造完自己所有对象、
并按偏移重写回放后来的 id 才可能成立；
那被搁下，改用了 API。
脚本那一版在 git 历史里，万一以后还想要
（它的 `Preload` 导出和回放期间抛出 `EVENT_PLAYER_UNIT_SELECTED` 都成立）。

## 录一份

```bash
npx tsc -p tools/tsconfig.w3g.json
node tools/replay-converter/record.cjs prepare ~/Downloads/testReplay2.w3g --docs "<…/Documents/Warcraft III>"
node tools/replay-converter/record.cjs watch   ~/Downloads/testReplay2.w3g --docs "<…/Documents/Warcraft III>"
```

`prepare` 把录像原封不动拷成 `Replays\w3ga\current.w3g`。
`watch`（游戏在跑时）打开 API、
等这张地图的一次**全新**开始、
留下每个时钟动过的样本，
并在时钟停在回放结尾三秒后把 `testReplay2.w3ga`
写在录像旁边
—— 或在一分钟什么都没有后写下已有的并说 `INCOMPLETE`。
它移除那份拷贝、再把 API 关掉。
回放本身在游戏里启动（workflow 文档有那些点击）：
客户端只有被 Battle.net app 启动时才是登录状态。

## 格式

文本、一行一条记录：`<ms> <kind> <fields>`。
`<ms>` 是游戏时钟，也就是一份 `.w3g` 的时间槽加起来那个。
一条记录只在它说的东西与上次样本相比**变了**时写下，
于是一个值保持到下一行提到它。
第一行是 `W3GA 2`，
其下的 `# key: value` 行是 recorder 的
（录像、时长、地图、样本数）。
一个 rawcode 就是它那四个字符
（无法打印时是 `#xxxxxxxx`）；`-` 表示无。

| kind | fields | 什么 |
|---|---|---|
| `H` | `v= source= refresh=` | 头；`refresh` 是 API 的速率、按墙上 ms |
| `pl` | seat race team color type handicap name | 一个座位（race 1 人族 2 兽族 3 不死 4 暗夜；type 1 玩家 2 电脑） |
| `r` | seat result slotState | 一个座位怎么样了（result 0 胜利 1 失败 2 平 3 还没有；slotState 1 在玩 2 已离开） |
| `s` | seat gold lumber foodUsed foodCap goldMined lumberMined goldUpkeepLost lumberUpkeepLost goldTax lumberTax apm | 钱袋与它的终身计数 |
| `h` | seat n type level xp hp maxHp mana maxMana dealt taken selfDamage healed deaths kills selfKills heroKills buildingKills aliveMs | 一个英雄；`n` 是它在该座位列表里的位置，即英雄到来的顺序 |
| `ha` | seat n ability level isHero dealt healed cooldown remaining | 一个英雄的某个技能 —— 等级或总计变动时写，或冷却**上升**时（一次施放）写 |
| `hi` | seat n slot item charges | 一个英雄的腰带槽（`-` 为空） |
| `ut` | seat type alive total dealt taken healed | 一种单位：站着多少、曾经造过多少，以及该种类的伤害总计 |
| `st` | seat type/built%/upgrade% … | 该座位的建筑，整张列表 |
| `up` | seat tech level max progress% | 研究 |
| `q` | seat type/progress%/kind … | 正在训练（kind 1）、研究（0）或复活（2）的，整张列表 |
| `it` | seat item level collected purchased sold used destroyed dealt healed | 一种物品，按计数 |
| `sh` | n type owner item/stock/max … | 一家商店的存货 |
| `end` | `complete` / `incomplete` | 回放是否被看到了结尾 |

推导出来的，在 `w3ga.ts` 里：`unitLosses`
（同种类的两条 `ut` 行之间，`之前活着 + 造出 − 现在活着`
—— 升级成另一种算作旧的一种损失）
和 `heroDeaths`（`deaths` 的每次上升）。

## 它不装什么

API 是一个 **OVERLAY** 的视角，于是 `.w3ga` 也是：

- **没有单个单位。** 单位按种类计数；只有英雄是一个一个的。
  没有位置、没有朝向、没有非英雄的生命，
  于是这里没有任何 `.w3g` 对象 id 被绑到什么东西上。
- **没有单记打击、没有掷骰。** 伤害是按英雄、按单位种类、
  按技能、按物品累计的总数；一次暴击或一次 miss 单独看不出来。
- **没有命令、没有作为事件的死亡** —— 一次死亡是一个计数在某个样本、
  在样本间隔内掉了。
- **样本之间没有东西**：4X 时是 0.8 游戏秒。
  一个总数在每个样本上仍是精确的。
- **对局已定之后什么都没有。** 在 testReplay2 上 `r` 行
  于 1,472.7 s（24:32，输家离开）转成胜利/失败，
  而 1,471.9 s 后没有钱袋再动过，
  尽管回放跑到 1,518 s。
  W3Champions 的页面是 19,206 金已采、对文件的 19,199；
  木头（6,366 / 3,620）和输家的金（11,459）是精确的。

它给出的是精确的、而且是游戏自己的：
钱袋与终身收入、每个英雄的等级、经验、生命、蓝、
击杀、死亡、技能和腰带、每种的计数、
当时在建、在研究、在训练什么，以及商店的存货
—— 一份转换出的 `.o3r` 可以逐样本拿来量的尺子。

## 引导：把原始的状态铺在重演之上

一份在 OpenWar3 里重演的 `.w3g`
（[`src/w3g/README.md`](../../src/w3g/README.md)）会漂移：
两个引擎打的不是一样的仗。
录像旁有一份 `.w3ga` 时，converter 还**引导**它
（[`src/w3g/steer.ts`](../../src/w3g/steer.ts)）：
在每个样本把每个座位与原始比较、纠正不同之处。

| 什么 | 怎么 |
|---|---|
| 钱袋 | 一有不同就设成原始的 |
| 英雄 | 按类型、按到来顺序配对；等级与经验抬高，生命与蓝在偏离池子 10 % / 20 % 以上时设定，原始那个死了就杀掉，大厅立着时在它处复活，每个腰带槽设定；原始有、我们从未训练出的一个，20 s 后造出 |
| 单位 | 按种类（`ut`）：我们的比原始多 4 s —— 最伤的被杀掉；少了 —— 缺的造在同种类的其他旁边，否则在大厅 |
| 建筑 | 4 s 后：我们的一座、其下一 tier 原始已换成的，被**就地升级**（我们的 Town Hall、它的 Keep）；原始已没有的一座被摧毁；原始有、我们从未开始的一座**已完工的**，造在其玩家下令建它的那个点 —— `.w3ga` 没有位置，`.w3g` 的建造命令有（`src/w3g/sites.ts`） |
| 研究 | 原始达到的一级被授予，连它的单位替换一起 |

升级规则之所以存在，是因为 API 在升级期间把一座大厅列在**旧**类型下、
完工时列在新类型下：
一座这里比那里晚四秒完工的 Keep，过去被读成
"一栋原始已不再有的 Town Hall"，然后被摧毁。

每一次纠正都是 `.o3r` 的一个 **INPUT**：
一个 `fix` 事件（`src/game/replay.ts`），
由 [`src/game/replayFix.ts`](../../src/game/replayFix.ts)
在它被造出时和回放时应用。
它按 id 点名它碰过的每样东西（杀哪个单位、给哪个英雄升级）
—— 在录制时一次决定 ——
于是回放既没有 `.w3ga` 也没有 steer 也能同样播回，
而对引导规则的一次改动永不改变一份已写下的 `.o3r`。
宽限期和余量是我们的：两局在一切上都差几秒，
而那里 3:02 训练出、这里 3:05 训练出的一个 Footman
不是造一个再杀一个的理由。

## 状态

转换走到哪、下一步是什么
—— 包括读内存那个问题 ——
都放在一处：
[`tools/replay-converter/README.md`](../../tools/replay-converter/README.md) 的 "Status"。

## 测试

- `tools/tests/w3ga-test.cjs` —— writer（只写变化行、
  靠冷却找出的一次施放、一个带空格的名字）、
  reader、推导出的损失与死亡，
  以及从一个手工搭出的段里读回的 API 字节布局。
  不需要安装、不需要游戏。
