# 法术特效 —— 一个法术展示自己的五种方式

[English](../spell-fx.md) | 简体中文

一个法术的美术不是一样东西。
WC3 有**五套独立的呈现机制**，
各有自己的数据、自己的寿命和自己的渲染路径，
而这块最常见的 bug 是伸手去够错的那套
—— 在只有丝带的地方找模型、
或把施法者的美术挂到目标上。
本页说明哪个是哪个、
以及各自的数据住在哪。

这里一切都对照真实游戏数据核对过；
归档布局见 [`REFERENCES.md`](REFERENCES.md)，
各表见 [`wc3-data-formats.md`](wc3-data-formats.md)。

| | 是什么 | 数据 | 代码 |
|---|---|---|---|
| **Effect models** | 在一个点上或一个单位上播放的一次性 `.mdx` | `*AbilityFunc.txt` 的 `Targetart` / `Casterart` / `Specialart` / `Areaeffectart` / `Missileart` | `SpellApi.emitEffect` → `MapViewerScene.spawnEffect` |
| **Buff art** | 一个单位在 buff 持续期间**穿着**的常驻模型 | `[B….]` **buff** 行的 `Targetart` + `Targetattach` | `fx(def)` / `api.buffFxOf(buffId)` → `trackBuffFx` |
| **Lightning** | 一条绷在两个移动点之间的带贴图丝带 | `*AbilityFunc.txt` 的 `LightningEffect` → `Splats\LightningData.slk` | `SpellApi.emitLightning` → `LightningOverlay` |
| **Ubersplats** | 一张临时地面贴花 | `Splats\UberSplatData.slk` | `SpellApi.emitSplat` → `UberSplatOverlay` |
| **Sound** | 施法/命中 WAV | effect 模型自己内嵌的 `SND` 事件，或 `Effectsound` → `AbilitySounds.slk` | `SoundBoard.playSpellSound` |

任何"这个法术没美术"bug 的第一条规则：
**在假定美术字段为空之前，
先查它实际用哪套机制。**
Chain Lightning 确实没有 `Targetart`
—— 它本就不该有。

## 1. Effect models

通常情形：Holy Light 的爆发、
Thunder Clap 的环、Blizzard 的碎片。
四个美术字段，
而一个技能用哪个是按技能而非按规则
—— 读那一行。

附着要紧：
一个播在单位上的 effect 骑着单位；
一个播在点上、站在施法处地面的。
`SpellApi.emitEffect(art, x, y, targetId)`
—— 前者传 `targetId`、后者传 `0`。

## 2. Buff art —— 它在 BUFF 上、不在技能上

**多数施加 buff 的技能根本没有 `Targetart`。**
Divine Shield、Slow、Bloodlust、
Inner Fire：
一个单位在 buff 期间穿的模型
住在 buff 自己的 `[B….]` 行
（`buffid1`）上、
旁边带一个附着点。
`def.targetArt` 是那次一闪的 **CAST** flash、
属于 `emitEffect`。
在这里伸手去够它什么都渲染不出来。

**一个光环的环是每种 aura TYPE 一个。**
两个 Brilliance Aura
（英雄的 `AHab`、野怪的 `ACba`、
物品的 `AIba`：一个 base `code`）
在一个单位下放**一个**环；
一个 Brilliance 加一个 Devotion 放两个，
尽管两个 buff 行都在 `origin` 点名
同一个 `GeneralAuraTarget.mdl`。
别按模型去合并环：
曾为帧时间这么做过一次、
后来撤掉了。

一个 buff 行带**三**种不同美术、
且它们不可互换：

* `Targetart` —— **buff 持续期间**穿着
  （`AbilityDef.buffFx`）。
* `Effectart` —— buff **结束**时播放
  （`buffEffectArt`；
  Feral Spirit 狼的 unsummon poof
  是 `[BOsf] Effectart`）。
* `Specialart` —— 一次 **proc**，
  且它意味什么按技能而定
  （`buffSpecialArt`）：
  Frost Armor 的是攻击者身上的寒意、
  Mirror Image 的是一个幻象 pop。
  绝不把它当作通用的死亡槽。

### 同一行也正是信息面板 Status 行所读的

一个 buff 行不只是美术。
它还带着信息面板 **Status** 行
赖以构建的三个字段，
且它们是 buff 的 —— 绝不是技能的：

* `Buffart` —— **图标**，
  且是这行上唯一一个
  `CommandButtons` **BLP**
  而非模型的美术字段。
* `Bufftip` —— 名字。
  常不是技能的名：
  Slow（`Aslo`）挂 `Bslo`，
  其 Bufftip 是 **"Slow"**；
  通用霜冻 debuff `Bfro` 是 **"Slowed"**。
  该行点名单位所处的**状态**，
  那正是一个 status 行该做的。
