# 物品与物品技能

[English](../items.md) | 简体中文

一个物品的*行为*不在物品里。
`Units\ItemData.slk` 说一份
Scroll of Regeneration 花多少、
有多少充能、
以及哪个模型躺在地上；
它**做什么**
是其 `abilList` 里一个技能 id，
而那个技能是
`Units\AbilityData.slk` 里普通的一行，
带一个英雄法术有的同样字段
—— `targs1`、`Area1`、`Rng1`、
`Dur1`、`Cool1`、`DataA…DataI`、
`BuffID1`、`UnitID1`。

> **一个物品技能就是一个技能。**
> 像技能一样对待它、像技能一样派发它、
> 像技能一样从它自己那行读它的数字。

那是这里的整条设计规则，
而弄错它是我们几乎每个物品 bug 的形状：
一份只回它持有者血的
Scroll of Regeneration、
三张按下时什么都不做的商店卷轴、
一件什么都不闪的 Talisman of Evasion、
十四件不向任何人广播的光环物品。

实现：
[`src/data/items.ts`](../../src/data/items.ts)
（物品表 —— 纯数据）、
[`src/sim/world.ts`](../../src/sim/world.ts)
里的 `applyItemAbility` /
`itemAreaTargets` / `itemAbility` /
`auraSources` / `itemBonuses`、
[`src/sim/spells.ts`](../../src/sim/spells.ts)
里 `SPELL_HANDLERS` 的
`ITEM abilities` 一节、
[`src/data/abilities.ts`](../../src/data/abilities.ts)
里的 `KNOWN_ABILITIES` +
`ALIAS_TARGETS`。
由 `tools/tests/sim-item-test.cjs`
和 `tools/tests/sim-item-regen-test.cjs`
（`pnpm sim:test`）核对。

相关：攻击修饰物品见
[`orbs.md`](../orbs.md)
（它们是自有一族规则的一家人、
**不在**本文覆盖内）、
Wand of Illusion 见
[`illusions.md`](../illusions.md)、
物品美术住在哪见
[`spell-fx.md`](../spell-fx.md)。

## 进同一个派发器的三道门

一个物品的技能到达 sim 有三种方式，
而决定它做什么只有一个地方
—— `SimWorld.applyItemAbility`：

| 门 | 由什么到达 | 例子 |
|---|---|---|
| **按下** | `useItem` —— 物品栏按钮、其小键盘键、`UnitUseItem*` | Potion of Healing |
| **拾起** | `applyPowerup` —— 走过一个 `powerup` 物品 | Rune of Healing、Tome of Strength |
| **携带** | `recomputeStats` / `applyAuras` / 被动推导 | Claws of Attack、Warsong Battle Drums |

前两道共用 `applyItemAbility`，
因为**游戏把同一个技能两种方式都附带**：
`AIha` 既是 Scroll of Healing
又是三张 Rune of Healing；
`AIsa` 既是 Scroll of Speed
又是 Rune of Speed；
`AIdi` 既是 Wand of Negation
又是 Rune of Dispel Magic。
给每道门写一份 switch
正是让每对的卷轴一半静默什么都不做的原因。

三道门都问**一个**物品
它带哪些技能
—— `SimWorld.itemAbilitiesOf(held)`、
从不直接问类型的 `abilList`
—— 因为一个脚本可以编辑一件物品的清单
（`BlzItemAddAbility` /
`BlzItemRemoveAbility`、`editItemAbility`）。
类型的清单是每件物品出生带的；
第一次编辑给那件物品一份自己的拷贝，
它随物品走、
并立刻到达携带者
（其属性被重新推导；
光环与被动 pass 下次跑时读该清单）。

一件被携带物品的技能和**携带者**的，
与在 WC3 里一样
（游戏把它们加到捡起物品的单位上）：
英雄上的 `GetUnitAbilityLevel`、
`SetUnitAbilityLevel` 和
`BlzGetUnitAbility`
在英雄自己没有那个 id 时
够到一件被携带物品放到它上的技能
（`SimWorld.carriedAbilityItem`）。
这样一个技能有自己的 **LEVEL**
（`itemAbilityLevels`，
除非脚本挪过否则 1），
而 `itemAbilityDefOf`
在**那个**等级供出那一行，
于是 `levelData[0]` 的每个读者
无需知道就照做。
Test of Balance 每秒十次
经英雄写它的 Demonic Blade 加成、
并在英雄挨打时把 blade 降一秒到 2 级。
等级随物品走、
与它的字段写入一样；
原版对一次掉落中的它做什么
我们没有任何记录，
于是那部分是我们的。

一个 LAN 客户端从不跑地图脚本，
于是三者
—— 一件物品被编辑的清单、
其技能的等级、
和它自己的行
—— 都在快照里到达它
（`UnitSnapshot.heldAbilities`、
主机上的 `SimWorld.heldAbilityState`、
客户端上的 `adoptHeldAbilityState`），
仅为脚本碰过的一件物品发送。
一行以**写出它的脚本 WRITES** 过线
（`AbilityDef.scriptWrites`，
逐字段与等级的最后一次），
经同一个 `writeAbilityField`
重放在类型的行上
—— 对每个字段精确、
文本与美术在内；
一个单位自己的技能行
以同样方式过线
（`UnitSnapshot.abilityWrites`）。
它的物品栏冷却扫描、
它的瞄准、光环检查
和它对一次按下的本地预测读它们；
每个 **EFFECT** 仍是主机的。

`applyItemAbility` 返回三种答案，
而区分要紧：

* `"unhandled"`
  —— 没有 case、
  也没有 `SPELL_HANDLERS` 条目认识这个 code，
  于是调用方试该物品的**下**一个技能。
  这是一顶 Helm of Battlethirst
  （`AIxk,AIa4,AIs4`）
  怎样越过两行属性找到 Berserk。
* `false`
  —— 懂了，但没活可干。
  **不花充能。**
  这正是对满血拒一瓶
  Potion of Healing、
  和对裸地挥一根
  Rod of Necromancy 的东西。
  一次 **AREA** 恢复
  （带 `Area1` 的 `AIrg`
  —— Scroll of Regeneration）
  **不**因满条被拒：
  真实客户端在全队满血时读它、
  给圆里每个人上 buff，
  于是只有单体行
  （salve、Clarity Potion）拒绝。
* `true` —— 它发了；花充能、起冷却。

## 从哪按下

一个需瞄准的物品有一个 **REACH**、
且就是那行自己的 `Rng1`，
与一个法术的完全一样。
瞄出它之外，
使用者**走**进去、
并在到达时按下物品
（`useItem` → 对单位
`issueUseItemWalk`、
对点 `issueUseItemWalkTo`，
两者由 `getitem` 指令驱动）；
没有什么因距离被拒、
也没有什么从使用者所站处被抛出。
一个点物品的触及
在每行都是一个真数：
Goblin Land Mine 是 100
（种在英雄脚边 —— 议题 #185）、
Wand of Negation 或 Monster Lure 是 500、
Inferno Stone 是 900，
而 Flare Gun、Crystal Ball
和 Scroll of Town Portal
是 99999，
那是表说"任意处"的方式。

那八座 "Tiny" 建筑
（`code = AIbl`
—— Ivory Tower、
Tiny Great Hall、
Tiny Castle 和战役五个）
根本不是在一个点**按下**：
它们在那里被**建造**、
经工人的整个流程
（议题 #190）。
物品栏的按下把一个结构的
ghost 和 footprint 网格
放到光标上、
恰如一个 Build 按钮所做，
点击在吸附的点下令物品的使用，
而 `useItem`
把一份工人的 `buildPending`
交给英雄
（`SimWorld.issueItemBuild`）
—— 走到工地边缘、
同样的工地检查、
`tickPendingBuild` 里同样的升起。
两样是物品自己的：
建造在升起时以它的 **CHARGE** 付
（`payItemBuild`，
于是半路放弃的指令不花什么），
且地基按该行的 `Dur1`
**自己**立起
—— Ivory Tower 4 s、
Tiny Great Hall 20、
Tiny Castle 30
—— 英雄立刻被放走，
即 `assignBuilder` 的 Acolyte 分支。

