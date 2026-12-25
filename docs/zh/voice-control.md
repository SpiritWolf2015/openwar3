# 语音控制

[English](../voice-control.md) | 简体中文

Options → Gameplay → **Voice Control**：
按住 **Period (.)**、说一条指令、松开。
Warcraft III 里没有任何东西在听，
所以这里的每一部分都是**我们的**
—— 按键、词汇、语法
—— 且这里没有一个数字来自游戏。
而它最终落到的东西是游戏的：
每条说出的指令都经一次点击和一个热键
本就使用的门来执行。

## 流水线

```
按住 "." ─▶ 麦克风（ScriptProcessor tap，0.6 s 预卷）─▶ 话语重采样到 16 kHz
        ─▶ worker 里的 Whisper，用屏幕上的名字 PRIMED ─▶ 文本 ─▶ 解析器（确定性）
        ─▶ intents ─▶ game/voiceActions.ts ─▶ runCommand / orderClickAt / RtsController.execute
```

| 文件 | 是什么 |
| --- | --- |
| [`src/voice/whisperModels.ts`](../../src/voice/whisperModels.ts) | 两个模型（Fast / Accurate）、其大小、worker 消息 |
| [`src/voice/whisperWorker.ts`](../../src/voice/whisperWorker.ts) | transformers.js + onnxruntime-web，在 worker 里：加载、进度、带 prompt 转写 |
| [`src/voice/model.ts`](../../src/voice/model.ts) | 页面那一侧：是否已安装（Cache Storage）、带进度条下载、转写 |
| [`src/voice/parser.ts`](../../src/voice/parser.ts) | 文本 → intents。纯函数；由 `tools/tests/voice-parser-test.cjs` 钉住 |
| [`src/voice/control.ts`](../../src/voice/control.ts) | 按键通话、麦克风、一次话语的一生；`applyVoiceOptions` |
| [`src/voice/menu.ts`](../../src/voice/menu.ts) | 菜单的宿主：读屏幕（见下） |
| [`src/game/voiceActions.ts`](../../src/game/voiceActions.ts) | intents → 对局自己的点击/热键路径；目标解析；法术辅助 |
| [`src/ui/voiceOptions.ts`](../../src/ui/voiceOptions.ts)、[`src/ui/voiceDownload.ts`](../../src/ui/voiceDownload.ts) | Options 行的两张脸、下载对话框（下载脸仅主菜单的 Options 有；F10 → Options 在模型装好后只显示复选框） |

## 识别器：Whisper，以及为什么不是 Vosk

第一版语音控制跑的是 Vosk 的小 Kaldi
模型（41 MB），
配一份一条指令可能包含的词的 **GRAMMAR**。
它是为慢 PC 选的，
代价是准确率
—— "altar" 听成 "alter"、
"finish" 听成 "fish"
—— 而一份 grammar 只是收窄了
一个弱听者在什么之间猜。
它被 **Whisper**（OpenAI，MIT）取代，
仅英语，
用 hub 的 int8 量化 ONNX 文件
（`onnx-community/whisper-small.en`，约 250 MB），
由 transformers.js 在 worker 里跑：

- **一个模型，small.en。** 曾有第二个
  "Fast" base.en（约 80 MB）
  挂在复选框旁的 Fast/Accurate 下拉框上；
  它被拿掉，因为在开发者机器上
  它答得不比 small.en 快、
  还是更差的听者，
  于是那个下拉框没换来任何玩家能感觉到的东西。
  它缓存的文件在启动时被删
  （`forgetOldVoiceModels`，连同第一个构建的
  Vosk 模型）。
- 它是**被引导、不是被约束**：
  玩家可能说的名字
  （先是 lexicon、再是宿主更宽的词汇）
  作为 `<|startofprev|>` 之后的 prompt 进去，
  即 Whisper 自己的 `initial_prompt` 机制，
  它让 "Blademaster" 和 "Altar of Kings"
  成为可能的拼写、而不禁止任何东西。
  transformers.js 没把 `prompt_ids`
  接进 `generate`，
  于是 worker 自己写解码器的开头 token、
  并把 prompt 从答案里切掉。
