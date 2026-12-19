# 运输单位 —— 地精飞艇与船（议题 #128）

[English](../transports.md) | 简体中文

运输单位是一个**会移动的货舱**。货舱本身就是
Orc Burrow 和 Entangled Gold Mine 已经在用的机制
（`SimUnit.garrison` / `garrisonCap`、`issueGarrison`、
`tickGarrison`、`enterHost`）；
运输单位额外加的是：它去接乘客、
在放下任何人之前必须问清自己底下是什么、
以及在信息面板里展示货舱。

## 数据（全部，以及它们在哪）

| 行 | 是什么 | 要紧的字段 |
|---|---|---|
| `Sch3`（代码 `Acar`） | Cargo Hold (Transport) —— Goblin Zeppelin `nzep`、air barge `uarb` | `DataA1` = **8** 座，`Area1` = **250**，`Dur1` = **0.5** |
| `Sch5`（代码 `Acar`） | Cargo Hold (Ship) —— `hbot` `obot` `nbot` `etrs` `ubot` | `DataA1` = **10**，`Area1` = 250，`Dur1` = 0.5 |
| `Aloa` / `Slo3` | **Load** —— `BTNLoad`，Buttonpos 0,2，热键 L，`Order=load`，targs `ground,friend` | "Loads a targeted friendly land unit." |
| `Adro` / `Sdro` | **Unload All** —— `BTNUnLoad`，Buttonpos 1,2，热键 U，`Order=unload` | "Unloads all carried units **at a target location**." —— 一个 POINT 指令 |
| `Adri` | Unload Instant（仅 Entangled Gold Mine） | 就地立刻清空货舱 |
| `UnitData.cargoSize` | 一名乘客**占**的座位 | Mortar Team、Demolisher、Kodo、Glaive Thrower、Meat Wagon、Sapper = **2**；Siege Engine、Mountain Giant = **4** |
| `war3skins` 的 `CargoBackdrop` | `human-transport-slot.blp` —— 一个 64×64 金框口袋 | 每座画一次 |
| `[Errors]` | `Canttransport` "Unable to load target."、`Noroom` "Cargo capacity unavailable."、**`Cantland` "Unable to land there."** | 三种拒绝 |

FDF（`SimpleInfoPanelCargoDetail`）只带名字和描述字符串；
口袋网格是引擎自己的布局，与训练队列的槽位同理。
它的形状是从议题上的参考截图读出来的：飞艇八个是 2×4。

`Achd` "Cargo Hold Death" 不带美术，
而决定谁随货舱一起完蛋的正是这一行：
整个安装里恰好只有两个单位披着它
—— Goblin Zeppelin `nzep` 和 air barge `uarb`
（"Sch3,Achd,Aloa,Adro"）——
所以一个死掉的运输单位带走它的货物（`kill`）。
**没有**这一行的货舱只是打开：
Orc Burrow（"Abds,Aspi,Abun,Abtl,Astd,Arbr"）
和 Entangled Gold Mine 都没有 `Achd`，
于是拆掉一个会把里面的成员活着放出来
（`unloadBurrow`，落在建筑刚不再占用的 footprint 上），
而不是把它们埋掉。

## 怎么玩

- **登船是一次会合**（`issueLoad` / `issueGarrison(…, meet)`、
  `tickLoad`）。Load 按钮、以及选中运输单位时
  对某单位右键，都是运输单位的指令：
  它出发去接乘客（`chase`），同时乘客向它走来，
  谁先进入 `inHostReach` 谁就把距离收拢
  —— `tickGarrison` 在半步中登船并随宿主移动重新瞄准。
  选中单位时对运输单位右键（`boardTransport`）
  是从另一端发起的同一次会合，
  但只招来**闲置**的运输单位；
  一个正驶向某处的会保留自己的指令，
  乘客得走完全程。
  瞄准的乘客上船后，`tickLoad` 继续找
  仍在向它走来的最近的其他单位，
  于是一队人是被收拢起来的、而不是被逼着走完路。
  **船**去不了乘客所站之处，
  于是它驶向自己的**泊位**（`fetchPassenger` / `berthNear`）：
  船自己那片水域里离乘客最近的水面，
  随乘客行走每秒重取几次。
  追乘客在内陆的那个点找不到水路，
  船会抛锚停着、乘客走完全程
  —— 读起来像跟随，不像接人。
- **货舱有 Targets Allowed**（`issueGarrison`）。`Sch3`/`Sch5`
  是 `ground,friend,vuln,invu,nonsapper`，
  像法术一样经 `targsKindError` 读取，
  于是一个 Goblin Sapper（`UnitBalance` 的 `type` "Sapper"）
  在门口被拒 —— 议题 #362。