* `Buffubertip` —— 悬停 tooltip 显示的那句
  （"This unit has Bloodlust;
  its attack rate and movement speed are increased."）。

`AbilityRegistry.buff(buffId)` 返回全部
（`BuffDef`），
而 `SimBuff.buffId` 是一个活 buff 找到自己行的方式。
没什么要手工传它：
`World.applySpellEffect` 记录它正在跑的技能，
于是一个 handler 所做的每次 `api.applyBuff`
都被盖上该技能的 `buffid<rank>`，
除非 handler 自己点名了别的行。
光环也落在这里：
`BHad`/`BOae`/`BUau` 都带 `Buffart`，
于是一个在 Devotion Aura 里的单位
显示光环图标，
正如一个被 Bloodlust 的显示 Bloodlust 的。

一个 WC3 buff 常是我们的好几个
（一个 Inner Fire 是护甲 buff *和*伤害 buff，
一个 Slow Poison 是 dot *和*减速），
于是该行按 buff 行去重
—— 一个状态、一个图标。

**一个没有 `Buffart` 的行不被显示，
而这就是要点。**
188 个 buff 行里 22 个不带，
而数据自己解释自己：
drain 的施法者行和目标行
在注释
*"This buff isn't ever visible on the info card"*
下被写成 `//Buffart=`。
所以没有通用占位符可兜底
—— 一个我们找不到美术的 buff
就被留在行外。
根本没定义 buff 的技能
（Avatar、Robo-Goblin）
出于同一理由什么都不显示：
变形不是 buff。
兜底表 `KIND_BUFF_ROW` 唯一所为之用的
是**引擎**拥有而非某个技能的状态：
Storm Bolt、Firebolt 和 Bash
不带 `BuffID`，
然而一个被眩晕的单位总显示 "Stunned"
—— 那是 `BPSE`，
其 `EditorSuffix= (Pause)` 说明了它是什么。

对**模型**同样成立：
无论什么让单位眩晕，
它都戴 `[BPSE]` 的头顶漩涡。
`SimWorld.applyBuffInternal`
给每个不带自己美术到达的眩晕穿衣
（Inferno 的 `[BNin]` 不点名 `Targetart`），
于是一个 handler 从不必做。
一个其行带美术的眩晕保留它
（Impale 的星星），
而那些只靠眩晕种类 **HOLD** 单位的
（`HOLD_GROUPS`：Cyclone、Possession、
一个 drain…）什么也拿不到。

查一行时两个坑：

* **`BuffID` 不总是 `B….`**
  —— Tranquility 的
  `[AEtq] BuffID1 = AEtr`，一个技能行。
  于是索引得覆盖技能表所指的每个 id、
  不只是 `B` 空间。
* **大小写不总一致。**
  `AbilityData.slk` 说 `BUhf` 和 `Bust`；
  段是 `[Buhf]` 和 `[BUst]`。
  194 行里两行、其中之一是 Unholy Frenzy
  —— 一次精确匹配查找会丢它的图标。
  `AbilityRegistry.buff` 为此折叠大小写。

### 一个技能可列出若干 buff，且它按自己的数字在其中挑

`BuffID1` 是一份**列表**。
`AbilityRegistry.buffFx(buffId)`
（经 `SpellApi.buffFxOf`）
解析其中任意一个，
而技能的数据说哪个：

* **恢复物品** —— `BIrg,BIrl,BIrm`
  是生命与蓝、生命、蓝。
  一份没有 DataB 的 Healing Salve
  穿 `BIrl`、只显示绿色漩涡。
* **Drain** —— 九行
  `Bdcb,Bdcl,Bdcm, Bdtb,Bdtl,Bdtm, Bdbb,Bdbl,Bdbm`：
  一个**施法者**三元组、
  一个**目标**三元组、
  然后信息卡**图标**三元组，
  各自按 both/life/mana 排序。
  于是 **ROLE** 挑三元组、
  **FLAVOUR** 在其中挑。
  `buffid1` 单独是 `Bdcb`
  —— 施法者的生命汲取美术
  —— 这曾给一个法力汲取的受害者
  套上绿色生命汲取漩涡，
  直到这被正确读出。
* **Ensnare 和 Web**
  —— `Bena,Beng` 和 `Bwea,Bweb`：
  一个 **AIR** 行和一个 **GROUND** 行，
  一张网给空中的身体
  （`ensnare_AirTarget.mdx`，
  附着 `chest,mount`）、
  一张给地上的身体
  （`ensnareTarget.mdx`，在 origin）。
  AbilityData 里没有东西说哪个是哪个：
  标记是 STRINGS 文件的
  `EditorSuffix`、
  " (Air)" / " (Ground)"，
  即 `AbilityRegistry.domainBuff` 所读的。
  **两者中 AIR 行都列在最先**，
  于是普通的 `buffs[0]` 读法
  给每个被网住的 Footman
  穿上了飞行单位的网。
  Web 对一个飞行目标取 **GROUND** 行，
  因为 Web 的全部意义就是目标不再飞。

