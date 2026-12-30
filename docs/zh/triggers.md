# 触发器 / JASS —— 实现进度跟踪

[English](../triggers.md) | 简体中文

> **这是触发器系统（issue #33）的活进度文档。** Warcraft III 通过一套脚本系统驱动地图内的全部交互与
> 逻辑 —— 飘字、任务、刷怪、过场、自定义游戏模式（WarChasers、DotA、TD）。本文件跟踪**我们建了什么、
> 它如何工作、以及每一块如何被验证**，每次动触发器引擎都 MUST 更新。开始一项新的触发器任务前，先读
> 本文件看看已有什么、并重跑检查确认它仍然工作。
>
> 架构/计划在 [`phase7-triggers-jass-plan.md`](phase7-triggers-jass-plan.md)；本文件是状态 + 如何验证的
> 配套。

## TL;DR —— 当前状态

| 里程碑 | 内容 | 状态 | 如何检查 |
|---|---|---|---|
| 7.0 | JASS 词法器 + 解析器 | ✅ done | 解析 `common.j` + `blizzard.j` + **全部 165** 个捆绑 `war3map.j`，0 错误 |
| 7.1 | 解释器内核 + `config()` | ✅ done | config() 玩家/起始位置 == `war3map.w3i`（oracle） |
| 7.2 | `CreateUnit` + 世界 bring-up | ✅ done (headless) | `CreateAllUnits()` 计数 == `war3mapUnits.doo`（PlunderIsle 82==82） |
| — | **自定义地图上的视野**（issue #33 bug） | ✅ done (live) | 预置的玩家单位按 owned 播种 → 雾抬起（截图） |
| 7.4a | 事件运行时内核（ECA 触发、事件响应、**timer**） | ✅ done (headless) | 周期 timer 触发其 trigger 3×；一次性一次；`GetExpiredTimer` 正确 |
| 7.6 | **文字逻辑 + 文字动作**（消息、飘字、force、字符串、`.wts`） | ✅ done (live) | 完整 BJ 文字路径端到端（§7.5）；WarChasers 的欢迎/HINT 文字进 HUD（截图） |
| — | **`main()` 实时运行**（display-only hook） | ✅ done (live) | 自定义地图 init trigger 触发；WarChasers 上 296 次 trigger 注册；无重复单位 |
| 7.4b | **实时事件泵**（enter/leave-**region** + 从 `rts.tick` 来的 **timer**） | ✅ done (live) | §7.6 headless（enter 2×、leave 1×、`GetEnteringUnit` 实时位置）；WarChasers 的 wisp 进入 Archer region 触发其 trigger（截图） |
| 7.2b | 实时 `CreateUnit`/`RemoveUnit`/`KillUnit` → 真实 sim+render 单位 | ✅ done (live, base units) | trigger 生成的步兵 + Paladin 英雄实时渲染；wisp 在进入 region 时被 `RemoveUnit`（截图） |
| 7.2c | **自定义对象数据**（`war3map.w3u`）→ 自定义**单位**类型 | ✅ done (live) | §7.7 headless（EC12 → Shandris 模型、wts 名字）；WarChasers 的 Archer 基座刷出它的自定义英雄（截图） |
| 7.2d | **自定义技能数据**（`war3map.w3a`，按等级索引） | ✅ done (live) | §7.8 headless（A000 继承 base `code`，area 425，DataA 经 meta）；浏览器内实时解析 |
| 7.2e | **自定义物品数据**（`war3map.w3t`） | ✅ done (live) | §7.9 headless（I000 "Kael's Will" → Artifact，技能 AIda，usable）；浏览器内实时解析 |
| — | 自定义可破坏物/升级/buff 数据（`.w3b`/`.w3q`/`.w3h`） | ✅ done (headless) | `.w3h`：`tools/tests/sim-custom-buff-test.cjs`（Extreme Candy War 的 27 个 buff —— `B000` "Hellfire" 戴自己的图标和模型，被编辑的 `Bena` 给 stock Ensnare 换装） |
| 7.4c | **死亡 + 战斗事件**（`DEATH`/`DAMAGED`/`ATTACKED`）从 `rts.tick` 实时 | ✅ done (live) | §7.10/§7.11 headless（按 owner/单位匹配，`GetDyingUnit`/`GetEventDamage`/`GetAttacker`）；Candy：实时战斗上 90 次 attack-trigger 触发 + 30 个伤害事件 |
| 7.7 | **trigger 效果落地**（`SetPlayerState` 资源、`SetUnitState` HP/魔法） | ✅ done (live) | §7.12 headless（BJ 资源族 → 金 650、木 300）；Candy 发放 300 金 + HUD 里收入 tick（截图） |
| 7.13 | **单位变形效果**（`SetUnitPosition`/`X`/`Y`/`Loc`、`SetUnitFacing[Timed]`、`SetUnitOwner` + **换主事件**、`PauseUnit`/`IsUnitPaused`、`SetUnitScale`/`VertexColor`/`FlyHeight`/`MoveSpeed`/`TurnSpeed`/`TimeScale`、`SetUnitColor`、实时 `Get*`） | ✅ done (live) | §7.13 headless（每个效果记在 mock sim 里；`EVENT_PLAYER_UNIT_CHANGE_OWNER` 带 `GetChangingUnitPrevOwner` 抛出；`Get*` 读实时值）；Echo Isles：一个单位可见地被缩放/染色/换主（截图） |
| 7.14 | **trigger 命令** —— `Issue{Immediate,Point,Target}Order`(+`ById`/`Loc`) → sim 行军/攻击；`OrderId`/`OrderId2String`/`String2OrderId`/`GetUnitCurrentOrder`；**`EVENT_..._ISSUED_ORDER`/`POINT`/`TARGET`**（38/39/40 + 单位 75/76/77）带 `GetIssuedOrderId`/`GetOrderPointX/Y`/`GetOrderTargetUnit` | ✅ done (live) | §7.14 headless（issue native → 带正确 id+kind+target 的桥；order 事件按 owner 分派；词汇表往返）；Echo Isles：一个 trigger 让一队农民行军（截图） |
| 7.15 | **trigger 线程 —— wait**（`TriggerSleepAction`/`PolledWait`）：trigger action 跑在可挂起的线程上；`TriggerExecute`/`ConditionalTriggerExecute`/`ExecuteFunc` 在调用者线程上 INLINE 跑并在 wait 处 **detach** | ✅ done (live) | §7.15 headless（wait 挂起 + 按游戏时间恢复，**事件响应能活过它**，经真实 blizzard.j 的 `PolledWait`，0 秒 wait 不挂死，condition 里的 wait 被放弃，被执行 trigger 里的 wait 不拖住调用者）；ExtremeCandyWar + WarChasers 停放并恢复真实线程（截图） |
| 7.16 | **单位组** —— `CreateGroup`/`GroupEnumUnitsIn{Rect,Range,RangeOfLoc}`/`OfPlayer`/`OfType`/`Selected` (+`Counted`)、`ForGroup`/`GetEnumUnit`/`FirstOfGroup`/`GroupAddUnit`/`IsUnitInGroup`、`Group{Immediate,Point,Target}Order` —— GUI 的 **"Pick every unit in \<region\> matching \<condition\>"**。外加离了它就没用的 filter native：`IsUnitType`、`IsUnitAlly`/`IsUnitEnemy`、`GetUnitLoc`、`GetStartLocationLoc` | ✅ done (live) | §7.16 headless（真实 `ForGroupBJ`+`GetUnitsInRectMatching` 路径挑 6 个里的 5 个，filter 拒掉其余；group order 到达所有成员；一个 sim 单位 == 一个 handle）；Echo Isles：一个 trigger 挑出 region 里每个工人、染色、然后让整组行军（截图）；ExtremeCandyWar 自己的脚本驱动 169 次 `CreateGroup`/168 次枚举/217 次 `ForGroup` —— **以前全空，现在能找到单位** |
| 7.17 | **技能、英雄 + 余下的 sim 事件** —— `UnitAddAbility`/`Remove`/`Get`/`SetUnitAbilityLevel`、`SetHeroLevel`/`AddHeroXP`/`SetHeroXP`/技能点/`SelectHeroSkill`、`SetUnitInvulnerable`/`Pathing`/`Animation`/`UserData`，MathAPI（**`SquareRoot`** —— 每个 `DistanceBetweenPoints` 都靠它）；**技能 ORDER**（`IssueTargetOrder(u,"holybolt",t)` → 单位施法）；事件：**SPELL_**\*（5 个阶段）、**CONSTRUCT_**\*、**TRAIN_**\*、**HERO_LEVEL/SKILL**、**UNIT_STATE_LIMIT** | ✅ done (live) | §7.17 headless（效果经真实 BJ 往返；每个事件族按 owner 分派；状态阈值只在 *穿越* 时触发）；Echo Isles：一个 trigger 刷出 Paladin → 升到 5 级 → 给 Holy Light → 命令施放，HERO_LEVEL / UNIT_STATE_LIMIT / SPELL_EFFECT / CONSTRUCT_* / TRAIN_* 全部报回 HUD（截图） |
| 7.3 | **Melee 由地图自己的脚本跑起来** —— `main()` 触发地图的 *Melee Initialization* trigger，blizzard.j 的 `Melee*` 库做其余：起始单位 + 资源 + 英雄上限、起始位置的 creep 清除、胜利/失败条件。硬编码名册退役（仅作兜底） | ✅ done (live) | §7.3 headless（EchoIsles 真实 `war3map.j` → 老 `startMelee` 产出的同一名册/钱袋，四个种族；creep 清除；夷平大厅击败其 owner）；live：Echo Isles 上脚本生成的基地（H/O/U/NE）+ RagingStream 起始位置营地清除（截图） |
| 7.18 | **物品** —— trigger 面（`CreateItem`/`UnitAddItem`(`ById`/`ToSlotById`)/`UnitRemoveItem`/`UnitDropItem{Point,Slot,Target}`/`UnitUseItem*`/`RemoveItem`/`SetItemPosition`/充能/`UnitItemInSlot`/`UnitHasItem`/`EnumItemsInRect`/**`ChooseRandomItemEx`** —— 151 张地图）+ **物品事件**（`PICKUP`/`DROP`/`USE`/`SELL_ITEM` 带 `GetManipulatedItem`/`GetManipulatingUnit`）。预置物品（`CreateAllItems`）变成**真实可捡**物品；melee 英雄拿到它的 **Town Portal scroll** | ✅ done (live) | §7.18 headless（物品 native + GUI 发出的每个 BJ；4 个事件按 owner 分派；被消耗的 powerup 在其 handler 里仍能解析）；Echo Isles：一个 trigger 造 Paladin + 4 个物品，他走到药水上（PICKUP 触发，HUD 背包显示它），一个 trigger `UnitUseItem` **同一个 handle** → +250 生命（USE 触发），一本 tome 给 XP，爪子显示绿色 +15，`UnitDropItemPointBJ` 丢下它们（DROP 触发），`ChooseRandomItemEx` 掷出一件 5 级神器（截图） |
| 7.19 | **trigger 的屏幕输出** —— 3D 里的**飘字**（`CreateTextTag` + setter 终于*画*出来：世界锚点 + 屏幕相对漂移、尺寸、颜色、淡出、跟随单位、雾门控）；**胜利/失败对话框**（`dialog` —— WC3 的 "Victory!" 屏幕*就是*它：MeleeVictoryDialogBJ 从游戏自己的 `GlobalStrings.fdf` + `ScriptDialog.fdf` 搭一个普通 dialog，quit 按钮结束对局）；**leaderboard**（整个 `Leaderboard*` 族 → 游戏自己的 `LeaderBoard.fdf` 面板）。外加 `DecorateFileNames` → `UI\war3skins.txt`，没有它任何游戏内 FDF 面板都没有 chrome | ✅ done (live) | §7.19 headless（三者全经真实 blizzard.j BJ：`TextTagSize2Height`/`Speed2Velocity` 缩放、永久与过期、`MeleeVictoryDialogBJ`/`MeleeDoDefeat` → "Victory!"/"You failed to achieve victory." + 正确按钮 + QuestCompleted/QuestFailed sting、`LeaderboardResizeBJ` 自己的定尺规则、按值排序）；Echo Isles：每个单位上方升起 "+15 gold" + 一条永久横幅、敌人最后一座建筑被夷时**真实的 Victory 对话框**（Continue Game 关掉，Quit Game 结束对局）、游戏自己 chrome 里的 4 玩家 leaderboard（截图） |
| 7.20 | **trigger 的音频输出** —— `sound` handle 族（`CreateSound`(`FromLabel`/`FilenameWithLabel`)、`SetSoundParamsFromLabel`、`SetSound{Duration,Channel,Pitch,Volume,Distances,ConeAngles,ConeOrientation,Position,DistanceCutoff}`、`StartSound`/`StopSound`/`AttachSoundToUnit`/`KillSoundWhenDone`/`GetSoundIsPlaying`）+ 骑在它上面的每个 BJ（`PlaySoundBJ`/`AtPointBJ`/`OnUnitBJ`/`StartSoundForPlayerBJ`/`VolumeGroupSetVolumeBJ`…）、8 个 **volume group**，以及**音乐**（`SetMapMusic`/`PlayMusic`/`PlayThematicMusic` —— 三者都曾是显式空操作）。自定义地图除单位/战斗音外一片寂静；melee **完全没有音乐** | ✅ done (live) | §7.20 headless（经真实 blizzard.j BJ 的 16 项检查，从 **真实** SoundInfo SLK 解析 label：params-not-file、跨表 label 命名空间、`PercentToInt(pct,127)` 音量、锥体、编辑器的 `-1`/`4294967296.0` 哨兵、cine-mode 组 ducking）；Echo Isles **live**：它自己的 `SetMapMusic("Music", true, 0)` → Human `Music_V1` 播放列表 → `Human1.mp3` 解码（273 秒）并播放；一个 trigger 的 `PlaySoundAtPointBJ` → 命名世界点上的真实 `PannerNode`（SLK 行的 refDist 600 / maxDist 10000），超出其 3000 `DistanceCutoff` 时丢掉；一个 `AttachSoundToUnit` 的音随行军农民移动；blizzard.j 的 `PlaySound()` 在片段结束时回收其 handle |
| 7.21 | **Timer 对话框 —— 倒计时窗口**（`CreateTimerDialog`/`SetTitle`/`SetTitleColor`/`SetTimeColor`/`SetSpeed`/`Display`/`IsDisplayed`/`SetRealTimeRemaining`/`Destroy`，+ `…BJ` 族）。清掉清单上最后一个 **melee 遗留**：`MeleeInitVictoryDefeat` 搭 *crippled* 窗口和 *finish-soon* 窗口，两者都被静默丢弃 —— 于是失去最后一座主厅的玩家没有钟。挖出（并修好）一个**通用 timer 泵 bug**：销毁 timer 的 handler 在 `for…of` 中途 splice 了 `rt.timers`，使泵**永远跳过下一个 timer** —— 而 blizzard.j 自己的 `MarkGameStarted` 在每张地图 0.01 秒时正是这么做的 | ✅ done (live) | §7.21 headless（经真实 BJ：`CreateTimerDialogBJ` 显示它、dialog 实时读它的 timer（45 → 32.5 秒）、`MeleeInitVictoryDefeat` 搭 3 个窗口 —— null-timer 那个 + 每个 PLAYING 槽一个 cripple 窗口，按游戏自己的字符串题 "Build Town Hall"/"Build Great Hall" —— 而 `MeleeCheckForCrippledPlayers` 只显示 crippled 玩家的，从 2:00 = `bj_MELEE_CRIPPLE_TIMEOUT` 开始）；§7.4c 钉住 timer 泵回归；Echo Isles **live**：夷平 player 0 的大厅（farm 还站着 → crippled 而非 defeated）弹出 blizzard.j 真实的 *"Build Town Hall 1:48"* 窗口 + 它自己的 *"You will be revealed to your opponents…"* 警告，三个窗口在游戏自己 chrome 里堆在 leaderboard 下（截图） |
| 7.22 | **视野、雾与最后几块面板** —— **共享视野 + 同盟**（`SetPlayerAlliance`/`GetPlayerAlliance`，架在从大厅队伍播种的真实 per-pair、per-setting 矩阵上；`CripplePlayer`），终于让 blizzard.j 的 **`MeleeExposePlayer`** 做到 7.21 cripple timer 所承诺的；**两种雾，它们是不同系统** —— 大气霾（`SetTerrainFogEx`/`ResetTerrainFog` → `scene.distFog` shader）和战争迷雾（`CreateFogModifier{Rect,Radius,RadiusLoc}`/`FogModifierStart`/`Stop`/`Destroy`、`SetFogState*`、`FogEnable`/`FogMaskEnable` → `VisionMap`）；**传送门**（`WaygateActivate`/`SetDestination`/`Get*`，从 MPQ 读出的 400×400 盒）；**multiboard**（网格记分板 → 游戏自己的 `MultiBoard.fdf`）。外加这一切最终都需要的 **record-only handle 绑定** | ✅ done (live) | §7.22 headless（经真实 blizzard.j BJ + 真实 `AllianceTable`/`VisionMap` 的 30 项检查：矩阵从队伍播种且是**有向**的、`SetPlayerAllianceStateBJ` 结盟一对、`MeleeExposePlayer` → `CripplePlayer` 把 crippled 玩家恰好揭示给不与他们共盟的玩家；fog modifier 创建时 **stopped**，VISIBLE 点亮没人看得见的地面、MASKED 涂黑单位站着的地面；`SetTerrainFogExBJ` 的 0–100 与 native 的 0–1；门在**进入**其盒时触发而非站在里面 —— ping-pong 回归；multiboard BJ/native 的**轴互换**和借来的物品 handle）。Echo Isles **live**：夷平一个 crippled 玩家的大厅耗尽 blizzard.j 的钟 → *"Revealing Player 2."*，他们的单位透过黑雾显示，而 `ALLIANCE_SHARED_VISION` 改为**点亮地形**；Jack-o-Lantern 自己的绿霾；未探索的地图中央一块被点亮的 VISIBLE rect。CentaurGrove：一个步兵走进 SW 门、从 10 000 单位外的 NE 门出来。Skibi's Castle TD：它**自己**的 multiboard 在游戏自己的 chrome 里（截图） |
| 7.23 | **天气 —— 地图的氛围**（`AddWeatherEffect` / `EnableWeatherEffect` / `RemoveWeatherEffect`）。**语料里最大的未实现族 —— 165 张地图中的 40 张**，大半是普通 MELEE 地图，因为 World Editor 把一个放置的天气 region 直接编译进 `CreateRegions()`。三个 native 都曾是显式 **no-op**，于是 40 张地图的雨雪被静默关掉。不是模型也不是 shader：一个**数据驱动的粒子发射器**，其每个参数都是 `TerrainArt\Weather.slk` 的一列（`src/data/weather.ts` + `src/render/weather.ts` 的 GL pass） | ✅ done (live) | §7.23 headless（对着**真实** SLK、经我们**真实**解析器的 14 项检查：全部 21 种类型；钉住密度的 `particles == emrate × lifespan × 20` 恒等式；雨是 *tail* 条纹、雪是 *head* billboard；`\|veloc\| × taillen` 从同样两列给出雨 168 单位的划痕和月光 3000 单位的光柱；8×8 云 atlas；三关键帧 ramp；创建即禁用、未知 id 不崩地图）。Live：Harrow 自己的大雪（4000 片、126 fps）、Forestwalk 的斜雨、WarChasers 的月光光柱和红色地牢雾 —— 全部出自那些地图自己的脚本（截图） |
| 7.24 | **镜头与过场 —— 地图的开场真的播了。** **camera setup**（`CreateCameraSetup` / `CameraSetupSetField` / `CameraSetupSetDestPosition` —— 各 10 张地图，排名最前）和它们所供给的整个移动族（`CameraSetupApply*`、`SetCameraField`、`PanCameraTo[Timed][WithZ]`、`SetCameraTargetController`、`SetCameraRotateMode`、`CameraSetTargetNoise`、`ResetToGameCamera`）；**过场模式**（`CinematicModeBJ`，7 张地图 —— 出自游戏自己 `CinematicPanel.fdf` 的 letterbox、`EnableUserControl`、冻结的昼夜钟、固定随机种子）；**淡入淡出**（`CinematicFadeBJ` —— 9 张地图 —— 架在 7 个 `SetCineFilter*` native 上）；**transmission**（`TransmissionFromUnit[Type]WithNameBJ` → `SetCinematicScene`：说话者的动态半身像、面板自己金色里的名字、他的字幕）；以及**小地图 ping**。外加 `SelectUnit`/`ClearSelection` 和真实的 `SetRandomSeed`。挖出一个 23 个里程碑老的 bug：**每个 `mapcontrol` index 都差一**，于是 `GetPlayersByMapControl(MAP_CONTROL_USER)` —— Monolith 把整个开场包在它里面 —— 返回**空 force** | ✅ done (live) | §7.24 headless（经真实 BJ + 真实 `ScriptCamera` 的 24 项检查：Monolith 自己的 7 字段开场镜头；2 秒 apply 在 1 秒时正好一半、然后**放手**；`GetCurrentCameraSetup` 证明的度进/**弧度**出不对称；`CinematicModeBJ` 的完整清单、以及它**恢复它所保存的** —— 撒谎的 `IsFogEnabled` 会把地图的雾重新打开；letterbox 在地图 init 时**不**淡入（`bj_gameStarted`）；`SetRandomSeed(0)` 真的重播该流；一次 fade 是 alpha 0→255 及其镜像，blizzard.j 架 timer 撤掉它；一次 transmission 的 15 秒 = `bj_NOTHING_SOUND_DURATION` + 地图的 10 秒，半身像 +1.5 秒；纯红闪 ping 被敲到 254；**以及最短弧门控**）。Live：**(4)Monolith 自己的开场过场播放** —— letterbox 进、镜头落在 `gg_cam_Monolith_Intro_Shot`、6 秒淡黑之下 6 秒漂移归位，然后把游戏交还（HUD、镜头、雾、时钟）。WarChasers 的 Soul Keeper 在游戏自己的 frame 里 **transmit**；ping 在小地图上脉动（截图） |
| 7.25 | **自定义地图的世界必须在脚本运行前存在。** 通过大厅玩 (4)WarChasers 找出的三个 bug，其中两个同一个根：`startCustom` 在把预置 `.doo` 单位播种进 sim **之前**就跑了地图脚本 —— 正是 7.3 已为 `startMelee` 修好的顺序（WC3 的 `main()` 在 `InitCustomTriggers()` 之前调用 `CreateAllUnits()`），从未搬过来。于是脚本对着一个**空世界**说话：每个 `gg_unit_*` handle 绑到空（WarChasers 上 **321** 个），而 enter-region 基线从空里播种，于是每个站在被监视 rect 里的预置单位都算作 **ENTERING** 它。外加第三个独立的：**音乐频道**只在 mp3 解码完成*之后*才被认领，于是一次解码窗口里的两次 start 都抵达了扬声器 | ✅ done (live) | §7.25 headless（**enum-index 门**：418 个 common.j 常量解析为 oracle，`src/` 里每个硬编码 index 从它们重新推导 —— 40 个同名的量 + `MAP_CONTROL`/`CAMERA_FIELD`/`JassFogState`/`AllianceType` 表 —— 于是 `mapcontrol` 的 23 个里程碑差一不会再发生；以及 **enter-region 基线**：站在 rect 里的单位从不触发它，穿进去的单位带正确 `GetEnteringUnit` 恰好触发一次）。WarChasers **live**：镜头骑在玩家的选择器 wisp 上（`camTarget == wispAt`，精确到单位）然后是他的英雄；**一条**可听的音乐轨而非两条；**零**个 Neutral-Passive 英雄（原来两个）；地图自己的 force 把玩家 0/1/5/6 放在一队，正如其 `InitCustomTeams` 所说。Echo Isles 未回归（截图） |
| 7.26 | **特殊效果 —— trigger 把一个 MODEL 放进世界**（`AddSpecialEffect`、`AddSpecialEffectLoc`、`AddSpecialEffectTarget`、`DestroyEffect` —— issue #68）。整个族未实现，于是从 trigger 到模型**完全没有路径**：每次调用落回解释器的类型默认值（null `effect`）而地图继续跑，静静缺了它的美术。在 (4)WarChasers 上报告，它的 "Spawn One Monster" 把 `AnimateDeadTarget.mdl` 挂在它造的每个怪物上 —— 但 165 张地图中 11 张、约 200 个 call site 要这个（Skibi's Castle TD 和 ExtremeCandyWar 大半由它搭成），而 `jass:coverage` **低估了它**，因为多数地图经 `AddSpecialEffectTargetUnitBJ`/`AddSpecialEffectLocBJ` 到达。一个 `effect` 是 **persistent** —— Birth → 循环 Stand →（`DestroyEffect`）Death —— 这正是它与 sim 早已生成的用完即弃技能美术的区别：它的寿命属于**脚本**，不是 TTL。复用 buff 美术机器（7.17 的 `attachmentNode`），因为单位上的 `effect` 与 buff 的 `Targetart` 在屏幕上是同一个东西 | ✅ done (live) | §7.26 headless（经**真实** blizzard.j BJ 的 10 项检查：WarChasers 自己的 trigger 抵达引擎；BJ 的 `(attach, widget, model)` → native 的 `(model, widget, attach)` **互换**（暴雪做的）；`"hand,left"` 拆成 attach TOKENS，渲染器拿它们匹配模型的 `"<Tokens…> Ref"` 节点；`GetLastCreatedEffectBJ` 交回一个真实 handle 供后来的 trigger 销毁 —— 而销毁它**两次**、或销毁 `null`，是空操作；headless 铸 null handle 并继续跑）。WarChasers **live**：它自己的 `AddSpecialEffectLocBJ(GetItemLoc(…), "…FrostArmorTarget.mdl")` 在 Sun Key 的基座上结霜旋涡并**落入循环 Stand**；`AnimateDeadTarget` 在每个刷出的怪物原点插一根绿柱、骑在单位自己的节点上，而 `DestroyEffect` 把八个全取走（前后截图）。地图 init 时 20 个效果活着，以前它们什么都不造 |
| 7.26b | **效果跑在 GAME 的时钟上，不是渲染器的**（issue #68 后续）。玩出来的发现：在**战争迷雾**里创建的效果排着队、很久之后才出现，在玩家第一次看时重播它们的 Birth。不是雾 bug —— 一个 mdx 实例只在场景画它的那些帧推进自己的 `frame`（`ModelInstance.update` 门控在 `rendered && isVisible(camera)` 上），所以任何出画或被隐藏的东西冻在 frame 0。于是效果自己的 **`age`** 现在决定它的阶段（`src/render/specialFxClock.ts` —— 纯函数，因此可 headless 测），而那一条规则回答了整个问题：一个 **Birth-only** 模型（AnimateDeadTarget，以及多数刷出花活）在其 clip 跑完时 **SPENT** —— 不管有没有人看见都结束，永不再画 —— 而一个 **persistent** 的（带 `Stand` 的模型）*在雾里*落入那个 Stand，玩家到达时它只是**已经在那里**。效果现在也按雾门控（以前能透雾看见），用掉落物品所用的同一条 live-sight 规则 | ✅ done (live) | §7.26b headless（阶段规则的 7 项检查：age 驱动模型 frame，于是冻住的效果从半途恢复而不是重启；spent 边界精确是 clip 结束；60 秒的 persistent 效果是 STANDING，既不重播也不消失；一个**没有** Birth 的模型永不被 spent —— 那个会让每个这样的效果在创建时眨没的陷阱）。WarChasers **live** 于 `fog=unexplored`：23 个 init 效果里 22 个无人看见地烧尽、即使全揭示也**显示 0 个**，而 Sun Key 旋涡在镜头到达的那一刻就在钥匙上、Stand 中途；在视野内创建的效果仍在屏幕上播 Birth，`frame` 跟 `age` 到 14 ms（截图） |
| 7.27 | **可破坏物 —— 门靠 DYING 打开**（issue #85）。报告为 "gate doodads have no colliders"，其下有两个故障。(1) 一个可破坏物的寻路占地**随 doodad 转动**：两座门共用一张 20×4 `Gate1Path.tga`，仅靠 *facing* 区分，于是一个不旋转的 stamp 把竖门的墙**横**铺走廊而不是顺着它。WC3 的贴图按 World Editor 默认 facing **270°** 编写 —— 对着 `DestructableData.slk` 验证：应用于名字声明 HORIZONTAL/VERTICAL 的全部 76 个可破坏物都给出匹配形状，0 处不符。(2) `.doo` 记录里 `0x2` flag 清掉**不是**"制图者想要一个洞"：那是编辑器把一个 doodad 移进 `war3map.j` 时留下的占位（`gg_dest_*` 就是这么来的），跳过它让 WarChasers 的二十座门画着却可穿行。然后是 native，因为门没有 "open" 状态 —— `ModifyGateBJ` 是 `KillDestructable` + `"death alternate"`，CLOSE 是 `DestructableRestoreLife` —— 于是碰撞体跟随 LIFE，切到只挡两根柱子、中间可走的 `pathTexDeath`。`CreateDestructable` **收养**已经站在那里的记录而不是在上面叠第二座门 | ✅ done (live) | `pnpm sim:test` §doodad-pathing（全部四种 facing 含编辑器 266°/355° 余量的 270° 静止姿态；旋转是真旋转而非转置；20×4 在 facing 270 挡 20×4、facing 0 挡 4×20；无 facing 的放置永不旋转；`life` 是类型 HP 的 PERCENT，于是放在 0 的记录一开始就是死的、40 是一棵受伤的树；`CreateDestructable` 按位置收养）。WarChasers **live**：它 **31** 个脚本创建的记录全部收养一个 `.doo` 记录（`gg_dest_LTg1_0061` → doo #62），门的碰撞体恰好横在 `war3map.wpm` 留出的走廊上，`ModifyGateBJ(OPEN)` 撤掉碰撞体 + 转起闸门，而 CLOSE 把两者放回（截图） |
| 7.28 | **选择事件 —— 地图能说出你点了什么**（`EVENT_PLAYER_UNIT_SELECTED` / `_DESELECTED`，24/25 玩家 + 57/58 单位）。什么都没抛它们，于是一整类自定义地图 —— 英雄选择器、点牌子投模式、描述你所指之物的商店 —— 完全没有输入。两条规则把这族与其它每个玩家-单位事件分开，而选择器需要两者。(a) 注册的玩家是**选择者**，不是被选单位的 owner：Extreme Candy War 为玩家 0–4/6–10 注册，把它的服装摆在没人玩的槽 **5 和 11** 上，再自己读 `GetOwningPlayer(GetTriggerUnit())` —— 像其它 30 多个事件那样按 owner 匹配，它就永不为任何人触发。(b) **双击 REBUILDS 选择**（清空 + 重新选），这正是让你已经拿着的一个单位上抛出*第二次* SELECTED 的东西 —— 整个"点一次看描述、点两次拿走"惯用法。引擎侧：RTS 每 tick **diff** 自己的选择，而不是在每个变更点抛，因为一次选择变化有十几条路径（点击、框选、编组、英雄栏、脚本自己的 `SelectUnit`、单位死亡或走进矿），每一条都必须算；重新选择的脉冲是 diff 唯一看不见的东西，于是点击路径记录它 | ✅ done (live) | `pnpm jass:test` §selection（经真实 `TriggerRegisterPlayerSelectionEventBJ` 的地图自己的选择器形状：第一次选择只预览不交出、deselect+select 对拿走英雄、经 `GetConvertedPlayerId` 归档在**点击者**槽下、已选过的玩家不能选两次、未注册的玩家什么都不抛）。ExtremeCandyWar **live**：双击一件服装在 Horde 出生点给你 "Harp Damslayer"，带他的物品和命令卡（截图） |
| — | **Neutral Passive 单位不是静态单位**（同一份报告）。"Neutral Passive" 是一个 SLOT；我们把它读成"永不动"，给每个这样的单位 `speed 0` 并且从不从 sim 画它，于是 Extreme Candy War 整个开场阵容 —— 预置在该槽上、由过场 trigger 用 `IssuePointOrderLocBJ` 移动 —— 接受了它的命令却纹丝不动。分界是 BUILDING vs MOBILE：商店/泉水/酒馆保留地图放置的 Z 且由 viewer 画，critter 或过场群众演员从单位数据拿到真实速度并像任何别的单位那样画。一个**可破坏物**也是 viewer 画的（`Entry.borrowedBody`）—— 它的 Z 是 doodad 的，于是驱动它会让箱子飘起来 | ✅ done (live) | `pnpm sim:test` 未回归；Echo Isles：商店/critter/可破坏物仍精确画在地图放置处（dz 0）；Candy：开场的蝙蝠和村民走过真实地面（截图） |
| — | **地图自己导入的音效**（同一份报告）。`war3mapImported\…` 是 `.w3x` 内的路径，而 SoundBoard 只往安装里找 —— 于是自定义地图播放的每个导入片段都无声（Candy 的开场音乐、它的蝙蝠、狼、嘲讽：27 个 WAV）。地图归档在本局期间叠在安装之上，结束时撤下 | ✅ done (live) | Candy **live**：`war3mapImported\HalloweenMusic.wav` 解成 14.97 秒立体声 —— 与脚本自己的 `SetSoundDuration(…, 14968)` 吻合 —— 并播放 |
| — | **一段过场拿走 INTERFACE，而记分板就是 interface**（同一份报告）。`ShowInterface(false)` 是 letterbox，在 WC3 里它把 leaderboard、multiboard 和倒计时窗口连同控制台一起带走。我们的那些是唯一还挂着的 interface，于是 Candy 的开场在它自己的击杀板下播放。只以 letterbox 为键，像光标和控制台面板那样 —— `EnableUserUI(false)` 是 blizzard.j 在每次过场淡入淡出周围一闪的瞬时黑场，一块板不该为它闪。还修了 multiboard 自己的几何：body backdrop 从标题左缘跨到按钮 RIGHT 缘、**减去** FDF 给标题的 0.0057 重叠，而行需要一条避开边框环的留白而不是文件里的 0.001 | ✅ done (live) | Candy **live**：开场播放时上面什么都没有，板随后回来；行从边框内缘量起 14 px（原来 1） |
| 7.29 | **地图对 BUILT-IN 类型的覆盖从未抵达渲染器**（报告为"自定义英雄模型不对"）。`.w3u`/`.w3t`/`.w3d`/`.w3b` 里的一个 **original-table** 对象 —— 地图重调一个 stock 类型而非声明新类型 —— 在自定义对象放新 rawcode 的位置带着四个 ZERO BYTES，解析器把它读成 4 字符字符串 `"\0\0\0\0"` 而不是 `""`。mdx-m3-viewer 测 `newId !== ''`，于是**每个**这样的覆盖都归到一个以 `"\0\0\0\0"` 为键的垃圾行而不是它点名的类型上。我们自己的注册表读文件是对的，于是分裂成：SCRIPT 造的单位穿地图的模型、地图 PLACED 的穿 stock 的。Extreme Candy War 几乎全由这些构成 —— 它的英雄是穿着别的模型的 stock 英雄 id，于是每个基座都显示 Crypt Lord / Paladin / Sylvanas —— 它的四个隐形辅助类型（`"Dummy Cinematic Vision Alliance"`、`"Dummy Caster"` …）也是，地图把其模型设成 `" .mdl"`：覆盖丢失后，其中两个以一个 **bandit 和一匹驮马**站在开场镜头正中。在 `patches/mdx-m3-viewer@5.12.0.patch` 里修好。还有：viewer 的对象表是 GLOBAL（*"Global tables like WC3. It's bad."*）且每张地图都并进去，那只在覆盖全部落空时无害 —— 于是第一张地图给它们做快照、之后每张地图恢复（`resetObjectData`）。以及一个没有扩展名的裸 `uico` 路径（`…\BTNproudmoore`）现在能解析，像 `umdl` 早已能的那样 | ✅ done (live) | Candy War **live**：`unitsData` 为 `Ucrl`/`Otch`/`Usyl`/`Hpal`/`hfoo` 带着地图自己的 `file`；基座穿 Kel'Thuzad / Spirit Walker / Head Hunter / Mountain King；"Predator, Level 1 Troll Hunter" 有巨魔半身像；开场镜头干净、四个 dummy 类型完全不造 widget（截图） |
| — | **单位 NAME 带标记，而游戏会画它**（同一份报告）。自定义地图在对象编辑器里给单位名上色 —— Candy War 有二十来个，`"\|cffffaa00Boogie"`、`"\|cff006400Trick or Trinket"` —— 而 HUD 打印了原始串。信息面板、XP 条的 "Level N \<class\>"、世界内悬停浮板现在渲染标记；做不到的地方（一个 `<option>`、3–4 字符的命令卡兜底、原生 `title=`）剥掉它而不是打印它 | ✅ done (live) | Candy War **live**：`.hud-sel-name` 是 `<span style="color:#006400">Trick or Trinket</span>` 并画成深绿（截图） |
| 7.2f | **地图自己的 TECH TREE** —— `war3map.w3u`/`.w3t`/`.w3a`/`.w3q` 终于抵达 tech GRAPH，不只是单位/物品/技能/升级注册表。在 **WTii's Unit Tester** 上报告为 *"most of the buildings show no actions, and the same for item buildings"*。一座建筑 OFFERS 的一切都是 tech 字段 —— `Trains`、`Sellunits`、`Sellitems`、`Makeitems`、`Researches`、`Builds`、`Upgrade`、`Requires` —— 而**没有一个在 SLK 里**：`UnitMetaData.slk` 对每一个都说 `slk = Profile`，即地图 OVERRIDE 的按种族 `*UnitFunc.txt`。`TechRegistry` 从安装建一次、从不与地图对象数据合并，于是地图声明的每个类型都答"不训练什么、不卖什么"，`buildCommandCard` **没东西可画**。不是罕见角落：一张给你一座建筑去点的地图就是*由*这些字段构成的 —— tester 是约 105 个预置 Human Farm（`hhou`），其全部内容是一份 `Sellunits` 列表。更安静的一半是同一 bug 的另一面：一个 CUSTOM id 在安装 graph 里根本不存在，于是连一个基于 Tavern 的商店（`ntav`→`n001`）都丢了 base 类型自己的货，因为克隆不继承没给它的东西。用其它四个注册表已有的 per-map overlay 修好（`applyMapTechData`），外加同一张地图撞上的三张硬编码表：`usma`/`usrg`/`usst` + `isto`/`istr`/`isst`（一件货的 **shelf**）没有 setter；**worker 曾是五个 id 的列表** —— WC3 没有这样的列表，一个单位采集是因为它 CARRIES `Ahar`/`Aaha`/`Ahrl`/`Awha`，于是地图自己的 builder 没有 worker 状态因而**没有 Build 按钮**；而 **depot 曾是十三个 id 的列表** —— 同样没有这种列表，一座建筑收 deposits 是因为它带着 **`Artn`**（"Return Resources"），其两个 Data 列 ARE "accepts gold"/"accepts lumber"，于是地图自己的 Town Hall 一个都不收 | ✅ done (live) | `pnpm sim:test` §map-tech（测试里造的 w3u/w3q blob，因此无安装也能跑：基于 Farm 的商店拿到地图的 `Sellunits`；没有 tech 覆盖的克隆 INHERITS 其 base 的货、点名自己的 REPLACES 它们；`Requirescount` GROWS tier 阶梯；ORIGINAL-table 覆盖在它清空的**每一 tier** 抵达 base id —— 这就是 tester 的 Tavern 无需祭坛站着就能卖英雄的方式；纯 stat/art 覆盖不装节点；升级的 `greq` 按 `levelOrVariation` 的 LEVEL 分层，对着 tester 自己的 `.w3q` 验证；`clearCustom` 重新索引，于是一张地图的 tier 链不能替下一张地图作答；损坏 blob 非致命）+ §map-data（worker 与 depot 规则，含三条真实 `Artn` 行和 TownHall 黄金替身）。Live：tester 的 "Orc Units" 商店画出十二件带 stock 徽章的兽人货并真的排一个 Peon；"Shop 8" 画出十一瓶药水；"Human Special Heroes 1" 十一个英雄；"Human Tech 2" 十项研究；它自己的 builder（"All Round Nice Guy"，一个带 `Ahar` 的 Peasant）有 Build 按钮，其页面是地图自己的八种结构；而它自己基于 `htow` 的 Town Hall（`h02X`）收金 —— 那个 builder 往它跑了八次真实矿车，+80 金。Echo Isles 未回归 —— 大厅、Peasant 建造页、Tavern 货，以及一次实时采集往返（500 → 520）；四个种族每个大厅都读 gold+lumber，Lumber Mill / War Mill / Graveyard 只读 lumber，Barracks 两者都不（截图） |
| 7.2g | **三条由 MAP 决定、我们却替它决定的规则** —— 7.2f 让 tester 的建筑可点之后，对着真实客户端报出。(1) **只有 TRAINS 的建筑才拿 rally point。** `Trains` 和 `Sellunits` 是不同字段，只有前者集结点 —— Tavern、Mercenary Camp、Goblin Laboratory 或 Shipyard 上都没有 Set Rally Point，真实客户端在 tester 上唯一集结的是它的*祭坛*。我们读 `trains ‖ sellunits`，于是四十来个商店戴着 rally 按钮，而且它**让 12 件货的商店丢了一件货**：预留 (3,1) 让第十二件无处可去，这正是 "Orc Units" 里缺 Wyvern Rider 的原因。另一半不只是观感 —— 被雇的单位被走向一个它本不该有的集结点，而这张地图在被买单位进入商店 region 的瞬间把它**传送**进竞技场，于是单位到了之后又一路走回去。(2) **地图可以 CLEAR 建筑的地面贴图**（`uubs` → unitUI `uberSplat`）；清空字段是一个真实值，"这座建筑不留地面疤痕"。tester 在**全部 111** 座建筑上清空它 —— 它们是穿着别的模型的 Human Farm —— 而每一个都在草地上画着 Farm 的 `HSMA` 地基环。(3) **creep 营地**：整张地图由 enter-region 驱动（48 个 `TriggerRegisterEnterRectSimple`），在一个 "Creep - …" 商店买一个标记单位由一个 trigger 应答，它炸掉标记并在自己的 rect 上搭营地。那不需要任何新东西 —— 一个在被监视 rect 内 CREATED 的单位已经算进入它 —— 但在 7.2f 让商店的卡片存在之前它是死的，而现在它是触发器引擎最锋利的端到端证明 | ✅ done (live) | `pnpm sim:test` §map-tech（`producesUnits` 只认 `Trains`：地图的祭坛集结、它的单位商店/物品商店/stock Tavern 都不、Town Hall 会；以及 `uubs` 规则：清空读作空、什么都没说的克隆保留 base 的、点名另一张 decal 的拿到那张、base 类型不受影响）—— rally 规则现在住在 ONE place（`TechRegistry.producesUnits`），因为两个调用者从它推导。Live 于 tester：祭坛是唯一戴 rally 旗的建筑；"Orc Units" 画出**全部十二**件货（`owyv` 回到 3,2）；在那里买的一个 Peon 被传送到 `gg_rct_Created_Units_Spawn_Here` 并**留在**那里闲置；买 "Creep - Green (Average) - Gnolls" 炸掉标记并在 `gg_rct_Creep_Green_2a/b/c` 立起三个 Neutral-Aggressive 豺狼人；地图对 Farm 的克隆站在一个仍戴着环的 stock Farm 旁的干净草地上（截图） |
| 7.2h | **玩 7.2g 找出的三个后续。** (1) **地图对象数据必须在地图几何之前加载**，不是几百行之后 `startCustom` 的顶部。`stampMapPathing` 按*当时*的注册表给每个预置建筑画 ubersplat（并读其寻路占地）—— 于是 tester 的十四个**佣兵营地保留了它们的贴花**，因为地图通过 ORIGINAL 表清空它们的 `uubs`，而 stamp 已经按未覆盖的行跑过了。它自定义的 `h0xx` 商店只是碰巧看着对：overlay 落地前自定义 id 解析不到任何东西，于是根本什么都没画。挪到归档打开那一刻 —— 这也意味着带对象数据的 MELEE 地图终于拿到它，因为 `startCustom` 调用意味着 melee 哪儿都没读自己的 `.w3u`。(2) **一座建筑 BORN 时没有 rally point。** WC3 不设默认：一座新 Barracks 没有旗、它训练的单位走过门口就停下。我们默认给南边 200 单位一个点，于是任何建筑生产的每个单位都从那里行军出发 —— 在祭坛买的英雄从祭坛跑开。`RallyKind` 增加 **`"none"`**，那是出生状态；不画旗且 `applyRally` 返回。(3) **`Player(PLAYER_NEUTRAL_AGGRESSIVE)` 是 CREEP 槽，不是第十三个玩家。** 脚本在它上面造的单位出来归一个活玩家 —— 带颜色、自成一队、不与谁结盟、不攻击任何人。它现在取同一个 owner/team 对（`-1`/`-1`）和 `trySeed` 给地图 PLACED creep 的同一套守卫 AI，于是两者对 sim 是一回事；槽 13–15 取 neutral-PASSIVE 对，供脚本造的商店和 critter | ✅ done (live) | Live 于 tester：佣兵营地那行站在干净草地上；祭坛雇的 Paladin 在地图自己 trigger 传送它的位置闲置（祭坛的 `rallyKind` 是 `"none"` 且不画旗）；Gnoll 营地出来是 `owner -1 / team -1 / isCreep` |
| 7.2i | **一个塔防的波次钟** —— `TriggerRegisterPlayerStateEvent`，即 **`EVENT_PLAYER_STATE_LIMIT`**，7.17 单位状态阈值的玩家域孪生。在 **(8)AzureTowerDefense** 上报告为 *"the game locks after the first wave"*，而它根本不是挂起：一张回合制地图不数它的 creep，它问引擎怪物玩家用了多少 **food**，到零时宣布回合结束。Azure 整个回合循环就是一次注册 —— `TriggerRegisterPlayerStateEvent( gg_trg_Monster_Spawning, Player(10), PLAYER_STATE_RESOURCE_FOOD_USED, EQUAL, 0.00 )` —— 其 action 把回合数加上去、跑 30 秒倒计时并 `TriggerExecute` 刷怪。在一次性 60 秒开场 timer 之后没有别的东西再跑那个 trigger，于是 native 缺失时注册被丢在地上，地图在第一波清完那一刻就停了。与它的孪生完全一样地实现、理由也相同 —— sim 里没有东西抛"这个玩家的 food 变了" —— 于是每 tick **poll** 并在**上升沿**触发，注册时播种（`playerStateHolds`）。这里的播种比单位那个更要紧："food used == 0" 在地图 init 为真、在波次之间的整段间隙也为真，于是电平触发版本会在任何东西刷出之前触发一次、然后在它刚启动的倒计时的每一 tick 又触发。（Azure 自己用 `udg_Spawner` flag 守着那个情形 —— 暴雪自己的设计者预期的是边沿。）`getPlayerState` 与 `GetPlayerState` 读的是同一个 hook，于是 poll 与脚本不可能对那个数字意见不同 | ✅ done | `pnpm jass:test` §player-state，经真实 `common.j`/`blizzard.j` 且形状照 Azure 自己的循环：比较已成立时注册**不**触发；场上有一波、以及被杀掉一部分的一波都不触发；最后一个 creep 死时以 `GetTriggerPlayer` = 怪物玩家开始第 1 回合；倒计时自己的 tick 不重跑它；第 2 波再次穿越 —— 那正是原先挂住的部分。一个从不穿越的黄金阈值保持安静，于是注册的 `playerstate` 真的在被读。Azure 的 native 普查现在是 **0 missing**（地图调用的每个 `common.j` native 都已实现） |
| 7.2j | **`PLAYER_STATE_RESOURCE_HERO_TOKENS`，以及随之而来的免费第一英雄。** 在 **(8)AzureTowerDefense** 上报告为 *"the first hero from the Altar of Summoning is free, and this is not a melee map"*。WC3 的"第一个英雄免费"根本不是关于英雄的规则 —— 它是一项 **resource**，而且只有 melee 开场才发。Blizzard.j 花五行写它，每一行都在 `MeleeStartingUnits*` 里、每一行都是 SET 而非 add：`SetPlayerState(whichPlayer, PLAYER_STATE_RESOURCE_HERO_TOKENS, bj_MELEE_STARTING_HERO_TOKENS)`，就在注释 *"give them a 'free hero' token"* 底下。一张自定义地图一行都不跑，于是它的玩家没有 token、每个英雄全价。我们把它建模成一个默认 **yes** 的 boolean，于是每一张加载过的地图上英雄 #1 都免费。现在是一个从 **0** 起步的真实按玩家计数：`Authority.heroTokens`，经脚本实际写的 state 发放（state **3**，`SetPlayerState` 和 `GetPlayerState` 都曾静默丢掉它）—— 于是脚本化的 melee 路径靠跑暴雪自己那一行发放，而代替该脚本的 `startMeleeFallback` 连同起始金木一起显式发放 | ✅ done (live) | `pnpm sim:test` §build-orders：一个玩家起步没有；melee 发放是幂等的（它是 SET）；花掉后没有且不能为负；取消英雄把 token 还回来；发放按玩家。Live：**Azure** 上 `hasFreeHero` 为 false，Altar of Summoning 的三个英雄要真实 150 / 225 / 300 金；**Echo Isles** 上仍为 true 且 `GetPlayerState(p, 3)` 读 **1**，由 Blizzard.j 自己的调用发放 —— authority 与脚本一致 |
| 7.2k | **十二件货的物品商店保住全部十二件**（issue #455）。卡片是 4×3，而 ITEM 商店还带 Select User（`[Anei] Buttonpos=3,2`），于是十二件货加 Select User 是十三个按钮。我们放弃了 WARE：即使在没有生产队列的商店上 `pushShopButtons` 也为 Cancel 留着 (3,2)，于是 WTii's Unit Tester 上 "Shop 8" 画了十一瓶药水。真实客户端改为放弃 SELECT USER —— hiveworkshop 297645 #14，在一个有十一件货的 Goblin Merchant 上加第十二件量到："it replaced the Select Hero button"，无论新货要 (0,0) 还是自己要 (3,2)。于是 (3,2) 现在只在商店 HAS 队列时保留（唯一会推 Cancel 的时候），货先入座，`layoutCard` 略去 Select User —— 正因如此它最后才被推。同一份报告的另一半：一个 SCRIPT 不能让商店超过十一种物品类型 —— "Limit Market to 12 item slots" 仍在十一处拦住 AddItemToStock（hiveworkshop 323363）—— 于是 `SetItemTypeSlots`/`SetAllItemTypeSlots` 可以降上限但永不能把它抬到 `bj_MAX_STOCK_ITEM_SLOTS` 之上；一个十二件货的物品商店只通过它的 `Sellitems` 数据存在 | ✅ done (live) | `pnpm sim:test` sim-native-gaps-test（被要求装十二种物品类型的 Marketplace 仍只拿十一种；更低的上限生效；单位槽不受影响）。Live 于 tester：它六个十二件货物品商店（Shops 1, 2, 4, 6, 7, 8）每一个都画出全部十二件、第十二件在角落、没有 Select User；十一件或更少的商店在 (3,2) 保留 Select User（截图）。没有 stock 货要 (3,2)，于是暴雪自己的商店布局照旧 |
| 7.5 | Native 广度 + Lua/Reforged | ⬜ ongoing | `pnpm jass:coverage`（296/335 使用的 native 已实现 —— 并见其说明：weather 全程挂着 ✓，而 special-effect 族是 **floor-vs-census** 案例，见 7.26） |

随时跑检查：**`pnpm jass:test`**（7.0–7.2 oracle + 7.3 melee-from-the-script + 7.4 timers + **7.4c timer 泵回归** + 7.5 文字 + 7.6 region + 7.7/7.8/7.9 对象数据 + 7.10/7.11 事件 + 7.12 效果 + 7.13 单位变形效果 + 7.14 命令 + 7.15 线程/wait + 7.16 单位组 + 7.17 技能/英雄/事件 + 7.18 物品 + 7.19 屏幕输出 + 7.20 音频 + 7.21 timer 对话框 + 7.22 视野/雾/传送门/multiboard + 7.23 天气 + 7.24 镜头/过场 + 7.25 enum-index 门 + enter-region 基线 + 7.26 特殊效果 + **7.26b 效果时钟** + 7.28 选择事件）以及 **`pnpm sim:test`**（7.27 可破坏物占地 + 注册表、**7.2f 地图自己的 tech tree**），以及 **`pnpm jass:coverage`**（按用量列出未实现 native）。

> **关于 `jass:coverage` 数字的说明。** 它只数从 `war3map.j` **直接**调用的 native，所以一张地图*经* blizzard.j BJ 到达的一切 —— 组、`PolledWait`、整个 `PlaySound*BJ` 族、以及大半 multiboard 和 alliance 面 —— 在排名里都看不见。把它当下限，不是普查。7.22 至今最清楚：`SetPlayerAlliance` 在排名里是 **1 张地图**并挂 ✓（它是显式空操作，而工具按*名字*而非行为检测实现）—— 而 GUI 的整个 "Player - Make X treat Y as an Ally" 族（每张合作与队伍地图都用）经 `SetPlayerAllianceStateBJ` 到达它，哪儿都没被数到。一个 ✓ 意味着"名字出现在 `src/jass/natives/`"，不是"它能工作"。
>
> 它还通过扫描 `src/jass/natives/*.ts` 里 native 的名字来检测实现，而在 7.20 之前它只找**带引号**的。那使它把 `TriggerRegisterUnitEvent` —— 整个语料里用得最多的 native、**157 张地图** —— 报成未实现，实际上它是从*不带引号的 table key* 注册的（`natives/events.ts` 的 `REG_KINDS`）：它自己排名里的 #1 是假阳性。工具现在也认 bare-key 形式，这大半就是"已实现"从 232 跳到 250 的原因。

---

## WC3 如何跑一张地图（我们实现的模型）

一张 `.w3x`/`.w3m` 地图文件是改了名的 **MPQ 归档**。World Editor 把每个 trigger —— 无论 GUI 编写还是手写 JASS —— 编译成**一份引擎真正运行的脚本**：

- **`war3map.j`** —— JASS（我们的目标，1.30.4）。*（Reforged 上是 `war3map.lua` —— 押后。）*
- GUI 文件 `war3map.wtg`（trigger 树）和 `war3map.wct`（自定义文本）是 **editor-only** —— 游戏从不读它们。所以"跑一张地图的 trigger" = 跑编译好的 `war3map.j`。

脚本架在游戏 MPQ 里随包的两个暴雪库上（从用户自己的安装读，绝不 vendored —— 见 `AGENTS.md` 的法律边界）：

- **`Scripts\common.j`** —— 1160 个 **native** 声明 + 91 个 handle **类型** + 常量。native 是我们在 JS 里实现的引擎原语（`CreateUnit`、`SetPlayerColor` …）。
- **`Scripts\blizzard.j`** —— 923 个架在 native 上的 JASS **函数**（`…BJ` helper + `Melee*` 库）。我们*解释*它们 —— 不重新实现。

引擎调用两个入口，然后泵事件：

```
config()   // SetPlayers/SetTeams/DefineStartLocation/InitCustomPlayerSlots — 玩家 + 地图设置      [runs live]
           // → 然后宿主交出 LOBBY（Runtime.applyLobby, 7.3）：哪些槽实际 PLAYING、什么种族
           //   —— GetPlayerSlotState/GetPlayerRace，config() 不可能知道
main()                                                                                    [runs live, 7.6 — on a THREAD]
  SetCameraBounds / SetDayNightModels   (我们 no-op —— 渲染器拥有这些)
  InitSounds() / SetMapMusic()  // REAL (7.20) —— 地图的音效在这里建，SetMapMusic
                               //   启动种族的音乐播放列表（它不只是记录）
  CreateAllItems()             // SPAWNS for real (7.18) —— 预置物品是 SCRIPT 的，而
                               // 重复的 war3mapUnits.doo 物品 widget 被隐藏（rts.trySeed）
  CreateAllUnits()             // RECORDS rows only —— 那些单位已在地图上，从
                               // war3mapUnits.doo 收养（Runtime.recordOnlySpawnFns; scoped to the call, 7.3）
  InitBlizzard() / InitGlobals() / InitCustomTriggers() / RunInitializationTriggers()  // init trigger 触发 → 文字！
                               // MELEE 地图：那个 init trigger 是 "Melee Initialization" —— 它的八个 Melee* 调用
                               //   ARE 游戏（基地、资源、creep 清除、胜利条件 —— 7.3）
                               // 一个 init trigger 的 `Wait` 挂起 main() 自己 —— 余下的 init 在它之后恢复（7.15）
// 然后：rts.tick 泵 runtime → timer + 睡眠中的 trigger 线程（wait, 7.15）+ region + death/damage/attacked
//       + issued-order + spell/construct/train/hero-level + unit-state trigger 实时触发（7.4b/c, 7.14, 7.17）
```

---

## 架构 —— `src/jass/`

一个干净、自足的解释器，到我们引擎之间一座薄桥。**解释器绝不 import 渲染器或 vfs**（桥，不是 fork）—— 于是可 headless 测试并保持引擎无关。

| 文件 | 角色 |
|---|---|
| `lexer.ts` | JASS token：关键字、标识符、int/real/字符串字面量、`'fourcc'` rawcode（`rawcodeToInt`/`intToRawcode`）、运算符、有意义的换行 —— **三种终止符全部**，`\n`、`\r\n` 和裸 `\r`（见下） |
| `ast.ts` | 节点类型（globals、native/函数声明、set/call/if/loop/exitwhen/return、表达式） |
| `parser.ts` | 递归下降 → `JassProgram`。优先级：`or` < `and` < 比较 < `+ -` < `* /` < 一元 |
| `values.ts` | 值模型 —— **int 与 real 是不同 kind**（JASS `int/int` 截断！）；**real 是 SINGLE float** —— `jReal` 把每个 real 与每个 real 结果都按 NEAREST single 保存（`0.1 + 0.2` 是 0.300000012；issue #438）。Reforged 的 Lua 改为朝零舍入（docs/map-compatibility.md），那只在 Lua 里量过；handle、code 引用、null；`defaultForType` |
| `runtime.ts` | handle 表（驻留的 player/enum handle）、`MapSetup`、全局/数组、函数+native 注册表、带 seed 的 RNG、`EngineHooks` 桥 |
| `interpreter.ts` | 树遍历：调用帧、`and`/`or` 短路（`or` 比 `and` 结合更紧，在客户端量过 —— issue #375）、类型导向算术、安全默认值、循环/递归上限 —— 外加 **trigger 线程调度器**（7.15）：语句是 generator，于是 `TriggerSleepAction` 能在 action 中途挂起 trigger，`pumpThreads` 按游戏时间恢复它 |
| `natives/config.ts` | `config()` + 玩家设置 native → `MapSetup` |
| `natives/world.ts` | `CreateUnit`（+ 桥）、资源/状态 setter、单位查询、单位变形效果（7.13）、命令（7.14）、按单位 flag/动画/user-data（7.17） |
| `natives/abilities.ts` | **技能 + 英雄**（7.17）：`UnitAdd/RemoveAbility`、`Get`/`SetUnitAbilityLevel`、`SetHeroLevel`/`AddHeroXP`/`SetHeroXP`、技能点、`SelectHeroSkill` —— 全经 sim 的 trigger-effect API |
| `natives/events.ts` | trigger（`CreateTrigger`/`TriggerAddAction`/`ConditionalTriggerExecute`）、boolexpr、事件**注册** + **响应**读取、**timer**（7.4） |
| `natives/forces.ts` | **force**（玩家组）：`CreateForce`/`ForceAddPlayer`/`IsPlayerInForce`/`ForForce`/`ForceEnum*` + `GetEnumPlayer`/`GetFilterPlayer` —— "Text Message" 动作的目标（7.6） |
| `natives/groups.ts` | **单位组**（7.16）：`GroupEnum*` 扫描实时 sim（`EngineHooks.enumUnits`）、`ForGroup`/`GetEnumUnit`/`FirstOfGroup`、成员关系、`Group*Order` 批量命令 —— GUI 的 "Pick every unit in \<region\> matching \<condition\>" |
| `natives/items.ts` | **物品**（7.18）：`CreateItem`、背包族（`UnitAddItem`/`ById`/`ToSlotById`、`UnitRemoveItem`、`UnitItemInSlot`、`UnitHasItem`）、丢/给/用、充能 + 物品类型查询、`EnumItemsInRect`、以及 `ChooseRandomItem(Ex)` —— 一个 `item` handle 无论躺在地上还是坐在包里都是一个实体 |
| `natives/destructables.ts` | **可破坏物**（7.27）：架在地图自己 `war3map.doo` 记录上的 `destructable` handle —— life（`Kill`/`DestructableRestoreLife`/`Set`/`GetLife`/`MaxLife`）、动画、`Remove`/`Show`、identity、`EnumDestructablesInRect`。`CreateDestructable(Z)` **收养**已经 standing 在那些坐标的记录而不是再造一个。没有门 native：`ModifyGateBJ` 是 blizzard.j 骑在 life + animation 上，于是实现那些就点亮整个 GUI 门词汇 |
| `natives/dialogs.ts` | **dialog + game-over 路径**（7.19）：`DialogCreate`/`SetMessage`/`AddButton`/`AddQuitButton`/`Display`、dialog 按钮事件（`TriggerRegisterDialogButtonEvent` → `GetClickedButton`/`GetClickedDialog`）、`EndGame`/`PauseGame`/`IsNo{Victory,Defeat}Cheat`、以及 `CreateSoundFromLabel`+`StartSound`（胜利/失败 sting 从这里来）。这就是 melee **胜利/失败屏幕** —— 见 7.19 |
| `natives/leaderboard.ts` | **leaderboard**（7.19）：整个 `Leaderboard*` 族（创建/显示/指派给玩家、按玩家为键的行、按值/玩家/标签排序、样式 + 颜色）—— 整个 GUI leaderboard 面所骑的约 25 个 native |
| `natives/timerdialog.ts` | **timer dialog**（7.21）：倒计时窗口（`CreateTimerDialog` + 其 setter）。一个 `timerdialog` **不持时钟** —— 它是对一个 `timer` 的 *view*，每帧实时读，这就是为什么 melee 库能在 init 建窗口、两分钟后才启动 timer |
| `natives/vision.ts` | **同盟 + 两种雾**（7.22）。三个都回答 *"一个玩家能看见什么"* 的族，刻意放在一个文件里，因为最可能出错的正是混淆两种雾：**同盟**（`SetPlayerAlliance`/`GetPlayerAlliance`/`CripplePlayer` —— 有向的 per-pair 矩阵，`src/sim/alliances.ts`）、**战争迷雾**（`CreateFogModifier*`/`FogModifierStart`/`Stop`/`Destroy`、`SetFogState*`、`FogEnable`/`FogMaskEnable` → `VisionMap`）、以及**地形霾**（`SetTerrainFogEx`/`ResetTerrainFog` → `scene.distFog`），后者根本不是战争迷雾 |
| `natives/effects.ts` | **特殊效果**（7.26 —— issue #68）：`AddSpecialEffect[Loc]` / `AddSpecialEffectTarget` / `DestroyEffect` —— 让 trigger 把一个 MODEL 放进世界的四个 native。一个 `effect` 是 **persistent**（Birth → 循环 Stand → destroy 时 Death —— 而对一个**没有** Death clip 的模型，多数一次性美术都是，`DestroyEffect` *播完当前动画*，jassdoc 的话：正是这让"下一行就 create-and-destroy"惯用法能播，例如 Bleach vs One Piece 的配方光 `AIemTarget.mdl`；`MapViewerScene.endSpecialFx`），所以与 sim 的用完即弃技能美术不同，它的寿命属于脚本 —— handle 就是地图一分钟里握着、之后再销毁的东西。渲染器侧（`MapViewerScene.specialFx`）共用 buff 美术机器，含 `attachmentNode`：单位上的 `effect` **就是** buff 的 `Targetart` 在屏幕上，于是它以同样方式骑单位的动画节点。**不是**隔壁的天气族，那是一个粒子发射器。它的阶段住在 `src/render/specialFxClock.ts` —— 见 7.26b：一个效果按 GAME 时钟变老，因为 mdx 实例只在场景画它的帧上动 |
| `natives/weather.ts` | **天气**（7.23）：`AddWeatherEffect` / `EnableWeatherEffect` / `RemoveWeatherEffect` —— 地图的雨、雪、雾、光束和风。三个 native 挡在一个粒子发射器前（`src/data/weather.ts` 读 `TerrainArt\Weather.slk`；`src/render/weather.ts` 画它）。与 fog modifier 同样的 "created, not started" 形状：`AddWeatherEffect` 把效果留成 **disabled**，编辑器在下一行就发 `EnableWeatherEffect(we, true)` |
| `natives/camera.ts` | **镜头**（7.24）：`camerasetup` handle（一个保存的 SHOT —— 一袋镜头 FIELD 加一个目的地，World Editor 的镜头工具编译出的就是这个）和应用它的整个移动族 —— `CameraSetupApply*`、`SetCameraField`、`PanCameraTo*`、`SetCameraTargetController`、`SetCameraRotateMode`、`CameraSet*Noise`、`ResetToGameCamera`。WC3 里只有**一台**镜头、这里也是：一次 apply 是架在游戏镜头上的一组混合（`src/render/scriptCamera.ts`）。单位是不对称的、blizzard.j 证明它 —— 每个 SETTER 收度，`GetCameraField` 返回**弧度** |
| `natives/cinematic.ts` | **过场**（7.24）：玩家在镜头之外看到的一切 —— letterbox（`ShowInterface`）+ `EnableUserControl` + `EnableDawnDusk` + `SetGameSpeed` + 真实的 `SetRandomSeed`（`CinematicModeBJ` 展开成的清单）、**fade**（7 个 `SetCineFilter*` native，由 `DisplayCineFilter` 提交）、**transmission**（`SetCinematicScene` —— 半身像 + 说话者 + 字幕）、以及 `PingMinimap[Ex]`。**这里不注册 `…BJ`** —— 见覆盖率表下的注记 |
| `natives/multiboard.ts` | **multiboard**（7.22）：网格记分板（`CreateMultiboard`、行/列数、`…Items…` 复数 setter 与 `…Item…` 单数 setter）。native 按 **(row, column)** 寻址一格，每个 BJ 按 **(col, row)**、1-based —— 暴雪做互换。一个 `multiboarditem` handle 是**借来的**而非拥有（`MultiboardGetItem` … `MultiboardReleaseItem`），所以它是进 board 的游标，绝不是格子的拷贝 |
| `natives/sound.ts` | **音效 + 音乐**（7.20）：`sound` handle 族（`CreateSound`/`FromLabel`、`SetSoundParamsFromLabel`、`SetSound*` setter、`StartSound`/`StopSound`/`AttachSoundToUnit`/`KillSoundWhenDone`）、8 个 `volumegroup`、以及音乐接口（`SetMapMusic`/`PlayMusic`/`PlayThematicMusic`）。一个 `sound` 是**配置好的播放对象**，不是一个片段 —— native 大多只是改一个 `SoundObj`，只有 Start/Stop 抵达引擎（`SoundBoard`） |
| `natives/melee.ts` | **blizzard.j 的 `Melee*` 库站在什么上面**（7.3）：`GetPlayerSlotState`/`GetPlayerRace`（在 config.ts）、`VersionGet`、`IsMapFlagSet`、`Set/GetFloatGameState`（08:00 时钟）、`SetCameraPosition`、tech/英雄上限、`GetPlayerStructureCount`/`GetPlayerTypedUnitCount`（谁输了）、`GetResourceAmount`/`CreateBlightedGoldmine`（金矿之虚构）+ 对我们不建模的东西的显式 no-op（AI 脚本、blight、preload） |
| `natives/region.ts` | **rect / region / location**：`Rect`(+ `gg_rct_*`)、`GetRect*`、`CreateRegion`/`RegionAddRect`、`Location`/`GetLocationX/Y` —— enter/leave-region 泵所测的几何（7.4b） |
| `natives/text.ts` | **文字动作 + 逻辑**（7.6）：屏幕消息（`DisplayText…`/`ClearTextMessages`）、**飘字**（`CreateTextTag`…）、名字（`GetPlayerName`/`GetUnitName`/`GetObjectName`）、`StringHash`、本地化 |
| `wts.ts` | `parseWts` —— 地图的 `war3map.wts` trigger-string 表（把 `TRIGSTR_nnn` 占位解析成编写好的文字） |
| `natives/index.ts` | 注册表：enum 构造器（`Convert*`）+ 工具 native（`I2S`、`GetRandomInt`、MathAPI、env no-op）；调用各分组注册器 |
| `headless.ts` | 无引擎入口：给测试/工具用的 `buildInterpreter(sources, { wts })` |
| `index.ts` | **面向 app** 的加载器：经 VFS 读 `common.j`/`blizzard.j`/`war3map.j`/`war3map.wts`，跑 `config()`（+ 带 display hook 的 `main()`） |

**绝不硬崩地图。** 一个未实现的 native 按它 `common.j` 的返回类型落回类型默认值；缺函数/变量记一次日志并返回 null；失控循环/递归有上限。这就是为什么一张用了我们还没写的 native 的地图仍能跑到它能跑的最远处。

---

## issue #33 视野 bug —— 已修

**症状：** 在非 melee（自定义）地图上整张地图都被雾盖住 —— 你连自己的单位都看不见。

**原因：** `startCustom` **不播种任何 owned 单位**进 sim，而 `updateVision` 只围绕本地队伍的单位揭示 —— 于是没东西抬雾。地图预置的玩家单位被渲染了（viewer 画 `war3mapUnits.doo`），却既不 owned 也不被模拟。

**修复（`src/render/mapViewer.ts` 的 `startCustom` + `src/game/rts.ts`）：** 把每个预置**玩家**单位（owner 0–11）收养为 **owned、被模拟**的单位 —— 复用 viewer 已经渲染的 `.doo` 实例（与 `trySeed` 为 creep 做的同一套实例收养，所以没有双重渲染）。队伍来自 `teamOf(owner)`，于是本地玩家的单位共享本地队伍并抬雾；其它槽的单位也存在（世界保持活的）但像任何别的玩家那样保持被雾盖住。一个播种**门**（`enableSeeding`）让 `trySeed` 等到起始设置配好 owner/队伍，于是没有单位带着陈旧数据被收养。

在 WarChasers 上实时验证（`?dev` + agent-browser）：本地玩家拥有它的选择器 wisp，雾在它周围亮起、之外是黑；`config()` 跑在真实脚本上（5 玩家、5 起始位置）；278 个玩家单位按 owned 播种。Melee（Echo Isles）未变：town hall + 5 工人 + 91 creep，雾正确。

> 实时 `startCustom` 经解释器（`runMapScript`，带 display-only hook）跑地图的 `config()` **和 `main()`** —— 见下面 7.6。那触发地图的 init trigger，于是它的欢迎文字现在显示在 HUD 里。

### 自定义 vs melee 行为 —— 已知差异

因为自定义地图的单位是**收养**的（我们复用 viewer 预渲染的 `war3mapUnits.doo` widget）而不是像 melee 名册那样新生成的，少数行为不同。一张自定义地图行为异常时留意这些：

- **行走/攻击动画必须驱动 SAME widget 对象。** 被收养的实例仍是 `map.units` 里的一个 mdx-m3-viewer `Widget`，所以 viewer 的 `Widget.update()` 每帧自动播 *Stand* clip，除非我们在**那个 widget 对象**上设 `state = WidgetState.WALK`。`RtsController.addUnit` 为它的 entry 造一个*全新*的 `{instance, state}` wrapper（对 melee 单位正确，它们的实例不是 viewer widget），所以 `seedPlayerUnit` 必须把 `entry.unit` 重新指向原来的 `map.units` widget —— 否则 state 写落空、被收养单位冻在 Stand（行走永不循环）。**已修**（`rts.ts seedPlayerUnit`）；这正是 creep 播种早已工作的方式。
- **`.doo` 的按单位 HP 比例 / 魔法 / 英雄等级没有被应用** —— 被收养单位按满 HP / 默认魔法 / `def.level` 播种（不是编辑器放置的值）。次要；要紧时再细化。
- **自定义地图现在实时跑自己的脚本** —— `main()` 触发 init trigger（文字/任务、`bj_FORCE_*`、`SetPlayerState` 资源）、runtime 实时泵（timer + region + death/damage/attacked 事件 —— 7.4b/c），trigger 的 `CreateUnit`/`RemoveUnit`/资源/单位状态/单位变形动作落地。仍缺的是按 *effect* 的广度：只有我们接好的 native 会改游戏（见下面 7.7 / 7.13 的效果表）—— 未接的动作是空操作。`pnpm jass:coverage` 是仍缺哪些 native 的活清单。

---

## 验证（任何 trigger 改动后都做）

- **`pnpm jass:test`** —— 编译纯解释器（`tools/tsconfig.jass.json` → `.jass-build/` 里的 CJS）并跑 `tools/tests/jass-corpus-test.cjs`：
  - **7.0** 每个 `war3map.j`（+ common.j/blizzard.j）零错误解析 —— 永久回归门。
  - **7.1** `config()` 起始位置 == `war3map.w3i`，在 PlunderIsle (2) 和 WarChasers (5) 上。
  - **7.2** `CreateAllUnits()` 计数 == `war3mapUnits.doo`（PlunderIsle 82==82；WarChasers ~321 vs 334，差值 = 地图从 trigger 刷出的单位 / 非单位 `.doo` 条目 —— 在 7.4 之前是预期）。
- **`pnpm jass:coverage`** —— `tools/native-coverage.mjs`：common.j 的 1160 个 native 中，**335 个被使用**于 165 张捆绑地图；按 #maps 排序打印，已实现的带 ✓。从"未实现"清单顶部挑下一批。
- **Live**（自定义地图行为）：按 `live-browser-testing` 工作流驱动应用（临时 `?dev=` 自动挂载 + `agent-browser`），加载一张场景地图，确认自己的单位可见且雾行为正常。

只读开发者自己的本地安装（`Warcraft III/` 被 gitignore；我们随包发布零暴雪资产）。

---

## 来源

- **真实 MPQ** —— `Scripts\common.j` / `Scripts\blizzard.j` 是精确 native 签名与 BJ 行为的权威。始终对着它们验证（`AGENTS.md` prime directive）。
- **[world-editor-tutorials.thehelper.net](https://world-editor-tutorials.thehelper.net/triggers.php)** —— 关于 GUI trigger 行为（事件/条件/动作）最完整的目录，issue 指向它来解释 trigger 语义（飘字、region 等）。收录在 [`REFERENCES.md`](REFERENCES.md)。
- **[W3X file format spec](https://867380699.github.io/blog/2019/05/09/W3X_Files_Format)** —— 地图归档内各文件的二进制布局（`war3map.j`/`.wtg`/`.wct`/`.w3i`/`war3mapUnits.doo`）。
- **Warsmash**（开源 Java WC3 引擎）—— 研究它的 JASS 处理学 *行为*，绝不搬其 GPL 代码。
- **[JASS scripting references](REFERENCES.md#jass-scripting-references)** —— JASS Manual BNF（语法）+ Jassbot（native 查询）。

## 事件运行时（7.4a —— done, headless）

WC3 trigger 是 **Event-Condition-Action**：脚本 `CreateTrigger`、在一个事件上注册它（`TriggerRegister*Event`）、添加条件/动作；事件触发时引擎设置线程局部的**事件响应**（`GetTriggerUnit`、`GetEnteringUnit`、`GetExpiredTimer` …）供动作读。已建：

- **`src/jass/natives/events.ts`** —— trigger 对象、`Condition`/`Filter`/`And`/`Or`/`Not`、事件**注册** native（记进 `runtime.triggerRegs`，以内部 `kind` 标记）、事件**响应**读取器、以及 **timer**（`CreateTimer`/`TimerStart`/`PauseTimer`/`GetExpiredTimer`/…）。
- **`src/jass/interpreter.ts`** —— **触发**引擎：`fireTrigger(trig, responses)`（压响应 → 求值条件 → 跑动作 → 弹）、`advanceTime(dt)`（泵 timer → 跑 handler 代码 + 触发 `timerExpire` trigger、周期重装）、以及一个 sim 桥为 enter-region / 单位死亡 / … 调用的通用 `fireEvent(kind, responses, matcher)`。注册住在 native 里，触发在解释器上（它需要求值循环）。

验证（`pnpm jass:test` §7.4）：一个周期 1 秒 timer 在 3.5 秒内恰好触发其 trigger 3× 且 `GetExpiredTimer` 正确，一个一次性 timer 无论经过多久都恰好触发一次。

## 文字逻辑 + 文字动作（7.6 —— done, live）

GUI 的 **"Text Message"** 与 **"Floating Text"** 动作，加上它们据以拼消息的**字符串函数**。这是第一个一路接到屏幕的 trigger 子系统 —— 地图自己的 init trigger 现在把文字放进 HUD。已建：

- **`src/jass/natives/text.ts`** —— 两个 "text" 族：
  - **文字动作：** 屏幕消息（`DisplayTextToPlayer`/`DisplayTimedTextToPlayer`/`ClearTextMessages`）经 `displayText`/`clearText` 引擎 hook；**飘字**（`CreateTextTag` + 全部 setter）作为活的 `TextTagObj` 存在 `runtime.textTags` 里供渲染器轮询（不是每个 setter 就 push-emit —— BJ helper 在位置*之前*设文字，急切 emit 会快照到配置中途的 tag）。
  - **文字逻辑：** 名字（`GetPlayerName`/`SetPlayerName`，`GetUnitName`/`GetObjectName` 经 `unitName`/`objectName` 数据 hook；`GetHeroProperName` 是英雄从它的 Proper Names 里**抽到**的名字、`heroProperName`，地图可以拿它当一个随机名字池）、真实 32 位 `StringHash`（FNV-1a）、以及恒等的 `GetLocalizedString`/`Hotkey`。
- **`src/jass/natives/forces.ts`** —— **force**（玩家组）是先决条件：GUI 的 "Game - Display text" 动作编译成 `DisplayTextToForce(GetPlayersAll(), msg)`，而 blizzard.j 把每个以 force 为目标的文字 helper 门控在 `IsPlayerInForce(GetLocalPlayer(), toForce)` 上。`CreateForce`/`ForceEnumPlayers`/`ForForce`/… 一存在，blizzard.j 自己的 `InitBlizzardGlobals` 就免费填好 `bj_FORCE_ALL_PLAYERS`/`bj_FORCE_PLAYER[]`。一个 `ForceEnum*` 走**已入座**的玩家（computer、中立/可救援的、以及离开者）而绝不是空椅子（`enumSlots`）。
- **`src/jass/wts.ts`** —— `parseWts`：World Editor 不内联编写好的字符串，它发 `TRIGSTR_nnn` 占位并把文字放在 `war3map.wts` 里。`Runtime.resolveTrigStr` 在解释器的字符串字面量咽喉点替换它们，于是 `"TRIGSTR_019"` 渲染成 *"The gates have been opened…"*。
- **`src/render/mapViewer.ts`** —— `runMapScript()` 带 **display-only hook** 跑 `config()` **+ `main()`**（没有 `createUnit`，所以单位放置仍来自 `.doo` 收养 —— 7.2b 不变）。`main()` → `InitBlizzard` → `RunInitializationTriggers` 触发地图的 "Map Initialization" trigger，于是欢迎/任务文字出现。
- **`src/ui/hud.ts`** —— 左上一块 WC3 风格消息日志；`formatColorCodes` 尊重 `|cAARRGGBB…|r` 颜色段和 `|n` 换行。

验证（`pnpm jass:test` §7.5）：`DisplayTextToForce`/定时经 `bj_FORCE_ALL_PLAYERS` 抵达本地玩家、`ClearTextMessagesBJ` 清一次、`CreateTextTagLocBJ` 造一个 tag（size→height 0.023）、`SubStringBJ`/`GetPlayerName`/`StringHashBJ` 返回正确值 —— 全部经 **真实** blizzard.j BJ。在 WarChasers 上**实时**验证：它的欢迎行 + 四条 `|cff32cd32HINT|r` 提示从地图自己的 init trigger 渲染进 HUD（296 次 trigger 注册、19 个 timer、374 行单位记录；`main()` 约 100 ms 跑完；无重复单位）。

## 实时事件泵（7.4b —— done, live）

`main()` 在 init 期间把 trigger 注册到事件上，但在 sim 抛那些事件之前什么都不会触发它们。泵住在 **`src/render/mapViewer.ts` 的 `pumpMapScript(dt)`**，由帧循环在每个（非暂停）sim step 调用：

- **Timer：** `interp.advanceTime(dt)`（7.4a 已建）—— `TimerStart` handler + `TriggerRegisterTimerExpireEvent`。
- **进入/离开 region：** `interp.pumpRegions(unitSnapshots)`。GUI 的 "Unit enters (region)" 动作编译成 `TriggerRegisterEnterRectSimple(trig, gg_rct_X)`，所以 **`src/jass/natives/region.ts`** 实现 `Rect`（+ `main()` 里 `CreateRegions()` 建的 `gg_rct_*` 几何），而 **`Interpreter.pumpRegions`** 每 tick 把每个已注册 rect 内的单位集合与上一 tick 做 diff —— 在一次穿越时带 `GetTriggerUnit` / `GetEnteringUnit` / `GetLeavingUnit` 触发 trigger（注册时已在内部的单位播种一个静默基线，与 WC3 一致）。Sim 单位不是解释器造的（是 `.doo` 收养的），所以 `Runtime.unitForSim` 按 sim id 铸一个稳定的 `unit` handle，保持实时以便 `GetUnitX`/`GetOwningPlayer` 读当前值。
  一个 COMES INTO BEING 的单位立刻进入它所在的 region，而不是 tick 末尾：脚本的 `CreateUnit` 在返回前就穿越并在那里跑注册的 FILTER（`enterRegionsNow`），引擎自己的新生者（一座被立起的建筑、一个训练出的单位）在泵的 TOP 进入，早于它们的 order 与 construct 事件（`enterNewUnits`）。单位 indexer 建在那个事件上，而一张在创建后的下一行隐藏或命令单位的地图否则会发现它未被索引（W3Champions' Castle Fight；docs/map-compatibility.md）。trigger 自己的 CONDITIONS AND ACTIONS 等创建线程放手（`fireBirthCrossings`）：Test of Balance 在 `CreateUnit` 之后几行用 `SetUnitUserData` 标记一个巨人并抬高 boss 的生命，它的 enter trigger 读前者、治疗后者。跑在调用内部时，每个第 7 天的 boss 少 1000 生命走进来。
- **死亡 + 战斗**（7.4c）：sim 在事情发生的那一刻记录事件快照（victim/killer、target/source、attacked/attacker）—— `kill()`、`landDamage()`、攻击挥击提交 —— 但**只**记加载的脚本实际注册的那些种类（`captureDeaths`/`captureDamage`/`captureAttacks`，由 `runMapScript` 扫描 regs 设置；于是不监听的地图 —— 或 melee —— 一分不花）。每 tick `pumpMapScript` 排空并分派它们：
  - `interp.pumpUnitDeaths` —— `TriggerRegisterDeathEvent`（特定单位）、`EVENT_UNIT_DEATH`（53）、以及按 victim 的 owner 匹配的常见 `EVENT_PLAYER_UNIT_DEATH`（20，按玩家）→ `GetDyingUnit`/`GetKillingUnit`。
  - `interp.pumpDamageEvents` —— `EVENT_UNIT_DAMAGED`（52，按单位）→ `GetEventDamage`/`GetEventDamageSource`。
  - `interp.pumpAttackEvents` —— `EVENT_UNIT_ATTACKED`（62）+ `EVENT_PLAYER_UNIT_ATTACKED`（18）→ `GetAttacker`。
  全部经同一个 `dispatchToRegs(responses, matcher)` helper（单位/owner/enum/filter 匹配抽出）。
- **Show Regions**（HUD 调试按钮，作弊栈底部）：在地形上勾出每个 `gg_rct_*`、名字居中其内 —— 用来目视 enter/leave trigger 在哪触发。

验证（`pnpm jass:test` §7.6/§7.10/§7.11）：enter 在每次穿入时触发、对一个已在内部的单位不触发；leave 触发一次；一次死亡触发 owner 匹配的 `EVENT_PLAYER_UNIT_DEATH`（不是另一个玩家的）；`EVENT_UNIT_DAMAGED` 只为被击单位触发且 `GetEventDamage`/`GetEventDamageSource` 正确；`EVENT_PLAYER_UNIT_ATTACKED` 为 owner 匹配的攻击带 `GetAttacker` 触发。**实时**验证：WarChasers Archer 基座上的 wisp 触发其 trigger；在 ExtremeCandyWar 杀一个单位触发 7 个死亡 handler；两个敌对单位自动交战产生 17 个攻击事件 → 90 次 attack-trigger 触发，以及 30 个伤害事件（数量 + 来源已解析）。

## 实时单位创建 / 移除（7.2b —— done live, base-game types）

一个 trigger 的 `CreateUnit` 现在在地图上放一个**真实**单位，`RemoveUnit`/`KillUnit` 把它取走。建在 **`src/render/mapViewer.ts`** + sim/RTS 层：

- **`createUnit` hook**（`src/game/jassHooks.ts` 里的 `authority.createScriptUnit` → `src/game/rts.ts` 里的 `RtsController.createScriptUnit`）—— 在我们的 `UnitRegistry` 里解析 rawcode 并立刻造 **sim** 单位，用一个来自 `RtsController.reserveUnitId()` 的 id，因为 JASS 需要 *同步* 拿到 unit handle 而下一条语句可能命令或配置它。JASS facing（度）→ sim 弧度。单位的 BODY 排队（`scriptSpawns`），渲染器在排空队列时加载模型并挂上（`drainScriptSpawns`）；headless 宿主永不排空。
- **record-only 门** —— 不重复放置预置单位的关键。`Runtime.recordOnlySpawnFns`（`src/jass/runtime.ts`）点名 `CreateAllUnits`，当对它的调用在栈上时（`spawnSuppressed`），一个 `CreateUnit` 记录其 `JassUnit` 行并把 handle 绑到已经 standing 在那里的单位（`findPlacedUnit`）而不是生成 —— `.doo` 收养仍拥有预置单位。门限定在 CALL 而非 `main()`，于是 melee init 的起始单位（也在 `main()` 内创建）真实生成；一张没有 `.doo` 单位的地图放下门、让脚本放置它们（`src/jass/index.ts`）。
- **`RemoveUnit`/`KillUnit`** —— `SimWorld.removeUnit`（无死亡/尸体）和 `killUnit`（死亡动画 + 尸体），由已有的 `drainRemovals`/`drainDeaths` → `onRemove`/`onDeath` 路径与渲染侧对账。

在 WarChasers 上**实时**验证：trigger 生成的 base 单位（2 个步兵 + 一个 Paladin 英雄）带 HP/魔法条、选择圈、队伍颜色渲染；把 wisp 开到 Archer region 上 `RemoveUnit` 了它（计数 −1）。

## 自定义对象数据（7.2c/7.2d/7.2e —— done live: 单位 + 技能 + 物品）

自定义地图在对象数据文件里定义自己的类型：一个 *custom* 表（基于一个 base-game 类型 + 字段覆盖的 NEW 4-char id）和一个 *original* 表（在 base 类型上就地覆盖）。我们的注册表只带 base-game 类型，于是自定义 rawcode 找不到。建在 **`src/data/objectData.ts`** + `UnitRegistry`/`AbilityRegistry`/`ItemRegistry` 上的 per-map overlay（一个 `get()` 先查的 `custom` map；换图时 `clearCustom()` 于是一张地图不泄漏到下一张 —— `ItemRegistry` 也重建它的随机掉落 `byLevel` 索引）。`mapViewer.loadMapObjectData()` 在 `startCustom` 顶部跑全部三个。

- **单位 —— `applyMapUnitData(registry, w3u, wts)`** 解析 `war3map.w3u`（mdx-m3-viewer `War3MapW3u`），克隆 base `UnitDef`、应用覆盖、安装它。字段码是 4 字符 META id（`umdl`=模型、`unam`=名字、`uhpm`=HP、`uabi`/`uhab`=技能 …）**直接**映射到 `UnitDef` 字段 —— 字段少、无按等级索引 —— 对着 `Units\UnitMetaData.slk` 验证。未映射码从 base 继承（安全）。
- **技能 —— `applyMapAbilityData(registry, w3a, abilityMeta, wts)`** 用等级/变体解析器（`War3MapW3d`，`useOptionalInts=true`）解析 `war3map.w3a`。技能按等级索引（每 rank 一个值），其 DataA..DataI 列使用**按技能**的字段码（`Hhb1` = Holy Light 的治疗、`Ocr1` = Critical Strike 的几率），所以映射是 **meta 驱动**的：每个覆盖经 `Units\AbilityMetaData.slk` 路由 —— 其 `field` 列点名目标（`Area`、`Cool`、`Data` …），`data` 给出 DataA..I 槽（1–9）；modification 的 `levelOrVariation` 是 rank。克隆保留 base 的 **`code`**（sim 的分派键），于是一个自定义 "Super Holy Light" 仍以被覆盖的数字跑 Holy Light 的行为。
- **物品 —— `applyMapItemData(registry, w3t, wts)`** 解析 `war3map.w3t`（扁平、无等级数据 —— 复用 `War3MapW3u`），克隆 base `ItemDef`，经直接码表应用覆盖（`unam`=名字、`iabi`=授予技能、`icla`=class、`igol`=gold、`iusa`=usable …）。物品没有 MetaData SLK，所以 —— 与单位一样 —— 码直接映射。一个物品的*行为*骑在它携带的技能上（`iabi` → 按每个技能的 `code` 分派），所以只要那些 base 技能已知，一个自定义物品就能工作。

这四个没有一个碰 tech GRAPH —— 一座建筑*训练、卖、研究、建造或升级成*什么是第五个 overlay，在 `TechRegistry` 上，而它正是一张自定义地图命令卡实际据以绘制的东西。见下面 **7.2f**。

验证（`pnpm jass:test` §7.7/§7.8/§7.9）：WarChasers 的 `EC12` → Shandris 模型 + wts 名字 + 继承 `isHero`；ExtremeCandyWar 的 `A000` 技能继承 base `code` + level-1 `area == 425` + `Oar1` DataA → `data[0]`；其 `I000` 物品解析为 "Kael's Will"（Artifact，授予技能 `AIda`，usable）。**实时**验证：Archer 基座刷出真实 Shandris 模型的英雄（截图）；自定义技能 + 物品都在浏览器内带正确字段解析。（名字/tooltip 经 `war3map.wts` 解析 `TRIGSTR_` 引用。）

## 地图自己的 tech tree（7.2f —— done, live）

上面四个加载器回答*一个自定义类型 IS 什么*。它们不回答**一座建筑 OFFERS 什么** —— 而那是一张独立的图。`Trains`、`Sellunits`、`Sellitems`、`Makeitems`、`Researches`、`Builds`、`Upgrade`、`Requires`、`DependencyOr` 和 `Revive` 的每一个都住在按种族的 **Profile** INI（`UnitMetaData.slk` 的 `slk` 列对全部都这么说）里，那正是 `src/data/techtree.ts` 从安装读的东西，也正是地图对象数据覆盖的东西。`TechRegistry` 没有 per-map overlay，于是一张自定义地图的建筑答"不训练什么、不卖什么"，`buildCommandCard` 画一张空卡。

**`applyMapTechData(tech, {w3u, w3t, w3a, w3q}, wts)`**（`src/data/objectData.ts` 底部）闭合它。一次调用覆盖全部四个文件，因为**一张图覆盖全部四个 id 空间** —— 单位与物品共享 `ureq`/`urq1..8`/`urqa`/`urqc`（`ureq` 同时带 `useitem=1` 和 `useunit=1`），技能用 `areq`，升级用 `greq`。容易弄错、且被测试钉住的规则：

- **一个自定义对象 ALWAYS 被安装，哪怕它没覆盖任何 tech 字段。** 克隆不继承没给它的东西，于是一张只是给 Tavern 改名的地图否则会丢掉它的八个英雄。一个 *original*-table 对象只在它真的说了 tech 形状的东西时才安装，于是一张重调 Footman 伤害的地图不会把 overlay 塞满拷贝。
- **空字符串是 VALUE，不是缺失。** 在对象编辑器里清空字段是地图说"完全没有 requirements"的方式 —— tester 在每个 Tavern 英雄上清空 `ureq`/`urq1`/`urq2`（于是没有祭坛也能买一个），并在全部 88 个升级上清空 `greq`。
- **一个升级的 `Requires` 按 LEVEL 分层，且等级骑在 `levelOrVariation` 上**，1-based，所以 tier index 是 `level - 1`（`Requires` 门控 1 级，`Requires1` 门控 2 级）。对着 tester 自己的 `.w3q` 验证：它恰好在三级 Blacksmith 升级的 lvl 2 *和* lvl 3 清空 `greq`，在单级的那些的 lvl 1 清空。
- **`Requirescount` 只 GROWS 阶梯。** tier 以各自的字段到达，地图没提的一个 tier 保留 base 类型原有的 —— WC3 存的是整条阶梯，不是 diff。
- **overlay 必须 RE-INDEX。** `TechRegistry.satisfies()` 从 `Upgrade`/`DependencyOr` 派生，于是地图自己的 tier 链（`h02X → h02Y`）必须替它的父代作答 —— 且 `clearCustom()` 一跑就必须停止作答。

同一张地图撞上的两张硬编码表，顺手一起修了，因为是同一个 bug（从未抵达 install 派生清单的地图数据）：

- **一件货的 SHELF。** `usma`/`usrg`/`usst`（单位的 `stockMax`/`stockRegen`/`stockStart`）和 `isto`/`istr`/`isst`（物品的）在 `objectData.ts` 里没有 setter，于是一张给自己商店备货的地图 —— tester 在 642 个类型上设 `usrg`、273 件物品上设 `istr` —— 拿到它克隆源的库存排程。
- **worker 不是五个 id 的列表。** WC3 不留 worker 类型的登记表：采集是一个 ABILITY（`Ahar`、`Aaha`、`Ahrl`、`Awha`），一个在其 `abilList` 里列出其中之一的单位就会采集 —— 这就是为什么 Object Editor 对"我地图自己的 worker"的整个配方就是把 `Ahar` 放到某个东西上。`WORKERS[def.id]` 漏掉每个自定义 builder，而由于 `SelectionInfo.isWorker` 是 `!!u.worker`，可见的一半是 tester 的四个 builder **完全没有 Build 按钮**。现在也按技能 code 为键（`workerProfileFor`，`src/data/races.ts`），并先解析 alias 到 base code，好让地图基于 `Ahar` 的 `A000` 也算。
- **资源 DEPOT 也不是十三个 id 的列表**，而且是同一个技能技巧再往前一步：**`Artn`**（"Return Resources"），其两个 Data 列（`AbilityMetaData.slk` 里的 `Rtn1`/`Rtn2`）**就是** sim 已保留的两个 flag。游戏恰好发它的三个 alias，整条规则都在那张表里：`Argl` "Return (Gold & Lumber)" (1,1) 在人类与兽人大厅上，`Arlm` "Return (Lumber)" (0,1) 在 Lumber Mill、**War Mill**、**Graveyard**、Necropolis 链和 Tree 链上，`Argd` "Return (Gold)" (1,0) 没有 stock 东西携带。于是 WTii's Unit Tester 自己基于 `htow` 的大厅（`h02X`）现在收 deposits —— 它像继承模型那样继承 `Argl` —— 而 STOCK 数据里的两个洞随之补上：`ofor` 和 `ugrv` 不在旧 id 集合里，于是兽人和不死的木头得一路走回大厅。**一处对数据的刻意偏离：** 一个 `TownHall` 分类的建筑即使在 `Artn` 行说只收木头时也收 GOLD，因为 Necropolis 和 Tree 链只带 `Arlm` —— 真实游戏里两个种族的金子都不离矿，而我们建模暗夜精灵的版本却不建不死的（"we do not model a Haunted Gold Mine"，`world.ts`），所以我们的 acolytes 得搬运它、需要地方放。Haunted Gold Mine 落地时去掉这个子句。

验证（`pnpm sim:test` §map-tech）用测试里造的而非读磁盘的 w3u/w3q blob，于是在任何机器上都能跑。在 tester 地图以及 Echo Isles 上验证**实时**的无回归那一半 —— 见 7.2f 行。

### ……以及三条由 MAP 决定、我们替它决定的规则（7.2g）

7.2f 让 tester 的建筑可点之后，对着真实客户端报出：

- **只有 TRAINS 的建筑才拿 rally point。** `TechRegistry.producesUnits` 是 `Trains`、没有别的 —— `Sellunits` 是不同字段、不同东西。WC3 不在 Tavern、Mercenary Camp、Goblin Laboratory 或 Shipyard 上放 Set Rally Point，而 tester 上真实客户端唯一集结的是它的祭坛。一条规则放一处，因为两个调用者从它推导 `BuildingState.producesUnits`（出生和升级）且它们绝不能意见不同。按钮之外的两个后果：一个 12 件货的商店恰好填满 4×3 卡片，而为 rally 预留 (3,1) 让它丢了一件货；以及被雇单位不再被 WALK 到任何地方 —— `applyRally` 现在门控在 `SimWorld.acceptsRally` 上，这要紧是因为这张地图把每个买来的单位在进入商店 region 的瞬间传送进竞技场，而一个仍带着移动命令的单位会直接走回去。
- **地图可以 CLEAR 建筑的地面贴图** —— `uubs`（unitUI `uberSplat`）。清空字段是一个值而非缺失："这座建筑不留地面疤痕"。tester 在全部 111 座建筑上清空它，而每一个都在底下草地上画着 Human Farm 的 `HSMA` 地基环。
- **creep 营地不需要任何新东西，而这正是要点。** 整张地图由 enter-region 驱动 —— 48 个 `TriggerRegisterEnterRectSimple` —— 一个 "Creep - …" 商店靠卖一个 BORN 在 `gg_rct_Kill_Trained_Creep_Units` 内的标记单位工作：一个 trigger 炸掉它，另一个匹配其类型并在自己的三个 rect 上以 `CreateNUnitsAtLoc` 于 `PLAYER_NEUTRAL_AGGRESSIVE` 下搭出真正的营地。`pumpRegions` 已经把在被监视 rect 内创建的单位算作进入它（它不在上一时刻的成员集合里），所以这机制在 7.2f 给商店一张卡的瞬间就活了。它现在是触发器引擎最锋利的端到端检查，而且值得知道 WHY 它此前在测试里一直静默：**`mapScene().mapScript = null` —— `live-browser-testing` memory 里那个解放镜头的动作 —— 关掉整个 trigger 泵。** 当你测的是 trigger 时，改用 `scriptCam`/`cinematic` 冻镜头。

## 落地的 trigger 效果（7.7 —— done, live）

触发一个 trigger 只是循环的一半 —— 它的 *动作* 必须改变游戏。动作 native 经 `EngineHooks` 路由到 sim（`mapViewer.textHooks()`）；目前接好的：

| Native | 效果 |
|---|---|
| `SetPlayerState` / `GetPlayerState`（+ 骑在它们上的 `AdjustPlayerStateBJ` / `SetPlayerStateBJ` 族） | 玩家 **gold / lumber** ↔ `SimWorld.stashOf`；**food cap/used** 从 `rts.foodFor` 读（派生，只读） |
| `SetUnitState` / `GetUnitState` | sim 单位上的 **life / max-life / mana / max-mana** |
| `CreateUnit` / `RemoveUnit` / `KillUnit` | 生成 / 丢弃 / 杀死一个真实 sim+render 单位（7.2b） |
| `DisplayTextTo…` / `ClearTextMessages` / `CreateTextTag` | HUD 消息日志 / 飘字（7.6） |

因为 HUD 实时读 `stashFor(localPlayer)`，一次 `SetPlayerState` 写在下一帧就出现在资源条上 —— 无需额外管道。验证（`pnpm jass:test` §7.12）：`SetPlayerState` + `AdjustPlayerStateBJ` + `SetPlayerStateBJ` + `GetPlayerState` 经真实 BJ → 金 650、木 300。**实时**验证：ExtremeCandyWar 的 init trigger 给每个玩家发 300 起始金（自定义地图以前停在 0/0），并随地图收入 timer 触发而往上 tick。

## 单位变形效果（7.13 —— done, live）

让 trigger **可见地移动 / 换主 / 换装一个单位** 的 native —— 7.7 效果线程的后半。每个都是一座小桥方法；sim 已有大半原语（`teleportUnit`、`changeOwner`、按单位 `facing`/`speed`）。已建：

- **`src/jass/natives/world.ts`** —— 效果 native，全部经 `EngineHooks` 路由：
  - **移动：** `SetUnitX`/`SetUnitY`/`SetUnitPosition`/`SetUnitPositionLoc` → `SimWorld.setUnitPosition`，单位 **EXACTLY** 站在那个点 —— 绝不是 32 单位格中心，那是 `teleportUnit` 为 Blink 做的 snap，也正是把 Azeroth Grand Prix 的推车（只靠每 0.05 秒的 `SetUnitPositionLoc` 驱动、其速度从走过距离读回）压到半速并搁浅在静止上的东西。Jassbot 在两族之间划了线：`SetUnitX/Y` "ignores all pathing" 且保留单位命令；`SetUnitPosition[Loc]` 尊重地形（被拒的点落到 NEAREST 合法点 —— 被开进墙的推车沿墙擦过）并发出 `stop`。一栋 **STRUCTURE** 从不被挪位、且带着自己的寻路盖印（`moveStamp`）：Founders of the North 把每座完工的建筑放回自己的点上来转向它，而它自己的盖印过去把它挤开。帧的模型同步跑在脚本泵之后（`RtsController.syncDrawn`），否则一个 trigger 移动的单位会比跟它的镜头慢一步绘制。`tools/tests/sim-script-move-test.cjs`。`SetUnitFacing`（瞬时）/ `SetUnitFacingTimed`（按单位转向速率转）→ `setUnitFacing`。JASS 角度是**度**；sim 是弧度（在边界换算）。
  - **所有权：** `SetUnitOwner` → `setUnitOwner`（owner **+ team**，于是效忠/视野跟着变），且当 `changeColor` 时给队伍着色的模型部件重新上色。它还经新的 `NativeCtx.fireEvent` 同步抛 **`EVENT_PLAYER_UNIT_CHANGE_OWNER`**（id 270），带 `GetChangingUnit`/`GetChangingUnitPrevOwner`/`GetTriggerPlayer`（按失去方玩家匹配 —— 常见的 "any unit" 注册覆盖每个槽）。`SetUnitColor`（以前是静默空操作 —— hook 缺失）现在也重新上色。
  - **状态：** `PauseUnit`/`IsUnitPaused` → 新的 `SimUnit.paused` flag，门控在 `tick`（无命令）、`tickMovement`（停住）和转向那一遍（冻住朝向）—— 与 `stunned` 门完全一样。
  - **外观（仅渲染，在 `RtsController` 上）：** `SetUnitScale`（Entry `baseScale`）、`SetUnitVertexColor`（0–255 → 0–1 模型 tint，重涂在雾变暗那一遍之上）、`SetUnitFlyHeight`（sim 高度 **和** 渲染 Z 抬升）、`SetUnitTimeScale`（动画速率）。
  - **速度/转向：** `SetUnitMoveSpeed`（同时设 `speed` **和** `baseSpeed`，否则一次 slow/haste 重算会覆盖它）、`SetUnitTurnSpeed`。
  - **实时 `Get*`：** `GetUnitX`/`Y`/`Facing`/`MoveSpeed`/`FlyHeight` 现在优先 **sim 的实时值**，而非 JASS handle 上出生时的字段（否则脚本创建的单位的 handle 在它移动时永不更新）。
- **`src/render/mapViewer.ts` 的 `textHooks()`** —— 桥：sim 变更器经 `rts.simWorld`，仅渲染的经 `rts`（`setUnitScale`/`setUnitVertexColor`/`setUnitFlyHeight`/`setUnitTimeScale`/`setUnitTeamColor`）。`SetUnitOwner` 经 `teamOf(player)` 解析新队伍。

验证（`pnpm jass:test` §7.13）：一个 `CreateUnit` 出来的单位经真实 `common.j`/`blizzard.j` 驱动 —— `SetUnitX/Y` → (512,256)、`SetUnitFacing` → π、`SetUnitScale` → 1.5、`SetUnitVertexColor` 255,0,0,255 → [1,0,0,1]、`SetUnitFlyHeight` → 200、`SetUnitMoveSpeed` → 400、`PauseUnit`+`IsUnitPaused` 往返、`SetUnitOwner` → owner 5 + 颜色，换主 trigger 触发一次且 `GetChangingUnitPrevOwner == Player(2)`；`Get*` 读回实时值。在 Echo Isles 上**实时**验证（经实际 `EngineHooks` 驱动）：一个农民放大 ×2.6（巨人）、一个染红、一个换主到玩家 1 于是队伍颜色变化**且食物计数从 5/12 掉到 4/12**（所有权是真的）、town hall 放大（截图）。

## Trigger 命令（7.14 —— done, live）

与效果对应的事件一端：trigger 告诉一个单位**做什么**（`IssueXOrder`），并在**任何**单位被下令时作出反应（`EVENT_..._ISSUED_ORDER`）。这是 TD/刷怪的解锁 —— trigger 创建的单位现在能行军和战斗。已建：

- **`src/jass/orders.ts`** —— order 字符串↔id 词汇表（`ORDER_IDS`）：通用移动/攻击命令键到真实引擎常量（0x000D0000 块 —— `move` 851986、`attack` 851983、`smart` 851971、`stop` 851972、`patrol` 851990、`holdposition` 851993），于是一次 GUI 比较（`GetIssuedOrderId() == OrderId("attack")`）*和*一段手写字面量都能匹配。**技能 order 也带引擎的 id**（`src/jass/orderIds.ts`，从 WurstStdlib2 的 `Orders.wurst` 生成）：`OrderId("blizzard")` 到处都是 852089，而手写或优化过的脚本写的是 NUMBER —— DotA v6.77b AI 按 raw id 下令上千次、并把 AI 门控在 `GetUnitCurrentOrder(u) < 852000` 这类比较上。只有引擎从未编号的字符串才被铸一个（在引擎块之上）。背包的 order **没有字符串**（`SPECIAL_ORDERS`：852008–852013 用槽 0–5，852002–852007 拖到它），rawcode 范围内的 id 是一个 OBJECT（`IssueImmediateOrderById(barracks, 'hfoo')` 训练；`IssueNeutralImmediateOrderById(player, shop, 'h06N')` 以那个玩家的名义购买 —— `Authority.issueNeutralOrder`），而一个单位没有该技能的技能 order 被 REFUSED 而不是降级成移动。`OrderId` 对一个不是 order 的字符串返回 0。
- **`src/jass/natives/world.ts`** —— `Issue{Immediate,Point,Target}Order`（+ `ById` / `PointLoc` 变体），经桥路由；`OrderId`/`String2OrderId`/`OrderId2String`/`GetUnitCurrentOrder`。
- **`src/game/rts.ts` 的 `issueUnitOrder`** —— 把通用 order id + target kind 映射到 sim 已有的 `issue*` 命令（point `attack`→`issueAttackMove`、`patrol`→`issuePatrol`、否则 `issueMove`；target `attack`→`issueAttack(force)`、smart-on-a-unit → 敌人 `issueAttack` / 盟友 `issueFollow`；immediate `stop`/`holdposition`）。与玩家 `order()` 路径不同，它**不**门控在所有权上 —— 一个 trigger 能命令任何单位。
- **Order 事件 —— 在 sim 捕获、在解释器排空**（与 death/damage/attack 同一形状，7.4c）。关键：捕获**只在显式 order 边界**发生 —— `IssueXOrder` native 和玩家命令路由（move/attack/attack-move/patrol/follow 的 `order()`，加 `stopSelected`/`holdSelected`）—— **绝不**在 sim 共享的 `issue*` 方法里，内部 AI（auto-acquire、creep guard、报复）也调用它们。于是自动获取重定目标保持静默，与 WC3 一致。`SimWorld.noteOrder` 缓冲（由 `captureOrders` 门控）；`drainOrderEvents` + `Interpreter.pumpOrderEvents` 分派到 `EVENT_(PLAYER_)UNIT_ISSUED_ORDER`（38/75，无目标）、`_POINT_ORDER`（39/76）、`_TARGET_ORDER`（40/77），带 `GetIssuedOrderId`/`GetOrderPointX/Y`/`GetOrderPointLoc`/`GetOrderTargetUnit`。

验证（`pnpm jass:test` §7.14）：issue native 带正确 id + kind + point/target 抵达桥（`IssuePointOrder("attack",512,256)` → 851983/point、`IssueTargetOrder("smart",tgt)` → 851971/target、`stop` → 851972/immediate）；`OrderId("move")==851986`、`OrderId2String(851983)=="attack"`、`GetUnitCurrentOrder` 实时；事件按 owner 分派 —— `ISSUED_POINT_ORDER` 只为持有玩家触发且 `GetIssuedOrderId==851983` / `GetOrderPointX==640`，`ISSUED_TARGET_ORDER` 触发一次且 `GetOrderTargetUnit` 是正确单位。在 Echo Isles 上**实时**验证：一个 trigger 的 `IssuePointOrder` 让 5 个农民成队形走过地图（idle → move 851986 → attack-move 851983，位置推进约 2100 单位），然后 `PauseUnit` 把他们冻在半步（截图）。

## Trigger 线程 —— wait（7.15 —— done, live）

GUI 的 **"Wait"** 动作，也是引擎里最大的 *正确性* 洞：不是缺功能，而是**执行错**的功能。一个 WC3 trigger 的 action 跑在一个可被 `TriggerSleepAction` 中途挂起的**线程**上；引擎在 N 秒游戏时间后恢复它。我们把 action 直接同步跑完，于是：

- 一个裸 `TriggerSleepAction` 是未实现 native —— **静默空操作**，于是 wait 之后的一切*立刻*跑（一个波次刷怪器在一帧里把自己倒空）；
- 更糟，blizzard.j 的 **`PolledWait`** —— GUI 的 "Wait" 与每个 `…Wait` BJ 实际调用的东西 —— *在循环里 poll 一个 timer* 直到它耗尽。wait 是空操作且同步 action 里没有时间流过，timer 永不耗尽：循环转到 2,000,000 次迭代上限，然后**放弃 trigger 余下部分**。在 ExtremeCandyWar 上实时量到：每个 `PolledWait` **886 ms 的阻塞帧，且 wait 后的动作从不运行**（它的 `Warrior_Rage_Cap` trigger 设一个冷却 flag、等 0.9 秒、清掉它 —— 于是 flag 永远卡在 true）。

对着真实 `Scripts\blizzard.j` 验证（poll 循环是暴雪自己的代码，`bj_POLLED_WAIT_INTERVAL` 0.10 / `bj_POLLED_WAIT_SKIP_THRESHOLD` 2.00）。已建：

- **`src/jass/interpreter.ts`** —— 语句/调用层现在写成 **generator**，于是 wait 能在 trigger action 内任何一处挂起，且每个外层调用都可恢复。一个 `JassThread` 是 yield 它想睡的秒数的 generator；`startThread` **立即**跑它（WC3 在事件触发那一刻就跑 action —— wait 才是延后余下部分的东西），并只在它真的挂起时才停进调度器。`pumpThreads()` 从 `advanceTime` 跑 —— 与 timer 同一个 sim-tick 泵 —— 于是 wait 是**游戏时间**（游戏暂停时它们停）且保持确定性。
  - **事件响应能活过 wait。** 它们在 WC3 里是线程局部的：`Wait 5 seconds` 之后 `GetTriggerUnit()` 仍读同一个单位。我们的响应栈是全局的，所以每个线程带**自己的一份切片**（连同调用深度），恢复时还原。
  - **一个线程每次泵至多恢复一次** —— 那让一次 wait 至少耗一帧，于是 `loop / TriggerSleepAction(0) / endloop` 不能把 tick 挂死。
  - **表达式保持同步**（只有语句能挂起）。每个真实 wait 都是语句 —— `TriggerSleepAction` 返回 `nothing` —— 所以这不损保真度且让热路径（表达式求值）零分配。
- **线程透明 native** —— `TriggerExecute` / `ConditionalTriggerExecute` / `ExecuteFunc` 在*调用线程上*跑更多 JASS，而一个 native（普通 JS 函数）做不到，所以解释器在调用点拦截它们。它们 INLINE 跑 —— 直到撞上一次 wait，那一刻**余下的部分变成自己的线程，调用者径直继续**。`main()` 和 `config()` 也跑在线程上。

  最后那条规则与直觉读法相反，用了三份资料才定下。它是**被测过的**：恰讨论这个问题的 Hive 帖（[TriggerSleepAction inside TriggerEvaluate/TriggerExecute][tsa]）报告了实验 —— `TriggerEvaluate` 内的一次 sleep *杀死*线程且永不恢复，`TriggerExecute` 内的一次 sleep *把控制权交还调用线程*，而 `TriggerExecuteWait` 与 `TriggerExecute` 行为相同。blizzard.j 自己的 TRIGGER QUEUE 也不可能以别的方式工作：`QueuedTriggerAttemptExec` 用 `TriggerExecuteBJ` 跑一个排队的 trigger，然后**架一个 timeout timer** 并等 trigger 在退出时调用 `QueuedTriggerDoneBJ` —— 若调用一直阻塞到 trigger 结束，两者都毫无意义。而且地图脚本就是这么假设的：Extreme Candy War 的英雄选择器 `TriggerExecute` 一个清理 trigger，它 `PolledWait` 7 秒然后在下一行把英雄交给你，于是阻塞意味着对着你刚双击的服装瞪七秒。

  [tsa]: https://www.hiveworkshop.com/threads/triggersleepaction-inside-triggerevaluate-triggerexecute.275707/
- **无处停放的 wait**（condition、boolexpr filter、`ForGroup`/`ForForce` 回调 —— WC3 同样不能在其中 wait）抛 `ThreadAbort` 并放弃 *那个回调*，记一次日志。它绝不能只是空操作：那正是让 `PolledWait` 空转的东西。

验证（`pnpm jass:test` §7.15）：一次 wait 在 action 中途挂起、恰好 3.0 秒游戏时间后恢复且 `GetDyingUnit()` 仍可解析；经**真实** blizzard.j 的 `PolledWait(2.0)` 停放而非空转、约 2.0 秒后返回；`TriggerSleepAction(0)` 每次 wait 推进一个 tick（不挂死）；condition 里的 wait 被放弃而非空转；被执行 trigger 里的 `Wait` **不**拖住调用者 —— init 结束、trigger 停放、wait 用完时它的单位刷出。**实时**验证：ExtremeCandyWar 从 t=0 停放它的开场过场 + 收入线程并按期恢复（金在 tick、144 fps、无卡顿 —— 对比旧空操作 wait 的 **886 ms 阻塞**，在运行中的游戏里 A/B 过）；WarChasers 持有 5 个停放线程并设 `udg_TheLeaderBoard`，它在自己的 `TriggerSleepAction(1.0)` *之后*被赋值（截图）。

## 单位组（7.16 —— done, live）

**自定义地图的主力动作**：*"Pick every unit in \<region\> matching \<condition\> and do \<actions\>"* —— 刷波次、AoE 伤害、批量命令、"守军是不是全死了？"。World Editor 把它编译成

```jass
call ForGroupBJ( GetUnitsInRectMatching( gg_rct_Foo, Condition(function Filt) ), function Actions )
```

所以整个 GUI 族（`ForGroupBJ`、`GetUnitsInRect/RangeOf*`、`CountUnitsInGroup`、`GroupPickRandomUnit`、`GroupAddGroup`、`IsUnitGroupDeadBJ` …）都是*我们已经解释的 blizzard.j 代码*骑在少数几个 native 上。在此之前，它们每一个都静默什么都不做。已建：

- **`src/jass/natives/groups.ts`** —— 容器（`CreateGroup`/`GroupAddUnit`/`GroupRemoveUnit`/`GroupClear`/`IsUnitInGroup`）、**枚举**扫描（`GroupEnumUnitsInRect`/`InRange`/`InRangeOfLoc`/`OfPlayer`/`OfType`/`Selected`，各带 `*Counted` 变体）、**迭代**（`ForGroup` + `GetEnumUnit`、`FirstOfGroup`）、以及**批量命令**（`Group{Immediate,Point,Target}Order`(+`ById`/`Loc`) → 7.14 issue-order 所用的同一个 sim 桥）。
  - **枚举经新的 `EngineHooks.enumUnits` 读实时 sim**（mapViewer 交出 `SimWorld.units`；region 泵现在共用同一个快照 helper）。
  - **枚举 native 先 CLEAR 组** —— 它们替换内容而非累积，这正是被回收的 "enum group" 惯用法能工作的原因。对着社区 JASS 参考（thehelper/Hive 关于组枚举的帖）验证，且与 blizzard.j 一致 —— 它只往一个新建或显式清空过的组里枚举。
  - **`matching` filter** 是带 `GetFilterUnit` 逐单位跑的 boolexpr —— 与 enter-region filter 同一套机器。
  - **一个 sim 单位 = 一个 handle。** `CreateUnit` 现在把 handle 绑到 sim id（`Runtime.bindSimUnit`），于是后来被枚举到的单位与 `CreateUnit` 返回的、以及 `GetTriggerUnit` 交出的都是*同一个* handle。没有这个，`IsUnitInGroup(GetTriggerUnit(), g)` 和 `GetEnumUnit() == u` 会静默为 false（两个 handle、一个单位）。
- **组离了就没用的 filter native** —— 一个 "matching" 条件问 `IsUnitType(…, UNIT_TYPE_STRUCTURE)`、`IsUnitEnemy(…, Player(0))`、`IsUnitAliveBJ(…)`。三者都是桩或缺失：
  - **`IsUnitType`**（曾是硬 `false`）→ 桥上对 sim 单位 flag 的查表：HERO / DEAD / STRUCTURE / FLYING / GROUND / MELEE / RANGED / SUMMONED / STUNNED / UNDEAD / MECHANICAL / PEON / SLEEPING。我们无数据的分类仍读 false 而不是猜。
  - **`IsUnitAlly`/`IsUnitEnemy`** → 经桥做队伍比较（neutral hostile、team −1，不是谁的盟友）。
  - **`GetUnitLoc`**（+ `GetStartLocationLoc`/`X`/`Y`）—— location 是 BJ 层的通货："pick every unit within 600 of \<unit\>" 就是 `GetUnitsInRangeOfLocMatching(600, GetUnitLoc(u), filter)`。**这正是让组在真实环境里看起来坏掉的 bug：** 在 ExtremeCandyWar 上实时，地图几秒内调用 `GroupEnumUnitsInRangeOfLoc` 168× 而*每一次都围着一个 null location 枚举、谁也没找到*。`IsUnitAliveBJ` 早已工作（它读 `GetUnitState`，7.7）。

值得知道的 sim 差异：我们的 sim 在一个单位死的那一刻就把它从 `SimWorld.units` 丢掉（它变成尸体），于是一次枚举只看得见**活着**的单位。WC3 也枚举死了但未消散的身体 —— 这就是为什么那么多 GUI 代码 filter 在 `IsUnitAliveBJ(GetFilterUnit())` 上。那个 filter 在这里仍工作；只是它没东西可拒。

验证（`pnpm jass:test` §7.16），全部经**真实** blizzard.j：编译出的 GUI 形状（`ForGroupBJ(GetUnitsInRectMatching(…))`）恰好挑出 rect 内 2 个步兵且 `GetEnumUnit` 逐个解析；`GetUnitsInRectAll` + `CountUnitsInGroup` → 4（远处单位被排除）；`GroupEnumUnitsOfPlayer` 排除另一个玩家的单位；`InRange` 是从单位原点的圆测试；`GroupEnumUnitsSelected` 读桥的选择；一个组是 **set**（加两次只加一次）；`GroupPointOrder("attack")` 带 id 851983 到达全部 4 个成员；一个 `CreateUnit` 出来的单位枚举为同一个 handle（`IsUnitInGroup` + `==` 成立）。**实时**验证：在 Echo Isles 上一个 trigger 跑了 *"Pick every unit in \<region\> matching \<is a worker\>"* —— 它从 rect 里 6 个单位中挑出 **5 个工人**（town hall 在 rect 里但不是工人，被 filter 拒掉），经 `GetEnumUnit` 给每个染色放大、把 `CountUnitsInGroup` 打到 HUD，然后用一次 `GroupPointOrder` 让整个挑出的组走过地图（截图）。在 ExtremeCandyWar 上地图**自己**的脚本现在驱动 169 次 `CreateGroup` / 168 次枚举 / 217 次 `ForGroup`，它们**能找到单位**（以前返回空），144 fps、208 个单位。

## 技能、英雄与余下的 sim 事件（7.17 —— done, live）

trigger 面上最后两个缺口：触碰一个单位技能与英雄进度的**效果** native，以及 sim 仍吞掉的**事件**（施法、建造、训练、英雄升级、HP/魔法阈值）。有了这些，一张地图能做整个循环 —— *给一个技能 → 命令施放 → 在它生效时反应*。已建：

- **`src/jass/natives/abilities.ts`**（新）—— `UnitAddAbility` / `UnitRemoveAbility` / `UnitMakeAbilityPermanent`、`GetUnitAbilityLevel` / `SetUnitAbilityLevel` / `Inc` / `Dec`、`UnitResetCooldown`，以及英雄族：`GetHeroLevel` / `GetUnitLevel` / `SetHeroLevel`、`GetHeroXP` / `SetHeroXP` / `AddHeroXP`、`GetHeroSkillPoints` / `UnitModifySkillPoints`、`SelectHeroSkill`。每个都是桥调用，进 **`SimWorld` 上新的 trigger-effect API**（`addAbility`/`removeAbility`/`setAbilityLevel`/`setHeroLevel`/`addHeroXp`/…），复用 sim 自己的规则 —— `UnitAddAbility` 以 rank 1 添加（WC3 *添加*技能，不把它变成可学），而 `SetHeroLevel` 对每跨过的一级跑真实 `levelUp` 路径，于是 nova、HP/魔法补满、技能点和 HERO_LEVEL 事件都恰如一次击杀那样发生。
- **`src/jass/natives/world.ts`** —— `SetUnitInvulnerable`、`SetUnitPathing`（"ghost"）、`SetUnitAnimation` / `QueueUnitAnimation` / `ResetUnitAnimation`（对着模型自己的序列名匹配 —— `RtsController.setUnitAnimation`；QUEUE 的 clip 在 render entry 上等被保持那个结束，`queueUnitAnimation`，绝不在 sim 里）、`SetUnitUserData`/`GetUnitUserData`（每个单位索引库都骑在上面的 "custom value" —— 纯脚本状态，所以住在 handle 上）、`IsPlayerAlly`/`IsPlayerEnemy`。
- **MathAPI**（`natives/index.ts`）：`SquareRoot`、`Sin`/`Cos`/`Tan`/`Asin`/`Acos`/`Atan`/`Atan2`、`Pow`、`Deg2Rad`/`Rad2Deg`。不是装饰 —— blizzard.j 的 `DistanceBetweenPoints` *就是* `SquareRoot(dx*dx + dy*dy)`，所以在此之前 **BJ 层里的每个距离都量到 0**。
- **技能 order** —— GUI 的 *"Unit - Order \<unit\> to \<ability\>"* 编译成 `IssueTargetOrder(u, "holybolt", target)`。order 字符串住在技能数据里（`<Race>AbilityFunc.txt` 的 `Order=` / `Orderon` / `Orderoff` —— 在真实游戏数据里验证过；它**不在** AbilityData.slk 里），所以 `AbilityDef` 现在带着它，桥把 order **字符串**连 id 一起传：`RtsController.castOrder` 拿它对单位自己的技能做匹配并调用 `SimWorld.issueCast`（autocast 开关则改为翻转 autocast）。技能 order 的引擎数字 id 不存在于任何数据文件；它们是 `src/jass/orderIds.ts`（见上面 7.14），一张该表不知道的字符串被铸一个 0x000E0000 块里的稳定 id。施法本身从不依赖那个数 —— 但写那个数的脚本依赖。
- **事件** —— sim 只在脚本监听时记录每一个（`captureSpells` / `captureConstruct` / `captureTrain` / `captureHeroEvents`，在 `syncEventCaptures` 里派生），`pumpMapScript` 把它们排空进对应的 `Interpreter.pump*`：
  - **技能**（`EVENT_(PLAYER_)UNIT_SPELL_*`，272–276 / 289–293）—— 我们的施法时间线直接映到 WC3 的五个阶段：起手开始是 **CHANNEL + CAST**、cast point 是 **EFFECT**（几乎每个 GUI trigger 用的阶段）、`endCast` 是 **FINISH + ENDCAST**，被打断的施法（晕、Stop、新命令）单独抛 **ENDCAST**。响应：`GetSpellAbilityId`（技能 rawcode）、`GetSpellAbilityUnit`、`GetSpellTargetUnit`、`GetSpellTargetX/Y/Loc`。
  - **建造**（26–28 / 64–65）—— 地基放下（带 build time 的 `RtsController.addSimUnit`）、`cancelBuilding`、以及建造到 0 → `GetConstructingStructure` / `GetCancelledStructure` / `GetConstructedStructure`。（common.j 不声明 *unit* 域的 CONSTRUCT_START —— 只有玩家域那个。）
  - **训练**（32–34 / 69–71）—— 从队列方法开始/取消；**FINISH 由引擎而非 sim 抛出**，因为一个训练出的单位诞生在渲染器里（sim 不拥有模型）：单位真实存在后才调用 `SimWorld.noteTrainFinish`，于是 `GetTrainedUnit` 交给脚本一个真实单位。主体单位（`GetTriggerUnit`）是**训练建筑**。
  - **研究**（35–37 / 72–74）—— 三个阶段都在 sim 里，因为没有东西诞生：`enqueueResearch`（START）、被取消的研究工作（`dropJob`，CANCEL）和工作在 `tickBuildings` 落地（FINISH，在等级设好之后抛，于是 `GetPlayerTechCount` 已经读到它）。主体是**研究建筑** —— `GetTriggerUnit` 和 `GetResearchingUnit` —— 而 `GetResearched` 是升级的 rawcode（issue #242；`tools/tests/jass-research-event-test.cjs`）。
  - **英雄等级 / 技能**（41–42 / 78–79）→ `GetLevelingUnit`、`GetLearningUnit` / `GetLearnedSkill` / `GetLearnedSkillLevel`。
  - **`EVENT_UNIT_STATE_LIMIT`**（59，经 `TriggerRegisterUnitStateEvent`）—— sim 里没有东西抛它的唯一事件（"life changed" 没有 hook），所以解释器 **poll** 它并在**上升沿**触发："life drops below 100" 每次穿越触发一次，而不是它停在下面的每 tick。边沿在**注册时**播种（`unitStateHolds`），于是 trigger 创建时已在限值下的单位保持安静，而稍后受伤的一个 —— 哪怕同一 tick —— 会触发。它的玩家域孪生是 **`EVENT_PLAYER_STATE_LIMIT`** —— 见 7.2i。
- **`CreateUnit` 现在是同步的**（一次真正的保真修复，不是新功能）。我们的生成异步加载模型，于是一个 trigger 的 `CreateUnit` 以前交回一个 **sim 单位还不存在**的单位 —— 下一行应用的每个效果（加技能、设等级、下命令）都被静默丢掉。`RtsController.addSimUnit` 现在立刻造 sim 单位，`attachInstance` 在模型落地时给它身体（渲染循环从 sim 同步位置，于是它就出现在它已到的地方）。一个在模型仍在流式加载时被 `RemoveUnit` 的单位让 `addUnit` 返回 -1，模型被丢掉而不是留个幽灵。

验证（`pnpm jass:test` §7.17），经真实 `common.j`/`blizzard.j`：`UnitAddAbility` → rank 1、`SetUnitAbilityLevel(3)` + `DecUnitAbilityLevel` → 2、`UnitRemoveAbility` → 0；`SetHeroLevelBJ` → level 3、`AddHeroXP(250)` → 650 XP 时 level 4、`UnitModifySkillPoints` → 6 未花；invulnerable / pathing / animation / user-data 全部往返；`DistanceBetweenPoints` → 500（3-4-5）。每个事件族按 owner 分派（敌人的施法不触发 Player 0 的 trigger）、`GetSpellAbilityId` → `'AHhb'`、`GetTrainedUnit` 是新单位、状态阈值在 healthy → crossed → still-below → re-crossed 上触发 0 / 1 / 2 次。在 Echo Isles 上**实时**验证：一个 trigger 造一个 Paladin、`SetHeroLevel` 到 5（四次 HERO_LEVEL 触发、升级 nova、"5" 徽章）、给它 rank 3 的 Holy Light、`IssueTargetOrder(hero, "holybolt", peasant)` —— 英雄走过去、施法、把工人治疗 120 → 220 HP，SPELL_EFFECT（"Paladin cast Holy Light on Peasant"）、UNIT_STATE_LIMIT（"life fell below 200"）、TRAIN_START/FINISH 和 CONSTRUCT_START/FINISH 全部从地图自己的 trigger 打回 HUD（截图）。

> 已知细微差别：因为事件在 sim 抛出后一个 tick 才被排空，handler 里读**实时** sim 的 `Get*` 看到的是当前值 —— 于是一次 `SetHeroLevel(5)` 跳跃的四次 HERO_LEVEL 触发里，`GetHeroLevel(GetLevelingUnit())` 每次都报 5，而不是 2/3/4/5。事件自己的响应是逐级的且正确；只有实时重读被压平。

## Melee 由地图自己的脚本跑起来（7.3 —— done, live）

闭合循环的里程碑：**我们不再自己摆一局 melee 游戏。** 一张 melee 地图的 `war3map.j` 带一个 *"Melee Initialization"* trigger，它八次调用 blizzard.j 的 `Melee*` 库**就是**那局 melee 游戏：

```jass
function Trig_Melee_Initialization_Actions takes nothing returns nothing
    call MeleeStartingVisibility(  )   // the clock opens at 08:00 (bj_MELEE_STARTING_TOD)
    call MeleeStartingHeroLimit(  )    // 3 heroes per player, 1 per hero type
    call MeleeGrantHeroItems(  )       // the first hero trained gets a Town Portal scroll
    call MeleeStartingResources(  )    // 500 gold / 150 lumber (the TFT _V1 constants)
    call MeleeClearExcessUnits(  )     // wipe the creeps camped on a USED start location
    call MeleeStartingUnits(  )        // the town hall + the 5 workers clumped by the nearest mine
    call MeleeStartingAI(  )           // every COMPUTER slot gets its race's .ai script
    call MeleeInitVictoryDefeat(  )    // no structures = defeated; no main hall = crippled
endfunction
```

八个全都是**暴雪自己的 JASS**（MPQ 里的 `Scripts\Blizzard.j`）—— 我们*解释*它们，所以规则与数字是游戏的，不是我们猜的。**包括哪些发生**：一个地图从 init trigger 里省掉的动作不发生，而一张自定义地图 —— 这些一行都不跑
—— 一项也拿不到。八个里有两个在这个意义上花了点时间才成立：

- **`MeleeStartingAI` 以前是我们的。** `beginMatch` 给每张非战役地图的每个 computer 槽安一个 melee AI，
  有脚本没脚本都一样。它现在是 `StartMeleeAI(p, "orc.ai")`，从地图自己的 trigger 调用 —— 见
  [`melee-ai.md`](melee-ai.md) 的 "Who seats a computer"。
- **`MeleeGrantHeroItems` 跑了却什么也没做。** 它架两个 trigger 而不是亲自行动，两者都带
  `filterMeleeTrainedUnitIsHeroBJ` —— `IsUnitType(GetFilterUnit(), UNIT_TYPE_HERO)`。我们拿**训练建筑**问它，
  而建筑从来不是英雄，所以没有 melee 英雄曾拿到开启每局 melee 游戏的 Scroll of Town Portal。一次注册的
  **filter** 问的是事件*关于*的单位（`GetTrainedUnit`、`GetSoldUnit`），哪怕事件*归档在*建筑 owner 下、
  且一次单位域注册监视着建筑。它的另一半 —— 在 Tavern **雇**的英雄 —— 需要
  `EVENT_(PLAYER_)UNIT_SELL`（269/286）存在才行：商店雇佣骑的是兵营训练的同一个队列，所以
  `SimWorld.noteTrainFinish` 按建筑自己的 `Sellunits` 把两者分开（购买不是训练，WC3 为它抛不同的事件、
  带不同响应）。`tools/tests/jass-melee-test.cjs` 对着真实 `Blizzard.j` 钉住全部。`mapViewer.startMelee` 现在只把
  对局 bring-up 起来并跑脚本；硬编码名册（`STARTING_UNITS` / `MELEE_WORKER_CLUSTERS`）只作为
  `startMeleeFallback` 存活，给一张完全没有脚本的 melee-flagged 地图。

**顺序是关键。** 在 WC3 里，`main()` 在 init trigger 触发之前就跑 `CreateAllUnits()` —— 每个预置 creep、
商店和金矿。我们的带着模型**异步**到达。于是：

1. `enableSeeding()` → `waitForMapUnits()`：阻塞直到 `unitsReady` **且** viewer 的 `promiseMap` 为空
   （每个模型已解析）**且**又跑了两帧（`trySeed` 收养掉队者）。只等"单位列表停止增长"**不够** ——
   一张大地图的模型成批到达，第一次间歇就让 melee init 提前触发：在 `(10)RagingStream` 上，起始位置的
   creep 还不存在、躲过了 `MeleeClearExcessUnits`，随后吃掉起始工人（12 个单位剩 5 个）。
2. `runMapScript({ melee: true, … })` → `config()` → **大厅交接** → `main()`。

**大厅交接**（`Runtime.applyLobby`，在 `config()` 与 `main()` 之间）：`config()` 声明 *地图* 允许什么；
*大厅* 决定谁实际 PLAYING、什么种族、哪一队 —— 而 melee 库恰好门控在这上面（`GetPlayerSlotState`、
`GetPlayerRace`，地图脚本不可能知道两者）。一个 EMPTY 槽没有单位、没有钱袋，并保留起始位置上的 creep 营地。

**record-only 门搬进了 runtime。** `Runtime.recordOnlySpawnFns = {"CreateAllUnits"}` + `spawnDepth`
（在 `Interpreter.callUserG` 里递增）：一个在*那个调用内部*的 `CreateUnit` 记录它的行、永不抵达引擎
（那些单位已在地图上、被 `.doo` 收养），而其它一切 —— melee 名册、init trigger 的刷怪 —— 真实生成。
旧门是"`main()` 正在跑"，那会把整个 melee 名册吞掉，因为 Melee Init trigger 跑在 `main()` 里。

桥必须学会的三件事，每一件都曾静默弄坏 melee 库：

- **金矿是一个单位。** `MeleeFindNearestMine` *枚举单位*并留下最近的 `'ngol'` —— 工人就是这样聚在离矿
  320 单位处、（暗夜精灵）Tree of Life 就是这样种**在矿边**而非起始位置。我们的 sim 把矿放在自己的表里
  （`SimWorld.mines`，独立 id 空间），于是 `enumUnits` 把它们以偏移 id（`MINE_ID_BASE`）呈现为
  单位快照，而 `IsUnitType` 为它们答 **STRUCTURE**。最后那点弄错，`MeleeClearExcessUnit` ——
  它移除起始位置附近非 structure 的 Neutral Passive 单位 —— 会**删掉每个玩家的金矿**
  （多数 2 人地图上矿是起始 1500 内唯一的中立）。不死起始更进一步：`BlightGoldMineForPlayerBJ`
  **RemoveUnit 掉矿**并要一个闹鬼的；我们不建模闹鬼矿，于是对矿的 `RemoveUnit` 是空操作，
  `CreateBlightedGoldmine` 交回仍站在那里的矿 —— 否则 acolytes 会围着一个 (0,0) 的 null location 生成。
- **中立单位有真实玩家槽。** WC3 的 Neutral Hostile 是 **player 12**、Neutral Passive 是 **player 15**
  （common.j）；我们的 sim 把两者都归在 owner −1 下、用 `neutralPassive` 区分。`MeleeClearExcessUnit`
  只在单位 owner 是这两者之一时移除它，所以翻译现在发生在 sim 单位变成 JASS 单位的唯一一处
  （`SimWorld.jassOwnerOf`，由 `eventInfo` + `enumUnits` 使用）。自定义地图免费得到它："为 Player 12 刷"
  和 creep 死亡 trigger 现在能匹配。
- **一个死了的单位仍有一个类型。** 我们的 sim 在单位死的瞬间把它从 `SimWorld.units` 丢掉（它变成尸体），
  于是 `IsUnitType(GetDyingUnit(), UNIT_TYPE_STRUCTURE)` —— `MeleeTriggerActionUnitDeath` 的**第一行**，
  即整个失败检查的门 —— 答 *"不，它死了"*，失去最后一座建筑的玩家就永远玩下去。`IsUnitType` 现在带上
  单位 rawcode，桥从**单位数据**给尸体分类（`deadUnitTypeIs`）。

胜利/失败输入也是真的：`GetPlayerStructureCount` / `GetPlayerTypedUnitCount` 数 sim（后者匹配
**UnitUI.slk 的 `name`** 列 —— "townhall"、"greathall"、"treeoflife"、"necropolis" ——
带 `includeUpgrades` 把 Keep/Castle 折回 "townhall"：`MAIN_HALL_CHAINS`）。把它们桩成 0，blizzard.j
那个 2 秒的"已经有人赢或输了吗" timer 会在两秒时击败*每个*玩家。

验证（`pnpm jass:test` §7.3），用**真实** `(2)EchoIsles.w3x` 的 `war3map.j` 跑在**真实** blizzard.j 上：
`CreateAllUnits` 记录 107 行预置、生成 **0 个**（只有 12 个 melee 单位抵达桥 —— 无 doubled creep）；
Human/Orc 各得 1 大厅 + 5 工人，大厅在起始位置、工人聚在离矿 320u（老名册硬编码的同一几何）；
两个 PLAYING 槽 500/150 而空槽**什么都没有**；USED 起始位置 1500 内的 creep + critter 被移除，而远处
营地、商店和两座金矿留下；时钟设到 08:00；镜头框住本地玩家的工人；2 秒检查谁也不击败；夷平 town hall
击败其 owner 并给对手胜利；不死在闹鬼中保住它的矿；暗夜精灵把树种在离矿 3.5 格内。**实时**验证于
Echo Isles（四个种族）和 `(10)RagingStream`，后者起始位置营地清除而其它八个起始保留自己的（截图）。

这条路径发布时带的缺口现在全闭合：computer 玩家跑暴雪自己的种族 AI
（[`melee-ai.md`](melee-ai.md)）、英雄上限生效、不死基地长出 blight（[`undead.md`](undead.md)）、
失败/胜利**对话框**渲染、第一个英雄的 **Town Portal scroll** 发放（`MeleeGrantItemsToHero` 的
`UnitAddItemById` 抵达真实物品系统，7.18）。

## 物品（7.18 —— done, live）

最后一个大的 *effect* 缺口：一个 trigger 现在能**创建、给予、丢弃、使用和销毁一个物品**，并在被捡起 /
丢下 / 使用时反应。大体是一个**桥**里程碑 —— 引擎早已有真实物品系统（地上物品、英雄背包、充能 +
冷却组、捡起即消耗的 powerup、按每个授予技能的 `code` 分派的物品行为、creep 掉落表）—— 所以这是把
那个系统接到脚本，而不是造一个新的。

**sim 唯一缺的是 identity。** 在 WC3 里一个物品是**一个在地上与背包之间移动的实体**，而一个 JASS
`item` handle 跟着它跨过这次移动：`CreateItem` → `UnitAddItem` → 一个 PICKUP trigger 的
`GetManipulatedItem()` 必须都是*同一个*物品。我们的 `HeldItem` 根本没有 id（一次捡起造一份新的背包
记录并把地上物品丢掉），于是每个 handle 在英雄弯腰那一刻都会变陈旧。`HeldItem` 现在带上地上物品的
实体 id（`SimItem.id == HeldItem.id`，一个 id 空间），在捡起 / 给予 / 丢下 / 英雄死亡中保持 ——
而 `Runtime.itemForSim` 按实体驻留一个 handle，正如 `unitForSim` 为单位所做的。

- **`src/sim/world.ts`** —— 物品 identity（上）+ **trigger-effect 物品 API**（`createItem`、
  `itemSnapshot` —— 为地上*和*背包回答"这个物品在哪"的一次查找 —— `removeItemById`、
  `setItemCharges`、`setItemPosition`、`unitAddItem`、`unitRemoveItem[FromSlot]`、
  `unitDropItemPoint/Slot/Target`、`unitUseItem`、`inventorySizeOf`、`itemInSlot`、`groundItems`）和
  **物品事件**（`captureItems` + `noteItem` + `drainItemEvents`，与 7.4c 同样的"只在脚本监听时捕获"
  形状）。两条值得点名的语义：trigger 的丢下是**瞬时**的（玩家的丢弃 order 先让英雄走到那个点 ——
  `UnitDropItemPoint` 不会），而 `UnitDropItemSlot` **在同一个背包内移动物品**（GUI 的 "give item to
  slot"）—— 与名字相反，什么都没被丢下。
- **`src/jass/natives/items.ts`**（新）—— 这些 native，整个 `…BJ` 族免费骑在它们上
  （`UnitAddItemByIdSwapped`、`UnitDropItemPointLoc`、`GetItemLoc`、
  `GetInventoryIndexOfItemTypeBJ`、`UnitHasItemOfTypeBJ`、`CheckItemStatus`、`RandomItemInRectBJ`、
  `ChooseRandomItemExBJ`，以及 `RandomDistReset`/`AddItem`/`Choose` 分布 —— 全是已解释的 blizzard.j
  代码）。`ChooseRandomItemEx` 从 **creep 掉落表所用的同一个池**抽（`droppable` + `pickRandom`，
  在 `ItemRegistry` 里按等级索引），由 `itemtype`↔`class` 映射过滤（ITEM_TYPE_* 顺序 **就是**
  ItemData.slk 的 `class` 词汇；ANY = 不过滤，level < 0 = 任何等级）。WC3 留在物品上而我们的 sim 不建模
  的按实例 flag（visible / invulnerable / droppable / pawnable / user data）住在 handle 上 —— 设与读回
  都忠实，但只有脚本观察它们。
- **事件**（`Interpreter.pumpItemEvents`）—— `EVENT_(PLAYER_)UNIT_PICKUP_ITEM`（49/86）、
  `_DROP_ITEM`（48/85）、`_USE_ITEM`（50/87）、`_SELL_ITEM`（271/288），按 owner 匹配，带
  `GetManipulatedItem` / `GetManipulatingUnit`（+ `GetSoldItem`/`GetBuyingUnit`）。它们在 sim 里物品
  **实际移动**的地方抛出，于是一个 trigger 的 `UnitAddItem` 与一个英雄走过物品抛同一个事件，与 WC3 一样。
  一次转交抛**两个**（给予方 DROPs、接收方 PICKs UP），而 USE 在充能被花掉*之后*抛 —— 这正是
  经典的"把充能还回去让物品无限"惯用法（`SetItemCharges(GetManipulatedItem(), n+1)`）所依赖的。
  事件里的物品是一个**快照**：一本 tome 在捡起瞬间被消耗、一瓶药水最后一充能销毁它，于是事件排空时
  物品可能已经不在 —— 然而 `GetItemTypeId(GetManipulatedItem())`，每个"他们捡了什么"trigger 开头那行，
  仍必须工作。与 `GetDyingUnit` 的尸体同一个问题、同一个答案。
  一个被**脚本**移除的物品（`RemoveItem`）是另一种情况：从那次调用起它的 handle 就没有类型了，
  于是同一次捡起上的第二个 trigger 看到 0。Founders of the North 的物品套装就写在它上面。
- **预置物品现在是 REAL 物品。** 一张地图的物品住在它的**脚本**里（`main()` → `CreateAllItems()` →
  `CreateItem`），而 `war3mapUnits.doo` 也带着它们 —— viewer 把那些渲染成静态布景（它的单位表是
  UnitData + UnitUI + **ItemData**），这就是为什么一个预置物品永远捡不起来。现在脚本赢：它的
  `CreateItem` 生成唯一活着、可捡的物品，`rts.trySeed` 隐藏重复的 `.doo` widget（物品行有 `itemid`
  而单位行有 `unitid`）。在整个捆绑语料上验证：**每张**有 `.doo` 物品 entry 的地图也都发
  `CreateAllItems()`，于是听脚本的从不丢一个物品。（这是单位的镜像，那里 `.doo` widget 赢而
  `CreateAllUnits` 只记录 —— 7.3。）
- **melee 遗留闭合**：`MeleeGrantItemsToHero`（blizzard.j 自己的）调用
  `UnitAddItemById(hero, 'stwp')`，它以前是空操作 —— 于是第一个训练出的英雄从未拿到 **Town Portal
  scroll**。现在拿到了。（它的*行为*仍是惰性的：sim 按技能 `code` 分派物品主动，而 `AItp` 不是它
  处理的 —— 卷轴躺在包里不用。另一个缺口。）

验证（`pnpm jass:test` §7.18），经**真实** blizzard.j BJ：`UnitAddItemByIdSwapped` 把一瓶 `'phea'`
放进英雄背包（`UnitHasItem`，6 槽）；`GetInventoryIndexOfItemTypeBJ` → 槽 1 且 `UnitItemInSlot`
返回**`CreateItem` 所做的同一个 handle**；充能往返；`UnitDropItemSlotBJ` *把*爪子移*到*槽 3，
而 `UnitAddItemToSlotById` 进一个**已占**槽失败且不留下散落物品（测试抓到的正是这个 bug：
请求的槽必须精确，不能回退到第一个空的）；`UnitDropItemPointBJ` 把物品放在被要求的地上且
`EnumItemsInRect` 在那里找到它；`ChooseRandomItemEx` + `RandomDist*` 分布从池里挑。四个事件按
**owner** 分派（另一个玩家的 pickup trigger 保持安静），`GetManipulatedItem() == ` trigger 创建的
那个物品，被消耗的 powerup 在 handler 里仍报出它的类型。

在 Echo Isles 上**实时**验证：一个 trigger 造一个 Paladin 和四个物品；`MeleeGrantItemsToHero` 递给他
Town Portal 卷轴（PICKUP 触发）；他**走上**药水 → *"PICKUP: Paladin picked up Potion of Healing
(charges 1, level 1)"*，HUD 背包显示两者；一个 trigger `UnitUseItem` **它创建的同一个 handle** →
*"USE: … life is now 550"*（+250，药水被消耗）；一本 Tome of Experience 在捡起时被消耗（XP 100/200），
Claws of Attack 在伤害行显示绿色 **+15**；`UnitDropItemPointBJ` → *"DROP: Paladin dropped Claws of
Attack +15"*（+15 消失），`ChooseRandomItemEx(level 5, PERMANENT)` 掷出一把 Ancient Janggo 到地上
（截图）。在 **Skibi's Castle TD** 上两个预置的**自定义**（`.w3t`）物品作为活的、有模型的 sim 物品存在；
在 **ExtremeCandyWar** 上地图自己的 init trigger 跑
`EnumItemsInRectBJ(gg_rct_Cached_Units_and_Items, RemoveItem)` —— 经典的"把物品停在角落预加载、然后
删掉"惯用法 —— 它的 8 个预置物品由地图自己创建然后移除，把缓存角落留干净（以前那些 `.doo` widget
作为不可删的布景永远坐在那里）。

> **物品仍不能做的：** 被**买** —— 我们没有商店购买，所以还没有东西抛 `SELL_ITEM`（注册、响应和
> 分派已接好，等一条购买路径）。一个地上物品在 sim 里也既不可销毁不可隐藏，所以 `SetItemVisible` /
> `SetItemInvulnerable` / `SetItemPlayer` 记在 handle 上而不是被作用，`SetItemDropID` 也一样 ——
> 一个 creep 掉落来自的单位类型（Blizzard.j 的 `UnitDropItem` 是它唯一的调用者），common.j 或
> Blizzard.j 里没有东西读回它。`SetItemDropOnDeath` 抵达 sim。

## trigger 的屏幕输出（7.19 —— done, live）

一个 trigger 对玩家 *说* 的一切以前哪儿都去不了。三个面，现在全都真实。

### 飘字 —— 世界空间文字那一遍

`CreateTextTag` 及其 setter 从 7.6 起就填着 `runtime.textTags`；**什么都没画它们**。现在
`src/render/textTags.ts` 画了 —— 被杀 creep 上方的 "+15 gold"、伤害数字、"Creep Camp Cleared" 横幅。
以 DOM 画在 canvas 上（任何缩放都清晰、免费得到 WC3 `|cAARRGGBB|` 颜色码，而一个 text tag 本来
也没有深度），每帧经镜头投影。

**一个 tag 是世界 ANCHOR 加一段 SCREEN-SPACE 漂移，把两者混为一谈就是全部诀窍。** `x/y/z`
是世界坐标 —— tag 粘在那个点（或一个单位，`SetTextTagPosUnit`）并随镜头平移。但 `size` 和 *velocity*
是屏幕相对的，在 FDF UI 所用的同一个 0.8×0.6 空间里。Blizzard.j 把话说明了：

```jass
function TextTagSize2Height    takes real size  returns real  { return size  * 0.023 / 10  }
function TextTagSpeed2Velocity takes real speed returns real  { return speed * 0.071 / 128 }
    // "Scale the speed linearly such that speed 128 equates to 0.071.
    //  Screen-relative speeds are hard to grasp."
```

所以一个升起的伤害数字以恒定速率爬**屏幕**；它不是朝北穿过世界、缩到远处。还从资料钉下的：

- **一个新建 tag 是 PERMANENT。** 单是 `CreateTextTag` 就永远挂在屏幕上 —— 那是著名的飘字泄漏，
  也是为什么野外每段伤害数字片段都以 `SetTextTagPermanent(tt, false)` 开头再设寿命。我们默认成
  *false*，那会让每个 tag 第一 tick 就消失。
- **老化/漂移/过期按 GAME 时间跑**（`Runtime.advanceTextTags`，从 `Interpreter.advanceTime` 泵），
  于是 tag 随暂停的游戏冻结 —— 而 *投影* 跑在渲染时钟上，于是暂停的 tag 在镜头移动时仍钉在它的单位上。
- **Fadepoint**（以前是空操作）：`fadepoint` 前满强度，然后线性到 `lifespan` 处的无。
- **左下锚定**，与引擎一样 —— 每段"把我的伤害数字居中"片段都减去自身宽度的一半，precisely 因为
  WC3 不居中。被雾盖的 tag 随地面一起隐藏。

#### 引擎自己的战斗文字 —— crit 数字与 deny 标记

两块世界文字**不是**脚本干的，两者都必须由引擎抛出，否则它们永远不会出现在一局 melee 里
（melee 跑脚本但只在宿主上泵它，而且这两者本来都不注册 trigger）：

- **一次 Critical Strike 的挥击**打印*造成*的伤害 —— 护甲后、血条实际损失的量 —— 红色带感叹号
  `127!`，在被击单位上方、随它移动。它由 `AOcr` **和** `ANdb` 抛出，因为 Drunken Brawler 就是
  Critical Strike：`AbilityMetaData.slk` 给两行同一个字段组（`Ocr1..Ocr6`、
  `useSpecific=AOcr,ACct,ANdb`），于是 dataA 是几率百分比、dataB 倍率、dataD "Chance to Evade"
  在两者上都成立。克隆按 `code` 列免费折进来 —— `ACct`/`AIcs`（creep + 物品 crit）带 `code=AOcr`、
  Chen 的 `Acdb` 带 `code=ANdb`。
- **一次 deny** —— 你或盟友的一个单位被你方杀死 —— 以死者 owner 的颜色留下一个裸 `!`。
  颜色在 CLIENT 上从一个玩家**槽**解析，而不是烘进 sim：`SetPlayerColor` 能在对局中挪一个槽的颜色，
  而 Ally Color Mode 像盖在单位上那样盖过它（`RtsController.unitColor`：模式 3 里你蓝、盟友青、敌人红）。

机制上它们是普通 text tag 并共用 `TextTagOverlay`，但由 `CombatTextTags`（同一文件）而非
`runtime.textTags` 拥有，由渲染器在 sim tick 上而非解释器老化 —— 于是不跑脚本也工作。它们作为另一条
`FxSnapshot` lane 过线（`fx.texts`），像别的表现事件一样按"眼睛在点上"做 AoI 过滤，于是客户端能看见
敌方 Blademaster 打在自己单位上的 crit。与上面规则有一处偏离，而且是引擎自己的：这段文字**居中**于
它的锚点（`TextTagObj.centered`），因为客户端把它居中在单位头顶，而不是像 native 那样向右长。

### 胜利 / 失败对话框

7.3 已经正确翻转了 melee 的结束状态（`bj_meleeDefeated` / `bj_meleeVictoried`），但 dialog native
是空操作，于是**屏幕上什么都没说**。修法比看起来小，因为 **WC3 没有专门的 "Victory!" 面板 ——
它是一个普通 JASS `dialog`**：

```jass
function MeleeVictoryDialogBJ takes player whichPlayer, boolean leftGame returns nothing
    local dialog d = DialogCreate()
    call DisplayTimedTextFromPlayer(whichPlayer, 0, 0, 60, GetLocalizedString("PLAYER_VICTORIOUS"))
    call DialogSetMessage( d, GetLocalizedString( "GAMEOVER_VICTORY_MSG" ) )          // "Victory!"
    call DialogAddButton( d, GetLocalizedString( "GAMEOVER_CONTINUE_GAME" ), … )
    call TriggerRegisterDialogButtonEvent( t, DialogAddQuitButton( d, true, GetLocalizedString( "GAMEOVER_QUIT_GAME" ), … ) )
    call DialogDisplay( whichPlayer, d, true )
    call StartSoundForPlayerBJ( whichPlayer, bj_victoryDialogSound )
endfunction
```

所以忠实实现 `dialog` 就渲染出真实的结束屏幕。那需要：

- **`GetLocalizedString` 是真实查表**，不是恒等。整个屏幕写在*游戏*的字符串 key 里 ——
  `GAMEOVER_VICTORY_MSG` → *"Victory!"*、`GAMEOVER_QUIT_GAME` → *"|CFFFFFFFFQ|Ruit Game"* ——
  它们住在 `UI\FrameDef\GlobalStrings.fdf`，我们的 FDF 库早已加载的文件。`GetLocalizedHotkey` 从
  同一段 markup 读出加速键（GlobalStrings 通过把字母染白来标记它 → `Q`）。
- **`src/ui/gameDialog.ts`** 从游戏自己的 `UI\FrameDef\UI\ScriptDialog.fdf` 搭它。注意按钮是一个
  *独立的* 顶层模板（`ScriptDialogButton`）而不是子代 —— 引擎为每个 `DialogAddButton` 盖一个并在里面
  堆叠，于是我们按按钮克隆它（重命名整棵子树：布局求解器在整个屏幕上按名字索引 frame，所以两个按钮
  共享一个子代名字会撞）。
- **两个行为属于 ENGINE 而非脚本**，且 blizzard.j 悄悄依赖它：任何按钮点击关闭 dialog，
  一个 `DialogAddQuitButton` 按钮结束游戏。那正是为什么 `MeleeVictoryDialogBJ` 在它的 quit 按钮上
  注册 trigger 却*从不给它加 action*。两者都住在 UI 层（它拥有点击），随后调用
  `Interpreter.fireDialogClick` 去跑脚本*确实*注册了的 trigger。
- **sting 是真实音频**：`bj_victoryDialogSound = CreateSoundFromLabel("QuestCompleted", …)` ——
  一个 `UISounds.slk` label，于是 `StartSound` 经我们的 `SoundBoard.playUi` 播它。
  `StartSoundForPlayerBJ` 门控在 `GetLocalPlayer` 上，于是另一个玩家的失败在本地是静音的，理应如此。

### Leaderboard

每张 TD 和 AoS 都显示的记分板。像组族（7.16）一样，*整个* GUI 面是我们已解释的 blizzard.j 代码
—— `CreateLeaderboardBJ`、`LeaderboardAddItemBJ`、`LeaderboardSortItemsBJ`、
`LeaderboardSetPlayerItemValueBJ`、`LeaderboardResizeBJ` —— 骑在约 25 个全都什么也没做的 native 上。
两条直接从 Blizzard.j 读出而非猜的规则：

- 一行以**玩家**为键（`LeaderboardAddItemBJ` 先移除该玩家已有的行，
  `LeaderboardSetPlayerItemValueBJ` 用 `LeaderboardGetPlayerIndex` 查那行）；
- `LeaderboardResizeBJ` 按 item 数给板定尺 —— **没有 label 时减一**。（猜"标题 +1"会让每张有标题
  的板少一行；测试钉住它。）

`src/ui/leaderboard.ts` 挂载游戏自己的 `UI\FrameDef\UI\LeaderBoard.fdf` frame，把行注入它
（刻意留空的）`LeaderboardListContainer` —— 行不在文件里，因为引擎生成它们。行颜色取自游戏自己
扁平的 `ReplaceableTextures\TeamColor\TeamColorNN.blp` 色块，于是是真实 WC3 调色板而非硬编码的一个。

### `DecorateFileNames` → `UI\war3skins.txt`（这一块挖出的缺口）

leaderboard 挂起来**完全没有 chrome**，而原因被证明是通用的：一个标记了 `DecorateFileNames`
的 frame 按 **skin KEY** 命名它的贴图（`BackdropBackground "EscMenuEditBoxBackground"`）而不是按路径，
引擎经 `UI\war3skins.txt` 解析那个 key。我们从不读那个文件，于是*每个*游戏内 FDF 面板都会渲染成
一个透明矩形。`FdfLibrary.decorate` 现在解析它：`[Default]` 带完整表（Human 的美术），每个种族段
覆盖少数几个 —— 这正是 WC3 给一个 Orc 玩家兽人边框面板的方式，于是 overlay 取**本地玩家的种族**
作它的 skin。

验证（`pnpm jass:test` §7.19），三者全经**真实** blizzard.j BJ：`CreateTextTagLocBJ` 锚在
(512, 256, z 90)、size 10 → height 0.023、`SetTextTagVelocityBJ(64, 90°)` → 屏幕速度 (0, 0.0355)；
新 tag 永久而配置过的以 0.0355/s 漂移、在其 lifespan 过期且不碰永久那个；`MeleeVictoryDialogBJ`
→ *"Victory!"* + "Continue Game"/"Quit Game"（quit flag + `doScoreScreen`）、热键 `Q`、
`QuestCompleted` sting、以及经 `DisplayTimedTextFromPlayer` 的 `%s` 得到的 *"Elev was victorious."*；
一次点击只触发注册在**那个**按钮上的 trigger；`MeleeDoDefeat` → `bj_meleeDefeated[1]` +
*"You failed to achieve victory."* 且只有 quit 按钮（无 observers-on-death flag），另一个玩家的失败
本地不播声；`CreateLeaderboardBJ` → 一块指派给整个 force 的显示板、`LeaderboardResizeBJ` 的
items/items−1 规则、以及一次 `SetPlayerItemValue` 后按值降序。

在 Echo Isles 上**实时**验证：一个 trigger 把升起的 `|cffffcc00+15 gold|r` 放在每个单位上（跟着它们、
沿屏幕向上漂、永久横幅留在原地）—— 而夷平 Player 1 最后一座建筑跑 blizzard.j 自己的
`MeleeCheckForLosersAndVictors`，击败他们、宣布 Player 0 胜利并**渲染真实的 Victory 对话框**；
"Continue Game" 关掉它且游戏继续，"Quit Game" 调用 `EndGame` 并拆掉对局。一块 4 玩家
`CreateLeaderboardBJ` 板在游戏自己 chrome 里坐在右上、按值排序、每行是其玩家的真实颜色（截图）。

> **结算屏**跟随一局结束后的 quit（`EndGame(true)`、`DialogAddQuitButton(d, true, …)`）——
> 见 [`score-screen.md`](score-screen.md)。*（Timer 对话框渲染 —— 7.21；**multiboard** 渲染 —— 7.22。）*

## trigger 的音频输出 —— 音效 + 音乐（7.20 —— done, live）

一个 trigger *播放*的一切以前哪儿都去不了。自定义地图除单位/战斗音外一片寂静，而 **melee 完全没有
音乐**。这是一个**桥**里程碑：`src/audio/sounds.ts` 早已有难的部分（MPQ Huffman+ADPCM 解码、
带 WC3 MinDistance/MaxDistance/DistanceCutoff 衰减的定位 `PannerNode`、在 `UI\SoundInfo` SLK 上的
label 查表）。缺的是它前面的 JASS `sound` handle。

### 一个 `sound` 是配置好的播放对象，不是一个片段

这是要弄对的形状，而且不寻常。一张地图**一次**建好每个音效，在 `InitSounds()` 里，然后整局
Starts / Stops / 重定位 *同一个 handle*：

```jass
set gg_snd_N03Tyrande01 = CreateSound("Sound\Dialogue\…\N03Tyrande01.mp3", false, false, false, 10, 10, "")
call SetSoundParamsFromLabel( gg_snd_N03Tyrande01, "N03Tyrande01" )   // ← DialogSounds.slk
call SetSoundDuration( gg_snd_N03Tyrande01, 14158 )
…later…  call PlaySoundAtPointBJ( gg_snd_N03Tyrande01, 100, loc, 0 )
```

所以 native 大多只是改一个 `SoundObj` 记录（`runtime.ts`）；只有 `StartSound`/`StopSound` 抵达引擎。

**我们不需要 `war3map.w3s` 解析器** —— 而且那是一条发现，不是假设。普查全部 165 张捆绑地图：
**27 张发 `war3map.w3s`，而同样这 27 张（精确）在它们的 `war3map.j` 里发 `CreateSound`。**
`.w3s` 是 World Editor 的 *source*；编辑器把音效定义**作为脚本**重新发出来。与 `.wtg`/`.wct`
同一课（7.0）。

三条从资料读出而非猜的语义：

- **`SetSoundParamsFromLabel` 设的是 PARAMS，绝不是 FILE。** 一个 label 的行通常列出几个变体
  （`HeroDeathKnightPissed` → 六个 WAV），但地图已在 `CreateSound` 里挑好恰好一个
  （`…\DeathKnightPissed6.wav`）且必须留住它。只有 `CreateSoundFromLabel` —— 完全没拿到文件 ——
  才从行里取文件。搞反了，每张地图手挑的对白行就变成其兄弟里的随机一条。
- **一个 label 住在跨越每张 SoundInfo 表的 ONE namespace 里**，调用点没有任何东西说是哪张：
  `"N03Tyrande01"` 是 `DialogSounds.slk`、`"HeroDeathKnightPissed"` 是 `UnitAckSounds.slk`、
  `"QuestCompleted"`（blizzard.j 的胜利 sting）是 `UISounds.slk`。`SoundBoard.labelParams` 搜全部。
  （`EnvironmentSounds.slk` *不在*清单里 —— 名字虽如此，它是 EAX 混响配置，按 `EnvironmentType` 为键。）
- **`SetSoundDuration` 是 metadata，不是截断。** 编辑器把文件的真实长度烘进脚本（`14158` ms），
  `GetSoundDuration` 读回它 —— 一段过场就是这样在开下一句之前等完一句的。

外加测试钉住的真实数据坑：World Editor 为一个留在默认值的音效发
**`SetSoundVolume(snd, -1)` 和 `SetSoundPitch(snd, 4294967296.0)`**（随包
`(10)DustwallowKeys` 的 `war3map.j` 里逐字可见）。那些是哨兵而不是值 —— 应用它们会把音效静音
并把它移调 40 亿个半音。越界写保留当前设置。

### 音乐 —— `SetMapMusic("Music", true, 0)` 命名的是 PLAYLIST，不是文件

165 张地图每一张都调用 `SetMapMusic`，而只有一张调用过 `PlayMusic`，可每局 melee 都有音乐 ——
所以 **`SetMapMusic` 启动列表**，不只是记录它。而它的 `musicName` 是一个 **skin key**，经
**`UI\war3skins.txt`** 解析 —— 就是 `DecorateFileNames` 读的同一个文件（7.19），所以解析现在住在
一处（`src/data/war3skins.ts`，由 `FdfLibrary` 和 `SoundBoard` 共用）：

```
[Human] Music_V1=Sound\Music\mp3Music\HumanX1.mp3;…\Human3.mp3;…\Human2.mp3;…\Human1.mp3
[Orc]   Music_V1=Sound\Music\mp3Music\OrcX1.mp3;…\Orc3.mp3;…\Orc2.mp3;…\Orc1.mp3
```

按**本地玩家种族**和游戏版本为键（`_V0` = RoC、`_V1` = TFT —— 我们是 TFT，所以 V1）。那恰好是
WC3 给 Orc 玩家兽人音乐、给 Human 玩家人类音乐的方式，且从一张我们已解析的表里掉出来。

### volume group，以及它们证明了什么

`VolumeGroupSetVolume` 缩放八个 `SOUND_VOLUMEGROUP_*` 总线，我们的池现在路由过它们（死亡 →
UNITSOUNDS、武器铿锵 → COMBAT、施法 → SPELLS、UI、环境音 → AMBIENTSOUNDS、音乐 → MUSIC）。
映射不是猜的 —— blizzard.j 自己的 `SetCineModeVolumeGroupsImmediateBJ` 在过场期间把
**UNITSOUNDS 和 UI duck 到 0.00**，同时把 MUSIC 保持 0.55、AMBIENTSOUNDS 保持 1.00。
它这样做只可能是为了让过场自己的*对白*保持可听 —— 这告诉我们脚本创建的 `sound` 属于**这些组
里哪一个都不是**。我们的也不属于。

### 自动播放门（只有实时跑才能找到的 bug）

`SetMapMusic` 从 `main()` 内部被 cue —— 远在玩家碰过任何东西之前 —— 于是一次冷加载时浏览器的
autoplay 策略仍把 `AudioContext` **suspended**，轨无法启动。cue 已经发生过、且没有东西重试它：
**音乐就这么丢了**。`SoundBoard.unlock()` 现在在 context 恢复后重新 cue 一个待处理的播放列表，
于是音乐活过这道门、在第一次手势时启动。只有驱动真实应用才抓到（`ctx: "suspended"`、
`musicPlaying: false`，而一个完美解析好的播放列表就坐在那里）。

验证（`pnpm jass:test` §7.20），经**真实** blizzard.j BJ 的 16 项检查、从**真实**抽取的 SoundInfo
SLK 解析 label：`SetSoundParamsFromLabel` 保留脚本自己的文件，但从真实 `UnitAckSounds` 行取
volume 127 / WANT3D / MinDistance 3000 / MaxDistance 10000，而 `CreateSoundFromLabel` 从
`DialogSounds` 拉它的 file + volume 120（跨表命名空间）；`GetSoundDurationBJ` → 3.385 秒；
`PlaySoundAtPointBJ`（100 %）→ 位置 (512, 256) + volume 127 且设好 `bj_lastPlayedSound`；
`PlaySoundOnUnitBJ`（50 %）→ 附着、在单位**实时**位置播放、volume 63（`PercentToInt(50, 127)`）；
`GetSoundIsPlaying` 在 Start/Stop 上 true→false；编辑器的哨兵被拒；一个 3D 音效的
distances/cutoff/cone（45°、outside volume 20 % → 25）抵达引擎；blizzard.j 的 `PlaySound()`
→ Create + Start + KillSoundWhenDone 且 handle 被回收；音乐 BJ 按顺序到达；
`SetCineModeVolumeGroupsImmediateBJ` 把八个组 duck 到暴雪的值。

在 Echo Isles 上**实时**验证（经实际 `EngineHooks` 驱动）：地图自己的 `SetMapMusic("Music", true, 0)`
解析到 **Human `Music_V1`** 播放列表，`Human1.mp3` 解码（一段真实 273 秒 `AudioBuffer`）并播放；
`labelParams` 从**四张不同** SoundInfo 表解析 `QuestCompleted` / `HeroDeathKnightPissed` /
`N03Tyrande01` / `RoosterSound`；一个 trigger 的 `PlaySoundAtPointBJ` 在它命名的精确世界点造一个真实
`PannerNode`，带 SLK 行的 `refDistance 600` / `maxDistance 10000` —— 并在听者离 8376 单位、超出其
3000 `DistanceCutoff` 时被**丢掉**；一个 `AttachSoundToUnit` 的循环音骑在行军农民上（panner 追到
`(-4814, 3314, 631)`，z = 它下面的地形）；而 blizzard.j 的 `PlaySound()` 在片段结束的瞬间释放
它的 handle。

> **耳-proxy 的诚实。** 音频不能截图，所以上面一切是通过 `agent-browser eval` *定量*断言的 ——
> 解析出的文件路径、一段真解出来的 `AudioBuffer`（时长 / 采样率 / 声道）、`PannerNode` 的世界位置
> 与衰减、增益、以及实时 `AudioContext` 状态。我**没有**确认的是它*听起来*如何 —— 混音平衡、
> 音乐在战斗下是否处在合适电平、以及我们固定的淡入 ramp 是否像 WC3 的。`CreateSound` 的
> `fadeInRate`/`fadeOutRate`（编辑器发出的每个音效都是 10，blizzard.j 的 `PlaySound` 是 12700）
> 的单位**我们没有任何文件记录**，所以与其发明一条 rate→秒曲线，我们在一段短的固定时间上做 ramp
> 并在这里说明。

**仍未建模**（记在 handle 上、忠实读回，但没有东西作用它们）：**EAX/混响**环境
（`NewSoundEnvironment`，`"DefaultEAXON"`/`"HeroAcksEAX"` 预设）、**混音频道**
（`SetSoundChannel` —— WC3 的抢占/优先级规则；我们改为按池限制并发）、**seeking**
（`SetSoundPlayPosition` / `SetMusicPlayPosition`）、**多普勒**（`SetSoundVelocity`）、
**堆叠音效**（`RegisterStackedSound`）、以及 **MIDI** 环境音（`CreateMIDISound` /
`SetAmbientDaySound` 交回一个能工作、没有文件的 handle，于是配置它的脚本仍能跑）。

## Timer 对话框 —— 倒计时窗口（7.21 —— done, live）

WC3 挂在右上的小面板：*"Remaining  00:01:59"*、*"Next Level  00:00:23"*。每张 TD 和 AoS 都放一个
—— 而它之所以是 **melee 遗留**而非自定义地图的点缀，是因为 **blizzard.j 自己的 melee 库搭了其中
两个，而我们把两者都扔了**：

```jass
// MeleeInitVictoryDefeat (Scripts\Blizzard.j)
set bj_finishSoonTimerDialog = CreateTimerDialog(null)          // the tournament "finish soon" window
…per PLAYING slot…
set bj_crippledTimer[index]        = CreateTimer()
set bj_crippledTimerWindows[index] = CreateTimerDialog(bj_crippledTimer[index])
call TimerDialogSetTitle(bj_crippledTimerWindows[index], MeleeGetCrippledTimerMessage(indexPlayer))
```

**crippled** 窗口是引擎早已*算出*却从不显示的一条真实 melee 规则：在还有其它建筑时失去最后一座主厅，
blizzard.j 起一个 **120 秒**钟（`bj_MELEE_CRIPPLE_TIMEOUT`）—— 在它耗尽前造一座新厅，否则你被
**揭示给每个对手**。`MeleeCheckForCrippledPlayers` 从 7.3 起就在这里跑（它骑在 death /
construct-cancel / construct-finish 事件上，其建筑计数随 melee 里程碑进来），所以 *状态* 是对的；
玩家只是看不见钟在走。

两个形状，都从资料读出：

- **一个 `timerdialog` 不持时钟。** 它是对一个 `timer` 的 **view** —— 引擎每帧读那个 timer 的剩余。
  这就是为什么 `CreateTimerDialog` *收* timer，也是为什么 melee 库能在地图 init 建窗口、两分钟后才
  `TimerStart` 它。所以面板 poll；什么都不会被 push。
- **在 MAP INITIALIZATION 期间请求的显示被丢弃**（`Runtime.mapInitializing`，围在 `main()` 外），
  对 timer 窗口、multiboard 和 leaderboard 都一样：对象被造好并保留每个设置，只是在一个跑在游戏里的
  trigger 再次显示它之前不上屏。制图者的长期建议是 "elapsed game time 0.00, never Map Initialization"
  （hiveworkshop 104417、226164），而真实客户端只在一次 shard 被打断后才显示 (4)Monolith 的
  "Monolith Disruption" 窗口 —— 其 Init Variables trigger 里的 `CreateTimerDialogBJ`。我们以前从第一帧
  就把它放上去，读 0:00。
- **一个架在 NULL timer 上的 dialog 是合法的**，且 blizzard.j 依赖它 —— `CreateTimerDialog(null)`，
  暴雪自己的源码注释为 *"it has no timer because it is driven by real time (outside of the game state
  to avoid desyncs)"*。它显示 `TimerDialogSetRealTimeRemaining` 最后放进去的值，且绝不能在 null 上崩。

### 这一块挖出的 timer 泵 bug（通用 —— 不是 timer 对话框 bug）

`Interpreter.advanceTime` 用活的 `for…of` 遍历 `rt.timers`，**而一个到期 timer 的 handler 可以改那个
数组**。一次性惯用法是 `DestroyTimer(GetExpiredTimer())`，而 `DestroyTimer` **splice** 列表 —— 这让
迭代器**跳过紧接着的下一个元素**。于是紧跟在一个自毁 timer 之后注册的 timer 静默丢了那一 tick。

这不是假想：**blizzard.j 自己的 `MarkGameStarted` 在每张地图 0.01 秒时从它的 handler 内部销毁
`bj_gameStartedTimer`** —— 于是 `InitBlizzard` 之后任何地图创建的下一个 timer 再也不前进了。
`advanceTime` 现在遍历一份快照（`DestroyTimer` 在 splice 前清 `running`，于是已有守卫仍丢掉泵中途被
移除的任何东西）。由它自己的回归门 **§7.4c** 钉住。

### 面板

`src/ui/timerDialog.ts` 挂载游戏自己的 `UI\FrameDef\UI\TimerDialog.fdf` —— 与 leaderboard 不同，它
不需要注入什么（标题和时间已经是文件里的 TEXT frame），所以我们只覆盖它们的字符串。文件说不出、
游戏在运行时决定的是：**在**哪（frame 不带 `SetPoint`）以及可以有**几个** —— 一张地图可以同时显示
一个波次 timer 和一个复活 timer，于是 frame 按每个显示的 dialog 克隆。两者都在下面 "Measured" 里。

leaderboard 撞上的同一个 **unsized-TEXT-frame** 陷阱又咬了一次，且只有实时跑才显出来：FDF 纯粹靠
*两个相对的锚* 给标题定尺（`SetPoint LEFT, "TimerDialogBackdrop"` + `SetPoint RIGHT,
"TimerDialogValue"`），我们的布局求解器从中推不出宽度 —— 于是标题塌成一个 0×0 盒且**从不绘制**，
而 value（它声明 `Width 0.06`）渲染得好好的。第一张实时截图是一个倒计时 `1:43` 的窗口，旁边什么都没有。

验证（`pnpm jass:test` §7.21），经**真实** blizzard.j BJ：`CreateTimerDialogBJ` → 一个 *displayed*
窗口（BJ 显示它；单 native 不显示）且 `IsTimerDialogDisplayed` 同意；窗口从它的 timer 读 **45 秒**、
12.5 秒游戏时间后读 **32.5 秒**（实时的，不是拷贝）；`MeleeInitVictoryDefeat` 恰好搭 **3** 个窗口
—— null-timer 的 "finish soon" 那个 + 2 个 PLAYING 槽各一个 cripple 窗口，无标题（见 "Measured"）
—— init 时**没有一个**在屏幕上；`MeleeCheckForCrippledPlayers` 随后只显示 crippled 玩家的，从
**00:02:00**（`bj_MELEE_CRIPPLE_TIMEOUT`）开始、61 秒后走到 00:00:59，带 `bj_playerIsCrippled[0]`
设上、`[1]` 清空；放下一座大厅把它取下，失去那座大厅又开始新的两分钟。

### 在真实客户端上量过

来自一段 1.30.4 自己 crippled 窗口的 60 fps 录像，以及在 Wine 下跑于其中的一张探针地图
（配方在 [`turning.md`](turning.md)）：

- **读数总是 `HH:MM:SS`**，`00:01:58` 而绝不是 `1:58`，到**最近**一秒：剩 119.6 秒读
  `00:02:00`、119.2 读 `00:01:59`、117.6 仍读 `00:01:58`。客户端每 0.4 秒重读它的钟，一个新窗口
  在第一次读数前显示 FDF 的空白 `00:00:00`。我们每帧读，于是我们的从数字上开场。
- **数字是金色**，如 FDF 所说。我们的是白色，且脚本设的颜色从不显示：一个 TEXT frame 的字母在它
  盒内的一个 span 里，而面板写到了盒子上。
- **地图初始化期间给的标题或颜色被丢弃**，和显示一样。窗口随后读 FDF 的
  `DEFAULTTIMERDIALOGTEXT` "Remaining"。暴雪自己的 melee 库也中了它：`MeleeInitVictoryDefeat`
  从 `main()` 把 crippled 窗口题为 "Build Town Hall"，没有玩家曾看到那个。之后设的标题会留下，
  空标题保持空。
- **几个窗口并排站**，按首次显示顺序从右到左：相隔 0.172、离右缘 0.005、离顶部 0.035。
- **这一行在角落顶部**；multiboard 和 leaderboard 挂在它下面。（真实客户端把 multiboard 放在
  leaderboard 之上；我们这两者仍反着。）
- 客户端给一个被隐藏又再次显示的窗口它旧的位置，即使另一个已经挪进去了，并把一个画在另一个之上。
  我们保留位置并把其余的挪开。

**未建模：** `TimerDialogSetSpeed` 缩放读数，但引擎自己围绕它的抢占/优先级规则没被模拟。
*（**`MeleeExposePlayer`** —— cripple timer 耗尽时*做*的事 —— 是这里的另一个缺口，已闭合：7.22。）*

## 视野、雾与最后几块面板（7.22 —— done, live）

四个缺口，每一个都是到我们已有引擎上的一座小桥 —— 以及一个它们全都需要的共同发现。

### 共享视野 + 同盟 —— `SetPlayerAlliance` / `CripplePlayer`

WC3 **不**保留队伍号。它保留一张 per-**pair**、per-**setting**、**有向**的同盟矩阵（common.j 的
十个 `alliancetype`：PASSIVE、SHARED_XP、SHARED_VISION、SHARED_CONTROL …）。
`SetPlayerAlliance(A, B, …)` 说的是 A 授予 B 什么，两个方向互相独立 —— 这正是为什么 blizzard.j
自己的共盟测试读**两个**：

```jass
function PlayersAreCoAllied takes player playerA, player playerB returns boolean
    if (playerA == playerB) then
        return true
    endif
    if GetPlayerAlliance(playerA, playerB, ALLIANCE_PASSIVE) then
        if GetPlayerAlliance(playerB, playerA, ALLIANCE_PASSIVE) then
            return true          // both ways, or you aren't allies
        endif
    endif
    return false
endfunction
```

**`src/sim/alliances.ts`** 就是那张矩阵，**从大厅的队伍播种**（队友互相 passive 并共享视野），
于是一局 melee 的行为与效忠还是朴素 `teamOf(a) === teamOf(b)` 时完全一样 —— 而脚本随后能从它底下
改任何一对。它现在是三件以前直接读队伍的东西的真实来源：`GetPlayerAlliance` / `IsPlayerAlly`、
sim 自己的 `hostile()`/`allied()`（经 `SimWorld.alliedPlayers` 注入，与
`visibleToTeam`/`lineOfSight` 同样风格 —— 于是 *"Player - Make X treat Y as an Ally"* 真的让他们
停火）、以及雾。

雾现在读的两样东西，而它们是**看起来一样的不同系统**：

- **`ALLIANCE_SHARED_VISION`** 借给你一个玩家的 **sight**：他们的单位揭示 *你的* 雾
  （`RtsController.revealsForLocal`）。地形亮起。
- **`CripplePlayer(whichPlayer, toWhichPlayers, flag)`** 把那个玩家的**单位**揭示 *给* 你，无论它们
  站在哪（`RtsController.exposed`，在 `fogHides` 里检查）。单位显示；**地面保持黑**。

**这正是 7.21 cripple timer 所缺的。** `MeleeInitVictoryDefeat` 搭了 crippled 窗口、
`MeleeCheckForCrippledPlayers` 起了它的钟 —— 而它耗尽时，blizzard.j 的 `MeleeExposePlayer` 调用一个
什么都不做的 `CripplePlayer`，于是消息打印了、玩家却从未被揭示。它现在是真的：

```jass
function MeleeExposePlayer takes player whichPlayer, boolean expose returns nothing
    local force toExposeTo = CreateForce()
    call CripplePlayer( whichPlayer, toExposeTo, false )        // clear any previous exposure…
    set bj_playerIsExposed[GetPlayerId(whichPlayer)] = expose
    loop                                                        // …build the force of everyone NOT co-allied…
        if (not PlayersAreCoAllied(whichPlayer, indexPlayer)) then
            call ForceAddPlayer( toExposeTo, indexPlayer )
        endif
        …
    endloop
    call CripplePlayer( whichPlayer, toExposeTo, expose )       // …and reveal them to it
endfunction
```

> **那个比缺 native 更糟的桩。** `SetPlayerAllianceStateBJ` 曾被注册为 **native no-op** ——
> 但它根本不是 native，它是一个 blizzard.j **函数**，而解释器在用户函数*之前*解析 native。
> 于是那个桩 **shadowed 暴雪自己的代码** 并静默吞掉整个 GUI alliance 面（整个
> *"Player - Make X treat Y as an Ally"* 族无非是那个 BJ 展开成 `SetPlayerAlliance`）。
> 绝不要把 `…BJ` 名字注册成 native，除非你打算替换 blizzard.j 的那个版本。

**共享经验是它自己的一项设置。** 哪些英雄能从一次击杀里学到东西，
由 `ALLIANCE_SHARED_XP` 决定，绝不是两名玩家之间的和平
（`SimWorld.xpSharedWith`）：GUI 的 "Ally" 两项都写，
而一个只写 PASSIVE 的脚本只是告诉他们别打了。
Founders of the North 的村民是与玩家和平相处的
Neutral Passive **英雄**，他们曾在每只兔子身上分走一份。

### 两种雾 —— 它们不是同一个东西

`SetTerrainFogEx` 曾是语料排名里的 **#1 未实现 native**（14 张地图），而它**不是战争迷雾**。
它是**大气距离霾** —— `scene.distFog`，我们已有的 shader（`src/render/fog.ts`，由地图 w3i 驱动）。
所以这是一座桥，不是新系统。语料直接定下唯一悬而未决的问题：**165 张地图上全部 12 次
`SetTerrainFogEx` 调用都传 style `0`（linear）** —— 那恰好是我们的 shader 所做的。（`density`
只对指数样式起作用，这就是为什么同样那些地图开心地给它传 0.0 到 16.9 的任何值而它从不要紧。）
`ResetTerrainFog` 恢复地图**自己的 w3i** 雾，不是 "no fog"。

`SetTerrainFog` 本身 —— 五个暴雪在 common.j 里甚至没命名的 real、无处记录、且语料里**没有地图**
调用 —— 保持显式空操作，而不是猜一个到我们 shader 的映射。

**战争迷雾**那一半是 `VisionMap`。一个 fog modifier 为一个玩家把一块区域保持在一个 `fogstate`：

- **`FOG_OF_WAR_VISIBLE`** 点亮没人站在附近的地面 —— 一张 TD 就是这样给你看它整个迷宫。
- **`FOG_OF_WAR_FOGGED`** 把它降到已探索的灰。
- **`FOG_OF_WAR_MASKED`** 涂黑你**正站在**的地面 —— 一个过场区域。这一个之所以能工作，只因为
  MASKED **清掉 `explored`**，那是唯一本来只写一次的层。

**一个 modifier 什么时候被盖上，是它最后一个参数 `afterUnits`** —— 它不是渲染细节。`true` 把它
盖在单位揭示的一切之上（它赢：MASKED 涂黑你站着的地面）；`false` 把它铺在单位自己的视野 UNDER，
后者随后点亮它能透过它达到的一切。**每个 BJ 都传 `false`**（下面的 `CreateFogModifierRectBJ`、
`…RadiusLocBJ`），于是一个 GUI modifier 是地板，绝不是盖子。把它们全当 `true` 弄坏了 (4)Monolith：
它的 "Create Main Quest" 在 0:45 给每个 Monolith 标一个 128 半径的 FOGGED modifier 好让玩家知道
它们在哪，盖在单位视野之上就让 Monolith 对紧挨着它的那支军队隐形 —— 从不自动获取、
一次 attack-move 到它以 idle 结束、90 个游戏分钟里没有 computer 打伤过一个。`Viewpoint.rebuild`
分两遍、围着单位的 reveal 盖这两种。而关键 —— BJ 必须替它打掩护、且朴素读 common.j 会漏掉的：
**`CreateFogModifier*` 不启动 modifier。**

```jass
function CreateFogModifierRectBJ takes boolean enabled, player whichPlayer, fogstate whichFogState, rect r returns fogmodifier
    set bj_lastCreatedFogModifier = CreateFogModifierRect(whichPlayer, whichFogState, r, true, false)
    if enabled then
        call FogModifierStart(bj_lastCreatedFogModifier)     // ← the BJ starts it; the native hands back a STOPPED one
    endif
    return bj_lastCreatedFogModifier
endfunction
```

（与 7.21 的 `CreateTimerDialogBJ` 同样的 *"BJ 显示它，native 不"* 形状。）`FogEnable` 和
`FogMaskEnable` 是两个**分开**的全局开关 —— 灰色的"现在看不见"帘和黑色的"从没来过"遮罩 ——
而 blizzard.j 给各自一对 On/Off，precisely 因为它们不是一个开关。

### 传送门

一个 Way Gate（`'nwgt'`）把被送进去的单位传送到一个目的点。用到它的十一张地图里七张是普通
**melee** 地图（CentaurGrove、WindyWaste、Riverrun、Plaguelands、IceCrown、MysticIsles、Venetia）
—— 门是地图特性，不是自定义地图的小玩意。

**trigger 体积不是猜的。** Way Gate 带技能 `Awrp`（`UnitAbilities.slk`：`abilList=Awrp,Avul`），
而 `Awrp` 的 `DataA1`/`DataB1` 是 `400`/`400` —— `AbilityMetaData.slk` + `WorldEditStrings.txt`
把它们命名为 **"Teleport Area Width"** 和 **"Teleport Area Height"**。所以门是一个 **400×400 盒**，
不是圆。

> **门只取被 SENT INTO 它的单位，别的都不取**（开发者的裁定，据游戏）。两件事送一个进去：
> **右键点门**（一个以门为目标的 move/follow 命令 —— `SimWorld.askGate`），以及一次目标在只有门
> 能通往的地面上的行走（`gateHop`，这就是一个 melee AI 如何抵达 (2)MysticIsles 的岛）。
> 两者都在单位上留一个记号 `viaGate`，而那个记号就是整个测试：一个只是路过这个盒子去别处的单位
> 不带记号、继续走，而一个已经站在盒里的单位在被命令的那一刻就走。被右键点的门的圈闪黄，
> 像任何中立建筑那样。
>
> 它以前在 ENTERING 盒子时触发（一个上升沿、每门一份占用基线，好让一对门不能把旅客
> ping-pong —— 第一版在 `(4)CentaurGrove` 上正是这么干的）。那会把每条路经过门的军队都传送。
> 记号也退役了基线：旅客落在伙伴门里时记号已经花掉。由 `tools/tests/sim-waygate-route-test.cjs` 钉住。

### 四者都需要的发现：一个 record-only handle 指向空

`CreateAllUnits()` 对我们是 **record-only** —— 那些单位从 `war3mapUnits.doo` 进来、是被*收养*而非
生成的（7.3）—— 于是它内部的 `CreateUnit` 记录一行并交回一个 `simId = -1` 的 handle。但脚本接着就
**配置那个 handle**：

```jass
set u = CreateUnit( p, 'nwgt', -3840.0, -3840.0, 270.000 )                        // (4)CentaurGrove, verbatim
call WaygateSetDestination( u, GetRectCenterX(gg_rct_NE_Waygate), GetRectCenterY(gg_rct_NE_Waygate) )
call WaygateActivate( u, true )
```

那些调用每一个都落在一个背后没有单位的 handle 上。脚本跑时单位全**存在**（`startMelee` 先等每个
模型 —— 7.3），所以 `EngineHooks.findPlacedUnit(typeId, x, y)` 现在把 record-only handle 绑到已经
站在那里的单位（按类型 + 位置匹配；脚本和 `.doo` 是同一次放置的两种编码）。没有它 waygate 不可能
—— 而它也悄悄修好了预置金矿上的 `SetResourceAmount` 和预置酒馆上的 `SetUnitColor`。

### Multiboard

**对优先级诚实一点：** 165 张捆绑地图里只有 4 张造一个。它配占这个位置，因为它是 DotA 与整个
现代自定义地图生态放到屏幕上的东西，也因为 `UI\FrameDef\UI\MultiBoard.fdf` 就坐在我们已经挂载的
`LeaderBoard.fdf` 旁边。一个 leaderboard（7.19）是以**玩家**为键、各持一个**数字**的行，而一个
multiboard 是自由形式的**字符串格子网格**。两条从 Blizzard.j 读出而非猜的形状：

- **BJ 与 native 以相反顺序收轴。** native 是 `MultiboardGetItem(mb, row, column)`，**0-based**；
  挡在它前面的每个 BJ 是 `MultiboardSetItemValueBJ(mb, col, row, val)`，**1-based**，并循环
  `MultiboardGetItem(mb, curRow - 1, curCol - 1)`（0 意为 "every row"/"every column"）。交换它们，
  一个脚本就沿错误的轴写 —— 而在一块方形板上它会静默转置而不是失败。
- **一个 `multiboarditem` handle 是 BORROWED，不是 owned。** 每个 BJ 把 `MultiboardGetItem` 与
  `MultiboardReleaseItem` 配对，于是 handle 是进 board 的**游标**，绝不是格子的拷贝；经一个已释放的
  写是空操作。

`src/ui/multiboard.ts` 挂载游戏自己的 frame，把格子注入它（刻意留空的）
`MultiboardListContainer`。leaderboard 和 timer dialog 都撞上的同一个 **unsized-frame 陷阱**
第三次咬了、且更糟：`MultiboardTitleBackdrop` 带一个 **`SetAllPoints`** —— *在*它的两个
`SetPoint` *之后* —— 而它会填满的父是 root frame，在这个文件里是那个 **0.024 的 minimize-button
方块**。留着它，标题带把自己钉到那个方块、标题在一个 24 千分之一宽的盒里换行。（FDF 的 root 是
*按钮*，不是板：标题挂在它左缘、body 挂在它下缘，于是面板从那一个方块长出来，两个维度都由
引擎决定。）

### 已验证

Headless（`pnpm jass:test` §7.22），经**真实** blizzard.j BJ 的 30 项检查 —— 而语义真正所在之处，
对着**真实**引擎类（`AllianceTable`、`VisionMap`）而非一个只会同意自己的 mock：矩阵从大厅队伍播种
且是**有向**的（0 取消与 2 的结盟 → 不共盟，尽管 2 仍授予 0 PASSIVE）；
`SetPlayerAllianceStateBJ(bj_ALLIANCE_ALLIED_VISION)` 结盟一对*并*授予共享视野；
`MeleeExposePlayer` → `CripplePlayer` 把 crippled 玩家恰好揭示给**不共盟**的玩家（并设
`bj_playerIsExposed`），且再次取消揭示。一个 fog modifier 创建时 **stopped**；启动后，VISIBLE 点亮
没有单位能看见的地面、MASKED 涂黑一个单位正站着的地面；停止揭示回落到 Explored 灰（它*曾*被看见）；
`FogEnableOff` + `FogMaskEnableOff` 是两个分开的层。`SetTerrainFogEx` 收 0–1 的 rgb，而
`SetTerrainFogExBJ` 的 0–100 在路上除以 100；`ResetTerrainFog` 恢复 w3i 自己的雾。一个门在
**entry** 上传送、**再多 5 个 tick 保持原位**（ping-pong 门）、旅客离开时重新装弹、忽略 250 单位外的
单位（盒的半幅是 200）、停用时不做什么 —— 且一个 record-only `CreateUnit` 绑到预置单位
（`simId 1`，不是 −1）。multiboard 的 BJ/native **轴互换**把 "Kills" 从 `(col 2, row 5)` 落到
(row 4, col 1)，且经一个**已释放** item handle 的写是空操作。

**实时**验证：在 Echo Isles 上，给兽人玩家 1 一个 burrow 并夷平他们的 Great Hall 让他们 crippled
（blizzard.j 自己的 `bj_playerIsCrippled[1]`、它的 *"Build Great Hall"* 钟在走）；耗尽那个钟打印了
暴雪自己的 **"Revealing Player 2."**，他们的五个 peon + burrow **透过漆黑的雾**渲染 —— 而改为授予
`ALLIANCE_SHARED_VISION` 时在完全相同的点**点亮地形**（两个系统，并排）。Jack-o-Lantern 自己的
`SetTerrainFogEx(0, 1000, 5000, 0, 0.000, 0.502, 0.000)` 把地平线变绿、SavageStorm 的把它变冷；
`ResetTerrainFog` 放回去。一块 `FOG_OF_WAR_VISIBLE` rect 在未探索的地图中央点亮一块锐利的地形岛
（creep 都在、小地图上也有），而创建了但未启动的它什么都不做。在 `(4)CentaurGrove` 上地图**自己**的
脚本搭了两条 waygate、把它们互相指好并激活，一个被命令进 SW 门的步兵从约 10 000 单位外的 NE 门出来
**并留在那里**。在 `(10)Skibi'sCastleTD` 上它**自己**的 `Trig_Multiboard_Create_Actions` 搭了它真实
的板 —— *"- Wave 0 of 45"*、*"West Lives - 30"*、它的图标、以及它自己的列宽
（11.50/4.50/4.50 → 经 BJ 的 ÷100 得 0.115/0.045/0.045）—— 在游戏自己的 chrome 里（截图）。

## 天气 —— 地图的氛围（7.23 —— done, live）

**语料里最大的未实现族**，而且一直明摆着藏着：**165 张捆绑地图中的 40 张**调用
`AddWeatherEffect`，大半是普通 **melee** 地图，因为 World Editor 把一个放置的 "weather effect"
region 直接编译进地图自己的脚本 ——

```jass
set we = AddWeatherEffect( gg_rct_Region_000, 'SNls' )   // (6)UpperKingdom, verbatim
call EnableWeatherEffect( we, true )
```

—— 在 `CreateRegions()` 里。三个 native 全是**显式 no-op**，于是四十张地图一直把雨雪静默关着跑。

> **它从不出现在排名里，那是 coverage 说明第三次咬人。** `AddWeatherEffect` 被注册成空操作，
> 于是按*名字*检测实现的 `jass:coverage` 给它打了个 ✓。诚实的 #1 藏在一个勾后面看不见。
> （与 7.22 的 `SetPlayerAlliance` 同一形状。）

### 它是一个粒子发射器，而那张表 IS 发射器

天气不是模型也不是 shader。每个参数都住在 `TerrainArt\Weather.slk`：发射高度、倾角、速度、寿命、
条纹长度、sprite atlas、以及三关键帧的颜色/alpha/scale ramp。二十一行覆盖五种形状，全出自同一个
发射器：

| | id | texture | 画成 |
|---|---|---|---|
| 雨 | `RAhr` `RAlr` `RLhr` `RLlr` | `rainTail` | **tail** —— 沿其速度拉伸的 quad |
| 雪 | `SNbs` `SNhs` `SNls` | `snow` | **head** —— 面向镜头的 billboard |
| 雾 | `FDbh` `FDbl` `FDgh` … | `CloudSingleFlat` | **head** —— 大而慢、近乎透明的云 |
| 光束 | `LRaa` `LRma` | `RaysOfLight` | **tail** —— 长光柱 |
| 风 | `WNcw` `WOcw` `WOlw` | `clouds8x8` | **head**，盖在 8×8 sprite **atlas** 上 |

两种从表里掉出来、且干很多活的读法：

- **一条 tail 的长度是 `|veloc| × taillen`。** 同样两列给雨 168 单位的划痕（1200 × 0.14）、
  给月光 **3000 单位的光柱**（300 × 10）。雨和一道月光是同一个原语。
- **`particles` 是 DERIVED 列** —— 这定下了表以其它方式从不说明的密度。它同时给出发射率和粒子数，
  而两者不独立：

  ```
  particles == emrate × lifespan × 20      — EXACTLY, for all 21 rows, without exception
  ```

  （大雨 100 × 0.9 × 20 = 1800；小雪 8 × 5 × 20 = 800；月光 0.9 × 3 × 20 = 54。）所以
  `particles` 无非是一个以 `emrate` 跑在固定 20 格网格上的发射器的**稳态数量** —— 两列编码同一个
  数。我们拿 `particles` 作为活粒子预算并从中推导出速率，这精确重现表意图的密度而不必猜
  "emitter cell" 是什么。**§7.23 钉住这个恒等式**：它一旦不再成立，密度模型就错，测试会说明。

### 发射器在 rect 内跟着镜头

`AddWeatherEffect` 把一个效果绑到一个 rect，多数地图把整张可玩地图交给它 —— 但预算（大雨 1800）
是一**屏**的量而不是一**图**的量。把 1800 滴雨摊到 100 000 单位的地图上，你几分钟才看见一滴。
所以粒子发在 rect ∩ 镜头实际能看见的地面上，这让屏幕上的密度无论 rect 多大都对；一旦出生它们
活在世界空间、落到哪算哪，于是平移镜头不会把它们拖着走。（一张地图的天气确实是*区域性*的 ——
Harrow 在四个 rect 里放雪，而起始基地一个都不在，所以你是走进雪里的。）

### 两个只有实时跑才能找到的 bug

两者对 headless 测试**和一张静止截图**都不可见，而那正是驱动真实游戏的全部理由：

- **粒子不是没被 mipmap 掉 —— 它们被 mipmap 成隐形。** 一片雪花是一个 4 世界单位的 quad，
  在游戏缩放约**两个像素**。要一个 mipmap，GPU 就挑一个深层，那里雪花 —— 填满其 32² sprite 的
  94 % —— 已被平均成一抹低 alpha，整场雪渲染成一层你根本看不见的 haze。它一直在画：每帧
  24 000 个顶点、贴图绑着、混合开着，屏幕上什么都没有。一个粒子是**屏幕空间 sprite**，
  不是远处看见的表面，所以没有需要预滤波的缩小：`LINEAR`、无 mipmap。
- **渲染循环里的 `dt` 是 MILLISECONDS。** 发射器的寿命和速度从 SLK 出来是**秒**。每帧喂 16.6
  "秒"，每个粒子在它第一帧就活过寿命并在原地重生 —— 于是这一遍渲染出一片 **age-0 粒子、
  每帧重新随机化**。在一张静止截图里那与落雪*无法区分*。它之所以浮出来，只因为地牢雾
  （其 alpha ramp 从 **0** 起步、在中途达峰）什么都没画：它 1600 个粒子每个都永久在 age 0，
  于是每个都永久在 alpha 0。ramp 从不透明起步的效果（雪、雨）在我已拍过的每张截图里都一直
  "工作着"。`update()` 现在钳制 step，并在被交给一个只能是毫秒的东西时**警告一次**。

验证（`pnpm jass:test` §7.23）—— 对着**真实** `Weather.slk`、经我们**真实**解析器的 14 项检查，
不是 fixture（对着手抄表的测试什么都证明不了）：全部 21 种类型解析；`emrate × lifespan × 20`
恒等式对每一行成立；雨是 `rainTail.blp` 上的 tail 且其条纹 168 单位、月光从同样两列得 3000；
小雪是集合里唯一 alpha 混合（而非加法）的效果；Outland 风是一张 8×8 atlas，其帧在表上走
0 → 32 → 63；地牢雾淡入 0 → 16 → 0 同时膨胀 20 → 100；SLK 里表示 "no ambient sound"
的 `-` 读作无、而不是一个 label；`AddWeatherEffect` 造效果时 **disabled**、
`EnableWeatherEffect` 才启动它；一个**未知**天气 id 交回 null handle 而不是崩地图。

**实时**验证，每一个都出自地图自己的脚本：`(2)Harrow` 的大雪（4 个 region、4000 片、126 fps）、
`(3)Forestwalk` 的斜细雨、以及 `(4)WarChasers` —— 它搭 **13** 个效果（月光、日光、红色地牢雾、
雪）—— 显示它的月光光柱和恰好被各自 rect 界定的红雾（截图）。

**未建模：** **环境音床**（`AmbientSound` —— "AmbientSoundRain" —— 从表解析并带在 def 上，但还
没有东西播它；它是 7.20 的 `SoundBoard` 已知如何解析的一个 label，所以是个小后续）、`useFog`
flag（一个效果是否被大气霾变暗）、以及 `TerrainDeform*`（另一个 "environment effect" 族 ——
它雕刻地形 **mesh**，我们不做；显式 no-op）。

## 镜头与过场 —— 地图的开场真的播了（7.24 —— done, live）

清单上剩的最大一块，而且是一个连贯的故事。`(4)Monolith` 直接从 Map Init 跑它的开场过场，
它是整个面的完整标本：

```jass
function Trig_Intro_Cinematic_Start_Func003A takes nothing returns nothing
    call CameraSetupApplyForPlayer( true, gg_cam_Monolith_Intro_Shot, GetEnumPlayer(), 0 )
    call ResetToGameCameraForPlayer( GetEnumPlayer(), udg_cinematicDuration )
    call CinematicFadeBJ( bj_CINEFADETYPE_FADEOUT, udg_cinematicDuration, "…White_mask.tga", 0, 0, 0, 0 )
endfunction
function Trig_Intro_Cinematic_Start_Actions takes nothing returns nothing
    set udg_cinematicDuration = 6.00
    call CinematicModeBJ( true, GetPlayersAll() )
    call ForForce( GetPlayersByMapControl(MAP_CONTROL_USER), function Trig_Intro_Cinematic_Start_Func003A )
    call StartTimerBJ( udg_cinematicTimer, false, udg_cinematicDuration )
endfunction
```

—— letterbox 进、snap 到那个镜头、六秒淡黑之下六秒漂移归位，六秒后第二个 trigger 淡回来并把
游戏交还。里面每次调用都曾是未实现的 native。

### 一个 `camerasetup` 是保存的 SHOT，不是镜头

它是一袋镜头 **field** 加一个目的点，那正是 World Editor 的镜头工具写出的东西：

```jass
set gg_cam_Monolith_Intro_Shot = CreateCameraSetup(  )
call CameraSetupSetField( …, CAMERA_FIELD_ROTATION,        77.7,   0.0 )
call CameraSetupSetField( …, CAMERA_FIELD_ANGLE_OF_ATTACK, 320.8,  0.0 )
call CameraSetupSetField( …, CAMERA_FIELD_TARGET_DISTANCE, 1363.6, 0.0 )
call CameraSetupSetField( …, CAMERA_FIELD_FIELD_OF_VIEW,   70.0,   0.0 )
call CameraSetupSetDestPosition( …, 1002.0, 3640.6, 0.0 )
```

**没有第二台镜头。** `CameraSetupApply*`、`SetCameraField` 和 `PanCameraTo*` 全都在移动玩家正在
看的那**一台**镜头 —— 所以 `src/render/scriptCamera.ts` 也不拥有镜头：它是架在 mapViewer 自己的
`target` / `distance` / `yaw` / `pitch` / `fov` 上的一组 **tween**，每个 tween 落地时**放手**，
把镜头就在那个镜头结束之处直接交还玩家。这就是为什么一张想要正常镜头回来的地图必须开口要
（`ResetToGameCamera`）而不是干等。"The game camera" 意味着**我们的**（2400 处 45° FOV，
而非 WC3 的 1650 处 70°）—— 一个要 70° 的 setup 仍拿到 70°，只是那不是家。

两件文件不会告诉你、而 blizzard.j 会的事：

- **度进、弧度出。** 每个 setter 收度；`GetCameraField` 返回弧度。证据是 `GetCurrentCameraSetup`，
  它把实时镜头读回一个 setup 并必须在路上换算：
  `CameraSetupSetField(theCam, CAMERA_FIELD_ANGLE_OF_ATTACK, bj_RADTODEG *
  GetCameraField(CAMERA_FIELD_ANGLE_OF_ATTACK), duration)`。所以引擎边界说度，只有那一个 native 换算。
- **零时长的 apply 立刻落地（NOW）。** Monolith 在下一行就把镜头读回来（`ResetToGameCamera`）。
  把这个 snap 推迟一帧，reset 就把游戏镜头混合*到游戏镜头*：开场镜头根本不出现。
- **一次混合跑在 GAME 时间上，而地图 init 还不是游戏时间。** Monolith 的整个开场从它的 Map Init
  trigger 发出，而加载屏还挂着等它的按键。镜头混合旁边的 fade 一直按 sim 的钟老化，可混合按
  FRAME 的钟老化，于是六秒全花在加载屏背后：屏落下来时镜头已经是朴素的游戏镜头，而 fade
  随后把一台从未动过的镜头弄暗 —— "it suddenly goes black"。`updateCamera` 现在只在世界既未暂停
  也未在门口被把住（`startHeld`）时、按游戏速度推进 script camera。

### 过场模式是一份清单，而 `CinematicModeExBJ` 是规格

它的每一行都是一个我们必须拥有的 native —— `ShowInterface(false, fade)`（letterbox，出自游戏自己的
`UI\FrameDef\UI\CinematicPanel.fdf`）、`EnableUserControl(false)`、`FogEnable`/`FogMaskEnable(false)`、
`EnableDawnDusk(false)`（时钟**停**，于是镜头不从白天漂到夜晚）、`SetGameSpeed`、
`SetCineModeVolumeGroupsBJ`（7.20，早已真实）和 `SetRandomSeed(0)`。

以及容易漏掉的一半：出去时它**恢复进来时 SAVED 的东西**（`bj_cineModePriorFogSetting`、
`…PriorDawnDusk`、`…PriorSpeed`）。所以 `IsFogEnabled` / `IsFogMaskEnabled` /
`IsDawnDuskEnabled` / `GetGameSpeed` 必须诚实回答而不是返回桩 —— 撒谎的 getter 不弄坏过场，
它弄坏**过场交还的那局游戏**（它会为一张刻意关掉雾的地图把雾重新打开）。`SetRandomSeed`
因同样理由是真的，而 Monolith 在自己的注释里说了：*"the random seed is fixed while cinematic
mode is on, so it's important to [place the random shards] after we turn it off"*。

### letterbox 与会说话的头是独立的，FDF 说明了

```
// --- The "CinematicScenePanel" is shown and hidden as there
//     is a cinematic scene to display.
```

`ShowInterface(false)` 把黑边带进来；`SetCinematicScene` 显示半身像。一次无声飞掠显示 letterbox
而没有半身像，所以它们各自开关（`src/ui/cinematicPanel.ts`）。

**普通游戏里的一次 transmission 完全不用那个面板。** 控制台在屏幕上（无 letterbox）时，
`SetCinematicScene` 接管 CONSOLE 的半身像并把那行放进消息区
（`MapViewerScene.consoleTransmission`）。这覆盖 WarChasers 的 Soul Keeper 在地牢中途说话，
以及 Rise of the Naga 开场结束后 Maiev 的配音。说话者的 `_Portrait.mdx` 无论选中什么都替换
选择的半身像、为那句语音嘴动 "Portrait Talk"、把选择的生命和魔法数字藏在它下面，并在场景
`sceneDuration`（那句加上 `bj_TRANSMISSION_PORT_HANGTIME`）用尽时把半身像交还。文字是一条
消息行、绝不是聊天：`UI\MiscUI.txt` 恰好为此给那个 frame 命名
（`WorldFrameUnitMessage` —— "small text that is used for in-game trigger based dialog"）。
说话者的名字以面板自己的金色领起那行。三处文件说不出、需要的适配：黑边按 **0.8 宽**编写
（一块 4:3 屏）并被拉伸到 viewport；半身像是 **SPRITE**（一个活模型 —— 它得到自己的
`ModelViewerScene`，像 HUD 的半身像）；以及 **unsized-frame 陷阱**第四次咬
（`CinematicSpeakerText` 既不声明 Width 也不声明 Height，于是它塌成 0×0）。

由它掉出两个 FDF 渲染器修复，两者此前都潜伏着：
- **`BackdropCornerFlags` 被忽略。** 我们此前挂载的每个面板都声明全部八个
  （`"UL|UR|BL|BR|T|L|B|R"`），所以不要钱 —— 但 letterbox 只声明它的**内侧**边
  （下条上 `"UL|UR|T"`、上条上 `"BL|BR|B"`），因为另外三边跑出屏幕。
- **`BackdropBlendAll`** 让我们的渲染器把一张贴图拉伸过 frame 并跳过边文件 —— 对它被调校过的
  华丽菜单按钮正确，对黑边和半身像的 cover 错误，后者要 9-slice（平铺的 `EscMenuBackground`
  石纹 + 真正的 `CinematicBorder` 镶边）。

### 字幕面板：把 FDF 读错的两种方式

两者只有挨着真实客户端的一张截图才看得见，且都是同一个错误 —— 覆盖文件而不是读它。

- **说话者的名字不是玩家的颜色。** 我们把它涂成 `PLAYER_COLORS[scene.playerColor]`，于是 Maiev
  的每一行都变蓝。`SetCinematicScene` *确实*收一个 `playercolor` —— 那个念头由此而来 ——
  但给这一行着色的不是它。`CinematicSpeakerText` INHERITS `EscMenuTitleTextTemplate`
  且没有覆盖 `FontColor`，于是它戴着模板的 `FontColor 0.99 0.827 0.0705` —— 游戏里每次
  transmission 给说话者标题所用的金色。（`CinematicDialogueText` 继承同一模板*确实*覆盖它，
  成白色。文件区分两者；我们不该不区分。）
- **追加的 prop 不覆盖继承的 prop。** 字幕盒三行高（文件给它一个 Width、没有 Height），
  所以它需要 `FontJustificationV JUSTIFYTOP` 才能从说话者那行**向下**长 —— 而它有一个。
  但 `firstProp` 取 FIRST 匹配，而 INHERITS 早已把模板的 `JUSTIFYMIDDLE` 并进 frame 的 props，
  于是追加的 JUSTIFYTOP 从未被读，一行消息浮在名字下方整整一行、居中在一个按三行定尺的盒里。
  **先过滤 key，再追加。** 这套代码库里任何给已解析 frame 重新设 prop 的地方都埋着同样的陷阱。

### 名字下面的半身像：一块面板与自己脱节的三种方式

症状是从一段过场的第三次 transmission 起，错的说话者的脸坐在对的说话者的名字下面。
到达面板的单位类型每次都是对的（`Ewrd`→`Maiev_Portrait.mdx`、`esen`→`Huntress_Portrait.mdx`
—— Watchers 是 Huntresses），这正是值得追而不是猜的地方。三个独立的故障，
而第一个暴露了另外两个：

1. **`TriggerWaitForSound` 没有实现**，于是它立刻返回而不是挂起。blizzard.j 的 `WaitForSoundBJ`
   是它唯一的调用者，而每段过场都用它给自己排节奏 —— 于是 Watcher 那句和 Maiev 的回答在
   **同一毫秒**到达，而不是相隔 1.332 秒。它是 `TriggerSleepAction` 之外的第二个挂起点，
   以同样方式拦截（`Interpreter.execThreadNative`）；长度是音效自己烘进去的 `SetSoundDuration`，
   从它最后一次 `StartSound` 量起，于是一句已经说了一半的只等剩下的一半。
2. **面板丢掉了挂载中途到达的场景。** `sync()` 在 `this.mounting` 上退出*而没有*记下它欠一次
   重建，挂载落地时也没有东西重新检查 —— 于是那一行根本没到屏幕。现在 `wantKey`/`haveKey`
   分开，一个泵补上缺口、每轮重读实时状态，于是一阵突发的场景落在 **LAST** 那个而不是重放队列。
3. **半身像被加载在一个事件上，而不是一个事实上。** `setScene` 返回"这个半身像和我刚替换的
   那个不同吗"，宿主只在它说"是"时加载模型 —— 一个关于可能从未被显示过的场景的问题。
   A/B/A 因此在最后一步报 "unchanged" 并把 B 的脸留着。宿主现在每次都问当前场景要什么，
   而加载器是一个以画布上实际有什么为键的泵，于是一个陈旧的在途加载不可能靠最后完成而赢。

**而且 `SetCinematicScene` 的 `playercolor` 是半身像的队伍颜色** —— 参数正是为此。面板上
恰好有一件可队伍着色的东西（半身像是 SPRITE、一个活模型；FDF 自己画两个文字 frame），
而 native 在单位 TYPE 旁边就收那个颜色。我们以前传硬编码的 12 —— 中立 BLACK 槽 ——
在截图里可见为半身像背后一块黑色背景，真实客户端那里显示玩家的蓝。传场景的颜色就复现它。

### 敌对是 DIRECTED，且世界在地图自我设置好之前不许动

两个 bug、一个症状：Rise of the Naga 在开场几秒就丢了它自己的任务。它的 Naga 整章站在渔村的
船上方，被一行 init 挡着 ——

```
call SetPlayerAllianceStateBJ( udg_AP4_Naga, udg_AP3_FishingVillage, bj_ALLIANCE_NEUTRAL )
```

—— 而两次船死是一次脚本化失败（`Defeat_Check`，`udg_ShipsRemainingCount < 2`）。

**同盟矩阵是有向的，而我们互相地读它。** `hostile()` 问的是 blizzard.j 的
`PlayersAreCoAllied` 问题 —— 两个方向上的 ALLIANCE_PASSIVE —— 并把任何不足当成要打。
那是 *我们是不是盟友*（共享 XP、盟友颜色）的正确谓词，却是 *这个单位会不会攻击那个*
的错误谓词，后者是**攻击者自己**的 passive 授予、不关别人的事。地图证明了它：它为它的
Naga、Satyrs、Wildkin 和 Neutral Hostile 写那一行，永远单向，而村庄从不回授任何东西。
当它想要相互关系时会说两次 —— Furbolgs 隔两行拿到两个方向的 UNALLIED。
而 `bj_ALLIANCE_NEUTRAL` 是 PASSIVE *单独*：blizzard.j 清掉五个盟友设置然后自己把
PASSIVE 放回去，那正是被画出的区别。

**而且 sim 在脚本跑之前就 step 了。** WC3 在玩的第一帧之前就完成 `main()` —— CreateAllUnits、
InitCustomTriggers、RunInitializationTriggers。我们直到每个预置单位的模型都流进来才能跑脚本
（`startCustom` 等着它），而 sim 全程在 tick，于是一两秒里地图在没有任何自己初始化的情况下跑。
`RtsController.holdWorld` 现在跨那段窗口把 STEP 把住；播种仍跑，因为收养正是等待的目的。

任一 bug 单独都会丢掉任务，所以两者都修了，而第一条还掉出第三条规则：
一次 **auto-acquired** 攻击在它的目标不再是敌对的那一刻被丢掉（在 WC3 里打到一半结盟某人，
射击就停）。一次 ORDERED 攻击永不被丢 —— "attack THAT one" 是玩家覆盖同盟，也正是港口段落
在脚本终于想要时把同样那些中立 Naga 派向同样那些船的方式。`pnpm sim:test` 钉住全部
（`tools/tests/sim-alliance-test.cjs`）。

### 由 SCRIPT 跑的 trigger 仍是 "the triggering trigger"

`GetTriggeringTrigger()` 对一次 `TriggerExecute` / `ConditionalTriggerExecute` /
`TriggerEvaluate` 的回答与对一个事件的回答一样，而 World Editor 发出离了它就无法工作的代码。
它的一次性惯用法是一对匹配的调用，在战役里每个任务的 Create trigger 上：

```
function Trig_Quest_Main_Illidan_Create_Conditions takes nothing returns boolean
    if ( not ( IsTriggerEnabled(GetTriggeringTrigger()) == true ) ) then
        return false
    endif
    return true
endfunction
function Trig_Quest_Main_Illidan_Create_Actions takes nothing returns nothing
    call DisableTrigger( GetTriggeringTrigger() )
```

栈上没有响应时，条件问 `IsTriggerEnabled(null)` —— false —— 并拒绝：**Rise of the Naga 的任务
日志空了**，四个全空。在只涉及 `DisableTrigger` 那一半的地方，trigger 则悄悄不再是一次性，
那更糟，因为在它触发两次之前什么看起来都没坏。

两条路由都修好：off-thread 调用走 `natives/events.ts`，on-thread 走
`Interpreter.execThreadNative`（这三个是 THREAD_NATIVES —— 它们在 CALLING thread 上跑被执行
trigger，于是里面的 wait 阻塞调用者）。frame 压在共享栈上，于是 `resumeThread` 免费把它带过
一次 wait。`adoptSuspended` 现在也把可见响应拷进它收养的线程，因为编辑器在它之后紧接着读它们
—— `TriggerSleepAction` 然后 `QueuedTriggerRemoveBJ(GetTriggeringTrigger())`，而一个从不
移除自己的排队 trigger 会把 blizzard.j 严格串行的队列卡在它后面。`pnpm jass:test` 钉住它
（`tools/tests/jass-triggering-trigger-test.cjs`）。

### 一个 destructable 是 widget，而 widget 会死

`TriggerRegisterDeathEvent` 收的是 **widget** 而不是单位（common.j：
`native TriggerRegisterDeathEvent takes trigger whichTrigger, widget whichWidget`），
于是一扇门与一个 Footman 一样抛它。我们只泵单位死亡，于是每个主体是可破坏物的注册整局坐在那里。
Rise of the Naga 在它上面挂三个：

```
call TriggerRegisterDeathEvent( gg_trg_Harbor_Cinematic,   gg_dest_ATg4_0111 )
call TriggerRegisterDeathEvent( gg_trg_Village_Razed_Line, gg_dest_LTe1_1140 )
call TriggerRegisterDeathEvent( gg_trg_Shared_Vision,      gg_dest_LTe1_1140 )
```

第一个是本章的第二幕 —— 打破恶魔门就是港口段落的开场。`Interpreter.pumpDestructableDeaths`
按记录的地图 id 匹配抛它们（handle 按记录驻留，所以身份也行），带 `GetDyingDestructable`
和通用的 `GetTriggerWidget` 作响应。`MapViewerScene.killDestructible` 给它们排队 ——
每条进来的路径都经过它，包括一扇门被斧子劈开时 sim 自己的 reaper —— 泵在单位死亡旁边排空它们。
`SetDestructableLife(d, 0)` 走同一道门：生命被压到零 IS 一次死亡，含 clip 和事件。

### 敌对，对玩家 12 和 15 而言

同盟矩阵是一张地图对 **Neutral Hostile** 说话的地方，那是玩家 12、一个普通行。我们的 sim 把
每个中立归在 owner −1，而两个效忠查表在那里退出，于是 creep 保留朴素队伍规则且没有
`SetPlayerAlliance` 能到达它们。Rise of the Naga 的 init 为它的 Naga、Satyrs、Wildkin
**以及** Neutral Hostile 写同一行：

```
call SetPlayerAllianceStateBJ( Player(PLAYER_NEUTRAL_AGGRESSIVE), udg_AP3_FishingVillage, bj_ALLIANCE_NEUTRAL )
```

四个玩家所有的方遵守它、creep 没有，于是只有 creep 继续弄沉渔村的船 —— 而两次船死是一次
脚本化失败。两个查表现在都走 `jassOwnerOf`，与每个别的 sim→脚本边界所用的同一翻译。
一对 creep 落在 12/12 上，`AllianceTable.get` 对它为 true，于是 "creeps don't fight each other"
不变。`seedFromTeams` 直接跳过槽 12–15：它们不在任何大厅 force 里，而一张有十二个 force 的
地图否则会把 Neutral Hostile 结盟给一个真实方。

**一旦脚本**写过**它，Neutral Passive 也是一行。**
它默认与所有人和平，而 `hostile`/`allied`
过去不问就对它答 "no"。
Founders of the North 把整座城镇放在 Player(15) 上，
守卫和塔都在内，并由脚本武装它：

```
call SetPlayerAllianceBJ(Player($F),ALLIANCE_PASSIVE,false,Player($C))   // 以及反过来
```

于是那些塔站着看一头熊在它们之间揍一个英雄。
脚本写过的那一对（`AllianceTable.passiveWritten`）
现在对一个 Neutral Passive 单位也像对别的单位那样
从矩阵里读；没写过的保留默认值，
因为空矩阵什么都不给，
不然每家商店和每只 critter 都要开战。
同一张地图的 "Gather Pearls" 是一次瞄向
`invulnerable,neutral,structure` 的 Heal 自动施法，
每处礁石被设成 90 % 生命好让它被需要：
`src/sim/world.ts` 的 `friendlyAutocast`
就是把这样一行读成给中立身体的一行。

### 一段过场拿走整个 interface

`ShowInterface(false)` 不只是 letterbox。三个面响应它，而以前只有第一个响应：HUD 的 widget 层
（`GameHud`）、控制台 CHROME（`ui/consoleUi.ts` —— 底带**和**带资源读数与
Quests/Menu/Allies/Chat 按钮的顶条）、以及世界层状态条（浮动生命、魔法和英雄等级徽章，
建在 `RtsController.updateHealthBars`）。三者都由 `MapViewerScene.syncHudVisible` 里同一个
`interfaceShown && userUi` 对驱动。

**第四个面后来加入，而它是玩家会注意到的那个**：右上那摞 —— leaderboard、multiboard 和倒计时
窗口（`updateScriptUi`）。那些也是 interface，而 WC3 没有记分板挂在过场上方；我们的留着，
于是 Extreme Candy War 的开场在它自己的击杀板下播放。只以 `interfaceShown` 而不是那对为键，
理由与光标和控制台面板相同：`EnableUserUI(false)` 是 blizzard.j 在每次过场 FADE 周围一闪的
瞬时黑场，一块板不该为它闪。

而说话者的半身像会 TALK。`SetCinematicScene` 的最后一个参数是配音的长度 ——
`DoTransmissionBasicsXYBJ` 传的是音效自己的时长 —— 那正是保持模型 "Portrait Talk" clip
多久。HUD 的半身像从选择音效落地起就做这个；过场面板的那个、玩家真正看的那个，从没做过。

### MAP_CONTROL_NEUTRAL 是一个 ALLIANCE，不是盾

`SetPlayerController(p, mapcontrol)` 看起来像大厅设置，而它六个值里五个是。第六个不是：
common.j 的 **NEUTRAL (3)** —— 以及 RESCUABLE (2)，即获救前的中立 —— 意味着那个槽被
*当中立来玩*。

那是一场战役如何把一座村庄停在即将烧它的军队旁边。Rise of the Naga 在三个槽上设它 ——
Fishing Village (2)、Watchers' Trackers (1) 和 Prisoners (9) —— 每一个都是任务需要找到 ALIVE
的一方。忽略它，Illidan（一个真实 computer 槽，站在离村庄运输船 573 单位、带 650 获取范围）
在开场几秒就攻击它，而任务所命名的那些船在玩家还没动之前就开始死。本章任何地方都没有
同盟行点名他，所以 controller 是唯一挡着他的东西。

**但它不是一个让玩家不可攻击的 flag**，同一张地图证明了它。它的 Wildkin 过场刻意把一个
中立控制的玩家设到一个 computer 上：

```
call SetPlayerAllianceStateBJ( udg_AP2_Trackers, udg_AP6_Wildkin, bj_ALLIANCE_UNALLIED )
call SetPlayerAllianceStateBJ( udg_AP6_Wildkin, udg_AP2_Trackers, bj_ALLIANCE_UNALLIED )
```

—— 两个方向、刻意地，好让一个 Berserk Wildkin 在镜头上撕一个 Watchers' Archer；
场景随后写回 `bj_ALLIANCE_NEUTRAL` 叫停它。对着一个 flag，那四行是惰性的、而这个镜头所
拍的那场架永不发生。

于是按游戏授予它的方式授予。`bj_ALLIANCE_NEUTRAL` 精确是"清掉盟友设置，然后设
`ALLIANCE_PASSIVE`"（Blizzard.j 的 `SetPlayerAllianceStateBJ`），而一个中立 controller
是那个、MUTUALLY、与每个别的槽 —— 十二个玩家加 12（Neutral Hostile，其 creep 否则会弄沉
同样的船）和 15。Illidan 从 `config()` 起仍忽略村庄，地图自己后来的同盟调用为它们点名的对
覆盖它，而一次 ORDERED 攻击照旧落地（港口段落把它那些 Naga 指向正是那些船）。
`RtsController.setPlayerNeutral`；`SimWorld.neutralPlayers` 作为 SELECTION CIRCLE 所读的东西
存活，因为一个中立玩家的单位圈黄色。

### RemoveUnit 把一个单位从每个组里取走

WC3 划了一条朴素 `Set<handle>` 划不出的线。一个 DIES 的单位留在它曾所在的组里
（这就是为什么那么多 GUI 代码 filter 在 `IsUnitAliveBJ` 上）；一个被 REMOVED 的单位从世界
消失、因而也从组里消失 —— 没有 widget 留下可容纳它。

Rise of the Naga 拒绝没有它就结束。它的胜利是

```
if ( CountUnitsInGroup(udg_NagaVictoryGroup) <= 0 ) then …
```

架在一个 init 时从 rect 里每个 Naga 填满的组上 —— 而紧接着的 init trigger、难度那一遍，
对站在同一 rect 里的额外 hard-mode Naga 调用 `RemoveUnit`。于是在 Normal 上这个组起步带
两个永不能死的成员，杀掉地图上每个 Naga 后计数留在 2、这一章根本不结束。
`natives/groups.ts` 的 `liveMembers` 把它们剪掉 —— 永久地，因为 handle 永不回来 ——
而 `RemoveUnit` 把这个事实记在 handle 上（`JassUnit.removed`）。

### 一段过场等的是那句真正 START

`TriggerWaitForSound` 从 SCRIPT 调用 `StartSound` 的那一刻量起它的等待。声音在这里不是
瞬时的：片段得从归档读出并解码，一个采样才能被调度，而一段首次播放的几秒战役 mp3 不免费。
于是每次等待都比语音早那么多结束 —— 而由于一段过场是它们串成的链，误差落在下一行上，
那正是玩家听见的"两个人同时说话"。

`SoundObj.pending` 就是那段空隙：`StartSound` 与第一个采样之间为 true，音频层在到达时
重新印 `startedAt`（`playScript` 的 `onStart`）。等待一帧一帧 poll 直到那句开始，然后等完
余下部分 —— 有上限，且在根本没有东西要播时完全跳过（无引擎、无文件、音频静音），
因为为一段没人加载的片段 poll 会挂死过场而不是给它排节奏。

### 一段过场跑在 SIM 的时钟上，不是渲染器的

面板倒数的每个数都是地图以与其 `TriggerSleepAction` 相同的秒写下的。
`SetCinematicScene` 的 `sceneDuration` 决定一行字幕何时撤下；脚本自己的 sleep 决定下一行
何时到达。这两个钟必须是同一个钟 —— 而渲染钟不是。

`advanceSim` 每帧至多 step `MAX_STEPS_PER_FRAME`（十二分之一秒）并**丢掉余数**，
于是在任何跑得长的帧上游戏时间落后墙钟且永不追上。按墙钟老化，每行字幕都早退：
在 swiftshader 装置上（3 fps，游戏时间约慢 4×）Maiev 的九秒一行两秒就没了，
而过场中途哪怕一次短暂下探都会被读成句子说到一半被切。面板现在被交给 sim 那一帧
实际 step 的游戏秒（`MapViewerScene.simAdvanced`），这也意味着暂停的游戏暂停过场，
像 WC3 那样。

在本章开场量过，每行现在都按脚本自己的算术到达 —— Maiev 第一句到 Watcher 之间
0.5 + 6.0 + 0.5 秒，Watcher 到下一句 1.33 秒（那是个 `WaitForSoundBJ`，1.33 秒就是片段），
之后 7.1 秒镜头活 —— 而最后一个场景恰好在其 `sceneDuration` 撤下。

### 光标随 interface 一起走

WC3 在 letterbox 下不画鼠标光标。`ShowInterface(false)` 把控制台、状态条和指针一起带走
—— 屏幕上没有剩下可指的东西。只以 letterbox 为键，而不是 `EnableUserUI`，后者是 blizzard.j
在每次过场淡入淡出周围关掉又打开的、否则会让光标在过场中途闪回来。

### `ResetToGameCamera` 交还玩家 OWN 的缩放

`CinematicModeExBJ(false)` 不碰镜头 —— 地图自己交还它，而每章的清理在恢复它保存的位置之后
用 `ResetToGameCamera` 做。"The game camera" 不是常量：它的距离是玩家最后缩到的地方。
我们用 melee 起始距离回答，于是游戏里每段过场都悄悄拿走了玩家的缩放。
`MapViewerScene.playerDistance` 只由滚轮（和对局开场取景）写，绝不被脚本的 tween 写，
于是一段花四十秒在六个 camera setup 间推拉的场景仍返回到玩家当时所在的缩放。

### ESC 跳过过场，而由地图决定那意味着什么

`EVENT_PLAYER_END_CINEMATIC`（`ConvertPlayerEvent(17)`）。引擎为本地玩家抛它、到此为止；
跳本身由每个战役章节详详细细写出。NightElfX01：

```
call DisableTrigger( gg_trg_Intro_Skipped )
call TriggerRegisterPlayerEventEndCinematic( gg_trg_Intro_Skipped, Player(0) )
```

创建时 **disabled**，由 intro trigger 在自己的注释处启用 —— `// CINEMATIC BEGINS -
Cinematic Can Now Be Skipped` —— 并由清理再次禁用，于是地图拥有 ESC 做任何事的窗口。
它的 action 随后淡出、跑清理 trigger、离开过场模式并启动玩法 trigger；它第一行是
`DisableTrigger( GetTriggeringTrigger() )`，于是淡出期间第二次点不能把拆解跑两遍。
`Interpreter.firePlayerEvent` 匹配注册的玩家与 event enum，而 `fireTrigger` 已尊重 `enabled`。

抛出者是 `render/mapViewer.ts`，门控在 **`ShowInterface(false)`** —— 过场模式是
`CinematicModeBJ` 关掉的东西，而 letterbox 是它看起来的样子。在它之外 ESC 保留它平常的
工作（HUD 的 `cancel`），而两者永不同时应一次按键，因为 HUD 的按键 handler 在控制台隐藏时
退下。`pnpm jass:test` 钉住匹配规则（`tools/tests/jass-cinematic-test.cjs`，它也钉住上面的音效等待）。

### 三个 bug，而只有实时跑能找到其中两个

- **每个 `mapcontrol` index 都差一** —— 一个*不同*子系统里 23 个里程碑老的 bug。
  common.j 说 `MAP_CONTROL_USER = ConvertMapControl(0)`；我们把 human 在大厅交接里存成 **1**
  （`config()` 早已设对；`applyLobby` 覆盖它）。于是 `GetPlayersByMapControl(MAP_CONTROL_USER)`
  建了一个**空 force**，语料里每个 GUI "for each user player" 循环 —— 最常见的形状之一 ——
  悄悄什么都不做。Monolith 把整个开场包在其中一个里，它就是这样终于浮出来的。§7.24 钉住它。
- **一个镜头角必须沿 SHORTEST ARC 混合。** Monolith 的镜头存 `ANGLE_OF_ATTACK = 320.8`，
  而游戏镜头的是 `-54.4` —— 同一个倾角，写成差 375°。混合原始数字让镜头在六秒里扫
  `320.8 → 238 → 159 → 75 → -44.9`：它俯仰穿过地平线、完全**倒过来**、再回来，
  而地图以为它要的是 15° 的轻推。**每个 headless 检查都过了**，因为两个端点都对 ——
  要一段实时的 `s.pitch` 时间序列才看得见。（`FIELD_OF_VIEW` 刻意不是圆周的：
  一个透镜角是量值，不是方位。）
- **letterbox 在地图 init 时不淡入。** `CinematicModeExBJ` 以
  `if (not bj_gameStarted) then set interfaceFadeTime = 0` 开头 —— 于是一段在游戏开始之前
  就启动的过场（Monolith 的）第一帧就*有*它的黑边。到头来不是 bug，但在源码解释之前看着像。

验证（`pnpm jass:test` §7.24）—— 经**真实** blizzard.j BJ 驱动的 24 项检查
（`CinematicModeBJ`、`CinematicFadeBJ`、`CameraSetupApplyForPlayer`、
`TransmissionFromUnitWithNameBJ`、`PingMinimapLocForForceEx`）对着**真实** `ScriptCamera`，
含一道永久门：**没有 `…BJ` 被注册成 native**（那个把 alliance 面藏到 7.22 的 shadowing bug）
和上面的 shortest-arc 门。一次 transmission 的时长是*派生*而非断言的：
`bj_NOTHING_SOUND_DURATION`（5 秒，给 null 音效）+ 地图的 10 秒 = 15 秒，
而半身像多挂 `bj_TRANSMISSION_PORT_HANGTIME`（1.5 秒）。

**实时**验证：`(4)Monolith` 自己的开场过场端到端播放 —— letterbox 进、镜头落在它自己的
`gg_cam_Monolith_Intro_Shot`、六秒淡黑之下六秒漂移归位，然后把游戏完整交还（HUD、镜头、
雾、昼夜钟）。`(4)WarChasers` 的 Soul Keeper 在游戏自己的 frame 里带动态半身像 transmit、
名字用他的玩家颜色、字幕在下面 —— 而它自己的 "Snap Camera to Player" trigger 在镜头之间
把镜头重新锁在英雄上，那是地图完全按所写的行为。ping 在小地图上脉动（截图）。

**未建模：** `UnitAddIndicator`（一次 transmission 的说话者上方白色闪光）、`SetCinematicCamera`
（一条写在 `.mdx` 里的镜头路径 —— 没有捆绑地图用）、cine filter 的**贴图**（语料里每次 fade
都是 `White_mask`/`Black_mask`，即一个平色；像 `SpecialPowMask` 那样有形状的遮罩降级成那个颜色）、
`SetCineFilterStartUV`/`EndUV`（滚动的滤镜）、以及**游戏速度倍率** —— `SetGameSpeed`
被记录并读回（过场模式所需的全部）但不被应用，因为 WC3 的五档速度是引擎常量、不在我们
有的任何数据文件里，而猜一个正是 `AGENTS.md` 所禁止的。

## 自定义地图的世界必须在脚本运行前存在（7.25 —— done, live）

三个 bug，从通过真实大厅玩 **(4)WarChasers** 报出：*两条音轨同时响*；*镜头不在我的 wisp 上、
坐在一个奇怪角度且不能平移*；*选英雄在我的英雄出生点刷出两个 ENEMY 英雄*。三个里两个
**同一个根**。二分（从 diff 证明而非目视 —— `src/audio/sounds.ts` 和 `src/jass/interpreter.ts`
在 9462dc1 与 cf638d4 逐字节相同，`startCustom` 顺序也一样，而 `src/jass/natives/camera.ts`
是 cf638d4 里的**新文件**）：

| 症状 | 7.24 里新的？ | 根 |
|---|---|---|
| 两条音轨 | **否** —— 7.20 | 音乐频道在 mp3 解码*之后*才认领 |
| 镜头错 / 不可平移 | **是** —— 但只是 *revealer* | 7.24 让镜头 native 成真；它们随后骑了一个绑到空的 handle |
| 两个敌方英雄 | **否** —— 更早 | enter-region 基线从一个空世界播种 |

### 共同的根：`startCustom` 在世界存在之前跑了脚本

WC3 的 `main()` 在 `InitCustomTriggers()` **之前**调用 `CreateAllUnits()`。7.3 为 melee 把它
写进规则 —— `startMelee` 在跑脚本之前先播种 `.doo` 单位并 `await waitForMapUnits()` 全部进 sim，
因为否则 `MeleeFindNearestMine` 找不到矿。**`startCustom` 从没得到同样待遇**：它先跑地图脚本、
之后才启用播种。于是脚本对着一个空世界说话，两件事从中掉出来：

- **每个 `gg_unit_*` handle 绑到空。** `CreateAllUnits` 内部的 `CreateUnit` 只*记录*它的行
  （单位已在地图上、被 `.doo` 收养）并把 handle 绑到站在 (x, y) 的单位 —— 可当时哪儿都还没有
  东西站着，于是 `findPlacedUnit` 返回 −1。**WarChasers 上 321 个 handle**，含全部四个选择器
  wisp。地图接着让镜头 *ride* 其中一个 ——
  `SetCameraTargetControllerNoZForPlayer(Player(0), gg_unit_ewsp_0006, …)` —— 并 `RemoveUnit`
  掉没人玩的槽的 wisp。两者都落在地上。没有单位可骑，镜头被留给 `Snap Camera to Player`
  trigger，它每 2 秒重新应用 `gg_cam_CamStart1` —— 于是一台钉在固定点 (−7718, −9039) 的镜头，
  任何平移后约 1.5 秒就被拽回去。*地图确实打算锁镜头*（它也发
  `Player{1,2,6,7} Disallow MouseWheel`）；bug 是它被锁到一个**点**而不是**玩家的单位**。
- **enter-region 基线从空里播种。** 一个在 trigger 注册时已在 rect 内的单位必须永不触发它
  —— 在 WC3 里它*不能*，因为它先存在。我们的随后流式进来，于是每个站在被监视 rect 里的
  预置单位在第一次泵时都算作 **ENTERING** 它。在 WarChasers 上这不是观感：每个英雄基座都
  是一个 rect，持有一个 **Circle of Power (`ncp2`) 和该英雄的展示雕像**，两者都是
  **Neutral Passive（玩家 15）** —— 而 Robo-X 基座的 trigger **不带 `== 'ewsp'` 条件**
  （地图自己的怪癖；另外七个有）。于是两者都跑了它：
  `CreateNUnitsAtLoc(1, 'OC10', GetOwningPlayer(GetEnteringUnit()), …)` 两次，
  进入单位的 owner 是 **15**。两个 Neutral-Passive Robo-X 英雄，在 `gg_rct_Start2` ——
  玩家共享的英雄出生点。恰好两个、恰好那里。玩家只在自己的英雄到达时*看见*它们。

**修复**（`src/render/mapViewer.ts` 的 `startCustom`）：`enableSeeding()` →
`await waitForMapUnits()` → *然后* `runMapScript`。`startMelee` 从 7.3 起就有的同样三行。

### 音乐频道没有仲裁者（`src/audio/sounds.ts`）

WC3 恰好有**一条**音乐频道，而每个音乐 native 都是一次认领它的出价。我们的只在 mp3 解码
完成时认领：`startMusicTrack` 停掉 `this.music`（那一刻仍是 `null`）然后在 `.then` 上
`src.start()`。于是一次解码窗口里的两次 start 都抵达扬声器，而没有什么握着第一个的 node
再去停它 —— 它孤零零播到结束、在第二条底下。WarChasers 正是那样开场：

```
main():                     call SetMapMusic( "Music", true, 0 )      // the race playlist
Trig_Initialize_WarChasers: call PlayMusicBJ( gg_snd_Undead2 )        // …~1 ms later, still decoding
```

**修复：** 一个 **generation token**。`claimMusicChannel()` 静音在位者并**同步**递增 `musicGen`；
一次落在陈旧 token 上的解码被丢弃而不是播放。`stopMusic` 和 `playThematicMusic` 也认领它。
（同一个问题问到镜头已有答案：`ScriptCamera` 是单一写者、最后调用者赢 —— 一次显式 pan
丢掉被跟随的单位，`setTargetUnit` 丢掉在途的 pan。）

### 大厅无权给一张自定义地图重新分队（Theme A）

我们的大厅默认每个槽 `team = slot.id + 1` —— 自己的队伍 —— 而 `Runtime.applyLobby` 把那个
盖在 `config()` 已决定的东西上。在 WarChasers 上，其 `InitCustomTeams` 把玩家
**0/1/5/6 结盟在 team 0**，这让三个合作队友变成**敌人**、他们的单位变成敌对的。
权威在地图里，而 w3i 把话说明：flag **`0x0040` "use custom forces"**（WarChasers 设了，
Echo Isles 或任何 melee 地图**没**设）加上它的 **FORCE** 记录 —— force 0 = 玩家 0/1/5/6、
force 1 = 玩家 11 —— 正是 `InitCustomTeams` 所重述的。所以 `parseMapInfo` 现在在该 flag
设上时从地图的 force 推导 `PlayerSlot.team`，大厅默认取它（并在 `0x0020`
"fixed player settings" 下把种族/队伍灰掉，WarChasers 也设了这个）。没有该 flag ——
即每张 melee 地图 —— 地图对队伍什么都没说，于是 **melee 不受此影响**：那里的队伍由大厅发。
（大厅发的东西此后变了：一张 melee 地图现在让每个座位开在 Random 上、按槽序分成两队
—— `src/ui/lobby.ts` 里的 `meleeSeat` —— 而不是每队一个座位。）

Theme A 的其余部分回来是**干净**的：把 `src/` 里每个硬编码 common.j index 对着
`Scripts\common.j` 审计，发现 `mapcontrol`（7.24 修好）是唯一错的一个。
`tools/tests/jass-corpus-test.cjs` 里的 **7.25 enum-index 门**现在从 common.j 重新推导全部，
使它们不能再漂移 —— 而因为我们的常量是*按 common.j 的名字命名*的
（`EVENT_UNIT_DEATH = 53`），它自动捡到新的。

验证（`pnpm jass:test` §7.25）：418 个 common.j 常量解析为 oracle；40 个同名常量加
`MAP_CONTROL` / `CAMERA_FIELD` / `JassFogState` / `AllianceType` 表全部匹配；一个站在 rect
里的单位从不触发它的 enter trigger，而一个穿进去的带正确 `GetEnteringUnit` 恰好触发一次。
在 WarChasers 上**实时**验证：`camTarget == wispAt` 精确到单位（镜头骑选择器 wisp、
然后是玩家选的英雄）；**一条**可听音乐轨而原来两条（从实时 `AudioBufferSourceNode` 数出，
不是靠我们自己的记账）；**零**个 Neutral-Passive 英雄而原来两个；四个 wisp 在地图自己的
队伍上共盟。Echo Isles：town hall + 5 工人、500/150、队伍不变。

## 还没做完（后续任务 —— 让这份清单保持诚实）

- ~~一个预置的 CUSTOM 类型单位被播种在其 BASE 类型 id 下~~ —— **已修**（468192d0，
  `render/mapViewer.ts` 里的 `repairCustomRowIds`）：mdx-m3-viewer 通过克隆 base 行声明一个
  w3u 对象，而 `unitid` 不是一个 modification 字段，于是克隆继续答 base 的 rawcode；
  修复在任何东西被收养之前把每行的 identity 列写回它被归档在的那个 key。2026-12-06
  在 WarChasers 上重新实时核对：`OC10` 雕像按 `OC10` 播种、带自己的 775 点生命
  （地图上没剩 `Otch`），且**全部 62 个 `gg_unit_*` handle 绑定** —— 321 → 57 → 0。
- **自定义技能的 *行为*** —— 对象数据现在给一个自定义技能它的真实数字，但只有 base `code`
  在 `KNOWN_ABILITIES`（src/data/abilities.ts）里的技能才真的*做*什么；一个未知 base code
  作为数据加载但保持被动/不可施放（优雅，但惰性）。
- **事件：** common.j 的单位事件没有一个是还没抛的。最后一个是
  `EVENT_(PLAYER_)UNIT_UPGRADE_*`（29–31 / 66–68，一座建筑的 tier 升级）：在 sim 里像研究
  一样排队、取消和落地（`noteUpgrade`，FINISH 在 morph 之后好让 `GetUnitTypeId` 已读到 Keep），
  以建筑作 `GetTriggerUnit` —— common.j 不为它们声明别的响应
  （`tools/tests/jass-upgrade-event-test.cjs`）。真实客户端对一座 MID-upgrade 建筑报哪个类型未验证；
  我们报它仍有的那个。*（`..._RESEARCH_*` —— issue #242；`_SUMMON` 和
  `_SELL`/`_SELL_ITEM` 会抛；`..._SELECTED`/`_DESELECTED` —— 7.28；
  `EVENT_PLAYER_STATE_LIMIT` —— 7.2i。）*
- **按需补 native** —— 用 `pnpm jass:coverage` 给剩下的排优先级，并见上面关于它数字的说明
  （它是下限：一张地图经 BJ 到达的任何东西都被少算）。
- ~~7.23 天气环境音床~~ —— **会播**（`MapViewerScene.syncWeatherBeds`）：一个 enabled 且
  rect 含镜头焦点的效果通过其 `AmbientSound` 行（"AmbientSoundRain" → RainAmbience.wav、
  "AmbientSoundTestWind" → WindLoopStereo.wav）在 AMBIENT volume group 里发声，
  循环且不定位（行不带 WANT3D）。把它绑到 rect 是 OURS —— 我们没有任何资料说真实客户端
  何时启动和停止它。Live 于 Monsoon：雨的循环在播，`EnableWeatherEffect(…, false)` 停它、
  把风暴再打开又重启它。
- **7.21 倒计时格式仍未 ground-truth** —— 一小时内 M:SS / 超过用 HH:MM:SS 是从
  `Game.dll` 字符串转储*推断*的，不是量出来的。要定下它，从真实客户端读那个钟。

## common.j 声明的每个 native 现在都有答案（issue #313）

`pnpm jass:coverage -- --all` 以前列出 178 个安装自己的 1.30.4 `common.j` 声明、且什么都没
实现的 native。每一个记一次 "not implemented — safe default" 并答 null/0/false，于是没有地图
停下、每张地图静默丢了那次调用所为何来。它们现在有答案了，在其余模块旁边的四个里
（`src/jass/natives/`）：

| module | 它装什么 |
| --- | --- |
| `unitExtras.ts` | 按索引或稀有度的动画、按单位借出的视野、不腐烂的身体、建造/升级进度、警报、白天睡觉者、救援、推进窗口、定时生命、建造命令、"instant" 命令、`CreateUnitByName`、`SetPlayerUnitsOwner`、特殊小地图图标 |
| `pools.ts` | 单位池和物品池（在脚本带 seed 的流上做加权抽取）、`Add/Remove…AllStock` |
| `abilityInfo.ts` | 按对象 id 的技能美术与音效、`AddSpellEffectById…`、一个按钮另两个表面的 tooltip/图标/卡片位置、一个物品自己的文字与图标、`BlzDecPlayerTechResearched` |
| `gameExtras.ts` | `SetTerrainPathable`、一个 region 的格子、`SetDoodadAnimation`、三个 `Enable…Select`、`ForceUIKey`/`ForceUICancel`、`Cheat`、`DoNotSaveReplay`、税、分数、trackable，以及设置和引擎内部 native |

……外加随之而来的事件：`EVENT_PLAYER_UNIT_DECAY`、`EVENT_PLAYER_UNIT_RESCUED`
（带 `GetRescuer`）、`EVENT_PLAYER_ALLIANCE_CHANGED`（由 `SetPlayerAlliance` 在一次改变设置
的写上抛出 —— Blizzard.j 的 melee 库为每个玩家注册它并从它重新检查胜利者）
和 `TriggerRegisterFilterUnitEvent`。

**三种，而每种都在注册旁写明。** BEHAVIOUR 是一个改变或读取引擎真的保留着的东西的 native。
STORED 是一个游戏保留、而这里没别的东西消费的设置（生物密度、支持的游戏类型、
一个自定义战役的按钮行）—— 写下并读回，于是设了它、后来问它的脚本得到自己的答案。
NOTHING ON PURPOSE 是暴雪的测试装置（`Automation…`）、天梯（`RequestExtra…Data`、
锦标赛 getter）、lockstep 同步标记（`TriggerSync…`）、以及游戏自己从未完成的 native：
`AbilityId` "always returns zero" 和 `AbilityId2String` "always returns an empty string"
（jassdoc —— 技能 NAMES 从未实现，于是收 `abilityString` 的那五个 native 在真实客户端里
也什么都不做）、`BlzSetItemName` "doesn't work"、`SetUnitFog` "unknown, unused"。
那些被注册成恰好回答游戏所回答的。

安装定下、且容易搞反的事：

- **推进窗口是一个不对称三元组。** Blizzard.j 在 `SetUnitPropWindow` 前把度→弧度、
  在 `GetUnitPropWindow` 后把弧度→度，并把 `GetUnitDefaultPropWindow` 直接透传 ——
  于是默认值已经是 DEGREES（UnitData `propWin`）。一个单位只在它朝向落在其窗口内
  （脚本的、否则它类型的）时行走，并原地转到它落进去为止；
  窗口 0 把它定住，但它照样转身、挥击和施法
  （Hive "Facts Megathread" fact 33；jassdoc 说它不能攻击，那是错的）。
  见 [`turning.md`](turning.md)。
- **`SetUnitCreepGuard(u, true)` 是 Blizzard.j 的 `LockGuardPosition`**，它 "prevents the AI
  from changing the guard position of a unit"（`UI\TriggerStrings.txt`）：单位上一个把它
  挡在 computer 两个队长之外的 flag（`ScriptSeat.heldBy`）。HumanX03 用它锁四个英雄，
  它们根本没有守卫岗。
- **`UnitGenerateAlarms(u, generate)` IS `UnitIgnoreAlarm(u, not generate)`**（Blizzard.j 3570）。
- **`SetPlayerUnitsOwner` 的第二个参数是一个 INTEGER** 玩家 index，不是一个 player handle。
- **`BlzUnitCancelTimedLife` 杀死单位** —— "Removes a unit's timed life, therefore killing
  it. Does nothing when used on a regular unit"（jassdoc）。
- **救援是一个 EVENT。** 引擎的全部份额就是当救援者之一的单位靠近时抛
  `EVENT_PLAYER_UNIT_RESCUED`；改 owner、音效和 ping 是 Blizzard.j 的（`RescueUnitBJ`）。
  默认范围不在任何数据文件里 —— 384 是 World Editor 为 "Set Rescue Range" 提供的值
  （`UI\TriggerData.txt`），那是安装里最接近的东西。

其中四个是 SCREEN 的，且各有一个落地处：

- **`DisplayLoadDialog`** 打开已在 Load Game 面上的 F10 菜单（`EscMenu.showLoad`）——
  正是 Blizzard.j 的失败对话框为其 Load 按钮所调用的。在 Load Game 本来灰掉的地方
  （无存档 store、多人、一个 replay 窗口）什么也不发生："Singleplayer only"（jassdoc）。
- **`DisableRestartMission`** 把 End Game 面板的 **Restart Mission** 灰掉 —— 于是它现在是
  一个 LIVE 按钮，以前它永久灰着：在单人下它经失败对话框的 Restart 所用的同一道门
  （`RestartGame`）从头再玩这张地图。"This button is only enabled in singleplayer"
  （jassdoc），且在一个 replay 里从不。它立刻重启：FDF 为 Exit Program 发一个确认面板、
  不为这个发。
- **`SetPlayerOnScoreScreen(p, false)`** 从分数表里丢掉那个玩家的行。
- **`SetReservedLocalHeroButtons(n)`** 把英雄栏顶部 `n` 个位置留空；英雄保留它们的顺序、
  F 键和点击索引并挂得更低。

以前被列在这里为 NOT behaviour、而现在是的（issue #376）：

- **骨骼 look-at 与 clip 混合。** `SetUnitBlendTime` 设身体的 clip cross-fade
  （viewer 补丁的 `setBlendTime`，否则 UnitUI `blend`），而它也是一根"看"的骨头转得多快
  —— "A unit's blend time determines how quickly the unit's body parts turn to face a
  direction"（`SetUnitBlendTimeBJHint`）。`SetUnitLookAt` 按 jassdoc 的 token 规则挑骨头
  （`game/lookAt.ts`），补丁转动它（`mdx/modelinstance.js` 里的 `ow3AimBone`）：
  把骨头的 forward（+X —— MDX 骨头不带 bind rotation）转到目标原点加偏移的最短旋转，
  叠在动画姿态上、按 blend time 缓动。一个带 look 的实例不共享姿态，正如一个 cross-fading
  的不共享。数值验证：实时量到，Footman 的 `Bone_Head` 指向其目标 0.0013° 以内。
- **事件。** 英雄复活的四个、`EVENT_UNIT_ACQUIRED_TARGET`/`_TARGET_IN_RANGE` 和
  `EVENT_PLAYER_UNIT_DETECTED` 会抛（`SimWorld.unitNews`、`Interpreter.pumpUnitNews`），
  一个 trackable 的 HIT 和 TRACK 也会：点击射线对它的模型（`RtsController.pickModelsAt`），
  在这台机器上为本地玩家、记进 replay（`trk`）。一个隐形的 trackable（`""`）
  没有东西可指、永不被命中 —— 我们的；jassdoc 只说它是隐形的。
- **树目标。** `GetOrderTargetDestructable`/`GetSpellTargetDestructable` 也对一棵 TREE 回答：
  事件带着它的 sim id，引擎把它映回种植它的那条记录。
- **"instant" 命令。** 那个额外的 widget 是唯一一种同时带 target 和一个 item 的 order 的
  ITEM —— replay 协议的 "give item to a unit / drop item on the ground"、
  背包的 `dropitem`：它被放在那个点或交给那个目标。任何别的 order 按它点名的朴素 order 发出。

仍然 NOT behaviour 的，好让没人把 `✓` 误认成它：

- **1.29 鼠标事件** —— 四个 `BlzGetTriggerPlayerMouse…` getter 在一次之外答零。
- **`TriggerExecuteWait`** 像 `TriggerExecute` 那样跑被调者、不停放调用者。
- **`EnableSelect`/`EnableDragSelect` 的 `ui` flag**（画不画指示器）与 `EnablePreSelect`
  未建模；前两个的 `state` 那一半是。
- **一个效果的速度是 MULTIPLIER**（`BlzSetSpecialEffectTimeScale`，以及
  `BlzPlaySpecialEffectWithTimeScale` 设的速度）：1.0 正常、0 把帧把住、负的把 clip
  倒回起点并停在那里。jassdoc 的行文说 100.0 正常；Blizzard.j 的
  `SetUnitTimeScalePercent`（`percent * 0.01`）和每张调用它的地图都说相反 ——
  证据在 `src/render/specialFxClock.ts`。`BlzSetSpecialEffectTime` 是播放头，
  以进入正在播的 clip 的秒数计（Birth 的、经效果的 age），超过其末尾时把在 clip 最后一帧。
  一个被把住或倒放的效果被销毁时以正常速度播它的 Death —— 我们的；没有资料说。
- **特殊小地图图标和一个单位借出的视野是 authority 的**：两者都还不搭 LAN snapshot。

由 `tools/tests/jass-native-gaps-test.cjs`（接线，经 Blizzard.j 自己的 wrapper）和
`tools/tests/sim-native-gaps-test.cjs`（世界随后做什么）钉住。

## 一个裸 `\r` 是行终止符，而地图保护器会写它们

JASS 是面向行的：一条语句在它的行末结束，所以终止符是一个 TOKEN 而不是空白。
三种约定必须各自恰好产生一个，而第三种不是假想 —— 一个地图 PROTECTOR 重新发出它改写过的
脚本，至少有一个写老 Mac 的行尾。一个 stock 安装自己 `Maps\Download` 里十一张地图中四张是
那样：**DotA v6.71b AI 有 93 138 个回车、一个换行都没有**，而 Extreme Candy War 是混合的。

把 `\r` 当空白跳过让这样一个文件变成 ONE logical line，而一个面向行的语法随后什么都产不出。
这次失败里哪儿都没有错误：解析"成功"带零函数零全局、地图加载了、`config` 和 `main`
是 "unknown function"、对局开在一个空世界上。词法器学会第三种终止符时，四张地图从
**0 个函数变成 4022、13 531、1285 和 961** —— 包括 Extreme Candy War，
其整个 AI 子系统（[`candy-war-ai.md`](candy-war-ai.md)）靠读那个脚本的 globals 落座，
因而从未被落座过。

`tools/tests/jass-line-endings-test.cjs` 把同一份程序以三种写法解析、检查 token 计数吻合，
并断言 `Maps\Download` 里每张地图仍解析出至少一个函数 —— 那正是本会抓到它的断言。

## trigger 自己的时间事件随 trigger 结束

`TriggerRegisterTimerEvent` 造一个没人握着 handle 的 timer —— trigger 自己的钟。
一张把技能搭在一次性 trigger 上的地图每施法架一个：DotA 为每个 Tombstone 僵尸造一个
trigger（0.5 秒周期事件）、为每个被 Decay 的英雄造一个（18–27 秒一次性）、为每个投射物，
并在技能结束时销毁 trigger（`DX7`，禁用后六十秒）。`DestroyTrigger` 丢掉 REGISTRATIONS
却留下 timer：每一个继续跑、并在余下对局里重新装弹，而每个 sim step 走过整张列表
（`Interpreter.advanceTime`）。`TimerObj.ownerTrig` 点名这样一个 timer 所属的 trigger；
`Runtime.dropOwnedTimers` 随它结束它们，而一个一次性 timer 在它触发的瞬间退役，
因为没什么能再启动它。`tools/tests/jass-timer-expiry-test.cjs` 钉住两者。

## Neutral Passive 不是谁的敌人，而一个技能的常驻效果随它离开

DotA 的 Smoke of Deceit（`A206`）需要的两条规则，而两者都与那件物品无关。

**`IsUnitEnemy(u, p)` 对一个 Neutral Passive 单位是 false**，`IsUnitAlly` 是 true，
没有写在任何地方 —— 这正是为什么编辑器的 "belongs to an enemy of" 从不匹配一个 critter
或商店。`isUnitAlly`（`src/game/jassHooks.ts`）对每个中立答 "nobody's ally"，
而烟雾自己 0.1 秒的检查 —— 当 owner 算作敌人的一个英雄或 STRUCTURE 在 875 内时结束它
—— 找到了基地的商店，每一个都是 Neutral Passive structure，于是在物品使用后十分之一秒
就把 buff 剥掉。一对 SCRIPT 自己写下的仍从矩阵读（`AllianceTable.passiveWritten`）；
Neutral Hostile、Victim 和 Extra 不变。

**一个永久隐身随持有它的技能离开。** 烟雾是 `UnitAddAbility(u, 'A20L')`（一个 `Apiv` 行），
旁边是一个禁用 Spell Book，其唯一技能是对自己 +15 % 的 Slow Aura（`A20O`，buff `B0E2`
—— Status 行上的图标），而它以 `UnitRemoveAbility` 结束。`SimWorld.removeAbility` 丢掉
技能却留下隐身 buff，于是一旦第一个修复让烟雾持续，它的结束就会让那个单位在对局余下
时间里隐身。

## 一个 trigger 在一次死亡或一次施法里能做什么

Founders of the North 倚赖的三条规则（`tools/tests/sim-dead-unit-test.cjs`）：

- **SPELL_EFFECT 在效果**之前**被听见**（`SimWorld.announceEffect`，盖在 `castNoted` 上）。
  被 handler 杀掉、移除或**隐藏**的施法者什么都放不出；
  被给了另一条命令的仍放得出，除非该法术是 channel。
  隐藏那一半是从地图推断的（它的 Dismount 是一个 Summon Bear，
  其 trigger 自己放好马、再藏起骑手），未在真实客户端上量过。
- **对一具死单位 `RemoveUnit` 连它的身体一起拿走**（`SimWorld.removeBody`）：
  尸体、还在倒下的模型、一个死英雄在祭坛上的位置。
  它的死亡叫声也听不到：一整步的叫声等着地图的死亡 trigger
  （`RtsController.playDeathCries`）。
- **`UnitApplyTimedLife` 的条**只显示在它自己一方单位的信息面板上
  （一位用户对原版的报告、未实测：婚礼宾客是 Neutral Passive、不显示）。
- **对一个死单位 `GetUnitState`** 答它死时带着的蓝、最大蓝和最大生命，
  直到它的身体离开对局（`SimWorld.deadPools`）；它的生命是 0。
- **一次对着 null 或已移除 location 的点命令不是命令**：
  `IssuePointOrderLoc`、`IssuePointOrderByIdLoc`
  和两个 `Group` 孪生答 false。
  读成 (0, 0) 时，Founders of the North 对城镇居民的重排
  把两城之间的每个人都开向了地图正中。
  由那个脚本推断，未实测。
  它们的 `GetLocationX/Y` 仍答 0。
