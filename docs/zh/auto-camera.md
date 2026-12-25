# 自动镜头（观战者）

[English](../auto-camera.md) | 简体中文

议题 #167。一个观战者 —— Custom Game 界面的 Observer Mode，
或一局 LAN 游戏 Observers 板凳上的一个座位
（`MeleeConfig.observer`）—— 会得到一个 **Auto Camera** 复选框，
观战者 HUD（议题 #168、[`docs/observer-hud.md`](../observer-hud.md)）
把它立在自己的选择面板上方、不放在任何自己的面板上。
勾上后镜头自动平移到对局里最有趣的部分。它**默认勾选**
（`AutoCamera.enabled`）—— 这是我们的、不是游戏的：
一个没碰过它的观战者就是想被带着看对局。

## 控件是游戏的

`UI\FrameDef\UI\ObserverPanel.fdf` 里本就有它：
`ObserverCameraCheckBox`，一个 0.02 见方的 SIMPLECHECKBOX，
披着 `ReplayCheckBoxNormal` / `ReplayCheckBoxPressed` /
`ReplayCheckBoxCheck`（war3skins —— 各种族的 EscMenu 复选框美术），
以 `REPLAY_CAMERA` 为标签，
而 `GlobalStrings.fdf` 把它拼写为 **"Auto Camera"**，
在 `ObserverPanelStringTemplate` 里（MasterFont 0.008、
金色、黑色投影）。HUD 画的就是那个
（`Hud.buildAutoCameraBox`、style.css 里的 `.hud-autocam`）。
只有它的**位置**是本议题的：FDF 把观战者面板停在低处、
控制台旁边。

## 它做什么则是我们的

安装里没有任何东西说明游戏的自动镜头如何挑选，
所以 [`src/game/autoCamera.ts`](../../src/game/autoCamera.ts)
里每条规则和每个数字都是我们的，并且都写明了：

- **英雄与军队是焦点，英雄优先。** 一个英雄算
  `HERO_WEIGHT`（15）个士兵 —— 原本是 6，
  于是一支待在基地里的七人军队压过了独自打野的英雄；
  开发者要求跟的是英雄而不是单位。
  同一权重也把一支军队的取景拉向随行的英雄。
  工人、建筑和野怪在它们身上**发生点什么**之前不算分。
- **战斗优先。** 一个在交战中的单位算 `FIGHT_WEIGHT`（3）倍，
  而有两名或更多**玩家**在打的地方再乘 `CLASH_BONUS`（1.5）。
  "在交战中"是 `inCombat`（它过线）
  或在最近 `HURT_MEMORY`（3）秒内掉过血
  —— 由镜头自己根据它能看见的血量测出，
  于是袭矿和烧基地在 LAN 客户端上和主机上一样算分。
- **它不常平移。** 一次平移之后无论别处起了什么，
  都保持 `MIN_HOLD`（7）秒
  —— "即便兴趣点变了，每次平移之间也必须有个间隔"
  —— 且一个新地点必须比正在看的高出
  `SWITCH_MARGIN`（1.35×）才换。
  两次平移之间它**跟随**所在的那场动作，
  那是同一个兴趣点、不是一次新平移。
  跟随是**锁定**而非缓动（开发者的决定）：
  扫描记住一个地点以哪些单位为中心（`Spot.members`），
  每帧镜头坐在它们**此刻**所立位置的加权中心上，
  并像 Ctrl+C 的锁定骑住一个单位那样**骑**着它
  （答案带着 `ride`，渲染器把它交给同一个
  `easeFocusTo` 弹簧，45 ms，按游戏时钟）。
  旧的 0.6 s 缓动会拖在行军军队后面，
  而锁定到扫描自己的中心则会以半秒为步长移动。
  一次平移的终点跟着同一个活中心，
  于是平移落地时锁定不会跳。
- **干脆，远处则直接切。** 一次平移是按距离在
  `PAN_MIN`..`PAN_MAX`（`PAN_SPEED` 4500/s 下 0.45–1.1 s）
  之间做的 smoothstep 缓动 —— 比第一刀（0.9–2.4 s）
  减半，那版太飘。远于
  `SNAP_DISTANCE`（3000，开发者定的数）的目标直接**切**过去：
  滑过整张地图除了空地什么也展示不了。
- **对战开局是一次基地巡览。** 0:00 时什么都不算分
  —— 工人和建筑不算分 —— 于是镜头待在起始处不动，
  然后钉在第一个训练英雄的基地上，
  从不展示另一个玩家的建造顺序。
  在对战地图上（`meleeOpening`，由 `beginMatch` 设定），
  对局时间前 `OPENING_TIME`（150）秒内，
  每 `OPENING_DWELL`（9）秒在各玩家基地间切换，
  从离镜头最近的那个开始。
  一个基地是该玩家建筑与工人的中心，
  只找一次 —— 一座大厅、它的矿和五个工人就框住了整个经济。
  只有两名**玩家**之间的战斗（clash）能提前结束巡览；
  一个英雄打野不能。自定义地图没有巡览。
- **观战者的手赢。** 镜头的任何其他移动
  （按键、边缘、小地图、英雄键）都会因焦点不在
  自动镜头留下的位置而被察觉；它让开
  `MANUAL_GRACE`（6）秒，然后重新环顾。
  `confirm` 在地图钳制之后调用，
  于是一个被钳制拉回的边缘地点不会被误认成观战者的手。
- **脚本压过它。** 地图脚本镜头活动或用户控制关闭
  （过场）期间它不跑。

一个"视图"是某地点周围 `VIEW_RADIUS`（800）；
最佳地点是把每个加权单位的邻域作为中心试一遍、
返回其加权质心。它每 `SCAN_PERIOD`（0.5 s）环顾一次。

## 测试

- `tools/tests/auto-camera-test.cjs`（在 `pnpm sim:test` 里）钉住：
  英雄压过安静基地、带缓动起手的干脆平移、
  超过 `SNAP_DISTANCE` 的直切、孤身英雄压过闲置军队、
  开局巡览（两个基地轮到、clash 结束它、自定义地图没有）、
  平移之间的保持（别处更大的战斗要等它；
  一对来回翻转的战斗不被打成乒乓）、跟随行军军队、
  为观战者的手让开，以及一个受伤工人算作交战。
- 实机：`?dev&map=EchoIsles&observe` 把每个可玩槽位
  都入座为电脑（`&ai=`，默认 Normal），
  本机作为观战者（`devBoot.ts` 的 `observeConfig`）。
