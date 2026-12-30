# sim 内核（Rust → WebAssembly）

[English](../sim-kernel.md) | 简体中文

议题 #499。寻路器的内层循环跑在 WebAssembly 里，
由 Rust 编译而来（`crates/sim-kernel`），
在 sim 跑的每一处都如此：桌面应用、浏览器标签页、规则
Worker、Android WebView 和 Node 测试。
sim 里其余一切仍是 TypeScript。

动 `src/sim/kernel.ts`、`crates/sim-kernel/`、
`src/sim/pathfind.ts` 顶上的分派、
对 `PathingGrid` 某一层的一次写，
或 `SimWorld.clearanceBlocker` / `approachRing` 之前，先读本文。

## 唯一一条规则：它是一次移植，TypeScript 是参考

一份回放、一份存档和一局 LAN 对局需要每台机器到达同一个状态，
而一条路线就是状态。
所以内核不以自己的方式"找一条路"：
它以同样的次序做 `pathfind.ts` 的算术
—— 邻居表、堆的 sift 比较、(f, h) 平局裁决、
一次搜索何时停、没走完时交回什么 ——
而 `tools/tests/sim-kernel-path-test.cjs`
把两者逐格相比。

这也正是它缺席时仍然安全的原因。
一台跑不了内核的机器
（没有 WebAssembly，
或一个不肯在那个线程上同步编译它的浏览器）
跑 TypeScript、打同一局对局。

**一条路线所依赖的任何东西有改动，两个文件都要改**，
而在它们一致之前测试会失败。成对的地方：

| TypeScript | Rust（`crates/sim-kernel/src/lib.rs`） |
|---|---|
| `PathSearch.run`、`hpush`、`hpop`、`nearestStanding`、`reconstruct` | `Search::run`、`hpush`、`hpop`、`nearest_standing`、`result` |
| `smoothPath`、`lineClear` | `smooth`、`line_clear` |
| `SimWorld.clearanceBlocker`（闭包） | `Blocker::blocked`（它的 `spec`） |
| `SimWorld.approachRing`（闭包） | `Ring::at`（它的 `box`） |
| `PathingGrid.walkable`、`footprintClear`、`footprintHeldOutside`、`clearanceMap` | `Grid::walkable`、`footprint_clear`、`held_outside`、`freshen` |

`prepare`（目标吸附、region 标签、预算）**没有**被移植：
它每次搜索跑一次，在 TypeScript 里，两边都一样。

## 一次搜索怎么到那里

`findPath`、`beginPath` 和 `smoothPath` 保留各自的签名。
当一次搜索要问闭包的每样东西都能作为数据拿到时，
它就走内核：

- `blocked` 带一份 `spec`
  （`BlockSpec`：模式、footprint、mover 自己的格、domain），
  由 `SimWorld.clearanceBlocker` 挂到它返回的闭包上；
- `ring` 带一个 `box`（`RingSpec`），由 `approachRing` 挂上。

一个旁边没有数据的闭包
—— 测试写的，或包在 blocker 外面的新 wrapper ——
就在 TypeScript 里跑搜索，和从前完全一样。
所以包一层 blocker 是安全的、只是慢一点；
要让一种**新的** blocker 变快，
得在两边文件里给它一个模式。

## 网格是被镜像，不是被搬走

每个 `PathingGrid` 一个 WebAssembly 实例，
在该网格第一次搜索时造出、随它一起回收。
`flags`、`blockStamps`、`reservations` 和 `claims`
仍是 `PathingGrid` 自己的数组；
写其中之一的每个方法
（`reserve`、`release`、`claim`、`unclaim`、`block`、`unblock`、
`setTerrainFlag`）把这次写重复进内核的副本。
一次 stamp 或 flag 的改变也置内核的脏字节，
而它在下一次被问时重建自己的 clearance map
（`regionsDirty` 的孪生 —— 且一次 **SLICED** 搜索
每个切片都再问一次，TypeScript 那个也是）。
由此得出三件事：

