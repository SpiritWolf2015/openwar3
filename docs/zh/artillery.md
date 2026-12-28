# 攻城武器

[English](../artillery.md) | 简体中文

Mortar Team、Demolisher、Meat Wagon、
Glaive Thrower（以及野怪投石车、
Cannon Tower 的第一个槽）：
每一个 `weapTp` 为 `artillery` 或 `aline`
的武器槽（`isArtillery`，`src/sim/world.ts`）。
让它们区别于其他每个远程单位的，
几乎全是安装里的**数据**，
外加 Liquipedia 陈述而没有任何文件写明的四条规则。

来源，按胜出顺序：

- **UnitWeapons.slk** —— `weapTp`、`minRange`、
  三个环 `Farea`/`Harea`/`Qarea`、
  它们的份额 `Hfact`/`Qfact`，
  以及 `splashTargs`。
- **UnitFunc.txt**（`Units\*UnitFunc.txt`）
  —— `Missilearc`，一份像 `Missileart` 那样按槽的列表。
- **Units\CommandFunc.txt / CommandStrings.txt 的 [CmdAttackGround]**
  —— 按钮：`Art=CommandAttackGround`
  （war3skins `[Default]` → `BTNAttackGround.blp`；
  四个种族孪生被注释掉了）、
  `Buttonpos=3,1`、`Hotkey=G`，
  以及定义该指令的 Ubertip：
  "fire at the targeted area of ground until they are told to stop or are given another order."
- **Liquipedia**，经其 API 读取（见 REFERENCES.md）：
  *Weapon Types*（Artillery）、*Mortar Team*、
  *Demolisher*、*Meat Wagon*。

## 炮弹飞向**地面**

一发是对着目标在出手时所站的点抛出
（`SimProjectile.area`）并在那里炸开，
于是目标可以从它底下走开：
"Artillery attacks can be actively dodged,
as they do not target units, but areas."
一支追踪箭没法这样躲；一发炮弹可以，
而 LAN 客户端的副本收到的是那个点、而非单位
（`snapshot.ts`）。

## 抛物 —— `Missilearc`

`src/sim/missile.ts` 是 sim 所飞的每枚导弹
（以及客户端在两份载荷之间的显示副本）
计算高度的唯一一处。
相对笔直的发射→命中线，峰值是
`arc × distance`，
落在一条两端为 0 的抛物线上；
平面速度无论 arc 都是 `Missilespeed`，
于是高抛不花时间。
文件陈述的是数字而非曲线
—— 曲线是社区的模型
（Hive 导弹系统的
`4·h·x·(d−x)/d²`），
所以哪天真去实测了客户端，
答案就写进那个文件。

| 单位 | `Missilearc` |
|---|---|
| Mortar Team、Demolisher、Cannon Tower、野怪投石车 | 0.35 |
| Meat Wagon | 0.3 |
| 每张弓（Archer、Guard Tower 的箭槽，…） | 0.15 |
| Glaive Thrower | 0.05 —— 唯一被"射"而非"抛"的攻城弹 |

它适用于**每一**枚攻击导弹、不只是攻城：
箭也有弧，因为数据说它们有。
渲染器沿曲线倾斜模型
（`SimProjectile.pitch`，
mapViewer 里的 `yawPitchQuat`）。

法术导弹取自己那一行的 `Missilearc`
（`AbilityDef.missileArc`，
地图编辑是 `amac`；
该键在五行上拼作 `MissileArc`、
读取不区分大小写）
—— 每个飞一枚的单位目标法术
（`spawnSpellProjectile`）
和画面导弹（`spawnVisualMissile`）：
Acid Bomb 0.4、Hurl Boulder 0.3、
Drunken Haze 0.15，
以及血法师的球体 0.05
（渲染器的球体投掷现在也读那一行）。
Storm Bolt 和 Death Coil 没声明、直飞。
Healing Spray（0.4）和 Cluster Rockets（0.2）
是**抛出的场**（`SpellFieldInit.thrown`、
`spawnSpotMissile`）：
每波的瓶子或火箭是从施法者到圆内各点的
真实导弹，波在它们落地时治疗或伤害
—— 即抛出之后按该行的 `Missilespeed`
走完那段距离 ——
于是火箭波也能从底下走出去。
Healing Spray 按波治疗
（其 Ubertip："each wave heals <DataA> …
to all friendly units in an area"），
以 DataD 作喷雾预算，
超过之后按一份波的份额拆分。
两个例外，都是刻意的：
一个 **WAVE**（Shock Wave、Carrion Swarm）
扫过地面、保持平的，
以及 Mirror Image 仅渲染器的散开
保留它手画的小跳，
因为 `[AOmi]` 没声明 arc，
而字面的 0 会让美术沿地板滑过去。

