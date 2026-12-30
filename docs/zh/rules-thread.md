# 规则放在自己的线程上

[English](../rules-thread.md) | 简体中文

一局一个人玩的对局里，规则（sim、地图脚本、电脑、迷雾、寻路搜索）
可以跑在页面旁边的一个线程上，页面此后只管画和听。
一场大战斗的一步要花好几毫秒，
而在页面自己的线程上，它们每一个都是一帧迟到。

**它是自己和自己打的一局 LAN 游戏。** 那个线程无头地跑真正的
`MapViewerScene`、作为 **HOST**，上面没人玩：
它自己的座位是观战者的（`observerBase`）。
页面是这个主机唯一的 **CLIENT**，
用 `postMessage` 代替 socket。
于是命令、快照、迷雾与平滑在这里没有一样是新的，
一个 LAN 客户端不该知道的事，页面也不知道。
`docs/multiplayer.md` 是这一切的参考；
本文只写不同的地方。

| 文件 | 是什么 |
|---|---|
| `src/rules/rulesThread.ts` | 页面那端：起 worker、当线路、`ask` 它 |
| `src/rules/rules.worker.ts`、`hosted.ts` | 线程那端：挂载安装、主持对局 |
| `src/rules/noPage.ts` | 引擎在那里要的那一点点"页面"（`window`、`document`、计时器） |
| `src/rules/messages.ts` | 跨过去的一切 |
| `src/rules/screenRelay.ts` | 地图脚本对屏幕做的事，在那边记下、在这边做 |
| `main.ts` 的 `rulesStayBecause` | 哪些对局这么干 |

## 什么时候用它

一个人单独玩，任意 melee 或自定义地图（JASS 或 Lua），
至少 4 核、8 GB 和 64 位浏览器引擎，且不在手机上。
其余一切（LAN、战役章节、被观战的对局、
回放、加载的存档、一次 `?dev` boot）
仍像从前那样把规则留在页面上。
`?rules=page` 和 `?rules=thread` 直接点名；
`thread` 不会把战役或被观战的对局搬走。
线程起不来时，对局在页面上打。

## 自定义地图的屏幕

两端用同一个种子跑地图的 `config()` 和 `main()`，
于是两者起步时有同样的特效、音乐、board、frame 和 handle。
此后只有线程那边的脚本被泵，
而三样东西把它对一个没有的屏幕所做的事带过去：

- **Hook。** 脚本经一张表（`EngineHooks`，jass/runtime.ts）够到引擎。
  `SCREEN_HOOKS` 点名那些画、发声或移动镜头的：
  每次调用在线程上被记下（`ScreenRecorder`）、
  再在页面上按顺序重做（`ScreenPlayer`），
  与同一步的快照并排。
  `RULES_HOOKS` 点名那些写世界的，由快照带来。
  **一个新的、会起作用的 hook 必须进这两者之一**，
  否则 `tools/tests/rules-relay-test.cjs` 会失败。
- **脚本不经 hook 写的那些表**
  （飘字、quest、trackable、它显示的资源）
  在变化时整张传过去。
- **Board、frame 和 dialog** 走它们给 LAN 玩家走的那条路
  （docs/multiplayer.md "The map's screen"）。
  一个被脚本又撤掉的 dialog 是单独一条消息（`DialogMessage.gone`）。

玩家对脚本做的事经 `rulesAsked` 反方向过去：
按键、方向键、trackable、选择、镜头和窗口大小。
坑，每一个都遇到过：

- **两端各自给造出来的东西编号。** 一个在 `main()` 之后造的 effect
  在那边有一个 id、在这边有另一个，
  于是页面留一张表（`idOf`）。可破坏物取线程的 id。
- **一个看不见的单位在这里没有身体。**
  它的样子（缩放、染色、高度）被留着、
  回来时再放上去；一段 clip 等身体、且只播一次。