- **那些层的一个新写者也必须镜像。**
  `SimKernel.verify` 在每次搜索前把副本与那些层相比、
  有差异就抛；内核测试开着它跑，
  而 `OW3_KERNEL=verify node tools/run-tests.mjs sim`
  以那样的方式跑整个 sim 套件。
- **没有任何对局状态只活 WebAssembly 里。**
  副本就是副本。
  一份载入某个网格的存档写的是那些层本身，
  于是加载钩子（`game/save/classes.ts`）把内核标为陈旧、
  一切重新拷一遍。
  `kernel` 是 `PathingGrid` 的一个 TRANSIENT 字段。
  一次搜索的工作集从来不是状态，
  而一次切片搜索在取存档之前被落地。
- **绝不要留一份内核内存的 view。**
  WebAssembly 内存增长时它的 buffer 被换掉、
  所有旧 view 立刻死掉：长度 0、
  写进去一声不响地被丢掉。
  `GridKernel` 在每个可能让它增长的调用之后
  重造 `u8`/`u16`；每次都从内核上读它们。

## Exactness

- TypeScript 用 double 的地方就是 double，
  只用 `+ - * /` 和 `sqrt`（两边 IEEE-exact），
  没有 fused multiply-add，同样的运算次序。
- **`Math.hypot` 是从 JavaScript 导入的。**
  V8 的那个不是 `sqrt(x*x + y*y)`，
  而一次 approach 的 ring 把它舍入到格。
  它在 approach 搜索里每关闭一格被调一次。
- `Math.round` 是 `js_round`（半数向上；
  `floor(x + 0.5)` 不是它）。
- 堆是无分支、移动一个 hole 的，
  但它在每一步做出 pathfind.ts 的选择，
  于是同样的格落在同样的槽里、pop 顺序相同。
  它的注释说明为什么 sift 的两句语句是一句。
- 逐格的记录（`CellRec`）
  把 pathfind.ts 那些并行的带 stamp 数组折成 16 字节；
  stamp 的含义不变。

## 构建它

没人需要 Rust 来构建或运行游戏：
模块的字节以 base64 签入
`src/sim/kernelBytes.generated.ts`。

要改内核：装 rustup
（crate 的 `rust-toolchain.toml` 钉住工具链和
`wasm32-unknown-unknown` target），
改 `crates/sim-kernel/src/lib.rs`，
跑 `pnpm kernel:build`，
把源码和生成的文件一起提交。
CI 的 `kernel` job 会重新构建，
若签入的字节不是源码造出的那些就失败
（`pnpm kernel:check`）。

## 开关

- `SimKernel.enabled = false` —— 每次搜索都在 TypeScript。
  一次 Node 跑用 `OW3_KERNEL=off` 做到这点。
- `SimKernel.verify = true` —— 每次搜索前核对镜像。
  `OW3_KERNEL=verify`。

## 它量到了什么

无头，单核，两边同样的种子
（结果一致，于是两列是同一场战斗）：

| | TypeScript | 内核 |
|---|---|---|
| 一次泛滥式搜索，每 1000 次扩展 | 0.43–0.45 ms | 0.21–0.22 ms |
| 400 单位战斗，30 s 的 sim（`sim-kernel-path-test.cjs --bench`） | ~4.2 s | ~2.8 s |
| 500 单位战斗，sim 步中位 / p95 | 8.0–8.7 / 14–25 ms | 5.9–6.5 / 10–20 ms |

移植之前，一场 500 单位战斗里寻路约占 sim 时间的一半
（`run` 自占 22%、`hpop` 11%，
以及它们背后的 clearance 闭包）；
之后搜索约占三分之一，
剩下的散在单位 tick 里。
路上试过两件事：
单是逐格记录什么也没量到，
无分支堆约值一次搜索的 17%。

### 在真实游戏里