- **仅限地面单位**（`SimWorld.mayRide`）。Load 行自己的话是
  "Loads a targeted friendly **land** unit"，
  而货舱的 `ground` 标志并不说这件事：
  一艘**船**是作为 ground 被瞄准的（弓箭手能射护卫舰），
  于是单看标志列表会让一艘暗夜精灵护卫舰
  驶进一条运输船。
  乘客不是建筑、不是飞行单位、也不是 `waterborne`
  （movetype `float`）；两栖的 Naga 仍能乘坐。
  右键登船、右键装载和 Load 按钮问的是同一个问题。
- **数座位，不数人头**（`garrisonLoad`、`holdRoom`）。
  满舱在门口拒绝；命令卡在 `holdRoom <= 0` 时灰掉 Load，
  右键只送装得下的那么多。
  Entangled Gold Mine 反而**藏起**它的两个
  （在 Wine 下真实 1.30.4 客户端上所见）：
  空矿在 0,2 只显示 `Slo2` Load Wisp，
  半满时显示 Load Wisp 和 1,2 的 `Adri` Unload All，
  满时只显示 Unload All。
  它的货舱行 `Aenc` 也带一对 `Art`/`Unart`，
  而游戏从不画它 —— 货舱是 `Abun`/`Acar` 的孪生，
  不是一个按钮。
- **卸载要问地面**（`dropSpot`）。一个运输单位只能把乘客
  放在货舱中心 `Area1` 范围内、**乘客**能站的一格上
  —— 湖上或森林上的飞艇留着它的货，
  海上的船留着它那一队，
  岸边的船把它们放到沙滩上。
  每种非玩家的出路（宿主死亡、`RemoveUnit`、Stand Down）
  保留旧的无限搜索，
  因为一队被活埋的人比站在几格之外更糟。
- **点槽位**（`unloadOne`、`unloadone` 指令）
  在货舱所立处放下**一名**乘客；
  被拒时以金色文字和错误音回应 `Cantland`。
  这样放出的 Burrow 农民回去干活
  （`resumeGarrisonJob`），与 Stand Down 送它时一样。
- **Unload All 是点指令**（`issueUnloadAt`、`tickUnload`，
  order `unload`）。运输单位去那里
  （船的目标吸附到最近的水面 —— `findPath` 做这件事），
  并按每 `Dur1` 一具身体放下货物。
  到达时无处可落：指令结束、货物留着，
  所有者经 `drainRefusals` 听到 `Cantland`
  —— 那条唯一的 sim→HUD 拒绝通道，
  给一条 sim 接受了、随后不得不放弃的指令。
- **舱内生活继续。** 一个乘客是 `inBurrow`
  且不在场上（`isOffField`），
  于是没有 UI 能寻址它，
  但每个让单位老去的时钟仍在跑：
  中毒继续跳，而一个降到零的乘客死在舱内
  并离开名册（`kill`）。

## 面板

`SelectionInfo.cargo`（仅所有者一侧 —— 敌人的货舱什么都不显示）
按登船顺序列出乘客及各自占的座位；
`ui/hud.ts` 的 `renderCargo` 把它们排进
`cargoSlots` 口袋，每行 4 个（船的十个是 5 个）。
一个宽单位横跨它的 `size` 个口袋：
图标和血条在第一个，其余是**压暗**的同一图标
（同尺寸、同血条），
于是读起来是"这个占两个座位"而不是"有两个这个"。
只要有人 aboard，面板就取代属性行，
最后一个下去的那一刻属性行回来。

## 音效

每一具上船或下船的身体都播一次货舱自己的
`Effectsound` —— `LoadUnload`
（`Units\NeutralAbilityFunc.txt` 里的 `[Acar]`、`[Sch3]`、
`[Sch5]` 和 Burrow 的 `[Abun]`），
`UI\SoundInfo\AbilitySounds.slk` 把它解析为
`Abilities\Spells\Other\LoadUnload\Loading.wav`。
Entangled Gold Mine 的 `[Aenc]` 不点名任何音效，
于是一个 wisp 去干活是静默的。
只有货舱的**所有者**听得见。
`render/mapViewer.ts` 里的 `playCargoSounds`
逐帧从驻军名册读它、而非从 sim 事件读，
于是一个 LAN 客户端（快照名册、无 sim）
听到的与主机一样；只有**活着**的乘客算数，
所以一个连货一起被击落的运输单位，
或一个被夷平的 burrow 放出成员，什么都不播。

## 检查

`tools/sim-transport-test.cjs`（在 `pnpm sim:test` 里）
钉住会合、仅闲置的招手、合法落点、
点卸载及其半秒节拍、船在岸边登陆、
乘客死于舱内，以及座位计数。
