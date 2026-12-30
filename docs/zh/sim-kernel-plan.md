# 计划：用 Rust/WebAssembly 做寻路、视野与目标搜索（议题 #499）

[English](../sim-kernel-plan.md) | 简体中文

> **状态，2026-12-30。** 寻路的第 1–3 阶段已完成，
> 写在 [`sim-kernel.md`](sim-kernel.md) 里，
> 那才是讲它如何工作的文档。
> 有两件事与这份计划不同：
> 网格是**镜像**进内核、而不是搬进它的内存
> （TypeScript 数组仍是状态，所以存档只需一个钩子、别无其它），
> 以及 `prepare` 仍是 TypeScript。
> 第 4 阶段（视野）和第 5 阶段（目标搜索）
> 各自在 TypeScript 里试过、
> 在真实战斗中量到的收益太小，都被撤回了。

目标是 sim 步时间。每个阶段都以一个实测数字为门，
不划算的阶段被丢掉而不是发出去。

## 代码今天长什么样（读过，还没量过）

- **寻路**（`src/sim/pathfind.ts`，720 行）。
  A* 已经不分配：typed-array 的 scratch 加 generation stamp、
  三数组二叉堆、一份 clearance 测试的逐格备忘。
  还能赢的是 (a) 每格调用的 `blocked` 和 `ring` 闭包、
  (b) 那个堆（三个普通 JS 数组），
  以及 (c) `prepare`，它的目标吸附经一个闭包调 `regionAt`。
- **每个 `blocked` 闭包都来自一处**，
  `SimWorld.clearanceBlocker`，且是四种形状之一：
  无（空中）、只有墙（一个 ghosting 的工人）、
  墙 + reservations、墙 + reservations + claims（`avoidMovers`）。
  四者都只读 `PathingGrid` 已持有的网格
  （clearance map、`flags`、`blockStamps`、
  `reservations`、`claims`）加五个整数
  （footprint、起始格、domain）。
  于是"回调变成数据"是一个小 struct，不是重新设计。
- **`ring` 也来自一处**，`approachRing`：
  一个盒（`tx, ty, hx, hy`）、footprint 和网格原点。
  它用 `Math.hypot`，
  这是本阶段唯一的确定性陷阱（见下）。
- **视野**（`src/sim/vision.ts`）。
  `SightStamps` 已重放大多数投射。
  剩下的数字活是缓存未命中时的投射
  （`revealLineOfSight` → `castRay`）
  和 `hasLineOfSight`（`fanSees`/`rayReaches`），
  目标搜索经 `canSee` 对每个候选调后者。
- **目标搜索**（world.ts 里的 `nearestEnemy`、
  `attackMoveTarget`、`acquireTarget`）。
  每个都为每个提问单位走遍 `this.units`（一个 `Map`）。
  它们没有空间索引（碰撞 pass 有自己的）。
  平局归 Map 序里的第一个单位，任何索引都必须复现这点。
- **存档**：`PathScratch`/`jobScratch` 已是 transient。
  `graph.ts` 按内容写一个 typed array，
  加载时把字节写进**已有的 view**，
  于是一个指向 wasm 内存的 `PathingGrid` 字段
  无需改动就能存和载。
- **测试**从一个 CommonJS 构建（`.sim-build`）
  在普通 Node 里跑 sim，
  所以内核必须能从 CJS 同步加载、不用 fetch。
- **这台机器上没装 Rust 工具链**
  （`cargo`、`rustc` 都不在）。第 1 阶段不需要。

**给预期划界的先前测量**
（`docs/perf-research.md`，"THE FIGHT IS NOW THE PATHFINDER'S"）：

- 一场在 6× 节流下 profile 的 180 单位战斗里，
  `pathfind.ts` 占全部 CPU 的 29%（inclusive）。
- 一次搜索内部，`hpop` 是 42%、`run` 是 45%。
  一个比较次序相同的 typed-array 堆
  已试过、量到 1,179 ms 对 1,174：
  代价是依赖数据的比较，不是数组的种类。
  Wasm 跑的是同样的比较，
  所以**一次搜索里堆那一半可能一点也不会变快**，
  且不许换别的队列，
  因为那会以不同方式打破 (f, h) 平局、改变路线。
- `open`（clearance 测试，即闭包那条路）自占 6.8%。
  把回调变成数据直接攻的就是这部分。