### ……且一个模型可能**按目标尺寸**各带一套动画

`ensnareTarget.mdx`
不是 Birth/Stand/Death
—— 它是 Birth/Stand/Death、
"Birth Medium"/"Stand Medium"/"Death Medium"
和 "Birth Large"/"Stand Large"/"Death Large"：
一张网画成三种尺寸，
因为它既罩 Peasant 也罩 Kodo Beast。
不带限定的普通动画**就是**小号那套。
（`ensnare_AirTarget.mdx` 同理，
细到一个小写的 "Death medium"
—— 不区分大小写地匹配。）

某次施放要哪一套
是关于它落在的身体这一事实，
于是在知道它的地方裁定
（`SimWorld.bodySize`）
并作为 `BuffFx.anim` 带在 buff 上；
渲染器在 `sizedSeq` 里花掉它，
对游戏里每个别的模型回退到普通动画。
尺寸**等级**是单位自己的 UnitFunc
`Attachmentanimprops`
（"Art - Required Animation Names - Attachments"：
`medium`、`large`、
或小号那套的什么都不写）
—— 见 docs/creeps.md。

### ……而一个没有模型的单位什么都不穿

一个 buff 的模型挂在持有者的某个附着点上，
于是 `spawnBuffFx` 等持有者的身体流式进来，
如果没有要来的就一直等下去。
一张地图的 dummy caster 常是这样一个单位
（`umdl` = `none.mdl`）。
美术过去在五秒后被立到地面上，
而 Test of Balance 的 Smoke Bomb 背后、
一个 dummy 身上的友方 Unholy Frenzy
就在光秃秃的雪上烧着。

### 一个 EFFECT 对象也是一个 buff 行，且地图可以重画它

`EfctID1` 点名一个 `[X….]` 行
（Sentinel 的猫头鹰是 `[XEsn]`），
而一张地图的 `war3map.w3h`
在 buff 旁边也编辑这些行。
`AbilityDef.effectId`
留着一个技能所点名的行，
`rebuffAbilities` 在地图编辑到位后
再把美术读一遍。
Founders of the North
把 Sentinel 做成一把伐木斧、
把猫头鹰重画成一根木头
（`Substitute.mdx`），
并用一个 `targs1` 点名 `tree` 的
dummy 的 Devour Magic 把木头拿走：
一个列出树的区域驱散
把猫头鹰从栖木上取下来
（`SimWorld.dispelTrees`），
视野和画面一起。

### Carriers —— 持有者**骑着**的 buff 模型

四个 buff 行把通常关系翻过来：
模型站在持有者脚下的地面，
而持有者的**身体**挂在模型自己的某个节点上。
它们恰好是其 `Effectart`
带 `sprite,first` 附着的那些行
（`buffCarrierOf`、`BuffDef.carrier`），
且每一个都把持有者抛到空中：

    [Bcyc]  Effectart = …\NightElf\Cyclone\CycloneTarget.mdl   Targetattach = sprite,first   Effectsoundlooped = CycloneLoop
    [Bcy2]  (同一个模型)                                   Effectattach = sprite,first
    [Btsp]  Effectart = …\Tornado\TornadoElementalSmall.mdl    Effectattach = sprite,first
    [BUim]  Effectart = …\Impale\ImpaleHitTarget.mdl           Effectattach = sprite,first

没有单位模型有 "Sprite First Ref"；
**EFFECT** 有。
正是这个泄露了形状，
也是为什么这个 `Effectart`
不是通常的 buff 结束美术
（`buffEffectArt`，一次 unsummon）。
**Cyclone**、**Impale** 和 **Tornado** 的旋转
都接在它上面
（spells.ts 的 `Acyc` / `AUim`、
`SimWorld.tickTornado`
—— 各自把 carrier 加到一个眩晕的 `fx` 上）。

`CycloneTarget.mdx`，
从安装解析出来，
是一个被 cyclone 的单位在屏上所做之事的全部：
`Sprite First Ref`
挂在 `dummy move`
（抬起 —— Birth 里 0 → 440、
Stand 里在 440–580 上下浮动、
Death 末尾带一点小弹跳落地）
之下、
在 `dummy spin`
（每 667 ms 一整圈、在全局序列上）
之下，
且它自己在 Stand 里离轴摆动约 75 单位。
于是身体被抬到漏斗顶、
绕自己转**并且**绕漏斗顶转圈。
其中没有一个数字是我们的。

怎么画
（`MapViewerScene.trackCarrier` /
`updateRiders`、`RtsController.setRide`）：