- **镜头上有两只手。** 页面对它的镜头所说的话，
  只在它执行完脚本对镜头的最后一次移动之后才算数
  （`ScreenRecorder.newer`），否则两者互相追。
- **sim 听到的和看到的需要一条通道。**
  页面自己的 sim 不步进，
  于是一个被页面从它身上抽干的事件队列永远为空：
  打击、枪声、砍伐、一棵树的摇晃、一个符文的光、
  Mirror Image 的导弹和迟到的拒绝，
  都这样丢过，在这里、以及在一个 LAN 客户端上。
  规则那侧把每个 `sim.drain*` 队列
  （`takeNoises`、`drainSimFx`）抽进 `FxSnapshot`，
  页面播收到的东西（`playNoises`、`drainFx*`）。
  一个新队列需要在那里有通道
  （`emptyFx`/`addFx`，以及 `matchLink.ts` 里的迷雾过滤器），
  否则屏幕前没人拿到它。
  只有**所有者**被告知的
  （一次警报、"Job's done."、研究、一座建筑的升级、
  一个单位的 "ready" 语音）走另一条通道，
  `WireNotices`（`drainNoticesForWire` → `receiveNotices`）。
  一条通知不能从一条已变的记录上读出来：
  "upgrade complete" 曾从 `drainMorphs` 读，
  "ready" 从 `drainTrained` 读，
  两者在页面上都是空的，于是从来没人听见。
- **页面预测的，一份更旧的载荷会撤销。**
  页面立刻在自己的记录上跑一次点击，
  而一份在线程听到之前就造好的载荷还在路上：
  照它来的样子写进去，会把改动撤回去、
  下一份又把它做一遍
  （一面集结点旗跳了、一个训练中的单位闪了、
  一个学到的技能又没学了）。
  [`src/game/predictions.ts`](../../src/game/predictions.ts)
  盯着每条命令，
  一份还没把它算进去的载荷（`WorldSnapshot.ack`）
  在写入**之前**被补上它改过的东西。
  它的两张表把载荷带的每个字段归好类：
  `held`（玩家自己的选择，保留）
  或 `rules`（一具身体、一处伤：绝不猜，
  于是页面的猜测被立刻撤回）。
  一个新字段在被归类之前编译不过，
  而 `sim-predictions-test.cjs` 从源码里读出命令清单。
  一个 LAN 客户端也一样。
- **脚本会等声音。** 线程的 board 是聋的、
  但按文件自己的头里的时长保持时间
  （`src/audio/soundLength.ts`）。
- **线程不解码没人看的图。**
  Legion TD 曾为一张小地图图片多花 26 s 加载。

没有带过来的：脚本改动游戏**自己的** frame 时，
那个 frame 的尺寸和文字。
一张 `main()` 依赖种子之外东西的地图会把两端分开。

## 那道检查

`tools/tests/page-reach-test.cjs`
（`pnpm test page-reach`，四秒，不需要游戏文件）
去问 TypeScript 编译器页面缺了什么，
好让一个缺口是被测试抓住、
而不是等玩的时候才被注意到。它在以下情况失败：

- 屏幕读的一个**单位字段**没有任何载荷写它，
  无论直接写还是经向 sim 提出的一个问题
  （`weaponVs`、`itemsLockedFor`），
  单位携带的那些记录同理；
- sim 的一个（`drain…`）**队列**没有路由，
  或一条载荷通道一端从不填、另一端从不取；
- 在一个客户端永远够不到的代码里
  （`if (frozenClient) return` 之下）
  造出的一个**声音或一张图**。

每一条都靠把它送过去来回答，
或靠测试的表里一行说明为什么页面反正有它：
它的 TYPE 就说明了、它以另一个名字跨过去、
只有规则会问、或页面只是太乐意而规则用同一行拒绝。
一行不再被需要时也会失败。
页面上没人读的字段不需要一行。
它看不见的是跨过去的值**对不对**：
`sim-snapshot-test`、`sim-wire-test` 和 `sim-apply-test` 钉住那个。