- 在第二个 `SightStamps` 层之前，
  视线投射约占战斗 7%，之后约占一帧 3%。

所以对寻路的合理先验是一次不大的胜利、不是倍数，
而第 3 阶段的存在就是为了在造更多之前弄清这点。
`tools/sim-path-budget.cjs`
（三个带种子的 180 单位战斗，
每次搜索归因到它的调用者）是起手的夹具；
它是一片没有隘口的开阔地，
所以得加一个桥的场景才能看见耗尽 region 的搜索。

## 设计决定（做一次，三部分都用）

1. **纯 Rust，不用 wasm-bindgen。**
   `crates/sim-kernel`，`#![no_std]`，
   target `wasm32-unknown-unknown`，
   `extern "C"` 导出走整数和指针。
   没有生成的 JS 胶水，
   除一个在网格创建时定大小的 bump arena 外没有分配器。
   预期大小：几十 KB。
2. **`.wasm` 被签入，以 base64 嵌进一个生成的 TS 模块**
   （`src/sim/kernel/kernelBytes.generated.ts`）。
   这一个选择让它在桌面应用、浏览器标签页、规则
   Worker、Electron 18（Linux 32 位）、
   Android WebView 和 CJS Node 测试里以同一种方式加载，
   也让一个没有 Rust 的贡献者能构建游戏。
   CI 装 Rust、重新构建，
   字节与签入的不同就失败
   （钉住工具链、`--remap-path-prefix`、
   `codegen-units=1`，于是构建可复现）。
3. **零拷贝网格。** 内核开着时，
   `PathingGrid` 在 wasm 内存里分配
   `flags`、`blockStamps`、`reservations`、`claims`、
   clearance map 和 region 标签，
   并保留它们的 typed-array view。
   TS 照现在这样继续写它们
   （`reserve`、`claim`、`block`），
   Rust 就地读，每次搜索什么都不拷。
   内存在网格创建时、取任何 view 之前一次性增长，
   于是 view 永不 detach。
   内核关着时它们是普通数组，与今天完全一致。
   按拷贝来镜像是另一个备选、且被否掉：
   同一步里两次搜索之间 reservations 会变
   （`unsettle`/`settle`），
   于是在 1024 格地图上那会是每次搜索兆字节级的拷贝。
4. **TypeScript 版本原封不动留着作参考。**
   一个开关 `SimKernel.enabled`
   （`PathFloor`/`SightStamps` 那个套路），
   外加 `?dev&kernel=off`。
   缺失或失败的内核静默回落到 TS，
   它不会把任何东西弄砖。
5. **对局状态绝不只活在 wasm 里。**
   网格是 `PathingGrid` 的字段（view）。
   搜索 scratch 今天是 transient、并保持如此。
   在途的那唯一一次切片搜索（`pathJob`）
   本来就从不被 keyframe 捕获；
   带着它取的一份存档会像现在这样重启它。
6. **Rust 侧的 exactness 规则**：
   只在 TS 用 double 的地方用 `f64`，
   不用 `mul_add`、不用 fast-math，
   同样的运算次序、
   同样的循环次序（邻居表、堆 sift 比较、
   `offsetsByNearness` 排序）。
   Wasm 的浮点 `+ - * / sqrt` 是 IEEE-exact，
   V8 的也是，于是它们逐位一致。
   **`Math.hypot` 不是**：
   V8 的那个不是 `sqrt(x*x+y*y)`。
   `approachRing` 用它并把结果舍入到格，
   于是内核为那唯一一次调用从 JS 导入 `Math.hypot`
   （approach 搜索每关闭一格一次，不是每邻居一次）。
   若那次导入出现在 profile 里，
   退路是一张每次搜索、惰性填充的 ring 表。
7. **不用线程、不用 SIMD。**
   线程要求 sim 跑的每一处都跨源隔离；
   SIMD 不在我们支持的每个 WebView 里。
   只有某个有实测数据的阶段卡在它们能修的东西上时才重议。

## 第 1 阶段：测量（不用 Rust）

- 一个可重复的重载场景，三种做法，全用同一个种子：
  1. 在一场真实的大战斗上 `pnpm dev:log`，
     然后 `pnpm perf:report`：
     每步的 `sim.world.move.*`、`sim.fog`、
     `sim.world.units`，加上 `pathSearches`/`pathExpansions` 计数。
  2. `tools/sim-path-budget.cjs`
     （无头，已把搜索归因到调用者）。
  3. 经无头测试工具跑一局 Sim Speed 的 Computer+ 对局，
     取整局的步时间，以及一份状态哈希供后续阶段比较。