- carrier 是钉在**地面**的普通 buff 美术
  （`trackBuffFx(…, ground = true)`），
  且像任何其他一样播
  Birth → Stand → Death。
- 每帧渲染器把节点的世界位置
  对着它的静止位置
  （carrier 自己的位置 + 节点的 pivot）
  及其世界旋转读出，
  把两者交给 controller，
  后者把单位的模型画成
  站立姿态**加上**那个偏移、
  并在它自己的朝向上转过那个旋转。
  它每帧被推、
  不只在 sim 步上，
  于是旋转在任何帧率下都平滑；
  节点在 viewer 最后一次摆姿之后读，
  落后一帧且不可见。
- **节点不总在世界空间**
  （`carrierNodeWorld`）。
  在共享骨架下
  （docs/video-options.md，
  每个 Animation Quality 档都开）
  一个姿态可共享的 carrier
  在它**实例**的空间里合成，
  而一个穿着另一实例所合成 bucket 的
  把矩阵留在 `ow3SharedBones`、
  从不碰它的节点。
  原始地读，
  `ImpaleHitTarget` 的节点
  把被抛的身体放到几千单位外、
  且在地下；
  它按顶点 shader 所做的那样合成回去
  （`instance.worldMatrix` × 局部矩阵），
  正如 `modelPickVolumes` 所做。
- **只有画面动。**
  sim 单位、它的寻路、
  它的选中圈、框选和点击体
  留在它站的地方：
  `pickVolumes` 在模型碰撞形状
  被画出处读它们、
  并把它带回到站立姿态
  （`rebaseVolumes`）。
  血条随身体升上去。
- **落地按 buff 计时。**
  Death 被创作为 Stand 悬浮的再约 4 s、
  末尾带下降
  （在 [13467, 18467] 的
  帧 18233 处落地 —— `CARRIER_CLIPS`），
  于是渲染器提前
  `(18233 − 13467) / 1000` 秒启动它，
  而身体在它重新可行动那一帧触地。
  下降途中重施法，
  漏斗回到 Stand。
  被**提前**取掉（一次驱散），
  没有 Death 动画可骑：
  carrier 放手、独自播它的 Death，
  身体按 `CARRIER_FALL_G`（我们的）落下。
  为议题 #157 并排录了三种结局，
  这是开发者挑的那种。
- 音效是模型与行的：
  Birth 第一帧上 `SNDXACYB`
  （→ CycloneBirth1.wav）、
  Death 上 `SNDXACYD`
  （→ CycloneDeath1.wav
  —— 于是它在漏斗开始收时响、
  约在触地前 4.8 s、
  恰如动画把它停在那儿），
  以及 carrier 立着期间一直保持的
  `CycloneLoop`（→ CycloneLoop1.wav）。
  这个模型里的事件名是**补过空格**的
  （"SNDXACYB "）
  —— `resolveModelSounds` 修剪它们，
  否则编码错过 AnimLookups、
  这次抛掷就静默。
- 一个被迷雾的持有者也没有 carrier
  （`unitHidden`），
  而一个半空被杀的身体死在它站的地方。

**Impale** 是同一套机器、
配一个单动画 carrier。
`[BUim] Effectart = ImpaleHitTarget.mdl`、
`Effectattach = sprite,first`
是那条在这条线抓到的单位下
爆起的触须
（线本身是
`[AUim] Specialart = ImpaleMissTarget.mdl`、
一串一次性 `trail`）。
该模型是**一个** Birth 动画 [2233, 3600]：
`dummy move` 在 2700 把
`Sprite First Ref` 抛到 392.7、
在 2900 抛到 439.6、
翻滚着，
并在 **3367** 让它回到地面。
所以：

- 飞行是它自己一段短眩晕、
  group `impaleAir`、
  持续 `[AUim] DataD` "Air Time"（1 s），
  且它穿 carrier；
  旁边那个普通眩晕
  穿该行的 `Targetart`
  （Storm Bolt 的星星）、
  并从**落地**起跑它的
  Dur1 2 s（HeroDur1 1 s），
  那也正是伤害到来之时。
  在空中那单位碰不到，
  而一个魔法免疫的从不被抬起
  （`tools/abilities-lab` A 55、56）。
- 没有预掷
  —— 抛掷就是整个动画
  —— 于是 Birth 动画**按速率**播放：
  `timeScale = (3367 − 2233) / 1000 / airTime`，
  它把身体落在 buff 自己的时钟上。
- 高度是模型自己的（约 440）。
  0.6× 和 0.35× 曾被并排录下，
  开发者保留了被创作的抛掷。