- 文本是 **FREE** 的，
  所以解析器宽容地读它：
  标点和大小写丢掉、
  数字是数，
  且一个名字可以按**音**匹配
  （`sound()`："alter" 是 Altar）、
  从四个字母起。
  聊天行不再需要第二个识别器
  —— 消息就是被说出的东西。
- 静默被当作静默应答（RMS 门）：
  Whisper 会从房间噪声里编出一个句子。

## 四个坑

1. **运行时是**交付**的、不是取的。**
   transformers.js 默认从 CDN
   加载 onnxruntime-web 的 WebAssembly；
   worker 把 `wasmPaths` 指向
   Vite 打包的副本
   （`ort-wasm-simd-threaded.asyncify.{wasm,mjs}`，
   约 27 MB，仅在首次使用语音控制时取）。
   唯一的下载是模型。
2. **线程需要跨源 ISOLATION。**
   Whisper 的编码器总处理一个 30 秒窗口，
   于是一条短指令的代价几乎与长的一样：
   **单**线程上 base.en 答一条两秒指令
   约 4.7 s，
   八线程约 0.8–1.4 s
   （small.en 约 3.5 s），
   取决于 CPU。
   开发服务器（`vite.config.ts`）
   和桌面应用的服务器（`electron/server.mjs`）
   发 `Cross-Origin-Opener-Policy: same-origin`
   + `Cross-Origin-Embedder-Policy: credentialless`；
   一个不发的宿主回退到单线程、
   慢但正确。
3. **已安装 = 在 Cache Storage 里。**
   transformers.js 把每个文件留在
   `transformers-cache` Cache 中；
   "installed" 就是它的两个 ONNX 文件在那儿
   （`whisperFiles`），
   于是浏览器清站点数据只是要重新取一次模型、
   绝不是一个坏掉的模型。
   IndexedDB 里的旧 Vosk 模型
   （`/vosk`）在启动时被删
   （`forgetOldVoiceModels`，`src/voice/model.ts`）。
4. **处处 CPU —— WebGPU 实测且**输**。**
   在开发者 RTX 3050 上
   （Chrome，WebGPU adapter "nvidia/ampere"），
   base.en 的 int8 文件答一条 2 s 指令
   在 **WebGPU 上约 2.6 s、
   对 CPU 上约 0.8 s**（八线程），
   一段 11 s 音频 9.3 s 对 1.2 s：
   int8 矩阵运算不是 WebGPU 后端原生的，
   于是它作为转换过或回退的 op 跑。
   WebGPU 只在 fp16/fp32 编码器
   和 4-bit 解码器上划算
   —— **不同的**文件、
   每台设备第二次下载
   —— 而开发者排除了它。
   不要为 int8 模型把 device 切到 "webgpu"。

## 一句话意味着什么（开发者的规则）

- **"Here"、"there"、"this"、"that"
  是**屏幕**中央、不是鼠标**
  —— 一个用语音玩的玩家可能没把手放在鼠标上。
  "The cursor" / "the mouse" 才是鼠标。
- **"Build a farm here"**（或根本没说地点）
  把它放在**屏幕上**某个放得下、
  在我们其他建筑旁边、
  且绝不在城镇大厅与金矿之间那条道上
  （`MapViewerScene.voiceBuildSpot`，
  每个候选都过放置点击自己的测试）。
- **一个法术会辅助**：
  "use frost nova" 选中我们拥有它
  （就绪、有蓝、离屏幕中央最近）的单位，
  且在没说哪儿时替它瞄准
  —— 一个可能打到敌人的行落在敌人上
  （英雄优先）、
  只友方的行落在最伤的友方上、
  区域法术落在自己半径内敌人最多处。
  每个候选被交给命令卡自己的瞄准，
  于是法术自己的拒绝仍适用。
- **镜头**：任何点名镜头的从句
  都是镜头指令
  （"move the camera to another gold mine"
  不是一条 MOVE 指令）。
  "Another"/"next" 是镜头**尚未**在其上的
  最近那个；
  "on the right side of the map"、
  "top left" 是可游玩地图的半边
  （"middle" 是三分之一）。