- 补上 profile 还看不见的：
  在三次目标扫描（它们分不开地坐在 `sim.world.units` 里）
  和 `canSee` 周围加一个 `simProfile` span 或 gauge。
  Span 仍须把帧划分干净，
  所以这些以 gauge/计数进、不是嵌套的 `begin`。
- 把基线写进议题：
  约 100、300、500 单位时按阶段的每步毫秒；
  每秒的搜索与扩展；
  目标扫描里每秒的成对测试。
- 在 niced、限核、且不玩着游戏的情况下跑。

**退出条件**：数字说明步时间在哪。
若寻路在我们关心的单位数上不是有意义的一份，
就在议题里说明并停手，或重排阶段。

## 第 2 阶段：把寻路放进内核

这里的次序要紧：每一步都能单独量。

1. **搭管线。** crate、`pnpm kernel:build`
   （cargo + 一个写生成 TS 模块的小脚本）、
   CI job（重新构建并比字节）、
   `src/sim/kernel/index.ts` 里的加载器，
   用 `WebAssembly.Module` 从嵌入的字节同步编译。
   第一天要核对的是：
   Chromium 100（Electron 18）和 Android WebView
   里主线程同步编译的大小限制。
   若哪个拒绝，
   就像 `preloadScriptHost` 为 Lua 所做的那样
   在加载屏后面异步预载，保持 sim 本身同步。
2. **网格进 wasm 内存**（决定 3），
   内核关着的那条路不变。
   在还没有任何 Rust 搜索时就跑完整的存档、
   回放和确定性套件：
   这一步只改状态住在哪里。
3. **移植搜索**：
   `prepare`（吸附、region 查找、预算）、
   `PathSearch`（带切片的 `run`、
   `nearestStanding`、arrived/expansions/goal）、
   `reconstruct`，
   以及 `smoothPath`/`lineClear`，
   因为平滑用同一个 clearance 谓词、
   否则会每格回调一次。
   一次调用进去，一条路径从内核自己的
   `Int32` buffer 里出来。
   - `blocked` 变成 `{mode, n, startX, startY, domain}`；
     墙测试和 `footprintHeldOutside`
     在 Rust 里就着共享网格重实现。
   - `ring` 变成 `{tx, ty, hx, hy, half, n}` 加网格原点。
   - 一次切片搜索是一个带自己 scratch 的 handle，
     像 `jobScratch`。
4. **在 `findPath`/`beginPath` 现有签名后面接好**，
   于是 world.ts 里那八个调用点
   只在如何描述 `blocked` 和 `ring` 上改变
   （一个小 spec 对象，
   既带数据、也为参考路径带由它造出的闭包）。
5. **Region 标签和 clearance map**
   （`regionLabels`、`clearanceMap` 的 flood fill）
   先留在 TS。
   它们每倒一棵树、每座建筑都重建；
   只有第 1 阶段或之后的数字显示它们要紧时才移植。

**相等性测试**（新建，在 `tools/tests/`，
登记进 `tools/tests.mjs`）：

- `sim-kernel-path-test.cjs`：
  随机网格、墙、人群、footprint 1–4、
  全部四种 blocker 模式、全部五种 domain、
  approach 盒、具名与未具名预算、
  在随机边界切片。
  内核 vs TS：同样的格、
  同样的 `expansions`、同样的 `arrived`、
  同样的 `pathGoal`、同样的平滑路径。
  上万用例；这是找出平局裁决偏差的 fuzz。
- 已有的 `sim-path-floor-test`、`sim-pathing-test`、
  `sim-unit-pathing-test`、`sim-detour-test`、
  `sim-determinism-test`、`sim-step-rate-test`
  各跑**两遍**，内核开和关。
- 整局：第 1 阶段那局无头对局，
  内核开 vs 关，
  必须在每十秒处给出同样的状态哈希和同样的回放。
  用其一记录的一份回放必须能被另一者干净播放
  （`?dev&replaycheck=10`）。

## 第 3 阶段：比较并决定

与第 1 阶段同样的场景、两个版本、交错的跑次
（一次单薄的 A-then-B 已误导过这个项目一次，
见 AGENTS.md 里 `forced` 那条注记）。
在议题里报告：
按阶段的每步毫秒、每 1000 次扩展毫秒、
最差一步、以及内核大小。