## 一个需瞄准的物品可以按在谁身上

一个以单位为目标的物品
被问的恰是一个法术被问的、
经同一道门：
`itemUseError`（点击、AI）
和 `useItem`（权威、
一个触发器的 `UnitUseItemTarget`）
都以 `SimWorld.targetError` 收尾，
它读该行的 `targs1`
随后 [`TARGET_RULES`](../../src/sim/targetRules.ts)
—— 没有标志清单能陈述的规则、
按 base `code` 键控，
于是一个物品与它**所是**的法术
永不一致。
绝不往物品路径里加一条
`if (ad.code === …)` 拒绝：
往那里加一条规则，
法术按钮也拿到它。

Wand of Mana Stealing
是造出这一道门的例子。
它那行是
`[Aste] targs1 = notself`、
别无其他
—— 没有种类词
—— 于是标志接纳一栋**建筑**，
而拒绝一座 Arcane Vault 的
是它没有蓝池
（`Targetmanauser`、
"Must target a unit with mana."）。
一口 Moon Well 有
（`emow` mana0 100 / manaN 300）
且在真实客户端里是合法目标。

## 一个效果落在谁身上

`itemAreaTargets`
是"这个物品够到谁"的唯一答案，
且从技能自己那行读出：

```
Area1 > 0   →  里面每个 targs1 接纳的单位，含使用者
Area1 = 0   →  仅使用者
```

一族里三行说明为什么这不能被假定。
三者都是 `code = AIrg`：

| 别名 | 物品 | 行 | 够到 | 它自己的 Ubertip |
|---|---|---|---|---|
| `AIsl` | Scroll of Regeneration | `Area1` 600 | **区域** | "all friendly non-mechanical units in an area around your Hero" |
| `AIrl` | Healing Salve | `Rng1` 500 | **一个单位** | "a **target unit's** hit points" |
| `AIpr` | Clarity Potion | 两者皆无 | **使用者** | "the **Hero's** mana" |

把施法射程读成区域、
或把区域读成"喝的人"，
就把其中一个变成另一个。

**瞄准不在表里。**
`Rng1` 和 `Area1`
分不出点目标物品与自施物品
—— Scroll of Healing
（`Area1` 600、`Rng1` 250）
是 *"around the Hero"*，
而 Wand of Negation
（`Area1` 200、`Rng1` 500）
是 *"in a target area"*，
除文字外没东西说哪个。
于是 `KNOWN_ABILITIES` 里每个 aim
都从**物品的 Ubertip** 读出，
恰如
[`abilities-audit.md`](../abilities-audit.md)
对法术所要求的。

`AIrg` 也是游戏里
唯一逼出 `ALIAS_TARGETS`
（逐行瞄准覆盖）的情形：
单按 base code 键控 aim
会让 Clarity Potion 索要目标、
或让 Healing Salve 在喝的人身上发火。

**但 once aim 已知，
`Area1` 才是让它成为 AREA aim 的东西。**
一个瞄向点的物品
与它所是的法术一样被瞄，
且它那行在单位所用的同一列
说圆多大
—— 于是 Staff of Negation
（`AIds`、`Area1` 200）、
Staff of Silence（`AIse`，225）、
Wand of Negation（`AIdi`，200）、
Rune of Dispel Magic（`APdi`，800）、
Amulet of Recall 和
Diamond of Summoning
（`AIrt`/`AUds`，700）
都以光标下 WC3 的
`SpellAreaOfEffect` 圆 armed、
并把它们会套住的单位染绿，
恰如 Dispel Magic 所做。
一个函数对法术和物品 alike 应答
—— [`src/data/abilities.ts`](../../src/data/abilities.ts)
的 `aoeCursorRadius`
—— 而 `RtsController.armedAoe`
是 splat、染色和树高亮
询问的唯一之处。
此前它们直接读 `armedCast`，
而那些物品每一个
都以**裸光标**瞄准。

排除是一份 **LIST**、不是一条规则，
且 `NO_AOE_CURSOR` 装着它们：
一个定向波次的 `Area`
是它在施法者处的宽、
Far Sight（和每个别的揭示）的
是被揭开地图的半径、
而 Scroll of Town Portal 的
`Area1` = 1100
是 *"the Hero and any of its
**nearby** troops"*
—— 一次绕施法者量的护卫、
而点击落在地图任意处
（`Rng1` = 99999）。
`targs1` 顶替不了那份清单：
Blizzard（`AHbz`）、
圆为之存在的那个法术，
带 `targs1` = `_`、
与 Far Sight 完全一样。

## 一个非战斗消耗品被一次攻击、或被 20 点以上的法术取消