- 音效，开发者往游戏各行上的映射：
  触须自己 Birth 第一帧的
  `SNDXAUIT`（→ ImpaleHit.wav）；
  身体离地时 AnimSounds `Impale`
  （→ ImpaleLaunch1.wav）、
  触地时 `ImpaleLand`
  （→ ImpaleLand.wav）
  （`CARRIER_CLIPS` 的 `launch`/`landSound`）；
  以及 CAST 音
  `Units\Undead\HeroCryptLord\Impale.wav`
  —— 一个没有 SoundInfo 行点名的文件
  —— **取代** Crypt Lord 的 `SNDxAUIM`
  （那是同一个 ImpaleLaunch1.wav、
  如今成了每个受害者各一份）：
  `CAST_SOUND_FILES`，
  在施法音链的其他每一档之前。

**Tornado**（`ntor`，
Naga Sea Witch 的 `ANto`）
是一个带着第三样的**单位**：
它走到所有者派它去的地方
（1.32.6 从它身上拿掉了
`Atwa` Tornado Wander
—— src/patches/data/1.32.6.json），
没有武器（`weapsOn` 0，
于是卡上没有 Attack），
而它的三个被动就是它做的全部
—— `Atdg` 砸敌方建筑
（125 内 100/s、
到 650 为 14/s）、
`Aasl` 减速 600 内一切敌对、
`Atsp` 每 3 s（DataB）
把 275 内一个随机敌方地面单位抛起
（同一单位至多每 22 s 一次，
DataA，`SimUnit.spinCooldown`）、
持续 12 s（英雄 6）。
这次抛掷在每一方面都是一次 Cyclone、
且骑
`[Btsp] Effectart = TornadoElementalSmall.mdl`，
Cyclone 漏斗的半尺寸拷贝
（抬起 220–290、
在同一帧 18233 落地）。
这三行只是因为 `KNOWN_ABILITIES`
点名了它们才被**入座**
—— 没有它这个召唤物
只是个走来走去、无害的单位。
它的呼啸是它召唤技能的
定时寿命 buff
（`[BNto] Effectsoundlooped = TornadoLoop`，
mapViewer 的 `updateSummonLoops`），
随它移动一起带着
（`SoundBoard.movePathLoop`）。
它是**无敌**的，
且没有一列这么说：
`[ntor]` 没有 `Avul`。
是**技能**把无敌强加在
它所召唤的任何东西上
（hiveworkshop 340401、207652），
于是它是 `SimUnit.tornado`、
设在 summons 上而非类型上。
同一个标志让它成为一具 `ghosting()` 身体：
它穿过单位、单位也穿过它
（它的 `collision` 32 说相反，
原版游戏不这么干），
而悬崖、树和建筑仍能挡它。
见 `tools/tests/sim-tornado-test.cjs`。

一个让 Cyclone 长期什么都不做的坑，
且不是美术：
变无敌会抹掉一个单位的 buff
（`clearStatusForInvulnerable`、
Divine Shield 规则），
而 Cyclone 的无敌与眩晕是一次施法。
抹除如今放过无敌自己 **GROUP** 的每个 buff；
此前眩晕在同一口气里进去、
一个被 cyclone 的单位不可触碰地走开了
（`tools/tests/sim-invulnerability-test.cjs`）。

## 3. Lightning —— 一条丝带，不是一个模型

Chain Lightning、Healing Wave、
Finger of Death、Forked Lightning、
Mana Burn、Spirit Link、
Aerial Shackles、Mana Flare、
Chimaera 的闪电攻击和 Drains
**完全不画模型**。
它们在一个源和一个目标之间
绷一条带贴图的丝带、
在它存活期间跟着两者。
技能的美术字段里没有东西可找，
这正是议题 #97 之前
这些法术静默落地的原因。

**哪一道闪电**
是 `Units\*AbilityFunc.txt` 里
`LightningEffect=CLPB,CLSB`
—— 是 profile、不是 SLK
（与科技树字段同一个藏身处）。
主闪电在第一位
（施法者 → 第一目标）、
次闪电在第二位
（目标 → 目标）。
可作为 `AbilityDef.lightning` 到达。

**它长什么样**
是 `Splats\LightningData.slk` 的一行
（`src/data/lightning.ts`）：

| 列 | 含义 |
|---|---|
| `Dir` \ `file` | 贴图 —— 一条 **256×64 水平 strip**，锯齿画在黑底上，为 ADDITIVE 混合并沿 U 平铺而创作 |
| `AvgSegLen` | "the portion of the texture visible at any instant (50 is half, 100 is full)"，以及一段几何片段的平均世界长度 |
| `Width` | 丝带宽，世界单位 |
| `R,G,B,A` | 盖在贴图上的染色（每个原生行都是纯白） |
| `NoiseScale` | "how fuzzy the lightning will become over long distances" —— 抖动作为闪电长度的**分数**。`0.05` = 电弧、`0.0001` = 平滑治疗光束 |
| `TexCoordScale` | 滚动速度*除数*（"higher => very slow"）。在 drains 上为**负**，其贴图朝施法者方向爬回去 |
| `Duration` | "how long it will take to naturally fade" —— 是 FADE、不是寿命 |

