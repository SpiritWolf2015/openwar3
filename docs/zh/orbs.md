# 法球效果

[English](../orbs.md) | 简体中文

一个**法球效果**是一种*攻击修饰*：
骑在单位普通打击上的东西，而不是被施放出来的。
名字来自法球**物品**，
但这一族远比商店宽
—— 箭技能、Dryad 的 Slow Poison、
Spell Breaker 的 Feedback、
Frost Wyrm 的 Frost Attack
和 Mask of Death 的吸血都是法球
—— 而把它们全绑在一起的那条规则是：

> **一次打击只能骑一个法球效果。**

一个英雄带六个法球不叠加；
其中五个什么都不做。
这正是它需要一个子系统、
而非五个独立处理器的全部理由。

实现：[`src/sim/orbs.ts`](../../src/sim/orbs.ts)
（家族、层级、挑选器），
[`src/sim/world.ts`](../../src/sim/world.ts)
里的 `resolveOrb` / `applyOrbEffect` /
`orbAttachments`，
[`src/render/mapViewer.ts`](../../src/render/mapViewer.ts)
里的 `collectOrbAttachments`。
由 `tools/tests/sim-orb-test.cjs`（`pnpm sim:test`）核对。

## 优先级阶梯

直接取自 [Liquipedia 的 Orb 页](https://liquipedia.net/warcraft/Orb)
的 § Priority，按它自己的顺序：

1. **箭**有最高优先级
2. **Mask of Death** 在所有物品里优先级最高
3. **物品**的优先级高于**被动技能**
4. 所有法球优先级相同
5. 若多个法球在同一物品栏里，它们的**位置**决定哪个生效

Liquipedia 没说*哪个*位置赢。
[Items Lab](../../tools/items-lab/README.md)
在真实 1.30.4 客户端上说了：
**最低槽**里的法球搭上那一击，
原生法球的每一对组合都如此。
是槽、不是新旧：
把第一个法球丢下再捡回来，
让它成了两者里较新的那个，
它仍从自己的老口袋里赢。
（[r/warcraft3](https://old.reddit.com/r/warcraft3/comments/1ewa65h/do_two_orbs_cancel_each_others_effect/)
里一份玩家的报告说的相反，
槽 2 压过槽 1，
实验室出来之前我们一直照它做。）

两个值得直说的后果，
因为正是玩家搞错的那些：

* 一个开着 Searing Arrows 的月之女祭司，
  包里任何法球都*不*给她好处。
  把箭关掉（或耗光她的蓝）法球就接管
  —— 施法者付不起的箭根本不是候选。
* 给一个 Dryad 一个法球，
  只要她带着它就把她的 Slow Poison **关掉**。

## 什么**不**互斥

一个法球给出的两样东西是**携带**它的属性，
阶梯从不看它们。

**平摊伤害加成。** 每件法球物品的 tooltip
都把它写成一个携带属性
—— *"Adds 5 bonus damage to the attack of a Hero when carried"*
（`Units\ItemStrings.txt`，`oven`）
—— 即一行 Claws of Attack。
reddit 那帖说同样的话：
*"1) flat attack bonus… will always stack.
It will function as a claw."*
所以三个法球在表上确实是 +21 伤害，
外加一个效果。
它求和在 `itemBonuses`、不在法球路径里。

**对空攻击。** *"The Hero's attacks also become ranged
when attacking air"* 一旦你注意到
**每个英雄都附带第二把休眠武器**，
就是纯数据：

| | 槽 1 | 槽 2 |
|---|---|---|
| `Hpal` Paladin | 100 射程、近战、`ground,structure,debris,item,ward` | 500 射程、追踪导弹、**`…,air,…`** |
| `Obla` Blademaster | 100 射程、近战、无 `air` | 500 射程、追踪导弹、**`air`** |

`weapsOn = 1` 让槽 2 关着。
法球经 `DataE` 把它打开，
而 `Units\AbilityMetaData.slk` 的行
**`Iob5`** 把 `DataE` 命名为
**"Enabled Attack Index"**（0..2），
每件法球物品都把它设为 `2`。
Mask of Death 完全不带 `Iob5`
—— 这恰恰是为什么它是唯一**不**让
近战英雄打到空的"法球"，
那帖还得为此纠正一位发帖者。

**那个休眠槽持有英雄的 `Missileart`，
且是个陷阱。** 一个近战英雄的 UnitFunc 行
带一个投射物模型
—— `Ewar` Warden → `WardenMissile.mdl`、
`Edem` Demon Hunter → `DemonHunterMissile.mdl`、
Brewmaster 和 Gargoyle 同理
—— 而它属于**槽 2**，
即法球唤醒的那一发。
那些模型在安装里**别处都不出现**：
没有技能、没有其他单位。
于是"这行点名了导弹，所以这单位会射"
会给一个近战英雄一支真实游戏从不投出的投射物，
外加那枚导弹的命中音、而 WC3 一个都不播
（Warden 的 `unitUI` `weap1` 是 `_`
—— 她可听见的打击是她模型自己的 SND 事件）。
做决定的列是**按槽的 `weapTp`**：
`normal` 是近战、完全不显示美术，
`instant` 是远程 hitscan、
其美术是被击单位上的一次性爆发
（全部六个原生 `instant` 槽
都点名一个只含单独 "Birth" 序列的
`*Impact.mdx` —— 飞行中没什么可循环的），
而只有 `missile`/`msplash`/`mbounce`/
`mline`/`artillery`/`aline` 这些种类才飞。

那条规则恰好活在一个函数
**`slotMissileArt()`**（`src/data/units.ts`）里，
槽保留它*所声明*的 `Missileart`，
好让一张地图挪动答案之后能重问这个问题。
它的同伴 **`syncPrimaryWeapon()`**
从各槽重新推导一个 def 的平摊 `attack*` 摘要，
并在加载时和一份 `war3map.w3u` 落地后都跑
—— 于是一个原生英雄、
一个调过参的、和一个全新自定义单位
都由同一行裁定，
且 `ua1w`（weapTp）/ `ua1m`（Missileart）/
`uaen`（weapsOn）覆盖全经它流过。
见 `src/data/enums.ts` 的
`isRangedWeapon`/`launchesMissile`
和 `tools/tests/sim-missile-art-test.cjs` 的两半。

## 家族

| 代码 | 谁 | 命中时做什么 |
|---|---|---|
| `AHfa` | Searing Arrows（PotM，`ACsa` 野怪） | `DataA` 额外伤害 |
| `AHca` | Cold / Frost Arrows（Naga `ANfa`、Skeletal Marksman `ACcw`） | `DataA` 额外伤害，`DataB`/`DataC` 移动/攻击减速 |
| `ANba` | Black Arrow（Dark Ranger，`ACbk`） | `DataA` 伤害；带标记死掉的受害者以 `UnitID1` 起身 —— **箭本身**杀死的那个也会（`SimWorld.arrowBlow`，跨这一击带过去：标记只落在仍站着的单位上，所以过去一只被箭一发秒掉的野怪不留骷髅） |
| `ANia`/`ANic` | Incinerate（Firelord） | `DataA` × 叠层数；烧死的单位被**焚化** —— 无尸体、buff 的 `[BNic] Specialart` 爆发，且 `DataF` 秒后在 `DataC` 范围内 `DataB`、在 `DataE` 范围内 `DataD`，打向 Firelord 的敌人 |
| `Afak` | Orb of Annihilation（Destroyer；`ANak` Quill Spray） | `DataA` 伤害 + 它的三段 splash：`DataD` 内全额、`DataE` 内 `DataB`、直到 `Area1` 为 `DataC`（议题 #366） |
| `AEpa` | Poison Arrows | `DataA` 伤害 + 毒 |
| `Aspo` | Slow Poison（Dryad；`AIsz` = Assassin's Blade） | 毒 DoT + 减速 |
| `Aven`/`Apoi`/`Apo2` | Envenomed Spears（Wind Rider）、Poison Sting、Orb of Venom 的一半 | 毒 DoT |
| `Afbk` | Feedback（Spell Breaker、Arcane Tower `Afbt`） | 烧蓝、把它作为伤害打回去 |
| `Afra`/`Afrb` | Frost Attack（Nerubian Tower、Frost Wyrm、Blue Dragons） | Slowed buff |
| `AIva` | Mask of Death / Killmaim 吸血 | 治疗所造成伤害的 `DataA` |
| `AIfb` | Orb of Fire / of Kil'jaeden（`AIgd`） | `Area1` 内 splash |
| `AIob` | Orb of Frost | `Dur1` 的 Slowed buff |
| `AIcb` | Orb of Corruption | `Dur1` 内 `-DataB` 护甲 |
| `AIlb` + `AIlp` | Orb of Lightning（RoC） | 伤害加成 + 一次净化 |
| `AIpb` + `Apo2` | Orb of Venom | 伤害加成 + 毒 |
| `AIsb` | Orb of Slow / of Lightning（TFT，`AIll`）/ of Darkness（`AIdf`） | 一次**概率**去跑一个 "Effect Ability" |

一个毒行点名**两个** buff
（`Bspo,Bssd`、`Bpoi,Bpsd`），
"(Non-stacking)" 和 "(Stacking)"，
两者共用一份美术：
一枚导弹落第一个、一次近战挥击落第二个，
而 Poison Arrows 总落第二个
（`applyPoison`；1.30.4 客户端，
`tools/items-lab` E 534、H 740–847）。

那张表里有两种形状值得说清。

**一件物品的法球可以有两半。**
Orb of Venom 的 `abilList` 是 `AIpb,Apo2`
—— 伤害加成与毒 ——
而 RoC 的 Orb of Lightning 是 `AIlb,AIlp`。
它们是一个法球、必须同赢同输，
于是 `resolveOrb` 把一件物品的法球技能
当作一个**集合**处理。

**"Effect Ability" 法球完全是数据。**
`AbilityMetaData.slk` 给它们的列命了名：
`Iob2`/`Iob3`/`Iob4` 是
*"Chance To Hit Units / Heros / Summons (%)"*，
而 `Iobu`（`UnitID1`）是
*"Effect Ability"*。
于是一个通用包装覆盖三者，
而每一个*是什么*住在自己的行里：

| | 概率（单位 / 英雄 / 召唤物） | Effect Ability |
|---|---|---|
| `AIsb` Orb of Slow | 15 / 5 / 35 | `AIos`（代码 `Aslo` —— Slow） |
| `AIll` Orb of Lightning | 30 / 10 / 30 | `AIpg`（代码 `Aprg` —— Purge） |
| `AIdf` Orb of Darkness | 100 / 100 / 100 | `ANbs`（召一个 Dark Minion） |

由于 `AIos` 和 `AIpg` 带真实法术代码，
它们经普通法术路径派发
—— 无蓝、无冷却；法球已经付过。

## 数据里**没有**的数字

* **通用 Slowed buff（`Bfro`）**
  —— 由 Frost Nova、Frost Armor 的寒意、
  Frost Attack、Frost Breath
  （它把自己 splash 触到的一切都冻上，
  不只是被瞄准的那个单位）
  和 Orb of Frost 共用。
  那些行没有一个带量级
  （`AIob` 的 Data 列只有伤害、别无其他；
  `Afra`/`Afrb` 的是空的），
  所以它是引擎内部的：
  **50% 移动、25% 攻速**，
  取自 Liquipedia 的
  `Template:Infobox_Buff/Slowed`。
  持续时间*是*数据
  （Orb of Frost 3s / 英雄上 1s、
  Frost Attack 5s、Frost Wyrm 10s / 3s）。
* **毒不致死** —— *"The poison damage is
  8 damage per second and is non-lethal"*
  （Liquipedia，Orb of Venom）。
  一个毒 DoT 停在 1 hp；
  普通 DoT（Liquid Fire）会杀。
* **Orb of Corruption 在它所骑的那一击
  之前**先剥护甲
  —— *"The armor reduction happens,
  before the damage of the hero is dealt"*
  （Liquipedia，Orb of Corruption），
  这正是为什么一场战斗第一下就落在
  已减过的护甲上。
  因此有 `applyOrbArmorFirst`，
  跑在 `applyDamage` 之前，
  而其余一切跑在它之后。
* **一次打偏的挥击什么都不带**
  —— *"Missing an Attack does not trigger the reduction"*
  （同页）。`applyOrbEffect` 在这一击造成 0 时退出。

## Stacking Types —— 说明什么*会加*的那一列

两个来源的同一种毒：
它们相加，还是第二个只刷新第一个？
数据回答了它。
`AbilityMetaData.slk` 给行
`Spo4` / `Poi4` / `Poa5` / `Hca4`
类型 **`stackFlags`**，
而 WorldEditStrings 给各 bit 命了名：

| bit | `WESTRING_UE_STACKFLAGS_*` |
|---|---|
| 1 | Damage |
| 2 | Movement |
| 4 | Attack Rate |
| 8 | Kill unit |

| 技能 | 值 | 读作 |
|---|---|---|
| `Aspo` Slow Poison、`Aven` Envenomed Spears、`Apo2` Orb of Venom | **1** | DoT 在攻击者之间叠加，减速不叠 |
| `AHca` Cold Arrows | **7** | 一切都叠 |
| `AEpa` Poison Arrows | **0** | 什么都不叠 |

那个 `1` 恰好是 Liquipedia 的
Orb of Venom 页独立陈述的
—— *"The poison damage stacks,
if the orbs are carried by different Heroes."*
所以 `applyPoison` 在 Damage bit 置位时
按**攻击者**给 DoT 做 key，
否则按技能。
减速那一半按技能做 key，
除非该行设了 Movement (2) 或 Attack Rate (4) bit
—— 没有原生毒设它、地图可以 ——
那样它也按攻击者做 key并带上那些 bit
（`SimBuff.stacks`）：
`recomputeStats` 在每个带标志的轴上
**相加**可叠减速，
并取该和与其余中最强者里的较大者
（议题 #368）。
没有这些 bit 时减速取最强者，与从前一样。
Cold Arrows 的 `7` 由它自己的处理器读、
不在这里。

法球的 buff 组名**不带冒号**
—— 冒号对渲染器的 persistent-FX pass
意味着"光环，且前半段是它的技能代码"，
而这些没有一个是光环。

## 一次打击可以把法球带**给**谁

两道门，
且都是技能自己的 `targs1`、
而非法球代码裁定的任何东西：

* **绝不打友方。** 这一族没有成员列出
  `friend` 或 `self`
  —— Cold Arrows 是
  `air,ground,enemy,neutral`、
  Searing Arrows 是
  `air,ground,structure,enemy,neutral`、
  Black Arrow 同理。
  物品法球根本不点名阵营
  （`ground,air,ward`），
  于是由家族规则覆盖它们：
  `resolveOrb` 在收集任何候选之前
  直接拒绝非敌对目标。
  这一下仍落地 —— 作为一次**普通攻击**，
  不花蓝、不消耗瞄准射击。
* **然后是种类**，经每次施法所用的同一个
  `targsKindError`
  （[`src/sim/targeting.ts`](../../src/sim/targeting.ts)）。
  两种箭正是在这里分道：
  Searing Arrows 列出 `structure`
  并点燃一座塔，
  Cold Arrows 不列、光秃秃落在它上面。
  *"vampiric does not drain buildings"*
  也免费从这里来
  —— Mask of Death 的 `AIva` 是
  `air,ground,enemy`。

这道门要紧，因为有**两条进来的路**
且它们过去意见不一。
一支手动瞄准的箭是一次施法：
它在 `issueArrowShot` 跑之前过
`castableTarget`。
一支**自动施法**的箭骑上单位抛出的
任何一击，而那条路什么都不问
—— 于是开着自动施法的 Cold Arrows
冻住了一个它自己的数据禁止的单位。
一个谓词，两道门。

## 在出手时裁定，在落地时应用

对一个远程攻击者这两者相隔一段飞行，
而法球必须在**发射**时裁定，
因为*法球拥有那枚导弹*：
这一族每个成员都带自己的 `Missileart`
（Searing Arrows 的火箭、
Orb of Frost 的 `LichMissile`、
Mask of Death 的 `NeutralizationMissile`）。
在发射时换导弹美术、在命中时重新裁定
可能意见不一，
所以被选中的法球随投射物同行
（`SimProjectile.orb`）。
每发的蓝也在发射时扣：
一支已离弦的箭无论命不命中都已付过。

导弹美术也是社区自己检验成员身份的办法
—— *"give it to a ranged unit and
see if it changes the missile art"*
（[hiveworkshop, "Orb Abilities"](https://www.hiveworkshop.com/threads/orb-abilities.83426/)）。

## 戴在单位上的美术

一件法球物品同时点名模型和骨头：

```
[AIfb]  Targetart    = Abilities\Spells\Items\AIfb\AIfbTarget.mdl
        Targetattach = weapon
        Specialart   = Abilities\Spells\Items\AIfb\AIfbSpecialArt.mdl
        Specialattach = chest
```

**`Targetart` 在这里不是命中特效，
尽管名字像。** 从安装里解析模型把这点定了
—— `AIfbTarget`、`AIobTarget`、`AIlbTarget`、
`OrbVenom`、`OrbCorruption` 和
`OrbDarkness` 各含单个**循环 `Stand`** 序列，
没有任何一次性爆发会这样。
它们是骑在携带者武器手上的发光球体，
而 `Targetattach` 是附着节点
（每个英雄模型上的 `"Weapon Ref"`）。
Mask of Death 把反例写明白了：
`Targetart=` 后面什么都没有
—— 没有法球、没有可戴的东西。

戴一个**不**互斥 —— 带三个法球显示三个，
因为携带不向优先级阶梯问任何东西。
`World.orbAttachments` 返回那份列表，
渲染器把它喂进 buff 美术所用的
同一个 persistent-FX 池，
于是一个找到的节点意味着模型挂在骨头上、
随挥击一起动。

`Specialart` **才是** proc
—— 被击单位上的闪光
（Orb of Corruption 的缎带、
Mask of Death 的 `VampiricAuraTarget`、
Feedback 的 `SpellBreakerAttack`）。
Orb of Fire 的是个空桩：
`AIfbSpecialArt.mdx` 有一个 `TEXS` 块、
完全没有几何体，于是它什么都不画，
而那是文件自己造成的、不是我们。

## 已知偏离

Liquipedia 记载了三个
"Effect Ability" 法球
（Slow、Lightning、Darkness）里的一个 **bug**：
攻击者在闲置时自动索敌到目标、
或在 Stop / Hold Position 下，
包装器不触发 ——
但在 Attack-Move 和 Patrol 下会。
我们在每次合格的命中上都触发它。

## 参见

* [`docs/spell-fx.md`](../spell-fx.md)
  —— 五种呈现机制，
  以及为什么 buff 的美术活在 buff 行上
  而非技能上
* [`docs/wc3-data-formats.md`](../wc3-data-formats.md)
  —— 各张表在哪，以及 `AbilityMetaData`
  如何给 `DataA..I` 列命名
