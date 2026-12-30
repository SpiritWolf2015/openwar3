# 多人游戏 —— 权威、传输，以及通往它的路

[English](../multiplayer.md) | 简体中文

OpenWar3 如何让两个浏览器玩同一局游戏，为什么权威（authority）跑在**主机**而不是云主机上，
以及引擎里首先要改什么。本文在两点上取代了最初
[`OpenWar3_PLAN.md`](../../OpenWar3_PLAN.md) §7–8 的草图（托管与服务端数据）；§7 的其余部分 ——
增量快照、兴趣区域裁剪、v1 不做客户端预测 —— 依然成立。

**本文同时也是进度跟踪表** —— 哪些已落地、下一步是什么、哪些是刻意推迟的，
见[现状](#where-we-are)。阶段推进时请更新那张表。

## TL;DR

| 决策 | 选择 | 理由 |
|---|---|---|
| 权威 | **一台机器持有真相，那台机器就是主机** | 有服务器权威的语义，却没有服务器账单 |
| 局域网 | 主机是权威，客户端直连 | 不绕云端，也不依赖在线 |
| 互联网 | 主机**仍是**权威；云主机**负责引见**，且**只中继**无法直连的流量 | 客户端与主机建立 WebRTC 链路（[直连](#direct-links-webrtc)）；中继是信令通道兼兜底 |
| 专用云端 sim | **推迟**，并非设计上排除 | 同一个权威模块日后换套传输即可重新部署到付费实例 |
| 确定性 | **同步不要求** | 只有一台机器在模拟。保持 sim 干净是为了回放与测试 |
| 下行 | 增量快照约 10–20 Hz，按 AoI 过滤 | 依 §7。AoI 同时充当战争迷雾与反全图 |
| 客户端预测 | **v1 不做** | RTS 能容忍指令延迟；显示一个"指令已收到"的勾 |

## 为什么是主机，而不是服务器

方案最初把权威 sim 放在一个付费 Render 实例上。v1 有两条约束否掉了它，而一个设计同时解决了两者。

**约束 1 —— 免费托管。** 最初的 [`OpenWar3_PLAN.md`](../../OpenWar3_PLAN.md) §8 已经写明：
Render 免费档"15 分钟后休眠 + 共享 CPU —— 不适合实时的权威对战"。这没错。免费实例大约只有
十分之一个共享 vCPU；[`src/sim/world.ts`](../../src/sim/world.ts) 每 tick 要对一个 9,600 行的
`SimWorld` 跑好几遍逐单位遍历，撑不起 20 Hz 的对局。Railway 的免费额度是一次性赠金，并非长期
套餐。**"服务器权威 + 免费托管"按字面是走不通的。**

**约束 2 —— 法律边界，而方案在这点上自相矛盾。**
最初的 [`OpenWar3_PLAN.md`](../../OpenWar3_PLAN.md) §8 禁止"在你控制的任何服务器上放置受版权
保护的素材"，并把风险评为**严重**。但权威 sim 需要单位数据才能运行，而
[`src/data/`](../../src/data/) 装的是 **SLK 加载器，不是表格** —— `loadUnitRegistry(vfs)` 在运行时
从用户的 MPQ 里读 `Units\UnitBalance.slk` 等文件。于是云端权威离了它无权托管的暴雪数据就无法
工作。绕过办法（开局时由主机上传派生出的注册表，仅存内存、绝不落盘）确实存在，但难度明显更高。

**以主机为权威一次解决两者。** sim 跑在一台我们不用付租金的机器上，暴雪数据也从不离开本来就
合法持有它的那台机器。云主机降级成中继与大厅目录：socket、房间、NAT 引见。这类 IO 密集型工作
正是免费档真正擅长的。

开发者想要从"服务器权威"里得到的一切都原封不动地保留下来：

- **恰好一台**机器持有游戏状态；客户端发送指令，并按被告知的内容绘制；
- **断线重连**可用 —— 权威持有状态，用一份完整快照应答重新加入；
- **AoI 过滤**依旧意味着客户端永远不会收到它看不见的东西。

### 我们接受什么

把这些明说出来，好过日后才撞上：

- **主机的延迟优势。** 主机自己的指令以零 RTT 生效，在 RTS 里是真真切切的。可以缓解：让主机把
  自己的输入按房间内 RTT 的中位数缓冲 —— 有意给主机加 handicap 以与房间对齐。有竞技需求前值得做。
- **主机断开即终局。** v1 不做迁移。主机迁移是个大功能（对局中交接状态），明确不在范围内。
- **主机可以作弊。** 它握有完整状态。朋友之间可接受，排位则不可接受。

这三条都由**同一个**模块在有了付费理由后重新部署到专用付费实例来解决。这就是迁移路径，也是
权威必须写成与传输无关的原因（见 Phase E）。

## 整体形状

```
  LAN                      Internet                     Later (paid)
  ───                      ────────                     ────────────
  host ── authority        host ── authority            cloud ── authority
   │                        │                            │
   └── client(s)            └── relay(cloud) ── client   └── client(s)
                                 lobby/rooms/NAT
```

三列共用一个 `Authority` 实现。它不得 import 传输、DOM 或渲染器 —— 只认 `SimWorld`、注册表，
以及指令流进 / 快照流出。

## 跑起来 —— 中继在哪里

中继是一个进程，而浏览器页面当不了进程：标签页里没有任何东西能监听 socket，所以"创建大厅时
启动中继"对客户端而言无论如何都不可得。真正可做的是让这个进程隐形 —— 而"用哪个中继？"
永远只有一个诚实的答案：**谁提供的页面，就是谁**。

于是 `defaultRelayUrl()` 从 `window.location` 推导地址 —— 连 origin 一起 —— 三种部署的区别
只在于那个 origin 上站的是谁：

| 部署 | 谁提供页面 | 谁提供中继 | 客户端推导出的地址 |
|---|---|---|---|
| `pnpm dev --host` | Vite | 同一个 Vite 服务器，路径 `/relay`（`tools/vite-plugin-relay.ts`） | `ws://<dev host>:5173/relay` |
| `pnpm preview` | Vite preview | 同上，同一个插件 | `ws://<host>:4173/relay` |
| 导出的游戏（Electron） | 它自己的进程 | 它自己的进程，就在旁边 | `ws://<host>:<port>/relay` |
| 互联网 | 静态托管（Vercel） | 一台云主机（`server/relay.mjs`） | **`VITE_RELAY_URL`** —— 唯一两者不是同一台机器的情形 |
| OpenWar3 服务器 | 上述任意一种 | Railway（`server/`，见下文 —— 欧洲、美国和亚洲），每个客户端连同它自己的都盯着 | `wss://openwar3-eu.up.railway.app/relay`（欧洲，默认）、`openwar3-us…`、`openwar3-asia…` —— `src/net/officialServer.ts` |

这把局域网对战压缩成**一条命令加一个防火墙口**：主机上 `pnpm dev --host`，另一台访问
`http://<它的 ip>:5173`。第二台机器能否成功也因此由第一台决定：能加载页面的机器按构造就能
连到中继，因为两者同源。旧的两端口方案会出现页面加载完美、游戏列表却空空如也 —— 没人启动的
第二个进程，或者没人开放的第二个端口。

三个文件、三份职责，而拆分本身就是要点：

- **`server/rooms.mjs`** —— 规则（房间、peer、路由）。没有 socket。也在进程内供
  `tools/loopback.mjs` 使用。
- **`server/wsAdapter.mjs`** —— 线路（JSON 分帧、解析错误、ping/reap 心跳）。
  上述每种部署共用，所以"哪些 socket 已经死了"只有**一个**答案。
- **`server/relay.mjs`** —— 端口，仅此而已。这是部署到云端的产物，且必须保持无需构建步骤即可
  部署，所以它与 `rooms.mjs` 都是纯 `.mjs`。

Vite 插件以 `noServer: true` 挂载且只认领 `/relay`，因为 Vite 的 HMR socket 就在同一个 HTTP
服务器上。Vite 自己的监听器只认领 HMR 路径上带 `sec-websocket-protocol: vite-hmr` 的 upgrade，
其余一律忽略，于是两者互不知情地共存 —— 但这里若有个认领范围过宽的监听器，就会吞掉 HMR，
让每次改源码都变成手动刷新。

### OpenWar3 服务器（Railway）

`server/` 是独立的可部署单元：`server/package.json`（只有 `ws` —— 仓库根目录的安装会把
Electron 二进制拉下来）。它在 Railway 项目 `openwar3` 里以**三个**服务运行，每个区域一个
（议题 #225）：

| 服务 | 区域 | 域名 |
|---|---|---|
| `openwar3-eu` | 西欧，阿姆斯特丹（`europe-west4-drams3a`）—— **默认** | `openwar3-eu.up.railway.app`（`openwar3.up.railway.app`，以及 0.3.61 之前一个名为 `openwar3` 的服务） |
| `openwar3-us` | 美国东部，弗吉尼亚（`us-east4-eqdc4a`） | `openwar3-us.up.railway.app` |
| `openwar3-asia` | 东南亚，新加坡（`asia-southeast1-eqsg3a`） | `openwar3-asia.up.railway.app` |

它们的设置声明在 **`.railway/railway.ts`** —— Railway 的基础设施即代码，基于 `railway` 开发依赖
编写，每个服务一次 `relay(name, region)`，其余完全相同：GitHub 源（分支 `relay-release`）、Root Directory 为 `/server`、
Railpack、`node relay.mjs`、**一个**副本、失败时重启、关闭休眠、`PORT=8787`（每个生成的域名都指向
该端口；IaC 不管理生成的域名），以及 `watchPatterns: ["/server/**"]`。

区域是一个**服务**，绝不是同一服务的第二个副本：各自持有自己的房间表，因而有自己的游戏列表。
客户端盯着全部三个并合并列表，于是玩家能看到每台服务器上的每一局游戏，且只在**开房**时才选一个
—— 最近的那个，是对它可能遇到的玩家来说转发最快的那个。

该文件**不会**在 push 时生效。它要用 Railway CLI（5.42.1 或更新）在已登录、已关联的检出上执行：
先 `railway config plan`，再 `railway config apply`。此后在控制台里做的修改会与它产生偏差，下一次
plan 会如实指出。没有 `railway.json`：Config as Code 已废弃（读到 2026-12-01 为止），而
2026-08-28 之后创建的服务 —— 也就是这一个 —— 根本无法选择它，这正是本节过去提到的那个文件
从未被读取的原因。

它赖以生存的三条规则，每一条都是"把上面所有游戏全弄丢"的一种方式：

- **一个副本。** 房间表在内存里（`rooms.mjs`）。Railway 随机负载均衡后面的两个副本就是两份游戏
  列表，被分到不同副本上的玩家永远看不到彼此。
- **一次部署会结束其上的每一局游戏。** 房间不会在重启后存活，而 socket 断开的主机会关闭它的房间。
  于是它随一次 **RELEASE** 上线，绝不随 push 到 `main`：Railway 跟随分支
  `relay-release`，只有 `.github/workflows/servers-release.yml` 会动它，
  内容是已发布 tag 时的 `server/`（绝不要手工 push 到那个分支）。
  watch pattern 随后跳过一次没动过那个文件夹的发行版。
  `rooms.mjs` 里的 `PROTOCOL_VERSION` 升级就这样
  与说它的客户端一起到达服务器；在那之前
  从 `main` 构建的会在握手处被拒绝、显示 "(offline)" 那一行。
  要部署或回退到某个发行版：
  `gh workflow run servers-release.yml -f tag=vX.Y.Z -f service=relay`。
- **花的是带宽，不是 CPU。** 它不做任何模拟；只把主机发来的每份快照转发给每个没有
  [直连](#direct-links-webrtc) 的其他玩家，而 Railway 按出流量计费（$0.05/GB）。链路一旦建立，
  该玩家的对局流量就完全不再经过它。一份快照在线路上约每单位 190 字节
  （`tools/tests/sim-wire-test.cjs`：240 单位 + 60 投射物 = 45 KB），所以 60 Hz 下一个非主机玩家大约
  耗费 4–12 Mbit/s —— 主机的上行也是，且是按每个玩家算。
- **一个房间最多 24 席**（`MAX_ROOM_PLAYERS`，`rooms.mjs`）—— 房间拿到的是其主机的
  `maxPlayers`，即地图槽位加板凳。中继无所谓；瓶颈在**主机**的上行，因为每个玩家每秒 20 次
  收到属于自己的载荷。在 Risk Europe 上用 23 人实测（2026-12-14，`?dev&lan=host&peers=23`
  加 node peer）：每人看到约 55 个单位时每份载荷 10 KB（22 人合计 36 Mbit/s），每人约 300 个
  单位时 44 KB（157 Mbit/s），全图揭开时 134 KB（约 470 Mbit/s，始终跟不上 —— 只要跑着，
  积压就一直增长）。

客户端侧：`LanLobby.addRelay(url, "official")`（main.ts 的 `lanSession`，对
`OFFICIAL_SERVERS` 的每一项各一次，EU 优先）把每个都当作一条 Servers List 行来盯着，没有 ✕，
按该顺序排在最前，永不被移除 —— `removeRelay` 不行、beacon 的集合不行、`promote` 也不行，
所以加入朋友的局域网游戏后它们仍在被盯着；从一个官方服务器切到另一个（在欧洲开房，又加入美国
的一局）会用全新 socket 重新盯上离开的那个。`normalizeRelayUrl` 对无端口的公共主机名拨
`wss://` 443，Railway 正是在那里提供生成的域名。Create Game 界面的 "Server:" 行
（`LAN_CREATE_OVERRIDE`）选择房间**在哪里**公布 —— `LanLobby.host(…, on)` 像 `join` 一样把该服务器
的连接提升为主连接 —— 先列出本机，再按 `OFFICIAL_SERVERS` 顺序列出官方服务器，并在主机上次
选中的服务器有应答时打开它，否则只要有应答就开在 **EU**（再否则是下一个有应答的官方服务器）。
`VITE_OFFICIAL_SERVER` 可让某个构建指向别的服务器（逗号分隔），为空则一个都不指向。

### 快照节奏 —— 20 Hz，以及姿态缓冲

<a id="snapshot-cadence--20-hz-and-the-pose-buffer"></a>

主机每 `SNAPSHOT_INTERVAL` = 1/20 秒给每个玩家发一份快照
（`src/game/matchLink.ts`），从 60 降下来的。有了 OpenWar3 服务器，每份载荷都要经中继转发、
中继的出流量计费，主机自己的上行又要按玩家各带一路数据流 —— 节奏变成三分之一，这两项也都变成
三分之一。用替身服务器实测，Echo Isles 开局平均每份载荷约 1.9 KB：60 Hz 下每玩家约
0.9 Mbit/s，现在是它的三分之一。门限上还得加个 epsilon：三次 1/60 的 sim 步长在浮点下求和
会比 1/20 差一丝，于是悄悄变成了 15 Hz。

自 `src/game/simRate.ts` 起，
**主机**的规则也每秒走 20 次，一步一份快照。
一个**客户端**走 60（`CLIENT_HZ`）：
它那一步不跑任何规则，
只老化时钟、滑行记录。
在 Echo Isles 上用两个真实客户端实测，
一个行走单位的绘制速度起伏
与主机还在 60 时一样大
（标准差 22，主机是 17–26 单位/s；
客户端 14–17 对 16–20），
而一条命令出现在屏上仍是同样的 13–97 ms。

让 20 Hz **看起来**不像 20 Hz 的，是客户端的 `PoseInterpolator`（`src/game/poseInterp.ts`）。
它取代的 glide 方案会在每次到达时从当前绘制姿态重开一段，并按主机时间差跑完 —— 但到达并不均匀
（主机在自己不均匀的帧循环里发送，网络又加上自己的抖动），于是早到的载荷让所有单位加速，
晚到的让它们停住：20 Hz 的顿挫，连续六帧不动就会把行走动画切成站立。缓冲为每个单位保留四份带
主机时间戳的姿态，用自己的时钟绘制，跑在最新主机时间之后
`interval + max(20 ms, 2.5 × 实测抖动)` 处，每步最多校正 5 %，只有超过 250 ms 才直接吸附。
它从不外推。只有**姿态**被延迟 —— 载荷其余部分仍在到达时立即生效 —— 所以
`RtsController.walkingOn` 会把仍在滑行的单位算作移动中，而一次挥击会等单位到位才发生，
而不是让它滑着进场。

在模拟线路上做的无头 A/B（`tools/tests/pose-interp-test.cjs`：一个单位以 300 行走，主机帧在
10–27 ms 间不均匀，客户端以 60 Hz 步进）。CV 是绘制出的步长离散度，"held" 指主机让单位行走时
却看不出动作的步数，lag 是绘制位置落后主机真相多远（含网络）：

| 线路 | glide @ 60 Hz（此前） | glide @ 20 Hz | buffer @ 20 Hz（现在） |
|---|---|---|---|
| LAN —— 1 ms + 2 ms 抖动 | CV 0.47 · 11 % held · 22 ms | CV 0.25 · 5 % held · 54 ms | CV 0.05 · 0 % held · 88 ms |
| EU relay —— 45 ms + 25 ms，1 % 的 150 ms 尖峰 | CV 0.55 · 15 % held · 80 ms | CV 0.41 · 12 % held · 110 ms | CV 0.06 · 0.1 % held · 152 ms |
| 差 wifi —— 80 ms + 60 ms，3 % 的 250 ms 尖峰 | CV 0.69 · 20 % held · 133 ms | CV 0.56 · 19 % held · 165 ms | CV 0.06 · 0.1 % held · 221 ms |

实机、同一台机器上的真实双客户端对局（devBoot `?dev&lan=host|join`，加入方让五个农民来回走，
逐帧采样每条绘制记录姿态）：60 Hz glide 在 1 300 份载荷中有 4.3 % 的行走帧停滞
（最差连续 7 帧，速度 CV 0.33）；20 Hz buffer 在 439 份载荷中为 1.5–2.7 %
（最差 5–7，CV 0.24–0.28）。**对照组**是主机在同一局、以同样方式采样的同一些单位记录 ——
5.8 % 停滞，最差 9，CV 0.35。权威自身的运动比客户端画出来的更毛糙，因为一群农民挤过人群时
确实会走走停停：客户端上剩下的，是 sim 的抖动，不是线路的。

代价是延迟：比 60 Hz glide 多出大约一个间隔（50–70 ms）的绘制滞后。客户端自己的**指令**不受
节奏约束 —— `expedite` 会在指令生效的那个 tick 就把带着其首批后果的载荷发出去 —— 所以该玩家
等的是网络，然后是这段延迟，而不是下一次广播。

同时修掉的还有：`swingFollowThrough` 过了线路却从未被 applier 写入，于是在客户端上每次致命一击
都会直接弹回站立。

**我们自己的单位提前出发。** 延迟是一段**未来**姿态的缓冲，为的是在下一份载荷到达前单位总有地方
可走。站着的单位用不上它：共享时钟与让它动起来的那份载荷之间全是同一个站立姿态，把延迟等完
纯属浪费 —— 那是点击到单位起步之间的延迟，正是玩家能感觉到的那个。所以**本地**玩家一个从静止
开始移动的单位（`PoseInterpolator.push` 的 `eager`）用自己的时钟绘制，从它上一个站立采样起步，
掐着点在下一份载荷到期时恰好抵达最新姿态（节奏给出"何时" —— `lastDue`，因为指令的载荷是
`EXPEDITED` 绕开它的 —— 抖动余量再加一个客户端步长给出"多晚"）。上限是真实时间的 95 %
（`CLOCK_RATE`），这使它能在一秒内滑回共享时钟，而且绝不画到共享时钟本会放置的位置之后。
在同样的模拟线路上、每种 200 次指令实测，单位为从移动载荷落地起算的 ms
（`tools/tests/pose-interp-test.cjs`）：

| 线路 | 首次可见动作，此前 → 之后 | 显示行走动画，此前 → 之后 | 第一秒内的停滞 |
|---|---|---|---|
| LAN | 63 → 18 | 91 → 68 | 0.00 → 0.01 |
| EU relay | 64 → 19 | 95 → 70 | 0.06 → 0.10 |
| 差 wifi | 71 → 22 | 107 → 79 | 0.15 → 0.23 |

"停滞"指每条指令中单位未移动的一个客户端步；LAN 与 EU 线路上行走动画都从未退回站立。
只有我们自己的单位走这条路：对面单位没人在等它们，其行走照旧绘制。

**把问题如实告诉玩家。** 局域网会话失败的三种方式里有两种可诊断，第三种不能，所以界面只说它
确实知道的那些。页面无法测试自己的可达性 —— 它只能连到自己，而"我能加载游戏"恰恰在出问题的
那种情形下为真 —— 但**服务器**知道自己绑在哪个接口、这台机器有哪些地址。于是它随握手把两者
一并上报（`src/net/protocol.ts` 的 `HostInfo`，由 `server/hostInfo.mjs` 构造，经
`reachabilityLine` 打印进 LAN 界面自己的 `NetworkStatusText` frame —— 是我们自己的，
`src/overrides/`，因为 2003 年的界面没有为 2003 年游戏里不存在的问题留 frame）：

| | 界面显示 |
|---|---|
| 完全没有中继 | 现有的连接错误 —— 提供页面的是个不带中继的东西 |
| 绑到 loopback（`pnpm dev` 没带 `--host`） | "Other computers cannot see your games. Restart the server with `--host`." |
| 完全没有网络（打包版游戏） | 同样的后果，但配上它实际具有的原因 |
| 可达 | 此界面什么都不显示 —— 地址打印在游戏**大厅**里，那里才有可加入的局，并从那里复制 |
| 防火墙 | **什么都不显示** —— 见下文 |

防火墙是唯一无法从本进程内探测的，再聪明也改变不了：绑定了的接口不等于开放的端口，只有**外部**
的东西才能区分。所以地址是作为"可以试试"给出的，绝不是承诺；防火墙写进文档（README），而不是
在界面上瞎猜。不同时提供页面的中继 —— 云端的那个 —— 完全不发送报告，因为它自己的地址说明不了
玩家如何连到游戏，而一个错误地址比没有更糟。

**告诉玩家该往哪看。** beacon 落地之前发现是手动的，而且是一个**列表**而非输入框：地址会被
保留、复用、丢弃。**Join Server**（`src/ui/joinAddressDialog.ts`，游戏列表上方的一个图标按钮）
把一台机器加进本机盯着的集合；`LanLobby` 为每个地址开一条 browse 连接，把每个中继的房间合并进
同一个列表。这就是为什么列出的游戏带的是 `ListedRoom.key` 而不只是其中继的房间 id ——
两个主机都可能有 1 号房间 —— 也是为什么加入一局远程游戏会把那条连接**提升**为主连接：
加入之后的一切，名册与对局的全部线路，都走**主机**的中继。主机从游戏大厅读出自己的地址，
点一下即可复制。

beacon 也是这个形状。等它落地，地址从子网来而不是从人来，上面这些一行都不用改。

**桌面应用原生读取安装**（第 2 步，`pnpm app`）。文件夹通过系统对话框询问一次，由外壳记住 ——
放在 OpenWar3 数据目录（`DATA_DIR`），而不是页面的存储里；后者属于某个 origin，哪天应用改从
别的端口提供就丢了 —— 所以普通启动根本不会弹门禁。字节通过 `ow3-install://` 到达页面
（`electron/install.mjs`），它刻意**不是**面向局域网端口上的路由：自定义 scheme 只存在于应用
自己的 session 内，因此另一台加载该页面的机器解析不到任何东西。这既守住了开发服务器资源路由
在其头里写明的规则 —— 交付产物不托管任何暴雪内容 —— 又让应用仍能读取玩家自己的副本。
构建时踩到两个坑：fetch 是**跨源**的（页面在 `http://127.0.0.1:<port>`），所以 scheme 需要
`corsEnabled`、响应需要相应头；`Range` 必须按名字放行，否则每次启动都会在读取 1 GB 的
`data.NNN` 时死掉；另外地图是**懒加载**的，因为一个安装有几百张，为了打印一列名字把它们全读
一遍要花掉几百 MB —— 浏览器自己的选择器返回的是句柄，这里必须与之一致。

**再没人需要手输地址**（第 3 步，`electron/beacon.mjs`）。真正的 WC3 在 UDP 6112 上广播，
游戏就出现了；浏览器根本发不出数据报，于是这是原生外壳才能做的第二件事 —— 加上原生安装路径，
正是它决定了导出为 **Electron** 而非一个普通启动器。本项目考虑过 Tauri 并否决了：它的渲染器是
系统 webview，每个平台一套不同引擎，而这是一个带 shader 补丁的 WebGL2 引擎。

beacon 刻意只占较小的一半。它携带的是"某个说协议版本 N 的 OpenWar3 在这个地址，它的中继在
这个端口" —— 广播里不传任何游戏状态，也只在**去哪敲门**这一点上被信任。之后的一切都是
Join Server 那部分已经建好的中继对话：`LanLobby` 盯着 N 台机器，用一个能区分两个中继房间的
key 合并它们的房间，并在你加入时提升正确的连接。所以发现机制只增加了**一个地址**，仅此而已，
`setDiscovered` 一次调用就够了。这正是这一步很小的原因 —— LAN 列表早已不再是"我们连着的
**那一个**中继的房间列表"，而当年把它写成未来工作时，那才是昂贵的那一半。

值得知道的几个选择：

- **不用 6112 端口。** 那是 Warcraft III 自己的，同一子网里一个真实安装绝不能被我们混淆，
  我们也绝不能被它混淆。beacon 用中继端口加一。
- **协议版本随 beacon 一起传**，这样落后一个版本的构建根本不会被列出，而不是列出却加不进去 ——
  反正它也会在中继握手处被拒。
- **按接口取广播地址**，而不只用 255.255.255.255：受限广播被不少协议栈拒绝，于是同时有 wifi
  和以太网的机器最终只会在其中一条上喊。
- **用启动 id 而非地址来忽略自己** —— 我们会从数据报离开的那个接口听到自己，而一台机器跑着
  两份副本时（就是这样测的）两份看起来都像"我们"。
- **应用运行期间就广播，不只是开房时。** 两秒一百字节在局域网上算不了什么，而且意味着那边
  一开房，这台机器就已经被盯着了：有人开房时游戏列表立刻填满，而不是慢半拍。
- **发现到的地址没有 ✕。** 那不是玩家能删的 —— 机器在广播，两秒内它就回来了，一个当着你面
  自我撤销的按钮比没有按钮更糟。玩家自己输入的地址即便同时被 beacon 携带，也仍归玩家所有。

双应用跑法踩过的坑：推送在集合**变化**时触发，而游戏在 LAN 界面打开时才订阅 —— 远晚于
beacon 找到早已在跑的那台机器。只订阅会让一台始终在的机器一直不被提及，直到它退出再回来，
所以 `onServersFound` 既订阅也主动查询。

### 一台机器上的两个窗口

`pnpm app:lan`（先 `pnpm build`）
并排打开两个小的桌面应用窗口，
玩家 1 和 2，供一个人测多人
（[`tools/lan-test/`](../../tools/lan-test/start.mjs)）。
在一个里开房、从另一个加入：
beacon 已经把这局游戏放进了它的列表。
它们是真正的外壳，只对它们做了五件事：

- **模拟 ping**，不给就是 100 ms
  （`pnpm app:lan 250`，`0` 为不模拟）。
  两边各自把**要发的**东西
  按其中一半、按顺序压住，
  直连和中继都一样。
  一局对局左下角的条显示实测结果。
- **只有 LAN。** OpenWar3 服务器在那里不解析，
  于是一局测试游戏永不被列给玩家。
- **内存上限**，每窗口 5 GB（`--memory=8`）：
  超过之后那个窗口被关掉并说明原因。
- **各自的数据目录**，
  `.lan-test/player1` 和 `player2`
  （git-ignored；删掉即重置）。
  队伍色血条和 Grid 热键每次启动都重设。
- **一次只听得见一个**，前面那个。

`--debug-port=9700` 把 DevTools 放在 9701 和 9702，
其它任何标志都交给 Electron：
`--ozone-platform=headless --mute-audio`
是屏上什么都没有的那一对。

它第一次用就发现
一个谁也够不到的服务器每四秒被拨**两倍**那么多次：
一次被拒的 socket 同时以 error 和 close 收尾，
而 `LanLobby.dial` 对两者都答以重试。
没有外网时这在一分半里吃掉一台机器的全部内存。
现在一次拨号只留一次重试，
且 `WebSocketTransport` 只报告
一条已经建成的连接的丢失（`lobby-test.cjs`）。

### 直连（WebRTC）

<a id="direct-links-webrtc"></a>

走 OpenWar3 服务器时，每条消息都要绕个发夹弯：玩家 → 阿姆斯特丹 → 主机 → 阿姆斯特丹 → 玩家。
两位希腊玩家在对局里看到 130–150 ms，而到中继只有约 64 ms，因为探测对中继做了两次往返，
在姿态缓冲加上自己的延迟之前，每条指令也一样。所以对局一开始，每个客户端就与**主机**开一条
`RTCDataChannel`（`src/net/directLink.ts`），对局流量改走它。权威不动，拓扑仍是**星形** ——
主机是唯一有人要给它发流量的机器 —— 而中继做它擅长的事：给双方引见。offer、answer 与 ICE
candidate 都是普通 `relay`/`deliver` 信封里的 `{ k: "rtc" }` 消息，按 peer id 寻址，因此
**服务器无需改动**，协议版本也没动。

它是 `MatchChannel` 接缝之后对中继通道的一层装饰（`withDirectLinks`，在 `matchLinkFrom` 中应用），
所以 `MatchLink`、加载门禁与终局钩子都分不清一条消息走了哪条路。让这话成立的规则：

- **每条链路一条有序可靠通道。** 原计划给快照开一条不可靠通道，之所以推迟，是构建过程中发现了
  一个理由：快照是状态，但它同时携带**事件** —— fx 爆发、提示、只说一次的倒树通知 —— 而
  `MatchLink.receive` 会丢掉比手上那份更旧的载荷。不可靠或无序通道会整个丢掉一次法术爆发或
  一棵树。把事件拆到可靠通道上，正是一条不可靠通道的代价。
- **切换是有序的。** 链路建立前经中继发出的流量，在第一条直连消息落地时可能仍在途，而指令
  绝不能互相超越（主机会为 `WorldSnapshot.ack` 数它们）。每一端在自己这侧建立时，先经**中继**
  发 `{ cut }`，然后才切换；对端在 cut 到达前扣住该 peer 的直连流量，而中继 —— 每个方向一条
  有序 socket —— 会把它之前发出的所有东西送完再送到 cut。`tools/tests/direct-link-test.cjs` 在伪造的
  30 ms 中继和 2 ms 链路上让指令走完整个握手，一旦拿掉扣留就会失败。
- **中继是兜底。** 10 秒内没建立的链路（对称 NAT、丢 UDP 的防火墙）或对局中途断掉的，让该 peer
  留在中继上，与之前完全一样。客户端一局里 offer 三次（立即，失败后 2 s 和 10 s 各一次）；
  主机只应答，且一次 offer 会替换该 peer 原有的链路。**故意不设 TURN 服务器**：TURN 会中继
  每一个字节，那正是 OpenWar3 服务器已经在做的事。对锥形 NAT，公共 STUN（Google 与
  Cloudflare 的）就够了。
- **身份由中继给出。** 链路绑定在中继给其 offer 打上的 peer id 上，主机只应答已在其对局中
  入座的 peer，于是直连消息的归属与中继本会给出的归属完全一致。
- **只要有任何链路建立，广播就变成每 peer 一次发送**（座位与板凳，按 `matchLinkFrom` 列出的），
  于是有链路的 peer 走直连，其余走中继。在任何链路建立之前，仍是中继的一次广播。
- 超过 64 KiB 的载荷分片发送（后期一份快照有几十 KB，重连追赶更多）。

ping 探测也随之改变：**客户端**只探测主机，因为每条指令和载荷都走那一条链路，而通往另一个
客户端的链路仍在中继上，它的往返时间说明不了该客户端的体验。

**代价。** 每一端的 IP 地址对另一端可见（ICE candidate 就是地址）：主机看到其玩家的，每个
玩家看到主机的。朋友之间没问题；在任何公开场合之前要说明这一点。
`DirectLinks.enabled = false` 让一局只走中继（开发版 LAN 启动加 `&direct=0`）。

**实机实测：** 一台机器上两个无头 Chrome 打一局 Echo Isles，经一个把每一段延迟 37 ms 的替身
中继（主机 → 客户端一次往返 = 四段 ≈ 希腊 ↔ 阿姆斯特丹），由
`?dev&map=EchoIsles&lan=host|join&relay=ws://localhost:8799` 驱动。只用中继：加入方 ping 为
153 ms。直连：1 ms（两者在同一台机器上），且链路建立后经中继的**对局消息为零**。把主机的
链路关掉后，加入方的 offer 无人应答，它以 150 ms 留在中继上，对局照常进行。

### 加入方没有的地图

房间用**路径**指名它的地图，每台机器打开自己的副本。安装里缺这张图（自定义地图）的加入方，
由**主机**把图交给它，就像 Warcraft III 的大厅当年发送地图那样：允许 Join，中继把我们在房间里
入座后，`ui/mapDownload.ts` 立起游戏自带的 `BattleNetPatchDialog`（"Downloading Map"，
`GlobalStrings.fdf` 的 DOWNLOADING_MAP），同时 `net/mapTransfer.ts` 通过普通对局流量**拉取**
文件：`mapget` 第 n 片、`mappart` 第 n 片（48 KiB，base64，同时在途最多八片）。中继在不知情的
情况下转发，因此无需改服务器、无需升协议。主机只提供恰好一个文件，即它所开房间的地图；
其他任何路径一律拒绝。

地图存进安装的 `Maps\Download\`（`assets/downloadedMaps.ts`，缺则创建），走安装进来的那道门：
浏览器选择器的文件夹句柄（写权限在 Join 点击内部申请，那里是唯一的手势）、桌面外壳
（`ow3:map-save`），或开发服务器（`POST /wc3/map`）。通过 `<input webkitdirectory>` 读到的文件夹
不可写，此时地图只在本次会话的内存里。下次 `localMapPath` 会按文件名找到它，不再下载。

下载期间主机把加入方的进度打印在该行自己的 `DownloadValue` 列（`PlayerSlot.fdf`），而带
`LobbySlot.download` 的席位被**排除**在开局之外、也不阻塞开局。所以主机**可以**不等他们就开：
加入方的下载被取消、房间被离开，弹窗显示 "Match started before the download could finish."
席位只有在加入方的**大厅界面**说好了才不再是"downloading"（挂载时发出的 `mapgot`），而不是
最后一片发完时 —— 这样夹在中间的开局绝不会把一个没有大厅可起步的玩家入座。

**请求可能丢，主机也可能老到答不上来。** 每一片请求若无应答都会**再问一次**（`fetchMap`：
第一片每 3 s 一次、最多五次，其余每 6 s 一次、最多四次），于是一条丢掉的中继消息不再终止
下载。失败是带类别的 `MapFetchError`，弹窗分别措辞（`failureLine`）：`no-answer`（主机从未
回答第 0 片 —— 若主机没给 `RoomInfo.version`，而那是只有 0.4.15+ 客户端才发的，那多半是
早于地图下载的 OpenWar3 v0.3.63，它会一声不吭地忽略 `mapget`：2026-11-24 发现的情形，
加入方卡在 0 %）、`stalled`（附已到达多少）、`refused`（主机自己的理由）与 `damaged`
（游戏的 NETERROR_MAPFILEINCOMPLETE）。整张图到了却解析不了，弹窗也会说明（`readable`），
过去这种情况会一声不响把玩家丢回列表。每种结果都会**上报**（下一节）。

### 事件日志

联机对战中发生的一切都记在 OpenWar3 服务器上并**保留**（`server/eventLog.mjs`）：每个事件
一行 JSON 打到 stdout —— Railway 的日志浏览器读取 `message`/`level`，把其他每个键当作属性，
于是 `@event:room.create`、`@level:error` 或 `@mapPath:"Maps\\Download\\X.w3x"` 这类过滤在
那里可用（Hobby 档 7 天，Pro 档 30 天）—— 同样的行以 gzip 压缩的 NDJSON 写入项目私有的
**`logs` 桶**（`relay/<eu|us|asia>/<YYYY-MM-DD>/<HH-MM-SS>_<random>.ndjson.gz`，每分钟或每
512 KiB 一个对象，SIGTERM 时也写），**保留 30 天**：每个中继启动后一分钟扫一次自己的
`relay/<name>/`，此后每天一次，删掉早于 `LOGS_RETENTION_DAYS`（30，开发者定的数）的所有
日期目录（`log.sweep` 记录删了什么）。实测：存储时约每行 100 字节（gzip 后的小对象），
所以 100 玩家一个月 —— 约 360 000 行 —— 约 36 MB。读某一天用桶的 S3 凭据加
`zcat *.gz | jq`。只有部署出去的中继记日志（`relay.mjs` 传 `log`）：开发插件、桌面应用自己的
中继和测试都静默。

**中继**自己写的（server/rooms.mjs）：`relay.start`/`stop`/`crash`（未捕获异常及其栈，在进程
退出前 flush）和每十分钟的 `relay.stats`；`conn.open`/`close`；`room.create`（名称、地图、
版本、速度、主机版本）与 `room.closed`（原因 —— 主机离开/掉线、空房、保留过期 —— 房龄与
峰值）；`peer.join`、`peer.leave`、`peer.drop`、`peer.rejoin`、`peer.hold-expired`、`peer.abandon`、
`peer.dropped-by-host`、`join.refused`（已消失/已满/已掉线）；以及格式错误或未知消息、或抛异常的
处理器（`relay.handler-error` —— 现在是捕获住的，从前保留席位的 `send` 打在 null 上会把整个
进程带走）。

**客户端**告诉它的（`LanLobby.report` → `{t:"report"}` → `client.<event>`）：每条连接上先发
`client`（其版本、回放收集归档所用的**匿名**安装 id、桌面还是 web —— 绝不发它没输入过的名字或
地址），然后 `map-download-start`/`done`/`failed`（类别、详情、进度）/`cancelled`（玩家、开局、
房间关闭所致），主机侧的 `map-send-start`/`done`/`refused`/`abandoned`，`match-start`/`match-end`、
`connection-lost`/`reconnected`/`reconnect-failed`，以及 LAN 会话或联网对局期间的每个未捕获
`error` 或未处理 rejection（`net/onlineReports.ts`：每个不同消息连栈报一次，之后在 10、100、
1000… 次时计数）。报告发给我们正在其上游戏且记日志的服务器，否则发给一个被盯着的官方服务器
—— 于是在朋友机器上的一局也会被记录 —— 两者都不可达时在一个短队列里等待。它只发给 `hello`
里说了 `reports: true` 的中继：更老的中继会答 "Unknown message"，大厅会把它画成错误。
中继给客户端的字段加 `c_` 前缀、只保留扁平值、把字符串截到 4000 字符，且每条连接每分钟
最多收 60 条报告。

### 词语过滤

我们自己的（[`src/net/wordFilter.ts`](../../src/net/wordFilter.ts)；词表是
[`src/net/words/`](../../src/net/words/README.md) 里的纯文本文件，由 `wordLists.ts` 打包）。
一个**名字**里任何位置出现坏词 —— 连写、大写、用数字代替字母 —— 在玩家离开 Multiplayer
界面的输入框、开房或加入时，会变成一个正面的词加名词（"WarmTheory"），记住的是新名字。
一条**消息**只把坏**词**替换成 `@#%!`，所以 "grass" 是安全的。

同一个 `makeName` 也是每台机器的**第一个名字**
（`savedPlayerName`，ui/fdfLan.ts）：
一台什么都没存的机器拿到一个编出来的名字并留着，直到玩家另打一个；
而一个仍存着旧的库存 "Player" 的 store 被**一次**换掉
（`openwar3.playerName.madeV1` 标记已完成，
于是玩家日后自己打 "Player" 就保留它）。
词表缺失期间什么都不存。名字框右边那个 refresh-cw 按钮
另摇一个并立刻留下。

两端都会过一遍：来自中继的每个名字都走 `cleanServerMessage`，于是较老客户端的名字也会被
替换，且换成一个由它**推导**出来的名字（房间里每台机器显示同一个）。对局中**权威**审查它交
给玩家的那份副本（`saidLine`），界面又为较老的主机再审查一次；地图脚本、电脑玩家与回放拿到的
是原样的那行 —— "-hell" 是某张地图的指令，而回放无论日后词表怎么改都必须触发同样的触发器。
中继自己什么都不过滤。`tools/tests/word-filter-test.cjs` 同时钉住什么会被拦、什么会被放过；
`*` 条目误伤了普通词，就在 `allowedwords.txt` 里修掉。

### 有玩家掉线

<a id="a-player-who-drops"></a>

离开一局有两种方式，且是刻意区分的。**主动选择**离开的玩家 —— Quit、End Game、Exit Program、
标签页关闭 —— 走时说 `leave`，立即消失：`peer-leave`、地图自己的
`EVENT_PLAYER_LEAVE`，1v1 里还有对方的胜利。关窗口会被桌面外壳扣住，直到页面把话说完
（`ow3native.onClosing`，`CLOSE_GRACE_MS`）—— 在直连上，这要等回放顺那条链路走完才算数，
于是 `DirectChannel.close` 回一个 promise、正在关闭的窗口等它：
一个 LAN 主机的中继随它的窗口一起死，
丢在那儿的告别会告诉赢了 1v1 的那位玩家"你掉线了"；
Exit Program 向外壳要那次关闭（`ow3native.exit`），
因为页面自己的 `window.close()` 会销毁它且没有 `close` 事件
—— 而浏览器标签页在 `pagehide` 里连同整个
`LanLobby.close()` 一起说 —— 从那里只发一个裸 `leave` 会随页面一起丢失，房间听到的是 drop。
Alt+F4 和标题栏的 X 还不算一次选择：
对局中桌面应用会弹出游戏自己的 Exit Program 框，
窗口一直留到它的 Exit Program 按钮被按下
（`electron/windowClose.mjs`、`MapViewerScene.askExitProgram`）。
这两者无法区分，因为窗口管理器把 Alt+F4 留给自己、
只交给应用一个 `close`。不在对局中时窗口就直接关，
应用自己在退出时（一次更新、一次重新启动、一份更新的副本）也一样。

**连接**断掉的玩家（崩溃、断电、wifi）什么也没说，中继保留其席位（`peer-drop`）。

**所有人等十秒。** 主机用 WC3 自带的
`UI\FrameDef\UI\SuspendDialog.fdf`（"Waiting for players..."、玩家色块与名字、倒计时）把对局
停住 —— 这是暂停的第四个持有者（[pause.md](pause.md)），由主机裁定并以 `suspend` 广播，
于是客户端绝不会在主机已经处理过的掉线上自己冻住。对话框的 "Drop players" 按钮被**去掉**
（开发者的决定：不必让任何人做决定），`MapViewerScene.WAIT_FOR_DROPPED_S` 是开发者定的数；
它的职责是让 wifi 图标闪一闪。掉线的客户端同时在 "Waiting for host..." 后面重拨
`REJOIN_PATIENCE_MS` —— 从前只给一次重拨，两秒的抖动就丢掉了一局。

**主机走了，留下的人赢**，崩溃与主动退出一样
（开发者的规则）。在共享服务器上由中继说明
（`room-closed`）。一局 LAN 游戏的中继跑在主机自己的游戏里、
随它一起死，于是那里得由客户端自己下结论：

- **线路关闭、且整整 `REJOIN_PATIENCE_MS` 内没人应答**：
  `LanLobby.hostIsGone`。
  知道这个服务器属于主机，
  靠它 `hello` 里的 `HostInfo`，共享的那个不发它。
  它应答了却没有那个房间时也一样：
  主机把他们的游戏又开了一次。
  两种应答**不是**胜利、仍是
  "You were disconnected."：
  主机的机器拒绝重连（它在，且放我们走的），
  以及这台机器已不在网络上（`navigator.onLine`）。
- **什么都没关、主机只是不说话了**：
  没电、被拔的网线、一个冻住的游戏。
  对局从前会永远停在那里。
  探测（`MatchLink.tickPing`）现在按真实秒走、
  且穿过一次暂停，于是沉默有了含义：
  `HOST_QUIET_S`（5 s）之后
  `MapViewerScene.watchHost`
  在同一个面板后面停下对局并再拨一次
  （`hostSilent`）。一次重拨只等 `DIAL_MS`、
  不再多等，因为一台没电的机器从不拒绝拨号。
  若服务器放我们回去、主机仍十秒不说话，
  那只是它的游戏挂了，也一样判它走了。
  一个在此之前的主机说它的探测随世界一起停
  （里面没有 `beat`），它的沉默不被评判。

客户端无法区分的，是两台机器都活着时
中间某处被割断的 LAN 网线：
此时各自看见对方离开，且各自被判赢。

**归零时怎么答，取决于该玩家是否还有一方在场上**（`hasAllyPlaying`）：

- **自己一方已无人还在**（1v1、混战）—— 他已**离开**。主机向中继发 `drop`，立即释放席位，
  主动退出者走的同一道门结束游戏。此后的重连会被拒绝（`DROPPED_MESSAGE`），而不会作为新来者
  入座 —— 过期的 token 从前得到的正是后者。
- **仍有队友在打** —— 对局继续，席位在中继保留期的剩余时间里被**保留**（`HOLD_MS`，从掉线起
  两分钟）。每台机器显示 "X has lost connection (Time to reconnect 87s...)"
  （`HudOverlay.setStickyMessage`，原地改写），按中继自己的时钟倒数（`peer-drop` 带 `holdMs`）。
  此时玩家已回到**主菜单**，由菜单来问：先问中继席位是否仍被保留（`seat`，回答剩余毫秒数），
  然后游戏自己的消息框才弹出带同样倒计时的 "Reconnect?"。**Yes** 以该客户端身份加载地图，
  且只在世界站稳后才收回席位（`startGame` 的 `rejoin`）—— 主机会立即用一份完整快照应答重连，
  而还在加载的世界会把它丢掉。**No** 是一次 leave（`abandon`），立刻告知房间而不是留给保留期
  去处理，于是队友马上知道没人会回来了。

**哪些地图可以回来**（`supportsReconnect`，`src/world/reconnect.ts`；开发者定的规则）：
一张对战地图 —— 包括全随机的 "ATR" 图和天梯图，其脚本跑完整个 melee 初始化 —— 以及暴雪发布的
每一张地图，按文件里的签名识别（`world/mapSignature.ts`），所以被改过的 WarChasers 不算。
在其他任何自定义地图上，主机不保留席位：归零时玩家即已离开，无论其一方还有谁，也没人看到
"Time to reconnect"。只要房间在中继上仍开着，其主菜单会在本该询问的位置显示
"Reconnect is only supported for Melee games."。十秒等待与掉线客户端自己的重拨在每张地图上都
一样：那是一个仍站立的世界里闪烁的线路，而不是回到游戏。

让菜单能弹出询问的前提是：客户端的 `RejoinSession` 除 token 外还携带着**对局**（`match`：
中继 URL、start 消息、自己的 peer 与主机的 peer），并且当线路没能恢复而使对局结束时该会话被
**保留**（`giveUp(…, true)`）—— 每次主动离开则清除。由 `pnpm relay:test`（掉线、被拒的迟到
重连、`seat`/`abandon`）和 `tools/tests/lobby-test.cjs`（重拨、保留的会话）覆盖。

**实机实测**（两个无头 Chrome，`?dev&lan=host|join`，`&allies` 把两人放在同一队）：Echo Isles
1v1 里被杀掉的加入方让主机停 0:10 后判负；加入方 socket 断开 4 秒让双方都停这么久，对局继续；
关闭标签页是立即离开。Lost Temple 上带 `&allies`，被杀掉的加入方被保留，重启到菜单，收到
"Reconnect?"（约剩 95 s），并按主机的时钟回到自己的基地；No 把它的单位交给队友
（`ShareEverythingWithTeam`）。重启需要地图被**挂载** —— `?dev&maps=(4)LostTemple.w3m`；
裸 `?dev` 一张都不挂。尚未实机覆盖：桌面外壳扣住关窗口的情形。

### 共享控制

议题 #397。共享控制是结盟矩阵里**所有者**的授权，分两级，而 `Authority.controlOf` 是唯一读取
它们的地方：

- **普通**（`ALLIANCE_SHARED_CONTROL`，Allies 对话框里的勾）让盟友指挥单位。
  它不覆盖所有者的建筑，也不让盟友用所有者的农民建造。
- **完全**（`ALLIANCE_SHARED_ADVANCED_CONTROL`）再加上经济。两者都由大厅的
  Full Shared Unit Control 选项授予，以及队友离开时 blizzard.j 的
  `ShareEverythingWithTeam` 授予。

`dispatch` 里的每道门都问 `commands`（移动它）或 `manages`（用它花钱）。完全控制下账单记到
单位的**所有者**头上，作为 `build`/`train`/`research`/`upgradebuilding` 的 `payer`。
所以打理退出者基地的盟友花的是退出者的金币，用的是退出者的科技与人口。命令卡也通过
`cardPlayer` 以同样方式定价。

另外三条规则：

- **所有者说了算。** 与所有者同一 step 里盟友的指令会被拒绝
  （`ownerCommandAt`，只在裁定时检查）。
- **盟友的指令会给单位打标记。** 它设置 `commandedBy`，此后所有者的圈用安装自带的
  `SelectionCircle*Dotted.blp` 图案绘制。
- **授权变化会播报**，用 `CommandStrings.txt` 的 `Controlgranted`/`Controlrevoked` 两行。
  大厅的种子是静默的。

从任何人那里持有完全控制会升起引擎的 **Team Resources** 面板（`TEAM_RESOURCES`），
位于脚本 multiboard 之下：名字、金币、木材、以及以其维护费颜色显示的人口。

LAN 客户端从主机的 `control`/`allyCommanded` 通道学到这一切。该通道携带授权、完全授权者的
研究进度，以及自己哪些单位正被盟友驱使。授权者的钱袋经 `allies` 通道到达，写入客户端权威
定价所用的账本。

### 地图的屏幕

<a id="the-maps-screen"></a>

客户端跑完地图的 `config()` 和 `main()` 后就再也不推动脚本了（Phase G），于是定时器或触发器
**之后**画的东西从前只存在于主机的显示器上：计分板、倒计时窗口、"The Game will start in 8"。
现在主机会推算其他每个玩家本应看到什么并发给他们。中继无需改动、协议无需升级：这些消息是
不透明的游戏通道消息。

**谁的副本。** 在 WC3 里每台机器都有每块 board 的自己的副本，而
`if GetLocalPlayer() == p` 守护的块只写 p 的那一份。
[`src/jass/seatScreens.ts`](../../src/jass/seatScreens.ts) 把这些副本留在主机上
（`rt.screens`）：句柄表里的 board 是**这台**机器绘制的，另一个玩家的副本在第一次出现差异时
才创建。`writes` 是唯一知道某个 setter 触达谁的地方：所有人、当前这一遍所属的玩家
（`presentationOnly`），或仅主机玩家（`ownPass`，即此类块中主机自己那一遍）。board native
必须经由它，读取则经由 `asked`。**参数**里提问的调用
（`MultiboardDisplay(mb, GetLocalPlayer() == p)`）由解释器按玩家各跑一次（`perSeat`），
和块一样。

**发什么。** [`src/game/mapScreen.ts`](../../src/game/mapScreen.ts)：`scr`，主机发给单个客户端，
带的是**画面**，绝不是脚本的调用。`MapScreens` 每秒看四次，发送 board 变化的单元格、
变化过的排行榜、计时窗口（有窗口出现、消失或漂移时 —— 客户端自己数秒），以及地图中变化过的
frame。一张每 0.03 s 重写同一块 board 的地图代价为零。文本行各说一次且保序，于是在被写入的
那个 step 离开。`scrreq`，客户端发给主机，是回到自己座位的页面请求把全部内容再发一遍；
重连也这么做。

**客户端画什么。** `MapScreenView`，取代它自己脚本的 board。用角上的按钮折叠 board 仍是玩家
自己的事。

**地图自己的 frame**（`BlzCreateFrame`：面板、条、按钮）走同一条路。
[`src/compat/frames.ts`](../../src/compat/frames.ts) 里每个 setter 都写 `writes` 给它的那些副本，
并把句柄记为已变化（`screens.changed`），因为一张地图最多能有一万八千个，且无法被搜索。
[`src/compat/frameWire.ts`](../../src/compat/frameWire.ts) 是两端：`FrameFeed` 把自上次告知以来
每个 frame 上的变化发给一个玩家，每条消息 600 个 frame；`FrameMirror` 在**主机**的句柄下
把它拼成绘制所读的那个 `FrameModel`。模板与美术从不发送：客户端被告知要读哪些 FDF 文件，
然后从自己的地图和安装里取。Direct Strike 的整个屏幕一次 1 MB；在上面点一下是 500 字节。

**点一下**是 `scrfr`，客户端发给主机：frame 与 `FRAMEEVENT`，玩家取自中继的话而不是消息。
`mayPress` 会拒绝该玩家面前没有的 frame、对其禁用的 frame，以及没有触发器要求的事件；
然后以该玩家身份 `fireFrameEvent`，这也正是回放所记录的。在某个玩家那一遍里到达的
`BlzSendSyncData` 以**他们**的身份发出：地图的按钮通常经它应答。

**一个会把**我们**的机器送回家的守卫。** 处理器顶上的
`if GetLocalPlayer() != GetTriggerPlayer() then return`，工作在其下方，是只有点击者那台机器
才跑的东西。我们这一遍的守卫返回，于是该函数余下部分随后以其他每个玩家各跑一遍
（`Interpreter.restAsOthers`，仅呈现，其中的 `BlzSendSyncData` 以他们身份发出）。只有函数自身
体内的守卫会被跟随，而会等待的那一遍到此为止。

**把"哪个玩家在看"存进变量。** 一半地图会写一次 `set me = GetLocalPlayer()` 然后永远拿它比较。
JASS 解释器记住其他每个玩家的机器在"值来自该问题"的变量里存了什么
（`Runtime.seatVars`、`Frame.seats`、`Interpreter.keepSeats`）；读一次就算提问，于是块按玩家
各跑一遍。一个**会做事**的表达式不会为他们再算一遍，他们那边随后是空值。

**LUA 地图的 frame。** 它的块只跑一次、以主机身份，所以必须把主机自己的面板与所有人的面板
区分开，而把某个玩家的面板给另一个看，比什么都不显示更糟。
[`src/compat/lua/localFlow.ts`](../../src/compat/lua/localFlow.ts) 从字节码里读出哪些调用
依赖"谁在看"，穿过局部变量、upvalue、字段、辅助函数与协程。然后
（`SeatScreens.born`、`decidedHere`、`hideElsewhere`）：

- 这类调用写的东西留在主机屏幕上，而它显示或创建的 frame 被**扣留**：
  不发送，挂在它上面的任何东西、它的 tooltip 也不发；
- 在脚本同一处创建、且其中一个被这样显示的 frame，是按玩家各一份，整批扣留
  （Risk Europe 的 Fight Bonus 条）；
- `if GetLocalPlayer() ~= p then Hide(f) end` 会把它对其他人隐藏，尽管主机从未跑过它；
- 其他每个 frame 都是所有人的。

**限制，每一条都已知：**

- **LUA 地图按玩家的面板只归主机。** 加入的玩家得到显示给所有人的东西，没有自己的面板
  （Risk Europe：版本标签和盟友颜色按钮，但没有 Fight Bonus 条）。board 对所有人都是主机的
  视角，`DisplayTextToPlayer(GetLocalPlayer(), …)` 只到达主机，而其处理器在
  `if GetLocalPlayer() == GetTriggerPlayer()` 内应答的点击，对加入的玩家什么都不做。
- Lua 里两种传递答案的方式不跟随：运行时算出的表键，以及一个被判定的块放进 upvalue 的值
  （W3Champions 的时钟，那是所有人的）。
- Lua 地图自己在小地图上的标记从不发送：它按**主机**能看到的来放置。
- 一个既提问又往地图变量里存东西的 JASS 条件，不按玩家各跑一遍。
- 脚本从控制台读到的东西（肖像的血量）是主机的控制台。
- 回来的玩家会被重发整个屏幕，但自定义地图自己的触发器在他离开时做过的事不会撤销。
- 观察者拿到公共副本；没有为观察者跑的 `GetLocalPlayer` 块那一遍。

由 [`tools/tests/map-screen-test.cjs`](../../tools/tests/map-screen-test.cjs) 和
[`tools/tests/jass-lua-test.cjs`](../../tools/tests/jass-lua-test.cjs) 的最后一节钉住。用两个真实客户端在
Risk Europe（Lua：26 行 board、其后续更新、倒计时、共享与私有 frame）、Survival Chaos
（JASS：每玩家一块 board 加一个计时窗口）和 Direct Strike（JASS：每玩家一个 draft 面板，
以及加入玩家的 reroll）上核对过。

## 现状

<a id="where-we-are"></a>

进度跟踪表 —— 阶段推进时更新它。以下全部是计划；这里才是状态。

| 阶段 | 状态 | 备注 |
|---|---|---|
| A —— 时间步与身份 | **完成** | 固定步长（那时 60 Hz、现在 20）、`.doo` 顺序 id、种子来自大厅 |
| 中继 + 传输 + LAN 大厅 | **完成** | 房间、发现、加入、名册 |
| 选图 + Start | **完成** | 创建界面、地图摘要、`start` 握手、两个客户端进入 |
| B —— 剖分 `rts.ts` | **完成** | 权威拆为 `authority`/`formations`/`placement`/`simView`，四者均可独立编译；`rts.ts` 5 382 → 4 227 |
| C —— 指令漏斗 | **完成** | 15 种玩家动作经 `execute(player, cmd)`；`Command` 是线路类型 |
| D —— N 张视野图 | **完成** | `Viewpoint` + `VisionSet`；每个依赖视角的系统各拿一张；`GetLocalPlayer` 针对受众解析；每次重建每视角约 0.75 ms |
| E —— 快照与重连 | **完成** | **主机是权威，客户端按收到的内容绘制。** 149 项的 [JASS 钩子表](#the-jass-hook-table) 已拆分，使无头主机也能构造一份（1–1h）；开局时入座视角（2），小地图为没渲染出东西的视角作答（3–4，3c）。已有快照类型与生产者（5），按接收者做 AoI 过滤（6），并为被夷平的建筑保留按接收者的幽灵记忆（6b/6c）；脚本广播到达每个座位（7），地图自己的 `GetLocalPlayer` 门按接收者各求值一次，主机那一遍写入、额外各遍被消音（7b）。中继核心可在进程内跑测试（8）；指令有线路格式与防伪造的主机入口（9），并能从客户端到主机（9b）。快照穿过真实中继并与客户端自己的 sim 比对（10a/10b），接入每一局 LAN 对局（10b-note），由一份已提交的双客户端启动驱动（10b-harness）。**客户端从载荷绘制** —— 小地图点（10c-1）、模型可见性（10c-2c-1）、姿态/血条/圈/悬停的整帧（10c-2c-2）、选择面板（10c-2c-3）、包括拾取在内的每个屏幕位置问题（10c-2c-4），以及死亡，从而在它没看着时被夷平的建筑保留其影像（10c-2c-5/6d）—— 经由两种结构都满足的同一个 `RenderUnit` 表面（10c-2a/10c-2b）。掉线客户端的槽位在 token 下保留（11a），从 localStorage 收回（11a-client），并以一份不按节奏的完整快照应答（11b）。以对 HEAD 的审计收尾（12）：两个客户端经中继对局，掉线的一个重连到 `drift 0`。遗留：`9b-cmd-shot`，仅缺一次浏览器截图 —— 路径本身由 `loopback-test` 覆盖。 |
| F —— LAN 收尾清单 | **完成** | 按产品形态而非架构形态收尾。**现在两个窗口能通过菜单打一局真正的 LAN 对局**：中继存活（1）、整条流程端到端驱动（2）、开局镜头修正（3）、对局线路不再被创建它的菜单关闭（4）—— 主机 `sent 1731` / 客户端 `received 1731`、`stale 0`，且客户端发出的一条指令能在客户端由快照绘制的视图里让农民走动。一次移动指令后的 drift 日志其实是探测器在比较两个跑着不同输入的世界，现在会如实说明（5），主机结束游戏也会在客户端结束（6），且**一局现在能打到自然终局**：主机夷平败者的大厅，双方都拿到真正的 Victory/Defeat 界面（7）。客户端离开也不再让中继崩溃（8）。**八项全部关闭，停止条件达成**：菜单 → Local Area Network → Create Game → join → Start → 对局 → 自然终局，没有死房间、没有卡住的大厅、没有 desync —— 在修复版构建上端到端跑通（见[收尾跑测](#the-closing-run)）。下一阶段：客户端的本地 sim 不再步进，变成由快照写入的记录存储（Open questions —— 已决定，方案 2）。 |
| 直连 | **完成** | 对局一开始每个客户端与主机开一条 WebRTC 数据通道；中继做信令兼兜底（[直连](#direct-links-webrtc)）。我们自己的单位也不必等完姿态缓冲就能从静止起步（[快照节奏](#snapshot-cadence--20-hz-and-the-pose-buffer)）。遗留：一次真正的跨家庭测试，以及等事件单独走通道后再做不可靠快照通道。 |

| G —— 终场哨响后的线路 | **进行中** | 中继在**对局**分出胜负时被甩开 —— 在 `RemovePlayer`、blizzard.j 自己的终局信号上，除战败外的任何结果都如此（1）；在 Lost Temple 上用四个席位验证过，其中一个玩家战败时房间仍在、线路仍在供数。`?maps=` 现在接地图**名字**，好让 harness 指向某张具体地图（2）。六次 playtest 的 bug 已复现，机制也钉在代码里（3）：训练出的单位在 drain 里以 `localPlayer` 生成（bug 4，单靠方案 2 修不掉）、快照 id 与本地条目 id 的分岔（bugs 1/5/6，方案 2 的目标）、由 rAF 泵动的主机 sim（bug 2，无头不可复现 —— 需要真实窗口），以及一条健康的 10 Hz 线路照原样渲染（bug 3）。Bug 2 **已修**（4）：一个专用 Worker 泵在 rAF 停掉时仍让联网对局的 sim + 生成 drain 跑着；用 rAF-kill 模拟做了 A/B 验证（修复前线路冻结在 `received 90`；修复版在主机渲染循环已死的情况下仍保持 10 Hz 并完成一次训练）。Bug 4 **已修**（5）：训练完成事件带着训练者的所有者，drain 以它来生成（`sim:test` 499，具名的红/绿检查）；浏览器验证过 —— 客户端的农民是绿色且带完整命令卡，主机的人口未被动过。方案 2 的规模核定**完成**（6）：`UnitSnapshot` 已带上每个读者要读的东西；线路缺口是接收者的钱袋（2d）、其科技状态与商店存货 —— 全是按接收者的世界通道，全都要升 `PROTOCOL_VERSION`。applier **已进**（7，2b）：`frozenClient` 的 sim 从不步进，载荷创建/更新/**删除**其记录（`snapshotApply.ts`），反全图不变量有一项已证伪过的无头检查（`sim:test` 512）—— **仍欠浏览器验证**，另有两处已知的中途回归由 2c 来收。2c 的实体 drain **已进**（8）：applier 创建的记录经 `drainSnapshotSpawns`/物品 drain 拿到模型，主机的地基启动器取的是**工人**的所有者而非 `localPlayer`（bug 6 的两半）。**钱袋通道关闭**（9，原缺口 2d）：`WorldSnapshot.stash` 携带接收者自己的金币/木材，applier 整份写入（`PROTOCOL_VERSION` 4）—— 这正是七月 playtest 的 "training instantly canceled"：客户端本地账本漂移（收入只在 sim 步进处累积），它的权威接受并扣了一笔主机拒绝的训练，下一份载荷抹掉队列而本地扣款漏了出去；用抽干主机侧钱袋实机复现，再验证修好（客户端按同步后的数字诚实拒绝，被接受的训练与主机余额对账）。被拒的远程指令现在会在主机的开发控制台点名（`[sync] host REFUSED …`），好让下一次 playtest 报告带上原因。快照**姿态插值已进**（10）：冻结客户端每帧重写记录的 x/y/facing/flyHeight，在两份载荷之间的主机时间差里从上一帧绘制的姿态滑向载荷的姿态（`poseLerp` 在 rts.ts）—— 记录是每个消费者都读的唯一表面（模型、血条、小地图、拾取、行走动画门），于是整帧都继承了落后权威一个间隔的 60 fps 运动；超过 `POSE_SNAP_DIST` 的瞬移直接吸附，迟到的载荷把单位留在主机最后放置的位置。**科技与存货通道也关闭**（11，`PROTOCOL_VERSION` 5）：`WorldSnapshot.research` 携带接收者自己已研究的升级等级（`TechState` 的普查那一半由单位记录推导，无需通道），`BuildingSnapshot.stock` 携带商店货架 —— 数量加补货扫描，因为载荷是 JSON，`Infinity` 以 -1 过线 —— 且只给接收者能购物的商店（中立、己方、盟友；敌方 Vault 的货与其其余情报一样被扣留）。浏览器端到端验证：客户端在自己的 War Mill 研究并读回完成等级（其命令卡层级与需求门现在按主机的真相作答），其货架在另一件商品的上货周期里跟住了主机的数量与计时。关闭这一项时，物品购买也并入了指令漏斗（12）：`mapViewer.buyItem` 曾直接调 `world.purchaseItem` 进 sim —— 单人模式从没察觉，而冻结客户端的购物只是本地演戏、下一份载荷就翻掉 —— 于是 `buyitem` 现在是 `Command`，权威用头顶箭头所用的同一条 `shopBuyer` 规则提名顾客，命令卡只保留纯反馈用的预检查。这又暴露了冻结客户端的一个 sim-tick 依赖：顾客**采纳**住在 `tickShopBuyers` 里，所以客户端从来没有 buyer，会在本地拒绝自己的购买 —— `adoptShopBuyers()` 现在在每次载荷应用后运行，从刚写好的记录推导本地提名（这也正是客户端能画出头顶箭头的原因）。实机验证：客户端的先知经线路买了一瓶无敌药水 —— 主机交付并扣款，货架条目的删除传播过去，客户端与主机精确的金币和物品栏对齐。第二次 playtest 的渲染 bug **已修**（13）：客户端仍旧卡顿，因为 `frameUnit` 画的是**原始载荷** —— 姿态插值在滑行没人读的记录 —— 而方案 2 下记录存储 ≡ 载荷，于是这一帧现在处处读（滑行过的）记录，只有 `drawnFromMemory`/`modelHidden` 还去查索引取那些记录不该携带的按接收者信息；UBERSPLAT 现在是建筑**影像**的一部分 —— 恰在模型显示时显示（live 或 remembered）、随之扣留（`UberSplatOverlay.setVisible`，splat pass 里的逐帧同步）—— 这同时关掉了主机透过已探索迷雾从地面读出客户端未侦察基地，以及冻结客户端在 applier 删掉中立建筑记录处留下的孤儿地基（预置的 `p<i>` splat 现在绑定到其静态已知的预留 sim id，取代 250 ms 的位置匹配剪枝）；还有 drain 生成的**中立**建筑终于在它所在处渲染 —— 条目同步刻意跳过 neutral-passive 条目（地图摆设由地图加载器放置），所以客户端重新侦察到一个商人时，帐篷坐在世界原点，直到 `spawnUnit` 学会自己给实体安排位置。四项都在单标签客户端 harness 里验证：一个假 `MatchLink` + 由页面自身记录构造的合成载荷，就能在没有主机、没有中继、也没有 Chrome 老是冻结的第二个窗口的情况下驱动整条冻结客户端流水线（实测逐帧运动约 3.4 u/frame，对比载荷跳跃 19.9 u；商人周期 省略 → splat 扣留 → 重发 → 帐篷落在它的人行道上，无双重贴花）。第三次 playtest 的小地图与延迟项**已进**（14，`PROTOCOL_VERSION` 6）：NEUTRAL PASSIVE 建筑是每个玩家从加载屏就知道的地图摆设，所以迷雾把它们降为 REMEMBERED 而非 absent（`visibilityFor`）—— 冻结客户端保留其记录、模型、图标与 splat，且只能靠发现得知其被毁（幽灵路径本就产出了恰好这条规则）；CREEP-CAMP 标记在权威上按接收者计算（`HostSources.creepCampsFor` → `CreepCamps.markers(viewpoint)`）并随快照携带，因为客户端的记录存储只装着发给它的野怪，拿它做聚类会把每个未侦察的营地报成已清；节奏为 20 Hz（`SNAPSHOT_INTERVAL` 0.05）—— 迷雾仍按 10 重建，但"指令到动作"的延迟是节奏 + 一段载荷间隔的滑行，两者都减半；主机侧的**拒绝**现在也过线（item 9c，`RefusalMessage`），带上主机重新推导的粗略原因（金币/木材/人口），经客户端自己的拒绝路径浮现 —— 被拒的指令不再是被下一份载荷抹掉的静默演戏。所报的"英雄之后训练被取消"在这个构建的实时线路上**没有复现**（主机裁定日志全绿，农民按真实时机交付，两次）；有了 echo，一旦复发就会在客户端 HUD 和主机控制台同时点名自己。**投射物过线**（15，`PROTOCOL_VERSION` 7）：冻结客户端的 sim 不发射 `SimProjectile`，所以客户端上从未渲染过攻击弹道 —— `WorldSnapshot.projectiles` 现在携带接收者视线内的在途弹体（地面物品的规则：在暗处即不存在），裁剪成姿态 + 飞行（伤害、溅射与命中法术留在后面；`tx`/`ty` 是载荷扣留的目标的位置，作为瞄准兜底）；applier 把它们 upsert 进 `world.projectiles` 并报告 create/remove，渲染器为一次生成播放发射音并流式加载模型、为消失者在最后所在处播放命中爆发，`tickClientProjectiles` 在两份载荷之间用 sim 自己的追踪步推进飞行，于是箭以帧率飞行而不是按节奏跳跃 —— 在单标签 harness 验证（喂进去的一发先知箭在 142 帧里走完 600 单位飞行中的 585，高度从发射 lerp 到命中，模型流式加载；移除清理了记录、实例与加载状态）。第六次 playtest 的三项**已进**（16，`PROTOCOL_VERSION` 8）：**主机**现在也显示未侦察的 neutral-passive 建筑 —— 客户端经快照发送早有了这条规则（14），而主机自己的 `Viewpoint.fogHides` 没有，于是两者对同一件地图摆设意见不一；**法术/技能呈现过线**（`FxSnapshot` —— 圣光爆发之类的一次性特效模型、法术地面贴花、带 "beware" 美术的施法前摇，以及施法音）：这些是谁渲染谁只 drain 一次的 sim **事件**，于是 `rts.tick` 现在是 sim 四条 fx 队列的唯一消费者，把每个事件扇出给自己的渲染器**以及**（开房时）`MatchLink`，后者按 tick 缓冲并冲进每一次 DUE 广播、按"现场有眼"过滤 —— expedited 与 catch-up 发送刻意一份都不带，于是爆发绝不重播；客户端的**指令应答更快** —— 主机在指令生效的那个 tick 向发令 peer 加发一份不按节奏的快照（`MatchLink.expedite`，复用了重连追赶机制），把"指令到动作"延迟里的节奏那一半砍到一个 sim tick。顺手修掉：`applySnapshot` 遍历一个缺失的载荷字段时在 `lastApplied` 被设置前抛错，于是每 tick 对同一份载荷反复抛 —— 冻结客户端带着活线路永久卡死；这些读取现已加保护。验证：loopback 钉住 fx 缓冲/过滤/不重播与 expedited 发送（不按节奏、时钟不受扰）；浏览器 harness 里一份喂进去的圣光式特效在冻结客户端上生成了挂在目标上的模型实例，主机在未探索迷雾下画出了一个未侦察地精商人的影像。第七次 playtest 的三项**已进**（17，`PROTOCOL_VERSION` 9）：**死亡以事件过线** —— 一条记录的缺席读起来和迷雾一模一样，而只有后者才播放倒塌，于是 `WorldSnapshot.deaths` 点名真正死掉的单位（连倒下位置），客户端的移除 drain 把这些 id 经 `onDeath` 路由（倒塌、死亡叫声、尸体）而不是静默退役；与 fx 不同，它们在**每一次**发送都冲刷，因为它们配对的缺席也随每份载荷同行，而静默退役无法撤销退役（客户端路由是幂等的，所以 due 广播的重复不花代价）。**尸体以状态过线**（`CorpseSnapshot` —— 该结构本就是客户端安全的子集），像物品一样按存在/不存在对账，于是客户端的尸体按主机的 88 秒时钟腐烂，并在复活法术消耗掉一具的那一帧隐藏。**变形由 applier 检测** —— 一条 `typeId` 原地变化的记录（Scout Tower → Arcane Tower、Hall → Stronghold）会被报告，渲染器跑主机自己的变形 drain 所用的同一个 `remodelUnit`；remembered 影像被刻意排除（WC3 会继续显示你**看到过**的样子）。节奏改为 30 Hz —— sim 从来不是瓶颈（它跑 60），线路才是；如今卡住它的是 INTERNET 部署的上行（JSON 载荷 × 接收者数），那是推迟的 delta/二进制编码要解决的问题，不是一个常数的问题。单标签 harness 验证：一份载荷杀掉的农民条目走了死亡路径并留下一具连着载荷尸体记录的渲染尸体；载荷丢掉它时尸体消失；大厅的载荷变形调用了 `remodelUnit(104, "ostr")`。**线路改成二进制，节奏回到 sim 自己的 60 Hz**（18，`PROTOCOL_VERSION` 10）：一份活的 `UnitSnapshot` 是约 1.2 KB JSON，其中约 50 字节才是信息 —— 字段名，按每单位每接收者每发送重新字符串化 —— 于是只有**热通道**（`WorldSnapshot.units` + `projectiles`，每份载荷的大头）现在以定长布局的二进制记录过线（`src/game/snapshotWire.ts`，就在它编码的类型旁边，不 import 渲染器也不 import 传输）：位置量化为 i16 世界单位、朝向为一圈的 u16、hp/mana 为 HUD 显示的整数、二十个布尔塞进一个 flags 字、按存在门控的 hero/summon/illusion/guard 块让一个步兵按位而非按字节付费，每个字符串在每载荷一张表里驻留 —— 多态复合体（建造队列、指令队列、商店货架）与全静态的 `WeaponSnapshot` 经它以去重 JSON 同行。blob 在既有 JSON 信封内以 BASE64 过线（`snapw`），是刻意的：中继端到端是 JSON 分帧且必须保持"笨"，所以宁可付 +33 % 的税也不教它第二种分帧 —— 反正实测小了 7–9 倍（团战合成 371 KB → 42 KB；活的 Echo Isles 世界 129 KB → 19 KB，编码 0.35 ms），于是 60 Hz 二进制比 30 Hz JSON 还省线路。codec 自己掌管表示形式还**修掉**了一处长期损坏：光环 buff 的 `timeLeft` 是 `Infinity`，JSON 线路悄悄把它当 `null` 发走，而 f32 能完整承载。冷通道保持 JSON 原样，普通 `snap` 载荷仍被接受（harness 喂的就是它），重连追赶仍是**整份**快照，fx/deaths 语义未动 —— 只换了信封。**先钉往返**（`tools/tests/sim-wire-test.cjs`，在 `sim:test` 里）：decode(encode(snap)) 与一份每个字段都填了的载荷 deep-equal，在 codec 的网格上精确、离网格时按 epsilon 检查，并带真 `Infinity`、物品栏空洞与 remembered-stub 检查；loopback 覆盖经真实中继核心的路径，单标签 harness 在浏览器里验证三份二进制载荷穿过真实 demux（received 3，stale 0）、applier 完整消费（103 条记录无缺）且 `poseLerp` 在其间把一个移动中的农民滑行出均匀步子。DELTA 编码仍**刻意推迟** —— 它需要按客户端的 ack 跟踪与关键帧恢复；本项是 60 Hz 的全状态二进制。第八次 playtest 的三个客户端 bug **已修**（19）：命中弹体的**命中爆发**从未在客户端播放 —— applier 的移除 drain 跑在 `drainWorldSpawns` 里，而帧在 `updateProjectiles` **之后**才跑它，后者的"记录已消失"清扫早已悄悄摘掉实例 —— 于是命中 drain 挪进 `updateProjectiles`、排在那次清扫之前；载荷创建的**召唤物**凭空完整现身 —— 只要记录带着主机仍在运行的 `spawning` 锁到达，快照生成 drain 现在就播放主机自己的召唤路径所启动的同一段出生动画（漩涡美术本就作为 fx 过线了）；60 Hz 节奏悄悄**复活**了"静默退役"这一族问题，针对任何渲染慢于线路的客户端 —— 60 Hz 下每次广播都到期，于是每个 fx 爆发和每次死亡恰好搭载**一份**载荷，而 `latest()` 只留最新，被跳过载荷的事件就丢了 —— 线路现在从每份被接受的载荷**累积** fx 与死亡（`MatchLink.takeFx`/`takeDeaths`，死亡按 id 去重），applier 消费累积器而不是已应用载荷的字段；"农民卡在金矿外"是矿的一工人 `busy` 门闩**卡死关闭** —— 客户端的进矿取消选中比线路慢一个载荷间隔，于是它的选中集仍可能对刚钻进去的农民下令，而落在矿中的指令要么重定 `resId`（出矿分支于是释放了**错的**矿），要么把单位从 `harvest` 上摘下、于是永远出不来 —— 在三个层次修掉：**权威**拒绝任何点名场上之外单位的指令（没有 WC3 UI 能寻址到它；只有过期的线路选中集能 —— 与伪造 unitId 同一道门）、工人记住**哪座**矿关着自己（`inMineId`，出矿只释放那一座）、`issueOrder` 在任何脚本发出的指令替换其 harvest 之前先把矿中工人弹回场上。无头钉住（funnel：出矿释放正确的矿、弹出、权威门；loopback：慢客户端累积器），并在单标签 harness 用真实模型验证：载荷喂的箭消失现在播放其 Death 动画，载荷创建的 Water Elemental 播放 Birth 动画，矿中指令被实时拒绝，且一份被取代载荷的两次爆发都到达了渲染器队列。**游戏大厅已进**（20，议题 #77）：创建本地游戏不再把你留在游戏列表上、把房间名册挤进去 —— 它把你放进 `UI\FrameDef\Glue\GameChatroom.fdf`，真实客户端把每个玩家放上的那个界面，加入游戏的每个人也落到那里。入座是它自己的模型（`src/net/lobbySetup.ts`），规则与对局相同：**主机**持有它、整份广播（`k: "lobby"`，经由 loopback 测试现在探测的 passthrough），客户端是**请求**（`k: "lobbyreq"`）而非编辑自己的副本 —— 请求不点名玩家，于是主机从中继的 `from` 戳解析请求者，一个 peer 永远无法把别人的行重新竞态掉（与 `commandLink` 同一道防伪造门）。加入者**自动入座**第一个 Open 槽，兜底是主机只是停在那儿的席位（房间里的人优先于一把关着的椅子；中继本就把房间上限卡在地图槽位数，所以那才会不够用）。行就是 Custom Game 界面的行 —— `PlayerSlot.fdf` 在地图自己的 force 标题下，抽到 `src/ui/playerSlots.ts` 是因为引擎用同一个文件拼出两个界面 —— 你自己的种族/队伍/ handicap 可改，别人的灰掉，颜色只读因为颜色**就是**槽位，空位上的 Open/Closed/Computer 归主机所有。最后这点正是 `buildStart` 不再给对战地图空位填 AI 的原因：既然有了能说"不"的界面，Open 槽就是一把空椅子。大厅**聊天**走同一条线路（`k: "lobbychat"`，用游戏内路径的 `sanitizeChat`，免得有人从输入框往日志里画东西），"%s has joined/left the game." 是 `NetworkStrings.fdf` 里游戏自带的 `NETMESSAGE_PLAYERJOINED` —— 主机按自己的入座说，客户端按两份载荷的 `rosterDiff` 说，于是两端只可能说同一句话，无需第二条消息来保持同步。Chrome 是面板模型自己的 `MultiplayerPreGameChat` 三连（从 TopRightPanel-Expansion.mdx 里 dump 出来的 —— 那张表里唯一一个说明了自己是什么的动画名）。无头钉住（`sim:test`：自动入座、跳过关闭槽、地图自带电脑不被覆盖、有 peer 站着时 Start 拒绝、自己行规则、Open-不是-AI），并在两个窗口里实机驱动：create → 主机独自在大厅 → join → 自动入座为 Bob → 双向聊天 → 客户端改种族为暗夜精灵且主机看到 → Start → 双方进入对局，客户端玩着它选的种族；然后是反例，客户端 Cancel 在主机上把槽位放回 Open，主机 Cancel 用中继自己的 "The host left the game." 把客户端弹出去。**Harness 教训（10b-harness）：** Chrome 会冻结隐藏标签页（内存压力下几分钟内）—— 冻结的**主机**标签停掉 `tickHost`、把入站指令排队、最终丢掉中继 socket，这些全都伪装成线路 bug；dev-LAN 加入方挑第一个 JOINABLE 房间（掉线对局的房间为重连保留、读起来是满的），大厅超时按启动长度设，凡是渲染侧的东西优先用上面的**单标签**客户端 harness —— 只有线路本身是被测对象时才需要两个活窗口。大厅的**第二轮已进**（21，`PROTOCOL_VERSION` 13）：创建界面带上游戏自己的 Advanced Options 面板（`AdvancedOptionsPane.fdf`，Observers 下拉保留 —— 在开房游戏上它字面什么意思就是什么意思 —— 外加通过第二份 override manifest 加的 Computer+ 行），作为一条无 DOM 的记录（`src/net/advancedOptions.ts`）随每次 `lobby` 广播和 `start` 同行；大厅在与默认值不同时（锁队且同队、无观察者、默认迷雾）经 `AdvancedOptionsDisplay.fdf` 把它打印在地图下方。**Full Observers 长出一个 Observers 板凳**（`MAX_PLAYERS` 减地图槽位，真实客户端显示的那个数）：找不到空玩家槽的加入者落上去，玩家从队伍菜单的 "Observers" 项上到板凳、选个队伍再回来，Start 时板凳**按 peer**、在槽位之外过线 —— 每台机器把它入座在 `OBSERVER_PLAYER`、`+1`，… 于是单人观战者的规则覆盖它，主机给每个座位一个全揭开视角（`seatObservers`）并像任何座位一样给它发快照，而观战者的聊天只到达观战者，由权威裁定（`chatRecipients`/`observerLine`），不管输入行上写的是什么。颜色从行上挑、并在整个大厅保持**唯一**（空位上的颜色可换，已有入座行戴着的颜色则被拒），通过 sim 自己的 `SetPlayerColor` 应用。种族在 Start **由主机掷** —— 一个 Random 座位从前以这个词过线、由每台机器的 `Math.random` 各掷一次，于是主机和客户端可能对某玩家是什么种族意见不一。Lock Teams 让 Allies 对话框的勾失效，Full Shared Unit Control 预置 `SharedControl`；Teams Together 与 Random Hero 被携带并显示，尚未据此行动。无头钉住（`lobby-test`：板凳入座、移动与 Start 拒绝；颜色换/拒；主机掷种族；按座位 Computer+）并实机驱动：观察者 peer 以玩家自己的 60 Hz 收到快照，玩家的 "all" 到达它，而它自己的 "all" 回来是 `[Observers]` 且不达其他任何人。**Start Game 现在会倒计时**（22）：按下它不再直接开局，而是在聊天日志里启动真实客户端的五秒倒计时 —— GlobalStrings 自己的 `TIMER_COUNTDOWN`（"|Cffff0000Game starting in |R%d|Cffff0000 ..."），5 到 1、每秒一行，最后一行后一秒开局。时钟只归**主机**（`k: "lobbycount"`，每行一条消息，只认中继盖了 host 戳的 peer）：客户端打印被告知的内容而非自己跑倒计时，于是没人的数字会与结束它的 `start` 脱节。倒计时期间**入座锁定**在每台机器上 —— 每行种族、队伍、颜色、handicap 与 Open/Closed/Computer 菜单全部失效，硬闯进来的请求被拒（`applyRequest`），因为倒计时即将交给 `buildStart` 的行必须是房间里正看着的行。锁随**入座广播**同行（`LobbySetup.counting`），而不是倒计时自己的消息：客户端按它本来就在渲染的载荷灰掉，把行还回来也只是又一次广播，而不是第二种可能自己丢掉的消息。CANCEL 仍然有效，且在倒计时运行期间意味着**叫停开局**而非离开房间 —— 开局是房间的，所以任何人都可以说不，主机上直接说、别处通过请求说（`LobbyRequest.abort`，入座模型不回答它：倒计时是一个时钟，而时钟是主机的）。这比反正也会停下倒计时、还要让离开者丢掉席位的 LEAVING 更小的动作。最后两秒是**已承诺**的（`CANCEL_DEADLINE_SECONDS`）：从 "2" 起那个按钮也在每台机器上失效，因为落在那里的 Cancel 会与 `start` 竞态。一次**被中止**的倒计时 —— Cancel，或运行中大厅变得不可开始 —— 一行都不打印，并把 Start Game 交回主机手里，因为"几行字就此停下"正是真实客户端显示的全部（`NetworkStrings.fdf` 有玩家加入和玩家离开的行，没有取消开局的行）。 |

**已交付的部分**（新的在前 —— 细节看 `git log`）：

- Phase B：`rts.ts` 剖分 —— 权威侧拆出 `authority.ts`（门 + 经济 + 所有权）、`formations.ts`、
  `placement.ts` 和 `simView.ts`；`worldOverlays.ts` 与 `unitAnims.ts` 挪到渲染器。四个权威模块
  都能独立编译。`rts.ts` 5 382 → 4 227；`document`/`window`/`../ui/*` 从它里面彻底消失
- Phase C：`Command`（`src/game/commands.ts`）+ `RtsController.execute` —— 全部十一种玩家动作
  现在经同一道门，`stop`/`hold` 也加入了 `QueuedOrder`
- 选图 + Start：`LocalMultiplayerCreate.fdf` 作为自己的界面、LAN 界面上的地图摘要窗格，以及让
  两个客户端进入同一局对局的 `start` 握手
- `5a0ec84` sim id 来自 war3mapUnits.doo 的顺序，而非模型加载顺序
- `97d58be` 对局种子从大厅贯通；英雄名抽取接到带种子的流上
- `d4a658c` 固定 60 Hz 时间步，带 tick 计数器
- `be9285c` 中继、传输接缝、LAN 界面（创建 / 发现 / 加入 / 名册）
- 随 LAN 界面掉出来的 FDF 修正：`5187945`、`b80df35`

**测试：** `pnpm relay:test`（中继流程 + `start` 握手，无头）与 `pnpm sim:test`
（407 项检查，含 `sim-determinism-test.cjs` —— 同种子可复现、异种子分岔 —— 以及 Phase C 的
`sim-order-funnel-test.cjs`）。两者全绿。`pnpm jass:test` 需要先 `pnpm data:extract`；
它读取解包出来的 `Scripts/common.j`，没有就失败。

**从这里接手。** Phase D **完成**。接着是 **Phase E**（快照、传输、重连），它继承了 Phase D
刻意没做的四件事 —— 全都记在它们各自来源的条目里：`dots`/`creepCamps` 仍遍历本地客户端的
渲染记录而非 `sim.units`；`minimapIcons` 没有迷雾门，也没人核对过真实客户端；一次性的
`SetFogState` 不会重放到它触发之后才创建的视角上；以及 `forAudience` 在快照出现前没有调用方。
Phase E 的[剩余工作清单](#remaining-work-in-order-2)已经写好，就是交接物；其**第 1 项**是
[JASS 钩子表](#the-jass-hook-table)的拆分，它曾被"一份已提交的无头启动路径"卡住，现在不卡了
（Phase D 第 1 项把它落地了）。卡住第 2 和第 5 项的两个决定已经问过并答了 —— 视角在开局
**时**入座、快照先用 JSON —— 所以**本阶段没有任何一项被开发者卡住**；推理见
[Open questions](#open-questions)。

### `simWorld` 这道逃生口

`RtsController.simWorld` 是一个把整个权威 `SimWorld` 交出去的 public getter。
136 处使用，**全都在 [`src/render/mapViewer.ts`](../../src/render/mapViewer.ts)** —— 一个消费者，
不是散落各处，这是好消息。但它们并不都一样：

| 种类 | 数量 | 结论 |
|---|---|---|
| JASS `EngineHooks`（`textHooks`，约 1396–1760 行） | ~66 | 本质上属权威侧；JASS 跑在权威上。位置不对（住在渲染器里）但不是绕过。确实混杂 —— `SetUnitOwner` 挨着 `PanCameraTo` —— 所以不能整体搬走。 |
| 只读查询（`units`、`mines`、`items`） | ~25 | 原则上没问题。在 AoI 之下（Phase E）变成只读快照视图。 |
| **绕过 `execute()` 的玩家指令** | ~13 | **全部关闭。** 建造摆放、battlestations、standdown、取消建造/训练/研究全都走门。 |
| **经 `stashFor()` 直接改钱袋** | 14 | **曾是最糟的一处。14 处全没了**，且 `stashFor()` 现在返回冻结副本，回不来了。 |
| 初始化（`initStash`、`setPathStamp`） | 少数 | 没问题。 |

**Phase C 审错了文件。** 它扫了 `rts.ts` 找到 15 个动作。但玩家指令也源自
`mapViewer.ts` —— 命令卡和建造摆放都在那里 —— 而那些从来根本没走过漏斗。

**经济跑在客户端。** `stashFor()` 把 sim 里*活的、可改的*钱袋对象交出去，渲染器在 14 处往里写：
检查买得起、扣金币和木材、取消时退款，全都是在告诉 sim 任何事之前。放到线路上，每一次购买和
每一次退款都会是客户端的决定。建造摆放还把它已经扣掉的价*塞进* `buildnew` 指令，而 sim 信任
它来算放弃退款 —— 和 repair-rate bug 同一个形状，于是客户端既定了自己付多少、又定了拿回多少。

**完成：** `build` —— 摆放现在只带意图；`execute` 查价格、检查买得起、扣款、再下指令。
*何时*扣款取决于 shift 键：直接放下的一次建造在点击时付款，SHIFT 排队的等轮到它时才付
（`SimWorld.payPendingBuild`），因为五座塔的队列本就打算靠前四座建造期间的采矿来供资。
指令带一个 `paid` 标记，使放弃退款只可能退还真被收走的钱，客户端把未付且买不起的点位显示为
红色剪影而非蓝色。拒绝没有跳过，只是挪了位置：工人**站到**点位上仍买不起时，得到
"Not enough gold."，并与排在它后面所有未付款的建造一起被丢弃（`SimWorld.dropUnpaidBuilds`）。

**完成：** `train` —— 指令只带*哪座建筑、哪个单位*。成本、建造时间与**免费首个英雄**全部在权威侧
推导；`freeHeroUsed` 挪到了 `RtsController` 上（留着那个集合的客户端能每局白嫖一个英雄）。
`execute` 现在还会问旧调用点从没问过的问题 —— *这座建筑到底训不训练它？* —— 因为从前只有
命令卡在强制这一点，而命令卡不过线路。留在渲染器里的是纯反馈用的预检查，好让拒绝仍以游戏的
口吻说出*为什么*。一个过渡期的洞：`RtsController.restoreFreeHero`，cancel-train 在 (2) 之前
仍需要它。

**完成：** `research` 和 `upgradebuilding`。两个调用点**完全**没检查所有权 —— 命令卡靠构造
在做这件事，因为你只会看到自己建筑的命令卡。`research` 还推导**等级**，这是微妙的一半：
升级价格随等级上涨，于是客户端自己报等级就能用 Iron 的价买到 Steel Forged Swords。
`upgradebuilding` 从两处注册表条目计算层级**差**（Stronghold 相对 Great Hall = 315/190），
而不是信任渲染器的减法。两者都在渲染器保留纯反馈预检查，好让拒绝仍能点名资源。

**完成：** 退款 —— `cancelbuild` 与 `canceltrain`。**`stash.gold`/`stash.lumber` 现在在
`mapViewer.ts` 里再也不被写入**；剩下的每一处提及都是读（按钮变灰、"Not enough gold" 拒绝）。
`MISC_GAME` 在那里完全不再被 import —— 经济的常量只住在决定经济的地方。`restoreFreeHero` 没了，
被 `canceltrain` 吸收。`cancelbuild` 不再从客户端的选中集取 typeId：从前会取，于是取消一个
Farm 时点名 Castle 会退一座 Castle 的钱。

**完成：** `battlestations` 和 `standdown` —— 最后两个没过门的命令卡动作。一次完整的被调方枚举
扫描现在显示 **`execute()` 之外再无玩家动作**：`mapViewer.ts` 里剩下的 `simWorld.*` 使用中，
JASS 钩子块之外的一切都是读，除 `initStash` 和 `setPathStamp` 这两个初始化外。
`src/ui/` 既不碰 `simWorld` 也不碰 `stashFor`。

**完成：** `stashFor()` 返回**冻结副本**。棘轮已上 —— 渲染器再也不能花钱，尝试会大声失败而不是
悄悄改一个马上丢掉的东西。改动全程 `pnpm typecheck` 保持干净，这本身就是"剩下的每处使用都是读"
的证明。

**剩余工作，按顺序：**

1. 收窄 `simWorld` getter 本身 —— 钩子交给权威模块，读交给视图接口。
   这是最后一块，且与上面所有不同，它是**重构而非 bug**：再没有玩家动作绕过门了。它现在被记为
   [Phase B 清单](#remaining-work-in-order)的**第 7 项**，因为这与"那约 66 个 JASS 钩子究竟
   住在哪里"是同一个问题，在 `rts.ts` 剖分之前答不了。

**两件看着像拦路虎其实不是的事。**

*序列化行动组*曾被当作一个决定提出（指令带上单位集合，还是客户端发 N 条逐单位指令？）。
它由构造已经回答了：编队求解器在客户端基于 `this.selected` 运行，发出**自包含的逐单位指令**，
每条带自己已解析的目的地。`groupTargets` 只读 `sim.units` 和 `sim.grid` —— 除交给它的 id 外
不碰客户端状态 —— 所以日后若想搬到权威侧也可以，但没这个必要。真正重要的不变量是 `execute`
不读客户端状态，而它确实不读。

*单位类型元数据住在渲染 `Entry` 上*曾被当作无头权威的隐患提出。基本上不成问题：`SimUnit`
本就带 `typeId` 和 `race`，所以权威从来不需要 `Entry`。剩下的 `byId.get(id).typeId` 查找全在
`takeNoises` 里，它只给声音命名，而且放在 `Entry` 上**更好** —— 一个刚死的单位在死亡音效
播放时仍有渲染记录，却已经从 `sim.units` 里消失了。

Phase C 完成：全部十一种玩家动作都经 `RtsController.execute`，而 `Command`
（[`src/game/commands.ts`](../../src/game/commands.ts)）是将要上线路的类型。还什么都没*发送*
—— 那是 Phase E —— 但现在恰好有一个地方可发，也恰好有一个地方裁定指令是否被允许。

**"Start" 现在做什么、不做什么。** 两个客户端加载同一张地图，按一份共享 config 各自入座不同
槽位，并用同一个种子跑起来 —— 于是两个窗口打开在同样的世界上、各自看着自己的基地。此后什么都不
发：每台机器接着独立模拟，几秒内就分岔。Phase C 之后给了每个玩家动作唯一的出口
（`execute()`），但还没有东西把它送到另一台机器 —— 那是 Phase E。先把 Start 落地的意义在于，
一局对局的身份（地图、槽位、种子、谁是谁）在任何指令过线之前就已经确定且可测。

**地图文件从不过线。** 房间公布其地图的**路径**，每个客户端在自己的安装里打开该路径
（[`src/net/protocol.ts`](../../src/net/protocol.ts) 的 `RoomInfo.mapPath`）。这是法律边界
（AGENTS.md —— 我们交付与托管零暴雪内容），也是唯一付得起的选项：一张地图有数 MB，
而中继本就该塞进免费档。安装里缺这张图的玩家会在 LAN 界面上被告知，且无法加入。

**刻意推迟**，并附上理由，免得有人重新推导一遍：

- **超越函数的确定性。** [`src/sim/`](../../src/sim/) 里约 146 处
  `Math.hypot`/`atan2`/`sin`/`cos` 调用在不同 JS 引擎间并非逐位一致。这里无关紧要 ——
  只有一台机器在模拟。只有哪天想要跨机器回放校验时它才会重新浮出水面。
- **主机输入延迟与 NAT 策略。** 见 Open questions。

## 引擎里必须改什么

按顺序排好。Phase B 是帐篷的支柱；下游一切都依赖它。

### Phase A —— 时间步与身份卫生 —— **完成**

与拓扑无关地需要，顺带也买到了回放。落地的东西，以及发现的坑：

1. **固定时间步。** [`src/render/mapViewer.ts`](../../src/render/mapViewer.ts) 现在累积并整步
   消费整步（那时 1/60 s、现在 1/20 s），用 `simTick` 计数 —— 指令所附带的数字就是它。这取代了旧的
   `Math.min(dt, 50)` 钳制（议题 #24）。`MAX_STEPS_PER_FRAME` 给追赶设上限，免得一次卡顿
   滚雪球。[`src/sim/world.ts`](../../src/sim/world.ts):28 自写下起就*声称*是固定时间步；
   直到这次它一直只是愿景。
2. **实体 id 来自地图，而非加载器。** id 过去在 viewer 加载完每个模型时分配 —— 磁盘/网络/缓存
   顺序，也就是一台机器的 I/O 时序。现在来自该单位在 `war3mapUnits.doo` 中的下标
   （`setPlacedOrder` / `reserveIdAt`，在 [`src/game/rts.ts`](../../src/game/rts.ts) 里），
   在任何模型加载前预留；动态单位接着排在那块之后。**坑：** `addUnit` 的 `reservedId` 意思是
   "sim 单位已存在，只给它一具身体"，否则返回 -1 —— 预置单位在创建时就需要自己的 id，
   走的是 `addSimUnit`。把它们路由到 `addUnit` 看着没错，却会悄悄什么都不种。
3. **种子贯通。** `MeleeConfig.seed` → `RtsController.setSeed` → `SimWorld.reseed`，在
   `beginMatch` 应用：世界已存在之后、任何单位被种下之前，那是最后的安全时刻。此前每一局
   都跑在硬编码的 `1` 上。
4. **英雄名抽取**现在用 `sim.random()`；它被写进 sim 状态并展示给每个玩家。另外两处
   `Math.random()`（动画变体）是纯渲染，保留。

### Phase B —— 剖分 `rts.ts`

[`src/game/rts.ts`](../../src/game/rts.ts) 有 5 382 行，把最终必须分处线路两侧的关切混在一起：

| 权威侧 | 客户端侧 |
|---|---|
| 视野重建、结盟 | 模型实例同步、动画 |
| 单位种下 / 生成 | 肖像、血条、悬停提示 |
| 指令校验（`ownedBy()`）、`execute()` | 选中、命令卡 |

这是整条路上最大的一次重构。底下的 sim 本就干净 —— [`src/sim/`](../../src/sim/) 不 import
DOM、不 import 渲染器、不 import VFS，且 `pnpm sim:test` 已经能独立编译 `world.ts` 并在 Node 里
驱动它。问题在桥，不在核。

**两道接缝测试**，每次搬动都套用：

- **Import 测试。** 权威那一半不得 import `mdx-m3-viewer`、`../ui/*`，也不得碰
  `document`/`window`。Phase B 开始时 `grep -c "WidgetState\|worldLayer" src/game/rts.ts` 是
  **20**。它必须下降且永不回升。
- **客户端状态测试。** 权威不得读 `this.selected`、`this.primary`、`this.armed*`、
  `this.hovered`、`this.orderMode` 或 `this.localPlayer`/`this.localTeam`。`execute()` 与
  `applyOrder()` 已经满足这一点。

#### 清单

类里的每个方法都按其函数体实际触碰哪些字段分类（客户端字段：`byId`/instances、
选中、DOM、armed/hover、`localPlayer`/`localTeam`、镜头 —— 权威字段：`this.sim`、
`this.vision`、`this.alliances`）。分出了三堆。

**纯客户端** —— instances、动画、镜头、拾取、选中、DOM 覆盖层、信息卡。
约 2 000 行。这一侧没什么可争的；文件的体量就在这里。

**纯权威** —— 碰 `this.sim` 且**完全不**碰客户端字段：`execute`、`applyOrder`、
`notePlayerOrder`、`heroTypesInProduction`、`hasFreeHero`/`freeHeroUsed`、`ownedBy`、
`castOrder`、`issueUnitOrder`、`currentOrderId`、`resolveRally`、`rallyFeedback`、
`stashFor`、`countOwned`、`foodFor`、`groupTargets`、`ringTargets`、`followOffsets`、
`buildCreepCamps`、`markerFor`、`itemInfo`/`mineInfo`、`adoptPlacedFootprint`、
`teamOfPlayer`、结盟委托方法以及整个 `FogModifier` 块。约 900 行，本就无客户端状态。

**真正混杂** —— 本阶段的实质内容。对每一个，*为什么*混杂、切口*落在哪*：

| 方法 | 为什么混杂 | 切口落在哪 |
|---|---|---|
| `tick`（191 L） | 推进 sim **并且**在同一个循环里同步每个模型实例 | sim 推进 + 死亡/移除记账属权威；逐 `Entry` 的 instance/动画函数体属客户端。切口是循环体，不是循环。 |
| `trySeed` / `seedNeutral` / `seedPlayerUnit`（278 L） | 种下会**创建** sim 单位（权威），却由模型加载顺序驱动并挂 instances | 已经半切：`addSimUnit` 是权威那一半，`addUnit`/`attachInstance` 是客户端那一半。扫描本身由客户端驱动、必须反转 —— 权威从 `.doo` 种下，客户端之后挂身体。 |
| `moveAt`（167 L）/ `orderClickAt`（132 L） | 从**屏幕点击**解析目标（客户端）然后发指令 | 已经汇入 `execute`；`execute` 调用之前的一切是客户端且保留。记录在案，不搬。 |
| `controls` 对比 `ownedBy` | 同一个问题问两个不同主体 | **已切开并在代码中写明。** 无需工作。 |
| `updateVision` / `fogHides` / `applyFogTint` / `revealsForLocal` / `seesFor` / `invisHides` | 一张 `VisionMap`，而且是本地队伍的 | 不是 Phase B 的搬动 —— 这是 **Phase D**。别动。 |
| `getVision` | 权威状态整份交给渲染器 | 与 Phase D 一起收窄，和 `simWorld` 一样。 |
| `simWorld` getter | 在 `mapViewer.ts` 中 136 处使用；约 66 处是 JASS `EngineHooks`（权威，位置不对），约 25 处是读 | 与下面的第 7 项配对。 |

#### 剩余工作，按顺序

<a id="remaining-work-in-order"></a>

从最小、牵连最少者起；每一项都可独立交付。**只做保行为的改动** ——
搬动途中若真撞上 bug，在这里另立条目，而不是在同一次提交里顺手修。

1. ~~**编队求解器 → `src/game/formations.ts`。**~~ **完成。** `groupTargets`、
   `ringTargets`、`followOffsets`（210 L）现在接一个 `FormationWorld` —— 一个刻意收窄的
   两成员接口（`units`、`grid`），于是该文件不依赖 bridge 就能编译，且结构上原样接受
   `SimWorld`。`rts.ts` 5 382 → 5 170 行。
2. ~~**血条 + 悬停 tooltip DOM → `src/render/worldOverlays.ts`。**~~ **完成。**
   `WorldOverlays` 持有池化的血条元素、悬停板和投影；`rts.ts` 保留两处*查询*
   （哪些单位有血条、板上写什么），把答案以 `BarSpec[]` / `HoverTip` 交过去。
   **`rts.ts` 现在完全不含 `document`、不含 `window`、不含任何 `../ui/*` import** ——
   正是 import 测试的全部意义。接缝计数 20 → 17。切口比本条目预测的往后挪了一格：
   `computeHoverTip` 留在 controller 而非搬走，因为它读 `hovered`、`localPlayer`、
   `alliances`、注册表和迷雾判断 —— 把这一切跨边界传过去，会比与它混在一起的 DOM
   造成更糟的耦合。数据过界；状态不过。
3. ~~**动画解析 → `src/render/unitAnims.ts`。**~~ **完成。** `AnimSet`、
   `applyAnimProps`、`animPropsFor`、`buildAnimSet`、`findBirthFields`、
   `pickSequence`、`attackAnimRate`、`walkAnim`、`seqDuration`、`setAnimRate`（302 L）。
   九个函数体**逐字节**搬过去（与 `git show HEAD:src/game/rts.ts` diff 核对过）；
   只有接收者变了 —— `Entry` → 七成员的 `AnimEntry`，`Instance` → 单成员的
   `SeqSource`。动画**常量**留在原处：`DEATH_CLIP_FALLBACK` 及同类在调用点作为参数传入，
   所以它们属于调用方。rts.ts 5 024 → 4 722。
4. ~~**地图摆放元数据 → `src/game/placement.ts`。**~~ **完成。** `PlacedIndex` 持有六个
   `.doo` 注册表（neutral-passive 点位、摆放顺序 + 预留 id、野怪数据、玩家种子、
   footprints）及其 48u 查找，外加 `PlacedRef`。十一个函数体中十个逐字节搬过去；
   `adoptPlacedFootprint` 拆成 `claimFootprintAt`（查找 + 认领，权威数据）与
   `sim.setPathStamp` 调用，后者留给 controller。渲染器的 public setter 未变 ——
   `rts.ts` 把它们保留成一行委托 —— 于是 `mapViewer.ts` 完全没动。rts.ts 4 722 → 4 624。
   **`buildCreepCamps` 并没有搬，早先的条目把它列进来是错的。** 它读 `this.entries`
   —— **渲染**记录，取 `e.level` 和 `e.simId` —— 把已种下的野怪分组给小地图。
   那是渲染状态之上的"种下之后"的视图，不是 `.doo` 元数据，所以它属客户端、就该待在原处。
   它对 `e.level` 的依赖值得在第 6 项下重看（`SimUnit` 也带 level），但不是作为一次搬动。
5. ~~**迷雾修改器 + 结盟 → 一个 `PlayerRelations` 模块。**~~ **撤销 —— 这不是一次真正的
   搬动，凭空造那个模块只会更糟。** 三个发现，每一个都对照代码核过而非想当然：

   - **结盟本就在接缝另一侧。** `AllianceTable`
     （[`src/sim/alliances.ts`](../../src/sim/alliances.ts)）**零 import**，持有整张
     逐对矩阵。`RtsController` 上的 `seedAlliances` / `setPlayerAlliance` /
     `getPlayerAlliance` / `playersAreCoAllied` 是单行透传，只作为 JASS
     `EngineHooks` 表面而存在。包一层 `PlayerRelations` 会把链条变成
     `mapViewer hook → rts delegator → PlayerRelations delegator → AllianceTable` ——
     在一个本就干净的模块之上再加第三层间接。无可搬之物。
   - **迷雾修改器块的切口是 Phase D 的线，不是 Phase B 的。** 存储
     （`fogModifiers` map、id 计数器、start/stop/destroy）看着像权威形状，但它唯一的
     消费者是 `updateVision`，后者把每个修改器都按 `seesFor(m.player)` —— 即按
     `localPlayer`/`localTeam` —— 门控，并盖进 `this.vision`，那张唯一的本地队伍
     `VisionMap`。在有多张视野图可应用之前，存储无法与应用分开，而决定那个形状
     **正是 Phase D**。现在拆它等于在 Phase B 的提交里设计 Phase D。
   - **`cripplePlayer` 由构造决定属客户端**，它自己的注释已经说明：它写
     `this.exposed`，只被 `fogHides`、`fogBlocksClick` 和 `applyFogTint` 读到 ——
     全是单视角。它会在 Phase D/E 与 `GetLocalPlayer` 一起变成按接收者。

   **交给 Phase D**，那里才是它们真正所属之处：`FogModifier` map 与 `setFogState`
   需要每个视野组一个持有者，而 `seesFor`/`cripplePlayer`/`exposed` 需要按快照接收者
   解析，而不是对着 "local"。

6. ~~**权威核 → `src/game/authority.ts`。**~~ **完成（下面 6a 与 6b）。** 帐篷支柱，
   按开发者的决定拆成两次提交，因为含 `execute()` 的约 450 行不是一个可审的 diff。

   **6a —— 叶子。完成。** `Authority` 现在持有 `ownedBy`、`stashFor`、`countOwned`、
   `foodFor`、`hasFreeHero`/`takeFreeHero`/`restoreFreeHero`（+ `freeHeroUsed` 集合）、
   `heroTypesInProduction`、`notePlayerOrder`、`castOrder`、`currentOrderId`，以及
   `cheatFoodBonus` map。它 import `SimWorld`、两个注册表和 `ORDER_IDS` ——
   **无渲染器、无 DOM、无传输** —— 且**不读客户端状态**。搬过去的九个函数体中七个
   逐字节一致；`foodFor` 是刻意改的（下见），免费英雄集合改为具名访问器而非直接戳。
   rts.ts 4 624 → 4 484。

   **6b —— 门。完成。** `execute()`（252 L）与 `applyOrder()` 进了 `Authority`，
   除接收者改写外都逐字节一致，一并带去 `TAVERN_HIRE_TIME`。`Authority` 随之接了
   `TechRegistry` 和 `UpgradeRegistry`。**`applyOrder` 现在对 `Authority` 是
   `private`**，于是"除 `execute` 外没有东西能到达 `applyOrder`"成了编译器守着的规则，
   而不是 grep 巡逻的规则 —— `rts.ts` 里零次提及它。`RtsController` 为渲染器与 JASS
   调用的表面保留单行委托（`execute`、`stashFor`、`countOwned`、`foodFor`、
   `hasFreeHero`、`currentOrderId`），于是全部 37 处发出点与 `mapViewer.ts` 未动。
   rts.ts 4 484 → 4 209；authority.ts 518。

   **`resolveRally` 和 `rallyFeedback` 不属于此** —— 清单把它们列进来是错的，
   同样的方式错了第三次。`resolveRally` 接 `(cssX, cssY)` 并调
   `pickAt`/`groundPoint`/`treePickPoint`：它把一次**鼠标点击**变成集结点。
   `rallyFeedback` 调 `flashTarget`/`queueArrow`。两者都是客户端，保留。

   **`foodFor` 过去是从渲染记录计算权威的人口上限** —— 它遍历 `this.entries` 取
   `e.foodUsed`/`e.foodMade`，而 `SimUnit` 根本不带人口字段，于是在无头主机上每个
   玩家都会有无限人口。现在它读 `sim.units` + `registry.get(u.typeId)`。
   对任何玩家能拥有的东西两者一致，因为 `Entry` 的人口在种下时就是从同一行注册表
   拷来的。唯一的分岔是 `seedNeutral`，它把 0/0 盖在 def 上：无害（中立按 owner
   过滤），但一个由 JASS `SetUnitOwner` 交给玩家的单位现在贡献其真实人口而非零 ——
   这才是正确读法。
7. ~~**收窄 `simWorld` getter。**~~ **此处完成（7a）；7b 移到 Phase E。** 如本条目
   所料拆成两半。

   **7a —— 只读视图。完成。**
   [`src/game/simView.ts`](../../src/game/simView.ts) 的 `SimView` 有 21 个成员，全是读，
   `units`/`mines`/`items` 用 `ReadonlyMap`；`SimWorld` 结构上满足它。
   `RtsController.simView` 把它暴露出去，**55 处渲染器使用搬了过来** ——
   `mapViewer.ts` 里的 `simWorld` 从 **127 → 70**。`stashOf` 刻意不在视图上，
   于是 JASS 钩子里那两处活钱袋*读*现在改走冻结的 `stashFor()`。

   `readonly` 类型立刻证明了价值：它们抓出了两处按名扫描归为"读"的地点。
   `SetTimeOfDay` 与 `SuspendTimeOfDay` 会**写** `timeOfDay`/`dawnDusk`，
   所以留在 `simWorld` 上。这是本阶段第四次误分类，也是第一次由类型而非人抓到。

   **7b —— 钩子表。移到 PHASE E**（开发者的决定，在下面那份清单之后）。
   见 [JASS 钩子表](#the-jass-hook-table)。

8. ~~**翻转阶段表。**~~ **完成。**

#### Phase B 完成。它证明了什么

四个权威侧模块都通过两道接缝测试，而 —— 真正要紧的那项检查 ——
`tsc` 能把四者**独立**编译，所以它们的 import 闭包里没有任何渲染器、DOM 或传输：

| 模块 | 它持有什么 |
|---|---|
| [`authority.ts`](../../src/game/authority.ts)（519 L） | `execute()`、`applyOrder()`（private）、所有权、经济、人口、英雄规则、指令管道 |
| [`formations.ts`](../../src/game/formations.ts)（234 L） | 编队/环形/跟随目的地求解器 |
| [`placement.ts`](../../src/game/placement.ts)（154 L） | `.doo` 注册表及它们预留的 sim id |
| [`simView.ts`](../../src/game/simView.ts)（51 L） | 渲染器取数的只读窗口 |

`rts.ts` 从 **5 382 → 4 227** 行；`WidgetState|worldLayer` **20 → 17**；
`document`、`window` 与 `../ui/*` 从它里面**彻底消失**；渲染器里的 `simWorld`
**127 → 70**。`applyOrder` 对 `Authority` 为 `private`，把 Phase C 的核心不变量
从一条 grep 变成了一条编译器规则。

**一条值得留着的教训**，因为它花了四次修正：方法反复被按**名字**暗示的东西归错类，
而不是按其消费者实际读什么归类 —— `buildCreepCamps`（读渲染记录）、第 5 项的全部、
`resolveRally`/`rallyFeedback`（接 `cssX, cssY`），以及 `SetTimeOfDay`/
`SuspendTimeOfDay`（写，不是读）。只有最后一项是类型抓到的而非人。搬动**之前**先跑依赖扫描，
并且优先用 `readonly` 类型而非 grep。

### JASS 钩子表

<a id="the-jass-hook-table"></a>

`MapViewerScene.textHooks()` 在渲染器里构造一张 **149 项**的 `EngineHooks` 表
（`mapViewer.ts` 1394–1758；接口声明 152 项，其余是渲染器不提供的可选成员 —— 在
`771c642` 重新点过，旧的 "151" 数的是一个移动靶）。它混杂得彻底：`setUnitOwner`、
`getUnitX` 和 `createItem` 夹在 `pingMinimap`、`showInterface`、`selectUnit` 与
`clearSelection` 之间。解释器属权威侧、在主机上跑一次，所以无头主机需要一张钩子表 ——
而今天只有渲染器能构造它。

**这是 Phase E 的活，不是 Phase B。** 两个理由，都由清点而非假设确立：

- 把约 54 个改写世界的 native 经 `Authority` 方法路由，会在一个本就干净的 `SimWorld` 之上
  再加约 54 层透传 —— 与第 5 项否决掉的同一个形状 —— 而且**不会有帮助**，
  因为表仍是在渲染器内构造的。
- 真正有用的搬动是把表抽成自己的模块，由 `(SimWorld, Authority)` 构造，
  呈现类条目由负责绘制的一方注入。它的接口由无头启动路径长什么样决定，
  而**还没有一份已提交的无头启动路径**（见 [Boot](#boot) —— `?dev=` 是临时本地补丁，
  加载门禁需要一次人的手势）。在启动存在之前设计接口就是猜。

清点中还记下：`SetPlayerState` 写活钱袋（`sw.stashOf(p).gold = value`）。
作为 JASS native 是正当的 —— 那是权威在行动 —— 但它是渲染器里最后一处活钱袋写入，
表拆分时它想变成 `Authority` 的方法。

**记下，未修**（清点中发现；各有自己的条目，都不是 Phase B 的拦路虎）：

- *（暂无）*

### Phase C —— 合上指令漏斗

[`src/sim/world.ts`](../../src/sim/world.ts):495 定义 `QueuedOrder`，一个由纯 JSON
加数字 id、无对象引用组成的判别联合。**它意外地已经是一种线路格式**。

[`src/game/rts.ts`](../../src/game/rts.ts) 的 `order()` 是所有权咽喉 —— 它自己的注释称其为
"the single choke point that keeps enemy/neutral/creep units uncommandable." 但它**并不穷尽**。

**真正的审计**（`grep -n 'this\.sim\.\(issue[A-Z]\|useItem\|dropItem\|setShopBuyer\|toggleAutocast\|stop\)' src/game/rts.ts`，
排除 JASS 路径和 `order()` 自身内部）得到 **十一**种玩家动作，不是本文早先草稿所列
的六种 —— 那份漏了两种模式下的 `useItem`、`dropItem`、`toggleAutocast` 和 `stop`。
它们分三组，而第三组决定了线路格式的形状：

| 组 | 动作 | 形状 |
|---|---|---|
| **可排队的单位指令** | `stop`、`issueCast`、`issueGarrison`、`issueGetItem` | 新的 `QueuedOrder` 成员 |
| **物品栏动作** | `useItem`（点 + 瞬发）、`dropItem`、`issueSellItem`、`issueGiveItem` | 新的 `QueuedOrder` 成员，全部按物品栏**槽位**索引 |
| **根本不是单位指令** | `setShopBuyer`、`toggleAutocast` | **塞不进 `QueuedOrder`** |

**十一种现在全部关闭**，但要注意"关闭"不得不意味着什么。第一遍把直接调 *sim*
的地方接进 `execute()`，却把 `order()` 留成可单独到达 —— 十四个调用点走了那道门，
包括移动、攻击、攻击移动、采集、巡逻、跟随和修理。关掉 sim 调用只是一半工作：
`order()` 本身就是一道绕过，而游戏里最常见的指令都从它走。它现在是 `applyOrder`、
private，且只能从 `execute` 的 `order` 成员到达。

**别用枚举式 grep 来审计这件事。** 一个列出你已经知道的方法的模式，只能确认你已经知道的，
而且它在这里用了三次、三次都漏东西：先是 `issueUnitOrder`（归错类），然后 `order()` 本身
（根本不是 `this.sim.` 调用，却有十四个点走它），再是 `setRally` / `swapItems` /
`learnAbility`（压根不在模式里）。计数从 6 → 11 → 14。改为枚举被调方，再给回来的东西分类：

```
# rts.ts 调用的每个 sim 方法，按频次 —— 然后逐个问：它是玩家动作吗？
grep -o 'this\.sim\.[a-zA-Z]*(' src/game/rts.ts | sed 's/this\.sim\.//;s/(//' | sort | uniq -c | sort -rn

# 以及：除 execute() 外不得有任何东西到达 applyOrder
grep -n 'this\.applyOrder(' src/game/rts.ts   # 预期恰好一次命中，在 execute() 内
```

**`QueuedOrder` 不是线路格式的全部。** 本文过去说它"意外地已经是一种线路格式"，
没错但不完整：它是*单位执行且可排队的指令*的线路格式。`setShopBuyer` 是玩家对一个
它**并不拥有**的**商店**做的选择（那正是中立地精商人的全部意义），而
`toggleAutocast` 是对一项**技能**的开关，不是指令 —— 两者都不可排队，
也都不是作为指令寻址到某个单位。所以指令流必须是往上一层的联合。那就是
[`src/game/commands.ts`](../../src/game/commands.ts) 的 `Command`，而
[`src/game/rts.ts`](../../src/game/rts.ts) 的 `execute()` 是它被应用的唯一地方 ——
因而也是所有权被裁定的唯一地方。一条指令说的是*被请求了什么*，绝不说谁可以请求；
这些过线时，伪造自己并不拥有的 `unitId` 的 peer 会在那里被拒绝，而不是被信任。

在线路出现之前，上述每一种都必须能表达为一条指令，否则那些动作会悄悄变成主机专属。

**`issueUnitOrder` 不在其中** —— 本文早先草稿把它列为第八处绕过，那是错的。
它只从 JASS native 经 `EngineHooks` 到达，而解释器跑在权威上、只跑一次
（见下文 [JASS](#jass)）。因此触发器指令是权威 sim 的一个**结果**而非它的输入：
主机专属在那里是对的，按所有权给它加门会弄坏每张地图的脚本，
而回放是从种子重新推导它而不是记录它。只有跨机器回放*校验*才会推翻这一点，
而它已被推迟（见上面超越函数确定性的那条注记）。

### Phase D —— 每个视野组一张 `VisionMap`

今天恰好有**一张** `VisionMap`，而且是本地队伍的 ——
[`src/game/rts.ts`](../../src/game/rts.ts) 里的 `private vision!: VisionMap`，
在构造函数里构造一次，每次读取都在 `this.localTeam` 上短路。AoI 过滤（Phase E）
需要每玩家一张。`VisionMap`（[`src/sim/vision.ts`](../../src/sim/vision.ts)）接
`(originX, originY, width, height)` 且能干净地实例化 N 次，所以
**这是实例化与接线，不是重新设计**。重建本就已节流到 10 Hz。

*（本节刻意不写行号。原先这里的那些是在 Phase B 从 `rts.ts` 搬走约 1 150 行之前写的，
等有人读到时全都错了。改为 grep 名字 —— 它们都很有辨识度。）*

#### 清单 —— 真正读取本地视角的是什么

`grep -n "localTeam\|localPlayer" src/game/rts.ts` 返回约 60 处。它们**不是**同一类东西。
按每个点的消费者实际读什么分类：

**留在客户端 —— "这台机器在渲染哪个视角？"**（约 45 处，无需改动）

- `localPlayer`/`localTeam` 字段本身、`setLocalPlayer`、`setLocalTeam`。
- 每一次 `this.execute(this.localPlayer, …)` 调用（约 35 处）。Phase C 已经让
  `execute` 接行动玩家；实参是本地那个恰好正确 —— 这就是"这个键盘前的人发了一条指令"。
- 本地 UI 背后的所有权判断：框选、子组/英雄热键、指令语音（建筑不说话）、
  闲置农民轮切、命令卡所有者检查、光标类别、`ownedBy(this.localPlayer, …)`、
  作弊码（`addFoodBonus`、`stashOf`）。

**需要一个视角参数 —— "这个玩家能看见那个吗？"**（真正的活）

`seesFor`、`revealsForLocal`、`fogHides`、`fogBlocksClick`、`fogBlocksMine`、
`fogBlocksItem`、`itemVisible`、`pruneFogged`、`invisHides`、`applyFogTint`、
选择载荷里的召唤/illusion 破绽、`updateVision` 内攻击揭示的队伍过滤、
`setFogState`、迷雾修改器盖印循环、`exposed` 集合、`dots()`、`creepCamps()`、
`minimapIcons()`。

**自成一类 —— `sim.visibleToTeam`。** 在构造函数里装成
`team !== this.localTeam || this.vision.stateAt(x, y) === FogState.Visible`。
这**不是**视角：它是 sim 的权威自动索敌门（议题 #17），而今天每个非本地队伍都作为
"什么都看得见"通过，因为它们没有网格。N 张图存在后它必须查真正的那张 ——
到那时它就不再是视角代码而变成权威状态。它是本阶段唯一**刻意改变行为**的一项
（敌方野怪目前会隔着迷雾仇恨，之后会停），所以放在最后并单独验证。

#### 剩余工作，按顺序

<a id="remaining-work-in-order-1"></a>

1. ~~**无头启动路径。**~~ **完成。**
   [`tools/vite-plugin-dev-install.ts`](../../tools/vite-plugin-dev-install.ts) 把开发者自己的
   安装提供在 `/wc3/manifest.json` 与 `/wc3/file?path=…`；
   [`src/dev/devBoot.ts`](../../src/dev/devBoot.ts) 取它并直接启动进一局对局。
   `?dev&map=EchoIsles&player=1&seed=4242&fog=unexplored`。同一张地图和种子、
   不同 `player` 值的两个浏览器上下文，就是同一个世界里的两个客户端，
   本阶段余下部分正是这样验证的。

   **`?maps=N` —— 后来才加，而理由是关于 harness 的一条教训。** 启动只有在你已经
   **点名**某张地图时才能挂载它，所以裸 `?dev` 一张都不挂。就速度而言那是对的
   （安装里有几百张，取完要几分钟），却让一个界面永久不可见：**选地图的那个界面**。
   Create Game 起来时列表空空、按钮灰着，而没办法把它与"功能坏了"区分开 ——
   它正是这样被发现的，在检查到底能不能创建一局 LAN 游戏时。能：
   `?dev&maps=8` 会给列表填上（Bandit Ridge、Echo Isles、Emerald Gardens，…）
   并带上玩家数，Create Game 一切正常。上限 20，默认 0，于是每条已提交的 harness URL
   仍和从前一样快。**一个到不了某界面的 harness，会把那个界面报成坏的，
   而这份报告与真相无从区分。**

   **门控 —— 两道独立的结构门，都不是运行时开关。** 插件带 `apply: "serve"`，
   于是 Vite 在 `pnpm build` 时从不加载它；`main.ts` 按 `import.meta.env.DEV` 分支，
   那是个 Vite 会折叠成 `false` 的编译期常量，把动态 `import("./dev/devBoot")`
   一并带走。该路由不是在生产里被禁用，而是根本**不在**生产里。证据如下，
   谁动这块都值得重跑一遍：`pnpm build` 后在 `dist/` 里 grep
   `wc3/manifest`、`devBoot`、`OPENWAR3_INSTALL` —— 零命中，而 `main.ts` 里
   *另一个*动态 import（`menuDebug`）仍产出自己的 chunk，说明动态 import 确实能活过构建，
   这一处缺席是折叠生效而非运气。
2. ~~**抽出一个 `Viewpoint`。**~~ **完成。**
   [`src/game/viewpoint.ts`](../../src/game/viewpoint.ts) 持有一张 `VisionMap`、
   `exposed` 集合，以及每个只能回答"……对谁？"的问题：`seesFor`、`teamOfPlayer`、
   `revealsFor`、`fogHides`、`fogBlocksClick`、`fogBlocksAt`、`showsFromMemory`、
   `invisHides`，以及 10 Hz 的 `rebuild`。`rts.ts` 持单个 `private local: Viewpoint`
   并委托；`localPlayer`/`localTeam` 留作客户端自己的身份，由
`setLocalPlayer`/`setLocalTeam` 推进视角。行为零变化，仍恰好一张网格。
`viewpoint.ts` 可独立编译（无渲染器、DOM 或传输）—— 值得保持这一点，
正是它让权威能持有 N 个。

   有两样东西**没有**搬，理由才是有意思的部分：

   - **迷雾修改器注册表留在 controller 上。** 修改器 id 是与 JASS 共用的一整个全局句柄空间，
     N 个视角各用自己的计数器发 id 会撞车。`rebuild(modifiers)` 拿到正在运行的那些，
     挑出属于自己的。把每个修改器路由到它*为谁*创建的那个视角，仍是第 4 项。
   - **`pruneFogged` 留在 controller 上。** 它把单位从**选中集**里丢掉，那是客户端状态、
     不是视野。controller 在 `rebuild` 之后调它。

   `FogArea`/`FogModifier` 搬到了 [`src/game/fog.ts`](../../src/game/fog.ts) ——
   `rts.ts` import `viewpoint.ts`，所以把它们留在 `rts.ts` 里会成环。`rts.ts` 再导出两者，
   于是没有 import 方要改。


3. ~~**一个 `VisionSet` 注册表。**~~ **完成。** `VisionSet`（在
   [`viewpoint.ts`](../../src/game/viewpoint.ts) 里）经 `viewpointFor(player)`
   按需为每个玩家铸一个 `Viewpoint`；`rts.ts` 持有该集合，外加一个由
   `setLocalPlayer` 重新指向的缓存 `local`。每个视角带自己的 10 Hz 时钟
   （`Viewpoint.tick`），于是 N 个会自然错开、而不是全挤在一帧重建，
   而 `VisionSet.tick` 返回那些确实重建过的 —— controller 只在**本地**那个重建时
   才重新裁剪自己的选中集，因为选中集是这台机器的、不是这局对局的。

   **为什么是注册表而不是一个 `Map`。** 一个视角不是一张空白网格：它必须被补上世界
   已经告诉其他视角的东西。启动顺序把这点讲具体了 —— `initVisionBlockers` 在地形加载时
   就跑，比 `setLocalPlayer` 说明谁在玩早了足足半秒。在那之后铸出、光秃秃发出去的视角
   没有高度场也没有树木阻挡，会直接看穿地图上每一道悬崖和每一排树。所以集合记录
   世界初始化（高度场、起始迷雾）并重放到它创建的任何东西上。树木阻挡从**活的**
   树木集合种下、而不是从重放的日志，因为 `SimWorld` 会把倒下的树从 `trees` 里删掉
   —— 所以"现在立着的树"对现在创建的视角本就正确，并且免费保持正确。

   这里还定下：大厅的迷雾模式是**对局**设置、走集合（`setStartFog`，应用到全部并
   为后来者记住），而 `iseedeadpeople` 留在输入它的那个玩家的那一个视角上。
   `setStartFog` 在**两个方向**都设置 reveal-all，好让清除该模式时也把它清掉，
   而不是仅仅不再应用它。

   **代价：不变。** 运行时恰好存在一个视角 —— 还没有谁用别的槽调 `viewpointFor`
   —— 所以仍是 10 Hz 一次重建。Echo Isles 前后都保持 118–134 fps。真正的 N 次重建
   预算落在第 7 项。


4. ~~**迷雾修改器与 `exposed` 挪到它们所属的视角上。**~~ **完成**，不过形状与第 2 项
   预测的不同，值得记下来。

   **常驻修改器根本不需要路由。** 在 `rebuild` 变成 `Viewpoint` 方法的那一刻，
   它们就已经是按视角的了：每个视角都被递上整个注册表，只留下自己 `seesFor` 接受的那些。
   这也正是正确的 WC3 规则 —— 盟友的修改器出现在你的迷雾里，对手的不出现 ——
   而且它是"问每个视角"而非"问 local"自然得出的。注册表本身留在 controller 上，
   因为修改器 id 是与 JASS 共用的一整个全局句柄空间。

   真正需要动的是那两处**由构造决定属客户端**的地点：

   - `setFogState`（一次性）过去除非**本地**视角渲染该玩家的迷雾就直接返回。
     现在 `VisionSet.stampFor` 把它递给每一个确实渲染的视角。
   - `cripplePlayer` 过去除非本地玩家在 force 里就直接返回。现在每个接收者都经
     `VisionSet.setExposed` 拿到它。

   **暴露状态记在集合上，而不是推给某个视角**，这样记一个标志不会凭空变出一张网格。
   它是常驻状态 —— 一直持续到 cripple 计时器清掉 —— 所以后来创建的视角会继承它，
   和继承高度场、大厅迷雾模式一个道理。直接推给 `viewpointFor(recipient)` 会让
   每一局对战在 `MeleeExposePlayer` 第一次触发时就造出十二张 `VisionMap`，
   把第 7 项的代价提前且无意地付掉。

   **已知限制，刻意的：** 一次性的 `SetFogState` 作用于它触发时已存在的视角，
   不会重放到后来创建的那些上。重放意味着要永远记住这局对局发过的每一次一次性调用。
   它只在 Phase E 于对局中途懒创建玩家视角时才咬人；开局时创建它们会把这条注记
   整个消掉，而且大概本来就是 Phase E 该做的。


5. ~~**小地图与按玩家 HUD 接一个视角。**~~ **完成。** `dots(vp)` 与 `creepCamps(vp)`
   现在各接一个，默认本地视角，于是没有调用方要改。

   **不得不解开的那团东西**是两者都读 `Entry.hidden` —— **渲染**记录的标志。
   那个标志是两类不同原因之和：在金矿里、在兽穴里、被科多吞下或已移除的单位对
   **所有人**都不在屏幕上，而迷雾与隐身取决于谁在看。按本地视角算一次，
   这个和对绘制它的客户端恰好正确，拿来问别人则毫无用处。所以
   `RtsController.hiddenFor(vp, u)` 把它拆开：先是与视角无关的原因，
   再是 `vp.fogHides(u) || vp.invisHides(u)`。旧的 `fogHides`/`invisHides`
   委托包装随之消失。

   **HUD 那一半不需要动，而这就是发现。** `leaderboardFor(player)`、
   `DialogObj.visibleFor: Set<number>` 和 `displayText(player, …)` 钩子在数据模型里
   本就是按玩家的；`mapViewer` 从中挑出 `this.localPlayer`，因为渲染器为本地玩家渲染。
   那是客户端问题，且被正确回答 —— 与那约 35 处 `execute(this.localPlayer, …)`
   调用同一类。那里没有任何东西是由构造决定属客户端的。（被 `GetLocalPlayer`
   守护的块在 board 上写什么是例外，后来才发现：[地图的屏幕](#the-maps-screen)。）

   **仍然耦合，且归 Phase E 管：** `dots` 和 `creepCamps` 遍历 `this.entries`，
   本地客户端的渲染记录。一个视角参数让它们能对任何人回答*迷雾问题*，
   却不能让它们枚举本地客户端从未加载过模型的单位。权威要为远程玩家作答，
   必须改为遍历 `sim.units`。现在改迭代来源会改变本地玩家看到的东西
   （没有渲染记录的单位会开始显示成点），所以刻意不属本项。

   ~~**未决，且需要真实客户端：** `minimapIcons()` 完全没有迷雾门 —— 金矿与中立建筑
   图标在漆黑的未探索地面上照样画。~~ **由
   [议题 #71](https://github.com/elevchyt/openwar3/issues/71) 回答：门是 EXPLORED，
   且 `minimapIcons` 现在接一个 `Viewpoint`。** Phase E 第 4 项收尾时说的"没有门"，
   是在开发默认 `?dev&fog=explored` 下测的，那里每道迷雾门都看不见；
   定下的规则以及仍未关闭的那一半见该项。


6. ~~**`GetLocalPlayer` 按接收者解析。**~~ **完成 —— 是接缝，不是消费者。**
   `Runtime.audience` 是解释器当前正在**为谁**求值；`null` 表示这台机器自己的座位。
   `GetLocalPlayer` 读 `localViewer`（`audience ?? localPlayer`），而
   `forAudience(player, fn)` 用 `finally` 限定它，于是求值中途抛异常的触发器
   不会让运行时在本局余下时间里一直以别人身份作答。由
   [`tools/tests/jass-audience-test.cjs`](../../tools/tests/jass-audience-test.cjs) 钉住
   （9 项检查，让真实 JASS 跑过解释器），接进 `pnpm jass:test` 时放在 corpus
   测试**之前**，好在那套套件既有失败的情况下仍能执行。

   **今天它什么都没改变，值得说清为什么。** 每个客户端自己启动地图、自己跑
   `config()`/`main()`，所以每台机器的运行时确实有自己的本地玩家，
   `GetLocalPlayer` 本就按客户端正确。只有 Phase E 让一台主机替所有人跑脚本时，
   这个 native 才会变错。所以本项落地的是解析点；接收者由 Phase E 提供。

   **让"按观看者求值"这件事根本安全的发现**，来自 MPQ 里真实的
   `Scripts\Blizzard.j`：全部 72 处 `GetLocalPlayer` 都守护着一个带暴雪自己注释
   *"Use only local code (no net traffic) within this block to avoid desyncs"*
   的块 —— 镜头、文本、音效、计时器对话框、过场。**按契约，
   一个 `GetLocalPlayer` 门只做呈现。** 这正是我们的 native 对
   `…ForPlayer` 一族所做之事的依据：在包装处拦截、取玩家参数、路由到按玩家的钩子，
   且从不求值那个门。剩余的暴露面是地图脚本直接调 `GetLocalPlayer`，
   那才是 `forAudience` 的用处。

   **顺手修掉的 bug：** `ClearTextMessages` 被硬编码到槽 0，注记写着
   "single-player: slot 0"。人不在槽 0 的那一刻就错了 —— 它清掉了一个旁观者的
   消息日志，却把真正的那位留着。现在用 `localViewer`。
   `DisplayTimedTextFromPlayer` 也改到 `localViewer`；它是广播，
   所以 Phase E 下会按接收者各投递一次，而不是只投给主机一次。


7. ~~**`sim.visibleToTeam` 为每个队伍查真正的网格。**~~ **完成。**
   `VisionSet.viewpointForTeam(team)` 回答它。它优先取该队伍上已有的**玩家**视角，
   这是省，但更多是安全：本地队伍继续由从前那张网格作答，
   所以这不可能改变本地玩家单位的索敌。没有玩家槽的队伍 —— 野怪 ——
   得到自己那张，以 `player: -1` 构造。

   **行为变化比这份清单预测的小，值得记下来。** 注记原来说敌方野怪会隔着迷雾
   仇恨、之后会停。它们本来就不会：议题 #45 已把索敌门控在单位自身的视野半径与
   视线之上，而对野怪来说队伍网格本质上正是那些眼睛的并集 —— 所以新门对野怪
   几乎是个 no-op。它真正买到的，是一个尚不存在的情形：当主机模拟**玩家 2**
   的军队时，那支军队现在受玩家 2 的迷雾门控，而不是完全不受门控。
   那是反全图属性，不是野怪 AI 修复。

   **代价，实测而非猜测。** 在 Echo Isles 规模（192×192 视野格、约 104 单位、
   装上悬崖好让视线射线真干活）下一轮重建的代价是
   **一个视角 0.79 ms、两个 1.49、三个 2.28、四个 3.01** —— 与 N 线性相关，
   符合预期，因为每张网格遍历所有单位、却只为自己队伍做射线。按 10 Hz 节奏，
   三个视角每第六帧花约 2.3 ms。运行中的游戏里 Echo Isles 保持
   124–132 fps / 7.6–8.1 ms，改动前是 116–144 / 7.7–8.6：
   这个规模上测不出差别。一张四队的 12 人地图每轮约 3 ms，仍宽裕地装在一帧里。


**Illusion 的破绽本就按视角门控** —— 蓝色洗色、召唤计时器与肖像今天都以
`seesFor(u.owner)` 为准，那是正确规则（见
[`illusions.md`](illusions.md)：敌人绝不能看出来）。第 2 项原样带着它们走；
不要重新推导。

#### 已定 —— 视野的单位是玩家

`VisionMap` 今天是按**队伍**的，而队伍不是玩家（`teamOfPlayer` 兜底为槽号）。
脚本用共享视野调 `SetPlayerAlliance` 的那一刻，几个候选就分道扬镳了，
而这正是该功能所服务的：

- **按玩家** —— N 张图，共享在揭示时折进去（`revealsFor` 已经把队伍成员关系与
  `alliances.sharesVisionWith` 做 OR）。运行时结盟变化无需重新分区即可存活。
- **按队伍** —— 现状；最便宜；一旦跨队共享视野就错。
- **按共享组** —— 重建最少，但结盟一变就得重算组，而半共享结盟
  （A 看得见 B、B 看不见 A）没有组可言。

**已决定：按玩家。** `seesFor` 与 `revealsFor` 本就把三个概念 OR 在一起 ——
队伍成员关系*与* `alliances.sharesVisionWith` —— 所以揭示时把共享折进去
不费新增代价，而按玩家是三者中唯一对运行时 `SetPlayerAlliance` 封闭的。
代价是 10 Hz 下 N 次重建而非一次；在第 7 项测它并记下数字。

### Phase E —— 传输、大厅、重连

- **`Authority`**，与传输无关：指令进、AoI 过滤后的快照出。其签名里没有 socket 类型 ——
  正是这一点让 LAN、relay 与 dedicated 成为同一份代码。
- **传输适配器**：直连（LAN）、中继（云）、进程内（测试/回放）。
- **中继服务**：房间、大厅目录、重连 token。按 §7 用 Socket.IO。这是唯一被部署的部分，
  且必须保持免费档形状 —— 无 sim、无暴雪数据、除一张房间表外无持久对局状态。
- **重连**：rejoin token → 权威以完整快照应答 → 增量继续。这正是选该拓扑的理由；
  从第一天起就用测试把它跑着。
- **大厅**：[`src/ui/lobby.ts`](../../src/ui/lobby.ts) 的 `MeleeConfig`/`SlotConfig`
  已经是纯数据契约，而 `applyLobby(slots, localPlayer)`
  （[`src/jass/index.ts`](../../src/jass/index.ts):91）已经是"地图允许什么"（`config()`）
  与"究竟谁在玩"之间的接缝。

#### 清单 —— 代码里实际有什么

在 `771c642` 按被调方而非按名枚举，因为正是这条纪律让 Phase D 七项中的三项缩了水。
四个发现，其中三个比上面的散文预测得更小。

**`simWorld` 逃生口现在几乎恰好就是钩子表。** `mapViewer.ts` 里还剩 70 处使用
（从 136 降下来）。按成员拆开：

| 是什么 | 数量 | 去哪 |
|---|---|---|
| JASS 改写世界的 native（`setUnitOwner`、`createItem`、`addHeroXp`、`setPathing`，…） | 66 | 第 1 项 —— 随表一起离开渲染器 |
| `timeOfDay` / `dawnDusk` **写入**（`SetTimeOfDay`、`SuspendTimeOfDay`） | 2 | 也是钩子；它们是 Phase B 7a 里 `simView` 拒绝的那两个 |
| `initStash` ×2、`setPathStamp` | 3 | 初始化，开局时调一次；待在原处没问题 |

**第 1 项此后已把它从 70 → 35**（并把 `simView` 从 55 → 34），方法是把只需要
`SimWorld` 的 57 个 native 搬进 `jassHooks.ts`。剩下的列在 1b 下。

所以"收窄 getter"不再是一次带长尾巴的重构 —— **它是一次搬动，即第 1 项**，
逃生口上其余一切都已关闭。那 55 处读使用在 Phase B 已去了 `simView`。

**钩子表是构造 149、声明 152** —— 不是 151。
`MapViewerScene.textHooks()` 横跨 `mapViewer.ts` 1394–1758 并填充 149 个成员；
`EngineHooks`（[`runtime.ts`](../../src/jass/runtime.ts):443）声明 152。
差额是渲染器不提供的可选成员。用真实的数字；旧的 151 只是对一个移动靶数了一次。

**游戏流量管道已经存在，且恰好只有一个用户。** `LobbyClient.send(to, data)`
（[`lobby.ts`](../../src/net/lobby.ts):93）包成 `{ t: "relay" }`，中继转发
`relay`/`deliver` 时不查看载荷（[`protocol.ts`](../../src/net/protocol.ts)）。
`StartMatch` 是唯一的 `GameMessage` 成员。所以指令与快照是
**既有信封上的新成员**，不是新管道 —— 而 `server/relay.mjs`（169 行）
无需改动就能承载它们。

**`start` 之后什么都不发。** 两个客户端从一份 config 和一个种子构造同一个世界，
然后各自独立模拟、几秒内分岔。目前还没有任何快照代码；本阶段是从零写出它，
而不是改造某个已有的东西。

**渲染器在 `RtsController` 上的读表面本就很窄**，这对第 5 项是好消息：
`simView`（13 处）、`selectedInfo`（9）、`orderMode`（11，纯客户端）、`foodFor`（3）、
`stashFor`（2）、`itemVisible`（2）、`getVision`（2）。让一个客户端渲染别人的世界，
主要是把 `simView` 变成按接收者 —— 而
[`simView.ts`](../../src/game/simView.ts) 自己的文件头已经自荐于此。

#### 剩余工作，按顺序

<a id="remaining-work-in-order-2"></a>

每项都可独立交付。**除条目另有说明外只做保行为的改动** —— 第 3、4 项另有说明且已标注。
两项被一个开发者决定卡住，并已写明。

1. ~~**JASS 钩子表 → 自己的模块。**~~ **完成一半，且这一半是干净的那半。**
   [`src/game/jassHooks.ts`](../../src/game/jassHooks.ts) 的 `simHooks(sim)` 持有只需要
   `SimWorld` 的 **57** 个 native；`textHooks()` 保留另外 **92** 个，用 spread 组合。
   57 + 92 = 149，且合并后的键集与 `HEAD` 做过 diff —— 无重叠、无丢失、无新增。
   `mapViewer.ts` 里的 `simWorld` **70 → 35**，`simView` **55 → 34**。
   `jassHooks.ts` 可独立编译，于是无头主机现在在其 import 闭包里没有 WebGL context
   就拥有了钩子表的一大半。

   **筛选规则是"函数体实际读什么"，切口比 `(SimWorld, Authority)` 预测的更小。**
   `Authority` 根本没进来：本会需要它的那些 native（`getPlayerState`、
   `issueUnitOrder`、`getUnitCurrentOrder`）还读了别的东西，
   所以诚实的边界就是单独的 `SimWorld`。`setPlayerState` **确实**搬了 ——
   它写活钱袋，是权威在行动而非客户端在花钱，而且它是渲染器里最后一处活钱袋写入。
   把它提升为具名的 `Authority` 方法仍值得做，且**现在是 1b**，不属本项。

   **剩下的 —— 1b–1f。** 留下的 92 个不全是呈现。四组，每组需要不同答案而非一次横扫
   （1b 此后把玩家资源那一对拿走，剩 91）：
   - **双写者**（`setUnitFlyHeight`、`setUnitOwner`）：既写 sim 又写模型。
     它们需要先给呈现那一半一道接缝才能拆。
   - **金矿表**（`getUnitX`/`getUnitY`/`getResourceAmount`/`createBlightedGoldMine`）：
     对脚本来说矿**就是**单位，但矿是渲染器持有的地图摆放状态。
   - **`RtsController` 路由**（`createUnit`/`removeUnit`/`killUnit`/`issueUnitOrder`/
     `getPlayerState`/结盟/迷雾修改器）：生成、指令漏斗与视角注册表。
   - **真正的呈现**（镜头、音效、天气、特效、文本、选中、注册表）：随负责绘制的一方，
     也正是被*注入*无头表的那些。

   **这里必须有测试，不是走过场。** `EngineHooks` 全部 152 个成员都是可选的，
   所以拆分时丢掉一个 native 会干净地编译、并通过每一套测试。亲手确认过：
   删掉 `addHeroXp` 后 `pnpm typecheck` 全绿，只被新的
   [`tools/tests/sim-jass-hooks-test.cjs`](../../tools/tests/sim-jass-hooks-test.cjs)
   抓到（11 项检查 —— 精确名单，加上钩子确实读写构造它们所用的世界，
   加上 `setPlayerState` 到达活钱袋）。之后恢复。

   一处刻意的行为差异、且已在代码中说明：搬过去的条目过去每次调用都重新检查
   `this.rts?`，现在在构造表时绑定一次。`runMapScript` 远在 `RtsController` 存在之后
   才跑，所以 null 分支实际上不可达。

1b. ~~**`setPlayerState` → 具名的 `Authority` 方法。**~~ **完成**，而且把它的孪生兄弟
   一起拽了过来，那是正确答案而非范围蔓延。
   `Authority.setPlayerResource(player, "gold"|"lumber", value)` 是 `execute()` 之外
   **唯一**一处活钱袋写入，且被具名，好让这个例外可见而非隐含。
   [`jassHooks.ts`](../../src/game/jassHooks.ts) 里的 `authorityHooks(authority)`
   同时持有 `setPlayerState` **和** `getPlayerState`：它们是一个关切（玩家资源对），
   把读者留在渲染器里会无缘无故把一对拆到接缝两侧。`simHooks` 57 → 56，
   `authorityHooks` 2，渲染器 92 → 91。仍是 149。

   **方法接的是资源名字，不是 JASS 的 `PLAYER_STATE` 数字。** 1=gold/2=lumber
   的编码属于解释器，让权威去学它会把 JASS 编号拖进那个必须比解释器活得更久的
   模块里。映射止于接缝。

   **更大的发现是接缝本身。** 渲染器构造表时不再去够 `simWorld` **或** `authority`：
   `RtsController.worldHooks()` 组合两个工厂，因为 controller 是唯一已经同时持有
   两者的对象。`authority` 保持 **private** —— 把它交出去等于在上一层重新打开
   `simWorld` 逃生口，`execute()` 也不再是唯一的门。
   `mapViewer.ts` 里的 `simWorld` **35 → 34**。无头主机直接调这两个工厂，
   并注入自己的呈现条目，或者一个都不注入。

   **`authorityHooks` 接的是结构类型，不是 `Authority`。** 三个成员 ——
   `stashFor`/`foodFor`/`setPlayerResource`。`Authority` 结构上满足它，编译器照样检查，
   `jassHooks.ts` 保持更窄的 import 闭包，测试也能打桩。
   与 Phase B 第 1 项的 `FormationWorld` 同一个手法。

   **回归测试再次证明了价值。** 这里看似省事的重构是让 `setPlayerResource`
   经 `stashFor` 写入 —— 而它*会抛*，因为副本是冻结的，于是 `stashFor`
   "大声失败而不是悄悄改一个马上丢掉的东西"这条承诺原来是承重的、而非装饰。
   亲手确认：`pnpm typecheck` 保持全绿，套件以 1 退出并报
   `Cannot assign to read only property 'gold'`。之后恢复。

1c. ~~**双写者。**~~ **完成，且上面那条关于拦路虎的说法是错的。** 它说这些需要
   "呈现那一半先有自己的接缝"。并不需要。一个双写 native 不必整体搬：
   它的**世界**那一半进 `simHooks`，而渲染器**在 spread 完表之后重新声明同一个键
   并回调进去**，于是模型那一半是装饰而非替换。因此 `setUnitOwner` 与
   `setUnitFlyHeight` 是唯一合法地同时出现在两侧的键，联合仍是 149。
   `simHooks` 56 → 58；`mapViewer.ts` 里的 `simWorld` **34 → 32**。

   **真正的拦路虎是 `teamOf`，找到它比这次搬动更值钱。** `SetUnitOwner` 必须随新
   所有者一起写一个 TEAM —— sim 按队伍而非按槽位裁定阵营与视野 ——
   而槽位→队伍的入座是**大厅**的。它现在被注入（`worldHooks(teamOf)`）：
   渲染器传自己的 `meleeTeams` 查找，无头主机传 `MeleeConfig.slots`。
   注入胜过查找，因为**根本没有权威侧持有者可供查这张映射** —— 见 1c-note。

   **1c-note —— ~~一个真实发现，不属本次搬动~~。在第 2 项修复**，
   入座恰如预测地让它变成承重。大厅的玩家→队伍映射恰好只存在于一处：
   `mapViewer.meleeTeams`，由 `config.slots` 构造。其他一切都*重新推导*它。
   `Viewpoint.teamOfPlayer` 扫 `world.units` 找该玩家拥有的单位、兜底为槽号 ——
   也就是说权威自己的视野代码因为够不到入座信息，正在从单位所有权反推入座。
   在第一个单位被种下之前、以及对任何什么都不拥有的玩家，这都是错的，
   而且正是一台主机为它没在渲染的玩家作答时会咬人的那类东西。
   **它是自己的一项**（见第 2 项的邻近处 —— 开局时入座视角正是它变成承重之时）。
   别把它折进一次钩子搬动里。

   **验证上的诚实：** 两个 native 的世界那一半都有单测，包括注入的 `teamOf`
   确实被应用（检查在 `teamOf(id)` 对 `teamOf(player)` 上失败、`typecheck` 干净
   —— 由注入确认过）。*装饰器*没有任何测试覆盖：风险在 spread 顺序，
   因为把 override 声明在 `...world` **之前**会悄悄丢掉模型那一半。
   那是靠读源码（`...world` 在字面量位置 22，两个 override 在 108 和 117）
   和 `typecheck` 核对的，不是靠运行时断言。Echo Isles 对战从不调这两个 native，
   所以浏览器里也没跑过。

1d. ~~**金矿表。**~~ **完成，且本条目的猜测是错的 —— 所以它才写着"先查再假设"。**
   它预测会搬到 `PlacedIndex` 上，因为"那张表是地图摆放状态"。不是。
   `mineForScript` 读 `simView.mines` —— **sim 的**矿表，活世界状态 ——
   而 `MINE_ID_BASE` 不过是个 id 空间偏移。所以五个 native 全都只需要
   `SimWorld`，直接进了 `simHooks`，无需新持有者、完全不牵涉 `placement.ts`。
   渲染器 91 → 86，`simHooks` 58 → 63，联合仍是 149。

   **`MINE_ID_BASE` 和 `mineForScript` 现在住在
   [`jassHooks.ts`](../../src/game/jassHooks.ts)** 并导出。这个 base 过去是
   `MapViewerScene` 上的 `private static`，意味着"对脚本来说金矿**就是**单位"
   这个设定由永远不可能是权威的那一方持有 —— 而五个 native 加渲染器自己的枚举
   都得在它上面达成一致。`mineForScript` 接
   `{ readonly mines: ReadonlyMap<…> }` 而非 `SimWorld`，于是渲染器交给它
   `simView`，不必为了解析一个句柄而扩大自己对世界的抓握。
   这很要紧：第一刀传了 `simWorld`，把逃生口计数从 32 **推高**到 33。
   窄类型把它放回 32。

   `nearestMineNode` 随这次搬动消失 —— `createBlightedGoldMine` 是它唯一的调用方。

   **在浏览器验证过，而这一次是真验证了。** Echo Isles 的对战开局调用
   `MeleeGetProjectedLoc(GetUnitLoc(nearestMine))`，它经搬过去的
   `getUnitX`/`getUnitY` 作用在一个矿句柄上，把起始农民聚到离矿 320 单位处。
   农民在矿边而不是在地图原点，就是这条路径端到端工作着。
   回归测试也对那个自然会犯的 bug 正确失败（返回原始矿 id 而非
   `MINE_ID_BASE + id`）：两个具名检查变红，`typecheck` 干净。

1e. ~~**视野 + 结盟组 —— 13 项。**~~ **完成，且拦路虎一查就化了。**
   13 项全在 `visionHooks(vision, alliances)`
   （[`jassHooks.ts`](../../src/game/jassHooks.ts)）里，由 `VisionSet` 与
   `AllianceTable` 构造 —— 两者本就可独立编译。渲染器 82 → **69**，
   `jassHooks` 69 → **82**：两半已经交叉，表现在渲染器之外的部分比之内的多。
   联合仍是 149，重叠仍恰好是两个双写者。

   **所说的拦路虎把两个主张混成了一句。** "修改器 id 是与 JASS 共用的一整个
   全局句柄空间，N 个视角各发自己的会撞车"是真的 —— 而且它是反对把注册表放在
   `Viewpoint` 上的论据。它丝毫没有反对把注册表放在 `VisionSet` 上，
   后者是*一个持有每个视角的对象*，即该约束所要求的恰好那一个全局计数器。
   搬到那里根本不需要重审任何决定；需要的是把那句话读两遍。

   **随之带出的一个真 bug，而第 2 项正是制造它的东西。** `FogEnable`/
   `FogMaskEnable` 是**全局** native，但 `RtsController` 只把它们应用到 `this.local`。
   只有一个视角时这看不出来，每个座位都拿到一张的那一刻就错了：为过场关掉迷雾的
   脚本会不动其他每个座位的网格，于是主机替那些座位作答时，
   仍会按一个脚本已经关掉的迷雾去过滤他们的世界。现在每个视角都拿到这个开关。
   应用到所有是应用到 local 的**超集**，所以本地玩家看到的与从前完全一样 ——
   但这是刻意的行为改变，并按一次行为改变记录在案。`isFogEnabled` 读任一视角，
   因为 setter 让它们保持一致。

   **用两个客户端验证。** 两张小地图都与上一次提交**逐字节**一致
   （各 18 088 像素中 0 个不同，最大差值 0）—— 注册表搬动与全局迷雾开关
   没有把任一玩家的迷雾挪动一格 —— 而两帧仍相差 56.6 %。整帧漂移 0.487 %，
   纯动画。

   **未在运行时验证，且是查过的而非想当然：** 真实 `Scripts\Blizzard.j` 里的
   `MeleeStartingVisibility` 把它的 `FogMaskEnable(true)` 和 `FogEnable(true)`
   调用**注释掉了**，所以对战地图从不调它们。这 13 个 native 只由无头检查覆盖。
   一张由脚本放置迷雾修改器的地图才是跑它们的办法。

1e-note. ~~**`isUnitAlly` 被刻意留下。**~~ **在 1g 完成**，它与另外六个名册类 native
   为伍而非进 `simHooks` —— 那是一个 TEAM 问题，属于给单位分类的 native，
   不属于改写世界的那些。

1f. ~~**指令漏斗 native。**~~ **五个完成四个；本条目关于 `removeUnit` 的说法是错的。**
   它把 `createUnit`/`removeUnit` 都称为"与模型种下纠缠"。`removeUnit` 从来不是 ——
   `RtsController.removeUnit` 是到 `sim.removeUnit` 的裸单行透传，
   `killUnit` 也是。只有 `createUnit` 真纠缠，因为生成必须加载模型。
   渲染器 86 → 82，`simHooks` 63 → 65，`authorityHooks` 2 → 4，联合仍是 149。

   **`issueUnitOrder` 搬到了 `Authority` 上**（除 `this.authority.castOrder` →
   `this.castOrder` 外逐字节一致），那才是它所属之处：它不是一次普通 sim 写入。
   它先问 `castOrder` 该指令字符串是否点名单位自身的某项技能，
   不是才落到移动/攻击/巡逻/驻守 —— 一个权威问题，现在挨着 `execute`。
   它保持不按所有权门控，Phase C 已经确立这是对的：
   触发器指令是权威 sim 的一个*结果*，不是它的输入。

   **搬完后四个委托全成了死代码** —— 每个恰好只有一个调用方，即钩子表 ——
   于是 `issueUnitOrder`、`killUnit`、`removeUnit` 和 `currentOrderId`
   从 `rts.ts` 里彻底消失。**`rts.ts` 4 158 → 4 122**；`authority.ts` 539 → 585。

   矿守卫随 `removeUnit` 一起过来，也是新测试所钉的：矿句柄绝不能到达
   `sim.removeUnit`。拿掉守卫后 `typecheck` 干净、两个具名检查变红 ——
   注入确认过，之后恢复。

   **剩：`createUnit`。** 它路由到 `spawnScriptUnit`（此后被
   `RtsController.createScriptUnit` 取代），后者会加载模型。它是本组最后一个成员，
   归下面的 1g。

1g. ~~**`createUnit`，以及呈现那一半的其余部分。**~~ **部分完成 —— 而"其余按性质
   都是呈现"这个说法是错的，这正是发现。** 又取出七个 native：
   `enumUnits`、`isUnitType`、`isUnitAlly`、`findPlacedUnit`、
   `playerStructureCount`、`playerUnitCount`、`playerTypedUnitCount`，
   现在叫 `rosterHooks(sim, registry, teamOf)`。每一个都读 `sim.units`、
   `sim.mines` 和单位注册表，函数体里没有任何渲染器字段。它们过去被归到
   "镜头、音效、天气、特效、文本、选中、**注册表**"之下 ——
   而注册表是一张**数据表**，不是呈现。按一个词所处的同伴来归类，
   正是 Phase B 付过四次代价的同一个错误。渲染器 69 → **62**，
   `jassHooks` 82 → **89**。

   `unitSnapshots(sim)` 是导出的而非 private，因为渲染器每 tick 仍驱动
   `pumpRegions`，且必须和 native 完全一样地枚举世界 ——
   那段循环有两份就是"存在哪些单位"有两个答案。它接窄的
   `{ units, mines }` readonly 类型，于是渲染器传 `simView`；
   第一刀传了 `simWorld`，把逃生口计数从 32 推到 33，与 1d 一模一样。
   回到 32。随这次搬动从渲染器删掉六个已死的私有辅助函数。

   **仍未关闭：`createUnit`。** 它确实纠缠，且 1c 的双写者手法**不适用**：
   渲染器需要拿回**已解析**的位置（权威会把建筑吸附到建造网格、
   把落在被占格上的地面单位挪开），而 `createUnit?(): number` 只能带回一个 id。
   正确的形状是这个代码库别处到处都在用的 drain 队列 ——
   `drainSummonRequests`、`drainDeaths`、`drainTreePulses` ——
   由权威创建单位并排一个生成项，渲染器 drain 它来挂身体。
   那是它自己的一项，即 **1h**，因为它改的是生成路径而非搬一个钩子。

1h. ~~**`createUnit` 经生成 drain 队列。**~~ **完成。149 项的表已完全拆分。**
   `RtsController.createScriptUnit` 解析摆放 —— 建筑吸附到建造网格，
   在被占格上创建的地面单位被挪到最近的可用格 —— 创建 sim 单位，
   并推一个 `ScriptSpawn` 供渲染器 drain 挂模型。渲染器 62 → **61**，
   `jassHooks`/authority 89 → **90**。联合仍是 149；重叠仍只有两个双写者。

   **为什么是 drain 队列而不是 1c 的双写者手法**（清单原本预测后者）：
   `createUnit(): number` 只能带回一个 id、别的什么都没有，
   而渲染器需要**已解析**的位置来放模型。装饰器不得不重做吸附、
   并指望它落在同一格上。队列两者都带，而代码库对召唤
   （`drainSummonRequests`）、死亡和树木脉冲本来就是这么做的。

   **要保护的是同步契约。** JASS `CreateUnit` 是同步的 ——
   下一条语句就可能给这个单位下指令或配置它 —— 所以 id 从调用本身返回，
   只有**身体**被推迟。一个只走队列、返回 0、让 drain 分配 id 的版本
   能干净地 typecheck，却会弄坏每个保留句柄的触发器；
   那正是新检查所钉的，注入确认过。

   `setFootprintReader` 注入 `pathTex` 解码，因为读它是一次 VFS 读，
   而这一半不得 import 归档。与 `teamOf` 同一个注入形状。

   **未在运行时验证。** Echo Isles 通过我们自己的起始单位代码而非脚本
   种下对战名册，所以验证启动上触发器 `CreateUnit` 路径几乎肯定没被调用。
   单位数量、资源与迷雾全都未变，说明没有回归 —— 不说明此路径可用。
   一张由触发器生成单位的地图才会跑它。

**钩子表现在拆完了，渲染器里那 61 项是这些。** 镜头与过场、音效与音乐、
天气、特效、文本与排行榜/对话框表面、选中、地形雾霭类 native、
`objectName`/`localizedString`/`itemTypeInfo`/`chooseRandomItem`
（渲染器本就持有的数据表），以及只动模型的单位修改器
（`setUnitScale`、`setUnitVertexColor`、`setUnitTimeScale`、
`setUnitAnimation`、`setUnitColor`）。每一个都是呈现，
无头主机**注入**这些而非搬走它们 —— 多数作为 no-op。
这个说法在本阶段已经错过两次（1g 和 1e 都揪出了藏在里面的世界 native），
所以值得复查而非轻信，不过剩下这份名单是按函数体而非按名字枚举出来的。

2. ~~**开局时创建玩家视角，而非懒创建。**~~ **完成 —— 而且不小，
   因为一测入座就暴露了一个真 bug。** `VisionSet.seat(seats)` +
   `RtsController.seatPlayers`，在 `beginMatch` 已知大厅槽位后调用一次。
   电脑槽也入座：主机在模拟它们，所以为了索敌门，它们和人一样需要自己的迷雾。
   Phase D 第 4 项的 `SetFogState` 重放漏洞由构造关闭 ——
   不再存在"之后"可供创建视角。

   **那个 bug，即 1c-note，现在是被修好而不只是记下。** 入座为每个视角从大厅
   设定它**自己**的队伍。但 `seesFor(other)` 问的是 `teamOfPlayer(other)`，
   而它仍在扫 `world.units` 找该玩家拥有的单位、兜底为**槽号**。
   在还没种下任何单位时，同坐一队的两个**盟友**玩家不渲染彼此的迷雾 ——
   而那正是一支队伍的全部意义。普通 1v1 完全掩盖了它，
   因为那里槽号恰好等于队伍；测试正是为此用队伍 0 上的玩家 0 和 3。
   `VisionSet` 现在持有入座信息，并把它传进它铸出的每个 `Viewpoint`，
   于是 `teamOfPlayer` **先**查大厅，把单位扫描和槽号保留为
   "没人入座过的世界"的兜底。整份入座在构造任何视角之前记录好，
   否则入座**顺序**会决定两个盟友是否认得彼此。

   不带这个就把 seat 交付，意味着一个没有任何东西查阅的 `team` 字段。
   检查写的时候预期通过，第一次跑就红了 —— 这比事后注入 bug 是更好的证明，
   也是把它留下来的原因。

   **用两个客户端验证，这是唯一能展示它的方式。** Echo Isles、种子 4242、
   `fog=unexplored`、玩家 0 和 1 分处两个浏览器上下文：两帧相差 56.7 %，
   各自透过自己的迷雾看着自己的基地。而要紧的不变量 —— 玩家 1 的
   **小地图与上一次提交逐字节一致**（18 088 像素中 0 个不同，最大差值 0），
   所以给每个槽入座没有把本地玩家的迷雾挪动一格，
   而玩家 0 的小地图显示的是完全不同的已探索区域。
   整帧漂移 0.574 % 仅为动画；迷雾本身没动。
   每个座位各自持有 10 Hz 网格时 118 与 144 fps
   （两个浏览器实例共用一块 GPU），对照 N 个视角存在之前测得的 116–144。

3. ~~**`dots()` 与 `creepCamps()` 遍历 `sim.units`，而非 `this.entries`。**~~
   **完成，且预测的本地行为变化没有出现。** 两者现在都走 `sim.units`；
   `buildCreepCamps` 读 `u.level` 而非 `Entry.level`，
   那是 Phase B 第 4 项标过"值得重看"的。两个 level 由构造一致 ——
   `addSimUnit` 和 `Entry` 字面量都拷 `def.level` —— 所以营地难度颜色未动。

   **本条目预测过"没有渲染记录的单位会开始显示成点"。在 Echo Isles 上一个都没有。**
   等客户端报告 in-game 时每个模型都已加载，于是"这台机器画过的单位"
   与"存在的单位"是同一个集合。为抓那个瞬态截了四帧 ——
   新旧各一，in-game 立即与 8 秒后 —— 四张小地图全部逐字节一致
   （18 088 像素中 0 个不同）。这次搬动在这里不可见，
   而这是诚实的结果，不是把较弱的结论包装一下。

   **它真正买到的东西从单个客户端看不出来**：一台权威为某个本机从未加载过
   模型的玩家作答时，现在至少能给出点，而不是一张空小地图。
   快照存在之前无法展示。

3b. ~~**`dots`/`creepCamps`/`hiddenFor` 离开 controller，好让它们可测。**~~
   **完成。** [`src/game/minimapView.ts`](../../src/game/minimapView.ts) 持有
   `hiddenFor`、`minimapDots`、`minimapIcons` 和 `CreepCamps`；
   `rts.ts` 保留四个单行委托，于是没有调用方要改。
   它可独立编译（第七个做到的模块），`rts.ts` 4 143 行。

   **搬动是为了可测性，而且立刻回本了。** 新的
   [`tools/tests/sim-minimap-test.cjs`](../../tools/tests/sim-minimap-test.cjs)（23 项检查）
   终于能断言第 3 项存在却说不出口的那件事：**为一个其客户端什么都没渲染的
   视角计算出的点。** 测试里根本没有渲染器，所以"我画过的单位"由构造为空
   —— 在旧的 `this.entries` 遍历下，那些列表每一份都会是空的。

3c. ~~**驻守中的友军仍应有小地图点。**~~ **已修，而且修它等的是一次实测、
   不是一场争论。** 开发者驱动真实客户端 —— 一个农民被派去远处的金矿，
   附近没有他们别的单位或建筑，好让那个点不与任何东西混淆 —— 报告：
   **它在里面时没有点。** 这就是缺失的全部；下面的推理自 3b 起一直是对的，
   但单凭它并不足以改动游戏所画的东西。

   `isOffField(u)` 现在在 `minimapDots` 里单独先测，
   而 `u.team === vp.team` 子句只留着做它读起来像是在做的那份迷雾工作。
   行为改变，刻意且实测：在矿里、在兽穴里、在它自己正在建造的建筑里、
   被科多吞下、或镜像中途 `vanished` 的单位什么都不画 ——
   **即便对它的所有者**。

   **谓词挪到了 [`world.ts`](../../src/sim/world.ts)，因为眼看要有三份副本。**
   `hiddenFor` 有它，`visibilityFor`（第 6 项）又把它写了一遍，
   `minimapDots` 眼看也需要。一个五项的析取出现在三处，
   就是给其中两处加第六项时各有一次机会漏掉。它挨着 `SimUnit`，
   且刻意既不是迷雾测试也不是所有权测试 ——
   "是否仍应告知所有者"是每个调用方各自回答不同的问题，
   而它们确实不一致：快照说要（兽穴必须能列出其驻军），小地图说不要。

   **无头验证过，且诚实地说不是视觉验证。** 检查会在确切的 bug 上失败 ——
   删掉 `isOffField` 守卫后 `pnpm typecheck` 全绿、两个具名检查变红，
   亲手做过。浏览器里这个改动只在农民真在矿里的那几秒可观察，
   而跨两个构建的 A/B 两帧都抓到农民在**外面**
   （金币相同、闲置农民数相同、因 1px 位置漂移产生 2 像素差异）。
   与其继续追那个窗口，不如以开发者对真实客户端的实测为准，
   以无头检查作回归护栏。`sim:test` 373 → **374**。

3c-old. **原条目保留，因为找到 bug 的正是它的推理。** 写 3b 的测试时发现，
   钉住而非修复。`minimapDots` 的 `|| u.team === vp.team` 看着像
   "自己的军队透过迷雾显示"，但 `Viewpoint.fogHides` **本就**对自己的队伍
   返回 false —— 所以这个子句不可能与迷雾有关。它唯一覆盖掉的是
   `hiddenFor` 里与视角**无关**的那一半：`inMine`、`insideBuild`、
   `inBurrow`、`devouredBy`、`vanished`。于是金矿里的农民和兽穴里的工人
   各在它们进入的位置画一个点。真实客户端不给驻守和采矿单位自己的点。
   既有问题 —— 该子句由第 3、3b 项逐字节带过来 ——
   所以测试里把它作为当前行为断言、以大写标注，并留给一次刻意的修复。
   按 AGENTS.md，**修之前先查运行中的客户端**；上面那份怀疑来自对 WC3 的记忆，
   不是实测。

   **仍未关闭，且被刻意跳过一次（第 5 项的迭代）而非凭直觉修掉。**
   实测需要用全局鼠标/键盘驱动真实客户端 —— 启动、对战游戏、
   派农民进矿、读小地图 —— 而当时开发者桌面正在使用中，
   这让输入注入成了别人的问题而不是一项测试。
   修复本身只有一行（`hiddenFor` 与视角**无关**的那一半必须压过
   own-team 子句）；缺的是说"这确实是个修复"的地面真相。

   等机器空闲时再做。

4. ~~**决定 `minimapIcons()` 是否该有迷雾门。**~~ ~~**关闭：不加门。**~~
   **由 [议题 #71](https://github.com/elevchyt/openwar3/issues/71) 重新打开并反向定案：
   门是 EXPLORED。** 上面那次关闭记下了一次实测 —— 两类图标"在一局全新对战里
   明显画在未探索地面上" —— 而实测是在用开发默认 `?dev&fog=explored` 启动的会话里做的，
   那里整张图从 tick 0 起就是已探索、每道迷雾门由构造不可见。正常迷雾下真实客户端
   在你去过之前不显示金矿、酒馆或泉水；去过之后图标保留，因为 `explored` 是粘性的。
   所以 `minimapIcons` 现在接一个 `Viewpoint` 并问 `hasExplored` ——
   与小地图给自己画面纱所用的同一层，正是它让一个图标不可能坐在黑格上。
   测试把"发现时出现"和"离开后保留"两半分别断言。

   **营地标记在同一个议题里走了相反方向，且理由不同。** 一个营地标记是给一个你
   *还没打过*的营地的难度评级 —— 地图公开知识，不是一次侦察行程的记忆 ——
   所以它由 `Viewpoint.knowsWholeMap` 门控（大厅的 `explored`/`revealall`，
   或 `iseedeadpeople`），完全不由迷雾门控。正常迷雾下没有营地标记，
   无论探索过没有：野怪自己的点是唯一显示的东西，而标记本就一直在替它站位。

   **一个营地是在你**看见**它被清掉时清掉，而不是它死的那一刻。**
   标记过去在最后一只野怪离开 `world.units` 的瞬间就消失 —— 那是权威的知识，
   没有任何人的眼睛 —— 于是在 start-explored 的小地图上，一个标记眨眼消失
   等于宣告对手*此刻*正站在那个营地。被交给地图，是被交给它**摆放时**的地图；
   之后上面发生的事仍藏在迷雾之后。所以只有营地自己的地面在视野内时才相信死亡
   （`CreepCamps.watching` —— 营地中心或任一成员的守卫点，经 `fogBlocksAt`
   询问，因为 `hasExplored` 正是 start-explored 白送的东西），
   而后答案按视角被**记住**（`witnessed`），因为知识和地形记忆一样是粘性的：
   你走进空营地一次，标记就再不回来。你没去之前，标记立着 ——
   陈旧而诚实，与最后见过的建筑和中性图标所依据的记忆同一个。
   记忆是按视角而非按营地的，而这正是主机按接收者的 `creepCampsFor` 所需：
   打野的那个玩家看着标记消失，其他人留着它。

   **线路没动，这是一个有范围的决定而非疏忽。** 矿记录与 neutral-passive 建筑记录
   仍随每份载荷同行（`snapshotFor`），于是新门问的是**接收者**自己的迷雾网格
   —— 与该客户端已经用来给小地图蒙纱的同一张网格，所以两者不可能意见不一。
   把未探索的矿也从载荷里涂掉意味着在发现时临时铸出它的记录；
   那是另一份活，而且目前没东西依赖它。**仍未关闭，且截图里可见：**
   `Viewpoint.fogHides` 把 neutral-passive **建筑**整个豁免出迷雾 ——
   一个佣兵营地的模型被画着、暗着、压在漆黑的未探索地面上 ——
   而它援引的理由正是 #71 废弃掉的那次实测。去掉这个豁免会让
   `visibilityFor` 的 neutral-passive 特例变得多余
   （从未见过 → `omit`，见过且被雾遮 → `remembered` 由普通建筑规则自然得出），
   这就是修复的形状；它需要双客户端 harness 落地。

   不过这并非纯粹的文档收尾：`minimapIcons` 仍在遍历 `this.entries`、读
   `Entry.typeId`，与第 3 项在它邻居里修掉的同一个缺陷。它随它们一起搬到了
   `minimapView.ts`，现在读 `sim.units` + `sim.mines`。
5. ~~**快照：一个类型，以及权威侧的 `snapshotFor(player)`。**~~ **完成。**
   [`src/game/snapshot.ts`](../../src/game/snapshot.ts) 持有 `WorldSnapshot` /
   `UnitSnapshot` / `MineSnapshot` / `GroundItemSnapshot` 和生产者
   `snapshotFor(world, viewer, recipient, time)`。它可独立编译（**第八**个做到的），
   不 import 传输和渲染器，且**还没有任何东西 import 它** ——
   所以这次提交不可能挪动一个像素，这里如实说明，而不是拿截图包装。

   **字段集是从消费者读出来的，不是从 `SimUnit` 读出来的。** 结构上约 150 个字段，
   客户端那一半读约 60 个。其余一切 —— 寻路暂存值、卡住/停滞计时器、
   `recomputeStats` 所推导的每个 `base*` 基线、`SimMine.busy`、
   `BuildingState.builderIds`/`goldCost`/`stock` —— 是 sim **如何得出**答案，
   而不是答案本身，把它们发出去等于把质疑权威的手段交给客户端。
   枚举走过了 `rts.ts` 的 entry sync + `infoFor` + 血条、
   `mapViewer.ts` 的命令卡与特效、`minimapView.ts` 和 `viewpoint.ts`。
   与 1c–1h 同一条纪律，而且又一次站住了。

   **`snapshotFor` 已经接一个接收者，理由不是迷雾。** 有两类字段完全不提网格
   也按接收者不同，所以在这里回答：
   - **illusion 掩码。** `docs/illusions.md`：对敌人，一个 illusion 报成普通单位。
     客户端**今天**靠读 `isIllusion` 再丢掉来做到这点（`applyFogTint`、`infoFor`）
     —— 行为正确、架构错误，因为在这个位过线之后才应用的过滤器，
     是被改过的客户端删得掉的过滤器。现在这个位根本不离开。
     召唤**三元组**随它一起被掩码，不只是那个标志：
     两个一模一样的剑圣中，一个头上倒计时的条和那个标志一样响亮地泄露。
     真正的水元素不受影响 —— 把所有召唤都掩码是偷懒的过度矫正，
     而且有针对它的检查。
   - **私有意图**（`buildPending`、`orderQueue`、`pendingCast`）。按**所有权**门控，
     而非 `seesFor` —— 盟友同样不该看到你打算把塔落在哪里。
     这是刻意比 illusion 那道门更窄的一道门，
     而正是这两者让签名同时接 viewer 和 recipient，而不是由一个推导另一个。

   **没有加 `Authority.snapshotFor` 委托。** 这个自由函数本就在接缝的权威侧，
   且 `Authority` 不持有 viewer 所来源的 `VisionSet`，
   所以一个转发方法会是一个此时零调用方的单调用方委托 ——
   正是 1f 四次发现是死重量的东西。第 9/10 项从 tick 循环最终落到的地方接它。

   **AoI 问题刻意不在这里。** 第 6 项落地之前，一份快照描述的是整个世界、
   不安全发给对手。没有任何东西发送它。

   **测试是 [`tools/tests/sim-snapshot-test.cjs`](../../tools/tests/sim-snapshot-test.cjs)
   （22 项检查），且它所为而生的两个 bug 都被注入过。** 把 sim 单位 spread 进载荷
   —— 看似合理的"简化"，因为渲染结果一样 —— 会让 `pnpm typecheck` 全绿，
   并把*没有 sim 内部字段能过线*和*敌方视野半径不可在客户端推导*两项变红。
   直接把 `u.isIllusion` 读过去同样能 typecheck，并让*敌人不是*变红，
   而所有者与盟友检查保持绿。两者之后都恢复。还有一项 JSON 往返检查，
   因为"先用 JSON"让载荷里混进一个 `Map`（`BuildingState.stock` 是活的那个）
   成为能活过编译器、却死在线路上的东西。`sim:test` 323 → **345**。

6. ~~**AoI 过滤，作为一个与 `fogHides` 不同的谓词。**~~ **完成 —— 而它不是一个
   谓词，这正是发现。** [`snapshot.ts`](../../src/game/snapshot.ts) 里的
   `visibilityFor(viewer, u)` 返回 **`"live" | "remembered" | "omit"`**，
   而第三个值不是修饰：`fogHides` 刻意回答"画"的正是这一种情形。
   WC3 会把敌方**建筑**最后见过的影像留在迷雾里，所以对一个你一小时前见过的
   建筑 `fogHides` 是 false —— 而它活的血量、建造计时器和生产队列
   是你确实不知道的东西。整条记录发出去恰好泄露了迷雾存在所要隐瞒的；
   把它删掉又会把真实游戏留在那儿的一栋建筑从玩家屏幕上抹掉。
   二值在两个方向上都错。

   **规则不需要新的迷雾逻辑，只需要看出既有那一对已经张成三个状态。**
   `fogHides` false + `fogBlocksClick` true **就是**"凭记忆绘制" ——
   议题 #62 为之而开的区别（你能看见地图对面的地精商人；你不能在它那儿买东西）。
   `SnapshotViewer` 从一个方法长到五个，而 `Viewpoint` 本来就满足全部五个。

   **涂销不需要按视角的历史，理由值得写明**，因为它看着像是需要。
   一条 remembered 记录一般得携带那个东西**被看见时**在哪 ——
   权威得保存并老化按接收者的记忆。它不需要，因为
   **WC3 唯一会记住的是建筑，而一栋建筑最后见过的位置就是它当前的位置**。
   记忆情形塌缩成一个字段掩码。这就是此事一次搬动而非三次装得下的全部原因。

   **四条规则各自最终是什么：**
   - **不在场上**（`inMine`/`insideBuild`/`inBurrow`/`devouredBy`/`vanished`）
     是一道 `seesFor` 门，**不是丢弃**。它看着像"对所有人都没了" ——
     `hiddenFor` 就是这么处理的 —— 但所有者仍需要它们，
     否则兽穴无法列出其驻军、采矿农民会从其所有者自己的世界里闪没。
     敌人什么也拿不到。
   - **未被察觉的隐身是锋利的那一个，而 `fogHides` 对它只字不提。**
     客户端把两者 OR 起来，对绘制是对的、对发送则远远太弱：
     一个疾风步英雄站在明处时 `fogHides === false`。
     一条写成"若 fogHides 就丢"的发送规则会通过套件里其余每项检查，
     并把那个英雄的坐标放进敌人的载荷。有恰好针对它的检查，
     也恰好在那处改动上变红。
   - **矿总是发送、而它的金子不发送**（`-1` 而非 `0` —— 空矿和未侦察的矿
     是两件不同的事实，混为一谈会让农民绕开一处满的分矿）。
     这里原先给的理由是"`minimapIcons` 刻意在未探索地面上画图标，
     所以丢记录会在小地图上开个洞"；议题 #71 把它废弃了 ——
     图标现在按接收者自己的网格由 explored 门控 —— 剩下的理由是
     客户端走到矿跟前时需要那条记录才画得出矿。
     把未探索的矿从载荷里涂掉意味着在发现时铸出记录，那是另一份活（第 4 项）。
   - **地面物品完全没有记忆。** `fogBlocksAt` 自己的注释说明了为什么：
     物品是随盯着它的眼睛一起消失的活 widget，不是影像会留存的建筑。

   **一个结构接口有个这次搬动必须补上的洞。** `SnapshotViewer` 是结构类型，
   好让 `snapshot.ts` 不必 import 迷雾实现 —— 但这意味着测试自己的桩
   *由构造*满足它，于是接口可以一路偏离 `Viewpoint` 而每套套件全绿，
   直到第 9/10 项终于接好线，那正是发现此事的最糟时刻。
   [`tools/snapshot-viewer-conformance.ts`](../../tools/snapshot-viewer-conformance.ts)
   是一项纯编译期断言：真正的 `Viewpoint` 是 `SnapshotViewer`；
   `tsc -p tools/tsconfig.sim.json` 在每次 `pnpm sim:test` 里跑它。
   给接口加一个方法确认过它会咬人 —— `TS2741: Property … is missing in type
   'Viewpoint'`。

   **该规则要防的两个 bug 都被注入过。** 把 `remembered` 并进 `live`
   —— 即"AoI 过滤就是迷雾"这个错误 —— 让 `pnpm typecheck` 全绿、
   **9** 项检查变红。拿掉隐身门让 2 项变红。两者之后恢复。
   `sim:test` 345 → **373**。

   Illusion 已在第 5 项在源头处理，这里无需再动。

6b. ~~**已被摧毁的 remembered 建筑不再出现。**~~ **完成。**
   [`src/game/ghosts.ts`](../../src/game/ghosts.ts) 的 `GhostMemory` ——
   `noteDestroyed(u, viewers)`、`forgetSeen(player, viewer)`、`ghostsFor(player)`
   —— 且 `snapshotFor` 接一个可选的 `ghosts` 列表并前置它。
   **第九个可独立编译的模块**；还没有东西 import 它，
   所以这次提交不可能挪动一个像素。

   **开发者的实测决定了两条规则，其中一条并不显然。**
   客户端把影像留到你重新侦察：无超时、无衰减，由**看见**那格来清除。
   所以遗忘就是每个 ghost 每次重建一次 `fogBlocksAt` 测试，
   而且是自校正的 —— 会刷新活建筑记录的同一双眼睛会清掉死建筑的那份。

   **ghost 只为当时**没在看**的观看者铸出**，且测试是
   `visibilityFor(...) === "remembered"` 而非 `!== "omit"`。
   如果你在兵营烧掉时正看着它，你**看见**它烧掉了，
   留一个影像立着是真实客户端不会说的谎。这个区别直接由第 6 项的三态得出
   —— 这套拆分第二次回本，此前它也是 AoI 规则所需的东西。

   **ghost 的记录逐字节就是 `rememberedUnit` 的。** 一栋死建筑不得比你
   看不见的一栋活建筑*更*有信息量，而第二次涂销会是第二条要保持一致
   的规则。这也意味着下游没有任何东西能分辨 ghost 与活记忆，
   这是对的：对玩家来说它们是同一个影像。

   **只有建筑会留下一个。** WC3 不留死步兵的影像 ——
   一个会动的单位没有值得信赖的最后见过的位置，
   那正是迷雾"隐藏敌方动向"在干它的活。

   **这是权威携带的第一份真正按接收者的历史**，而第 6 项得以避开它
   的理由值得重申：**活着的** remembered 建筑不需要历史，
   因为它最后见过的位置就是当前位置，记录可当场推导；
   一栋死建筑没有当前位置可推导，所以总得有人把它记下来。

   三次注入，每次恰好让一个具名检查变红且 `typecheck` 干净：
   给正在看的人铸 ghost（`!== "omit"`）、拿掉只限建筑的守卫、
   以及把遗忘测试反过来让"看见"保留而非清除。`sim:test` 374 → **386**。

6c. ~~**没有人调用 `noteDestroyed`。**~~ **完成，而且它不是本条目所称的
   tick 循环接线 —— sim 里有一道真正的障碍。**
   `GhostMemory.noteDestroyed(u, …)` 需要**单位**：它站在哪、是什么、是谁的。
   `SimWorld.kill` 在 `this.deaths.push(u.id)` **之前一行**就做了
   `this.units.delete(u.id)`，于是等谁去 drain 时，id 解析不到任何东西，
   任何基于 drain 的调用方都不可能提供过它。触发器引擎在再往下两行
   撞过同一堵墙，并留下了泄底的那句注记：*"the victim is gone from
   `units` next tick"*。

   **所以 sim 现在把结构整个交出来。** `SimWorld.drainDeadStructures(): SimUnit[]`
   与既有的 `drainDeaths(): number[]` 并列。只推建筑 ——
   那是规则（WC3 不留死步兵的影像）而非优化，而且因为一局里建筑只死那么几次，
   这份列表自然很小。单位按原样交出而非拷贝：它刚离开世界，
   不会再有东西改动它，而 `GhostMemory` 立刻把它约简成涂销过的
   `rememberedUnit`。

   **tick 里的顺序是承重的，并已在代码中说明。** 死建筑在迷雾重建**之前**
   交给记忆，于是每个视角按建筑倒下时它具有的视野裁定，
   而不是按它本 tick 才获得的视野 —— 否则一个斥候恰好同 tick 到达的玩家
   会拿到一个他正看着的东西的 ghost。`forgetSeen` 恰好跑在
   `VisionSet.tick` 报告为已重建的那些视角上，那正是它们视野变化的时刻。
   `VisionSet.viewerSeats()` 把每个视角与其玩家配对
   （围绕既有的私有 `seats` 字段命名）。

   **在浏览器验证过，因为这一项每 tick 都跑在活路径上** —— 与 5、6、6b 和 9
   不同。Echo Isles 种子 4242：以 144 fps、103 单位启动并运行，
   小地图在 stash/restore A/B 之间与父提交**逐字节一致**
   （18 088 像素中 0 个不同）。`sim:test` 386 → **392**；
   两次注入（拿掉只限建筑的守卫，以及一个不清空的 drain）各让自己的检查变红。

6d. ~~**本地玩家仍会把一栋被摧毁的建筑从自己屏幕上弄丢。**~~
   **在 [10c-2c-5](#remaining-work-in-order-2) 完成**，正是下面所推迟到之处、
   且理由如所述 —— `onDeath` 在让任何东西倒塌之前先问载荷许可。
   *（原条目如下。）* 这是**仅渲染器**的改动 —— `onDeath` 与尸体路径 ——
   所以没有无头测试够得到它（`sim:test` 和 loopback 都没有渲染器），
   而在浏览器里搭场景需要一个敌人夷平你侦察过又离开的建筑，
   即便有 LAN harness 也是昂贵的双客户端场景。现在做会产生一个既无测试
   又无廉价证据的渲染器改动。它属于 10c，在那里客户端的渲染源变成快照：
   届时 `onDeath` 本就在被重写为读权威世界，
   而一栋 `remembered` 建筑根本不会收到可供播放的死亡。
   先孤立地修它是白做。记忆现在是正确的，但没有任何东西**渲染**它。
   `rts.ts` 的 `onDeath` 在 sim 报告死亡的那一刻就播放倒塌并把模型收作尸体，
   不管本客户端能否看见那个位置 —— 于是一栋你侦察过又走开的建筑，
   在其所有者夷平它时会消失，而真实客户端会保留完整影像直到你重新侦察。
   修它意味着 `onDeath` 查本地视角，且对它记为 `remembered` 的建筑
   把模型冻结立着、不播 Death，等 `forgetSeen` 清掉 ghost 时再隐藏。
   那是与尸体路径纠缠的渲染器改动，是 6b 的**可见**那一半，
   而且难搭场景（需要一个敌人夷平你侦察过又离开的建筑）。

6b-old. **原条目。** WC3 把 ghost 影像保留到你重新看见那个位置；
   我们的在建筑离开 `world.units` 的瞬间就消失，因为 `visibilityFor`
   就是这么分类的。写第 6 项时发现，**既有问题而非本次引入** ——
   客户端今天因同样理由有同一个洞（`fogHides` 读活的单位），
   所以不是回归。它现在是载荷里的一个洞而非渲染循环里的洞，
   这是更好的修起点：权威得保存按视角的"已离开 `world.units` 的结构的
   最后见过记录"，并作为 `remembered` 发出，直到那格被再次看见。
   那正是第 6 项得以避开的按视角历史，所以它是自己的一项。

   **已实测 —— 开发者驱动真实客户端：它把 ghost 影像保留到你重新侦察那个
   位置。** 所以没有超时可建模、也没有衰减：记忆无限期留存，
   由**看见**那格来清除，而那正是本会刷新它的同一个触发器。
   这是可能的最便宜的规则，也把设计定了下来 ——
   权威按视角保留任何此后离开 `world.units` 的结构的最后见过记录，
   并在其格的 `fogBlocksAt` 变 false 的那一刻丢掉它。
   仍是自己的一项，因为它是权威必须携带的第一份真正按接收者的**历史**，
   而且它想要自己的测试（一栋在视野外被毁的建筑留着；同一栋被重新侦察后消失）。

7. ~~**`forAudience` 拿到它的调用方。**~~ **广播那一半完成 —— 而调用方不是
   快照构造，本条目原是这么预测的。** 一份快照是按接收者的**状态**，
   每 tick 从世界重建。一条文本消息是一次**事件**，
   在脚本点火的那一刻发生一次、被投递 N 次。等快照构造来承载它，
   意味着把消息排进世界状态再 diff 出来 ——
   对一个没有持续时间的错误形状。所以调用方是
   [`runtime.ts`](../../src/jass/runtime.ts) 的 `Runtime.broadcast(fn)`：
   它按座位扇出，并把每次投递包进 `forAudience`。

   **它修的 bug 是真的，且在单人模式下不可见。**
   `DisplayTimedTextFromPlayer` —— "Player 1 was victorious." 背后的 native ——
   只解析**一次** `localViewer` 并投递到恰好一个座位。
   每个客户端各模拟自己那局时是对的；一台主机为 N 个玩家作答的那一刻就错了，
   除主机外每个座位根本不会被告知谁赢了。`ClearTextMessages` 是同一个形状
   （而且在大厅能说明之前还被硬编码到槽 0）。两者按定义都是广播：
   `ClearTextMessages` 会清空每个玩家的日志，这正是过场以它开场的原因。

   **`viewers()` 是"谁有屏幕"，且刻意与视角入座意见不同。**
   Playing + `MAP_CONTROL.USER`。一个电脑槽拿到 `Viewpoint`
   （第 2 项 —— 它的索敌门需要迷雾）却拿不到消息，
   因为一条显示给没人的消息不是消息。把两份名单合并，
   要么给 AI 一份聊天日志、要么拿走一个人的迷雾。
   排序过的，因为一个广播在一台主机上按槽序到达、在另一台上按哈希序到达，
   就是一份不复现的回放。空的 `viewers()` 兜底为主机自己的座位，
   那是每一次无头 corpus 运行和每一次单人启动。

   **`forAudience` 包装是单独承重的，测试也单独证明它。**
   按接收者边界上的不变量是：向 `p` 投递期间，运行时对
   `GetLocalPlayer` 的回答必须**就是** `p` —— 否则钩子带着一个接收者被调用，
   而运行时私下相信另一个，正是 Phase D 第 6 项为之建 `audience`
   的那类 desync。注入确认过：拿掉包装但保留扇出，
   *三者都被告知*保持绿，只让*接收者与 localViewer 全程一致*变红。

   **浏览器验证过，而这一项真能挪动像素** —— 与第 5、6 项不同，
   `runtime.ts` 和 `text.ts` 在活路径上。Echo Isles、种子 4242：
   客户端启动并运行（144 fps、103 单位、资源与人口正常），
   且**小地图在 stash/restore A/B 之间与父提交逐字节一致**
   （18 088 像素中 0 个不同，最大差值 0）。本地行为由构造也未变：
   一局 1 人对战的 `viewers() === [localPlayer]`，
   所以扇出恰好做出从前那一次调用、给同一个座位。

   **运行时未跑到：** Echo Isles 对战在正常启动上从不调这两个 native ——
   `MeleeVictoryDialogBJ` 需要游戏真的结束，而对战不跑过场。
   扇出只由无头检查覆盖。`jass:test` audience 9 → **13**。

7b. ~~**按接收者求值 `GetLocalPlayer` 守护的块。**~~ **完成。** 一张**地图**脚本
   （不是 blizzard.j）写 `if GetLocalPlayer() == Player(5) then … endif`，
   过去在主机上以主机身份只求值**一次** —— 于是块为错的人跑了，
   或者更常见地，为没人跑。现在按座位各求值一次。

   **检测是一次探针，不是解析。** `Runtime.localViewerReads` 数
   `GetLocalPlayer` 被回答过多少次；解释器在一个 `if` 的**条件**前后
   给它拍快照再比较。任何到达该 native 的路径都算 —— 直接的，
   或经 BJ 包装的 —— 所以无需识别任何形状。用计数器而非标志，
   因为探针会嵌套。**它诚实的极限，因为确实存在所以写明：**
   只有条件被看着，一个从未到达的后续分支条件是"未知"而非被假定。

   **会存东西的条件不扇出，且一遍不留变量**（为 Survival Chaos Reborn 加）。
   为每个座位再问一次条件，只在它是**提问**时才对。
   一个写地图自身全局的（`mapStores`；blizzard.j 的 `bj_` 计数器不算）
   是干活，而一张编译过的地图整个启动就是这么跑的。
   WC3 里每台机器有自己的变量副本，所以为座位 p 那一遍所赋的值
   在该遍结束时会被撤销（`asSeat`、`noteForUndo`）。
   别人那一遍里的 `return` 结束的是那一遍，不是我们的函数。
   会 sleep 的一遍只在它运行时属于那个座位，别的线程跑时不属于。

   **开发者对世界写入的决定，是原问题两侧都没给出的第三个选项。**
   本条目把它框成"强制契约"与"接受风险"之争。核定工作量翻出了更好的答案：
   **主机自己那一遍完全照旧跑，只把额外各遍消音。**
   于是门里的一次世界写入恰好发生一次 —— 从不 N 次
   （那会悄悄损坏权威的世界，比真实 WC3 给这种地图的 desync 更糟），
   也从不 0 次（那会改变今天能用的地图的行为）。
   因此世界行为与该项之前**完全一致**；只有呈现变成按接收者，
   而那本就是 7b 的全部目的。

   **消音的分类没花代价，这正是第三个选项存在的原因。**
   每次世界写入都经 `rt.hooks.<name>`，而那个键集已经在一处具名：
   `RtsController.worldHooks()` 组合 `simHooks` + `authorityHooks`（1–1d 项），
   所以它的 `Object.keys` **就是**答案 —— 计算得出、从不转录，
   且不会与它所描述的表产生偏差。解释器是被**告知**这个集合
   （`worldWritingHooks`）而非自己推导：它保持与引擎无关，
   从不学习自己的哪些 native 碰 `SimWorld`。
   拒绝在调用点也不花代价 —— 每个 native 本来就写
   `hooks?.x?.(…) ?? fallback`，于是被消音的条目走的是主机从未实现
   的条目所走的同一条路，并在控制台说一次。

   **只拒绝那张表的写入者**（为 Mini Dota 加）。
   过去整个键集连查询一起被拒绝，于是除主机外每一遍里
   `IsPlayerAlly` 是 false、一个单位站在 0,0、一个图标没有路径：
   一张先问再画的地图会为其他每个玩家画错东西。
   `worldWriterNames`（game/jassHooks.ts）把读者拿掉，
   而它不认识的钩子算作写入者。

   **两道不显然的守卫，各由一次注入钉住。** 当 `rt.audience !== null`
   时跳过扇出 —— 在 `forAudience` 内部运行时已经解析好谁在看，
   再扇出就是为同一个人跑同一个块 N 遍。而重跑循环里跳过主机座位，
   因为它已经以自己身份、未被消音地跑过了。

   **测试：`jass:test` audience 13 → 20。** 被门控的调用为它点名的接收者触发
   （从前为没人触发）；门对三个座位都为真时，门里一次世界写入恰好落地一次、
   来自主机那一遍；**同一个块不设门则落地三次** ——
   该决定所防止的损坏是被演示而非被论证的；
   一个从不问谁在看的 `if` 只跑一次；`forAudience` 里的门不再扇出。
   三次注入：探针从不触发、额外各遍未消音、以及拿掉重入守卫
   —— 各让自己的检查变红。

   **浏览器里不可见，而这是可核查的、不是借口。** Echo Isles 是对战地图：
   blizzard.j 自己的 `GetLocalPlayer` 点已经在 `…ForPlayer` 包装处被拦截
   （第 7 项），其 war3map.j 没有直接的门。一次真实对战启动记录了**零**次拒绝，
   且单人小地图与父提交逐字节一致（18 088 中 0 个）
   —— 这正是"世界行为完全一致"从外面看该有的样子。
   按接收者行为本身由无头覆盖，那里一行代码就能搭出三座大厅。

8. ~~**进程内传输适配器，以及骑在它上面的重连测试。**~~ **完成，
   而且它变成了一次抽取而非一份新实现。** 本条目原以为要在
   `WebSocketTransport` 旁边写一个适配器。障碍在下一层：
   值得在进程内模拟的不是传输，而是**中继**，
   而中继的路由住在 `server/relay.mjs` 的 WebSocket 回调里。
   写第二份房间表就是写两套规则，它们一致到某天不一致为止 ——
   而会漂移的那份正是没有测试覆盖的那份。

   **所以规则有了一个家、两个适配器。**
   [`server/rooms.mjs`](../../server/rooms.mjs) 的 `RelayCore` 持有房间、
   peer id、主机离开即关闭房间规则和 `relay`→`deliver` 扇出，
   其中没有 socket；一个"连接"是任何有 `send(msg)` 的东西。
   [`relay.mjs`](../../server/relay.mjs) 现在只是 WebSocket 适配器 ——
   端口、JSON 分帧和解析错误，这三样才真正与线路有关。
   它保持无构建步骤的纯 `.mjs`，所以仍能独立部署。
   [`tools/loopback.mjs`](../../tools/loopback.mjs) 是架在**同一个**核心上的
   进程内适配器。**抽取由既已存在的测试证明**：
   `pnpm relay:test` 经真实 socket 驱动真实服务器，且原样通过。

   **loopback 的两个属性是刻意的，且都关于"不要比 socket 更容易"。**
   投递是异步的（`await tick()` 是"让网络稳定下来"那一步），
   于是测试无法依赖任何真实传输都不给的顺序。
   消息在 `send()` **时**序列化，而非在投递时 ——
   因为 `ws.send(JSON.stringify(msg))` 在调用那一刻冻结载荷，
   复用消息对象的调用方不得改动已经在线路上的东西。

   **拷贝纪律才是这次搬动真正回本之处，而且它暴露了我自己适配器里的
   一个缺陷。** 第一版在出去和进来时都拷，第一项测试断言
   "发送方的载荷存活" —— 任意一次拷贝单独就保证了它，
   于是删掉任一处都让每项检查保持绿。典型的"另有东西在干活"。
   追下去发现出站拷贝是在投递微任务**内部**做的，
   所以它没拍到任何 socket 会拍到的东西：是没防住任何东西的纵深防御。
   挪到 `send()` 后它才有意义，而两次拷贝现在各保护一件不同的事、
   各有一项检查 —— 发送时冻结（调用方在投递前改自己的消息）与
   每到达一份拷贝（一次广播的两个接收者共用一个对象）。
   各自只在自己的拷贝被拿掉时失败；逐个移除确认过。

   **重连测试现在写好了，它钉住的是缺口而非修复。** 第 11 项还不存在，
   所以检查说的是**今天**发生什么 —— 掉线的客户端带着**新的** peer id 回来、
   得不到关于进行中对局的任何说明、也没有任何东西回放给它。
   与 3c 同一条纪律：标为当前行为，于是第 11 项落地必须刻意改动它们，
   而不是补一个没人注意到的缺口。`LoopbackTransport.drop()` 刻意是
   与 `close()` 分开的动词，尽管中继目前还分不清两者 ——
   drop 必须保留槽、leave 必须释放槽，而那正是第 11 项要加的。

   `pnpm relay:test` 现在两者都跑；`pnpm loopback:test` 单跑新的那个。
   **22 项 loopback 检查**，且 `src/` 下没有任何文件被碰过
   —— 客户端 bundle 逐字节相同，这也是这里没有截图的原因。

9. ~~**指令过线。**~~ **完成一半 —— 线路格式与主机的门，还差客户端的 `execute`。**
   [`src/net/commandLink.ts`](../../src/net/commandLink.ts) 给 `GameMessage` 加了
   `CommandMessage` 成员（`{ k: "cmd", cmd }`）以及 `CommandRouter`，
   后者把送达的信封变成经裁定的 `(player, cmd)` 或一句说明过的拒绝。
   **第十个可独立编译的模块。** 还没有东西调用它，且来自 `protocol.ts`
   的两处引用都是纯类型的，所以没加运行时 import、客户端 bundle 行为相同。

   **安全内容只有一条规则，而且是与 Phase C 不同的一个洞。** Phase C
   门控的是伪造的 `unitId`：`Authority.execute` 问"玩家 P 是否拥有单位 U"。
   对一个干脆声称自己**就是**玩家 P 的客户端，那道门毫无用处 ——
   它会放过花别人的金币、取消别人的建筑、把别人的军队走下悬崖。
   所以发送者身份绝不能来自客户端完全掌控的载荷。
   它来自中继的 `from` 戳，由 `server/rooms.mjs` 从 join 时分配的 peer id 写入、
   任何客户端都无法伪造。`CommandRouter` 通过主机在 `StartMatch` 里
   已经广播过的入座来解析那枚戳，于是"谁坐哪"没有第二个真相来源，
   未入座的 peer 被拒绝而非被猜测。

   **电脑槽没有 `peer`，因而无法从线路上替它说话**，这是对的 ——
   主机在模拟它。所以入座检查是 `s.peer !== undefined` 而非
   `if (s.peer)`：**peer id 0 是一个真 peer**，真值版会悄悄把它撤座。
   有恰好针对它的检查，也恰好在那处改动上变红。

   拒绝是**返回**而非抛出。一个恶意或只是有 bug 的 peer，
   不得通过在游戏通道上发垃圾来打断主机的 tick。

   该模块不 import `Authority`、不 import sim、不 import 传输 ——
   它裁定然后停下。`pnpm relay:test` 现在带 **34** 项 loopback 检查；
   两次注入（信任载荷里的 `player` 字段、真值式入座检查）
   各恰好让一个具名检查变红。

9b. ~~**客户端的 `execute` 变成*发送*。**~~ **完成 —— 是*也发送*而非*变成发送*，
   而序列 B 正是其全部理由。** 本条目预测"停止本地执行、开始发送"。
   B 之下客户端保留模拟作为预测，所以 `RtsController.execute`
   仍作用于本地 sim，**并且**在客户端上把本地玩家被接受的指令转发给主机。
   主机把它应用到权威 sim；其他每个客户端从自己的快照得知结果。
   第 9 项建好了接收门（`CommandRouter`）；这一项是发送侧，
   外加把那道门接到主机上的 `Authority.execute`。

   **指令瞄准主机、不广播，一句话就是设计。**
   权威主机意味着只有主机应用一条指令。改成广播 ——
   每个客户端应用每条指令 —— 是 lockstep，一个 desync 面不同的模型。
   `hostPeer` 现在随 `MatchLinkSetup` 同行（房间创建者的中继 peer，
   `peers.find(p => p.host)`），`MatchLink.sendCommand` 寻址到它。
   两 peer 的房间分不清这两者（主机是唯一的"其他所有人"），
   所以钉住它的检查需要**第三个**座位：第二个客户端不得收到某 peer 的指令。
   广播注入上它变红了。

   **身份仍是中继的戳，绝不是载荷**（第 9 项的全部意义）。
   主机的 `onCommand` 把到达的信封过
   `CommandRouter.receive(from, msg)` —— `from` 是中继不可伪造的戳 ——
   只有被接受的 `(player, cmd)` 才到达本地动作所经的**同一个**
   `Authority.execute`。于是 peer 的指令由主机自己的指令所受的
   完全相同的规则裁定，而伪造的 `unitId`（Phase C）或伪造的玩家（第 9 项）
   无论来自线路还是键盘都同样被拒。

   **`MatchLink` 现在三路 demux** —— 快照内部消费、指令浮到 `onCommand`、
   其余透传 —— 于是未来的消息类型不碰任何接缝。
   拿掉指令分支会让四项检查变红（指令落到 passthrough、永远到不了 router）。
   `matchLink` 仍可独立编译；它只从 `commandLink` import 指令*信封*，
   不 import `Authority`。

   **本地行为由构造不变。** 单人模式下 `this.matchLink` 为 null，
   于是转发分支被跳过，`execute` 逐字节是从前那个自己。
   `invariant: applyOrder still 0 in rts.ts` ——
   主机的接收路径经 `execute` 这道公共门，从不经 `applyOrder`。

   **验证：** `loopback` 51 → **56** 项检查驱动整条路径 ——
   客户端 `sendCommand` → 中继戳 → 主机 demux → `CommandRouter` →
   execute 替身 —— 外加瞄准主机与 demux 的注入。
   浏览器里单人 A/B：小地图与父提交逐字节一致（18 088 像素中 0 个不同），
   确认活的 `execute` 路径没动。
   **浏览器里未驱动：一个客户端上发出的真实指令到达另一端的主机** ——
   那需要跨两个 WebGL 上下文做单位选中与下达指令，
   而 agent-browser 守护进程在两个同时开时不可靠
   （与 10b-harness-shot 同一堵墙）。线路路径无头端到端覆盖；
   只是点击驱动的截图被推迟。

10. ~~**快照过线。**~~ **完成（下面 10a–10c）。** ~~序列未定。~~
    **由开发者决定：B —— 客户端渲染快照**并且**继续模拟**，
    好让两者可比、差异可记入日志。是一个好的找 bug 器、一个坏的交付状态，
    明知而取；日志安静之后，把本地 sim 拆掉是它自己的后续项。

10a. ~~**分岔探测器。**~~ **完成** ——
    [`src/game/divergence.ts`](../../src/game/divergence.ts)，即方案 B 为之存在的东西。
    "它们漂了"是一份没人能行动的 bug 报告；"41 号单位血量这边 260、
    那边 245"才是一条线索。**第十一个可独立编译的模块**；还没有东西 import 它。

    **它比较两份快照，从不拿快照比活世界。** 本地那一侧也走同一个
    `snapshotFor`，于是两者形状相同、被同一规则涂销、给同一个接收者
    —— 这才让一条发现意味着"两个世界不一致"，而不是"两种表示不一致"。
    一个直接读本地 `SimUnit` 的比较器会把 AoI 涂销和 illusion 掩码
    每 tick 报成 drift，第一次跑就把信号淹掉。

    **两条先做错才挣来的规则：**
    - 浮点按容差比较（0.5 世界单位）。两个 sim 在不同帧数上走同一段移动，
      每 tick 都会落在相差一点点的地方。
    - 一条 `remembered` 记录只比它**声称**知道的东西。该检查第一版
      根本没走到那个分支 —— 两侧过同一个 viewer，于是都被涂成零，
      删掉规则毫无变化。它只在两侧**对可见性意见不同**时才咬人，
      而那正是一个慢一次迷雾重建的客户端看起来的样子。

    **而修好的测试立刻发现一个真缺陷：`remembered` 本身不得被比较。**
    它是关于**观察者**迷雾的事实，不是关于世界的。两侧按各自的 10 Hz
    时钟重建网格，于是恒常相差一次重建 —— 是偏斜，不是漂移 ——
    把它 diff 出来会为每栋被雾遮的建筑每秒几次往日志里塞一条发现，
    把要紧的那一行埋掉。

    `extra`（本地有权威没发的单位）会被报告，但消息里刻意**不**称它为
    drift：权威扣下接收者看不见的东西，所以它可能只是被雾遮了。
    报告有上限（默认 24），因为一个 desync 的世界会按每单位每字段
    产出一条发现，而 `ignore` 列表**刻意默认为空** ——
    在任何人搞懂某字段为何吵之前就把它静音，就是一个永远没人会找到的 desync。
    `sim:test` 392 → **407**。

10b. ~~**对局通道，以及泵。**~~ **完成 —— 而且接缝本就存在。**
    [`src/game/matchLink.ts`](../../src/game/matchLink.ts) 的 `MatchLink`：
    主机以 10 Hz 为每个接收者构造一份快照并发出；客户端保留最新的，
    与自己模拟出来的做 diff。**第十二个可独立编译的模块。**
    这是整个阶段里权威的载荷第一次到达另一个端点，
    并透过真实 `RelayCore` 端到端测过。

    **`MatchChannel` 是一个两方法的结构类型，而 `LanLobby` 本就满足它。**
    本条目原以为要发明一道接缝；`send(data, to?)` 和
    `onPeerData(from, data)` 两者本就在 `LanLobby` 上，
    且 `onPeerData` 本就是"一切不是 `start` 的东西"的交接处。
    于是游戏层只命名自己所需、从不 import 大厅 —— 反方向也要紧：
    import 它会让权威依赖大厅 UI，从远端把 Phase B/C/D 的分离作废。

    **三种拒绝，各有自己的检查。** 发给别的玩家的快照被丢掉
    （`recipient` 正是为此随载荷同行 —— 第 5 项 —— 于是它被*注意到*，
    而不是悄悄当成我们的画出来）。比手上那份更旧的被丢掉并**计数**，
    因为在中继上"到得更晚"和"发生得更晚"是两种不同主张，
    而上升的 `stale` 计数本身就是一项诊断。非快照的流量原样透传，
    否则接这根线会悄悄吞掉共用通道的指令流。

    主机跳过**自己**的座位 —— 它已经在看权威世界，
    绕一圈去学自己知道的东西是浪费 —— 也跳过电脑槽，
    它们没有 peer 也没人看着。1v1 加 AI 的房间里 `sent === 1` 而非 3。

    `pnpm relay:test` 现在带 **47** 项 loopback 检查。
    三次注入各让自己的检查变红：拿掉 recipient 守卫、
    staleness 守卫和透传。

10b-note. ~~**还没有东西构造 `MatchLink`。**~~ **完成。**
    `fdfLan.enter` 组装一份 `MatchLinkSetup` —— 大厅作为通道、
    从 `slots.find(s => s.peer === myPeer).id` 解析出的本地**槽位**、
    入座信息，以及 `isHost` —— 并把它经
    `onStart(path, info, config, link)` → `startGame` →
    `MapViewerScene.attachMatchLink` → `RtsController.attachMatchLink` 传下去。
    它建在**那里**，因为 LAN 界面是大厅与入座信息最后同时存在之处；
    `startGame` 会 dispose 掉 glue、从来见不到大厅。
    `RtsController.driveMatchLink` 每 tick 跑一次：主机为每个接收者发一份快照，
    客户端把最新到达与自己 sim 做 diff，不一致时每 tick
    `console.warn` 一行分组的 `[sync]`。
    **六个模块同时不再"无人 import"** —— `snapshot`、`ghosts`、
    `divergence`、`matchLink`，以及它们所携带的 AoI/指令规则。

    **单人游戏的行为不变，且这是查过的而非断言的。**
    `devBoot` 用不带 `link` 的 `startGame(file, info, config)`，
    所以 dev-boot 路径不构造 `MatchLink`，`driveMatchLink` 第一行就返回。
    开发路径上 Echo Isles 种子 4242：以 144 fps 启动并运行，
    **小地图在 stash/restore A/B 之间与父提交逐字节一致**
    （18 088 像素中 0 个不同），且没有 `[sync]` 行 —— 没有 link 能产出它。
    接缝处 `slot` 与 `peer` 保持区分（`localPlayer` 是槽位，
    `me` 是中继 peer），因为混淆两者正是一个客户端把寻址给自己的
    快照过滤掉的方式。

    **未验证：两个客户端在浏览器里真正交换快照。** 那需要中继起来、
    跨两个上下文驱动完整的创建/加入/开始 UI，
    而且没有一份已提交的无头 LAN 启动 —— `?dev` 完全绕过大厅，
    这正是它不建 link 的原因。端到端路径（主机发出 → 中继 →
    客户端收到 → diff）由经真实 `RelayCore` 的 47 项 loopback 检查覆盖；
    本次提交在此之上加的是应用接线，浏览器里只展示了其中"无回归"那一半。
    脚本化的双客户端 LAN harness 是自己的一项（**10b-harness**），
    正是它把 loopback 的证据变成实机的。

    `pnpm build` 干净：`dist/` 里 `wc3/manifest` / `devBoot` /
    `OPENWAR3_INSTALL` 为零，`menuDebug` 仍是自己的 chunk
    —— 因为这次碰了 `main.ts` 这个启动入口，所以特意查了。

10b-old. **原条目。** `RtsController` 没有传输、也拿不到：
    `LanLobby` 在 [`src/ui/fdfLan.ts`](../../src/ui/fdfLan.ts) 里构造，
    那是个 UI 模块，游戏层没有对它的引用。所以在任何快照能发出之前，
    对局需要一道窄通道接缝 —— `{ send(data, to?), onMessage }`，
    `LanLobby` 本就结构上满足 —— 传进 controller。
    然后：主机按节奏为每个接收者构造 `snapshotFor` 并发送；
    每个客户端保留最新一份、对自己的跑 `divergence`。
    这是接线项，也是 `CommandRouter`（第 9 项）与
    `GhostMemory.ghostsFor`（6c）终于拿到调用方的地方。

10b-harness. ~~**脚本化的双客户端 LAN 启动。**~~ **完成。**
    [`src/dev/devBoot.ts`](../../src/dev/devBoot.ts) 里的 `?dev&lan=host` 与
    `?dev&lan=join` 各驱动经真实中继的一局真实 LAN 对局的一侧：
    主机创建房间、等加入者、把对局钉在 URL 种子上并开局；
    加入者找到房间、加入、等待 start。裸 `?dev` 永远做不到 ——
    它绕过大厅，正是它不建 link 的原因 —— 所以这是一条穿过真正的
    `LanLobby` + `WebSocketTransport` + `MatchLink` 栈的独立分支。
    需要 `node server/relay.mjs` 起着。

    **link 组装现在共用，于是 harness 证明的是生产接线而非一个仿制品。**
    [`matchLink.ts`](../../src/game/matchLink.ts) 里的
    `matchLinkFrom(channel, isHost, slots, myPeer)` 是 `fdfLan`
    与 dev-LAN 启动都调用的同一份 peer→槽位解析；
    出于同样理由，`buildStart`（种子现在可注入）和 `toConfig`
    从 `fdfLan` 导出。把那份解析弄错正是一个客户端过滤掉寻址给它
    的快照的方式，而一个自带副本的 harness 会测到那份副本。

    **一个仅开发用的心跳让管道可观察。** `MatchLink.sent`/`received`/`stale`
    以及 `driveMatchLink` 里每秒一次的
    `[sync] host: sent N, received M, …` 行，
    由 `import.meta.env.DEV` 门控并从构建中剥掉。
    没有它，静默的 `[sync]` 与一条死管道无从区分 ——
    正是这些计数器把"它们一致"与"什么都没到"分开。

    **针对它的那条检查是错的，而第 12 项发现了它。**
    "`dist/` 里没有字符串 `[sync]`"不可能为真、也不该被断言：
    `driveMatchLink` 也会打 `[sync] N divergence(s)`，
    而**那一句**不是仅开发用的 —— 交付构建里的 desync 恰恰是你想在
    控制台看到一行的时候。两者共用一个前缀，
    于是 grep 前缀读起来像是违反了一条其实正成立的不变量。
    **改为 grep 心跳自己的措辞**（`", received "` 或 `"stale "`），
    它们在 `dist/` 里不存在 —— 阶段收尾时验证过。

   **在两个浏览器里端到端验证，部分完成。** 两个上下文都经 LAN 路径、
   穿过真实中继到达 in-game，加入者控制台显示了完整握手 ——
   "LAN join: connecting" → "in the room, waiting for start" → "start received"。
   那是 harness 在工作：两个上下文、一个中继、真正的 `StartMatch` 交换、
   双方都进入对局。**实机未抓到：运行中一局的心跳 sent/received 计数**
   —— agent-browser 守护进程在同时两个 WebGL 上下文下一次干净读数之前卡住，
   而继续追它正是 AGENTS.md 警告的时间黑洞。
   计数器逻辑改为无头钉住：`loopback-test`（**51 项检查**）断言
   主机数它发出的、客户端数它接受的、一次 stale 到达抬 `stale` 而非 `received`。
   等守护进程配合时，一次单 GPU 双客户端的活心跳抓取值得做；
   记为 **10b-harness-shot**。~~记为 10b-harness-shot。~~
   **已在 10c-2c-1 抓到**：加入方客户端在一次真实双上下文对局里打出
   `[sync] client: sent 0, received 332, stale 0, drift 0`。
   那一跑守护进程配合；关于它什么都没被修好。

10c. ~~**客户端从快照渲染。**~~ **完成 —— 在下面关闭。** 方案 B 前半段的最后一步，
    也是最大的一步：`rts.ts` 到处读 `sim.units`，
    而改为渲染一份到达的快照意味着渲染器的世界变成载荷。
    一次 diff 太宽，所以按渲染消费者逐个拿下；
    每一片对主机和单人模式都保行为（无 `matchLink` → 走 sim 路径），
    只切换收到过快照的客户端。

10c-1. ~~**小地图点。**~~ **完成 —— 而拆分是按迷雾归属而非按大小切开的。**
    小地图有三个输出，只有一个适合快照。点是按接收者的（由迷雾门控），
    所以它们恰好是 AoI 快照已经回答的东西。
    图标和营地正相反 —— 真实客户端从 tick 0 起就把每个金矿图标和
    每个野怪营地标记画在未探索的黑色之上，所以它们是**地图全局**的
    侦察辅助，而 AoI 快照刻意扣下它们所需的单位。
    客户端无法从快照画它们，因为从未给它发过那些没见过的矿和野怪；
    它们留在本地 sim 上，而序列 B 之下本地 sim 持有整张地图。
    所以"从快照渲染小地图"其实只是点，那就是这一片的全部。

    [`minimapView.ts`](../../src/game/minimapView.ts) 里的
    `dotsFromSnapshot(units)` 画一份收到的快照的单位，
    **完全不做迷雾测试** —— 这正是从载荷渲染的意义。
    快照到达时已 AoI 过滤（第 6 项）：它恰好装着这个座位能看见的单位。
    再问一次 `hiddenFor` 会去查一张权威已经查过的迷雾网格，
    而**一个自己决定迷雾的客户端，就是一个能把它关掉的客户端**
    —— 正是按接收者设计所要防的全图外挂。
    留下的本地调用只有两个关于单位本身、而非关于谁可以看见它的事实：
    neutral-passive 摆设和不在场上的单位不给点，
    经同一个 `isOffField`（现在是结构类型，于是 `UnitSnapshot` 与
    `SimUnit` 不会在"什么算不在场上"上产生偏差）。

    `RtsController.dots()` 按 `this.matchLink?.latest()` 切换：
    仅在收到过快照的客户端上非 null（主机从不接收，单人没有 link），
    于是两者都保留 `minimapDots(sim, vp)` 路径、什么都没变。

    **测试是一个等价性，是这里能拿到的最强形状。**
    `dotsFromSnapshot(snapshotFor(world, vp, player, t).units)` deep-equals
    `minimapDots(world, vp)` —— 对同一个观看者、揭开与迷雾两种情形，
    客户端逐字节画出主机的 sim+迷雾所画的东西。
    那一条等式就是整片的正确性，而且它交叉核对了 `snapshotFor` 的
    AoI 过滤与活小地图的迷雾过滤一致 ——
    相隔数月写下的两条规则，现在被钉成一致。
    两次注入（拿掉 neutral-passive 跳过、拿掉 off-field 跳过）
    都会在快照列表里放一个幻影点并让等式变红。`sim:test` 407 → **412**。

    **浏览器里单人验证：小地图与父提交逐字节一致**
    （"无回归"那一半，也是一个单客户端能展示的全部 ——
    切换是仅客户端分支）。"客户端画权威"那一半需要两个上下文，
    就是作为 10b-harness-shot 推迟的、同样怕守护进程的抓取。

10c-2a. ~~**entry sync 读过而快照带不了的那一个字段。**~~ **完成，
    而且它是 `prevX`/`prevY`。** 规则是"按消费者实际读什么分类" ——
    所以在把 entry sync 接到快照之前，先审它读什么。
    在 sync 触碰的约 19 个 `SimUnit` 字段里，
    **十八个已经在 `UnitSnapshot` 里**（第 5 项正是照这些点挑的）。
    第十九个是 `prevX`/`prevY`，它根本不是权威状态：
    sync 只读它一次，用来算*本帧绘制的单位移动了多远*，
    那是行走对站立动画的门。那是一个**渲染**事实 ——
    上一次**绘制**的位置 —— 它之所以与 sim 的 `prevX` 重合，
    只因为 sim 与渲染 1:1 地 tick（Phase A）。
    一个以 60 fps 画 10 Hz 快照的客户端没有这种重合。

    所以渲染现在为每个 `Entry` 追踪自己的 `prevDrawnX`/`prevDrawnY`，
    在任何 `continue` 之前抓取、推进到即将绘制的位置。
    **由构造逐字节一致：** sim 在生成时和每 tick 移动开始时设
    `prevX = x`，所以上一帧绘制的位置**就是**本帧的 `u.prevX`
    —— 单位行走的每一帧两者相等。唯一边缘是**瞬移**
    （`setPosition` 设 `prevX = newX`）：渲染看到跳跃、sim 看到零，
    但那一帧被同一次调用的 `moving = false` 门成不可见，
    且 `moveEma` 残差几帧内自校正。Echo Isles 对战不瞬移任何东西，
    所以启动是精确的。

    **此后 entry sync 只读快照携带的字段** —— 那就是全部意义，
    也是 10c-2b 给它喂快照的前提。
    `grep u.prevX src/game/rts.ts` 现在是 0。

    **单人验证、小地图逐字节一致**（18 088 像素中 0 个不同）
    —— 这是仅渲染器的（entry sync 无头够不到），
    所以逐字节一致的帧就是能展示的全部，
    也正是"保行为的地基工作"的含义。没有新的无头测试：
    改动是 `sim:test` 进不去的循环内部一次字段来源替换。
    `sim:test` 保持 412。

10c-2b. ~~**`RenderUnit`：渲染器读的形状，两种结构都满足它。**~~
    **完成 —— 而且它找到了 entry sync 真正剩下的拦路虎，那不是一个字段。**
    [`src/game/renderUnit.ts`](../../src/game/renderUnit.ts)
    是渲染消费者所针对打类型的 readonly 表面（取代 `SimUnit`），
    而 [`tools/render-unit-conformance.ts`](../../tools/render-unit-conformance.ts)
    钉住 `SimUnit` 和 `UnitSnapshot` **两者**都满足它
    （与 `snapshot-viewer-conformance.ts` 同一个编译期守卫手法，
    且任一结构漂移它就失败 —— 重命名一个成员、看三处全变红确认过）。
    动画解析器整个搬了过来：
    [`unitAnims.ts`](../../src/render/unitAnims.ts) 里的 `pickSequence`、
    `walkAnim` 和 `attackAnimRate` 现在接 `RenderUnit`，
    `applyFormAnims` 也是。那个文件之所以一直针对 `SimUnit` 打类型，
    只是因为第一个调用方恰好持有一个 —— 它别的什么都不 import，
    且本来就在回答关于单位而非关于世界的问题。

    **唯一的形状不匹配是 `repair`，而动的是派生出来的那个结构。**
    sim 有 `repair: RepairState | null`；第 5 项把它压成
    `repairing: boolean`，因为读者读的只有这些。
    压平是更好的载荷、却是更差的共享类型 ——
    它会逼主机路径每单位每帧分配一个适配器，
    而主机路径正是必须保持免费的那条。
    所以 `UnitSnapshot` 现在带 `repair: { active } | null`，两者一致。
    没有东西读 `repairing`，所以不花任何读者的代价。

    **给 sync 喂快照的拦路虎是迷雾那一半，不是缺字段。**
    sync 的循环体是 `applyVisibility` + 动画选择器，
    只有选择器是关于单位的提问。`applyVisibility` → `hiddenFor` →
    `Viewpoint.fogHides`，以及 `applyFogTint` → `showsFromMemory`，
    是本地客户端查自己的迷雾网格 —— 那正是一个从快照渲染的客户端
    **绝不能**做的事（载荷到达时已 AoI 过滤；再问一次就是
    `dotsFromSnapshot` 拒绝交付的全图外挂）。所以 10c-2c
    不是"再放宽两个签名"，而是"在客户端上，可见性分支根本不跑"。
    把视角谓词放宽到 `RenderUnit` 是朝错误方向做功。

    **测试是等价性，与 10c-1 同一形状。** 十种单位状态 ——
    闲置、行走、各种搬运、建造中、修理中、生产中的建筑、
    伐木、持木不伐、加速中挥击到一半 ——
    各断言从 `UnitSnapshot` 挑出的动画和速率与构造它的 `SimUnit` 相同，
    外加一项检查确认这些状态真的到达不同分支
    （否则一个返回常量的选择器会通过每一行）。
    `unitAnims.ts` 加入 sim 构建好让这能无头运行 ——
    它只 import 一个类型，所以原样编译成 CommonJS。
    两次注入，各是一个真 bug：载荷不再带 `repair`，
    以及不再带 `carryGold`。两者都恰好只在自己的状态上变红、别处不变。
    `sim:test` 432 → **463**。

    **浏览器：单人启动 Echo Isles 并让一个农民走完一整趟采集**
    —— 行走、持金和进矿分支全都经重打类型的选择器解析，
    单位正常摆姿与动画。那是热路径上的无回归检查
    （选择器每单位每帧跑一次），不是任何新东西的演示：
    画出来的东西什么都没变。

10c-2c-1. ~~**一个模型是否被画，来自载荷而非客户端自己的迷雾网格。**~~
    **完成**，而且它是 10c-2c 里能独立成立的那一半 ——
    因为答案可证是**同一个**答案，于是在决策换手时屏幕上什么都不变。
    与 10c-1（小地图点）恰好同形，应用到单位本身。

    **`hiddenFromSnapshot(u)` 是 `!u || isOffField(u)`，
    而短函数体就是发现。** 主机的 `hiddenFor` 有三项 ——
    off-field、迷雾、未察觉的隐身。其中两项塌缩成**缺席**：
    `visibilityFor` 回答了 `"omit"`，于是记录根本没离开主机，
    而客户端的"我看不见它"是被交给它的一个事实、
    不是它重新推导的一张网格。没有塌缩的一项是 off-field，
    因为快照刻意仍把采矿工人发给它自己的所有者
    （兽穴必须能列出其驻军），所以缺席承载不了这个消息，
    测试在客户端一侧存活下来。

    **`SnapshotIndex`**（[`renderView.ts`](../../src/game/renderView.ts)）
    是渲染循环在一份扁平数组载荷上所需的 id 索引，
    只在快照**对象**变化时重索引 —— 10 Hz，而非 sync 跑的 60 Hz。
    `active` 是开关，在三种必须保留 sim 路径的情形下为 false：
    单人、主机（它从不接收）、以及已连接但还没被发过一帧的客户端。
    `applyVisibility` 现在**接过**决策（`modelHidden`）而非计算它，
    于是它不可能知道自己拿到的是两种答案中的哪一种 —— 这正是要点。

    **测试是一个等式，而且是整个文件的正确性**：
    对一个世界里的每个单位 —— 自己的、自己但在矿里的、
    黑暗中的敌人、眼皮底下的敌人、未察觉隐身的一个、中立摆设 ——
    `SnapshotIndex.hidden(id)` 等于 `hiddenFor(vp, simUnit)`，
    外加第二组针对 `fogHides` 刻意回答"画"的情形：
    一栋你**见过**又走开的建筑在两侧都仍被画着，
    在客户端靠一条 `remembered` 记录、其血量涂成 0。
    混合本身也被钉住，否则一个对所有东西返回 true 的 `hidden()`
    也能过关。两次注入，各是一个真有人会写出的 bug：
    拿掉 off-field 项（采矿工人出现在屏幕上），
    以及把 `remembered` 当作隐藏（每个侦察过的敌方建筑在斥候离开
    的瞬间闪没）。各让自己的检查变红。`sim:test` 463 → **470**。

    **经真实中继用两个客户端验证** —— 而这也正是
    **10b-harness-shot** 在等的抓取。加入方客户端报
    `[sync] client: sent 0, received 332, stale 0, drift 0`，
    同时以正确迷雾画出全部 103 个单位：`active` 为 true，
    于是那一帧里每个 hide/show 决策都来自线路，而帧是对的。
    主机与客户端各渲染自己的座位（人族与兽族基地，各有自己的迷雾）。
    单人小地图与父提交逐字节一致（18 088 像素中 0 个不同），
    那是"无回归"那一半。

    **记下，未修：** `dots()` 和 entry sync 现在各自独立地问
    `matchLink?.latest()`。等下一片给它一个 units 访问器之后，
    其中之一应改为经 `SnapshotIndex` 读一次 ——
    同一事实有两个读者正是它们产生偏差的方式。

10c-2c-2. ~~**在客户端上，这一帧从载荷绘制。**~~ **完成**，
    而让它成为一次 diff 而非五次的切口是
    **按位置锚定的绘制 vs 面板读数**，不是"一次一个消费者"。
    画在地形**之上**、位于单位位置的一切共享一帧、必须一起切换 ——
    模型的姿态、它上方的血条、它下方的选中/预览/悬停圈、
    它旁边的悬停板。血条在 sim 的位置、模型在快照的位置，
    就是本条目警告过的科学怪人，也正是分开交付这些必然会造出的东西。
    命令卡与选择面板画在 HUD 的**固定**位置，
    所以一帧在那里意见不一不可见；它们是 10c-2c-3，等着不损失什么。

    **一个访问器 `frameUnit(id)`，而正是它让切换原子化。**
    主机和单人模式给 sim，客户端给收到的记录。
    六个消费者经它、别的都不经，于是它们不可能读到不同的世界
    —— 只有一个地方可读。`rts.ts` 里的 `sim.units.get` **73 → 60**。

    **`undefined` 现在有两种原因，却要一个答案。** sync 过去做非空断言
    （`this.sim.units.get(e.simId)!`）。现在一条缺失记录意味着
    sim 在两次 tick 之间丢掉了这个单位，**或者**这个客户端从未被发过它，
    两者都意味着"隐藏模型、别的什么都不碰"。
    值得说明为什么这对 `applyVisibility` 携带的取消选中副作用是安全的：
    一条缺席记录永远是别人的单位，因为载荷会把一个玩家自己不在场上的
    单位发给它（兽穴必须列出驻军）—— 所以采矿农民的所有者
    绝不会丢掉进矿取消选中。

    **conformance 文件在加入 `remembered` 的那一刻就回本了。**
    把它作为必需成员加宽 `RenderUnit` 当场弄坏了 `SimUnit`，
    那正是该文件为之存在的漂移 —— 而且这次坏是正确而非障碍。
    "Remembered" 是关于一条寻址给某人的**载荷**的事实，
    不是关于世界的；持有世界的主机从不"记得"它。
    所以它是**唯一**的可选成员：sim 路径留 `undefined`
    （falsy，且在那里正确），只有 `UnitSnapshot` 设它。

    **两条迷雾规则离开客户端，两者都变成数据。** `drawnFromMemory`
    取代血条与悬停板的 `fogBlocksClick`，`applyFogTint` 的
    `showsFromMemory` 取代灰色洗色 —— 在客户端两者都是 `u.remembered`。
    而 illusion 洗色在快照路径上不再问 `seesFor`：
    第 5 项已经按接收者解析过那个位，
    于是敌人的载荷干脆说 `false`，
    而客户端重新裁定它就是客户端在决定哪些单位是 illusion。

   **测试：`sim:test` 472 → 478。** 又是两条与 10c-2c-1 同形的等式：
    对客户端实际**画出**的每个单位，载荷的 `remembered` 等于主机的
    `fogBlocksClick`（刻意限定在画出的那些上 —— 一个 off-field 单位
    带着 `remembered: false` 发送，而 `fogBlocksClick` 可能说什么都行，
    帧根本走不到那个问题，因为模型被隐藏）；
    以及 illusion 位在线路上已按视角解析，敌人仍**画出**影像而非缺了它。
    两次注入：一份从不设 `remembered` 的载荷
    （客户端不再压暗、开始在每个侦察过的建筑上画空血条），
    以及一个未掩码的 illusion 破绽
    （它还会点亮 `sim-snapshot-test` 里两项检查 ——
    illusion 掩码现在两端都有覆盖）。

    **经真实中继用两个客户端验证：客户端的整个帧现在从线路绘制**
    —— 模型、血条、小地图点 —— 103 单位，`stale 0, drift 0`。
    且单人小地图与父提交逐字节一致（18 088 像素中 0 个不同），
    那是这次处处触碰的 sim 路径的"无回归"那一半。
    agent-browser 守护进程卡过一次、需要 kill PID；已知脆弱性，不是发现。

10c-2c-3. ~~**选择面板读权威的数字。**~~ **完成。**
    `infoFor` —— HUD 的整个读数，约 24 个字段 —— 现在经 `frameUnit`，
    于是在客户端上"我的英雄到底多少血"由主机回答，
    而不是由客户端自己对它的预测回答。
    面板按快照的 10 Hz 步进而非帧的 60，
    而这不是妥协：那是权威知道答案的速率。

    **illusion 门又从两处摘掉了。** 面板上的 `isSummon` 和 `isIllusion`
    过去都是 `&& this.seesFor(u.owner)`。第 5 项已经按接收者
    掩码了 illusion 位**和**整个召唤三元组，于是在快照路径上
    敌人的载荷报告一个没有到期时间的普通英雄，读者无需视角。
    与上一片里 `applyFogTint` 的同一处修正 ——
    这使三处读者侧过滤器被退役、换成源头的掩码，
    正是 `docs/illusions.md` 所要求的。

    **`RenderUnit` 需要的是两个新形状，不只是字段，且两者都是压平。**
    `RenderWeapon` 为伤害行长出 `damage`/`dice`/`sides`
    （动画那一半从不读它们）。而 `RenderBuildJob` 把 `BuildJob` 的
    三路联合压成一个 `level` 可选的形状 ——
    跨 sim/线路边界去收窄一个判别联合会让面板在意自己在读哪一侧，
    而那正是这个类型所要防止的。`RenderBuff` 更窄：
    状态行是一列图标，所以它只取 `kind` 和不叠加的 `group`，
    把量级、计时器和附着模型列表留在后面。

    **10c-2c-2 欠下的整理还了。** `dots()` 过去自己问
    `matchLink?.latest()`；它现在读帧所用的同一个 `SnapshotIndex`
    （`units` 访问器）。`matchLink?.latest()` 在 `rts.ts` 里出现**一次**
    —— "我是否被发过一个世界？"有两个独立读者，
    正是小地图与模型画出不同 tick 的方式。

    **测试：`sim:test` 478 → 484**，且形状是**字段清单**而非等式。
    24 个面板标量按名字与构造该快照所依据的 sim 记录逐一比较，
    外加伤害行的三个武器数字、buff 行、携带读数，
    以及按顺序整体核对的三槽生产队列。那份清单就是要点：
    给面板加一个字段意味着在这里也加它，
    而一个悄悄不再携带某字段的生产者会在客户端打印一个零、
    其余每项检查保持绿。两次注入 —— `bonusStr` 不再过线
    （精确点名，`["bonusStr"]`），以及队列到达时为空
    （跨两个文件三项检查变红，因为 Birth-clip scrub 读同一对数字）。

    **用两个客户端验证：客户端上的面板从载荷绘制** ——
    Peon、250/250、Damage 7-8、Armor 0、命令卡填满 ——
    那是真实游戏数字、来自线路。
    单人小地图与父提交逐字节一致（18 088 中 0 个）。

10c-2c-4. ~~**给其余部分分类。**~~ **完成，而分类落在与本条目预测
    不同的轴上。** 它猜的是"输入 vs 输出"。真正要紧的那条线是
    **这个问题是否涉及单位出现在屏幕上的哪个位置？**
    —— 按这个检验，文件里一些最像输入的代码属于帧。

    四处搬动，各自理由都以同一方式表达：
    它们把 `u.x/u.y` 经镜头投影，再与玩家正在看的某样东西比较。
    - **`pickAt`** —— 每次点击、悬停、指令与法术目标。
      它拿光标与单位投影后的身体中段比对，
      所以模型来自快照却读 sim 会把可点击圆盘放到玩家看不见的地方。
      **一个撒谎的光标比一个旧一帧的模型更糟。**
      它的 `fogBlocksClick` 随之变成 `drawnFromMemory`
      —— 同一个问题，载荷里已经答过。
    - **`unitsInBox`** —— 框选会抓到刚好在框外的单位、漏掉框内的。
    - **`onScreen`**（经 `selectByType`）—— "它在屏幕上吗"
      是关于画出的帧的事实。
    - **`repinConstructionFrames`** —— **而这一处是个真 bug，
      由 10c-2c-2 引入、且被它漏掉。** 它每帧在渲染器 update
      **之后**把建筑的 Birth 帧重新钉到建造进度上
      —— 与 entry sync 所做的同一个 scrub。sync 已切到快照而这个没有，
      于是在客户端上出生帧每帧被两个不同进度设置两次。
      一栋建筑在客户端上、仅在客户端上，明显在两个建造状态之间抖动。
      正是本条目警告过的科学怪人，出现在最容易漏掉的一处：
      一个独立方法、从 sync 循环之外调用。

    **刻意没搬的，而这是值得留着的发现。** 所有权判断、
    `controls(id)`、物品栏槽位、工人过滤、`selectHero`、
    集结点、指令下达 —— 它们问的是**身份与许可**，不是像素。
    一条指令用本地 sim 的 id 瞄准、反正由主机裁定，
    所以把它们路由到载荷只会加一种失败模式
    （因为快照没到就发不出指令）却什么也买不到。
    `rts.ts` 里的 `sim.units.get` **59 → 55**，
    剩下 55 处就是那一类。**计数不是目标** ——
    这里归零意味着客户端已经不能对自己的世界做推理了。

    **没有无头覆盖，且这是诚实而非遗漏**：四处都在 `rts.ts` 里，
    它 import `mdx-m3-viewer`、无法在 sim 构建中加载，
    且其中三处是关于镜头投影的问题。改为在浏览器里用两个客户端验证：
    在**客户端**上点一个单位再点一栋建筑，两者都经载荷来源的选择器解析
    —— Peon 250/250，然后 Great Hall 1500/1500 Armor 5
    带自己的命令卡。那些是真实游戏数字、从线路上拾取并打印出来的。
    单人小地图与父提交逐字节一致（18 088 中 0 个）。
    **建造抖动的修复没被抓到** —— 经 harness 在客户端上搭一次建造
    比这个修复本身更费；它是一次读代码得出的修复，也如实这么说明。

10c-2c-5. ~~**`6d` —— 被夷平建筑的 ghost，以及随之而来的
    `onDeath` 重写。**~~ **完成**，而结果是一句话：
    **一次你没亲眼见到的死亡，不是你有权播放动画的死亡。**
    `GhostMemory` 只为当时**没在看**的观看者铸影像（6b），
    所以我们载荷里仍在的一条 `remembered` 记录，
    正是权威在说"你无从知道这件事发生过"。
    `onDeath` 向它请求许可；若影像在，就设 `ghosted` 并返回，
    模型冻结立着（已由 `drawnFromMemory` 压暗）而不倒塌。

    **本地 sim 的死亡仍是触发器，而这是刻意而非遗留。**
    序列 B 意味着客户端模拟同一局对局，
    于是它恰好在正确时刻得知死亡。它绝不能做的是**据此行动**。
    载荷只被查来取许可 —— 与 10c 里其余每个开关同一形状：
    客户端保留自己的知识，但不再用它回答属于权威的问题。

    **让模型退役的是缺席，而那从 10c-2c-2 免费得出。**
    玩家重新侦察该位置时主机丢掉影像（`forgetSeen`），
    id 不再到达，entry sync 既有的 `undefined` 分支看见它。
    WC3 显示的是废墟而非重播一次倒塌，
    所以 ghost 条目不播死亡动画就被丢弃。
    `onRemove` 与它现在共用 `dropEntry`。

    **一个由构造避开的 bug，因为很容易写出所以记下：**
    `dropEntry` 会 splice `this.entries`，
    而对一个 `for…of` 正在走的数组做 splice 会悄悄跳过下一个元素。
    被遗忘的条目在 sync 期间收集、之后才退役（`forgotten`）。

    **测试：`sim:test` 484 → 489**，按渲染器读取的顺序
    钉住它现在读的三个信号 —— 视野外被夷平仍**被发送**且标为记忆
    （于是模型继续立着）、重新侦察把它从载荷里整个丢掉
    （于是缺席令其退役），以及仍须倒塌的对照情形：
    在你面前被夷平不铸影像，于是客户端自己的死亡事件照常播出。
    两次注入，都在 `ghosts.ts`：给正在看的人铸 ghost
    （你看见的倒塌不再播放），以及把遗忘规则反过来
    （看不见时忘掉影像、看着时保留）。

    **可见的那一半没被抓到，恰如 6d 所预测，理由不变**：
    它需要一个敌人夷平你侦察过又走开的建筑，
    而 LAN harness 没有任何摧毁建筑的手段 ——
    开发面板没有 kill、也没有够得到 `KillUnit` 的控制台。
    浏览器里查过的是没有回归：两个客户端经中继对局
    （`stale 0, drift 0`），且单人小地图与父提交逐字节一致
    （18 088 中 0 个）。sim 路径上 `snapshot.active` 为 false，
    所以那里 `onDeath` 由构造未被触碰。

    **10c 现在关闭。** 一个客户端从载荷绘制它的模型、姿态、
    血条、圈、小地图点、选择面板、拾取和死亡。

11a. ~~**重连，中继侧：rejoin token 保留槽位。**~~ **完成。**
    掉线的连接不再是一次离开。`RelayCore.disconnect`
    （socket 关闭路径，与 `leave` **消息**不同）现在**保留**
    一个非主机 peer 的槽位：peer 留在房间表里、标为 `disconnected`，
    其 rejoin `token` 仍能打开它，带该 token 的 `join`
    收回**同一个** peer id。协议 → **3**：`join` 增加可选 `token`，
    `created`/`joined` 携带 peer 自己的秘密 token，
    且 `peer-drop`/`peer-rejoin` 加入 `peer-leave`，
    好让名册分清"正在重连"与"已离开"。

    **drop/leave 的拆分在适配器层本就存在，只需要被尊重。**
    `relay.mjs` 把 socket 关闭路由到 `disconnect`、
    把 `leave` 消息路由到 `handle` —— 两道门过去都调 `leaveRoom`。
    现在 `disconnect` 保留、`leaveRoom` 释放，
    正是被钉住的测试所要求的全部区别（"drop 不是 leave"）。

    **保持了免费档形状，如本项要求：** 保留的槽位不过是
    既有房间表 peer 上的一个布尔和一个 token
    —— 无 sim、无对局状态、无一个暴雪字节。
    主机仍是例外（v1 无主机迁移）：主机掉线关闭房间，
    一次掉线后无人连着也关闭房间，于是保留槽不会泄漏出
    一个没人在里面的房间。

    **测试：被钉住的"作为陌生人回来"检查翻转成"作为自己回来"**
    —— 3c 立下的纪律，反向用一次。`loopback` 56 → **65**，
    经真实 `RelayCore`（`relay:test` 用真实 socket 跑同一个核心，仍绿）。
    两次注入 —— 一次掉线释放而非保留、
    一次 rejoin 忽略 token —— 各让自己的具名检查变红。
    即便房间满了保留槽也留着（无 token 的闯入者被拒，
    持 token 者回到里面）；错的 token 就只是个陌生人；
    主动 `leave` 仍释放。

    **没有浏览器检查，而且可查清为什么**：没有 `src/game`
    渲染代码改动、客户端大厅**还**不查 token（那是 11a-client），
    且重连需要一次单客户端展示不了的掉线/重入序列。
    中继逻辑由进程内与真实 socket 两条路径覆盖。

11a-client. ~~**客户端收好 token 并在掉线时自动重入。**~~ **完成 ——
    且开发者确认了设计：token **是**按会话的哈希，
    存在 localStorage 里以便熬过标签页重载或崩溃，
    而不只是一次 socket 抖动。** `LanLobby` 现在在
    `created`/`joined` 上保存 `{roomId, token, playerName}`，
    在主动 `leave`/`dispose` 或 `room-closed` 时清掉，
    并在连接掉线时用它重连并收回槽位。
    `reconnectPlan`（[`reconnect.ts`](../../src/net/reconnect.ts)）
    是唯一决策 —— 只在房间仍被**列出**时重入（主机还在）；
    房间消失意味着对局已结束，于是忘掉陈旧会话而非永远重试。

    **让它可测的那次搬动是把传输依赖反转了。**
    `LanLobby` 曾 import `WebSocketTransport`，
    其 `import.meta`/`window` 无法编译成无头套件所跑的 CommonJS
    —— 于是整个大厅都在测试够不到的地方。
    现在大厅接一个传输**工厂**、只 import `type Transport`
    （挪到 [`transportTypes.ts`](../../src/net/transportTypes.ts)，
    好让连类型所在文件里都不带 `import.meta`）。
    一个假传输就能无头驱动整条重连流程 ——
    与让 `RelayCore` 可测的同一个依赖反转，应用到客户端那一半。
    `fdfLan`/`devBoot` 传 `() => new WebSocketTransport()`；
    它们别的都没变。

    **测试里掉出一个真 UX bug。** 重连时 `connect()` 过去把状态
    重置为 "browsing" 并清掉错误 —— 那会在 socket 重开与 rejoin 落地
    之间的一拍里把名册闪没。"界面显示 Reconnecting…"的检查变红，
    逼出了修复（一次重连保持其状态直到 `joined`）。

    **`peer-drop`/`peer-rejoin` 现在被处理**（协议 3，来自 11a）：
    掉线的 peer 留在名册里（"reconnecting"），rejoin 把它治好，
    只有 `peer-leave` 才移除它。

    **无头测过，20 项检查**（[`tools/tests/lobby-test.cjs`](../../tools/tests/lobby-test.cjs)，
    大厅有史以来第一个测试）：join 时存 token、leave 时清除；
    一次掉线用 token 重连并重入；掉进一局已结束的游戏则放弃并忘掉 token；
    仅在浏览时掉线就是一次普通断连；名册处理。
    `sim:test` 412 → **432**。两次注入 —— 掉线后从不重连、
    以及一个不管房间是否仍存在的 `reconnectPlan` ——
    各让自己的具名检查变红。

    **仍未接线：还没有东西强制一次真实掉线，好让主机的
    catch-up（11b）去应答。** 这是客户端那一半；
    重连的玩家重入的是**房间**，
    但只有在主机发来一份完整快照（11b）且客户端据此渲染（10c）
    之后才看到正确的**游戏**状态。浏览器里验证过重排后的大厅
    仍能启动一局双客户端 LAN 对局；掉线/重入往返本身
    就是被推迟的双客户端抓取。

11b. ~~**重连，权威侧：以一份完整快照应答 rejoin。**~~ **完成**，
    且本条目自己的预测（"这是个小的"）成立 —— 但只因为 11a
    已经让回来的 peer 收回**同一个 id**，
    于是 `StartMatch` 交出的入座仍然解析得上、无需重新入座。

    **节奏门属于广播，不属于 catch-up。** 那句话就是整个改动。
    `tickHost` 过去在低于 `SNAPSHOT_INTERVAL` 时提前返回，
    于是一个重连的玩家要等完一个与他无关的 tick
    —— 最多 100 ms 拿着一个在他连接断掉时就停下的世界。
    现在 `due` 门控"给所有人"的循环，而一个 `owed` 集合横切过它：
    一次 catch-up 既不重置节奏时钟、也不推迟下一次广播，
    且它是**寻址**给回来的 peer 而非扇出
    （一个换了名字的广播，会在某个玩家 wifi 一抖时就给整个房间来一次爆发）。

    **`MatchChannel` 长出第三个成员，且是必需而非可选。**
    `onPeerRejoin(peer)` 是对局所需的唯一一条**名册**消息；
    一个悄悄缺了它的通道会让重连玩家盯着一个冻住的世界、
    且没有任何东西会说明原因。`MatchLink` 在构造函数里订阅它，
    与已经对 `onPeerData` 所做的一模一样，
    于是组装 link 的人不可能忘掉 catch-up。
    `LanLobby` 在名册愈合**之后**、从自己的 `peer-rejoin` 分支触发它。

    **"一份完整快照"今天不花代价，而这个词是对日后的承诺。**
    `snapshotFor` 每次都构造整个接收者可见的世界 —— 没有增量 ——
    所以 catch-up 与广播是同一个调用。等 delta 编码到来
    （Open questions："先用 JSON，疼了再上二进制"）时，
    这是唯一必须保持完整的发送点，
    因为对一个接收者从未收到过的世界做 delta 只是噪声。
    检查现在就存在，好让那天是一次失败的测试、而非一次静默回归。

    **测试：`loopback` 65 → 71，`sim:test` 470 → 472**，
    且 loopback 那一组跑在**真实** `RelayCore` 上
    —— 保留的槽、token、同一个 peer id 回来 ——
    因为 `channelFor` 现在路由 `peer-rejoin`，而非测试伪造调用。
    三次注入：旧的提前返回门（四项检查变红 —— catch-up 根本发不出去）、
    从不清空 `owed`（主机在本局余下每 tick 都给那个 peer 重发）、
    以及一个愈合了名册却不告诉对局的大厅（`lobby-test` 里两项变红）。
    11a 的"中继自身不回放任何游戏状态"检查仍然成立、仍然通过
    —— 中继绝不能回放；是**主机**在发。

    **浏览器验证过，而这是整个往返第一次被驱动起来的条目。**
    两个客户端经真实中继，然后把加入方客户端强制离线
    （`agent-browser set offline on`）再恢复。心跳讲出了故事：
    `received` 攀升（34…142），随后线路死掉的三次心跳里
    **冻结在 142**，然后恢复并攀升到 428
    —— **全程 `stale 0, drift 0`，包括重连之后**。
    远端的 drift 0 才是要紧的部分：客户端自己的 sim 在断连期间
    一直跑着，一旦追上，权威的视角与它自己的一致。
    守护进程中途卡过一次、需要 kill PID；那是已知脆弱性，不是发现。

12. ~~**翻转阶段表。**~~ **完成 —— Phase E 关闭**，
    而这次翻转是一次**审计**而非文档改动。
    停止条件的三个分句是对 HEAD 重查的，
    而不是对着声称它们成立的条目：

    - **权威接指令、发出 AoI 过滤的快照，经由一个它不点名的传输。**
      `MatchChannel` 是三个方法；`MatchLink` 不点名任何 socket，
      且 `snapshot.ts` 不 import 传输也不 import 渲染器。
      指令带着中继盖的戳到达，由 `CommandRouter` 对着入座裁定，
      所以一个客户端无法冒充别人。
    - **两个客户端经中继打一局对局。** 收尾时重跑：
      主机与客户端都在 Echo Isles 的 in-game，
      客户端打出 `received 42 → 51 … stale 0, drift 0`，
      同时从载荷绘制它的整个帧。
    - **掉线的客户端重连到正确的完整状态。** 同一次运行，
      客户端被强制离线：计数器在断线期间**冻结在 56**，
      随后恢复并攀升到 **342 —— 全程 `stale 0, drift 0`，
      包括重连之后。** 远端的 drift 0 才是要紧的分句：
      客户端自己的 sim 在断连时一直跑着，
      一旦追上，权威的视角与它自己的一致。

    **审计翻出两件事，都不是表面文章。** 阶段表那一行还带着
    "还没有东西从它渲染"和"还没有东西过线"的尾注
    —— 两者都已假了好几次提交，且都是读者会相信的陈旧句子。
    以及"`dist/` 里没有 `[sync]`"这条不变量按字面并不成立
    （见第 10b 项）；心跳确实被剥掉，divergence 警告没有、也不该被剥掉。

    **仍未完成且刻意不阻塞翻转：** `9b-cmd-shot`，
    一次"一个客户端上发出的指令到达另一端主机"的浏览器抓取。
    那是一次**抓取**、不是工作 —— 路径由经真实 `RelayCore` 的
    `loopback-test` 端到端覆盖 —— 且本阶段不依赖它。
    [Open questions](#open-questions) 里的 v1 设计问题
    （主机输入延迟、NAT 穿透、冷启动）属于下一阶段，不属于这一阶段。

### Phase F —— LAN 收尾清单

Phase E 关闭了架构。剩下的是**产品形态**的：
只有真人做了脚本不会做的事时才会出错的那些东西。
清单随真实流程被驱动而增长 —— 每处断裂是自己的一项，不是一次更大的提交。

1. ~~**中继没有存活检测，于是死房间在游戏列表里闹鬼。**~~ **完成。**
   `relay.mjs` 完全依赖 `ws.on("close")`，那是*容易*的情形。
   一个没关闭就**停止存在**的 peer —— 被强杀的标签页、
   合上的笔记本盖、物理层拔掉的 wifi —— 不发 FIN，
   于是 TCP 在那个 socket 上坐好几分钟，而全程中继都相信 peer 还在：
   **它的房间一直被列着、满着、且加不进去。**
   在游戏列表里实机观察到（见 `f092b75`）。

   **reaping 逻辑从来不是问题，也没被碰。** `rooms.mjs`
   对一次离开本就做对 —— 掉线的非主机在 token 下保留槽，
   掉线的主机关闭房间。心跳的全部职责是让那条路径*触发*：
   按间隔 ping 每个 socket、`terminate()` 任何没回答上一次 ping 的，
   让随之而来的 `close` 跑既有的 `disconnect`。
   `RELAY_HEARTBEAT_MS`（默认 15 s，两次心跳察觉）
   存在是为了让测试能在一秒内看完一次 reaping。
   这也把 [11a](#remaining-work-in-order-2) 的保留槽
   从永久保留变成可回收。

   **它留在 `relay.mjs`，而该文件自己的拆分说明了为什么。**
   存活是关于一条线路的事实，而 `rooms.mjs` 刻意无 socket
   —— 它只知道"这个连接走了"。浏览器完全不需要代码：
   用 pong 回 ping 是 WebSocket 协议自己的职责（RFC 6455 §5.5.3），
   在客户端 API 之下处理，于是连 JS 线程卡住的页面都够得到
   —— 这正是所画的区别，因为它够不到的是一个已经消失的页面。

   **测试：`relay:test` 88 → 92，经真实 socket**
   —— 这个 bug 在进程内不存在。死 peer 由
   `ws._socket.pause()` 模拟：客户端停止*读字节*，
   于是 ping 帧永不被解析、永不被回答，
   而从 Node 一侧看连接仍完全开着。
   没有 FIN、没有 close、没有 error —— 这是让故障现形的唯一办法。
   两次注入：一次空函数体的 sweep（原始的 bug
   —— "reaped and delisted" 变红），
   以及一次每拍 terminate 所有 socket 的（三项变红，
   含 "a live client is not terminated"），
   这正是本节"活观察者"那一半存在的全部原因。

   **在真实浏览器里驱动过，并纠正了一个值得记下的假设。**
   一个 Chrome socket 撑过**十次心跳**仍开着、仍被服务
   —— 真实浏览器确实会不请自答 pong。
   但 **`agent-browser set offline on` 并不是切断线路**：
   开着它，页面的 `readyState` 仍是 `1`、socket 仍回 ping，
   房间正确地保持被列出。它压住的是数据，不是连接。
   所以 11b 的重连工作跑的是一条*安静*的管道、
   而非一条被切断的，而一台机器上浏览器真正造不出的无 FIN 情形
   （杀掉进程会在 OS 层关掉它的 socket）
   恰好就是 `_socket.pause()` 覆盖的情形。
   标签页重载仍会立即被 reaping，一如既往。

2. ~~**驱动整条真实流程，两个窗口。**~~ **已驱动，且到对局为止都可用。**
   Main menu → Local Area Network → Create Game → 地图列表 →
   Echo Isles → Create → 第二个窗口看到 `Player's Game 1/2` →
   select → 摘要窗格从**它自己的**安装填充 → Join →
   两份名册都读 `Player (host)` / `Player`，2/2 → Start →
   **两个窗口在同一局对局里**。掉出两处断裂，各是自己的一项：
   开局镜头（3，已修）与快照管道（4，未关闭）。

   有一件**不是**产品 bug 的事，因为它花了二十分钟所以记下：
   游戏列表显示了一个满的、加不进去的 `dev-lan 2/2`。
   它是真的，而且是*我的* —— 早先会话遗留的
   `agent-browser` 守护进程，仍持有两个活页面、
   它们重连到中继并重新开了房。它们的 socket 回 ping，
   于是第 1 项的心跳正确地没去动那个房间。
   **在大厅里，一个你忘了还开着的浏览器留下的活房间，
   与一个死房间无从区分。** 读游戏列表前先杀掉陈旧守护进程。

3. ~~**两个玩家的镜头都开在最后一个座位的基地上。**~~ **已修。**
   主机每局开局都看着一座空的敌方岛屿，
   而自己的城镇大厅在镜头之外；客户端因为恰好是最后一个座位、
   靠运气拿到了正确视角。单人模式里也复现了，
   这正证明了它根本不是 LAN bug。

   **原因是 7b 自己的机制被用于它不适合的东西。**
   blizzard.j 在每次对战开局为每个玩家调一次
   `SetCameraPositionForPlayer(p, x, y)`，
   而那个 BJ 是一个 `GetLocalPlayer` 门。
   自 7b 起这样的门按接收者重新求值一次 —— 正确，且是全部意义
   —— 而额外各遍对**世界**写入被消音。
   镜头移动不是世界写入，于是它过去了：
   每个座位一遍，每遍移动这台机器上实际存在的唯一一个镜头，
   最后一个赢。是实机探出来的而非推理出来的：
   单人启动上 `SetCameraPosition -5448,3322 viewer=0 local=0`
   然后 `SetCameraPosition 4936,3322 viewer=1 local=0`。

   **`Runtime.localViewHooks` 是修复，且它是世界写入消音的孪生。**
   写**这台机器前这个人眼前的视图**的钩子
   —— 镜头一族、过场滤镜、信箱边、用户控制、一次 ping
   —— 在额外各遍里也被拒绝，且理由更锋利：
   那一遍是在*以一个并不坐在这里的人*的身份求值，
   而屏幕只有一个。**静默**拒绝，与世界写入不同：
   门里的世界写入是地图在破坏暴雪的契约、配得上控制台那一行，
   而门里的镜头移动是契约正在被遵守
   —— 呈现正是那个门存在的意义 ——
   唯一错的是信封上的地址。

   **由渲染器具名、计算得出而非转录**，
   与 `worldWritingHookNames` 完全一样：
   `MapViewerScene.localViewHooks()` 现在是自己的工厂、
   被 spread 进 `textHooks`，而它的 `Object.keys` **就是**拒绝名单，
   所以不会与它所描述的表产生偏差。只有**写入者**搬了。
   镜头**读者**（`cameraField`、`cameraTarget`、`cameraEye`、
   `cameraBounds`）刻意留下：一个被消音的读者在按接收者的那一遍里
   会走不同的**分支**而非跳过一张画面，
   而"这台机器的镜头指向哪"无论正在为谁求值都是同一个事实。

   **测试：`jass:test` audience 20 → 23。**
   一个点名别的座位的门现在在这里什么都不移动；
   主机自己那一遍仍移动镜头（把主机**以被点名玩家**的身份入座
   —— 没有这一半，修复可以是"从不移动镜头"并照样通过）；
   而一次**未设门**的移动仍会落地，
   于是"被分类"不能悄悄变成"被禁用"。
   注入 —— 消音把钩子放行而非打桩 ——
   让第一项变红、另两项保持绿，正是那个 bug 本身。

   **浏览器里验证过，两条路径，且手上有 before 截图。**
   Echo Isles 单人、槽位 0：之前是一座空岛；
   之后是城镇大厅和五个农民。然后真实双窗口 LAN 流程端到端：
   主机在自己的基地、客户端在自己的基地，在同一局对局里。
   渲染器那一半（它确实声明了那个集合）仅浏览器验证
   —— `mapViewer` 无法无头加载 —— 这点如实说明而非粉饰。

4. ~~**真实大厅对局里的客户端没收到任何快照。**~~ **已修。**
   94 次心跳里主机 `sent 685`、客户端 `received 0`，
   两个窗口其他方面都好、都欢快地模拟着。

   **是菜单关掉了对局的 socket。**
   `startGame`（[`main.ts`](../../src/main.ts)）进来时 dispose 掉 glue，
   LAN 界面自己的 `dispose` 关掉了它造的 `LanLobby`
   —— 而 `LanLobby` **正是**对局的 `MatchChannel`。
   于是线路在 `attachMatchLink` 把 link 接上去之前一拍被拆。
   主机的计数器仍在涨，因为 `MatchLink.tickHost`
   数的是它交给通道的东西，而 `LanLobby.send`
   在 transport 为 null 时会一声不吭地丢掉消息。
   **两个静默的计数器对同一个谎达成一致**：
   `sent 685` 和 `received 0` 是同一事实从两端看到的。

   harness 为什么没抓到：`devBoot` 的 LAN 启动不挂载 glue 界面，
   于是 `glue.dispose()` 没东西可 dispose、它的大厅活了下来。
   那份已提交的双客户端启动**不**与生产共用的，
   恰恰就是出事的那样东西。

   **这是所有权问题，不是顺序问题。** 任何重排都不安全
   —— `attachMatchLink` 必须在它要快照的世界存在之后，
   而那在菜单消失之后。所以 `LanLobby` 现在有两条命、
   并说明自己处在哪一条：`handOff()` 把所有权移给对局，
   `dispose()`（界面调的那个）在它之后变成 no-op，
   而 `close()` 才是真正结束线路的东西。
   `fdfLan` 在交出 link 的那一刻调 `handOff()`
   —— 并在同一口气里丢掉自己的 `onChange`/`onStart`，
   因为卸载之后到达的名册变化会渲染进一个死界面。
   `MatchChannel` 增加了可选的 `close?()`，
   `LanLobby` 结构上满足它，于是交接仍只花一次赋值、无新 API。
   `main.ts` 持有活 link 并在 `exitToMenu` 里关掉它
   —— 线路归对局所有，所以离开对局才是结束它的动作。

   **测试：`sim:test` 489 → 494**（[`lobby-test.cjs`](../../tools/tests/lobby-test.cjs)）。
   交接之后界面的 `dispose` 让 transport 保持连接且仍在发送；
   `close()` 结束它；以及 —— 阻止修复变成
   "dispose 从不关任何东西"的对照检查 ——
   一个从未交接过的界面仍会关掉自己的线路。
   一次注入（所有权守卫反过来）让三项全红。

   **浏览器里验证过，完整双窗口流程。**
   主机 `sent 1731` / 客户端 `received 1731`，
   `stale 0` —— 精确相等，不只是一个都在涨的数字。
   然后一条真实指令：客户端框选它的五个农民并右键一个目的地，
   它们**在客户端自己的视图里**（那是从载荷绘制的）走了过去
   —— 于是指令穿过到了主机、主机应用了它、
   结果又从管道回来了。最后 End Game：房间从中继上消失，
   那是改动另一半（`close()`）在干它的活。


5. ~~**一次移动指令后本地 sim 与权威漂移。**~~ **已修 —— 而修的是
   探测器，因为那漂移从来不是 bug。** 一条普通移动指令把客户端的日志
   从静默变成**每 tick 13 条发现**，而读它们正是定案之处：

   ```
   unit 107.order:  local "harvest"                vs authority "return"
   unit 107.worker: local {…,"carryLumber":0}      vs authority {…,"carryLumber":10}
   unit 109.x:      local 4992                     vs authority 5152
   ```

   那两个世界并不是在物理上意见不合，它们**跑的是不同的对局**。
   一个客户端的本地 sim 是只喂了它**自己**输入的、未修正的预测：
   该玩家的指令一发出它立刻应用，权威一个往返之后才应用，
   而且它根本听不到别人的任何指令。从第一条指令起，
   每一处差异都由缺失的输入解释，把它报出来就是
   每个移动单位每 tick 一次误报 —— 把本要紧的那一行淹掉。

   **所以比较现在陈述自己的前提，前提破了就停。** 每份快照携带
   `commands` —— `Authority.applied`，即该世界已接受的指令数 ——
   而 `MatchLink.compare` 只在**两侧**都是 0 时做 diff。
   权威那一半不是可选的，也不能用一个本地标志替代：
   一个什么都没发过的客户端没有别的办法得知**主机**玩家发过，
   而它自己的单位会继续干净地比较、共享的野怪却悄悄分道扬镳。
   当两股流分开时它说一次
   （`[sync] divergence checking stopped…`）而非陷入静默，
   因为一个安静的探测器读起来像"探测器什么都没发现"，
   那是舒服的读法、也是错的读法。

   **剩下那个窗口才是有价值的**，不是安慰奖：
   开局、在任何输入之前，恰是种下、RNG、地图脚本或单位摆放的
   desync 会现形之处 —— 真 bug，且是它唯一可能抓到它们的窗口。
   没有损失任何可探测之物：输入分开之后，
   探测器从来就没有信息去区分 desync 与一局不同的对局。

   **测试：`relay:test` 92 → 100。** 两个世界都还纯净时
   一处真实差异仍会被发现（于是门是门，而非 diff 悄悄坏掉）；
   我们自己的指令结束它；以及 —— 一个只有本地标志会失败的检查
   —— 一个被下过指令的**权威**也结束它，
   尽管这个客户端什么都没发过，计数随快照同行。
   两次注入，条件的每一半各一次，各让自己的检查变红。
   **浏览器里验证**：在曾让日志每 tick 打 13 条发现的同一条移动指令后，
   客户端把通知打印**一次**，`drift` 保持 **0**。

   仍未关闭，且现在能与噪声分开：**客户端的本地 sim 何时拆掉？**
   序列 B 称它"一个刻意的临时状态 —— 日志安静后就把本地 sim 拆掉"。
   日志现在可以安静了，但那是因为比较被限定了范围，
   不是因为两个 sim 一致；它们由构造不可能一致。那个决定属于开发者。

6. ~~**主机结束游戏时客户端什么都没被告知。**~~ **已修。**
   v1 没有主机迁移，所以主机离开**就是**对局结束 ——
   而中继恰好说一次，用 `room-closed`。没有人在听：
   `LanLobby` 把它变成一个错误字符串、给一个自对局开始就已卸载的
   LAN 界面，于是客户端继续模拟一个再没人拥有的世界，
   对着一条再也不会说话的线路。

   `LanLobby.onRoomClosed` 现在在房间状态落定之后触发，
   `MatchChannel` 要求它（与 `onPeerRejoin` 被要求同一理由
   —— 一个悄悄缺了它的通道会把玩家晾在那儿、
   屏幕上没有任何东西说明为什么），
   而 `main.ts` 把它路由到一个冻结世界的模态框。

   **文字是游戏自己的**，经渲染器已在加载的
   `GetLocalizedString` 表从 `UI\FrameDef\GlobalStrings.fdf` 读出：
   `GAMEOVER_GAME_OVER`（"Game over."）、
   `GAMEOVER_DISCONNECTED`（"You were disconnected."）
   和 `GAMEOVER_QUIT_GAME` —— 后者的 `|CFFFFFFFF…|R`
   代码标出快捷键字母、会被剥掉，因为我们渲染文本而非解析它。
   代码里的英文面值只是表没加载时的兜底；
   本地化安装说它自己该说的。

   **测试：`sim:test` 494 → 496** —— 对局被连同原因告知，
   且只在大厅停止声称自己仍在房间里之后；
   rejoin token 被忘掉，因为没什么可回来的了。
   注入（通知被丢掉）让第一项变红。
   **浏览器里验证**：主机选了 End Game，
   客户端屏幕在对话框下冻住，其按钮把它送回主菜单。

   **后来被真正的结局取代。** 手搭的 CSS 模态框
   （"Game over. / You were disconnected."）没了。
   对一个仍在对局里的玩家，主机离开是**对手离开**，
   Blizzard.j 用 `MeleeVictoryDialogBJ` 应答
   —— 认输的 Computer+ 玩家所产生的那个界面 ——
   于是 `showMatchOver` 完全按该函数构造那个对话框
   （"%s has left the game."、"%s was victorious."、
   **Victory!** / Continue Game / Quit Game、`QuestCompleted` 音效）
   并交给其他每种结局所用的同一个 FDF `GameDialog`。
   它不冻结世界。观察者改为得到 `GameOverDialogBJ`
   （"Game over." / OK），而一个已经结束该玩家游戏的界面
   —— 片刻前转发过来的战败 —— 保持立着。

7. ~~**败者从没被告知自己输了。**~~ **已修。** 停止条件说
   "把一局打到自然终局"，于是就打到了：主机让五个农民穿过
   Echo Isles 夷平了客户端的 Great Hall。主机拿到真正的
   **Victory!** 界面和日志行 "Player 2 was defeated.
   Player 1 was victorious."。客户端看着自己的基地化为瓦砾
   —— 快照这点做对了 —— **然后接着玩。**
   没有战败界面，HUD 仍读 `5/10` 人口，103 单位对主机的 102。

   **因为裁定是从错的世界算出来的。** 对战胜利/战败界面是
   一个普通 JASS `dialog`，而每台机器都跑地图脚本。
   blizzard.j 的战败检查由其脚本能看见的世界里的单位
   DEATH 事件触发 —— 而客户端的世界从不收到主机的指令，
   于是夷平大厅的那支军队在那儿从未移动、大厅从未在本地死过、
   检查从未跑过。同时主机的脚本升起了一个寻址给玩家 1 的对话框，
   主机正确地没显示它（它只渲染对自己座位可见的对话框）。
   裁定恰好存在于一台机器上、谁也没到达。

   **所以结局过线。** `DialogMessage` 是游戏通道的新成员：
   主机把脚本为"不坐在这里"的玩家升起的任何对话框，
   按该玩家的 peer 寻址、每个 `handleId:revision` 转发一次。
   客户端把它重建为自己脚本本会产出的同一个 `DialogObj`，
   于是 `GameDialog` 用游戏自己的 `ScriptDialog.fdf` 与
   `GlobalStrings.fdf` 渲染真正的界面。

   **刻意单向。** 对话框按钮的两种行为都属于**引擎**且都是本地的
   —— 任何点击关掉它、退出按钮离开对局 ——
   所以没什么需要传回来，客户端自己的 UI 应答自己的按钮。
   这也意味着这不是一个通用的对话框转发功能：
   它携带消息和按钮，而一个想把点击路由回主机的地图脚本
   仍然做不到。这里说明，免得日后才发现。

   **测试：`relay:test` 100 → 107。** 败者以游戏自己的措辞被告知，
   且结束对局的按钮随之而来；房间里的**第三个**玩家
   不会拿到败者的界面；对主机自己座位或电脑槽的裁定
   会报告"没发到任何地方"，好让调用方对一个未入座的 peer
   重试而非一笔勾销。**写它时踩到两个坑，都值得记下。**
   旁观者检查最先问的是**主机**是否收到了自己的广播
   —— 那什么也证明不了，因为中继从不把消息回显给发送者，
   而广播注入大摇大摆地从它旁边走过；
   它需要一个真正的第三 peer，而 `room()` 上限为二，
   于是第三次 `join` 被当成满房拒绝、以最无聊的理由什么都没收到。
   还有"主机自己的座位不被转发给自己"的检查第一次跑就红：
   `sendDialog` 的注释声称有那个跳过、代码里没有。

   **浏览器里端到端验证，两次** —— 一次看断裂、一次看修好。
   两次同一场景：主机夷平客户端的大厅。
   现在客户端在游戏自己的界面里得到
   "You failed to achieve victory."，其 Quit Game 按钮离开对局。

8. ~~**一个客户端离开对局让中继**崩溃** —— 整个进程，
   连同它上面每个房间。**~~ **已修。**
   第 7 项确认后几秒发现：客户端点了 Quit Game，
   `server/rooms.mjs` 从连接处理器里抛出
   `Cannot read properties of null (reading 'send')` 并结束了进程。

   `case "relay"` 做的是 `if (target) target.conn.send(out)`。
   一个掉线后槽位被**保留**的 peer 按设计有 `peer.conn = null`
   —— 11a 把它留在房间表里好让 token 收回座位 ——
   而主机继续以 10 Hz 给那个 peer 寻址发快照。
   **文件里其他每个发送点都已经守卫 `p.conn`；**
   这一处比保留槽更老，没人回来过它。
   一个玩家选 Quit Game 结束了所有人的游戏、
   在中继托管的每个房间上。

   **静默是修复，不是队列。** 那个 peer 离开期间错过的是一串
   下一份一构造出来就过期的快照，而 rejoin 已经由一份不按节奏的
   **完整**快照应答（11b）—— 所以它一回来缺口就自愈。
   做缓冲会让中继持有对局状态，那正是它绝不能做的一件事。

   **测试：`relay:test` 107 → 110，经真实 socket**，
   因为故障是一个死掉的**服务器**、进程内没有任何东西能展示它。
   检查不是关于那条消息：而是中继之后仍在应答、
   以及房间和它的保留槽仍在那里。
   注入 —— 原本未守卫的解引用 —— 让这两项变红而非中止运行，
   因为发问的那个 poll 是有守卫的（见坑清单）。

**一条比看上去更值钱的 harness 注记：** 要打到自然终局，
**从开发面板生成英雄**，而不是让起始工人行军。
开发者是在我花了两趟看五个农民被农民分心之后指出这点的
   —— 一次工人 rush 要几分钟、老因反击丢掉攻击指令，
   而且两次都没能把大厅夷平。英雄一人一下点击、
   打得够狠能快速结束，让胜利/战败成为便宜可测之事而非一次远征。

### Phase G —— 终场哨响后的线路

1. ~~**一局结束的对局还在为一条没人需要的线路付费。**~~ **完成。**
   开发者的规则：**游戏一结束就甩开中继 —— 胜利/战败界面升起的那一刻。**
   此后每个玩家都有自己独立的世界状态、且它不再要紧，
   因为游戏正式结束了。Warcraft III 就是这么表现的。

   **信号是暴雪自己的，而且不是对话框。**
   以"出现了一个对话框"为键，会在地图第一次升起任务弹窗时
   把玩家从线路上摘掉。从真实的 `Scripts\Blizzard.j`
   （War3Patch.mpq）读出：`CustomVictoryBJ` 和 `CustomDefeatBJ`
   都在显示任何东西**之前**调
   `RemovePlayer(whichPlayer, PLAYER_GAME_RESULT_*)`，
   而 `MeleeDoDefeat` 经 `RemovePlayerPreserveUnitsBJ` 到达它。
   于是 `RemovePlayer` 每局每玩家恰好触发一次、
   在结果被裁定的那一刻。它过去是个返回 null 的桩；
   现在是钩子 `playerGameOver`。

   **一次 DEFEAT 结束一个玩家的游戏；其他任何结果结束
   整局对局 —— 而只有第二类甩开线路。**
   那是开发者对本项第一刀的纠正，也是整条规则：
   三方里一个战败的玩家仍在看别人的对局，
   挂断他等于把它拿走。他们保留线路，
   他们的 "Continue Game" 仍意味着点什么。

   所以 result 实参**是要读的**，这使它正落在曾弄坏
   `mapcontrol` 的那次数错的路径上。它是从文件里取的、
   不是凭记忆 —— `Scripts\common.j`，
   在 War3.mpq 和 War3x.mpq **两者**里都核对过、且一致：

   ```
   constant playergameresult PLAYER_GAME_RESULT_VICTORY = ConvertPlayerGameResult(0)
   constant playergameresult PLAYER_GAME_RESULT_DEFEAT  = ConvertPlayerGameResult(1)
   constant playergameresult PLAYER_GAME_RESULT_TIE     = ConvertPlayerGameResult(2)
   constant playergameresult PLAYER_GAME_RESULT_NEUTRAL = ConvertPlayerGameResult(3)
   ```

   测试写成**"除 defeat 以外的一切"**而非"等于 victory"，
   这不是抠字眼：一次 TIE 或中性的 game-over
   同样最终地结束对局，只匹配 victory 会在那样一次之后
   让线路永远挂着。

   **有两件事必须做对，而从这句指示里都不显然：**

   - **先转发，再挂断。** 主机在脚本调用*期间*从 `RemovePlayer`
     得知结果，但它欠败者一个界面（F7），
     而那要稍后在逐帧的对话框转发里才发出。
     在钩子里关闭会在欠败者解释的同一帧拆掉 socket。
     所以钩子只**记录**，关闭发生在转发循环之后。
   - **一局已结束的对局不该同时又算断连。** 主机挂断会关闭房间，
     于是每个客户端马上要收到 `room-closed`
     —— 而 F6 会把它变成一个完好的 Victory 界面之上的
     "You were disconnected."。`showMatchOver` 现在在本机对局
     已正常结束后提前返回。那是关于一条再没人需要的线路的消息，
     不是关于对局的消息。

   **客户端用不了同一个信号，于是权威盖戳。** 客户端自己的脚本
   从不跑战败检查（那正是 F7 的全部），
   所以 `RemovePlayer` 在那儿从不触发。
   `DialogMessage` 长出 `over?: boolean` ——
   主机在转发给它刚见到游戏结束的那个座位的对话框上设它
   —— 而客户端据此挂断，而非仅凭一个对话框到达。

   **第一刀带着的"战败的主机结束所有人的对局"隐患没了**，
   而且是作为后果消失、不是靠第二次补丁：
   战败的主机是一次 DEFEAT，于是不再裁定任何事，
   主机继续为还在玩的人托管。

   **在超过两个真人的游戏里仍剩下的：** 一个早早出局的玩家
   保留线路并继续观看，这是对的 —— 但对局最终结束时
   他们得到的是 `room-closed` 而非一个界面，
   于是看到 "Game over. / You were disconnected." 而不是结果。
   诚实，因为他们的线路确实刚刚断了，标题至少是对的。
   等有第三个座位可测时，值得给一个真正的结局。

   **测试：`relay:test` 110 → 114，`jass:test` audience 23 → 25。**
   一个普通对话框不带结局、裁定带（于是戳就是戳，
   而非"每个被转发的对话框"）；结束对局关闭通道；
   且 `RemovePlayer` 报告**玩家和原始结果索引两者**，
   那是阻止枚举悄悄腐烂的检查。两次注入
   —— 不关闭的 `endMatch`，以及把每个结果都报成 victory 的 native
   —— 各让自己的具名检查变红，而第二个正是 `mapcontrol` 的失败模式。

   **浏览器里验证，整条流程，并在 defeat/victory 拆分后重跑。**
   主机夷平客户端的大厅：主机拿到 Victory!，
   **败者仍拿到 "You failed to achieve victory."**
   —— 于是"先转发再挂断"的顺序守住了 ——
   界面出现的那一刻房间就**从中继上消失**，
   战败界面上没有叠着 "You were disconnected."，
   且客户端的 `[sync]` 计数器**冻结在 `received 1519`** 并保持不动。

   最后一跑回答了拆分提出、而单看代码答不了的问题：
   blizzard.j 在**同一次脚本遍**里宣告战败和胜利，
   于是帧的转发循环跑时 `matchDecided` 已经为 true，
   败者的界面带着 final 戳发出。
   倘若 victory 晚一个 tick 落地，
   败者就会拿着一个未盖戳的对话框、
   随后又被在上面递来一条断连通知。
   它没有，而且现在是实测而非假定。

   **随后又在浏览器里驱动了 —— 拆分所为之存在的那种情形。**
   **Lost Temple** 上四个座位：两个真人和两个电脑，
   主机让三个英雄开进客户端基地并夷平它。
   主机日志读 **"Player 2 was defeated." 且别无其他**
   —— 没有胜利，因为两个电脑还站着 ——
   而必须成立的三件事是：

   - **房间仍被列**在中继上：没人挂断；
   - 客户端的 `[sync]` 计数器仍在**攀升**
     （`received 2692 → 2701 → 2709`）：
     它的线路活着、仍被交付着世界；
   - 客户端显示 **"You failed to achieve victory."**
     且无断连通知。

   拆分之前三者都会是假的：任何 `RemovePlayer` 都裁定对局，
   于是一个玩家的战败会把两个还在打的电脑脚下的房间拆掉。

   **一处对照 Blizzard 核实而非想当然的细节。**
   战败玩家的对话框只提供 *Quit Game*，
   没有 "Continue Observing" —— 而那是忠实、不是缺失：
   `MeleeDefeatDialogBJ` 只在
   `if (not bj_meleeGameOver and IsMapFlagSet(MAP_OBSERVERS_ON_DEATH))`
   时加那个按钮，而默认对战游戏里 observers-on-death 是关的
   （该标志自议题 #296 起由大厅的
   Observers → "Observers on Defeat" 种进 `Runtime.mapFlags`；
   选了它按钮就在）。
   所以默认规则下，战败后线路保持活着是为**其他**玩家
   —— 主机必须继续托管 —— 而非为败者的观战。

   **仍未驱动：** 一个早早战败的玩家在对局*最终*结束时看到什么。
   他们会得到 `room-closed` 而非结果界面（见上）。
   1v1 结局已验证；这一项还需要把两个电脑也杀掉。

2. **`?maps=` 接名字，而不只是数量 —— 因为 harness 到不了
   被要求测的那张地图。** `?maps=8` 从装有几百张的安装里
   抽前 N 张，于是"在 Lost Temple 上测它"不可达：
   Lost Temple 排在二十张上限之外。
   那正是 `?maps=N` 本身被发明出来要补的缺口、往里一层
   —— 一个到不了被要求测的**地图**的 harness，
   会像到不了某个界面的 harness 一样，把它报错。

   `?dev&maps=LostTemple,EchoIsles` 现在恰好挂载这两张并显示菜单，
   按 `?map=` 本就用的方式匹配名字（不区分大小写的子串，
   两个版本都发行同一张时《冰封王座》优先）。
   一个数字仍表示数量；上限对两者仍适用，
   因为无论哪种，取文件都是慢的那部分。
   与其余启动一样仅 `import.meta.env.DEV`。

   是硬撞出来的：两趟跑在了 Adrenaline 上，
   一张树木茂密的 4 人地图，英雄走哪儿都要几分钟、
   找基地始终没找完。

3. **六 bug 复现会话。** 开发者的实机双窗口 playtest 报了六个 bug；
   在修任何一个之前，一次脚本化双窗口会话
   （`?dev&map=EchoIsles&lan=host` / `lan=join`，全新中继）
   复现了它能复现的，并把每个机制钉在代码里。
   按 bug 逐一看实际所见 —— 含对报告的修正：

   - **Bug 4（客户端训练出的单位出来是主机所有）—— 已复现，
     而根因不是 id 碰撞。** 客户端从它的 Great Hall 训了一个农民；
     农民出来带着红色 "Player 1" tooltip、红色选中圈、
     和客户端上**空的**命令卡 —— 且**主机**的人口从 5/12 爬到
     6/12、工人数 5 → 6，于是错所有权在权威上是真的，
     不是呈现假象。机制：`world.trainCompletions` 不带 owner
     （`src/sim/world.ts:1317`，在 `:2600` 推入），
     而渲染器的 drain 把每个训练出的单位生成成
     `this.spawnUnit(d, sx, sy, this.localPlayer, ...)`
     （`src/render/mapViewer.ts:5830`）。
     单人里无害，那里只有本地玩家会训练；
     在应用客户端指令的主机上，它把客户端的单位交给主机。
     **方案 2 修不了这个** —— 主机的 drain 就是 bug；
     事件必须携带（或 drain 必须经 `buildingId` 推导）建筑的所有者。
     一个实机观察到的后果：主机所有的那个孪生体随后站在
     客户端基地里、给**主机**提供那里的实时视野 —— 一次情报泄露。
   - **Bug 6（客户端造的建筑只有一个 ubersplat）—— 已复现。**
     客户端放了一座 Orc Burrow（扣了 160g/40w，
     本地人口上限完工时 10 → 20）；60+ 秒后那个点位在客户端上
     显示地面贴花和一条漂浮血条、**没有模型**，
     而它的农民在旁边闲置。点/模型的分岔在这里也现形了：
     客户端小地图画出载荷里的每个单位
     （`dotsFromSnapshot`，以主机 id 为键），
     而一个模型需要该 id 下有一条渲染 `Entry`
     —— 而条目只由本地 sim 自己的生成创建
     （`mapViewer` 从不遍历快照单位；grep 确认）。
     一个没有本地条目的主机 id 是没有身体的点；
     一个在主机上 id 另有所指的本地条目，
     则是一具对自己撒谎的身体。
     那正是 2c 缺失的路径，一字不差。
   - **Bug 1（客户端看不见主机）—— 带一条保留意见地复现了。**
     一个客户端农民开进主机基地、站在空草地上：
     没有 Town Hall、没有农民、什么都没有 ——
     而附近一只中立野怪**确实**画了出来，
     于是 AoI 线路本身是在交付的。
     保留意见：当时是夜间、农民的夜视很短，
     且客户端小地图随后确实显示了主机的矿和一个红点作为已探索
     —— 所以"完全看不见"可能是"载荷从未包含报告所期望的东西"，
     而非"什么都不发"。按计划：等 2b 之后 id 不再可能分岔时
     再把它钉死。
   - **Bug 2（主机必须保持焦点）—— 在这个 harness 里
     不复现，而这本身就是发现。** 两个 agent-browser 窗口都未被节流：
     两个窗口都没聚焦时，主机保持稳定的约 10 Hz 快照节奏
     （16 s 实测发出 137 份）。这个 bug 需要真实、可见、
     可遮挡的 Chrome 窗口。机制在代码里无论如何已确认：
     主机的固定时间步 sim **只**由渲染循环的
     `requestAnimationFrame` 泵动
     （`src/render/mapViewer.ts:5771`，循环在 `:6091`），
     Chrome 会把隐藏/被遮挡窗口的它节流到约 0
     —— 而 `MAX_STEPS_PER_FRAME` 随后在重新聚焦时
     **丢弃**累积的积压（`:5777`），于是丢掉的时间永远丢了。
     移动的影子是另一半，已确认：`updateShadowBatch`
     遍历客户端的**本地** `world.units`
     （`src/render/mapViewer.ts:6274`），
     而模型从快照绘制 —— 影子按客户端自己的预测动，
     模型却在等不来的快照。**任何修复都必须用真实可见窗口验证，
     而不是这个 harness。**
   - **Bug 3（抖动）—— 推迟，线路测得健康。**
     快照以稳定约 10 Hz 到达、`stale 0`；
     位置照原样渲染、无插值（按设计，"v1 不做"）。
     与 10 Hz 形状的步进一致；按计划等世界步进且 id 稳定后
     才正经判定。
   - **Bug 5（大法师穿着祭坛的模型）—— 未逐字重现**；
     它需要主机和客户端把相撞的 id 分给不同单位种类，
     而这次会话轻量玩法没对上。
     这一族由 bugs 4/6 结构性演示：
     位置/数值来自主机快照中某个 id 之下，
     模型/身份来自客户端本地条目中同一个数字、
     却另有所指。

   为 2d 又记下两个事实：客户端的 HUD 资源是它自己的预测
   （其金币因本地 sim 采矿持续上涨，而主机的账不同），
   且一个客户端本地 sim 的死亡会移动它的人口/单位计数
   （它第一个农民在两个 sim 上都死于野怪营地，
   客户端 HUD 读的是本地那份）。
   客户端一停止步进，两者就冻结或撒谎
   —— 快照必须携带接收者的钱袋。

4. **权威不再随 Chrome 停掉渲染循环而停（playtest bug 2）。**
   整个游戏过去只在 rAF 帧内推进
   （`advanceSim` 那个块曾内联在 `mapViewer.start()` 里），
   而 Chrome 对隐藏或被遮挡窗口会彻底停掉 rAF。
   一台机器上两个窗口意味着主机通常是被盖住的那个
   —— 于量是权威冻结、每个客户端停止接收，
   且 `MAX_STEPS_PER_FRAME` 在重新聚焦时丢掉积压，
   于是丢掉的时间永远丢了。
   开发者观察到的"客户端移动只在**主机**窗口聚焦时才生效"
   正是这个，而移动的影子是客户端自己的
   `updateShadowBatch` 读它的**本地** sim、模型却在等快照。

   **修复是一个专用 Worker 时钟。** 后台标签页里的页面计时器
   被钳制（约 1 Hz，密集节流下更糟）；
   专用 Worker 的不被钳制。`startBackgroundPump` 在对局
   `networked` 的第一帧起一个（单人保留浏览器天然的
   "隐藏标签 = 暂停游戏"），每 50 ms 发一次；
   处理器在 rAF 活着时退下（`lastFrameAt` 在 200 ms 内），
   否则驱动两件事：

   - **`advanceSim(now)`** —— 固定时间步块被抽出，
     现在持有两个驱动**共享**的自己的时钟（`simLast`），
     于是无论哪个下一个跑，只推进另一个尚未花掉的时间。
     Sim、指令、视野、快照发出 —— `rts.tick` 的全部。
   - **`drainWorldSpawns(world)`** —— 会**创建**世界状态的 drain
     （训练出的单位、召唤、脚本生成、倒下树木的视线），
     从渲染循环里拆出来，因为 sim 不持有模型：
     渲染器的 `spawnUnit` 才是造出训练单位记录的东西，
     在它跑之前没有快照能携带那个单位。
     装饰性 drain（特效、法术音效、物品美术）仍只按帧
     —— 它们打扮的是一个没人在看的窗口，
     重新聚焦时晚点冲刷无害，而缺一个**单位**不无害。
     每个队列都是 drain-once，于是帧和泵都能调同一份代码，
     谁先跑谁找到活。

   **浏览器里做了 A/B，且有真正的红色基线。**
   harness 无法遮挡一个无头窗口，于是遮挡由在对局中途
   于主机上求值 `window.requestAnimationFrame = () => 0` 模拟
   —— 帧循环经该调用排自己的后继，
   所以这正像遮挡一样把它停下。
   **修复前**构建（`git stash`，全新窗口）：
   客户端的 `[sync] received` 冻结在 90，
   30 s 内三次采样一直冻结。
   **修复后**构建（stash pop，全新窗口）：
   主机渲染循环已死的情况下 received 以完整 10 Hz
   从 110 攀升到 357 —— 且客户端在该状态期间训练的一个农民
   完成了训练**并且生成了**
   （客户端快照绘制的视图里 103 → 104 单位），
   那只有泵的 `drainWorldSpawns` 做得到。
   诚实的边界：模拟杀掉 rAF，那是遮挡的主导效果但不是全部
   （真实后台化还会钳制页面计时器 —— 这正是时钟放在 Worker 里、
   那个标准豁免的原因）；桌面上两个真正可见窗口的情形
   仍需开发者的眼睛。计数器动过并声明：
   `grep -c simWorld src/render/mapViewer.ts` 32 → 33
   —— 唯一新增的一处是泵把世界交给帧所用的同一份 drain 代码，
   是一个驱动而非新的绘制表面。

5. **一个训练出的单位属于训练者的所有者（playtest bug 4）。**
   sim 的 `trainCompletions` 事件不带 owner，
   渲染器的 drain 用 `this.localPlayer` 补上这个空缺
   —— 单人里对，那里只有本地玩家训练；
   在完成一个**远程**玩家训练的 LAN 主机上错：
   客户端训的每个农民出来都是主机所有、吃主机的人口、
   在客户端上带着空命令卡不可指挥地坐着，
   并站在客户端基地里把实时视野泄露给主机。

   owner 在完工时**捕获到事件上**（`world.ts` 的
   `tickBuildings`），而非在 drain 时重读
   —— 单位属于工作完成时拥有那座建筑的人。
   drain 用 `t.owner`/`teamOf(t.owner)` 生成，
   且"单位就绪"语音现在像研究提示音一直以来的那样
   按 `t.owner === localPlayer` 门控
   —— 主机不该听见客户端的农民宣告自己。
   召唤和脚本生成本就带 owner；训练是唯一带
   localPlayer 假设的 drain。

   **在它所在之处测试：** `sim-order-funnel-test` 长出一项具名检查
   —— "完工携带的是**训练者**的 owner，而非机器默认值"
   —— 经真实的 `enqueueTrain` → `tickBuildings` 路径、
   在一座玩家 3 拥有的建筑上驱动。
   把 bug 放回去（owner 硬接 0）恰好让那项检查变红；
   恢复后套件绿。`sim:test` 496 → **499**。
   **浏览器里验证：** 客户端训一个农民 → 它在客户端上
   带着绿色圈和完整命令卡出来（工人数 6，人口 6/10），
   而**主机**的账不再动（5/12 人口，5 工人
   —— 修复前读 6/12 和 6）。
   注意在此场景下训练出的单位现在也落在两个 sim 的同一个 id 上
   （两者都为同一单位分配下一个 id），
   于是客户端画出的农民是完整的
   —— 而 id 分岔那一族（bugs 1/5/6）
   对两台机器以不同顺序创建的任何东西仍需要方案 2。

6. **方案 2 的规模核定（2a），只读。** `rts.ts` 里每个
   `sim.units.get` 点（55）、两处 `sim.units` 遍历、
   全部十一个 `frameUnit()` 消费者、
   `mapViewer.ts` 里从 `simWorld`/`simView` 读的每处单位记录、
   以及 `simView` 自己的表面，都被清点出**读了哪些
   `SimUnit` 字段**，再与 `UnitSnapshot` 对照。
   半填充记录的风险在**单位**一侧很小、在**世界**一侧是真的。

   **单位字段：快照已带着读者所读的。** 主导读取
   —— `x`/`y`（约 45 处）、`owner`（约 28）、`building.*`（约 25）、
   `hp`（约 13）、`worker.*`、`inventory`、`abilities`、`buffs`、
   整个 `infoFor` 面板块、英雄块、`garrison`、`radius`、
   `order`/`moving`/`swingSeq`/`chopSeq`/`spawning`（entry-sync 动画）
   —— 全都逐字段在 `UnitSnapshot` 上，
   这不出所料：该类型本就是读这些相同消费者造出来的
   （它自己的文件头也这么说）。
   只判存在的点（约 14，如 `pruneSelection`、`livingGroup`）
   在 2b 的 create/remove 语义下继续工作
   —— "存在"变成"被发过"，正是想要的含义。
   掉队的几个，没有一个承重：
   - `pathStamp.fp`（建筑 footprint 角，`mapViewer` 约 2211）
     —— 可经注册表从单位 DEF 的 `pathTex` 重新推导；
     记录不必带它。
   - `path`/`waypoint`（`debugUnitPaths`）—— Show Pathing
     调试覆盖层；在冻结客户端 sim 上它干脆什么都不画。已接受损失。
   - `paused`（`simView.isUnitPaused`）与传送门那一对
     （`waygateIsActive`/`waygateDestination`）
     —— 脚本/simView 表面；等 2e 定了客户端脚本的去处后，
     在客户端上就不重要了。
   - 召唤 drain 对 `unsummonArt`/召唤三元组的**写入**
     —— 仅权威侧；方案 2 下的客户端从不 drain 召唤。
   - `prevX`/`prevY` 没有出现在任何读者里
     —— Phase E 关于渲染器依赖它的那条注记应在 2b 期间
     重查一次，然后丢掉。

   **世界状态：三个真实缺口，全都按接收者、全是线路改动（升 `PROTOCOL_VERSION`）：**
   1. **接收者的钱袋** —— 金币、木材、已用/上限人口（2d，本就在计划上）：
      `stashFor`/`foodFor` 读**本地** sim，所以冻结客户端的 HUD 会冻结或撒谎。
   2. **接收者的科技状态**（已研究的升级等级）：`techMeets` 门控命令卡
      每个按钮的需求，而研究在**主机**的 `tickBuildings` 里完成
      —— 冻结客户端永远学不到自己的 Forged Swords 研究完了，
      于是按钮一直灰着、升级链卡在 0 级。
      需要快照里带接收者的已研究等级 map
      （单位**属性**本就正确到达 —— 主机的 `recomputeStats`
      把升级烘进了记录）。
   3. **商店货架**：`BuildingSnapshot` 刻意扣下 `stock`
      （它经读窗口上的 `shopStock` 到达客户端 —— 又是**本地** sim），
      而补货按主机的游戏时钟走。客户端的商店卡会冻结。
      为接收者能看见的商店携带货架，
      或在 v1 接受一张陈旧的卡片并明说。

   读取量最大的那些（entry sync、`pickAt`、`updateHealthBars`、
   圈、悬停，以及 `mapViewer` 的 `units.values()` 扫描
   —— `updateShadowBatch`、`updateAuraEffects`、
   `tickPendingBuild`、血法师球体）读的都是快照携带的字段，
   所以 2b 可以继续：从 `UnitSnapshot` 写出的记录满足每个读者，
   而上面三条世界侧通道就是必须**加**到线路上的全部。

7. **方案 2 的 applier（2b）：客户端的 sim 停止步进，载荷写记录。**
   `src/game/snapshotApply.ts`（可独立编译，在 sim 构建里）：
   `applyWorldSnapshot` 为仓库没见过的 id **创建**记录
   （经 `addSimUnit`、在**主机**的 id 之下
   —— 客户端不分配自己的 id，所以不会撞），
   **更新**约 60 个携带字段（`writeUnitSnapshot`，
   即 `snapshotFor` 反向跑：复合体 **PATCH** def 种下的子对象
   而非替换它们，于是线路省略的 def 派生字段得以存活），
   并经纪录自身的 `removeUnit` **删除**载荷中缺席的记录，
   让 footprints 取消盖印、格子释放。
   缺席意味着"你看不见它" —— 敌人的基地现在在客户端进程的
   **内存**之外，而不只是屏幕之外。
   矿在发送 -1（没有眼睛）时保留最后一次金币读数；
   地面物品沿用单位的 create/remove 规则；世界时钟是载荷的。

   在 `rts.tick` 里，`frozenClient`（接了线路、非主机）
   跳过 `sim.tick`，并在每份载荷到达时恰好应用一次最新那份；
   下游一切 —— drain（此时为空）、尸体记账、
   `viewpoints.tick`（客户端迷雾现在从**被发给**它的单位重建，
   由构造即 2f）、entry sync —— 对写好的记录原样运行。
   渲染器在冻结客户端上拒绝两件事：`tickPendingBuild`
   （本地开始建造会铸一个本地 id）和 `drainWorldSpawns`
   （同理，针对脚本生成）。

   **无头验证过，且带一项已证伪的全图检查。**
   `tools/tests/sim-apply-test.cjs`（13 项检查，`sim:test` 499 → **512**）：
   "载荷中缺席的记录是**没了** —— 不是藏起来，是没了"
   在移除循环被禁时变红、恢复后变绿；
   外来 id 下的创建、字段落地、`prevX` 前滚、
   变形 `typeId` 重写、建筑 patch 保留 def 派生字段、
   矿 -1 语义与物品移除都有具名检查。
   `relay:test` 114、typecheck 与独立编译
   （现在含 `snapshotApply.ts`）干净。

   **尚未在浏览器里验证** —— 如实说明：
   本项的双窗口驱动反复尝试过，
   而 agent-browser 守护进程每次都在两个 WebGL 上下文下卡住
   （已知脆弱性；按 harness 规则 kill + 重试没能得到稳定会话，
   且一次因编辑 `package.json` 引发的开发服务器重启
   还不断把客户端窗口从对局里重载出去）。
   下一轮会话要在 2c 之上继续之前实机确认的：
   第一份载荷之后客户端的单位数读数从 103 **降**到仅被发送的集合
   （全图闭合，角上看得见）、它自己的基地仍绘制、
   指令仍让它的农民走动，
   以及客户端仍在跑的地图脚本不会对着缩小的世界
   触发虚假裁定。**本阶段接受的已知中途回归，直到 2c**：
   对局中途创建的单位（例如客户端训练的农民）
   在客户端拿到一条**记录**却没有渲染条目 —— 有点的身体
   —— 因为条目仍只由本地生成创建；
   且一个被重新侦察的敌方建筑的条目随记录一起被丢掉，
   所以在条目从 `ApplyResult.created` 长出来之前不会重画
   （2c 的全部工作）。

8. **开发者第一次 2b playtest 发现两处真实断裂，
   现都已修并实机驱动。** 报告是：
   "客户端看不见自己的任何单位，而且立刻输了"
   —— 它的起始区域已探索却没有模型。

   - **客户端自己的基地是有记录没身体。** 对战起始单位由
     **地图脚本**诞生（`startMelee` → `runMapScript`），
     其模型经脚本生成 drain 到达 —— 而第 7 项的门把冻结客户端
     的它整个关掉了。那道门混淆了两种不同的东西：
     队列 drain 确实在全新的本地 id 下**创建** sim 记录
     （必须保持关闭），而脚本生成 drain 只是给一个已存在、
     且 id 为每台机器以相同方式分配的记录**装上身体**。
     drain 现在拆开：脚本生成先给所有人挂身体；
     创建类 drain 仍拒绝冻结客户端。
   - **立刻战败是客户端自己的脚本在裁定一个 AoI 世界
     —— 2e 的岔路，由一次实机失败定案。**
     客户端的对战胜利检查仍被泵着，
     读了一个 applier 已（正确地）移除所有它看不见的主机单位的世界，
     断定对手一无所有，当场结束对局。
     一次对 AoI 子集的脚本读取永远无法裁定一局对局，
     于是岔路倒向文档本就怀疑是诚实的那侧：
     **冻结客户端跑脚本 INIT（config/main ——
     起始基地及其约定 id 在那里诞生）但从不 PUMP 它。**
     计时器、区域触发器和胜利检查只在权威上跑；
     它们产出的东西经线路到达客户端，
     而 F7/G1 已经建好了那些（对话框和带 `over` 戳的裁定）。
     Melee 什么也不损失；自定义地图的本地呈现现在明确地
     等 2e 的转发，而不是对着错世界半跑着。
     （那个转发现在存在：[地图的屏幕](#the-maps-screen)。）

   **经中继用两个窗口实机验证：** 客户端画出完整基地、
   读数显示 **6 单位** —— 记录仓库恰好装着它自己的大厅和五个农民，
   从前 103 所在的角上能看见全图闭合 ——
   一分钟对局里没有裁定触发，
   一条客户端移动指令过线且它的农民在快照绘制的视图里走动，
   主机原样跑在 103。套件不变：`sim:test` 512、
   `relay:test` 114、typecheck 干净。
   **仍欠着以关闭第 7 项的验证债：** 一次自然终局
   （主机夷平客户端的大厅 → 经 F7/G1 转发两个真实界面）
   尚未在**这个**构建上重驱动，
   且 2c 的回归（客户端上对局中途的单位是没有身体的点）
   在条目从 `ApplyResult.created` 长出来之前仍然成立。

### 收尾跑测

<a id="the-closing-run"></a>

在带着全部八处修复的构建上干净地跑一趟，
因为上一次端到端驱动以中继死掉（第 8 项）告终，
而从没有一趟在修好的构建上跑完过。

两个窗口、真实菜单、无任何脚本：
**Local Area Network → Create Game → Echo Isles → Create →
第二个窗口看到 `Player's Game 1/2` → Join →
两份名册都读 2/2 和 "Everyone is here. Start when you are ready."
→ Start → 双方进入对局。** 然后主机从开发面板生成三个炼金术士
   —— **开发者的提示，也是"一次测试"与"一次远征"的区别**：
   工人 rush 要几分钟、还老因反击丢掉攻击指令，
   而三个 6 级英雄穿过地图、约一分钟夷平一座 Great Hall
   —— 让它们开过去，夷平了客户端的大厅。
   主机拿到真正的 **Victory!** 界面。

**这一切结束时中继仍在监听、仍在服务、房间完好无损**
   —— 那正是上次失败的东西，也是这一趟存在的唯一主张。

**如实说明这一趟没抓到什么：** 战败那一刻客户端自己的屏幕。
   它的浏览器守护进程中途卡住（已知的双 WebGL 上下文脆弱性），
   而按 harness 规则那是一次重试然后继续、而非花一轮去跟它较劲。
   客户端的战败界面 —— 游戏自己界面里的
   "You failed to achieve victory."、Quit Game 返回菜单
   —— 在上一轮迭代、同一条代码路径上抓到过，此后未变。

### JASS

<a id="jass"></a>

解释器是个好公民：由构造与引擎无关（它既不 import 渲染器
也不 import VFS）、所有世界改动都在 `EngineHooks` 之后、
带种子的 mulberry32 PRNG
（[`src/jass/runtime.ts`](../../src/jass/runtime.ts):891），
且计时器按**游戏时间**而非墙上时钟
（`advanceTime`，[`src/jass/interpreter.ts`](../../src/jass/interpreter.ts):704）。
它跑在权威上、只跑一次。

`GetLocalPlayer`（[`src/jass/natives/config.ts`](../../src/jass/natives/config.ts):75）
是经典的 WC3 desync native，也是唯一需要显式按客户端思考之处：
它必须按快照的每个**接收者**解析，
绝不按权威自己对 "local" 的概念解析。

### 启动

<a id="boot"></a>

没有一份已提交的无头启动路径。`?dev=` 在
[`AGENTS.md`](../../AGENTS.md) 和 [`triggers.md`](triggers.md)
里被描述为一份**临时的、未提交的**本地补丁；
`src/` 里唯一的 URL 参数是 `?menudebug`。
加载门禁始终需要一次人的文件夹选择手势
（`mountLoadGate`，[`src/ui/gate.ts`](../../src/ui/gate.ts)）。
自动化双客户端测试需要一条真正的脚本化启动路径
   —— 值得早落地，因为此后每个阶段都是靠它验证的。
这现在是 **[Phase D 第 1 项](#remaining-work-in-order-1)**，
因为 Phase D 是第一个其正确性无法由任何无头测试展示的阶段：
迷雾对 `sim:test` 不可见，而一次视野重构可以
通过每一套套件、同时把敌方基地透过迷雾显示出来。

## 未决问题

<a id="open-questions"></a>

- ~~**9/10 顺序。**~~ **已决定 —— B：客户端渲染快照并继续模拟**，
  好让两者可 diff、分岔可记入日志（10a 就是那个探测器）。
  一个刻意的临时状态：日志安静后就把本地 sim 拆掉。
- ~~**客户端的本地 sim 何时拆掉？**~~ **已决定 —— 方案 2：
  停止**步进**它，保留为快照写入的记录仓库。**
  四个选项摆给开发者、取的是这一个；
  另外三个以及它们为何落选值得留着：

  1. *不动它。* 免费，且让下面两项代价都保持低。
  2. **选中。** 客户端跳过 `sim.tick`；到达的快照创建、
     更新和删除记录。`rts.ts` 里约 55 处身份与许可点
     原样继续工作，因为记录仍存在、且带着它们所读的字段
     —— `owner`、`x`、`y`、`building`、`hp`、`inventory`
     全都已在 `UnitSnapshot` 上。
  3. *继续步进，每份快照做一次调和。* 否决：
     你只能调和**被发给**你的东西，
     于是被雾遮的单位保留本地模拟出的位置，
     下面的全图外挂以一面没人能核对的镜子存活下来。
  4. *在客户端上彻底删掉 `SimWorld`。* 终局形态，
     而这是一次朝它去的阶段性步骤、不是绕路
     —— 2 先展示线路实际缺哪些字段。

  **定案的不是 CPU，是一次全图外挂。** 一个客户端的进程
  今天持有**整张**地图：它为每个槽跑同一套 melee init，
  于是敌人的基地就在它的 `SimWorld` 里。
  实测而非假定 —— 在一局 AoI 过滤正常工作的对局中，
  两个窗口的调试读数都说 `103 units`、完全相同。
  过滤让敌人离开**屏幕**，而非离开**内存**，
  而 devtools 就够用了。那比本文档在自己的坑里警告的
  客户端侧迷雾重推导是更大的洞。

  **已知代价，而且它是一个阶段而非一次提交：**
  客户端也跑地图脚本。`runMapScript` 在每台机器上执行
  —— 这正是 `GetLocalPlayer` 不得不按接收者化的原因（7b）。
  一个停止模拟的客户端仍有一个 JASS 解释器在改动一个
  已不存在的世界，于是脚本改写世界那一半必须在客户端被消音，
  而它在本地驱动的一切随后得改为经线路到达。
  F7 正是那样做的第一个实例，为胜利/战败对话框；
  board、计时窗口和文本随后跟上（[地图的屏幕](#the-maps-screen)）。
  方案 2 的半填充记录风险是有界且可测的，
  核定它是第一步。
- **主机输入延迟。** 把主机 handicap 到房间的 RTT 中位数，
  还是在 v1 接受这个优势？
- ~~**NAT 穿透。**~~ **完成 —— 到主机的 WebRTC 直连，
  中继作信令兼兜底**；见 [直连](#direct-links-webrtc)，
  它在两处取代下面的计划（一条可靠通道而非两条；
  每局三次 offer）。第一次真实互联网测试（2026-09-12）
  之后写下的计划：

  *为什么。* 一局被中继的对局里每条消息都绕服务器一个发夹弯。
  两位希腊玩家在 OpenWar3 服务器（阿姆斯特丹）上
  看到游戏内 ping 130–150 ms，尽管到中继的一次往返测得
  约 64 ms：探测走的是 玩家 → 阿姆斯特丹 → 主机 →
  阿姆斯特丹 → 玩家，两次往返，然后姿态缓冲再加约 70 ms
  的绘制延迟。直连的玩家只付自己的距离
  —— 一国之内几十毫秒 —— 而服务器的出流量、
  它唯一被计费的东西，会降到大厅的涓涓细流。
  （离玩家更近的中继是更便宜的半步措施：
  雅典/索非亚/米兰的一台小机器原样跑 `server/relay.mjs`。）

  *形状。* 权威不动、拓扑仍是**星形**：
  每个客户端与**主机**开一条 `RTCDataChannel`，
  因为主机是唯一有人需要够到的机器。
  服务器变成只做信令，且无需改动就能是那样
  —— SDP offer/answer 与 ICE candidate 走既有的不透明
  `relay`/`deliver` 信封，像任何其他对局流量一样按 peer id 寻址。
  每条链路两条通道：一条无序不可靠给快照
  （迟到的载荷反正过期，且姿态缓冲本就撑得过缺一份），
  一条有序可靠给指令、聊天、大厅流量和死亡。
  对局已经对着一个通道而非一个 socket 说话
  （`LanLobby` 结构上满足 `MatchChannel`），
  于是 peer 通道是该接缝之后的一份新实现、
  而非对 `MatchLink` 的改动。

  *难在哪。* 有些家庭和移动网络打不通（对称 NAT）；
  那些链路需要一个 TURN 服务器，
  它和中继一样按带宽花钱 —— 所以我们已有的中继
  **就是**兜底，ICE 失败的链路干脆留在 WebSocket 路径上。
  公共 STUN 足够做发现。主机的 IP 对其玩家可见，
  朋友之间可接受、且值得在 UI 里说明。
  无头测试需要一个 Node WebRTC 绑定
  （`node-datachannel` 或类似）给 node-peer harness。
  重连（第 11 项）必须在 rejoin 时重跑握手，
  而不只是重发一个 token。
- ~~**快照编码。**~~ **已决定 —— 先用 JSON，疼了再上二进制。**
  开发者的决定，是明知而取而非继承而来：
  早在有快照可编码之前本文就倾向那边，
  那使它成了一个猜测而非决定。
  快照是新代码、起初必然会错，
  而那段时期里一份能在 devtools 里读的载荷
  比二进制格式省下的带宽更值钱。
  免费档上的中继带宽是那个会逼出改动的东西；
  届时再重看，不要提前。解除 [第 5 项](#remaining-work-in-order-2) 的阻塞。
- ~~**玩家视角在开局**时**创建还是懒创建？**~~
  **已决定 —— 开局时。** 每个槽在 tick 0 拿到一个 `Viewpoint`。
  这直接关掉 Phase D 第 4 项的已知限制
  （一次性的 `SetFogState` 不会重放到后来创建的视角上），
  而不是把它作为一个活 bug 带着，
  且它让 N 次重建的代价成为预先付掉的一个常数
  —— 10 Hz 下每视角约 0.75 ms，
  在 Echo Isles 规模上四个视角 = 每轮 3.01 ms
  （实测，Phase D 第 7 项）。
  懒方案会在一局十二槽双人局里省下十张网格，
  代价是一次不可预测的对局中途成本尖峰和一个敞着的迷雾洞。
  解除 [第 2 项](#remaining-work-in-order-2) 的阻塞。
- ~~**7b：强制暴雪的 no-net-traffic 契约，还是接受风险？**~~
  **定了两次，而第二个答案不在原菜单上。**
  先：一个 `GetLocalPlayer` 守护的块按**每个接收者各求值一次**，
  因为那是正确行为。随后核定工作量时：
  既非处处强制、也非接受风险，
  而是**主机自己那一遍照旧跑、只把额外各遍消音**
  —— 于是门里一次世界写入恰好发生一次，
  从不 N 次、也从不 0 次。
  世界行为与该项之前完全一致；只有呈现变成按接收者。
  两次都是开发者的决定；见 [7b](#remaining-work-in-order-2)。
- **冷启动。** 一个 15 分钟后休眠的免费实例意味着
  第一个玩家要等约 30–60 s 让*中继*醒来。
  配一个诚实的 "waking server" 界面尚可接受
  —— 且注意这只会延迟加入大厅，
  绝不会延迟一局进行中的对局，因为对局本身不在那儿跑。