- **主语**：一个从句可以点名**谁**、
  而不依赖选中
  —— "put ALL PEASANTS on gold"、
  "send TWO WORKERS to wood"、
  "ALL PEASANTS to the gold mine"
  （完全没有动词）。
  "Worker"、"peasant"、"peon"、
  "acolyte"、"wisp" 都指本种族的采集者。
  一个**没**带数词说出的工人
  （"select peasant"）是一个**闲置**的
  —— 闲置工人按钮的活；
  "select one worker" 是任意一个（闲置优先）；
  "select one worker from wood"
  是一个带着木材指令的
  （运一趟货回家也算）。
  复数或 "all" 是全图每一个。
- **"Select army"** 是 "-" 键，
  经 HUD 自己的 `selectAllArmy`。
- **按建筑集结**：
  "put the rally point of the barracks on my hero"
  用 Set Rally Point 指令把它设在
  我们**每座**已完工的 Barracks 上、
  不碰选中；一个单位被**集结到**。
  "My hero" 是**第一个**英雄
  （最上面的肖像），不是最近的。
- **一类建筑的词**（`raceTerms`）：
  "tower"、"shop"、"farm"/"supply"、
  "hall"、"altar"、"barracks"
  指**本**种族的那一个，从数据读出
  （商店造物品；
  塔会攻击且不训练任何东西、
  或升级成一座 —— 不死族造 Ziggurat
  并被这样告知）。
  一个灰掉的建造按钮说出它缺什么：
  "Ancient Protector requires Hunter's Hall."
- **镜头到东西**：玩家**见过**的任何建筑
  （"the tavern"、"the goblin merchant"、
  "the fountain"
  —— 中立建筑名字的首尾词也行）
  和小地图的野怪营地。
  "Another" 是一次巡览：
  每次要的都是镜头还没被带去过的一个。
- **建造者把手上的活干完。**
  一条对选中说出的指令
  （移动、攻击、停止、法术）
  会把任何在建造工作上的工人排除、
  并在之后把它放回选中（`shield`）；
  一个主语（"all peasants"）从不挑一个；
  "select a peasant" —— "a" 不是数词
  —— 是按闲置工人按钮自己的判断的
  闲置工人。
- **"Finish the altar"**
  用右键的 `buildresume` 指令
  把一个工人放回我们一栋建造**停了**的
  建筑上（无建造者、非自建造）：
  先闲置工人、
  再一个从树上下来的、
  再任何其他没在建造的。
  "Complete all buildings" 对每一栋都做。
- **物品是法术。**
  "Use healing salve on grunt"
  选中**带着**它的英雄
  （先选中的那个）、按下口袋、并瞄准：
  一件物品的行为是它的技能行，
  于是一份礼物落在生命最少的己方 grunt 上、
  武器落在敌人上。
  按玩家的说法说出来：
  "healing potion" 指 Potion of Healing、
  "town portal" / "tp"、"salve"。
- **prompt 懂游戏。**
  lexicon（命令卡、我们的科技树、
  我们单位的技能、屏幕上的东西）
  然后是每个 melee 单位、
  技能和物品名引导 Whisper 的拼写，
  最可能的名字**放最后**
  （worker 保留长 prompt 的尾部）。
- **按颜色找营地**：
  "move the camera to a green camp"、
  "pan to another orange creep camp"
  —— 小地图自己给营地合计等级的颜色
  （绿 1–9、橙/黄 10–19、红 20+，
  game/minimapView.ts）。
  "Back"、"over"、"up" 在地点前被跳过
  （"pan the camera BACK to my base"）。
- **"Fall back"**（"retreat"、
  "pull back"、"go home"）：
  "-" 键的军队被选中并 **MOVE**
  —— 不是 attack-move
  —— 到我们的城镇大厅，
  或到说出的地点（"retreat to the gold mine"）。
- **prompt 带例句**
  （control.ts 的 `COMMAND_EXAMPLES`）
  在名字之后：
  开发者点名为难的词
  —— pan、move、place、camp、goblin、
  tavern、营地颜色、fall back
  —— 在一句含它们的例句之后
  比在一份名字清单之后拼对得多。
