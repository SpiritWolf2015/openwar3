# Phase 7 —— 触发器 / JASS 执行计划

[English](../phase7-triggers-jass-plan.md) | 简体中文

> **状态与进度：** 见 **[`triggers.md`](../triggers.md)**
> —— 活的跟踪表（议题 #33）。
> 目前 lexer/parser（7.0）、解释器 + `config()`（7.1）、
> 以及 `CreateUnit`/`CreateAllUnits` 启动（7.2，无头）
> 都**已完成**，
> 且自定义地图现在把预置玩家单位以有所有权的方式种下，
> 好让本地玩家有视野（该议题所报的 bug）。
> 本文是架构/设计；`triggers.md` 是已建成的东西
> 及如何验证（`pnpm jass:test` / `pnpm jass:coverage`）。

**目标：** 运行一张 Warcraft III 地图自己编译出的脚本，
让引擎按真实游戏的方式把地图搭起来
—— 而非我们的硬编码对战名册。
这是"理解并翻译触发器"那份工作；
melee/custom *分类*（Phase 6.5）已完成
—— 见 [`wc3-data-formats.md`](../wc3-data-formats.md)
和 `src/world/mapKind.ts`/`triggers.ts`。

两颗北极星，按顺序：

1. **自定义 / 情景地图变得可玩**
   —— 它们的起始单位、英雄、资源、区域和规则
   来自 `war3map.j`；
   今天 `mapViewer.startCustom` 跳过 melee init、只是渲染。
   跑脚本才是让 Warchasers 之类真正*可玩*的东西。
2. **对战地图由自己的触发器跑**
   —— 一份 melee `war3map.j` 调标准的
   `Melee*` 库，
   那是"城镇大厅 + 5 工人 + 起始金币"的真实来源。
   经脚本达到与我们当前硬编码 `startMelee` 的一致，
   就证明了解释器，随后删掉硬编码名册。

> **最高准则仍适用**（见 `AGENTS.md`）：
> 贴合原版；查来源；就近引用。
> 以及**法律边界**：
> 为*行为*研究 Warsmash 的 JASS 解释器，
> 绝不搬它（GPL）的代码。
> 交付零暴雪代码
> —— `common.j`/`blizzard.j` 在运行时从**用户自己的**
> MPQ 读取，绝不随包附带。

---

## WC3 实际怎么跑一张地图（对照真实游戏数据核对过）

一张地图的触发器
—— GUI 的或手写的
—— 被 World Editor 编译成**一份引擎运行的脚本**：
`war3map.j`（JASS；Reforged 上是 `war3map.lua`）。
GUI 文件 `war3map.wtg`/`.wct`
仅供编辑器、从不运行。
脚本叠在随游戏 MPQ 附带的两份暴雪库上
（补丁胜出），两者**已确认存在**：

| 文件 | 位置（War3Patch.mpq → War3.mpq） | 是什么 | 实测 |
|---|---|---|---|
| `common.j` | `Scripts\common.j` | **native** 声明 + 句柄**类型** + 常量 | 1160 个 native、91 个类型 |
| `blizzard.j` | `Scripts\blizzard.j` | 建在 native 之上的 JASS **库**（`...BJ` 函数 + `Melee*` 库） | 923 个函数 |
| `war3map.j` | 每张地图内部 | 地图自己的 `config()` + `main()` + 其触发器 | —— |

**类型层级**（取自 `common.j`，根 → 叶）：
`handle → agent → widget → unit`
（还有 `destructable`、`item`）；
`agent` 还引出 `player`、`group`、`force`、
`trigger`、`timer`、`location`、`region`、
`rect`、`effect`、`sound`、`ability`、
`boolexpr`（→ `conditionfunc`/`filterfunc`）、
`unitpool`、`hashtable`，…
多数 `...type`/`...state`/事件 id
是普通 `handle` 枚举。
句柄是不透明的
—— 把它们建模成指向运行时**句柄表**的整数 id。

**引擎的调用序列**（每张地图，在 PlunderIsle 上核对过）：