是真的那个，不是无头夹具：
`?dev&map=EchoIsles`，Chrome，GTX 1650，
1920×1080，关掉 vsync，
两支军队刷在中间两侧、
穿过树林互相 attack-move，40 s。
一次 `?dev` boot 把规则留在页面的线程上，
于是一步是一帧的一部分，
LAN 主机、战役章节、被观战的对局和回放也都是如此。
每行两次跑。

| | 内核关 | 内核开 |
|---|---|---|
| 400 单位 —— 帧每秒 | 74–75 | 85–96 |
| 400 单位 —— sim 步，中位 / p95 | 13.4 / 22 ms | 8.4–8.7 / 12–13 ms |
| 400 单位 —— 超过 33 ms 的帧 | 94–99 | 35–37 |
| 700 单位 —— 帧每秒 | 23–25 | 49–50 |
| 700 单位 —— sim 步，中位 / p95 | 27–28 / 54–55 ms | 15.6–15.8 / 27–28 ms |
| 700 单位 —— 超过 50 ms 的帧 | 239–257 | 59–70 |

真实地图才是搜索挣到位置的地方：
树和悬崖让每条路线都比夹具的开阔地长，
于是那里省下 sim 的约 40%，
无头是约 25–33%。
700 单位时，没有内核，一步已装不进
一局 20 Hz 对局给它的 50 ms，有内核就装得进。
（这几次跑还切了一个目标搜索索引，它后来被撤掉了；
单独测它在这里什么也没量到。见 "Not done"。）

### 那场战斗里剩下的，以及试过的两件事

700 单位战斗、内核开着的一份 CPU profile：
sim 约 45%（寻路搜索 17.5%，
世界步的其余部分约 15%，迷雾约 5%，
把位置拷到被画的身体约 5%），
绘制约 34%（动画约 10%），
20% 是浏览器自己的。

**寻路搜索是一种行为，不是浪费。**
40 s 里 19,293 次搜索，
其中只有 87 次重复了同一步的另一次搜索
（同样的起点、目标、预算和墙），
于是一步之内没什么可复用；
步与步之间墙已经动了。
全部扩展的 72% 来自**一行**
—— `tickAttackMove` 的 resume，
一个够不着任何东西的单位
一路规划到命令的远处目的地 ——
而一半扩展是 2,372 次
花光整层预算却没到达的搜索，
因为一场战斗的前线是一堵站着的身体，
而目的地在它后面。
让它更便宜意味着少问几次或搜得近一些，
那会改变单位做什么，
于是它是我们的一条 **RULE**、而不是一项优化
—— 开发者的决定（2026-12-30），
world.ts 里的 `AttackMoveResume`，两半各带一个开关：

- 一个在过去 4 s 里拿过目标的单位，
  或它从这个位置的上一次规划回来时没走完的，
  先按 2,048 次扩展规划、而不是 8,192 的层底
  （仍可升级，所以一片森林照样被绕过）；
- 一次没走完的规划不立刻从同一位置再问：
  连续第 n 次等 n × 0.5 s，最多 3 s。
  一个排队等绕路的单位算在内，并留着它在队列里的位置。

几乎所有泛滥都出在**后排**
—— 从没拿过目标、
排在那唯一一个绕路槽上、
且每次走完都以整层泛滥再问一遍的单位 ——
这就是为什么"在战斗中"必须把站在一个单位后面的那个也算上。
同一场战斗、各两次跑：
40–41 M 次扩展 → 26–28 M，
sim 步中位 15.0 → 12.9 ms、p95 26 → 21 ms，
56 → 61 帧每秒；
40 s 时活着的单位、剩余血量和在打的单位
都在跑次间波动之内相同。
`tools/tests/sim-attack-move-resume-test.cjs`
钉住它不能付出的代价：
一列被堵住的缺口后面的单位仍和从前一样快到达、
一个刚打完架的单位仍会绕森林，
以及一场 240 单位混战造成同样多的伤害。