（字段含义取自 Hive Workshop 帖 203171 和 220370，
对照该表核对过。）

**它活多久**来自**技能**，
且那些列也被命了名：

* Finger of Death
  —— DataA "Graphic Delay" `0.25`、
  DataB "Graphic Duration" `1`。
* Mana Burn
  —— DataB "Bolt Delay" `0.25`、
  DataC "Bolt Lifetime" `1`。
* 其余兜底到该行自己的 `Duration`，
  而 Chain Lightning / Healing Wave
  还额外把弹跳错开
  （0.15s —— 这里唯一一个被发明的数；
  它们的行不点名间隔，
  于是引擎硬编码一个）。

**附着在哪**：
每端用该单位自己的
`UnitWeapons.slk` `launchz` / `impactz`
—— 一枚导弹离开与落下的高度
—— 于是一道闪电离开施法者的手、
落在目标身上、
无需一张新的逐单位表。
飞行单位的高度由渲染器每帧加上，
于是一道绷在 gryphon 上的闪电跟着它升。

**渲染**
（`src/render/lightningOverlay.ts`）
是我们自己的 GL pass，
在世界半透明实例之后、
迷雾之前：
加性、深度 **TEST**（一座悬崖挡住一道闪电）、
但不写深度
（它所跨越的单位保持完整）。
两端每帧从单位重读。
只要**任一**端在屏上，一道闪电就可见。

**提前切断**：
一道闪电可带一个 `tag`，
而 sim 可以要求带该 tag 的每道闪电被切掉
（`drainLightningStops`）。
一个 Drain 的系绳为 channel 整个时长绷着、
并标 `drain:<casterId>`，
因为 channel 可能断
—— 见下。

光束还带着它的**嗡鸣**：施法行的 `Effectsoundlooped`
（`DrainLoop`、`SiphonManaLoop`、`AerialShacklesLoop`）
作为 `SimLightning.loopSound` 挂在它上面，
mapViewer 的 `updateBeamLoops`
让它在光束绷着的整个时长里循环。

## 4. Ubersplats

一张画在一个法术下的临时地面贴花
（Thunder Clap 的焦痕，`THND`）。
一条 `UberSplatData.slk` 行给出贴图、
其半宽 `Scale`、
以及一条 BirthTime / PauseTime / Decay
的 alpha 包络，
那**就是**该特效的整个生命。
见 [`wc3-data-formats.md`](wc3-data-formats.md)
的 `ubersplats` 注记。

## 5. Sound

多数技能不带 `Effectsound`、
而靠 effect 模型内嵌的 `SND` 事件自己发声，
这正是音效从模型 **PATH**
而非从一个字段解析出来的原因。
`Effectsound` 是一个
指向 `UI\SoundInfo\AbilitySounds.slk` 的
**标签**、绝不是路径。
`Effectsoundlooped`
（drains 带 `SiphonManaLoop`）
是一层为 channel 播放的 bed。

一次施放播**一个**音效：
该行那些模型里第一个带音效的。
一个在其 buff 模型上另有第二个的，
得自己去要。
Slow 就是那样：
`SlowCaster.mdx` 停着 `SNDXASLC`
（SorceressCastAttack1.wav，施放音），
而 `[Bslo]` 的 `slowtarget.mdx`
停着 `SNDXASLO`
（SlowTarget.wav，落在被减速的单位上），
于是它的 handler 以 `soundOnly`
发出那个被穿戴的模型：
在目标处被听见、不再画一次
（`soundWorn`，spells.ts）。
Howl of Terror 是另一个：
`[BNht]` 的 `HowlTarget.mdx`
停着 Spirit Link 的 `SNDXASPL`，
落在 howl 触到的每个单位上。

一层 bed 绝不也是那次施放的音效。
施放音效的最后猜测是"该 effect 文件夹里躺着的随便哪个 WAV"，
而 Cloud 的文件夹里只有 `CloudOfFogLoop1.wav`，
于是它开场时在自己的 bed 之上又叠了一整份 bed
（`playSpellSound` 的 `bed`）。
只有**字段**的 bed 被那样扣下：
一个 drain 也点名一个 loop，
而没有字段可播时，那个 WAV 就是它的施放音效。

## 一枚飞自己路径的导弹模型，与一个是一群的法术

* **Cluster Rockets**（`ANcs`）：
  TinkerRocketMissile.mdx 没有 Stand、
  有**十个** Birth、各一秒，
  每一个把火箭身体从它的线弯向一侧再回来。
  导弹照样飞那条直的抛线；
  扇形是每枚火箭不同的一次 Birth、
  各飞一次（`missileSequence`）。
  它有三个 Death、各有自己的弹坑。
  sim 所拥有的是那轮齐射：
  每十分之一秒一枚火箭、
  各自在自己的点
  （`SimWorld.fireSalvo`），
  覆盖一个按间隔而非按火箭伤害的 AREA。
