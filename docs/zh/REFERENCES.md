# 参考项目与研究来源

[English](../REFERENCES.md) | 简体中文

我们所倚靠的开源项目（角色见 plan §3）。
**经验法则：把参考当作假设
—— 在据以构建之前，
拿 `Warcraft III/` 里的真实游戏数据
核对格式/行为主张**
（悬崖-坡道命名方案就是那个警世故事：
HiveWE 的代码不完整；
MPQ 文件清单把它定下来了）。

| 项目 | 我们用它做什么 | 注记 / 坑 |
|---|---|---|
| [mdx-m3-viewer](https://github.com/flowtsohg/mdx-m3-viewer) | 渲染 + 全部 WC3 解析器（我们的底座，经 `patches/` 打补丁） | 无坡道、无 tileset 悬崖/树贴图、MPQ 头搜索 bug —— 全在我们的补丁里修好 |
| [HiveWE](https://github.com/stijnherfst/HiveWE) | 地形/悬崖/坡道/寻路参考（`src/base/terrain.ixx`） | 最好的坡道参考，但漏掉两层（X/H）坡道且把 CliffTrans 目录写死 —— 与 MPQ 数据交叉核对 |
| [Warsmash](https://github.com/Retera/WarsmashModEngine) | sim、指令、JASS native 的行为参考 | Java；≥1 个 GPL 依赖 —— 研究、别照搬 |
| [war3-model](https://github.com/4eb0da/war3-model) | 另一套 TS MDX 解析器/渲染器 | MDX 解析差异的 oracle |
| [fengari](https://github.com/fengari-lua/fengari) | JavaScript 里的 Lua 5.3 —— 一张 `war3map.lua` 地图所跑的 VM（`src/compat/lua/`、docs/map-compatibility.md） | 在自己的浏览器守卫之前、于模块作用域读两次 `process`；在 `patches/fengari@0.1.5.patch` 里打补丁。**不要**改为 shim 一个全局 `process` —— 那会把它的其他模块翻到 Node 路径上 |
| [w3x-parser](https://github.com/voces/w3x-spec) | `.w3m/.w3x` 格式参考 | |
| [StormLib](https://github.com/ladislav-zezula/StormLib) / [CascLib](https://github.com/ladislav-zezula/CascLib) | MPQ/CASC 正确性参考 | CASC 只对 §9 要紧 |
| [Nowar-Sans-War3](https://github.com/nowar-fonts/Nowar-Sans-War3) | 多语言游戏字体（Friz Quadrata 替代），OFL 1.1 | 打包在 `public/fonts/NowarSans.ttf` |
| [TinkerWorX/warcraftIII](https://github.com/TinkerWorX/warcraftIII) | 逆向出的引擎**类布局**（`CAgent`→`CWidget`→`CSelectable`→`CUnit`、`CAbility`、`AbilityLevelData`）+ IDA native/import 脚本 —— 引擎如何建模单位/技能/指令的地面真相 | IDA dump（多是 `field_XX`）；用**具名**字段。注记在 [`reverse-engineering/tinkerworx-repos.md`](../reverse-engineering/tinkerworx-repos.md)。别照搬代码 |
| [TinkerWorX/Blizzard.Net.Warcraft3](https://github.com/TinkerWorX/Blizzard.Net.Warcraft3) | WC3 **统计/回放数据**的 C# 模型（`UnitInfo`/`HeroInfo`/`ItemInfo`/… + 种族/玩家/槽枚举） | 用于枚举值与记录形状交叉核对，不是引擎内部。同一份注记文档 |
| [Liquipedia Warcraft](https://liquipedia.net/warcraft/Main_Page) | **首要引擎行为参考** —— 属性、XP、伤害/护甲、尸体、逐技能机制与精确数字 | 可经 WebSearch 到达；把数字与 MPQ SLK 交叉核对。HTML 页对普通抓取器坐在"verify you are human"墙后；MediaWiki API 不，且返回该页自己的 wikitext：`https://liquipedia.net/warcraft/api.php?action=parse&page=Weapon_Types&prop=wikitext&format=json`（发一个说明性的 `User-Agent`） |
| [warcraft3.info](https://warcraft3.info/) | 引擎机制文章（英雄 XP、伤害等） | JS 渲染 —— WebFetch 只返回标题；经 WebSearch 摘要读 |
| [Hive: "Spell/Ability Damage Types and what they mean" (316271)](https://www.hiveworkshop.com/threads/spell-ability-damage-types-and-what-they-mean.316271/) | **每个伤害技能的 DAMAGE TYPE**，由 Bribe 与 Tasyen 实测，外加攻击类型 × 伤害类型决定谁被打中的网格：Magic/Fire/Cold/Force/… 永不打到 spell-immune 单位，Normal 与 Enhanced 打到它却打不到虚灵，Universal 两者都到。该类型在 Object Editor 里改不了，所以它是关于基础 `code` 的事实 | 驱动 `FIELD_PIERCES_SPELL_IMMUNITY`（src/sim/spells.ts）。配合 Liquipedia 的 Spell Immunity 页，后者补充一个免疫单位仍**吸收** capped wave 里自己那份。hiveworkshop 对普通抓取器 403：用浏览器 `User-Agent` |
| [Hive: "Help with RTS pathfinding" (352974)](https://www.hiveworkshop.com/threads/help-with-rts-pathfinding.352974/) | **WC3 自己的寻路器如何表现**，来自实测并重新实现过它的人。bear_369（[post 3614130](https://www.hiveworkshop.com/threads/help-with-rts-pathfinding.352974/post-3614130)）：一个被挡住的单位**修复它排队的路径** —— 丢掉不再可通行的节点、搜到第一个仍可通行的、拼接 —— 且单位从不*绕开*人群（"rather attempt to move through a shortest path blocked by bunch of units than through a long path with open space"）。Dr Super Good：单位-单位碰撞时"the engine simply makes both units stop and wait for a pathing update"；基于格的地图、每 sim 帧的 mini-move 在每渲染帧插值。Retera（Warsmash）：WC3 **节流**寻路 —— 超过约 100 单位"they stand and stare… the purpose for that throttle is to avoid frame-dropping" | **被观察到的**部分（修复、停下等待、节流）是第一手的；同一帖里 HPA*/固定尺寸 region 的结构被明确写成 bear_369 的*相信*、不是 RE —— 别当事实在其上构建。hiveworkshop 对普通抓取器 403：带浏览器 `User-Agent` 取，且关键帖在第 2 页。Warsmash 自己的答案是一个每 tick 7,500 次迭代、带可恢复 job 的作业队列（[CPathfindingProcessor](https://github.com/Retera/WarsmashModEngine/blob/main/core/src/com/etheller/warsmash/viewer5/handlers/w3x/simulation/pathing/CPathfindingProcessor.java)、[PR #31](https://github.com/Retera/WarsmashModEngine/pull/31)、[issue #59](https://github.com/Retera/WarsmashModEngine/issues/59)）—— 研究、别照搬 |

## 研究游戏机制

对不在任何文件格式里的玩法语义
（转向速率、伤害时机、索敌、维护费，…），
**先查 [Liquipedia 的 Warcraft wiki](https://liquipedia.net/warcraft/Main_Page)
和 Hive Workshop 帖**
—— 两者都以经验方式记载了多数机制。
例：转向速率语义来自
[How does Turn Rate work? (thread 129619)](https://www.hiveworkshop.com/threads/how-does-turn-rate-work.129619/)
—— 对象编辑器里的值是每 0.03 s 内部帧的弧度
—— 而 382°/s 的"上限"来自
[thread 300224](https://www.hiveworkshop.com/threads/unit-turning-mechanics.300224/)，
一经实测发现它是另一样东西
（[`turning.md`](../turning.md)）。
Hive 如今坐在一道浏览器 `User-Agent`
也不再能过的 Cloudflare 检查后：
在真实浏览器里打开帖子。

**AI 何时施法**
恰好只在一个地方有记载，
且是一个观察帖而非文件：
[Base Abilities for Custom Spells used by AI Casters (thread 193280)](https://www.hiveworkshop.com/threads/base-abilities-for-custom-spells-cast-by-melee-game-ai-units.193280/)
by **Boris_Spider**
（已批准的教程、十一位贡献者、
最后更新 2014-08-16）。
它列出约 70 个 BASE 技能
及观察到 melee AI 施放各自的触发器
—— "Storm Bolt … has preference to target heroes"、
"Blizzard/Rain of Fire … at least 2 to 3 units in a group"、
"Divine Shield - Casts when attacked … the health of the unit isn't a factor"、
"Death Pact - Never"、"Farsight - Unused"
—— 外加唯一一条一揽子排除（变形技能）
以及"一次自动施法的 AI 使用与它的自动施法是同一事件"这一观察。
它是 [`src/ai/casting.ts`](../../src/ai/casting.ts)
背后的全部来源；见 [`melee-ai.md`](../melee-ai.md)。
**坑：** 若干条目列出时没有记录触发器（一个光秃秃的破折号），
少数在回复里有争议
（Frost Nova 的 "every cool down"、
Breath of Fire 的锥形法定人数），
于是它是比数据文件更弱的证据
—— 把来自它的一条规则当假设，
并在代码里说明它来自这里。

**[Liquipedia Warcraft](https://liquipedia.net/warcraft/Main_Page)
是引擎如何表现的一流来源**
—— 属性、经验、伤害/护甲表、
维护费、昼夜、以及逐技能机制
全都带精确数字记载。
特别有用的页：
[Hero](https://liquipedia.net/warcraft/Hero) ·
[Experience](https://liquipedia.net/warcraft/Experience) ·
[Corpse](https://liquipedia.net/warcraft/Corpse) ·
[Abilities index](https://liquipedia.net/warcraft/Abilities)。
从它核对过（2026-07-03）：
每点 Agility = +0.30 护甲 & +攻速；
每点 Intelligence = +15 蓝 & +0.05 回蓝/秒；
每点 Strength = +25 HP & +0.05 回血/秒；
英雄主属性还每点 +1 基础伤害。
英雄**达到** L 级的 XP = `100·(L(L+1)/2 − 1)`
（200/500/900/1400/2000…；
到下一级的增量 = 100·(L+1)）；
野怪按击杀英雄等级索引的
`[80,70,60,50,0]%` 减免表给缩减 XP。

**光环**（从 MPQ `AbilityData.slk` +
[Liquipedia Aura](https://liquipedia.net/warcraft/Aura)
核对，2026-07-03）：
全是被动、
影响施法者 + `area1`（900）内附近盟友、
不叠加（最高者赢）。
代码 → 效果（每级 dataA）：
**Devotion `AHad`** +护甲（1.5/3/4.5）；
**Brilliance `AHab`** +回蓝/秒（0.75/1.5/2.25）
—— 注意大法师的光环是 `AHab`、
`AHbn` 是 *Banish*；
**Endurance `AOae`** +移动 & 攻速 %（0.1/0.2/0.3）；
**Trueshot `AEar`** +远程攻击伤害 %（0.1/0.2/0.3，仅远程单位）；
**Unholy `AUau`** +移速 %（dataA） & +回血/秒（dataB 0.5/…）；
**Vampiric `AUav`** 近战吸血 %（0.15/0.3/0.45）；
**Command `AOac`** +攻击伤害 %（0.1）；
**Thorns `AEah`** 把近战伤害 % 返还攻击者（0.1/0.2/0.3）。
经通用 `AURA_BUFFS` 表
（`src/sim/spells.ts`）+
`applyAuras`/`recomputeStats`（`src/sim/world.ts`）实现。

**武器类型与导弹 DISJOINTING**
（2026-09-01 从
[Liquipedia Weapon Types](https://liquipedia.net/warcraft/Weapon_Types)
核对）：
一次 *Missile* 射击
"will miss if one of the following conditions
is met during any time of the missile's traveling"
—— 目标**隐形**、
被**装进另一个单位**
（Orc Burrow、Goblin Zeppelin、Devour）、
被**传送**、或**死亡**
—— 且 "abilities with missiles follow
the same behaviour as the Missile weapon type"，
这正是 Blink 像 disjoint 一支箭那样
disjoint Storm Bolt 的原因。
该页把无敌单独归档
—— 导弹 "will deal no damage… when the missile
reaches the target"，
即它白白到达；
**我们刻意偏离、改为 disjoint 它**
（开发者的决定，2026-09-01；
唯独一张 NET 会落下，`docs/everything-about.md`），
因为一次到达还携带法球、Liquid Fire、
Pillage、line spill 和一枚法术导弹的整个效果，
而其中没有一样可以到达一个不可触碰的单位。
**距离不在那份清单上。**
*Range Motion Buffer*（`RngBuff1/2`）
只在 **Normal** 和 **Instant**
—— 两种不把任何东西放到空中的武器类型
—— 下被陈述，
且决定攻击实例是否被创建；
hive [thread 53615](https://www.hiveworkshop.com/threads/range-motion-buffer.53615/)
一句话说了同样的事：
*"Missile and Artillery-type attacks are unaffected by RMB."*
所以广为流传的"一枚导弹在基础射程 + RMB 处消失"
是民间传说
—— 数据里没有飞行距离上限，
这里也没发明一个。
实现为 `src/sim/world.ts` 的
`missileDisjointed`
（`tools/tests/sim-missile-disjoint-test.cjs`）。

**无敌会抹掉状态效果，而 Mirror Image 连那个也抹。**
三条看着一样、其实不同的规则
—— `dispelUnit` 保留 `undispellable`、
`clearStatusForInvulnerable` 保留那个加撑起它的盾、
`wipeAllStatus` 什么也不留。
Liquipedia 的
[Invulnerability](https://liquipedia.net/warcraft/Invulnerability)
页只说 "most spells cannot target invulnerable units"，
于是第一次抹除来自地图作者
与原生技能搏斗的帖子
—— hive [thread 307917](https://www.hiveworkshop.com/threads/prevent-buff-removal-from-divine-shield-and-anti-magic-shell.307917/)：
*"using of divine shield … unfortunately it also
removes the positive buff they may have.
Is there a way to prevent [it]?"*
（答案：不能，在 Berserk 上重建该技能）。
它也带走正面 buff
—— 是一次抹除、不是一次友好的净化。
Mirror Image 的彻底抹除**在** Liquipedia 上，
在 [Dispel](https://liquipedia.net/warcraft/Dispel) 页、
被点名为那串不可驱散 debuff
（Thunder Clap、Doom、Acid Bomb、
Shadow Strike、吐息的 DoT 半份）的例外：
*"The exception to the above is Blademaster
Mirror Image which dispels even such effects."*
那一页也正是 **Wisp Detonate**
被记为唯一能触及无敌单位的驱散之处。
实现在 `src/sim/world.ts`
（`tools/tests/sim-invulnerability-test.cjs`）。

**[warcraft3.info](https://warcraft3.info/) 文章**
是另一份扎实的引擎行为来源。
其 [Hero Experience](https://warcraft3.info/articles/232/hero-experience-in-warcraft-3-how-it-works)
文章钉住 XP 发放那一侧（2026-07-03 核对）：
一个被杀的**1 级单位给 25 XP**，
而一个 L 级单位给
`XP(L-1) + 5·(L+1)`
→ 25/40/60/85/115…
XP 在**击杀方 1200 射程内**
的英雄之间分享
（若射程内没有，则全局发放、无距离损失）；
**召唤单位给 50%**；
野怪用上面的减免表。

实用注记：
- hiveworkshop.com 挡直接抓取（403）
  —— 经搜索引擎读缓存摘要，
  或搜帖子标题。
  Liquipedia 页也可经 WebSearch 到达。
  **可用的绕过：** 带真实浏览器
  `User-Agent` 头的 `curl`（或任何抓取）
  返回完整页
  —— 下面那个 Game.dll 帖就是这样归档的。
- **Liquipedia 如今也 403 这一招**
  （Cloudflare Turnstile，截至 2026-09）。
  其 MediaWiki API 仍应答，
  但只对一个要求 gzip 且自报身份的请求
  —— 正是你反正想要的该页 wikitext：
  `curl -s --compressed -A "OpenWar3-research/1.0 (contact: …)" "https://liquipedia.net/warcraft/api.php?action=parse&page=Weapon_Types&format=json&prop=wikitext"`
  （不带 `--compressed` 它返回
  *406 Gzip encoding is required for API requests*）。
- Warsmash 的源码是下一站：
  它把其中许多发现编码成代码。
- 当一条机制对玩法手感要紧时，
  把来源（帖/仓库）写在代码里那个常量旁边。

### 用你两侧画得一样的东西标定一张截图参考

**下面那个结论对主菜单是错的**，
保留它是为了它的方法。
真实客户端的一张锐利截图显示同样的平滑外观，
而一次 Direct3D trace 找到了真正的原因、
光照与雾（lighting.md 的
"What the real client actually does"）。
当能跑真实客户端时就 trace 它；
别从一帧去推理。
任何 glue 界面外观的第一站
是那次 trace、而非这张表。

我们多数视觉参考是从 YouTube 拎出的帧，
而 **YouTube 的一帧是软的**。
我们的不是。
把两者直接对比，
参考里每个有贴图的表面
都读成比我们细节更低，
这会招来一场并不存在的渲染故障搜寻。

在帧里找一样两侧从*同样*美术、
以*同样*尺寸画出的东西，
拿它当对照。
在 glue 界面上那是 sprite 层 chrome
—— 金属面板、它的铆钉和链条
是经正交镜头渲染的一个模型，
于是若我们的渲染对了它们应当完全相同。

具体例子，主菜单对议题 #107 参考
（`?dev&menudebug`、
1280×720 的无头 Chrome）。
细节以平均 |Laplacian| ÷ 该区域自己的标准差
测量，
这除掉了"雾降低对比度、
从而免费降低 |Laplacian|"这一事实：

| 区域 | 参考 | 我们 | 我们经 σ=0.6 模糊后 |
| --- | --- | --- | --- |
| chrome（面板、quit 面板、链条） | 0.271 | 0.451 | **0.273** |
| 塔岩石 | 0.421 | 0.663 | 0.500 |
| 岛屿块 | 0.309 | 0.486 | 0.345 |
| 左侧冰刺 | 0.278 | 0.264 | 0.197 |
| 海面 | 0.147 | 0.213 | 0.174 |

chrome 把截图的软度定在
**σ ≈ 0.6 px**，
而一旦把同样的模糊应用到整帧，
场景也落在参考上。
所以整个"他们场景更糊"的差距就是截图。
之后剩下的才是*雾*，
那是 `MenuScene.tuning` 的问题、
而非渲染器的问题。

被查过且**不是**原因的东西，
免得有人重查：
场景贴图是 256×256（天空 512）、
带完整内部 mip 链
—— 7 到 10 级、
没有一级是 BLP1 的"假 mipmap"伎俩、
全是 2 的幂
—— 于是 `viewer/handlers/blp/texture.js`
走它的 `LINEAR_MIPMAP_LINEAR` 分支、
我们像原版一样渲染三线性。
`MainMenu3D_Exp` 在它的 18 个 geoset 里
任何地方都没有第二材质层、
也没有第二套 UV，
于是没有被跳过的着色或 lightmap pass。
安装里挨着贴图的 `*_mip1/2/3.blp`
看着像一条手工创作的 LOD 链，
其实是美术的源文件：
`Chains_silver_mip1.blp` 是一张独立的
32×16 BLP、带自己的 6 级链，
没有 MDX 引用它，
而真正用的那条链在 `Chains_silver.blp` 里面。

### 用到的具体帖子 / 视频

- **引擎内部 / `Game.dll` 结构。**
  [Reverse Engineer Game.dll thread (268718)](https://www.hiveworkshop.com/threads/reverse-engineer-game-dll.268718/)
  —— 本地归档在
  [`reverse-engineering/game-dll-thread.md`](../reverse-engineering/game-dll-thread.md)。
  用户 **A Void** 从 `Game.dll` 里
  dump 出 C++ 源码字符串和
  `Game.pdb` 源码树，
  暴露真实类名
  （`CUnit`、`CAbility*`、`CWidget`、
  `CGameUI`、
  `frame`/`framedef`/`fdfile` FDF UI 系统、
  `glue` 菜单）
  及引擎所读的数据文件/资产名。
  用它给我们的子系统命名/塑形以贴合原版。
- **地图（`.w3m`/`.w3x`）内部文件清单。**
  [thehelper.net "Explanation of w3m and w3x files" (35292)](https://www.thehelper.net/threads/explanation-of-w3m-and-w3x-files.35292/)
  —— 一张地图 MPQ 内每个分块文件的
  大白话索引
  （地形 `.w3e`、寻路 `.wpm`、
  摆放对象 `.doo`、信息 `.w3i`、
  触发器 `.j`/`.wtg`/`.wct`/`.wts`、
  `.w3u`…`.w3q` 对象数据表，等等）。
  写在 [`wc3-data-formats.md`](../wc3-data-formats.md)
  的 **Maps** 一节
  （与附带地图交叉核对、
  注明了 OpenWar3 的解析器）。
  与上面 `w3x-spec` 的字节布局参考互补。
- **单位选中 = 碰撞形状，不是 mesh。**
  WC3 按单位模型的 **CollisionShape**
  （盒/球）拾取单位，
  尺寸取自寻路/碰撞值
  —— 点 mesh 是错的。
  我们的 picker 用单位的碰撞 +
  投影到屏幕的选中缩放半径。
  - [Collision Shapes — how to make your model selectable](https://www.hiveworkshop.com/threads/collision-shapes-how-to-make-your-model-selectable.156930/)
  - [Collision Size](https://www.hiveworkshop.com/threads/collision-size.309631/)
  - [Pathing/collision size values into real values](https://www.hiveworkshop.com/threads/pathing-collision-size-values-into-real-values.271205/)
- **野怪营地行为**
  —— 索引在 [`creeps.md`](../creeps.md)，
  它把每条规则引在对应代码旁。
  [warcraft3.info 176, "Interacting With Creeps"](https://warcraft3.info/articles/176/interacting-with-creeps)
  （威胁/改目标规则、
  五个被触发的野怪技能：
  "Ensnare is cast on non-hero units
  that enter the creep's cast range"、
  "creeps tend to prioritize summoned units"、
  Lightning Shield "touching at least two
  of your other units"）；
  [warcraft-gym, "A summary on creep mechanics and how to abuse them"](https://warcraft-gym.com/a-summary-on-creep-mechanics-and-how-to-abuse-them/)
  （"Creeps lvl 7 or over always attack
  the lowest hitpoint unit in reach"、
  Frost Armor "on the unit being attacked"、
  Slam 在 3）；
  [Wowpedia "Creep"](https://wowpedia.fandom.com/wiki/Creep)
  （经典野怪基础文本、
  1.03/1.10 补丁说明、
  "500 or 200"、
  60 % 塔撤退）；
  [Hive 15660 "Creep Camp"](https://www.hiveworkshop.com/threads/creep-camp.15660/)
  （编辑器的 "camp: (200)"）；
  以及关于技能本身，
  [Wowpedia "Warcraft III creep abilities"](https://wowpedia.fandom.com/wiki/Warcraft_III_creep_abilities)
  —— 全部约 64 个及其数字的归档
  （"Reduces all attacks on the unit by 12 damage.
  Attacks cannot be reduced below 3 damage."、
  "dealing 5 damage per second"、
  "Increases this unit's attack rate by 40%"）。
  坑：warcraft3.info 是 JS 渲染
  —— 带浏览器 `User-Agent` 取文章 HTML；
  Wowpedia 页对普通抓取被 Cloudflare 挡、
  且其 wikitext 全是模板展开，
  于是经 wiki API 读
  （`api.php?action=parse&page=…&prop=text`）；
  Liquipedia 的 API 需要 `curl --compressed`，
  否则答 "406 Gzip encoding is required"；
  reddit 和 YouTube 从开发机不可达。
- **计分界面的列**
  —— [warcraft3.info 394, "Warcraft 3: beyond APM, A brief exploration of in-game statistics"](https://warcraft3.info/articles/394/warcraft-3-beyond-apm-a-brief-exploration-of-in-game-statistics)
  （AlbZ，201 620 张 W3Champions 计分界面）：
  Unit Score 是花掉的资源加摧毁的价值、
  Hero Score 是 XP × 10、
  四个起始 Unit Score、
  "Units Killed … ignores denies"、
  Tech Percentage 的按种族分母。
  写在 [`score-screen.md`](../score-screen.md)。
  坑：该页 JS 渲染、
  普通抓取下 body 为空
  —— 改读 `/api/v1/articles/394`。
- **指令 / 命令系统**概览：
  [WC3 basic commands & orders (YouTube)](https://www.youtube.com/watch?v=EehNLL7yYng)
- **核心游戏规则**（建筑、工人、集结、维护费等）
  —— 官方经典 WC3 "basics" 页
  是游戏实际如何运作的地面真相；
  构建玩法系统时查它们
  （并让代码/文档与之相符）：
  [Buildings](https://classic.battle.net/war3/basics/buildings.shtml) ·
  [整个 basics 索引](https://classic.battle.net/war3/basics/)。
  从这些记下的注记：
  集结点把训练出的单位送到设定位置
  （对工人则送到资源）；
  建造中的建筑可以（人族）通过把工人拉走暂停；
  命令卡底行留给英雄已学技能。
- **指令反馈 + 光标模型**
  （经 Warsmash + War3.mpq 内原生
  `Scripts\SharedMelee.pld` 预载核对）：
  移动/攻击移动标记是
  `UI\Feedback\Confirmation\Confirmation.mdx`
  （一个模型，移动染绿、
  攻击移动染红）；
  集结旗是 `UI\Feedback\RallyPoint\*RallyFlag.mdx`；
  光标是 `UI\Cursor\<Race>Cursor.blp/.mdx`
  带 "Normal"/"Target" 状态。
  建筑模型只在其 "Birth" 动画**结尾**
  揭示全部几何
  （每栋建筑有 `Birth`[0,60000] 然后 `Stand`）
  —— 建造摆放的 ghost 把 Birth 擦到最后一帧、
  好让它显示为完全建好。
  起始位置道具用
  `Objects\StartLocation\StartLocation.mdx`，
  由 viewer 以一条未定义的数据行硬编码。
- **Melee 科技树 rawcode**
  （哪栋建筑训练/建造什么）
  对照 [wc3edit rawcode 清单](https://forum.wc3edit.net/viewtopic.php?t=2648)
  + StrategyWiki 建筑页核对。
  编码在 `src/data/techtree.ts`
  （人工整理
  —— WC3 把这些存在解析代价高的
  技能对象数据里）。
  找到的更正：
  Human Workshop 是 `harm`
  （训练 hmtm/hgyr/hmtt）、
  Orc Raider `orai` 在 Beastiary、
  NE 英雄祭坛是 `eate`
  （Ancient of War `eaom` 训练
  archer/huntress/glaive）。

## JASS 脚本参考

<a id="jass-scripting-references"></a>

对引擎的 JASS 那一侧
—— 地图 `war3map.j` 所用的语言
和引擎所跑的 `common.j`/`blizzard.j` 库
（见 [`phase7-triggers-jass-plan.md`](../phase7-triggers-jass-plan.md)
里的解释器计划）。
**与别处同一条规则：
用户自己安装里的
`Scripts\common.j` / `Scripts\blizzard.j`
是地面真相**
—— 这些第三方文档描述的是
*语言与标准 API*，
但凡一个 native 的精确签名
或一个库函数体要紧时，
从真实 MPQ 里读出来。
common.j 钉住规范的
**1160 个 native / 91 个句柄类型**，
blizzard.j 钉住我们实测的
**923 个库函数**
（见那份计划文档）；
下面的文档是给人看的，
MPQ 是给 parser 的。

| 来源 | 是什么 | 用它做什么 / 坑 |
|---|---|---|
| [**JASS Manual** (jass.sourceforge.net/doc)](https://jass.sourceforge.net/doc/) | 一份半形式化的非官方**语言参考** —— 全局声明、类型（数组、转换）、函数、语句、表达式，以及一份**形式化 BNF 语法**，外加一个 API 浏览器 | 我们 `lexer.ts`/`parser.ts`（§7.0）的精确规范：语法边角、数组大小上限（1024）、类型强制规则、运算符/优先级怪癖。明确**不是**初学者教程。非官方 —— 任何关于解释器行为的主张都要与游戏里跑着的真实脚本交叉核对 |
| [**Jassbot** (lep.nrw/jassbot)](https://lep.nrw/jassbot/) | 一个架在 JASS2 标准 API 上的 **Hoogle 式搜索引擎** —— 索引 `common.j`、`blizzard.j`、`common.ai`；按名字*或按类型签名*（`takes handle returns integer`）搜 | 实现 `natives/` 时快速查 native/BJ —— 按名字找一个 native，或发现某个形状的全部函数。也有 CLI + GitHub 上的开放数据集。它索引的是**某个**补丁的脚本、未必是我们的 —— 依赖其签名前先与我们已挂载的安装核对 |
| [**"Game & Editor — Facts Megathread"**（hiveworkshop 375905）](https://www.hiveworkshop.com/threads/375905/)，mdl 作 | 一百多条关于 native、命令、事件、伤害、UI 和编辑器的短结论，每一条都**在运行中的游戏里量过**（Reforged 3.0.x），并注明所见版本 | 我们手上关于一个 native 在*调用内部*做了什么的最好来源。**它重新编过号**：从 69 条扩到 108 条时（2026-12-19）改了号，所以这里不带编号的引用用的是旧编号，后面的会说"108-fact 编号"。它是 Reforged 的，凡 1.30.4 自己的数据与之相左处，以数据为准。最后核对 2026-12-22，对着 12 月 20 日的编辑 |
| [**thehelper.net "JASS: Basic Tutorial"** (view=25715)](https://world-editor-tutorials.thehelper.net/cat_usersubmit.php?view=25715) | 一份**初学者教程** —— 函数调用、局部/全局变量（`udg_` 全局前缀、`bj_`/`gg_` 惯例）、自定义函数、注释（`//`）、运算符 | 用来认清手写与 GUI 编译出的地图脚本实际长什么样（我们将在 `war3map.j` 里遇到的变量命名惯例），不是规范。深度上让位给上面的 JASS Manual |
| [**thehelper.net World Editor / Triggers tutorials**](https://world-editor-tutorials.thehelper.net/triggers.php) —— [教程索引](https://world-editor-tutorials.thehelper.net/cat_usersubmit.php) · [FAQ](https://world-editor-tutorials.thehelper.net/faq.php) | 最完整的 **GUI 触发器*语义***目录 —— 每个 Event / Condition / Action 实际做什么（浮动文字、区域、单位组、等待、镜头、过场），即我们的解释器所跑 native 的人间含义 | 触发器工作（[`triggers.md`](../triggers.md)、议题 #33）在*行为*上倚靠的参考：当一个 native 的职责从 `common.j` 看不出来时，这里解释对应 GUI 动作本该做什么。较老的页假设经典 WE；我们所镜像的是*效果*、与真实脚本 + 游戏交叉核对。普通抓取被挡时带真实浏览器 `User-Agent` 取 |