**迷雾没有被移植，而它那一项 exact 的节省又被撤回了。**
花钱的是 `applyCells`，
一个写页面自己那三个字节数组的循环。
WebAssembly 只能写自己的内存，
于是那些层要么每次重建都拷过去（比那个循环更贵）、
要么**活**在那里（wasm 内存里的对局状态，
这个内核不持有）。
两者都不需要的那项节省
—— 只写 `visible`，一遍里把两个 sticky 层安顿好，
之所以 exact 是因为一个可见格总已被探索且被看见 ——
带着逐格测试造了出来、
让一次重建在基准里快了 37%；
在真实战斗里整个迷雾重建是 40 s 里的约 0.8 s，
它省下其中 0.05 s，帧每秒毫无变化。
不值得为迷雾多开一条出错的路。

**这是什么、不是什么。** 它是 sim 步时间。
一局一个人玩的对局里规则跑在一个
Worker 中（docs/rules-thread.md），
所以它不直接抬高那里的帧率：
它让 Worker 在大战斗中不落后，
而那正是单位顿挫的原因。
在 sim 与页面共用线程的地方
（一个 LAN 主机）它是帧时间，
在快进的回放和无头测试工具里它是墙上时间。

## 未做

- **视野**没有移植。无头战斗没有高度场，
  所以说不出一次视线投射花多少；
  先在真实对局里量（`SightStamps` 已让它约占一帧 3%）。
- **`recomputeStats`** 每个单位每步都跑，
  在安装自己的行上是一场 400 单位战斗里 sim 的 6–9%
  （不是包在它外面的计时器先说的 12%：
  计时器自己占其中三分之一）。
  它**没有**热点。试过并撤回的：
  一道只读一次技能表、
  跳过各自都走它的十五个 helper 的门
  （Defend、Root、Spiked Carapace、那些 detector…）
  —— exact、验证过、
  却什么可测的东西也没值，
  因为那些走从来不是花销所在。
  时间是那段直来直去的主体：
  四十来个局部变量、六十来次字段写、武器循环。
  让它更便宜意味着**不跑**它，
  而它读 buff、物品、升级、handicap、
  脚本覆盖、一天中的时刻和荒芜之地，
  并重新钳住 `hp` —— 同时别的代码写它的输出。
  要 exact 地跳过它，
  得让那些写者每一个都把单位标脏，
  那本身就是一次重构，
  漏掉一个写者的代价是 desync；
  手机隔一轮跳一次（`leanStats`）并不 exact，
  这正是它只属于手机的原因。
- **目标搜索**（`nearestEnemy`、`attackMoveTarget`、
  `acquireTarget`…）为每个提问单位走遍所有单位。
  一个只点名提问单位附近那些单位的索引
  —— 用 TypeScript、每次搜索都不改 ——
  被造出来、测过、并**撤回**了
  （开发者的决定，2026-12-30；
  commit `fb98ad15` 里有它的全貌）。
  它是 exact 的，
  但在真实的 700 单位混战里什么也没值
  （单独开它与不开都是 24 帧每秒），
  无头里是 sim 的 5% 到 16%，
  且大多是单位散在地图上许多小遭遇时。
  与之相对，
  写一个单位的 `x`、`y` 或 `radius` 的每一行
  都得报告这次移动（37 处），
  忘了一处就会有单位看不见身边的敌人。
  混战里一次搜索剩下的大半是逐对 `hostile` 测试，
  索引碰不到它。
- **老 Chromium 未检查。**
  在 Chrome 159 里，
  内核在页面自己的线程上和在一个 module Worker 中被造出，
  并像 TypeScript 那样回答一次搜索
  （无头核对过，经 dev server 自己的模块）。
  `kernel.ts` **同步**编译模块，
  老 Chromium 在页面线程上按模块大小限制它；
  被拒的地方页面回落到 TypeScript
  （Worker 没有这种限制，
  而一个人玩的对局跑在那里）。
  32 位 Linux 应用是 Chromium 100：
  若它拒绝，就在加载屏后面异步编译。
- `PathingGrid` 为 `prepare` 造的 region 标签和
  clearance map 仍是 TypeScript。
