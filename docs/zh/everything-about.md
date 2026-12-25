# "Everything about …" —— 真实游戏的实测录像

[English](../everything-about.md) | 简体中文

FunnyWarcraft3 的播放列表：29 个视频、无解说，
每一个把**一项**机制在真实客户端里过遍每种情形，
并把结果印在牌子上。它是我们手上关于"数据文件里没有的东西"的最好来源：
什么拒绝一个法术、用哪句提示，一个副本保留什么，一次禁用没能停住什么。
注释里写 `"Everything about X", m:ss`，指的就是那个视频的那一秒。

其中的客户端是当下的一个，所以它们的**数字**属于那个补丁。
规则取自录像；每个值仍出自玩家自己的表。

| 视频 | 落在哪 |
|---|---|
| Negative Damage、Misses、AoE: Max Damage / Max Targets / Damage Split | `dealDamage`、`noteMiss`、`applyAreaSplash`；`sim-miss-aoe-test` |
| Movement Speed、Hero HP / Mana Regeneration、Experience | `recomputeStats`、经验分成 |
| Mana Flare、Storm Hammers | `spells.ts` 与 Mana Flare 的应答 |
| Unstable Concoction | `tickDive`、`spells.ts` 里的 `Auco`；`sim-batrider-test` |
| Resistant Skin、…and Spell Immunity、Sleep、Doom、Spells beyond Visibility | `targetRules.ts`、`targetError` |
| Charm、Control Magic、Transmute、Pillage、Ensnare、Locust Swarm | 一个被接管单位的研究与人口；那张网 |
| Wand of Illusion、summoning Items、Dispelling Summons、Engineering Upgrade | `docs/illusions.md`；`sim-illusion-rules-test`、`sim-summons-test` |
| Staff of Teleportation、Melee Units Attack Range、Underwater Placement | `sim-staff-rules-test`、`sim-cliff-reach-test` |
| Forsaken Paladin | 无处可落：这个英雄在此不存在（AGENTS.md） |

## 它换掉了我们哪条规则

- 一个 Batrider 的 Unstable Concoction 是一次**俯冲**、不是接触时施法：
  从它的 400 射程起它没有血条、没有影子，以 320 + 280 = **600** 飞，
  越过寻常的 522。爆炸是模型自己的 "Death Spell" clip，音效一并带上。
  途中任何结束这次施放的东西（目标死了、被放逐或无敌；
  一次眩晕、一张网、一条命令）都把它整个还回去。
  护甲削减爆炸、法术免疫不减；Anti-magic Shell 吸收它是 Liquipedia 的，
  没有牌子展示它。
- 一个被 hex 或变形的身体，以它 **critter** 的速度加靴子与光环行走，
  不是一个固定的 100。
- 一个在无法躺下的地面上空被网住的飞行单位，落在**投网者**自己那一格。
- 一张已在空中的网会**落在**被罩在它下面变成无敌的单位身上。
  其余每枚导弹仍被 disjoint。
- 一个被 charm、possess 或 control 的单位**吃它新主人的人口**。
- 对 Staff of Teleportation 的**目标**施加禁用不会停住它；
  对施法者施加会（那一半是我们的，没有录像展示）。
- 一个武器真正触及 128 的近战单位**能打过悬崖**。更短的一律不能。
- 一个 Mirror Image 仍随它的英雄升级，但一次击杀**最多一级**：
  一次值两级的击杀让它落后一级。它过去会一次跳到底。

## 开发者对着真实游戏定下的

- 没有导弹跟随一个传送的单位：空中的没有（`missileDisjointed`），
  法术在它离开时还在手里的也没有（`tickCast`）。
- 一次 Blink 或传送也甩掉当时**正在攻击**该单位的所有人，
  不论是被下令的还是没有的、甚至就在明处（`shakeAttackers`；
  hive thread 241834，"units will no longer target you"）：
  它们得重新把它捡起来。
- 在 Staff of Teleportation 运行期间喝下的无敌药水生效、**并结束**传送；
  Divine Shield 不会。我们对每个被按下的物品都这么取，
  因为物品会打断任何别的 channel。

## 录像没有定下的

- 为什么一台 Siege Engine 往坡上打建筑会失败、而 Mountain Giant 不会。
- 一个 Mirror Image 是否复制英雄**当前**的生命。我们按"是"假设，
  如同 Wand 那样。
- Stone Form 找陆地的触及（128）和一只 Lava Spawn 抛出分裂的距离（128）
  是**我们的**，凭目测。