```
config()   // SetMapName/Description、SetPlayers、SetTeams、SetGamePlacement、
           // DefineStartLocation(i,x,y)、InitCustomPlayerSlots、SetPlayer*(...)
main()
  SetCameraBounds(...) / SetDayNightModels(...) / NewSoundEnvironment / SetAmbient*Sound / SetMapMusic
  CreateAllUnits()             // 为每个预置单位 CreateUnit(...)（镜像 war3mapUnits.doo）
  InitBlizzard()               // 库引导
  InitGlobals()                // 地图的全局变量
  InitCustomTriggers()         // CreateTrigger + TriggerRegister*Event + TriggerAddCondition/Action
  RunInitializationTriggers()  // 触发 "map initialization" 触发器（melee：Melee* 库）
```

随后引擎**泵事件**：
注册过的触发器在单位/玩家/区域/计时器事件上触发；
每次触发设置线程局部的**事件响应**
（`GetTriggerUnit`、`GetTriggeringTrigger`、
`GetChangingUnit`，…），
动作读它们。

---

## 真实地图实际用什么（全部 161 张附带地图 `war3map.j` 的扫描）

整个语料中只出现 **1160 个 native 里的 335 个**
—— 按需实现、用得最多的先来。
按使用它们的地图数排前几的 native
（这些附带地图偏向 melee，
于是 config/melee-bootstrap 那一组占主导；
触发器/事件核心紧随其后）：

- **地图配置**（`config()`）：`Player`、
  `SetPlayers`、`SetTeams`、`SetGamePlacement`、
  `DefineStartLocation`、`SetPlayerStartLocation`、
  `SetStartLocPrio(Count)`、`ConvertPlayerColor`、
  `SetPlayerColor`、`SetPlayerRacePreference`、
  `SetPlayerRaceSelectable`、`SetPlayerController`、
  `SetPlayerTeam`。
  *（全部可与 `war3map.w3i` 核对，
  我们本就解析它 —— 一个免费的正确性 oracle。）*
- **镜头 / 环境**（`main()`）：`SetCameraBounds`、
  `GetCameraMargin`、`SetDayNightModels`、
  `NewSoundEnvironment`、`SetMapMusic`
  （+ BJ 的 `SetAmbientDaySound`/`SetAmbientNightSound`）。
- **世界启动**（`CreateAllUnits()`）：`CreateUnit`
  （161/161 张地图，约 25k 次调用）、
  `SetUnitColor`、`SetUnitAcquireRange`、
  `SetResourceAmount`（金矿）、`SetUnitState`、
  `IsUnitHidden`、`ChooseRandomItemEx`、
  `UnitDropItem`
  （+ BJ 的 `RandomDistReset/AddItem/Choose`）。
- **触发器/事件核心**（`InitCustomTriggers()` + 运行时）：
  `CreateTrigger`、`TriggerAddAction`、
  `TriggerAddCondition`、`TriggerRegisterUnitEvent`、
  `DestroyTrigger`、`GetTriggerUnit`、
  `GetTriggeringTrigger`、`GetChangingUnit(PrevOwner)`
  （+ BJ 的 `ConditionalTriggerExecute`）。
- **Melee 库**（`blizzard.j`，约 150/161 使用）：
  `MeleeStartingVisibility`、`MeleeStartingHeroLimit`、
  `MeleeGrantHeroItems`、`MeleeStartingResources`、
  `MeleeClearExcessUnits`、`MeleeStartingUnits`、
  `MeleeStartingAI`、`MeleeInitVictoryDefeat`
  —— 每个都建在上述 native 之上。
- **自定义地图额外项**（地图较少，但情景需要）：
  `Rect`/`GetRectCenter`（区域）、group/force、
  `IssueImmediateOrder`、
  天气（`AddWeatherEffect`/`EnableWeatherEffect`）、
  音效（`CreateSound`，…）。

> **交付物 0 —— native 覆盖率工具。**
> 把那次一次性扫描变成
> `scripts/native-coverage.cjs`：
> 解析 `common.j` 取 native、
> 扫一批地图的 `war3map.j`、
> 按使用量排序打印*未实现*的 native。
> 每个里程碑后重跑它来挑下一批。
> （原型在会话的临时草稿里。）

---

## 架构 —— 一个新的 `src/jass/`