写下它时它找出来的，如今已全部讲清：
守卫悄无声息地插下；一本用掉的 tome 没有爆发；
一个被击晕或沉默的英雄，按钮和口袋看着还活着；
脚本的 `UnitApplyTimedLife` 没有计时条；
一个被清空的 Haunted 或 Entangled Gold Mine
在本该塌掉的地方消失，
而一个被脚本移除的矿在本该消失的地方塌掉；
一个法球的空中攻击、以及对一只被网住的飞行单位的一击，
在点击处被拒绝
（**一个被页面拒绝的命令永不被发出**，
于是那里一个错的字段会拦住玩家，
而不只是画错）；脚本的 Locust 和 `UnitAddType`；
spellbook 的法术出现在卡自己身上；
还没上货的架子上写着 "Coming soon"；
一只钻地的 Fiend 的 Move 按钮；
以及 dev drawer 的 Show Pathing。

## 与一局 LAN 游戏不同之处

`RtsController.alone` 在两端都为真，
而 `MapViewerScene.rules`（页面）或
`rulesHere`（线程）说明这端是哪一端。

- **只有一名玩家能做的事被询问。**
  作弊、游戏速度、dev 面板的单位、同盟、
  资源和 dialog 的回答经 `RulesPort.ask` 到 `rulesAsked`。
  一个开关式的作弊也在页面上被拨动，
  因为面板要立刻拿回它的状态；效果只归线程。
- **一次暂停就是一次停下。**
  页面在它被暂停或看不见时告诉线程 hold
  （`syncRules`），单人一直如此。
- **一帧里好几步**（Sim Speed）
  只发一份快照、最后那份（`MatchLink.hold`）。
- **对局结束不关线路**，
  于是 Continue Game 接着那局真实对局走。
- **回放**记在线程上，
  就像由玩家自己的机器记的那样，
  在对局关闭时交出来（`endOnThread`、`keepThreadReplay`）。
  播放在页面里，
  而它的状态检查正是"线程打的是页面本会打的那局"的证明。
- **存档**写在线程上，
  controller 假扮成那名玩家（`RtsController.asPlayer`），
  页面补上只有它的屏幕知道的东西：镜头、音乐、混音器。
  一份加载的存档在页面里打。
- **对局日志**留在线程上、经页面写出，
  门到磁盘的是页面。
- **线程什么都不画**，
  于是它的镜头什么都不看（`updateCamera`）：
  被 cull 的身体不算骨架。
  规则里没有任何东西可以读一副骨架。
- **一个死掉的线程什么都不说。**
  页面每秒问它一次，
  `RULES_SILENCE`（15）次没有回答之后
  用游戏自己的 "disconnected" 对话框结束对局。

## 它的代价

世界和解析过的那些表各多一份：约 450 MB。
归档不复制（传的是一个 `File` 或一个 `ow3-install://` 地址，
不是它的字节），
图片被排除在外（`CascFiles.leaveOut`）。
玩家看到的是从快照画出来的，
和 LAN 客户端一样：落后规则约 70 ms，
除了自己的一个单位立刻出发。

## 实测

450 单位在 Echo Isles 上战斗，1920×1080，
dev 构建，同一台机器，分开的跑次：

| | 帧每秒 | 最慢 5 % | 最慢 1 % |
|---|---|---|---|
| 规则在页面上 | 43–61 | 38–48 ms | 52–61 ms |
| 规则在线程上 | 93–109 | 17–20 ms | 29–43 ms |

Bleach vs One Piece 带 insane 电脑
（约 160 单位、dev 构建、各一次跑）
收益小得多：267 → 293 帧每秒，
最慢 5 % 10.1 → 6.1 ms，
最慢 1 % 没有变好。

这些数字来自分开的跑次、摆动达三分之一，
所以读差距、别读数字。
一局安静的对局什么也赚不到：本来就没东西挡路。
