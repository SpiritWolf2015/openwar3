# 幻象

[English](../illusions.md) | 简体中文

一个**幻象**是一个会战斗、却伤不了任何东西的单位副本。
它是剑圣 **Mirror Image**（`AOmi`）与
**Wand of Illusion**（`AIil`）背后的共用机制，
自定义地图可以把它挂在任一个上。
以下一切都对照真实游戏数据核对过
—— 归档布局见 [`REFERENCES.md`](../REFERENCES.md)。

幻象的要点是**敌人分不出它和本尊**。
这里每条规则都由此而来：
它是单位的精确副本
（同类型、表上同样的属性、同样的名字、同样的蓝）、
它的破绽只给**拥有它的那一方**看，
而它做不到的事是在 sim 层静默强制的、
不是靠改它长什么样。

## 数据

两个技能带同样三个数字，
而 `Units\AbilityMetaData.slk`
给那些本没有标签的 `DataA..I` 列命了名
（见 `docs/wc3-data-formats.md` 里
`ability-data-column-names` 那条注记）。
**它们顺序并不一样** —— 读元数据，
绝不要假定下标：

| | `AOmi` Mirror Image | `AIil` Wand of Illusion |
|---|---|---|
| Number of Images | **DataA** = 按等级 1 / 2 / 3 | ——（物品造一个） |
| Damage Dealt | **DataB** = `0` | **DataA** = `0` |
| Damage Taken | **DataC** = `2` | **DataB** = `2` |
| Animation Delay | **DataD** = `0.5` | —— |
| Duration | `Dur1` / `Herodur1` = 60 | `Dur1` / `Herodur1` = 60 |

*"Damage Dealt (%)" 为 `0` 就是整套戏法*：
幻象的表仍像真剑圣那样读 26–48，
它挥击、命中、当啷作响 —— 只是什么都不做。
这个数字活在数据里，
恰恰让谎言只存在于伤害里、从不在显示里。