- **任何能采集的东西在被吩咐时就是采集者。**
  "Send a ghoul to gather lumber"
  问 sim 自己的工人档案
  （`SimUnit.worker`
  —— 该单位采集技能对哪些资源生效），
  从不问"它是不是工人"：
  一个 Ghoul 不是谁的闲置工人、
  而一个 Acolyte 从不碰树。
  Gather / harvest / collect / mine
  是一个，wood / lumber / trees 也是一个。
  一个只能砍木的采集者、
  在没说什么时被吩咐采集，
  就走向树。
  **"Go to gold"**、"go to the wood"
  是**采集**
  —— 对一个工人，
  矿或树是去干活的地方，
  正如在其上右键一样
  —— 当被吩咐的每一个都能采那种资源时
  （什么都没选中时，一个闲置工人）；
  一支被派去金矿的军队仍只是走过去。
- **识别器很少听到的词**
  在解析器读之前被放回去
  （parser.ts 的 `MISHEARD`）：
  "acolyte" 出来是 "a collide"、
  "accolade"、"acolite"。
  prompt 的例句也带这个词，
  这正是它首先成为可能拼写的原因。
- **建筑可按名字和按种类选中**：
  "select altar"、"select my main building"
  （还有 main hall、main base、base、
  hq、headquarters、town center、home）。
  一个种类指类型**以及**它变成的东西
  （`family`："the town hall" 仍是 Keep、
  "the farm" 是 Spirit Tower）。
  带 "main" 时是**最老**的大厅
  —— 这局开局那座 —— 不是最近的。
- **名字标签**（`game/voiceLabels.ts`，
  由 `WorldOverlays.syncVoiceLabels` 画）：
  语音控制开着时，
  我们每个单位和建筑都戴一块
  小小的方角 "Fiend 4" 板，
  于是一堆里的一个可以被**说出**
  —— "select fiend 4"、
  "select crypt fiend number four"。
  一个号码终身属于该单位
  （其类型中最低的空闲号，
  死时归还），
  且只在有两个或更多时才**显示**；
  一个会重新编号的标签
  会把下一句话指向与玩家读到的
  不同的身体。
  短名也被听：
  名字的最后一个词（"fiend"、
  "burrow"）、
  两个短词连写（"moonwell"）、
  以及几个刻意的 **MISHEARING**
  （"borough" 指 Burrow），
  它们被匹配但被挡在 prompt 之外
  （`misheard`）。
- **"TP out"**（"teleport out"、
  "tp out of there"、"tp back to the base"）：
  Scroll of Town Portal，
  瞄向我们的主大厅除非点名了地点
  —— "out of THERE" 是军队正在离开之处，
  于是 "there" 从不瞄它。
- **镜头跟随它派出的军队。**
  一条由语音给出的移动、攻击、
  攻击移动、巡逻或撤退
  把镜头骑在队伍第一个英雄上
  （按英雄栏顺序），
  那个倒下时换下一个、
  然后其余
  （Ctrl+C 的 lock，给一份清单
  —— `rideCamera`）。
  用手拿走镜头就松手，
  与那个 lock 一样。
- **提示框**（`ui/voiceHints.ts`）：
  语音控制开着时，
  屏幕右侧一小列值得说的东西，
  用本种族自己的工人、士兵和农场措辞。
  **","** 隐藏/显示它（为浏览器记住）。
  开发者从三种外观里挑的。
- **一个野怪营地被 ATTACK、从不 attack-move 过去。**
  一次 attack-move 会打它路过的一切，
  于是 "attack the green camp"
  把路边那个红营也接上了。
  指令落在**那个**营地离军队最近的野怪上
  （一次对单位的攻击会一路走过去不停），
  迷雾里的营地没有野怪可瞄，
  于是军队 **WALK** 到距它
  `CAMP_APPROACH` 处，
  由一条排队的 attack-move 覆盖最后一段。
- **撤退有许多说法**
  —— "fall back"（Whisper 也写 "fallback"）、
  "go back"、"get back"、"move back"、
  "run away"、"pull out"
  —— 而单独的 "back" 仍是 Cancel。
  "TP" 到达时是 "T.P."、"teepee"、
  "tipi"；这些在任何东西读之前被放回
  （`MISHEARD`）。