提议的判定规则：
重载场景里寻路各阶段掉三分之一以上、
且轻场景无回归，才继续。
低于它，构建里多一门语言就不值，
而诚实的结局是留下第 2 阶段那些与语言无关的发现、
关掉议题。
鉴于上面的先前测量，
内核能买到的多半是去掉逐格的闭包调用，
而其中一部分单在 TS 里就能拿到
（blocker 作为数据、inline 地读）。
第 3 阶段也量那个纯 TS 变体，
于是比较是对着**最好的 TS**、
不是对着今天的。
若纯 TS 变体拿走了大半收益，
它落地而 Rust 不落地。

## 第 4 阶段：视野

- 只移植缓存未命中的投射：
  `revealLineOfSight` 的射线扇 →
  一张去重后的格清单、写进内核 buffer，
  由 `SightStamps.put` 存下、`applyCells` 照现在重放。
  缓存、它的 LRU 和失效留在 TS。
- 移植 `hasLineOfSight`（`fanSees`、`rayReaches`），
  目标扫描对每个候选都撞它。
- `ground` 和 `block` 高度场
  以寻路网格同样的方式搬进 wasm 内存。
- `castRay` 是 double 上的 sqrt、除和比较：
  在 wasm 里 exact。
  角度 epsilon 和射线投出的次序必须一致，
  因为记下的格清单的次序就是 footprint。
- 测试：`sim-vision-cache-test`、
  `sim-vision-grid-test`、`sim-vision-test`、
  `sim-death-vision-test` 各两遍；
  一个新的 fuzz 逐格比较内核与 TS 网格，
  包括跨一次伐木。
- 门：只在第 1 阶段显示 `sim.fog` 未命中
  或 `canSee` 是实实在在一份时才做。
  `SightStamps` 可能已经拿走了大半。

## 第 5 阶段：目标搜索

按议题给的顺序做，因为头两步是 TS、可能就是全部胜利。

1. **扁平数组，仍是 TS。**
   `x`、`y`、`radius`、owner，
   以及一个 flag 字节
   （building、flying、invulnerable、critterGuise、
   magicSleep、dead）放在按稠密槽索引的 typed array 里，
   保持 **Map 插入序**，
   于是一次线性走恰好按 `this.units.values()` 那样拜访单位。
   距离那趟（`distSkip`）跑在数组上，
   只有幸存者才碰 `SimUnit`。量。
2. **那些槽上的一个空间网格**，也是 TS。
   这才是改变复杂度的那步：
   每个单位扫所有单位变成每个单位扫自己的邻域。
   平局靠在相等距离里选最低的槽保留，
   那正是 Map 序的意思。
   三次扫描在"界是否收窄"上不同
   （`nearestEnemy` 收窄、
   `attackMoveTarget` 不收），
   各自保留自己的规则。量。
3. **只有仍划算才上 Rust**：
   扁平数组上的距离那趟按槽序交回一份候选清单；
   `hostile`、`canAttack`、`canSee`、
   `leavesCampBe`、`targetError` 和其余留在 TypeScript，
   如议题所说。

测试：每次扫描对着它未被改动的参考、
在 fuzz 出来的世界上比（交回同一个单位，含平局），
然后再来一次整局哈希比较。

## "做完"长什么样

- 每个阶段的基线、之后数字和决定都在议题里。
- `pnpm test`、`pnpm typecheck`、
  回放/存档/确定性/LAN 测试
  在内核开与关时都过，
  且 CI 证明签入的内核与它的源码相符。
- 一份新的 `docs/sim-kernel.md`
  （怎么构建、exactness 规则、开关、怎么重新测量），
  以及 AGENTS.md 里指向它的一段。
- 工作落在这个分支上；
  合到 `main` 是第 3 阶段数字出来后开发者的决定。

## 给开发者的问题

1. 第 3 阶段那道杠（寻路各阶段砍掉三分之一）对吗，
   还是心里有一个目标场景和帧预算
   （比如 500 单位、20 Hz、N ms 以内）？
2. 签入内核字节 + CI 重新构建核对，
   还是每次 `pnpm build` 都构建 Rust？
   计划假定前者，于是没人需要 Rust 才能跑游戏。
3. 在这台机器上装 Rust
   （`rustup`、`wasm32-unknown-unknown`）
   从第 2 阶段起是必需的。
