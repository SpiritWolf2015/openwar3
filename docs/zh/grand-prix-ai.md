# Azeroth Grand Prix 上的 Computer+

[English](../grand-prix-ai.md) | 简体中文

`src/ai/plus/azeroth-grand-prix/` —— 给暴雪卡丁车地图
`Maps\FrozenThrone\Scenario\(8)AzerothGrandPrix.w3x`
玩的赛车手。动它任何部分之前先读本文。

## 它为什么存在

一个 scenario 完全不跑 melee 库，
于是没有脚本给电脑入座 —— 而这张地图压根没设想过有。
它 `war3map.j` 里每个循环都走八个赛车手、
问 `GetPlayerController(Player(n)) == MAP_CONTROL_USER`：
`InitializePlayer`（谁在板上有个位置）、
`StartPickingCart`（谁拿到选择器）、
`SortPlace`、`RefreshPlayerCheckPoints`、
`Lightning` 的目标。
在真实游戏里一个电脑座位拿不到车、也不在比赛里。

`MapViewerScene.startCustom` 按脚本认出这张地图
（`isGrandPrixScript` —— 它自己的四个触发器，
绝不是文件名），
并把大厅里 0–7 座位的电脑交给
`RtsController.startGrandPrixAI`。
每个电脑座位都拿到它，
不管 Advanced Options 开关怎么说：
经典 AI 是一套对战建造顺序，没东西可开。

常驻的 Computer+ 规则成立（docs/computer-plus.md）：
仅权威侧、**任何难度都不作弊**，
且 AI 文件里每个数字都是**我们的**；
每个地图事实都在 `map.ts` 里对照
它所来源的触发器或对象引用，
测试还会把运行中脚本自己的全局读回来与该文件核对。

## 入座：对脚本而言电脑是玩家

与 Extreme Candy War 同一手（docs/candy-war-ai.md）：
在 `runMapScript` 的 `onBoot` 里，
一个赛车座位上的电脑被以 `MAP_CONTROL_USER`
呈现给脚本。引擎什么都不授予
—— 地图自己的 init 随后给这个座位
选择器、车、multiboard 上的一行和它的圈数。

## 一屏看懂这张地图

- **圈数对话框。** `Trig_Prepare_for_Game` 问**一个**玩家
  —— 第一个在玩的座位 —— 要 3、4、5 还是 6 圈，
  在它回答前什么都不发生。
- **选择器。** 每个赛车手拿到一辆在基座上转的车
  和三个按钮：Previous（`A002`）、Next（`A00S`）
  以及自己的 Select。
  `udg_PickCartTimer` 给大家 30 s；
  所有人都选好就立刻开赛。
- **车只由方向键驱动、别无其他。** 每个赛车手八个触发器
  （`Turning_Left`、`Turning_Left_Released`，…
  `Deceleration_Stop`）挂在 common.j 的
  `EVENT_PLAYER_ARROW_*` 上，
  设 `udg_Turning` / `udg_Accelerating`，
  由 `Trig_Move_Cart_Actions`（每 0.05 s）做剩下的：
  速度 ± 模型加速度（逆着它滚的方向是两倍）
  − 阻力，以模型上限封顶；
  在按着转向键**且车在动**时朝向 ± 3°；
  然后把车沿该朝向以 `speed / 3`
  **SET** 出去，用带寻路的 `SetUnitPositionLoc`
  （若那里地面是 cliff level 4，
  `IsValidLocForVehicle`），否则它当场停死。
  车自己的移动速度是 0：没有指令能移动它。
- **所以转弯半径随速度增长。** 无论速度都是
  每秒 49°（每 tick 3°，
  减去车身落后于其朝向的部分：[`turning.md`](../turning.md)），
  这意味全速时（速度表 205 = 每秒 1367 世界单位）
  半径 1600 的圆 —— 比赛道还宽。
  过弯前刹车是绕过去的唯一办法。
- **停住的车不能转**（`CalcTurnSpeed` 在速度 0 时为 0）。
  车头顶墙时油门永远无用；出路是倒车。
- **3-2-1 允许你轰油门。** `CalcSpeed` 对一张
  `GAME_PREPARING` 的车本就在跑、
  只是移动被扣住，
  于是起跑线上按着的油门到 "GO" 时已是手里的速度。
- **34 个检查点**（`Trig_Init_Place_Check_Points`），
  各是一个点和朝向；车一到穿过它的那条线的另一侧
  就算"到达"（`ReachedCheckPoint`
  —— 一个半平面，里面没有距离）。
  按顺序访问，再次到检查点 0 即一圈，
  `CompletedAllLaps` 写 `udg_TimeUsed`。