* **Stampede**（`ANst`）
  是一个场，
  其每一波是一组奔出的 **BEAST**
  （`SpellFieldInit.herd`、
  `SimWorld.looseBeast`）：
  沿英雄朝向、
  从他身后 `Area1` 到身前 `Area1`，
  在遇到的第一具身体上炸开
  （`Specialart`）、
  谁也没遇到就淡出
  （`SimProjectile.fade`）。
  已放出的 beasts 活得比 channel 久；
  只有还没放出的随它走。
* **Pocket Factory**（`ANsy`）：
  建筑就是导弹。工厂在它落处立起来。

## Channel，以及一个断掉的 channel 得带走什么

一个引导法术的美术不是发后不理：
channel 断时，
它放进世界的一切都得随它去。
有两种形状，且它们需要不同的拆除。

* **场式 channel**
  —— Blizzard、Rain of Fire、Starfall、
  Tranquility、Death and Decay、
  Stampede、Earthquake。
  特效是一个重复的 `SpellField`；
  当施法者在还有引导时间时被重新派离
  `cast` 的那一刻，
  `tickSpellFields` 丢掉这个场
  —— 一次眩晕或一次**按下物品**
  也会重新派它
  （"If you use potions it will interrupt
  the Starfall"，Liquipedia；
  `SimWorld.useItem`），
  这正是 Computer+ 的腰带
  不碰一个正在引导的英雄的原因。
  一个 channel **给出**的东西
  出于同一理由也得活在场里：
  Tranquility 一波一波治疗
  （`SpellFieldInit.healPerWave`）
  —— 一次在按下时发出的 HoT
  会穿过每次打断继续治疗。
  一个场持有在其**施法者**上的模型
  （`SpellFieldInit.casterArt`
  —— Starfall 的 `[XEsf]`
  StarfallCaster，
  一个 Birth/Stand/Death 模型）
  从 `activeSpellFields` 画出，
  于是它在同一帧播它的 Death。
  不是每个场的效果对象美术
  都是要撒的碎片：
  Starfall 的是那个施法者漩涡，
  而它的星星是 **BUFF** 行的
  （`[AEsd]` StarfallTarget），
  在每一波伤害的每个单位上播放并骑着它
  （`hitArt`）。
  **何时下雨**是从真实客户端
  60 fps 录像读出的
  （Blizzard 和 Rain of Fire，1 级）。
  蓝在施法者裸的 Cast Point
  （大法师 0.30 s、
  Pit Lord 0.75 s）花掉并抛出第一波，
  此后每 `Cast1` = 1 s 跟一波：
  那一列是间隔、
  且从不在前面也被等掉
  （`CAST_TIME_IS_NOT_A_WINDUP`）。
  一波的碎片一枚接一枚抛出、
  相隔 0.05 s（`SHARD_GAP`），
  每枚按自己模型的 0.77 s
  从地面上方约 1040 落下，
  于是第一次命中约在蓝花掉后 0.8 s。
* **Drain**
  （`AHdr` —— Life Drain / Siphon Mana）
  —— 特效是一对普通的定时 **BUFF**、
  两端各一，
  而一个 buff 不知道它的施法者走开了。
  `tickDrains` 跑同样的打断测试、
  把 drain buff 从**两个**单位上剥掉、
  随后按 tag 切断光束。
  它也在这一对分开时吸附断掉：
  该行的 `Area1`
  （800，对一个 `Rng1` 600/500）
  是 **LEASH**，
  像施法射程那样船体对船体测量。
  一个离开战场的靶子
  （`vanished`：Mirror Image 的换位）
  也把它断掉。
  一次 drain 是转移，
  方向取决于目标：
  从一个 **ENEMY**，
  DataA "Hit Points Drained" /
  DataB "Mana Points Drained"
  流向施法者
  （一个 dot 配一个 hot；
  受害者身上一份*负*回蓝 buff、
  施法者身上正的）；
  向一个 **ALLY**，
  DataD "Life Transferred Per Second" /
  DataE "Mana Transferred Per Second"
  从施法者自己的池里流出去
  —— Siphon Mana 填满朋友的条、
  它从不清空它。
  美术无论哪种都留在角色上。
  用 `DRAB,DRAL,DRAM` 中哪一个、
  以及它穿哪组 buff 三元组，
  由同样那些数字得出。