## 爆炸波及**双方**

`splashTargs` 是爆炸的名单，
同时也是它的**阵营**（`splashAdmits`）。
每条攻城行都读
`ground,structure,debris,tree,wall`
—— 没有阵营词 ——
于是爆炸打中环内的一切，
包括抛射者自己的军队。
Liquipedia 的 Mortar Team 页：
"Mortar Teams will damage your own units
so be careful to prevent them from killing your own army."
那些意为敌人的行会说出来
（Flame-Strike 形爆炸上的 `enemy,neutral`、
Gryphon 那条线上的 `enemy`）。
`notself`（Cannon Tower）只放过射手。

在这之前爆炸只打敌人，
这让每件攻城武器都能安全地打进近战堆。

名单说的是**还有谁**被波及，
从不是炮弹所**瞄准**的那具身体是否被波及。
所有攻城行都可以瞄准 `ward` 和 `item`
（`targs`），
而没有任何 1.30.4 的 splash 名单点名两者
—— 2.0.3 才给活的对战那些加了 `ward`
—— 所以把它读成否决，
会造出一个对着 ward 永远开火、
却永远伤不到它的武器。
被瞄准的身体若仍在环内就会被打中
（`burstRings` 的 `aimedId`），按它所在的环；
一个仅仅**站在附近**的 ward
仍被一个没点名它的名单放过。
这是对数据进行的一次读法，
不是对真实客户端的实测。
它在 Test of Balance 上现形，
其 Sacred Pillar 是 `targType` ward、
而 Glaive Thrower 的 splash 是
`debris,ground,wall`：
一局里十发打柱子的炮弹，0 伤害。

名单里的 `tree` 就是树：
环内每根树干取它所在环的份额（`shellTrees`）。

一个没有环的行只打炮弹落到的那具身体、
不打别人。没有原生槽是这样，
但一张地图能仅凭类型把一件近战武器变成攻城：
Test of Balance 的 boss 是 Felguard 的那一击
（`Farea` 空）配 `weapTp1 = aline`。
爆炸过去在它们身上提前返回，
于是它的 Grom Hellscream 整场战斗白挥。
它仍是一发炮弹：
从底下走出去它就会落空。

## 打偏也照样**炸**

Liquipedia 的 *Miss* 页按武器区分 miss：
"Missed single target attacks deal no damage"，
而 "Missed splash attacks deal … reduced damage"。
于是一个被诅咒的 Mortar Team
（或瞄着一个闪避了的 Demon Hunter 的）
仍把炮弹落在同一块地上；
只是每个环少拿一点。
miss 是**攻击**的、且只掷**一次**、
在爆炸处（`applyAreaSplash`）：
射手的 `miss` buff（Curse、Drunken Haze）
以及被瞄准单位的 Evasion，
若爆炸仍波及它的话。
环内一具身体从不为自己单独掷
（`applyDamage` 的 `splash`），
于是没人能闪避他们脚下的地面。

一次 miss 损失多少是
`MissDamageReduction` = **0.5**，
在 `Units\MiscGame.txt` 和
`Units\MiscData.txt` 里都是。
Liquipedia 说 75 %；游戏数据赢。
在此之前，环内每具身体都分别掷
射手的 Curse 和自己的 Evasion，
一次 miss 把自己的份额拿到 0，
于是一个 100 % Curse 会让攻城武器无害。

**高地**不是它 miss 的方式之一
（`src/sim/world.ts` 的 `shootsUphill`；
议题 #291）。
往上一层悬崖射出的导弹
有 `ChanceToMiss` = **0.25** 的概率打偏，
但 Mortar Team、Demolisher、
Glaive Thrower、Meat Wagon 和 Cannon Tower
在 FunnyWarcraft3 的 "Everything about Misses"
（3:37、3:58）里各自被标注为往悬崖上 "no miss"，
而 Guard、Watch、Arcane、
Spirit 和 Nerubian Towers
以及 Ancient Protector（`msplash`，不是攻城）会打偏。

每次 miss
—— 闪避、Curse、悬崖、从挥击下跑掉的目标
—— 都在**打偏的那个单位**上方、
在它的射击离手那一帧
浮起游戏红色的 "miss"
（`GlobalStrings.fdf` 的 `MISS`，
由 `UI\MiscData.txt` 的 `MissText*` 行与
`MissTextHeight` 定样式）：
`CombatText` 的 `miss` 类，
其文字由客户端填。
一发炮弹的例外在时间上、不在位置上：
它的那次掷骰属于爆炸。