- **方向**："move up"、"go north west"、
  "attack move left"、"move up and to the left"、
  "move right a bit"（一半）/
  "a lot"（两倍）
  从单位所站处走 `STEP_DISTANCE`
  （800，我们的），
  屏幕向上为北；
  "pan the camera left" 步进镜头。
  "Move TO the north" 仍是地图北三分之一。
  "Up and to the left" 是**一个**方向
  —— 否则从句切分器会把 "and"
  读成第二条指令。
- **"Follow the archmage"**
  是对一个友方单位的右键 **FOLLOW** 指令
  （从不对跟随者之一），
  无论它在地图哪里。
- **"Select worker"** 是一个闲置的、
  否则一个 **LUMBER** 工人、
  否则场上任意一个
  —— 绝不选建筑里的一具身体：
  一个在 Entangled Gold Mine 里的 Wisp
  不持有任何指令、会被读成闲置
  （`isOffField`/`garrisonHost`，
  闲置工人按钮自己的判断）。
- **prompt 有 BUDGET。**
  Whisper 听到约 224 个 prompt token
  且 worker 保留其**尾部**，
  于是 `promptFor` 花约 850 个字符：
  开发者的难词清单
  （`PROMPT_BIAS`；
  这局能用上的先放、
  没有从名字里重复的）、
  例句，
  最可能的名字**最后**。
  在有预算之前，
  光例句就填满了窗口、
  而被切掉的正是名字。
- 一切对迷雾诚实：
  "the enemy hero" 是这个玩家能**看见**的
  最近那一个。

`window.openwar3.voiceSay("train three footmen")`
不经麦克风把一句话跑过同一条路径
—— 在活对局里测映射的办法。

## 菜单与游戏内面板

`src/voice/menu.ts` 是第二个宿主：
当没有对局在接指令时
（主菜单、每个 glue 界面，
以及在对局中 F10 菜单、Quest Log、
Allies 或 Chat 立着时）
按下归它，
而它读的是**屏幕**、不是自己的一套语法
—— 每个可见按钮按标题、
每个复选框和下拉框按其行上的标签
（框的右边、下拉框的左边）、
每个列表行按其文字、
以及每个下拉框自己的选项
（`popupOptions`，widget 填的一份
WeakMap）。
于是 "click single player"、
"select lost temple"、"set hotkeys to grid"、
"turn on observer mode"、"previous menu"、
"quit mission" 不需要为每个界面写东西。

- **大厅行**只靠它们的行区分
  （`NameMenu3`、`RaceMenu3`、
  `TeamButton3`、`ColorButton3`、
  `HandicapMenu3`），
  于是一句话点名一个**行**
  —— 序数（"the second player"、
  "player three"）、
  颜色（"the red player"：
  颜色菜单把色块标作 "Player N"，
  映射到游戏自己的 playercolor 顺序）、
  或 "my"（第一个是人的行）
  —— 也许再加一个**字段**。
  没说字段时，字段是行上**持有该值**的
  那个下拉框：
  "change the second player to insane"
  是玩家菜单，
  "… to orc" 是种族。
  "Player" 只在没说别的字段词时
  才点名玩家菜单。
- **每个动作都是手柄的**
  （ui/gamepad.ts 的 `voicePoint` /
  `voiceClick`）：
  画出来的光标和金框落到控件上并按下它，
  于是它听到的是鼠标的 pointer 事件
  —— 点击音、光晕、tooltip、
  界面自己的处理器。
  "Move the cursor to X" 把框留在那儿；
  "click" 随后按它。
  真实鼠标移动会拿走它，与手柄一样。
- **"Close"/"exit"**
  在面板有同名按钮时按那个按钮，
  否则给面板发它自己的 Escape。
- **控制台**行属于对局，
  即便面板立着或游戏暂停
  —— "open the quest log"、
  "pause"/"unpause"、以及聊天
  —— 且打开一个面板会收起开着的那个。
- **聊天**："say good game to all"、
  "tell allies push mid"、
  "send message … to my team"、
  "open chat"。
  消息是 Whisper 听到的句子余下部分。
  聊天行里的 "And" 属于消息自己。
- `window.openwar3.voiceSay(text)`
  在菜单上也有效
  （它问当前活着的宿主），
  而 `window.openwar3.voiceHear(samples16k)`
  把录好的语音跑过识别器本身。