保持它是一份干净、自包含的解释器，
与我们的 sim 之间只有一层薄桥
（于是 sim 保持引擎无关）。

```
src/jass/
  lexer.ts        // JASS token：关键字、标识符、int/real/string/rawcode ('hfoo') 字面量、运算符、换行
  parser.ts       // → AST：globals、native 声明、functions、locals、set/call/if/loop/exitwhen/return、exprs
  ast.ts          // 节点类型
  interpreter.ts  // 树遍历求值：调用栈、locals、globals、数组、短路 and/or、类型强制
  values.ts       // JASS 值模型：integer|real|string|boolean|handle(id)|code(fnref)；句柄表
  natives/        // native 名 → JS 实现，按子系统分组（config、unit、trigger、camera、sound、region…）
    index.ts      // 注册表；未实现的 native = 记一次日志 + 安全默认值（绝不把地图硬崩掉）
  runtime.ts      // GameContext：玩家、句柄表、触发器/事件注册表、事件响应（线程局部）栈
  bridge.ts       // GameContext ↔ 我们的引擎：SimWorld/RtsController/MapViewerScene 操作（创建单位、设金币…）
  index.ts        // loadAndRun(mpq, engineHooks)：读 common.j+blizzard.j+war3map.j、解析、跑 config()+main()
```