- **道具。** 一个礼盒（`n00C`）
  把十二种之一掷进四个 SLOT 中第一个空的
  —— 骰子按名次灌铅：
  领先者掷出修理和地雷，队尾掷火箭和加速
  —— 而每个道具是四个技能、每槽一个，
  因为槽就是一个按钮（A、S、D、F）。
  按下它是 `Trig_Cart_Cast_Spell` → `CartUseSpell`。
  每一个都是 Channel 空壳；效果在脚本里。
  外加机枪（`A01U`，50 发，15 s 起）。
- **被毁不等于出局。** `Trig_Killed`
  飞一架直升机来、几秒后在旧车死处
  投一辆新车，槽为空。
- **两座桥**（`LT08`）把赛道架过河；
  它们的甲板读两岸的 cliff level
  （render/walkableHeight.ts），这正是它们成为路的原因。

AI 不使用、且已写明：**矿车路口**
（`gg_rct_CrossArea1/2` —— 两条长直道之间
跳过检查点 15–18 的通道，有矿车横穿）
和**维修区**（`gg_rct_Repairing_Area`）。
两者都是留给人去赌的。

## 怎么玩（`index.ts`）

一切经三道门之一，全都是人的：

| 什么 | 门 |
|---|---|
| 转向、油门、刹车 | `GrandPrixPort.arrow` → `Interpreter.firePlayerEvent` —— 与 `MapViewerScene.scriptArrow` 为键盘抬起的同一个 `EVENT_PLAYER_ARROW_*` |
| 选择器、四个槽、枪 | `execute`（`{ c: "cast", code: <技能 id> }`） |
| 圈数对话框 | `GrandPrixPort.clickDialog` → `Interpreter.fireDialogClick` |

车从不被我们下令、移动或转向。
它相信自己按着的键是从**脚本**读回来的
（`udg_Accelerating`、`udg_Turning`）而非记住，
因为 `Accelerate` 在另一个踏板踩着时忽略一次按下，
且一辆被毁的车不能让我们继续相信
一个地图已忘记的键。
它**读**的正是赛车手从屏幕上读的：
板（`udg_Places`）、速度表（`udg_Speed`）、
槽（`udg_CartPowerUps`）、弹药，以及车都在哪。

1. **对话框**（`dialogPass`）：地图若问这个座位，
   它 2–4 s 后回答 —— 三圈。
2. **选择器**（`pickPass`）：按几下 Next，
   然后按当前显示那辆车的 Select。
3. **起跑线**（`think`）：Normal 和 Insane
   在 3-2-1 期间按着油门；Easy 等着。
4. **赛车线**（`route.ts`，构建一次）：
   128 单位网格上的可开地面
   （cliff level 4 **且**可通行
   —— 脚本的移动是带寻路的）；
   从每个检查点到下一个的 A*，
   其中贴墙一步比走中间一步更贵；
   把线拉平滑、但不让它靠墙近于 330；
   每 64 单位一个采样；
   并在每个采样处按曲率给出一辆每秒转 49° 的车
   所允许的速度。
   一个检查点只吸附到其他人共用的那块地面
   —— 环的内场也是同一 level 的草地。
5. **速度计划**（`speedPlan`，按座位）：
   那个弯道上限 × 该档的胆量，
   以模型的上限 × 该档的节奏封顶，
   然后用脚本自己的刹车
   （每 tick 两倍加速度）**倒着走**一遍，
   好让车到弯时已经够慢。
6. **驾驶**（`drivePass`）：在线上找到自己
   （`locate` —— 只在它原来位置的前方一点，
   于是路口不会把它放到另一条路上；
   迷失时用脚本自己的检查点所同意的任意位置）；
   朝路前方一点操舵，越快看得越远，
   在路有宽度处横向移进自己的**车道**
   （八辆车一条线上会互相撞到速度的三分之一
   —— 脚本把一次推挤读成侧滑）；
   按计划油门、滑行或刹车。
7. **撞墙**：速度表 0.7 s 内低于 12
   → 0.9 s 倒车、方向盘打反
   （倒车时脚本把车朝按键相反方向转）。