## Artillery (Line)

`aline` 在 1.30.4 的表里（Glaive Thrower）、
别处没有：1.31.0 补丁把 Glaive Thrower
变成了普通 `artillery`
（src/patches/data/1.31.0.json），
而游戏总是跑最新补丁。
Liquipedia：
"Artillery Line deals damage to units behind the target area
instead of dealing damage to an area around the target area"。
我们仍在环里炸它，
并在 Vorpal Blades（`rasd` 200）开启后
在被击单位**后方**加上 `spill` 走廊。
在那之前这条线的形状
在我们有的任何文件或参考里都没陈述，
所以留着不动；
它只在回滚补丁、《混乱之治》客户端
或一套自定义表上有意义。

## Missile (Splash) 不是攻城 —— 它追踪，然后炸

`msplash`（Chimaera 的槽 2、Frost Wyrm、
Phoenix、Metamorphosis、
Ancient Protector 的槽 2、
Serpent Ward 4、Destroyer、每条龙
—— 45 个槽声明了环，
另 26 个没声明、是普通导弹）
是另一种读 `Farea`/`Harea`/`Qarea`
的武器类型，
而区别就是它的全部：
导弹保留自己的**目标**并追踪，
于是没法从底下走出去，
且它在落点绕着被击中的单位炸开
（`SimProjectile.splash`、
`applyMissileSplash`）。
被击中的单位全额吃下这一击，
连同一发追踪命中携带的一切
（orb、Freezing Breath、Liquid Fire）；
环内其他每个则经炮弹所用的同一个
`burstRings` 拿自己环的份额。

环、份额、`splashTargs` 兼作种类与阵营、
树、以及每次攻击只掷一次的 miss，
全都是炮弹的规则。
这些行多数**确实**点名 `enemy`，
于是一条 Frost Wyrm 放过自己的 Ghoul；
那些谁都没点名的（`[nadr]` = `ground`、
野怪龙）烧到谁算谁。
有三样**不**带过来：
没有 splatter（那一行讲的是 Artillery 类型）、
没有 Attack Ground、也没有死区。
按 `weapTp` 键控，
从不按"有没有环"
—— 十二行普通 `missile` 带着游离的环、
却并不 splash。

## Missile (Bounce) —— 月刃继续飞

`mbounce` 是两行，
Huntress（`[esen]`）和 Naisha（`[ensh]`），
以及在这里含义与 splash 槽上不同的四列
（议题 #279 —— 月刃过去停在一具身体上）：

| 列 | Huntress | 读作 |
| --- | --- | --- |
| `targCount1` | 2（Naisha 5） | 一次攻击打中的身体数，含被瞄准那个 |
| `Farea1` | 400 | 一次弹跳从刚击中的身体出发够多远 |
| `damageLoss1` | 0.5 | 每一跳掉多少：100 %、50 %、25 % |
| `splashTargs1` | `ground,structure,debris,enemy` | 一次弹跳可落在谁身上 —— 种类**与**阵营 |

每一跳是自己的一枚导弹
（`SimWorld.bounceOn`）：
它从被击中的身体出发、
飞向仍可击中的**最近**一个、
像第一发那样追踪，
且绝不回到这次攻击已击中的身体。
升级 Moon Glaive（`Remg`）
是升级效果 `ratc` "Attack Target Count"、
基数 1 —— 第三个身体
—— 在 `recomputeStats` 里加到槽的计数上，
像 Long Rifles 加到射程上那样。
这一跳只带伤害：无 orb、无打击被动。

2.0.3 用一个自己的被动
Bouncing Missile Filter
（`Amgi`，`targs1 = structure`）
让月刃停在建筑上：
一次弹跳既不**去**也不**从**
它所点名的种类出发
（`SimWorld.bounceFilter`，
从单位**类型**的技能列表读出
—— 那一行没有按钮）。

## 它杀死的东西会**溅碎**

"Units killed by Artillery attacks splatter
and do not leave corpses behind"
（Weapon Types）。
与 `SetUnitExploded` 所要求的同一次死亡
—— Art - Special、无尸体
—— 键在爆炸正打着的单位上
（`splatterId`），
从不键在建筑或英雄上。

## 一发炮弹一声爆响，且火比炮活得久