**语言表面**（整套 JASS 语法 —— 很小）：
`globals…endglobals`、`native`/`function…endfunction`、
`local`、`set`、`call`、`return`、
`if/elseif/else/endif`、`loop/exitwhen/endloop`、
数组（`array`）、`constant`、
运算符（`+ - * / == != > >= < <=`、
`and or not`、字符串 `+`）、
rawcode 字面量（`'hfoo'` → int）、
`null`、`true`、`false`、
作为 `code`/`boolexpr` 的函数引用
（`Condition(function Foo)`、`Filter(...)`）。
无闭包、无类。
形式语法/类型/数组上限规则
以及可检索的 native API，
见 [`REFERENCES.md`](../REFERENCES.md#jass-scripting-references)
里的 **JASS scripting references**
（JASS Manual 的 BNF 给 parser；
Jassbot 用于 native 查找）
—— 但用户 MPQ 里的
`common.j`/`blizzard.j` 才是精确签名的权威。

**事件/派发模型：**
`TriggerRegister*Event` 在 `runtime` 里记录
`(eventType, params) → trigger`。
sim 抬起引擎事件
（单位死亡/进入区域/指令下达/计时器到期）
→ `runtime` 找匹配的触发器、
压入事件响应、
求值条件（boolexpr）、
跑动作。
从既有 sim tick（`rts.tick`）泵，
于是触发器与模拟保持 lockstep
（对未来的服务器权威多人很重要
—— 确定性）。

**桥，而非分叉：**
native 调一个被注入的 hooks 对象上的小操作
—— `createUnit(typeId, player, x, y, face)`、
`setPlayerGold(p, n)`、
`setResourceAmount(unit, n)`、
`issueOrder(unit, order, target)`，…
实现在 `SimWorld`/`RtsController`/`MapViewerScene` 之上。
解释器从不直接 import 渲染器。

---

## 里程碑（各带一个具体的退出检查）

**7.0 —— Lexer + parser。** 把 JASS 分词/解析成 AST。
*退出：* 以零错误解析 `common.j`、
`blizzard.j` 和**全部 161** 张附带的
`war3map.j`（一个无头语料测试）。

**7.1 —— 解释器核心 + `config()`。**
globals/locals/functions/expressions/控制流；
把 config native 实现成记录进一份 `MapSetup`。
*退出：* 跑 `config()` 复现地图的玩家、
队伍和起始位置
—— 断言**等于 `parseMapInfo` 从
`war3map.w3i` 读到的**
（如 PlunderIsle → 2 玩家、
2 个在已知坐标的起始位置）。

**7.2 —— 世界启动 native → sim。**
经桥实现 `CreateUnit`、`SetResourceAmount`、
`SetUnitAcquireRange`、`SetUnitColor`、
`SetUnitState`、玩家状态。
跑 `main()` → `CreateAllUnits()`。
*退出：* 一张自定义地图的预置单位
成为由脚本创建的**活的、可选的 sim 单位**
（与我们既有的 `war3mapUnits.doo` 解析
交叉核对数量/位置 —— 它们应当吻合）。

**7.3 —— 从触发器跑 melee（一致性门）。**
加载 `blizzard.j`；跑一张 melee 地图的
`main()` → `RunInitializationTriggers()`
→ `Melee*` 库，
生成城镇大厅 + 工人 + 起始金币/木材。
在硬编码 `startMelee` 旁边加 feature flag。
*退出：* 经脚本启动的 PlunderIsle
产出与今天 `startMelee` **相同**的
起始单位/资源。
随后让硬编码名册退役。

**7.4 —— 触发器/事件运行时。**
`CreateTrigger`/`TriggerRegister*Event`/
条件/动作/事件响应/计时器，
从 sim tick 泵。
*退出：* 一条脚本化的自定义地图触发器
在游戏内端到端触发
（如"单位进入区域 → 创建单位"
或一个胜利条件），
在浏览器里验证。

**7.5 —— 广度 + Lua（推迟）。**
用覆盖率工具逐图扩大 native 覆盖。
只在瞄准 1.31+ 时加一条 `war3map.lua`
路径（Reforged）。
高级 native（multiboard、gamecache、
过场、对话框）随地图需要再加。

---

## 与既有代码的集成

- `src/render/mapViewer.ts`
  —— `startCustom` 变成"加载 + 跑地图脚本"
  （Phase 7.2+）。`startMelee` 保留硬编码名册
  到 7.3 的一致性门，随后在 feature flag 之后
  委托给脚本。
- `src/main.ts`
  —— `info.isMelee` 分支已经是正确接缝；
  7.3 落地后两条路汇合到"跑脚本"。
- `src/sim/`
  —— 加上桥所需的小操作
  （创建/杀死/下令/所有者/资源）；
  抬起触发器运行时所订阅的引擎事件。
  让 sim 对 JASS 无知。
- `src/world/triggers.ts`
  —— 本就读编译后的脚本；扩展它
  （或 `src/jass/index.ts`）
  经 VFS 也从已挂载安装取
  `common.j`/`blizzard.j`。

## 测试

- **解析语料：** 每张附带的 `war3map.j`
  + `common.j` + `blizzard.j` 都干净解析
  （7.0，永久回归）。
- **native 覆盖率工具：** 按使用量给未实现 native 排序；
  决定"我们为地图 X 准备好了吗？"。
- **Oracle：** `config()` 对 `war3map.w3i`；
  `CreateAllUnits()` 对 `war3mapUnits.doo`；
  经脚本的 melee 对 `startMelee`。
- **无头解释器单测**按 native 组；
  任何有可见/定时效果的东西
  （事件、胜利、过场）做**浏览器内**确认。

## 风险 / 非目标

- **native 面很大（1160）**
  —— 但只用到 335 个，
  而几十个就能解锁 melee + 基础自定义地图。
  懒实现；
  未实现的 native 绝不硬崩
  （记一次日志 + 安全默认值）。
- **性能：** 树遍历解释器对触发器的量足够
  （事件稀疏）；
  只有一张热门自定义地图证明相反时才优化。
- **确定性：** 从固定 sim tick 跑触发器，
  并给我们带种子的 RNG 用于 JASS
  `GetRandomInt/Real`
  —— 未来的服务器权威多人所需。
- **现在不做：** Lua/Reforged、
  AI 脚本（`common.ai`/`.ai`）、
  超出我们已加载部分的
  World Editor 自己的对象编辑器覆盖，
  以及任何暴雪代码复用
  （仅行为，按 `AGENTS.md`）。

## 推荐顺序

1. `scripts/native-coverage.cjs`（交付物 0）。
2. Lexer+parser → 语料解析（7.0）。
3. 解释器 + `config()` oracle（7.1）。
4. `CreateUnit` 桥 → 自定义单位活起来（7.2）。
5. `blizzard.j` + melee 一致性，
   让硬编码名册退役（7.3）。
6. 事件运行时 + 一条真实自定义触发器（7.4）。
7. 按需扩大覆盖（7.5）。