* **Possession**（`Aps2`）
  —— 先一次 hold、导弹**最后**。
  在 1.30.4 客户端上实测
  （2026-12-14，
  一份触发器日志配一段录像）：
  Banshee 引导 `Dur1` 4.5 s、
  循环她的 "Spell - Wail" 动画，
  `PossessionTarget.mdl` 罩在身体上、
  `PossessionCaster.mdl` 罩在她身上
  （每单位一个：目标穿 buff 行 1、
  施法者行 2）。
  身体被眩晕、
  且在灵魂**落地**前没东西能碰它，
  或她死掉/被停下的那一刻；
  她受 ×1.66；一次 Stop 或她的死放过它。
  只有 hold 结束，
  `PossessionMissile.mdl` 才飞，
  以 `Missilespeed` 1500，
  而她的身体在它离开时消失。
  身体在导弹**落地**处换手，
  而 Banshee 死在那里、
  无击杀者、无动画、无尸体；
  一个选中了她的玩家
  改为选中被夺的单位。
  《混乱之治》的 `Apos`
  是同样结局、前面没有 hold。
  `SimWorld.beginPossession`、
  `tools/tests/sim-possession-test.cjs`。

看着像其实不引导的：
Flame Strike、Locust Swarm、
Bladestorm（Blademaster 继续移动）、
Immolation、Cluster Rockets。

**Immolation 是一个开关、
两个模型在同一个 buff 行上**，
而技能行上什么都没有。
`[AEim]` 只带它两个图标
和一对 order（`immolation`/`unimmolation`）、
`Cast1` 0、无 `Animnames`，
于是按下就是整个施法
（world.ts 的 `IMMEDIATE`）：
无 "Spell" 动画、
无 cast point、
无 backswing，
且 Demon Hunter 保留他原本的指令。
`Cost1` = 25 点亮它、一次；
OFF 那次按下免费（`castCost`）。
美术是 `[BEim]` 的：
`Targetart = ImmolationTarget.mdl`
是它亮着期间他穿的火焰
（经普通 buff 美术生命周期的
Birth → Stand → Death），
而 `Specialart = ImmolationDamage.mdl`
配 `Specialattach = head`
是盖在它烧到的每个单位上的闪光
—— 一个 Stand 的量
（`life` 0、`anim` "stand"）、
挂在那个单位的头骨上。
一个 **BUFF** 行的 `Specialattach`
是 `AbilityDef.buffSpecialAttach`；
技能行自己的 `Specialattach`
是给另一个模型的另一个字段。

## 参见

* [`wc3-data-formats.md`](wc3-data-formats.md)
  —— 每张表在哪
* [`illusions.md`](illusions.md)
  —— 一整个法术的规则都关于它**显示**什么
* `src/data/lightning.ts`、
  `src/render/lightningOverlay.ts`、
  `src/sim/spells.ts`

## 一个脚本的特效经它的模型被听见

`AddSpecialEffect…` 自己不播音效：
被听到的是模型在它的动画跑过
`SND…` 事件对象时的那些
（`MapViewerScene.soundSpecialFx`，
在该特效自己的时钟上）。
DotA 完成的配方是
`DestroyEffect(AddSpecialEffectTarget(
"…\AIem\AIemTarget.mdl", hero, "origin"))`，
而 tome 提示音是那个模型
第一帧上的 `SNDXAITM`。
一张想让美术静默的地图
导入一份去掉该事件的拷贝
（DotA 附带两个 `…_NoSound.mdx`）。

## 被生成的模型（`SPNx<id>`）

一个名为 `SPNx<id>` 的动画事件
把另一个模型放进世界：
id 是 `Splats\SpawnData.slk` 的一行，
该模型在事件节点所在处
把自己的第一段 clip 播一遍，然后走
（viewer patch 的 `handlers/mdx/eventobjectspn.js`）。
**一个被生成的模型不再往下生成。**
安装自带的生成模型里
只有 `ImpaleTargetDust.mdx` 带这样一个事件，
而它点名自己
（`SPNxCLID`，966 ms 处）：
每份拷贝都照办，
一次 Impale 会永远扬起尘。
在一帧长过那 966 ms 时，
所有拷贝都在那一帧内被造出，
页面耗尽内存、黑屏
—— Kobold Kingdom v2.0，
它的城镇每隔几秒播一次这尘，
正好在一次挖掘结束的慢帧上
（`tools/tests/render-spawn-event-test.cjs`）。
一份完成的拷贝也会**离开**场景；
只被隐藏的话，
造过的每一份都在它的网格格里
待上一整局。
它在本帧的绘制列表造好**之后**才离开
（`Scene.update` 先列出实例、
再更新被发出的对象），
于是场景在绘制前
丢掉已离开它的东西
（`ow3DropDetached`）：
0.4.73 画了它、
从 null 上读 `scene.camera`，
并因屏幕上一团跑到头的血雾
把整局永久冻住。
在这里改东西要用 DRAW 调用来测，
不能只测 `update`。