响声是导弹模型自己的事件，
停在它落下来所播的 Death 动画里，
于是它在爆炸处是**一次**命中
（`applyAreaSplash`）、
而非按被波及身体各一次。
Burning Oil（`Abof`、`burningOilField`）
即便射手已在炮弹在空时死去，
仍以他的名义铺下，
全额烧到 `HeroDur1`、
半数烧到 `Dur1`，
并把火焰与 fire loop 带到最后一波。
Test of Balance 的 Firehand Gauntlets 是那个例子：
一个 2 秒寿命的 dummy 扔出石头。

## 最小射程 —— 是死区，不是后撤

UnitWeapons 的 `minRange`
在四件攻城武器上是 250：
比这更近的（船体对船体，像 `range` 一样）
不会被射。
Demolisher 和 Meat Wagon 页：
它们 "cannot attack melee units or any units right next to them.
You will have to move them away."
所以单位不后撤：

- `acquireTarget` / `bestCreepTarget`
  从不**挑**其中的目标；
- `engage` 从不朝它挥
  —— 一场单位自己捡起的战斗被丢掉、
  好让它找能打的东西；
- 被**下令**打其中一个，它朝它**走过去**
  （`walkIntoDeadZone`），
  一旦有另一个敌人站在它打得着的地方就立刻开火，
  而它的指令仍是 "attack"。
  无人可打时，指令在地面尽头**结束**：
  点 110 距离外的 Footman 后 0.45 秒，
  Mortar Team 则是绕城堡走一圈之后。
  在 1.30.4 和 Reforged 上测得，两者一致
  （tools/abilities-lab C 730、731、755、756、759、762、793、794）；
- 往死区里 Attack Ground 站着、不开火。

所以是**玩家**把炮挪开，
Computer+ 也一样
（plus/index.ts 的 `siegeTooClose` /
`siegeBackOff`）：
当射程内另有目标时，
死区里的一栋建筑永不被挑作炮的瞄准，
而一门只剩那一个目标的炮
径直从它走开到 `SIEGE_BACKOFF`
越过其最小射程、再从那儿开火。
曾报：一台被下令打它刚走到的那栋建筑的
Demolisher，整场战斗站在旁边什么都不做。

一个脚本可为单个单位改写它
（`BlzSetUnitRealField(u, UNIT_RF_MINIMUM_ATTACK_RANGE, 0)`）：
Test of Balance 对每个野怪这么做，
于是它的 Mortar Team 随后朝压在头顶的
任何东西开火，不管自己会不会被爆炸波及。

它只适用于**远程**槽（`deadZone`）：
Corrupted Ancient Protector（`ncap`）
在一个 128 触及的近战槽旁声明 200，
若对着那个槽读这一行，
就会得到一个根本永远打不着的单位。

## Attack Ground

`issueAttackGround` / `tickAttackGround`：
走进该点的射程、面向它、
按武器自己的冷却开火直到指令被替换
—— 期间它从不索敌任何东西。
那一发是 `spawnGroundShell`：
一发身后没有单位的攻城炮弹
（无 orb、没有可 disjoint 的东西）。
谁有这条指令由 `groundWeapon` 定：
第一个启用且带 `showUI` 的攻城槽。
按钮只在**移动**单位上
（Cannon Tower 的卡没有，
热键目录已经这么说）。

装好之后，它像区域法术一样瞄准：
玩家种族的 `PlacementCursor`
（war3skins.txt → `SpellAreaOfEffect*.blp`）跟着光标，
宽度为该槽**最外**一环
（`Qarea`：Mortar Team 上 200，
1.30.4 里其余三个是 150
—— Warsmash 也画这个环），
炮弹会波及的一切都亮绿。
谁亮由爆裂自己的规则给出
（`burstCatches`，经
`RtsController.armedAoe().shell`），
所以你自己的 Footman 会亮、飞行单位不会、
而 `splashTargs` 点名树时树也会亮。

一个唯一能打树的武器就是其攻城武器的单位
（Mortar Team 的 `targs1` 点名 `tree`）
把 Attack 指令指向一棵**树**时，
会变成对着树干的 Attack Ground，
树没了就结束（`treeId`）。

JASS：`IssuePointOrder(u, "attackground", x, y)`
是同一条指令（没有它的单位会失败）；
`GetUnitCurrentOrder` 回答 `attackground`（851984）。

## 测试

`tools/tests/sim-artillery-test.cjs` 钉住弧
（法术导弹的也钉）、抛出的场、友军伤害、
`enemy` 例外、一次打偏炮弹的爆炸、溅碎、
闪避、Attack Ground（对着点、
从射程外、对着树，
以及它的绿色预览恰好就是炮弹随后伤到的人）以及死区。

`tools/tests/sim-bounce-test.cjs` 钉住弹跳：
计数、减半、`ratc`、触及、
阵营和 2.0.3 的过滤器。
