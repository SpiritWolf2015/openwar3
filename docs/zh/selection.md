# 选中：光标打中什么，以及框选能拿走什么

[English](../selection.md) | 简体中文

动 [`src/game/rts.ts`](../../src/game/rts.ts) 里的
`pickAt`、`boxSweep`/`boxPicks`/`selectBox`，
或 [`src/render/modelCollision.ts`](../../src/render/modelCollision.ts)
之前先读本文。

两条规则管着整个这块，
且两者都是关于原版的事实、而非选择：

1. **一次点击是对模型自身碰撞形状的一条射线。**
   不是 mesh、不是我们发明的胶囊、
   也不是围着单位脚画的一个圆盘。
2. **一个编队是你有指挥权的东西。**
   一次框选把框住的你自己单位都交给你，
   且别人家的绝不超过**一个**。

---

## 1. 点击检测 —— `COLLISIONSHAPE`，不是 mesh

Warcraft III 对建模者放在模型自身节点层级里的
不可见原始体做命中测试：
`COLLISIONSHAPE` 节点，
它们是球、盒、平面或圆柱。
引擎从镜头经光标发射线，
问射线遇到其中哪些。
这正是"我的自定义单位在游戏里点不到"的
标准答案是*你忘了碰撞形状*的原因
—— hiveworkshop
[156930](https://www.hiveworkshop.com/threads/collision-shapes-how-to-make-your-model-selectable.156930/)。

**这与单位互相碰撞所用的系统是另一套。**
寻路和身体阻挡用 `UnitData` 上平面的 2D
`collisionSize` 半径对着寻路网格，
完全忽略模型（hiveworkshop
[309631](https://www.hiveworkshop.com/threads/collision-size.309631/)）。
本文档里没有任何东西触碰移动，
[`src/sim/pathing.ts`](../../src/sim/pathing.ts)
里也没有任何东西对点击有意见。

### 安装里实际有什么

不是凭信任、而是对 `Units\UnitUI.slk`
点名的每个模型核对过
（`tools/` 下的临时普查；
怀疑某个数字就对 `Warcraft III/` 重跑）：

| | |
| --- | --- |
| `UnitUI.slk` 点名的模型 | 530 |
| 带碰撞形状 | **440** |
| 不带 | 89 —— 几乎全是建筑 |
| 形状种类 | 551 个球、204 个盒、**0 个圆柱**、0 个平面 |
| 挂在骨骼而非模型根下的形状 | 整个语料里 **1** 个 |

一个**单位**通常是两个重叠的球、头和胸：

```
Units\Human\Footman\Footman.mdx     Sphere r=38.1 at (5.3, 0, 63.2)   ← 头
                                    Sphere r=38.1 at (3.2, 0, 22.8)   ← 胸
Units\NightElf\Wisp\Wisp.mdx        Sphere r=64.2 at (0, -2.8, 65.7)
Units\Human\Knight\Knight.mdx       Box (-65.4,-29.1,0)..(65.4,29.1,81.8)   ← 马
                                    Sphere r=45.9 at (31.3, -0.2, 96.8)     ← 骑手
```

### 建筑是被基座上的一块板点中的，不是被轮廓

这是让人意外的那条。安装里 87 个建筑碰撞盒上：

| | |
| --- | --- |
| 基底坐在 **z = 0** 的盒 | 85 / 87 |
| 盒高 | 最小 **26**（Town Hall、Ziggurat）· 中位 **113** · 最大 **300**（Temple of Tides） |
| 盒高占模型自身高度的比例 | 中位 **0.23** |

Town Hall 的模型升到 z = 643，
而它的碰撞盒**只有 26 单位高**。
所以建筑是按它的 footprint 点中的，
Necropolis 尖顶或 Town Hall 塔尖不是点击目标。
这也直接从上面那份建模建议里读得出来：
一个没有形状的模型仍可在它的 **base** 上被框选。

### 兜底，给那 89 个什么都没声明的模型

它们几乎全是建筑 —— Orc Barracks、Great Hall、
Spirit Lodge、Voodoo Lounge 和 Troll Burrow 在内
—— 而它们仍必须可点，
于是 `RtsController.pickVolumes`
兜底到它们**确实**精确声明的那样东西：
自己的 footprint，作为一块
`BUILDING_SLAB` = **113** 单位高的板。
这个数字是我们的；它是语料自身的中位数，
替一个美术从没画过的板站位。
一个没有形状的*移动*单位（守卫、Locust、Skink）
保留这套之前点选所用的球，
于是原本可点的东西不会变得不可点。

### 用一条真射线自然得出的规则

- **单位压过建筑**，然后各自内部**最近的命中赢**。
  单靠射线不够：一块建筑的板伸到墙外，
  于是一个贴着 Barracks 站的 Footman
  常常先经板被进入、点击拿走了 Barracks。
  当一个单位的体和一个建筑的同在光标下时选单位，
  无论射线先遇到谁；
  最近建筑只在完全没打到单位时才应答。
- **敌人压过我们和盟友的**，
  用于悬停、右键和 Attack 指令
  （`enemiesFirst`，开发者的规则）：
  几个玩家的身体重叠处，
  对那一堆右键是攻击、而不是走向画在前面的朋友。
  它排在"单位先于建筑"内部（`pickTier`），
  于是一个友方单位仍压过敌方建筑的板。
  一次**左**键不问这个：它选中、保持最近优先，
  建筑的集结点旗（以及将要设置它时的悬停）也是。
- **地形后面的命中被丢掉**（`tGround`），
  于是悬崖边上方的单位不能隔着悬崖点。
  带 `PICK_GROUND_SLACK` 的一点余量，
  因为建筑的板**躺**在它所站的地面上。
- **`PICK_PAD_PX` = 4** 把每个体按四像素对应的
  世界量放大。是我们的、不是游戏的：
  碰撞球是精确的，鼠标不是。
- 这些体来自实例的**节点世界矩阵**，
  于是它们跟着模型的位置、朝向、缩放，
  以及（游戏里唯一那个挂骨骼的形状）它的动画。

### 看见它

作弊面板的 **Show Colliders**
把真实体画在它们实际所在之处
—— 球画成三个大圆、盒画成十二条边。
一个戴着两个球的 Footman 就是整篇文档的那张图。

---

## 2. 框选

`boxSweep` 把矩形所覆盖的东西三分，`boxPicks` 裁定：

| 框覆盖 | 它拿走 |
| --- | --- |
| 你的单位（以及别的什么） | **全部**你的单位 —— 绝不混进建筑 |
| 只有你的建筑 | 全部 |
| 只有别的玩家 / 中立的身体 | **恰好一个**，离框中心最近的、单位先于建筑 |
| 什么都没有 | 什么都不做 —— 一个空框**保留**编队（WC3 没有点击取消选中） |

单条外来规则正是"你的单位赢"那行不需要自己子句的原因：
一个框住你军队和敌人军队的框拿走你的军队，
因为先找到的是你的。

框还保留的其他规则：

- **单位压过建筑**在它属于你的那一半内部
  —— 一个框住 Footman 和你的 Town Hall 的框
  只拿走 Footman。
- **一次选中是单位 XOR 建筑**，
  与 `selectAt` 和编队所保留的同一条规则
  （`ownSelectionByKind`）。
  一次附加（Shift）框只能加入同类选中，
  而一个外来身体加入**不了任何东西**
  —— 没有可供它当第二个成员的编队。
- **一个外来身体过与点击相同的迷雾门**
  —— `drawnFromMemory` ——
  于是一栋已探索但看不见的敌方建筑
  既不能框、也不能点。
  一个**可破坏物**（桶、笼子、门）也过它：
  在已探索的迷雾里被画出，
  但只在视野内可悬停、可选中。
  一次右键或一个已待发的 Attack 在那里够得到它
  （`fogOrderable`），
  而**任何**命令、法术的也算，
  都够得到已探索地面上的一栋**中立**建筑：
  一张地图的 Pearl Reef 夜里、隔着半张地图被人干活，
  光标下却连名字都没有。
  一个玩家被记住的建筑仍在够不到的地方。
  它从不戴血条，它的面板也不印生命。
- 活的选框**精确预演释放时会拿走什么**，
  每个圈用各自的阵营颜色（`ringAllegiance`），
  于是一个框可能拿走的那个敌人预演成红色，
  而不是假装成一你能指挥的单位。

注意框测的是单位的屏幕位置和选中圈，
**不是**碰撞形状 —— 那是原版自己的切分，
也正是"没有形状的模型仍能在其 base 上被框选"的意思。

---

## 3. 子组与 Ctrl

一次选中分成**子组**
—— 每单位类型一个、每英雄一个 ——
其中一个被聚焦（Tab / Shift+Tab，或点一个网格图标）。
Ctrl 把这两半都掰弯：

- **Ctrl+点网格图标**保留该图标的子组、
  丢掉选中的其余部分（`selectGridType`）。
  普通点击只移动焦点；第二次普通点击钻到单个单位。
  一个 **HERO BAR** 肖像无论 Ctrl 与否、任何点击
  都得到同样结果：英雄是单成员子组，
  肖像只选中那个英雄。
  对它 Ctrl+右键是一次指令（跟随或集结点），
  与其他一样，所以只到达被聚焦的子组。
- **下指令时按着 Ctrl** 把它**只**发给被聚焦的子组。
  游戏自己的按键表这么写
  —— `UI\HelpStrings.txt`：
  "Ctrl (when held issuing a command) - Send action to currently active subgroup only."
  `RtsController` 里每个下指令点迭代 `orderees`
  而非 `selected`；
  `subgroupOrders` 由 `attachControls` 里的
  捕获监听器按活键状态设置，
  于是一次右键、一次小地图点击、一个命令卡按钮
  和给 armed Move 瞄准的那次点击都看得见它。
  只在"选中**是什么**"处迭代 `selected`
  （圈、编队、选中事件 diff）
  —— 一个新的指令循环若迭代 `selected` 就会忽略 Ctrl。

---

## 它在哪

| | |
| --- | --- |
| 形状提取 + 射线测试 | [`src/render/modelCollision.ts`](../../src/render/modelCollision.ts) |
| `pickAt` / `pickVolumes` / `boxSweep` / `boxPicks` | [`src/game/rts.ts`](../../src/game/rts.ts) |
| 线框覆盖层 | [`src/render/mapViewer.ts`](../../src/render/mapViewer.ts) 里的 `pushColliderVolume` |
| 无头测试 | `tools/tests/render-model-pick-test.cjs`（`pnpm sim:test`） |

---

## armed 准星的颜色

一个 armed 指令所戴的准星说的是
**这条指令能否拿走它下面的东西**，
而不是它是哪条指令。
它静止时是青 `(64,255,255)`，
且只在合法目标上按阵营着色：
绿 `(0,255,0)` 自己的或盟友的、
黄 `(255,255,0)` 中立、
红 `(255,0,0)` 敌方
（`RtsController.reticleAim`）。
在 Wine 下真实 1.30.4 客户端上、
一个不死族开局实测：

| 指令 | 青 | 着色 |
| --- | --- | --- |
| Attack | 地面、控制台、小地图、Gold Mine、正被下令的那个单位 | 我们另一个单位、我们的建筑、敌方单位和建筑 |
| Move | 地面、敌方建筑 | 我们的单位和建筑、敌方单位、Gold Mine |
| Patrol | 地面、任何建筑、Gold Mine | 一个单位 |
| Set Rally Point | 地面 | 我们单位、我们建筑、Gold Mine |
| Unsummon | 地面、一个单位、敌方建筑 | 我们建筑 |

所以开阔地上的一次 A 点击是青、不是红：
在实测之前 OpenWar3 里它是红的。
一座 Haunted 或 Entangled Gold Mine
无论谁拥有都是黄的。
一个法术或物品用自己的拒绝
（`castRefusal`、`itemUseError`）。
Repair、Gather、Load 和商店的 purchaser 选择
未实测、在悬停任何东西时都着色；
Attack Ground、Unload 和 Minimap Signal
只点名一个点、被假定保持青色。

悬停的**手**（没有 armed 指令）读同样三种阵营。
它的着色保留美术自己的通道、把其余归零：
`(127,140,212)` 在敌人上读 `(x,0,0)`、
在朋友上 `(0,y,0)`、在中立上 `(x,y,0)`。
一切着色的都**脉动**，青从不：
500 ms 上一个三角波、八个保持步（30 fps 抓取），
手的增益 1 到 1.9 对闲置手，
准星 0.61 到 1 对青准星。
一步是一个新的 `cursor:` 值，
于是着色规则活在地图 canvas 上（它没有子元素），
而只有静止的青色那条在 `<body>` 上。

## 瞄准：可被瞄准的赢

armed 一条指令时，`pickAt` 被交给该指令自己的测试
（`aimPrefers`），并先回答射线下**通过**它的最近身体、
再回答不通过的
—— 于是站在近战堆里的一个英雄
不会吞掉本给与他重叠者的 Storm Bolt。
单位先于建筑是每半内部的平局裁决。
测试就是点击本会得到的拒绝
（`castRefusal`、`itemUseError`、
`attackRefusal`、`onlyOrderee`），
而与目标无关的拒绝（没蓝）
对所有人都答同样、什么也不改变。
悬停问同一个问题，
于是圈说出点击会拿走什么；
一次右键只跳过它本要下令的那一个单位。