十个 `AIrg` 行
—— Healing Salve、
两种 Clarity Potions、
Scroll of Regeneration、
和六种 Potions/Scrolls of
Rejuvenation and Replenishment
—— 是一族，
而游戏自己点名它：
它们的每个 Ubertip
都以
`|cff87ceebNon-Combat Consumable|r`
开头。
那个标签就是行为。
暴雪的经典站：
"canceled if the units using the potion
are attacked or are hit by a
spell which does damage"
（[heroitemscharged.shtml](https://classic.battle.net/war3/basics/heroitemscharged.shtml)）。

要多重，[Items Lab](../../tools/items-lab/README.md)
问了 1.30.4 客户端：

* 一次**攻击**以**任何**大小结束它
  —— 一个 Footman 或 Ghoul 的一击、单独一点；
* 一个**法术**从 **20 点**起结束它
  （`REGEN_BREAK_SPELL`），
  在护甲与抗性**之前**计：
  19 让它继续浇、20 结束它，
  法术落在 footman 上翻倍、
  落在英雄上减半，都一样。

（这个 20 曾被用在这里的一切上、
连攻击也算，因此被去掉；
之后又什么阈值都不用了。
两者各只对了一半。）
没有**驱散**能结束它，
变得无敌也不能，
尽管朝无敌的饮用者挥出的一击可以。
那些行带两个自己的布尔
（`DataD1`/`DataE1`）；
没有东西门控在任一上。

它在每一条移除生命点的路径上被强制，
各自传自己那个原始数字：

| 路径 | 什么算 |
|---|---|
| `landDamage` | 攻击与法术伤害 alike、在法力盾之前 —— 被打了就是被打了，即便盾吃掉这一下 |
| `tickBuffs`（一个 `dot`） | 每一口都是自己大小的法术 —— 除一个**毒**（`nonLethal`：Slow Poison、Envenomed Spears、野怪的 `ACvs`、Poison Sting/Arrows、Orb of Venom），其 tick 从不取消它；送达毒的攻击仍取消 |
| `spiritLinkSplit` | 被报给暴雪并[作为非 bug 驳回](https://us.forums.blizzard.com/en/warcraft3/t/critical-strike-cancels-non-combat-healing-via-spirit-link/36256) —— 对连着的英雄一次 crit 结束连着的 Spirit Walker 的 salve |
| `tickLightningShields` | 盾的那一口 |
| `tickDevour` | 被消化 |

`breakItemRegen` 是它的唯一实现。
一次 Rejuvenation 的两半一起走
—— 那是单一
`ITEM_REGEN_GROUP` 前缀所为之用
—— 而蓝的那一半是属性加成，
于是这次取消重算属性、
而非等下一 tick 才察觉。

这对 Computer+ 也是承重的，
其两档恢复
门控在根本没有战斗
（[`plus/items.ts`](../../src/ai/plus/items.ts)
的 `healArea`）：
一份浇在一个正被挥向的单位上的 salve
是下一击上被扔掉的一份充能。

## 一个被携带的技能是一个技能

`passiveLevelData(u, code)`
过去只看 `u.abilities`。
游戏里每件被动物品
都带一个 sim 别处某个推导
本已实现的技能，
而从没有一个问过物品栏：

| 物品 | 它的技能 | 是 | 它所喂的推导 |
|---|---|---|---|
| Talisman of Evasion | `AIev` | `AEev` —— Demon Hunter 的 Evasion | `tryEvade` |
| Searing Blade | `AIcs` | `AOcr` —— Blademaster 的 Critical Strike | `rollCriticalStrike` |
| Rusty Mining Pick | `AIbx` | `AHbh` —— Mountain King 的 Bash | `rollBash` / `applyBash` |
| Necklace of Spell Immunity | `AImx` | `Amim` —— Magic Immunity | `u.magicImmune` |
| Goblin Night Scope | `AIuv` | `Ault` —— Ultravision | `u.sightNight` |
| Gem of True Seeing | `Adt1` | `Adet` —— Detect | `u.detectRadius` |

`Adet` 既是 Gem 的行，
也是 Sentry Ward 的
（`[oeye] abilList` = `Adt1,Aeth`）。
audit 多年来称它已死、
`KNOWN_ABILITIES` 又把它漏掉，
这就是为什么在 Items Lab 放下一个之前
没有 Sentry Ward 侦测到任何东西。

属性物品是两个 code、不是一个：`AIab`，以及 `Aamk` —— Attribute Bonus，
那个英雄技能，同样三列 —— 地图可以把它放到一件物品上
（Test of Balance 的 Helm of Valor 和 Blood Key）。
一件属性不生效的物品，通常就是一个在 `itemBonuses` 里没有 `case` 的 base code。

一条要留的规则：
**物品不与自身叠一个被动。**
`itemAbility`
按槽顺序返回第一个匹配，
这正是为什么两个 Talismans of Evasion
是一个 Talisman of Evasion。
（被携带的*属性*
—— `+damage`、`+armour`、
`+max mana` —— 确实叠，
且在 `itemBonuses` 里求和。
那个切分与 orbs 所做的相同；
见 [`orbs.md`](../orbs.md)。）

同样的修复适用于**光环**：
`auraSources`
产出一个单位学到的光环技能
*和*它携带的。
十四件物品是光环
（Warsong Battle Drums、
Ancient Janggo of Endurance、
Legion Doom-Horn、
Scourge Bone Chimes、
Alleria's Flute of Accuracy、
Lion Horn of Stormwind、
Bladebane Armor、
Khadgar's Pipe of Insight、
Ring of the Archmagi、
Mindstaff、
Thunderlizard Diamond、
Sacred Relic、
Ancestral Staff、
Shield of Honor
和 Scepter of Healing），
它们每一个都在自己的 tooltip 里
说 *"and friendly nearby units"*，
而只扫 `abilities`
让它们全都什么都不做
—— **包括对其携带者**，
因为 `self` 在光环的 `targs1` 里、
而非一个特殊情形。

## 每个行为住在哪

三处家，按效果需要看见什么挑：

1. **`SPELL_HANDLERS`**
   （`src/sim/spells.ts`）
   —— 任何可用 `SpellApi` 表达的。
   多数。
   一个其 code 是真法术的物品
   根本不需要条目：
   Wand of the Wind 是 Cyclone、
   Scroll of the Beast 是 Roar、
   Potion of Divinity 是 Divine Shield、
   Crown of the Deathlord
   是 Finger of Death
   —— `useItem` 的 fall-through
   以**物品**的数字
   在**法术**的 handler 上派发它们。
2. **`applyItemAbility` 自己的 cases**
   （`src/sim/world.ts`）
   —— 世界级那些：
   Moonstone（日时钟）、
   Scroll of Town Portal
   和 Amulet of Recall（群体传送）、
   Sacrificial Skull（荒芜）、
   "Tiny" 建筑（召唤队列）、
   Tome of Power
   和 Tome of Retraining（英雄进度）、
   glyph（科技图）、
   Soul Gem。
3. **一个推导**
   —— 上面的携带被动、
   加 `itemBonuses` 给平摊属性、
   和 `tickCarriedItems` 给两个要时钟的
   （Cloak of Flames、
   Amulet of Spell Shield）。
   Cloak of Flames 也被**穿着**：
   其 buff 行 `[BIcf]`
   带 Immolation 自己的
   `Targetart =
   …\NightElf\Immolation\ImmolationTarget.mdl`，
   于是携带者在斗篷烧着期间
   持一个无时限的 `BIcf` 标记
   （组 `cloakOfFlames`）
   —— 离开腰带时关、
   且 Immolation 亮着时关
   （它已穿着同样的火）。

两个 `SpellApi` 方法
只因物品需要它们才存在：
`revealArea`
（Crystal Ball、Flare Gun、
Potion of Omniscience、
Wand of Shadowsight
—— 以及借用它的
Far Sight 和 Arcane Tower
与 Goblin Laboratory 的 Reveal：
游戏里唯一碰视野
却不往地图上放单位的特效）
和 `createIllusion`
（Wand of Illusion 复制它的**目标**，
而 Mirror Image 复制施法者）。

## 揭示，以及不是揭示的那个 Dust

那些**揭示**
—— [`src/data/abilities.ts`](../../src/data/abilities.ts)
的 `REVEAL_CODES`：
Far Sight、
Crystal Ball
（及 Arcane Tower 的 Reveal
`AHta`，那是它的 code）、
Goblin Laboratory 的 Reveal
（`Andt`）
和两种 flare
（Mortar Team 的 `Afla`、
Flare Gun 的 `AIfa`）
—— 看的是一个 **PLACE**。
于是它们以**裸准星**瞄准
（无 `SpellAreaOfEffect` splat：
地上没东西被套住），
且它们可**在小地图上**瞄准
（`RtsController.minimapReveal`）。
它们全都 **detect**：
圆里的隐形单位
在揭示整个 `Dur1` 里被揭露
（flare 的 `Fla1`
"Detection Type"
是 `[detectionType]` 枚举
—— 1 是 *invisible*，
于是 Flare Gun 也探测）。
每个非 flare
在其中心放
`AItbTarget.mdx`、
其 Stand 循环揭示的时长、
并被**每个**玩家看见、
不论其迷雾
（`SimSpellEffect.global`）
—— 开发者对原版的读法、
取在表的
`EfctID1 = Xbdt` → `Andt.mdl` 之上
—— 且它被**听见**：
模型自己的 `SNDxANDT`
（AnimLookups → "RevealMap"
→ `RevealMap.wav`），
在它落下时播一次、
而非 Stand 每圈。
Crystal Ball 自己那行加
`Casterart = CrystalBallCaster.mdl`、
`Casterattach = overhead`：
Birth、Stand 持续 `Dur1`、Death，
在使用者头顶（"hold" 特效）。

一个 **flare** 是另一种形状。
枪在射手处发
`Casterart = FlareCaster.mdl`，
而 `Fla2` "Effect Delay"
（0.8 s）后
`[Xfla] Effectart = FlareTarget.mdl`
从天上落到目标
—— 它唯一 4 秒的 Birth
—— 仅在那时地面才亮
（揭示的 `delay`；
`Dur1` 从落地数起）。
它的音效是停在那段 Birth 里的
**四个**事件
`SNDXAFL1..4`
→ FlareTarget1..4.wav
在 33 / 1100 / 2467 / 3467 ms，
各在世界时钟上自己的帧发火
（`SimSpellEffect.events`、
`MapViewerScene.fxSoundTracks`）。

Goblin Laboratory
是 Neutral Passive，
于是它的 Reveal
由一个**不拥有**它的玩家按下：
`neutralcast` 指令、
玩家一个在实验室 `Ane2`
半径内的单位、
和 `Ndt1` = 50 金
向玩家收费
（`SimWorld.neutralCast`）。
建筑施法；
揭示属于**买家**一侧
（`CastContext.onBehalfOf`）。

**Dust of Appearance 不照亮迷雾。**
它用 `Bdet`
（`dusted` buff、
`value` = 撒粉者的队伍）
标记使用者周围
`Area1` = 1000 内的隐藏敌人，
且一个被标记的单位
在 `Dur1` = 20 s 内
无论走到哪
都被那一方探测到
（`SimWorld.teamDetects`，
它正为此取 **UNIT**）。
它的美术是 `[AItb]
Casterart = AItbTarget.mdl`
在使用者上、
Stand 播一次、
带同样的 `RevealMap.wav`。
标记被裸穿着：
`Bdet` 被归档两次，
而第二份拷贝
（CommonAbilityFunc.txt）
带一个 Magic Lariat 的
Aerial Shackles 模型，
逐键合并否则会把它
放到每个被撒粉的单位上。
`tools/tests/sim-reveal-test.cjs`
钉住以上全部。

## 唯一不是瞬时的物品

游戏里每件物品都在按下时发火
—— 除 **Scroll of Town Portal**。
`AItp` 是安装里唯一
带施法时间（`Cast1` = 5；
每个别的物品技能是 0）
的 `AI*` 行，
而暴雪自己的页面
把那五秒是什么拼出来
（[classic.battle.net](http://classic.battle.net/war3/basics/townportalscrolls.shtml)）：

> When a Hero activates a Town Portal scroll
> they become invulnerable. During the channeling,
> the Hero cannot do any action (such as move,
> attack, use any other item nor his spell).
> Any nearby units are not invulnerable
> so they can still be destroyed.
> After a short casting period
> (5 sec. cast time) the Hero will then
> transport with the surviving units.

由此落出四件事，
而一次瞬时传送把四件全弄错：

* **英雄在整个 channel 无敌**
  —— 由 `recomputeStats`
  折进 `invulnerable`、
  与 `vanished` 和 `insideBuild` 并排。
  它仍*在场上*且可见；
  它只是伤不了。
  那正是一张卷轴
  是逃生而非赌博的全部理由。
* **它不能行动。**
  `castLocked` 得到 `portalLeft > 0`，
  那一次关掉每条指令路径，
  且 `recomputeStats` 把速度归零
  —— 一个 Ancient mid-root
  所用的同样两条子句。
* **它不能被中止。**
  "Under no circumstances"，
  于是充能在按下时花：
  不存在卷轴用了一半、
  可退款的状态。
* **它带"活下来的单位"。**
  队伍在时钟走完时集合、
  而非卷轴按下时
  —— 一支在 channel 中被抹掉的军队
  是卷轴救不了的军队，
  而站在英雄周围的单位
  **不**被它的无敌覆盖。

它**不**经 `pendingCast` 路由：
一个物品技能根本不在
`SimUnit.abilities` 里（见上），
于是法术管线没东西可挂它。
`SimUnit.portalLeft`
是它自己的小时钟，
形状是 `morphT`
—— 同一种东西，
一次不接指令、不移动的已承诺过渡。

**它去哪**是
`nearestHall(owner, x, y)`
—— 距*点击*点最近的大厅、
使用者自己的。
于是两种用法从一条规则落出：
点一处、
你去距那处最近的大厅；
**双击物品（或按两次热键）
而点击落在你自己身上**，
那是你自己的最近大厅。
第二种形式是
`RtsController.useInventorySlot`
的重按分支，
且那是 Computer+ 所用的
（`plus/items.ts`）
—— 唯一一个不会在英雄奔跑中
过期的 aim。

`Cast1` 像任何别的那样是数据：
一张把它编辑成 0 的地图
拿回瞬时卷轴，
而 `itemTownPortal` 仍有那条路径。

### 谁跟着走，以及为什么 `targs1` 是错的问题

**这一行的 `targs1` 描述的是
目的地、不是队伍。**
`[AItp] targs1 = structure,vuln,invu`
是卷轴所应答的*城镇大厅*；
Archmage 的
`[AHmt] targs1 =
ground,structure,vuln,invu,player,neutral,ally`
是其 Ubertip 点名的
*"friendly ground unit or structure"*
—— 而 Mass Teleport 真能瞄向
任何友方或结盟单位、
不只是大厅。
把队伍过它（`targetAllowed`）
会让 `targsKindError`
把一个纯 structure 行读作
**"must target a building"**，
于是圆里每个 Footman 被拒、
英雄独自旅行。
那是议题 #138：
一次谁也没救的逃生、
且从调用点看不出为什么。

队伍规则改为 **tooltip** 的
—— *"the Hero and any of
its nearby troops"*
（`[stwp]` Ubertip）
和 *"<AHmt,DataA1> of the
player's nearby units,
including the Archmage"*
（`[AHmt]` Ubertip）。
于是 `teleportParty`
取施法者**自己**活着的、
`Area1` 内
（卷轴 1100、
Mass Teleport 800）
的单位、
最近的先、
到 `DataA`（90 / 24），
施法者永远第一。
不是 troops、于是不被带：
建筑、
任何 `isOffField`
（下矿的 Peasant、
在它正建的墙里的 Peon、
一个 Burrow 的驻军）
—— 以及**一个在干活的工人**。
一个基地常在按卷轴英雄
1100 单位内，
把采矿那队人一并舀走
会用毁掉为下一支军队付账的经济
来应答这次紧急，
于是 `atWork`
（采集、往家运、
建造、修理、
或跪在一座 Haunted Gold Mine 的环里）
留在原地。
它键控在 **ORDER**、
从不在单位类型：
一个在木材上的 Ghoul
就是工人、
不需要自己的 case。

**Amulet of Recall**
保留 targs 过滤的收集器，
而这不是不一致：
它瞄向一个裸点、
没有目的地单位，
于是它的
`targs1 = ground,air,player,
vuln,invu,nonancient`
确实描述它捡起的单位。

### 两端的美术

两行在同样三个角色
点名同样三个模型，
且都在旁边写一条注释
说*不*想要什么
（*"Shouldn't show art at targeted
coordinate, so don't use Effectart"*；
`[AHmt]` 加
*"The targeted unit shouldn't
show an effect, so there is no Targetart"*）：

| 字段 | 模型 | 在哪 |
| --- | --- | --- |
| `Areaeffectart` | `MassTeleportTo.mdl` | 在**施法者**和**目的地**上、持续等待那么久 |
| `Casterart` | `MassTeleportCaster.mdl` | 留在**施法者**原站处 |
| `Specialart` | `MassTeleportTarget.mdl` | 留在**别的每个旅行者**原站处 |

`To` 漩涡是渲染器的、
在 persistent-FX 池上
（`collectTeleportFx`）
而非一次性队列：
它是一个三幕模型，
中幕得拉伸去适配等待
—— cast 开始时 Birth、
Stand 循环五秒
（Mass Teleport 三秒、
或一张地图重创作的时长）、
大家离开那帧 Death。
一个一次性 hold 不住，
这正是 sim 发布一个活视图
（`activeTeleports`）
而非排一个特效的原因。

另外两个是**留在身后**的标记，
于是各从
`teleportUnit` 挪单位**之前**
读到的位置发出
—— 在其后发
会把它们全放到目的地、
叠在城镇大厅上。
且 `MassTeleportCaster.mdx`
被创作为 **Stand**、不是 Birth：
它得按名字要
（`EffectAnim`），
因为渲染器"在 Birth 打开"的默认
对它什么都不显示。

### Mass Teleport 是同一套机制

`AHmt` 径直交给
`SimWorld.massTeleport`、
而不保留这些中任何一份第二拷贝。
两样不同、且只有两样：

* **等待。**
  卷轴的是 `Cast1` = 5。
  Mass Teleport 的 `Cast1` 是 0，
  而它的 delay 是自己的列
  —— `DataB` = **3**，
  `AbilityMetaData.slk`
  把它键为 `Hmt2`
  （`"AHmt,AImt"`、
  一个 `unreal`、
  界 0.001–300，
  即秒），
  而 World Editor 把它暴露为
  Mass Teleport 的 *Casting Delay*
  real 等级字段。
* **护佑。**
  *"When a Hero activates a Town Portal
  scroll they become invulnerable"*
  是对卷轴说的、
  不对别的说。
  Archmage 共享 channel、
  lock 和美术，
  但不共享保护
  —— 他那三秒
  是能被杀的三秒。

那里的目的地是一个**单位**
而非一个点，
于是它被按 id 记住
（`portalDestId`）、
无需重新解析；
卷轴的是 0、
且每帧重问 `nearestHall`，
因为它的大厅可能在五秒内被拆。

## 充能、冷却与拒绝

* 一份充能**只**在 `true` 上花，
  而 `USE_ITEM` 在其**之后**抬起
  —— 于是一个 use 触发器里的
  `GetItemCharges`
  报剩下多少，
  经典
  `SetItemCharges(GetManipulatedItem(), n+1)`
  惯用法依赖这点。
* `cooldownid` 是一个 **GROUP**
  —— 见下。
* 拒绝在点击被花**之前**应答，
  在 `itemReadyError`
  （它到底能不能用、
  是不是在冷却）
  和 `itemUseError`
  （它能不能瞄向那个）。
  每个串都是游戏自己的
  `[Errors]` 键
  —— `Notownportalhalls` =
  *"There are no friendly Town Halls
  to Town Portal to."*
  是为 Scroll of Town Portal 写的，
  而 `Needsummoned`
  为 Control Magic。

### 冷却属于**英雄**，
且 `cooldownid` 说谁共享它

`ItemData.slk`
在两个字段里陈述一件物品的冷却，
而两者都不是秒数。

**`cooldownID` 是 GROUP**
—— *"all items in Cooldown Group X
will go on cooldown when you use
ANY item from that group"*
（hiveworkshop 323800）。
它是让一个带着
Potion of Healing、
大号和 Scroll of Healing 的英雄
在一秒内把三样全喝掉被阻止的东西。
该字段的编辑器类型是
`abilCode`、
且 id 看着像技能码，
但它只是一个**名字**：
原生物品所用的组里四个
—— `AIhe`（治疗药水）、
`AIma`（蓝的）、
`AIrg`（恢复一族）
和 `Aami`
—— 在 `AbilityData.slk` 里
根本不对任何行。
所以组从不说**多长**：
时长是实际被按下的技能
的 `Cool1`
（hiveworkshop 201233，
*"the cooldown is getting
from the spell's cooldown"*）。
按 Potion of Healing
和它的大号孪生一起拿 **20** 秒、
而非它自己的 40。

游戏里每件可用物品都点名一个组。
把字段留空的 39 件
是战役道具和四面阵营旗，
没有一样能被按下。

**时钟是单位的、不是瓶子的。**
一件物品的 active
是携带它期间
被授予英雄的一个技能，
而这里一次冷却
是关于一个单位技能对象的事实
（`docs/reverse-engineering/tinkerworx-repos.md`），
于是 `SimUnit.itemCooldowns`
按组持一个时钟、
且它比启动它的任何东西活得久。
由此落出三样
一个逐物品计时器弄错的，
且三样都与 melee 相关：

* 一瓶在组运行期间
  **买到或捡起**的新药水
  带着冷却到达
  —— 买第二瓶不是绕过第一瓶的办法；
* **丢下**一件物品
  又立刻捡回不清掉它；
* **交给**另一个英雄会，
  因为时钟从来不是物品的。

`HeldItem.cooldownLeft`
仍是控制台画的、
且 `useItem` 门控在它上；
它是那个 map 的值，
在被花时盖到组里每件物品上、
并在其运行期间到达的任何一件上
（`itemCooldownOn`）。

**`ignoreCD` 是退出**：
*"Even though the ability has
a cooldown, it will be set to 0
when this is True.
Almost 100% of the time, it's False"*
（hiveworkshop 98895）。
恰好一件原生物品设它
—— Wand of Negation
—— 而 `[AIdi]` 自己的
`Cool1` 反正是 0，
于是 melee 游戏里
没东西靠它转；
它为确实用它的地图被尊重，
且这样一件物品
既不等待、
也不让它的组等待。

由 `tools/tests/sim-item-cooldown-test.cjs`
钉住，
它也钉住命名这一节的例子：
Potion of Invulnerability 和
**Lesser** 那个
共享组 `AIvu`、一起下来，
而 Potion of Divinity
—— 组 `AHds` —— 不。

未定：一个被走过的
**POWERUP**
（一张 Rune of Healing
在 `AIha`、
Scroll of Healing 的组里）
是否启动那组的时钟。
它没有留下可置于冷却的物品，
于是唯一看见它的办法
是包里别的物品，
而安装里没有东西说。
我们不。

### 一个被眩晕或睡着的单位没有口袋

每道门
—— 用、丢、给、卖、捡、重排
—— 在携带者被**眩晕**
（一次 Storm Bolt、
一次 War Stomp、一次 Bash；
以及 Dreadlord 的 Sleep，
`recomputeStats` 把它折进
同样的 `stunned` 标志）
或夜里**睡着**
（一个野怪的 `asleep`）、
或死时都关闭。
一个谓词 `SimWorld.itemsLocked`
坐在 sim 里、而非卡里，
因为权威直接调 sim 的门，
而一条过线的指令
从不看见一张卡。
卡只**读**它：
`itemReadyError`
答一个被眩晕施法者的法术
所得的同样静默拒绝，
且 `inventorySlots`
把那行标 `disabled`，
好让六个按钮穿它们的
`DIS*` 孪生
—— 命令卡所做的同样贴图交换、
从不是一个染色。

一个**脚本**的 `UnitUseItem*` 是例外：
在一个被眩晕或睡着的英雄上它回答 true，
而他一能行动物品就立刻被用掉，
至于被 hex 或被暂停的，
则被拒绝且忘掉
（`holdItemWhileStunned`；
1.30.4 客户端，
`tools/items-lab` I 984–995 和 1024）。

## 商店是谁的

一家商店服务
**它的所有者、
其所有者的盟友、
以及 —— 在没人拥有它时 —— 每个人**。
它从不服务敌人。
建筑自己在它所带的交互技能里
说是哪种情形
（`Units\UnitAbilities.slk`；
三行在 `SimWorld.shopInteract`）：

| 技能 | SLK 里的注释 | 谁带着 | 谁能交易 |
| --- | --- | --- | --- |
| `Aneu` / `Ane2` | "Neutral Building" / "…(any unit)" | Goblin Merchant、Marketplace、Tavern、Mercenary Camps、Dragon Roosts | 任何人 —— 它们是 Neutral Passive |
| `Aall` | "Allied Building" | 四个种族商店：Arcane Vault `hvlt`、Voodoo Lounge `ovln`、Ancient of Wonders `eden`、Tomb of Relics `utom` | 所有者及其盟友 —— 这是 WC3 的商店共享 |

`SimWorld.canUseShop(shopId, player)`
是那条规则，
且每条商店路径都过它：
命令卡、
顾客名单、
Select User、
种下头顶箭头的采纳 pass、
购买、
雇佣一个单位、
和典当
（后者问 `shopServes`
—— 单是阵营那一半
—— 因为 `canPawnAt`
刻意读 `Apit` 技能
而非货物清单，
于是一个空货架的 Marketplace
照样收）。
阵营来自结盟矩阵，
于是一个脚本的
`SetPlayerAlliance`
在它开合一场战斗的同一 tick
开合货架，
而一次被撤销的结盟
把顾客箭头一并带走。

**拒绝点击只是一半。**
命令卡**只**为你能交易的一家商店构建，
因为否则选中敌人的
Arcane Vault
会把他们的存货计数、
补货时钟和科技门
摊在你面前
—— 一次点击的侦察。
一家外国商店的卡
与一次外国商店的购买
是同一个问题问两遍，
这正是为什么它们向同一个函数问它。

## 不可丢弃：一件不能离开物品栏的物品

`SetItemDroppable(item, false)`
是一个逐 **ITEM** 标志，
而安装在设置它的 GUI 动作旁
说它意味什么
（`UI\TriggerStrings.txt`）：

```
SetItemDroppableBJ="Make Undroppable"
SetItemDroppableBJHint="An undroppable item cannot be removed from a Hero's inventory
                        once it has been picked up."
```

**"Removed from the inventory"
比丢下按钮更宽，**
而那是整条规则：
丢下它、
交给另一个英雄、
和卖回商店都被拒，
且一个非英雄物品栏持有者死时
带着它一起下去、
而非把它撒出去
（一个 **HERO** 反正从不撒任何东西
—— 它穿过死亡与复活
保留它的物品栏）。
在**槽**之间挪它
不是一次移除、被放着不管。
四道门都问一个谓词
`SimWorld.mayLeaveInventory`。

该标志两个来源、
按此顺序：

* **物品实例**，
  若一个脚本谈过它
  （`SimWorld.setItemDroppable`、
  键控在 **ENTITY** id
  —— 一个 `SimItem`/`HeldItem` id，
  即一个 JASS `item` 句柄所代表的东西）；
* 否则**类型自己的
  `ItemData.slk` `droppable` 列**。
  恰好**一**件原生物品清着它
  —— `soul`，"Soul"
  —— 于是实际上游戏里
  每件不可丢弃物品
  都是从一个触发器变成那样的。

报告它的例子是人族战役第一章。
`ledg`，Gerard's Lost Ledger，
附带为一件完全普通、
可丢弃的物品；
Human01 自己的
`Ledger Is Picked Up` 触发器
才是把它钉在 Arthas 上的东西：

```
call CreateItemLoc( 'ledg', GetRectCenter(gg_rct_Menag) )
call SetItemInvulnerableBJ( udg_Ledger, true )
…
call SetItemDroppableBJ( udg_Ledger, false )     // Ledger Is Picked Up
```

该标志过去与
"只有脚本观察"的其余逐实例物品标志
（`SetItemVisible`、
`SetItemInvulnerable`）一起
活在 JASS 句柄上
—— 对那些是诚实的，
因为这里一个地面物品
既不可隐藏也不可摧毁，
而对这一样是错的，
因为这一样是玩家会撞上的规则。

## Dropped When Carrier Dies：
一个死英雄放开什么

一个死去的**非英雄**携带者
撒出它持有的一切。
一个 **HERO** 穿过死亡与复活
保留它整个物品栏，
除那些 `ItemData.slk` **`drop`**
列为 1
（"Dropped When Carrier Dies"、
对象编辑器码 **`idrp`**
—— 别与 **`idro`**、
即 `droppable` 混淆）。
恰好五件原生物品设它：
夺旗旗
`flag`、`nflg`、`oflg`、
`uflg` 和 `btst`。
`SetItemDropOnDeath(item, flag)`
逐 **ITEM** 覆盖它、
与 `SetItemDroppable`
同样方式
（`SimWorld.setItemDropOnDeath`、
键控在 entity id）。
两样仍把物品留在身体里
（`SimWorld.dropInventory`，
议题 #231）：
一件不可丢弃物品按上面的提示留下，
且一个 **ILLUSION** 什么都不丢，
因为它的物品栏
是原件物品按 id 的一幅画。

## 单位身上的属性技能

一件物品的属性技能，在**单位**持有它时同样生效，
因为那正是物品安放它的地方。地图在一个单位的 `abilList` 里列一个
（Test of Balance 的 Felguards 被一个 -0.4 的 `AIas` 减速），
或用脚本加上；该地图 1.57 把一层可堆叠物品的每份额外充能
给成一个，数字写进英雄自己的行（`TobStackRecalc`）。
`SimWorld.itemBonuses` 先加单位自己的
（`UNIT_STAT_CODES`，按它持有的等级、由 `abilityDefOf` 读出），
再加背包里的，都过同一个 `addStatRow`。
有意留外的：`AIdd` —— 在单位身上它是 Elune's Grace、由它自己读，
以及**法球**携带的伤害，那一族库存单位是作为自己的攻击持有的。
它们在 `KNOWN_ABILITIES` 里，好让单位生来就带一个，
且不画按钮（标记为物品类）。未复现：那个加 `AIml`、改等级、
再移除它以永久抬高单位生命的旧技巧。

## 可堆叠物品（1.31）

一件**被买到**的物品
也是**被获得**的：
`purchaseItem` 在商店的
`SELL_ITEM` 之后立刻
抬买家的
`EVENT_(PLAYER_)UNIT_PICKUP_ITEM`、
含一个 powerup
—— "Acquires an item"
是一张地图的
"他们买了什么？"触发器
所监听的事件。
只抬 sale 时，
Test of Balance 的 Repair Pillar
（一个其整个效果
是地图 `Tob_Items`
拾取触发器的 powerup）
被付了钱、什么都不做。
Sell 先于 pickup 是**我们的**。

这次 SALE 是**商店**的事件
（"Sells an item (from shop)"，
`UI\WorldEditStrings.txt`）：
它被记在商店所有者名下，
且 `GetTriggerUnit` 是商店，
`GetSellingUnit` 也是；
英雄只有 `GetBuyingUnit`。
Founders of the North 的 Great Chest
在它唯一那件物品被取走后
移除 `GetTriggerUnit()`，
而当这回答的是买家时，
它移除的是玩家的英雄。

`ItemData.slk`
在 1.31 长出一列
`stackMax`
—— "Stats - Max Stacks"、
一张地图对象数据里的 `ista`。
它在直到 2.0.4 的每个原生行上为 0，
于是只有**地图**把它打开
（Test of Balance 在 68 件物品上设它）。
大于零时，
一个单位**获得**的一件物品
把充能倒进它已带着的
同类型之一里、
先第一槽、
到上限
（`SimWorld.stackOnto`）；
每份充能都倒完时
到达者被 **ABSORBED**、
不占槽，
这也是为什么一个满包仍收它
（`itemFits`
是携带物品的
唯一"物品栏满没满"）。
三道门全做
—— 捡起或脚本添加
（`pickUpItem`）、
买（`purchaseItem`）、
交过（`transferItem`）
—— 且一个点名 **SLOT** 的脚本不做。
只有带充能的物品堆叠。
脚本听见
`EVENT_(PLAYER_)UNIT_STACK_ITEM`
（319/318）
带
`BlzGetStackingItemSource`/
`Target`/`TargetPreviousCharges`，
而一次被吸收的拾取
答 `BlzGetAbsorbingItem`。
那次拾取的 `GetManipulatedItem` 是**那一堆**、
带着它新的总数，而不是那个已不存在的到来者：
Test of Balance 的 `Item_Stack` 是一个拾取触发器，
把 `n * GetItemCharges(GetManipulatedItem())`
写进物品自己的技能行，
于是给它到来者时它写到了空处、
而第二份什么也没加（由该地图推断；
没有文件陈述它）。
其余响应的意义是 common.j 自己的
（2.0.4）；
哪一堆先被填
与拾取/堆叠事件的顺序
是**我们的**。
没做：在物品栏里
把一堆拖到另一堆上、
和拆开一堆。

## 战利品不堆叠

一件新的地面物品
落在它吸附的格上，
除非另一件物品已躺在它
48 单位内，
随后落在最近的可走格、
一圈一圈向外到四、
且没有东西那么近
（`SimWorld.freeItemSpot`，
两个数都是我们的）。
那是唯一做此事的地方，
因为一张地图的战利品
经 `CreateItem`
在死亡单位的
`GetUnitX/Y`
到达地面
（编辑器生成的
`ItemTable…_DropItems`、
Blizzard.j 的 `UnitDropItem`），
于是同一只野怪的三本 tome
过去是一个模型。
一个死携带者的物品栏
和 sim 自己的掉落表
本就绕尸体扇开，
现在也彼此让开。
触及范围内无处空闲时
物品躺在被要求处；
`SetItemPosition` 从不挪
—— 一个**放置**物品的脚本
得到恰在那里的它。

## 地上的物品可以被打碎

一个物品是一个 **WIDGET**
（common.j：`item extends widget`、
与 `unit` 和 `destructable` 并排），
而 `ItemData.slk`
给每个原生行 **75** 的 `HP`
（议题 #186）。
躺在地上它可被攻击、打碎；
被携带时根本打不到。

- **只有 Attack 指令打它**
  —— A、随后在物品上一点
  （`attackitem`、
  `SimWorld.issueAttackItem`；
  `RtsController.attackItemAt`）。
  在物品上右键仍是**捡起**，
  且没有东西自动索敌它。
- **谁能**是武器槽自己的
  Targets Allowed：
  一个点名 `item` 的槽
  （`UnitWeapons.slk` 837 行里的 571
  —— Footman、Rifleman、
  Archer、Mortar Team …）。
  四种送达全到它：
  一次近战打击和 hitscan
  在开火帧落，
  一枚导弹飞到物品的点
  （`spawnItemMissile`）、
  一发炮弹在它上炸
  （`SimProjectile.itemId`）。
- **无伤害表。**
  `armor` 列是一个**音效**
  （273 行全是 `Wood`），
  与树的一样，
  于是那次掷骰整份落
  （`damageItem`）。
  到 0 时物品
  在它躺处播它的 Death 动画。
- 它每次被放下又满，
  `SetItemInvulnerable`
  拒绝每次打击，
  且 `GetWidgetLife`/
  `SetWidgetLife` 读写它
  （`ItemSnapshot.life`、
  `setItemLife`）。

## 在柜台前英雄压过携带者

一家商店的默认买家
是第一个带物品栏、
进入其触及的单位，
且是粘的（`tickShopBuyers`）。
一个例外：
商店自己采纳的
**非英雄**携带者
让位给同一玩家
走过来的一个英雄。
一个玩家**挑中**的携带者
（Select Hero / Select Unit）
被记为一次 pick
（`shopBuyerPicked`）、
且从不被挤走。
Angel Arena Allstars
是需要它的地图
—— 每个玩家的
"Item Stock" 桶
（`h01B`、
一个 `AInv` 物品栏）
整局站在六家基地商店的触及内、
并把英雄在那儿买的一切
都收了货。
那条规则是观察到的行为、
不是一个数据字段。
`unitSalePatron`
同样方式偏爱英雄。

## 一个瞄向**物品**的法术

一个其 Targets Allowed
点名 `item` 的单位目标技能
可瞄向一件物品：
地上的一件、
或施法者**自己**口袋里的一件
（ Targeting 光标
落在物品栏按钮上）。
指令在 `targetId` 旁带
`itemId`
（物品 id 是自己的 id 空间），
随后这次施法
被当作一次瞄向物品所在的点的
点施法来走与计时
（`SimWorld.castItemTarget`），
而法术事件答
`GetSpellTargetItem`。
一个点名 `item`
且没别的种类的行
以 [Errors] `Targetitem`、
"Must target an item."
拒绝一个单位或裸地。
Allstars 的 "Send Item"
（`A0AQ`/`A05A`、
带 `targs1 = item` 的 Channel）
是它为之存在的法术；
其触发器搬
`GetSpellTargetItem`
所点名的东西。

## Items Lab 定下的东西

[Items Lab](../../tools/items-lab/README.md)
在真实 1.30.4 客户端上
和在 OpenWar3 里把每件物品都玩一遍、
再比较两者。
它的 "What it showed" 是在那里读出的规则清单；
其中决定代码该放在哪儿的：

* **Amulet of Spell Shield 是英雄上的一口时钟**
  （`SimUnit.spellShieldCooldown`），
  不是 buff、也不是物品的；
  Rune of Shielding 才是 buff。
  `consumeSpellShield` 在法术**落地**处被问：
  瞄向的由 `applySpellEffect`、
  链或溅射的则由 handler 逐具身体地问
  （`SpellApi.shielded`）。
* **True Sight 在抵达后半秒醒来**
  （`DETECT_WAKE`），
  并达到被借予携带者视野的任何人。
* **召唤物站在一条螺旋上**，
  绕着一个点、在施法者前方 200
  或他所瞄准处
  （`MapViewerScene.summonSpot`）。
  没有扇形。
* **一次把物品用空的使用**
  先抬 USE、再抬 DROP；
  一个 powerup 先抬 PICKUP、再抬 DROP。
* **Wand of Neutralization 瞄出的驱散**
  需要有东西可驱
  （`targetRules.ts`、`dispellable`）。

## 三行需要贴近读的

**`AIrb` Rune of Rebirth。**
它那行什么都没带
—— 无时长、无 data、
一个 buff（`BIrb`）
—— 而它的 Ubertip
*"Places the monster that held
this rune under your control"*
读起来像野怪还活着。
它不在：
符文在野怪死时掉落，
于是是野怪的**尸体**站起来。
一张落地的符文
被匹配到它旁边的死亡
（`SimWorld.tagRebirth`
—— 短触及和几秒、
**我们的**，
同时抓一张掉落表
和一张地图的死亡触发器），
而捡起它
在它倒下处把那只野怪
重新立起、
完整且归捡的人、
在 `[BIrb] Effectart` 里
（`SimWorld.itemRebirth`）。

**`Amec` Mechanical Critter。**
它那行不点名单位
—— `UnitID1` 是空的、
且安装里任何地方
都不存在一个叫
"Mechanical Critter" 的单位类型
—— 于是 critter 是**地图**已有的
（`SimWorld.itemMechanicalCritter`）。
数据确实说的是
哪些 critters 属于哪张地图：
每个 critter 行带一份
`UnitBalance.slk` `tilesets` 清单
（Sheep `L,F,W,Y,X,V,Q,J`、
Penguin `I,N`、
Rat `D,G`），
于是池是
为地图 tileset 列出的
会走的 critters
（`UnitData` race `critters`、
`movetp` foot）、
一个从 sim 的 rng 挑、
永久且归玩家。
**引擎挑哪一个是我们定的**
—— 没有文件说。
一张把 `UnitID1` 填上的自定义地图
得到它点名的那个 critter。

**`Aspb` Spell Book。**
`DataA "Spell List"` =
`AEer,Adis,Aroa`、
`DataC/DataD
"Minimum/Maximum Spells"` = 3、
`DataE "Base Order ID"` = `spellbook`。
它不是一个效果、
而是一张**子命令卡**：
按钮开第二页、
装着所列技能，
单位在持有书期间拥有它们
（`AbilityDef.bookSpells`）、
且它们只在那页上显示。

也被标出而非猜的：
**`Aste` Wand of Mana Stealing**
复用 Death Pact 的元数据块
（`Udp1..5`、
"Life Converted to Mana"、
"Mana Conversion As Percent"），
那描述的是一个不同的技能。
`DataA` = 50
被读作平摊 50 蓝、
依物品自己的 Ubertip；
引擎是否把它当百分比
要一次实测。

以及一处刻意的简化、
在其 handler 处注明：

* **Cyclone**（`AIcy`）
  以一次眩晕加一次无敌
  按住它的受害者、
  而非改单位*是什么*。
  一次真正的 cyclone
  仍可被 **AIR** 单位射；
  我们的完全打不到。
  翻 `flying`
  会为那段时长
  重新安置单位的寻路。

**Cloud**
（`AIfg`、
Dragonhawk Rider 的 `Aclf` code）
过去是第二个、
一个必然的 `miss`；
它现在 exact：
其 `DataA`
是 Silence 一族的
"Attacks Prevented" 位字段，
而 2 单是远程攻击，
于是一座被云的塔
照样施法、训练和研究
（`Aclf` handler）。
四列全都被读，Cloud、Silence 和 Drunken Haze 一视同仁
（`silenceStates`，sim/spells.ts）：
一张地图的 Cloud 单凭它的数字就是另一个法术。
Test of Balance 的 Smoke Bomb（`A0NW`）清掉 DataA、
设 miss 概率 1 和一个 -0.4 的移动修正。
注意符号：**负**修正在 Cloud 行上是减速，
**正**修正在 Drunken Haze 行上是减速。

## 参见

- [`abilities-audit.md`](../abilities-audit.md)
  —— 生成的覆盖表
  （`pnpm data:audit`）
- [`wc3-data-formats.md`](../wc3-data-formats.md)
  —— `ItemData.slk` /
  `ItemFunc.txt` /
  `ItemStrings.txt` /
  `ItemAbilityFunc.txt` 在哪
- [`computer-plus.md`](../computer-plus.md)
  § "Items: buying them, and pressing them"
  —— AI 那一半：
  Computer+ 按哪个按钮、何时，
  以及它买什么

## 一次按下是一次**施法**

`SimWorld.pressItem`
是唯一一道门，
而引擎在一个效果周围做的
一切都在那儿：

- **`SPELL_*` 事件。**
  CHANNEL、CAST、EFFECT、
  FINISH 和 ENDCAST
  为一次按下被抬起、
  恰如为卡外一个技能，
  以**物品**的技能作
  `GetSpellAbilityId`。
  一张自定义地图的物品
  是 EFFECT 上的触发器
  （DotA 的全是），
  于是没有它们
  每一个都把充能花在空处。
- **一个没有我们的效果的技能
  仍被施放**
  —— 充能、冷却和事件。
  而一个什么都不恢复的
  restore 行
  （DotA 的 Smoke of Deceit、
  带空 DataA 的 `AImr`）
  是地图的空白、
  不是一次没活可干的恢复：
  它从不被满条拒绝。
- **蓝。**
  一次按下花它那行的 `Cost1`
  （`itemReadyError` 说
  "Not enough mana."）。
- **一次 channel 被按住**
  （`holdItemChannel`）：
  一个 code 在 `CHANNELED` 里的行
  把使用者放到 cast 指令上
  该行的长度，
  而一条指令、
  一次眩晕或一个 `PauseUnit`
  打断它并抬 ENDCAST。
  DotA 的 Scroll of Town Portal
  正是为此是 `ANto`
  （Tornado）；
  原生有
  Horn of the Clouds
  （"Allows the Hero to channel
  the Cloud ability"）。
- **瞄向一棵树**
  （`aimsAtTree`）：
  点击挑中树干、
  像一次采集点击那样闪它，
  并够到它的方块
  而非其中心。

## 一个物品栏按钮是一个目标，
且脚本在效果之前听见施法

一张地图的物品能倚靠的两条引擎规则，
两者都在 DotA 的
Scroll of Town Portal
（`A137`、
一个 Targets Allowed 是
`allies,…,item,…,structure`
的 Channel）上找到。

**在一个物品正被瞄准时
点一个物品栏按钮
点名那个 ITEM**
—— 对一个其技能
根本可瞄向物品的物品
（`SimWorld.aimsAtItems`、
它那行自己的 `targs1`）。
含被 armed 物品自己的按钮，
那正是双击是什么。
施法随后带一个物品目标
（`GetSpellTargetItem`；
`useitem` 指令的 `itemId`）。
它是地图们建
"双击自施"的惯用法：
DotA 6.83 的 Force Staff
和 Lotus Orb 读
`if GetSpellTargetItem() != null then
set target = GetTriggerUnit()`。
一件原生物品不点名 `item`，
于是一张原生 Scroll of Town Portal
保留引擎自己的双击
（最近的大厅）。

**`SPELL_CAST` 在效果之前送达，
对一次其效果是脚本自己的按下**
（`SimWorld.castNoted`、
`pressItem`），
而一个脚本自己的 `UnitUseItem*`
从调用内部发它的 SPELL 事件
（`NativeCtx.flushSpellEvents`）。
卷轴的设计需要两者：
在带物品目标的 SPELL_CAST 上
它停住英雄、
在泉水处**再**用一次卷轴、
随后抬一个标志；
在标志立着的 SPELL_EFFECT 上
它落下标志、
并交回一份 `Cost1`。
于是第二次使用
得发现卷轴没被花、
它的 EFFECT 得在标志抬起**之前**跑、
且第一次按下的 EFFECT
仍得随后被抬
（收它的蓝、不收第二份充能）。
若一次按下的每个事件
都排在一个已花掉卷轴的效果之后，
那些一样也成立不了。

**一个 null 物品、
从单位自己的物品施法内部问，
就是正被施法的物品**
（`SimWorld.unitUseItem`、
`itemInCast`）。
**推断**、
且来自一个例子：
DotA v6.71b AI 的触发器
用 `YZ4(u, D94)` 查卷轴
—— 物品表的 **INDEX**（181）
—— 而脚本里别的每次调用
都传 `BV[D94]`、
即物品 **TYPE**。
那个查找在任何引擎上都返回 null，
于是脚本实际跑的是
`UnitUseItemTarget(u, null, fountain)`。
在原版客户端上、
就在这个文件、
双击仍把英雄送到他的泉水
（开发者的观察），
而那第二次使用
是脚本里唯一能做到的
—— 于是游戏把它解为他手里的卷轴。
在一个物品施法之外、
null 物品什么都不是、
与从前一样。
在未改动的地图上，
英雄现在以一份充能
和一份 `Cost1`
从任意口袋
落在距泉水 120 单位处。
这**没有**定的是：
若不是正被施法的那个、
真实游戏会挑哪一口袋
（可能是第一槽）；
一次从第三槽、
在另一件物品后双击的卷轴
就是那个测试。