美术，取自 `*AbilityFunc.txt` 各行
（一行 buff 带**三**种不同美术
—— 见 [buff 美术规则](#see-also)）：

| | `AOmi` | `AIil` |
|---|---|---|
| cast effect | `Specialart` = `MirrorImage\MirrorImageCaster.mdl` | `Targetart` = `Items\AIil\AIilTarget.mdl` @ `origin` |
| missile | `Missileart` = `MirrorImage\MirrorImageMissile.mdl`，`Missilespeed` 1000 | —— |
| buff | `BOmi` | `BIil` |
| **death pop** | `[BOmi] Specialart` = `MirrorImage\MirrorImageDeathCaster.mdl` | `[BIil] Specialart` = *同一个模型* |

`MirrorImageDeathCaster.mdx` 带事件 `SNDxAOMI`，
`AnimLookups` 把它解析成 `MirrorImageDeath.wav`
—— 所以**播模型就播了音效**；
绝不手工去接那个 WAV。

### 两个数据陷阱

- **`[AOmi] Targetart` 是 `LevelupCaster.mdl`**
  —— 一个 Mirror Image 从不显示的模型。
  它带 `SND…AHER` → `Levelupcaster.wav`，
  于是默认的施法音顺序（target → caster → special）
  让每次 Mirror Image 都播英雄**升级提示音**。
  `src/render/mapViewer.ts` 的 `SPELL_SOUND_ART`
  点名真正承载一次施法音效的美术。
- **一个 buff 的 `Specialart` 是 proc，
  不是通用的"死亡"槽。** 它碰巧是
  `BOmi`/`BIil` 的 death pop，
  但暴雪自己在 `[BNlm]` 上的注释说
  熔岩怪的那个 "is used when the lava monster splits"。
  只在你了解那个技能的地方读它。

## 规则

`SimUnit` 带 `isIllusion`、
`illusionDamageDealt` 和
`illusionDamageTaken`（`src/sim/world.ts`）。
一个幻象*同时*是召唤物
（`isSummon`、`summonLeft`），
这免费给了它计时器、无尸体死亡
以及它对 Dispel Magic 的脆弱。

| 规则 | 在哪 | 为什么在那 |
|---|---|---|
| 不造成伤害 | `applyDamage` | **攻击**路径。这一下仍必须**落地** —— 它记录命中好让武器对护甲的音响触发，**且被应答**（`noteAttacked` / `revealFoggedAttacker` / `provoke`，即 `landDamage` 所跑的同样三个），然后才返回 0。提前退出会让副本对着一个永不醒来的营地无声挥舞，瞬间认出它们 —— 还让镜像免费侦察营地。`landDamage` 替我们做不了：它在 `amount <= 0` 处早就返回，远在 `provoke` 之前。 |
| 承受 200% | `landDamage` | 真正的咽喉。`spellDamage` 整个跳过 `applyDamage`，而 Dispel Magic 打中召唤物正是必须翻倍的情形。 |
| 不能施法 | `issueCast` | 给触发器/热键/自动施法的兜底。命令卡也不发技能按钮（`pushAbilityButtons`）—— 一张满是技能却静默拒绝的卡读起来像 bug。 |
| 不能捡物品 | `pickUpItem` | 每条进来的路（走过、右键、触发器的 `UnitAddItem`）都汇到那一道门。 |
| 不是商店顾客 | `isPatron` | 一次购买**不**经 `pickUpItem` —— `purchaseItem` 直接写进买家的物品栏 —— 于是副本曾是个完美的购物者：金币离开钱袋、药水进了一具不能喝、且 60 秒后 pop 的身体。一个谓词，因为有五个调用方问它（顾客名单、Select User 及其重新校验、采纳 pass、购买），而一个提供买家随后又拒绝的商店是同一个 bug 两遍。 |
| pop 而死 | `kill` → `unsummon` | 幻象从不播死亡动画：它被 `unsummonArt`（buff 的 `Specialart`）取代。无尸体、无 XP —— 它从来只是一幅画。 |
| 60 s 到期 | `summonLeft` → `unsummon` | 与 pop 同一条路径。 |

## 不对称（要紧的部分）

所有者和盟友必须能把自己的镜像从真单位里挑出来。
敌人必须不能。
**两个破绽都键在本地视角
（`RtsController.readsSideOf`）上，绝不键在单位上：**

- **蓝色洗色** —— `ILLUSION_TINT`，
  从 `src/game/rts.ts` 导出。
  它被折进 `applyFogTint`，
  那是一个单位 `vertexColor` 的*唯一*持有者，
  合成 base × fog × AoE-highlight × ghost-fade。
  在别处写这个色会被下次迷雾亮度变化时静默覆盖。
- **"Summoned Unit (Ns)" 计时器**取代英雄 XP 条
  —— `SelectionInfo.isSummon` 以同样方式门控，
  且 `src/ui/hud.ts` 让 summon 分支压过 hero 分支。
- **3D 肖像半身像**戴同样的洗色
  （`ModelViewerScene.setTint`，
  由 `SelectionInfo.isIllusion` 驱动）。
  在**每次选中**时设它、不是加载时设一次：
  一个 viewer 被每个单位复用，
  而幻象与本尊共用模型，
  于是紧接他的一个镜像选中真英雄
  否则会继承那层蓝。
- **选中网格图标**也戴它：
  `SelIcon.illusion`（同一道门）
  把该槽的美术换成 `illusionIcon`，
  即单位自己的图标逐像素乘 `ILLUSION_TINT`
  并按路径缓存。
  一个剑圣加三个镜像的编队否则是
  四张一模一样的脸，
  而网格正是你从中挑出一个的地方。

对敌人，`isSummon`/`isIllusion` 都报 `false`，
于是镜像保留英雄的 XP 条、
无洗色、无计时器 —— 一个普通剑圣。

一个**观战者**被告知、且被告知**双方**的。
`readsSideOf` 是 `seesFor` 加上观战者自己的规则
—— 它的座位在结盟矩阵之外
（`ui/lobby.ts` 的 `OBSERVER_PLAYER`），
于是队伍成员关系对场上每个玩家都答 "no"，
一个观战者会以对手的眼睛读这局。
没有他们的猜测可被破坏：
观战者不与任何人对抗，
这正是 `playersAreCoAllied` 已经让它
成为所有人盟友的同一理由。
破绽是一条视角规则，
所以这是一个谓词而非三个
—— 洗色、计时器和肖像半身像全都跟着它。

**他们看到的那条是**本尊**的**，
不是一个复制等级下的空条：
`IllusionInit.xp` 把英雄的经验带进来，
而 `mirrorXpToIllusions`
（由 `gainXp`、`setHeroXp`、
`setHeroLevel` 和 `levelUpIllusion` 调用）
在副本整个 60 秒里保持它。
一个镜像自己什么都不挣 ——
它被**显示**成它英雄的。
留成生成默认值，
敌人的面板会在副本上读
"Level 5 … 0 / 2300"，
而真剑圣读的是四分之三满：
这个技能本为隐藏的答案，
被印在他们自己的屏幕上。
（所有者根本看不到这条 —— 他们拿到计时器
—— 这正是它容易被留错的原因。）

**……且一个镜像绝不**分享**击杀经验。**
`isHero` 在英雄的副本上为 true
（为了面板它必须是），
于是 `awardKillXp` 必须显式跳过 `isIllusion`，
`gainXp` 也拒绝它。
算作分享者时，
一个和自己三个镜像站一起的剑圣
把每次击杀四等分、只存下四分之一
—— 而那三个四分之一哪儿也没去，
因为镜像 pass 随后把他更小的总数
写回副本上。
Mirror Image 让它自己的施法者升级*更慢*。

MPQ 里没有任何东西带这个洗色
（`AOmi` 没声明颜色字段）；
像隐形/虚灵单位上的 ghosting 一样，
它是硬编码的引擎外观。

## 精确复制本尊

幻象是单位**此刻所是**的副本
—— 不是它单位类型的副本。
生成给你的是类型默认值，
而下面每一项否则都会是破绽。
`IllusionInit`（`src/sim/world.ts`）是载荷；
`initIllusion` 应用它。

- **专有名字** —— 英雄在生成时掷一个随机名，
  那会给四个"一模一样"的剑圣
  贴上四个不同的名字。
- **等级** —— 生成让每个英雄从单位**类型**的
  1 级开始，于是一个 5 级剑圣
  会召出三个 1 级副本。
- **经验** —— 那个等级下面的条，
  且在副本整个生命里都保持是英雄的
  （见 *不对称*）。
- **蓝** —— 本尊*付过施法之后*的池。
  （`AOmi` 的花费在施法提交时预先扣掉，
  于是序列开始时读到的值已是施法后。
  **一次**捕获它、而非在落地时，
  否则镜像们会因回蓝彼此漂开。）
- **基础属性 + baseMaxHp** —— 书是**永久**的、
  活在这里（`applyPowerup` 抬
  `baseStr`/`baseAgi`/`baseInt`/`baseMaxHp`），
  于是只从单位类型造出的副本
  缺了英雄喝过的每一本书。
- **物品栏** —— 副本被*看见*带着同样六槽，
  而 `itemBonuses` 读 `held.itemId`，
  于是它免费拿到同样的 +伤害/+护甲/+属性。

**顺序要紧**，且正是 `initIllusion`
是一个方法而非调用点处一堆写入的原因：
等级必须在 `recomputeStats` **之前**落定，
而 hp/mana 只能在它跑完之后设。
设完等级就停，
下一 tick 的 `recomputeStats` 会把 maxHp
抬到 hp 之上 —— 副本站在那儿看着像受了伤。

### 物品栏是一幅画

物品是**惰性副本**：
`itemId` 相同，但 `id: 0`。
WC3 里一件物品是 JASS 句柄
跨地面↔物品栏追踪的**一个**实体
（见 `HeldItem.id`），
于是把本尊的 id 交给四个副本
会有四个单位声称持有它。
因此副本不能：

- **使用**一件（`useItem`）
  —— 不喝药、不从没人拥有的瓶子上扣充能
- **丢下或给予**一件（`doDropItem`、
  `transferItem`）—— 那会复制本尊的装备
- **重排**它们（`swapItems`），
  或捡起任何东西（`pickUpItem`）

它死时也不掉任何东西：
`kill` 把幻象路由到
`unsummon` → `removeUnit`，
从不到达 `dropInventory`
—— 否则三个镜像 pop 会把英雄的
Claws of Attack 翻三倍。

**一个副本完全不广播光环**
—— 既非本尊的 Devotion Aura、
也非所携带物品的光环。
`Units\MiscGame.txt` 一字不差地这么说，
`IllusionsBestowAuras=0`，
而 `applyAuras` 经 `bestowsAuras`
（议题 #361）对每个来源问它，
与该文件另外五个 `*BestowAuras` 开关
（隐形、变形、钻地、活化、飞行英雄）并列。

### 升级

镜像随本尊升级
（`levelUp` → `levelUpIllusion`），
nova 之类一应俱全
—— 一个在镜像立在身边时叮了一声的剑圣，
否则会是四个里唯一长大、闪光、回满的那个。
`illusionOf` 带着这条链接
（按 owner+typeId 匹配是猜测，
玩家一上场两个同类型就崩）。
一个镜像自己什么都不挣：
没有技能点（它不能学也不能放）、
也没有 `HERO_LEVEL` 事件，
那是**玩家**的英雄升级、必须触发一次、
而非每副本一次。

## Mirror Image 的分段

Mirror Image 不是"召唤 N 个副本"；
它是一次洗牌，
由 `startMirrorImage` / `tickMirrorImage`
（`src/sim/world.ts`）跑：

1. 解散任何已有镜像（重施法替换整组
   —— 每个都 pop）。
2. 驱散施法者
   （"Dispels all magic from the Blademaster"，
   直接取自 Ubertip）。
3. 施法者**消失**
   （`SimUnit.vanished`：隐藏、不可瞄准、
   不接指令），并在他的位置播
   `MirrorImageCaster`。
4. **DataD "Animation Delay"** 之后，
   为每个目的地抛一枚 `MirrorImageMissile`。
5. 每枚落地的导弹放置一个镜像
   —— **除了一格随机抽中的砖，
   真英雄被放回那里**。
   这些砖来自每次施法随机的环相位，
   于是敌人和施法者都无法从图案读出答案。

`AOmi` **没声明 `Animnames`**，
而剑圣模型没有 `Spell` 动画
—— 于是他什么也不播、只是站着。
（WC3 播 `Animnames`，否则 `Spell`，
否则什么都不播。回退到*攻击*动画
不是引擎会做的事。）

## 加入 Wand of Illusion

`AIil` 比 `AOmi` 简单得多
—— 无消失、无导弹、无随机摆放：

1. 把 `AIil: { target: "unit" }` 加进
   `KNOWN_ABILITIES`（`src/data/abilities.ts`）。
   它目前作为 `passive` 加载，
   那是任何未列出项的得体默认值。
2. 施法时：在目标上播 `def.targetArt`
   （`AIilTarget.mdx` @ `origin`），
   然后在它旁边生成一个**目标类型**的幻象
   —— `AOmi` 复制*施法者*，
   `AIil` 复制*目标*。
3. 从**目标**构造一份 `IllusionInit`：
   `dealt` = `DataA`、`taken` = `DataB`
   （**注意下标平移了**），
   外加其名字 / 等级 / 经验 / 蓝 /
   基础属性 / 物品栏。
   设 `unsummonArt` = `def.buffSpecialArt`
   、`summonLeft` = `Dur1`，
   并让 `initIllusion` 应用它
   —— 不要自己戳字段，顺序要紧（见上）。
   **`illusionOf` 是目标、不是施法者。**
   Mirror Image 是唯一两者为同一单位的技能，
   而在这里传按下按钮的那个是陷阱：
   `levelUp` 走那条链接让一个英雄的镜像随他升级，
   于是一个用英雄法杖造出的 Grunt 分身
   会叮一声、闪光、并作为 6 级 Grunt 站在那儿。
4. 其余一切 —— 蓝洗色、计时器、
   无伤害规则、pop 及其音效
   —— 已经由 `isIllusion` + `isSummon` 得出，
   无需新代码。

## 参见

<a id="see-also"></a>

- `src/sim/world.ts` —— `IllusionInit`、`initIllusion`、
  `startMirrorImage`、`tickMirrorImage`、
  `spawnIllusion`、`levelUpIllusion`、`unsummon`
- `src/game/rts.ts` —— `ILLUSION_TINT`、
  `applyFogTint`、`SelectionInfo`
- [`computer-plus.md`](../computer-plus.md)
  的 *The Wand of Illusion* 一节
  —— 改进的对战 AI 怎么花掉一个
  （分身走进队伍前方的橙/红野怪营地），
  以及为什么必须把幻象排除在
  衡量军队的每一项读数之外：
  它不造成伤害、满血到达、
  不花人口、且本就是要死的
- [`wc3-data-formats.md`](../wc3-data-formats.md)
  —— 各张表在哪
- [`REFERENCES.md`](../REFERENCES.md)
  —— 参考索引及每个来源的坑