8. **道具**（`itemPass`），各在它值点什么时按下，
   并经过该档的反应时间：

   | 道具 | 何时按下 |
   |---|---|
   | Repair Kit | 生命低于该档的线（30 / 45 / 60 %） |
   | Engine Boost | 高于半速且前方有 1700 直路 |
   | Specklefrogg's Rocket | 不在领先（它飞向领先者） |
   | Electric Justice | 不领先，或 1500 内有对手 |
   | Uther's Blessing | 450 内有对手（它让碰到的东西打转），或生命低于 35 % |
   | Ethereal Cloak | 领先，或生命低于 40 % |
   | Blaze、Mine、Web Trap | 我方这段路上后方 120–1200 有对手 |
   | Sheepedo | 前方 150–1400 有对手、在一个锥内 |
   | Carrion Swarm | 前方 800 内、侧向 250 有对手 |
   | Blizzard | 对手在其 500 圆内、`speed × 5` 前方（`DoBlizzard`） |

   一个道具被捏得比该档的囤积时间久也会照按，
   于是四个满槽不会让它不去捡第五个
   （除非真能派上用场，Repair Kit 会留着）。
9. **枪**：它所射的那条 200 宽、1500 长车道内有对手
   （`UnitCatchGunFire`），连发。

## 难度（`profile.ts`）

| | Easy | Normal | Insane |
|---|---|---|---|
| 每多久看一次 | 0.2 s | 0.1 s | 0.05 s |
| 直道节奏 | 80 % | 92 % | 100 % |
| 弯道胆量 | 70 % | 85 % | 97 % |
| 指望刹车 | 50 % | 70 % | 90 % |
| 抢跑 | 无 | 有 | 有 |
| 反应（道具、枪） | 1.5–3 s | 0.5–1.2 s | 0.1–0.3 s |
| 囤一个道具 | 12 s | 20 s | 30 s |
| 枪连发 / 间隔 | 1 / 3 s | 2 / 1.5 s | 3 / 0.6 s |

## 回放、存档、LAN

- **回放。** 一个电脑的按键和对话框点击
  是脚本**输入**、像任何人的一样被记录
  （`Interpreter.inputTap`，在 AI 阶段）；
  它的按钮按下是 `Authority.execute` 处的指令。
  AI 在回放时不思考。
- **存档。** `GrandPrixAi` 已注册
  （`game/save/classes.ts`）；
  赛车线、速度计划和 port 是 transient，
  加载后第一次看时重新找到。
- **LAN。** 与每个 AI 一样仅权威侧。

## 测过

`tools/tests/ai-plus-grandprix-test.cjs`（在 `pnpm sim:test` 里）
无头跑**真实**的 `war3map.j`
（`tools/grandprix-harness.cjs`：
真实解释器跑在地图自己的 w3e 和 wpm 上的真实 SimWorld 里），
带八个 Computer+ 座位，断言
`map.ts` 与脚本全局相符、
赛车线是一条穿过全部 34 个检查点的闭合路、
没按键时什么都不动（对照组）、
**每个座位都在一个推导出的界内跑完三圈**
—— 一圈 107 030 世界单位，
全速无弯是 `laps × length ÷ (top × 20/3)`
≈ 205 下 235 s，没人能比这更快，
且 Insane 须在 1.5× 内到家、Normal 1.6×、Easy 1.9×
—— Insane 赢 Easy，
以及道具和枪被使用、且领先者从不发火箭。
在那里实测：Insane 256–294 s、
Normal 281–306 s、Easy 351–358 s；
375 游戏秒约 30 s 跑完。

harness 没有技能注册表、也不盖树：
一次 cast 被作为它的法术事件抬给脚本
（地图听的全部），
空壳施法者的 buff 从不落地，
两座桥的甲板以 rect 陈述。
实机对局里这些全有 —— 见下。

## 实机验证

`?dev&map=AzerothGrandPrix&ai=plus-normal&observe`
（每个座位都是电脑、本机观战），
CDP 上的无头 Chrome、Sim Speed 6×，
从运行中的脚本读 `udg_TimeUsed`。
这里 buff 落地、树立着、
羊和矿车在路上、车真的互相射击：

| 八个座位都是 | 第一个到家 | 最后一个到家 |
|---|---|---|
| Normal | 299 s | 345 s |
| Insane | 262 s | 339 s |

每个座位都答了对话框或选了车、
以速度离开起跑线
（GO 后五秒 Normal 速度表读 182–193），
并跑完全部三圈；
两趟都没有脚本错误、也没有未实现的 native。
同一档内部的离散是**比赛** —— 八辆带火箭的车
—— 而不是驾驶：独自在路上一个 Normal 座位 92 s 一圈。
