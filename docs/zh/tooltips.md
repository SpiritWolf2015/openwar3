# Tooltip —— 命令卡的，与世界的

[English](../tooltips.md) | 简体中文

悬停一个按钮时出现在命令卡上方的那块板：
一个技能、一个要训练的单位、
一栋要起的建筑、一项要研究的升级、
一件要买的货、英雄口袋里的一件物品、
引擎自己的一条指令。
还有它的兄弟，浮在世界中一个单位上方的
**悬停板**。

动 [`src/style.css`](../../src/style.css) 的 `.hud-tooltip`、
[`src/ui/hud.ts`](../../src/ui/hud.ts)
里的 `TOOLTIP_BOX` / `FONT_HEIGHTS` /
`showTooltip` / `showItemTooltip`，
或 [`src/render/mapViewer.ts`](../../src/render/mapViewer.ts)
里的 `requirementLine` / `stockLine` /
`patronLine` / `cmdSection` 之前，先读本文。

## 它没有 FDF，且游戏自己这么说

显然该去 `UI\FrameDef\` 找，而那是错的地方：
**安装里没有任何 `.fdf` 声明命令 tooltip。**
它是 `CGameUI` 的程序化 frame 之一
—— 建在代码里、不在文件里排版。
`UI\MiscUI.txt` 用它自己的话说出这条规则，
就在恰因它而存在的那块上方：

> The following font heights are for text where the frame they are associated with is not
> created through the use of FrameDef files, such as when the frame is programatically created.
> […] To change the font height of a frame created in the FrameDef files, you will need to look
> in the appropriate .fdf file.

所以 tooltip 由**四**个文件描述、
没一个是它自己的 FrameDef：

| 什么 | 在哪 |
|---|---|
| 字号 | `UI\MiscUI.txt` **[FontHeights]** |
| 美术 | `UI\war3skins.txt` **[Default]** `ToolTip*` |
| 引擎所拼的行 | `UI\FrameDef\GlobalStrings.fdf` |
| 引擎自己按钮的词 | `Units\CommandStrings.txt` |

不在这四个里的一切都是**我们的**，
且代码里每个这样的值都写明这点。

## 字体：三个键，一个尺寸

```
ToolTipName=0.011               // tooltip name (first line)
ToolTipDesc=0.011               // tooltip description and ubertip
ToolTipCost=0.011               // tooltip cost value
```

三者相同。**名字行并不比正文画得大**
—— 这是让我们的读起来不对的最大一样东西
（14 / 13 / 12.5 个硬像素、
在游戏只有一个尺寸处给了三个）。
它们是 0.6 高 UI 空间的分数，
于是每个都是脱胎于 `--stage-h` 的长度；
`ui/hud.ts` 的 `FONT_HEIGHTS` 按各自键持有它们，
`uiPx` 做转换。
在 900 高的舞台上 0.011 是 16.5 px。

同一块也给**悬停板**定尺寸
—— `UnitTipPlayerName`、`UnitTipUnitName`、
`UnitTipDesc`，也全是 0.011，
于是一个长度服务它的每一行。
它们在 `FONT_HEIGHTS` 里被分开列出，
因为游戏把它们分开列出。

高度被写到 **`:root`**、而非 HUD root，
因为悬停板住在 `ui/stage.ts` 的世界层
—— 一个 HUD 不拥有的 DOM 子树。
tooltip 的美术被抬到那里
（`applyWidgetSkin`）是同一理由。
`dispose()` 把 `--font-` 和 `--tt-` 扫回去。

另有两个 `[FontHeights]` 键
落在当前尺寸改由**美术**推导的东西上，
且它们与文件**不一致**
—— 是一个开放问题而非已定：

* `CommandButtonNumber=0.009` 对
  `.hud-count-badge`，
  其数字以 `cqw` 对着
  `CommandButtonNumberOverlay` 贴图自己的框定尺寸
  （数字得坐在一个画好的框*里面*，
  而字号承诺不了这个）。
* `PortraitStats=0.011` 对
  披皮的 `.hud-hp-value`，
  实测 `0.052 × --console-h`
  = UI 空间的 0.00915。相差 20 %。

两者在切换前都需要一轮对控制台美术的截图核对；
哪个都不是 tooltip。

## 美术：每个种族一套皮，以及一个不在那儿的文件

`war3skins.txt` 把 tooltip 键只放在
**[Default]** 里
—— 没有 `[Human]`/`[Orc]`/`[NightElf]`/
`[Undead]` 段覆盖它们，
于是**每个种族悬停的都是人族的框**：

```
ToolTipBackground=UI\Widgets\ToolTips\Human\human-tooltip-background.blp
ToolTipBorder=UI\Widgets\ToolTips\Human\human-tooltip-border.blp
ToolTipGoldIcon / ToolTipLumberIcon / ToolTipStonesIcon / ToolTipManaIcon / ToolTipSupplyIcon
UnitTipBackground=UI\Widgets\ToolTips\Human\human-tooltip-background2.blp
```

从已挂载安装解码
（`tools/install.cjs` 的 `openInstall`
加 mdx-m3-viewer 的 `BlpImage`，
在 Node 里无头）：

* `human-tooltip-border.blp` —— **128 × 16**，
  八块 16 × 16 瓦片。
* `human-tooltip-background.blp` —— 64 × 64，
  通体一个平色（alpha 195 下的 `24,34,49`）。
  `tooltipFill` 读它单个像素而非平铺它。
* 五个花费图标 —— 各 32 × 32。
* **`human-tooltip-background2.blp` 不存在。**
  war3skins 点名了一个 1.30.4 没附带的文件，
  于是 `UnitTipBackground` 解析不了、
  悬停板必然借用 `ToolTipBackground`。
  我们做同样的事 —— 如今是刻意的。

**没有冷却图标**，
这把一个你可能想问的问题定了：
花费行是 gold / lumber / stones /
mana / supply、别无其他。
一个法术的冷却不在上面。

**我们的因此不在花费行上**
（开发者的要求）：
秒数和一个小字形
灰着站在板子右上角
（`.hud-tooltip-cd`），
只在一个技能的按钮上、别处没有。
那个数字是 `cooldownOf`
（`src/sim/world.ts`），
按钮的扫过也是拿它量的，
且它是这个单位**实际得到**的。
一张地图缩短冷却有两种方式：
它改写单位自己的行
（`BlzSetAbilityRealLevelField`、
Test of Balance 的奖励），
或者放着行不动、
在每次施法时重启时钟
（`BlzStartUnitAbilityCooldown`），
这从第一次这样的施法起就显出来。
不印的：一个 toggle 免费的那半边，
以及一个没谁在倒计时的被动的 `Cool1`
（Slow Poison 的 5），
在跑的是 Reincarnation 的。

### 为什么那条带是带、而那条线是细的

读边框瓦片的 alpha 才让几何讲得通：

```
tile 0 (left edge)          tile 4 (upper-left corner)
| .+##+.         |          |                |
| .+##+.         |          |    ............|
| .+##+.         |          |   .++++++++++++|
   … 16 rows …               |  .++###########|
                            | .++############|
                            | .+####+++++++++|
                            | .+###++........|
                            | .+##++.        |
                            | .+##+.         |
                               … straight …
```

瓦片 0/2 是在 texel 1–4 处的一条普通竖笔，
瓦片 1/3 在 9–12 处同样，
瓦片 4–7 是角弧。
两个后果：

1. **边沿整段是均匀的**，
   于是对这份美术平铺和拉伸渲染相同
   —— 但引擎*平铺*一个
   `BackdropEdgeFile`，
   所以 `border-image` 用 `round`。
   这也意味着 `sliceTooltipBorder`
   得把瓦片 2 和 3 转四分之一圈
   来充当水平边
   （它们在条里被画成竖条）。
2. **那条带 16 个 texel 里只有 4 个带墨，
   且只有 2 个不透明。**
   于是可见的金线永远是带的四分之一，
   而九宫格多宽框都读起来细。

`TOOLTIP_BOX.band`
是**拟合到真实客户端像素**的：
0.6 高 UI 的 **0.0093**。
它最初是对着字从角弧读出的
（约 0.55 em，0.0067），
那把金线画得明显比原版细。
一张 2000×1500 的 1.30.4 截图
（Time of Day 板，议题 #245）
在它显示的全部三条边上
以**每 texel 1.6 px** 拟合瓦片自己的
alpha/颜色剖面：
两条暗线之间一条 3 像素金线。
我们的、以候选带重渲染并同样拟合，
在 0.0093 处命中 1.6
（0.0089 处 1.52、0.0096 处 1.65）。
那约是 0.84 em、不是 0.55。
`bgInset` 是带的三分之一（0.003）：
同一张图里石板恰从内侧暗 texel 下方开始，
它与金线之间地图被压暗。

**每个穿这身衣服的表面共用这条带。**
这覆盖命令 tooltip、
世界悬停板、
我们自己的提示（`.game-tip`）、
矿的工人数、
观战者面板、
dev 抽屉、
手柄键盘和 **CHAT ENTRY** 框。
聊天框过去带自己一条 0.004、
齐平贴在填充上的带，
把它的线画得只有原版四分之一 barely。
它是同一个程序化 backdrop，
所以现在取同一条带和 inset。

**填充的**颜色**是贴图的；
不透明度是我们的。**
`human-tooltip-background.blp` 是 195/255，
以那个 alpha 画出时
我们的合成实测 0.767
（截板、藏起、再截、逐像素求解）
—— 真实截图读 0.77–0.80，
于是贴图 alpha 与原版相符。
它在我们的地图上仍读起来太透，
后者比原版的更亮
（一局对局还不在固定功能光照路径上，
docs/lighting.md），
于是开发者抬了它：
`TOOLTIP_FILL_ALPHA`（ui/hud.ts）= **0.9**，
一个盖在贴图自身值上的下限。
每个穿这层填充的表面都跟着它。
**OBSERVER** 面板还把带画**重 1.6×**
（`--obs-band`）：
它们为整局框住大块区域，
而 tooltip 的线绕着它们读起来像发丝。

`Glue/BattleNetChatActionMenu.fdf`
用 `BackdropCornerSize 0.016` /
`BackdropBackgroundInsets 0.005` /
首个标签内缩 0.0095
给同一条 bnet strip 穿衣，
而 0.016 很诱人，
因为它在 600 高屏上恰好是 1:1 的瓦片。
**试过，且对 tooltip 是错的。**
它重了 1.7×、一个肥圆框。
那个 FDF 给一个 0.18 × 0.2 的右键菜单穿衣；
0.016 是美术自己的分辨率、
不是关于 tooltip 的陈述。

## 悬停板说什么

`RtsController.computeHoverTip` 是那份清单。
它两条规则很容易被无意撤掉：
一个被**没人所在**的槽拥有的单位
没有所有者行
（Test of Balance 的怪物属于
Player(21..23)，
其 w3i 从不列出它们
—— 绝不要在那里打印 "Player N" 兜底），
而你**自己**的英雄只有名字、没有等级。

## 那个框

`right: 0`，不是 `left`。
在参考截图里板比命令卡宽得多、
挂在它的**左**边缘、右边缘齐平
—— 在运行中的游戏里测得 1325 对 1324，
那是 border 伪元素自己的 inset。

这根钉子带着一个值得说一次的坑：
一个只钉了**一条**水平边的
绝对定位框，
会按从它的包含块到那条边的空间
shrink-to-fit 收缩
—— 而这里的包含块是命令卡，
它*比 tooltip 窄*。
于是钉右边缘会静默地把宽度
封在卡宽、让正文早两行折行。
`width: max-content` 配 `max-width` 做折行
是修法。

在哪折行以**它自己正文的 em**
陈述（`TOOLTIP_BOX.wrapEm`），
因为那正是截图所示的关系
—— 框和它要装下的文字一样宽。
数字是我们的；
截图是它吻合的东西：
Ancient of War 的 Ubertip 在
"Keeper of primary assault troops.
Trains Archers," 之后断开
—— 48 个字符、
而我们曾在 35 处断开。
信息面板的那些板（下）共用该框、
且把它钉得更紧：
以 Friz Quadrata 实测，
"Hero attacks do reduced damage
to Fortified armor." 得整句放得下，
而 "Normal attacks do extra damage
against Medium" 得在 "armor," 之前断
—— 一个 25.2–27.3 em 的窗口，
于是 `26.25`。

同样来自截图、也同样是我们的：
行距**紧**（1.2，
不是把正文摊成段落的 1.4），
且一个花费图标是**它旁边数字的高度**
—— 美术是 32 texel 见方、
以自身分辨率画出来
会高过 0.011 的字一大截。

## 引擎所拼的行

`GlobalStrings.fdf` 是 tooltip 自己的句子所在。
从表里取；绝不重新敲。
一个字面量是同一个 bug 两遍
—— 一个本地化安装会说英语，
而我们拷贝的 markup 可以自由偏离文件。

| key | 串 | 在哪 |
|---|---|---|
| `REQUIRESTOOLTIP` | `\|Cffffff00Requires:` | `requirementLine` |
| `REQUIREDLEVELTOOLTIP` | `Hero level:` | 学技能页 |
| `OUTOFSTOCKTOOLTIP` | `Out of stock` | `stockLine` |
| `COOLDOWNSTOCKTOOLTIP` | `Coming soon` | `stockLine` |
| `ITEM_NAME_HOTKEY` | `%s (\|cfffed312NumPad %u\|r)` | `showItemTooltip` |
| `ITEM_USE_TOOLTIP` | `\|CFFFED312Left-Click to Use\|R` | `showItemTooltip` |
| `ITEM_PAWN_TOOLTIP` | `\|cff808080Drop item on shop to sell\|R` | `showItemTooltip` |

**`REQUIRESTOOLTIP` 值得按它被写的样子读。**
颜色烘在*串*里、
是纯**黄** ——
且它没有 `|r` 收尾，
于是随后跟着的需求名
到行尾一直是黄。
我们曾长期把它画成红的、
且硬编码成英语。

**`REQUIREDLEVELTOOLTIP` 不带自己的颜色**，
与它的邻居不同。
它是同一种*行*，
于是穿同样的黄、
而非我们自己挑的某种金。

**两个空货架串是有理由的两个串。**
一件被买走、正在补货的货是
"Out of stock"；
一件其 `stockStart` 还没轮到的
根本从未上过架，
而 2:15 前的一个 Tavern 英雄是
"Coming soon"。
计数和时钟都分不出它们
—— `period` 一种情形是 `stockStart` 等待、
另一种是 `stockRegen` 等待，
而一张地图可以让它们相等
—— 所以 `ShopStock.pending` 带着这一位，
在 seeding 时设、由第一次到货清掉。

注意这些是 **tooltip** 键，
与 `commandstrings.txt` 的
`[Errors] Outofstock` 不同，
后者是点击真到来时 `buyItem` 大声说的。
货架安静地说、
点击大声地说；
真实游戏里两者都存在。
`Neednearbypatron` 是命令卡**提前**陈述的
唯一一条拒绝，
因为它是唯一一条等不来的。

`ITEM_PAWN_TOOLTIP` 是游戏唯一告诉你
把物品丢到商店上会卖掉它的地方。
它是灰的，
因为它是 affordance 而非指令，
且它按物品自己的 **`ipaw`** 门控
—— 任务物品不能典当，
于是这个提议不适用于它。

## 信息面板的三块板：Damage、Armor、Hero Attributes

悬停 Damage 图标、Armor 图标
或一个英雄的主属性图标，
会在同一位置升起同一块板。
每个词都在
**`UI\FrameDef\InfoPanelStrings.fdf`**
—— `FrameDef.toc` 紧接 GlobalStrings
之后第二张加载的表
—— 于是 `FdfLibrary.load` 读两者，
而 `Hud.statTooltipHtml`
完全按客户端的排版拼它们：

```
Damage: 25 - 35                          Armor: 3
Type: Hero            DAMAGE_HERO        Type: Hero                ARMOR_HERO
Range: Melee          COLON_RANGE+MELEE  Damage Reduction: 13%     COLON_DAMAGE_REDUCTION
Speed: Average        COLON_SPEED        Move Speed: Fast          COLON_MOVE_SPEED
Upgrade: Unholy Strength - Level 0       Upgrade: Unholy Armor - Level 0   (UPGRADE_TOOLTIP)
Hero attacks do reduced damage …         Heroes take reduced damage …      (DAMAGETIP_/ARMORTIP_)
```

* 四条事实行是**灰**的、
  其下解释是白的；
  类型名上的金是串自己的 `|Cffffcc00`。
  那个灰不在任何串里
  —— 是从真实客户端比出来的。
* 游戏对射程和两种速度打印**词、不是数**，
  而分档在 `UI\MiscData.txt`
  **[InfoPanel]**
  （gameplayConstants 的 `INFO_PANEL`）：
  `MeleeRangeMax=128`、
  行走用 `Speed*`、
  冷却用 `Attack*`。
  被分档的冷却是**活的**那个、
  把敏捷除进去了
  —— 一个 Death Knight 的
  2.2 s `cool1` 在 12 Agility 下是 "Average"。
  表里没有攻速词，
  于是两行都用 `MOVESPEED*`。
* **Damage Reduction 由未取整的护甲算出。**
  一个英雄的护甲是分数
  —— Death Knight 上 `realdef` 2.6
  —— 客户端面板打 "3"、
  板里打 "13%"
  （2.6 → 13.5 %；3 会是 15 %）。
  这正是 `UnitDef.armor`
  不再在加载时取整的原因。
* Upgrade 行只出现在面板角框出现处
  （`upgradeBoxes`），
  并以所有者的等级点名研究
  （`UpgradeRegistry.name`，
  它把等级 0 钳到第一个名字）。
* Hero Attributes：`COLON_HERO_ATTRIBUTES`、
  一个空行、
  然后每属性一块；
  主属性那块带 ` - ` + `PRIMARY_ATTRIBUTE`
  和伤害行。
  每点数字是 MiscGame 的
  （`StrAttackBonus`、`StrHitPointBonus`、
  `IntManaBonus`、
  以及 `BONUS_DEFENSE_FIXED`
  配 1 / `AgiDefenseBonus` = 3）。
* 该文件也带每个 tip 的
  `_V0C`/`_V0M` 孪生
  —— 《混乱之治》的伤害表。
  我们读 TFT 行。

## 引擎自己的命令按钮

Move、Stop、Hold Position、Attack、
Attack Ground、Patrol、Build、
Set Rally Point、Hero Abilities
和四个 Cancel **不是技能**，
于是没有 `AbilityStrings` 行。
游戏把它们放在
`Units\CommandStrings.txt`，
各一个 `[Cmd*]` 段：

```
[CmdHoldPos]
Tip=|cffffcc00H|rold Position
Ubertip="Orders your units to stand where they are and attack units that are within range. When
on Hold Position your units will not chase down enemy units that run away, nor move to engage
ranged attackers."
Hotkey=H
```

`Tip` 已经把热键字母镀金，
于是标题自己与按钮角上的字母配对、
没我们的事。
Ubertip 比一行转述丰满得多、
且说玩家真需要的东西：
一次 Move 到一个**单位**上会跟随它、
Hold Position 不会追、
集结点可以设在矿或树上以自动采集。
`cmdSection` 读它们
—— 以及旁边的 `Hotkey`，
那是 Move 的 M 和 Rally 的 Y
在整个游戏中任何地方被写下的**唯一**之处。
随每次调用传入的兜底
是文件自己的英语和文件自己的字母，
于是一个未挂载安装读起来、
答起来一样。

> **把这一切藏了一年的坑。**
> `MappedData` 加载时把每个属性键小写，
> 于是 `map["Tip"]` 是 `undefined`、
> 且一直是。
> 按文件自己的大小写读，
> `loadCommandStrings` 在任何 `[Cmd*]` 段里
> 什么都找不到、
> 每个引擎命令按钮都静默兜底到
> 调用旁的英语
> —— 英语安装上不可见，
> 且恰是"读文件"本该在任何别的安装上
> 防住的那个 bug。
> 在接 `Hotkey` 时发现（议题 #142）。
> `[Errors]` 那一半从没这毛病，
> 因为那个循环把它**找到**的键小写、
> 而非按名字点名。

有两个选项改变这一段产出什么，
都在 Options → Gameplay → "Hotkeys:"
（[`src/data/hotkeys.ts`](../../src/data/hotkeys.ts)）下：

* **Grid。** 键是按钮在卡上的**位置**、
  根本不在名字里，
  于是 `gridTitle` 剥掉镀金
  —— 它如今会指向一个什么都不做的键
  —— 并把真键印在名字之后，
  用 `ITEM_NAME_HOTKEY` 恰为此所用的
  圆括号和 `|cfffed312` 金：
  "Train Peasant (Q)"。
* **Custom。** 玩家的 `CustomKeys.txt`
  （[`src/data/customKeys.ts`](../../src/data/customKeys.ts)）
  在任何东西读之前
  改写上表里的 `Tip` 和 `Hotkey`，
  于是这里没有任何东西知道发生过。
  那份文件也是唯一给一个 `[Cmd*]` 段
  `Buttonpos` 的东西
  —— 原生文件一个都不带。

这些段定下三件转述会弄错的事：

* **Build 按种族。**
  `[CmdBuildHuman]`/`[CmdBuildOrc]`
  说 "Build Structure"、
  `[CmdBuildNightElf]` 说 **"Create Building"**、
  `[CmdBuildUndead]` 说 **"Summon Building"**
  —— 而 Ubertip 说 "create" 和 "summon" 来配。
  一个 Wisp 不 build、
  一个 Acolyte 也不。
  `buildCmdKey` 问的是**工人**、
  不是大厅座位，
  于是一个被转交的工人
  保留自己种族的卡。
  （`[CmdBuild]` 和 `[CmdBuildNaga]` 也存在。）
* **Cancel 是四个按钮。**
  `[CmdCancel]` 丢掉一条尚未发出的*指令*；
  `[CmdCancelBuild]`、
  `[CmdCancelTrain]`
  （"Stops training the current unit."）
  和 `[CmdCancelRevive]`
  是同一槽各自的段。
* **Set Rally Point**
  是 `Set Rall|cffffcc00y|r Point`
  —— 镀金的字母不是第一个。

每段还带一个 `Hotkey`，
我们**还**不读：
我们这些已与文件对每个都一致
（M/S/H/A/P/B/Y/O），
而 `[CmdCancel]` 的是原始 VK 码 `27`。
读它们是通向 `CustomKeys.txt`
—— 玩家自己的重绑文件
—— 的门，
属于那份工作而非这里。

## 板在静止光标下刷新

命令 tooltip 对光标所在槽
**每帧**重新显示
（`Hud.refreshCmdTooltip`），
对着该槽此刻所装的东西
—— 不只在 `pointerenter`。
理由是 tooltip 所说的多数东西
是一次*读数*：
花费行通过把价格与钱袋比较而变红、
黄色 "Requires:" 行是你缺的科技、
而 DIS* 孪生是一条前置。
它们每一样都在光标静坐时变化，
而 `pointerenter` 只在它移动时触发。
十二个按钮只构建一次、只重新穿衣，
于是光标下的元素也从不改变；
旧代码在卡的 key 变化时藏起板、
等一个永不到来的 enter，
这正是 Farm 的红色 80
在金币到了之后仍红着
直到你重新悬停的原因。
对板的每个写入方都经 `setTooltip`，
它只在 HTML 不同时才写 DOM，
于是每帧重显只花一次字符串比较。
`:hover` 被直接询问，
因为一个空槽是禁用按钮，
而禁用按钮不会被通知光标离开它。

## 金矿的工人数穿同一身衣服

游戏打在一座金矿上的 `3/5`
—— 一座三个 Peasant 在劳作的经典矿，
以及 Entangled 或 Haunted Gold Mine alike，
读 `5/5` 时变绿
—— 用 tooltip 自己的美术画
（一座经典矿没有自己的工人数列，
于是它的 `/5` 是 `Abgm`/`Aenc`
的 "Max Number of Miners"
—— `SimWorld.classicMineCrew`
—— 且一个工人只在其指令仍是
`harvest` 或 `return` 时才计入，
于是把一个从矿上拉走
就把它从计数里拿掉）
—— tooltip 石板周围的
`human-tooltip-border` strip
—— 所以 `.unit-crew-count` 共用
`.hud-tooltip.skinned` 的九宫格和填充
（`worldOverlays.ts` 的 `syncCrewLabels`）。
它**说**什么是一个按方的事实：
只有本地玩家及其盟友的工人计入，
敌人有人的矿什么都不浮
（连 `/5` 都不），
且它需要对矿有视野。
在主机上那是本地座位的
`SimWorld.mineCrewFor`；
一个客户端按接收者收到答案
（`MineSnapshot.crew`/`crewCap`），
因为本可据以计数的采集目标从不过线。

## 仍未关闭

* **花费数字的颜色。**
  我们是 `#fed312` 金、
  付不起时变红。
  参考截图在金上一致，
  红未核实
  —— 引擎把两者都硬编码。
* **卡上方的间隙**
  是 1080 参考下的 48 px，
  为避开控制台美术自己的上边缘而选、
  而非从任何东西实测。
* **Enhanced Tooltips。**
  Options 面板的 `TooltipsCheckBox`
  （`ENHANCED_TOOLTIPS`、
  `EscMenuOptionsPanel.fdf`）
  自议题 #142 起从面板上**消失**
  —— 它接的是 `applied: false`、
  一个什么都不改的 tooltip 开关，
  而真实选项加了什么从未确立。
  上面描述的板是 OpenWar3 一直画的那一块。
  若哪天差别被确立，
  回来的是那一行、
  而非行为在一个谁都看不见的设置下改变。
* **`ToolTipStonesIcon`** 未用：
  melee 里没东西花 Mana Stones。
  一张自定义地图可能。

## 没有 tooltip 的被动没有按钮，且一等级的 tooltip 保住它的位置

`Tip` 和 `Ubertip` 是逐等级列表，
而一张地图**清空**的条目
就是那一等级的条目：
`Tip="","Permanent Invisibility - [Level 2]",…`
说的是 1 级没有标题。
加载器过去丢掉空条目，
把之后每个等级往下挪一位
（`ranked`，`src/data/abilities.ts`）。

它要紧是因为它所喂的规则：
**一个在其单位所持等级上既无 Tip
也无 Ubertip 的被动不画命令按钮**
（`pushAbilityButtons`）。
被那样塑造的原生行
正是游戏什么都不显示的那些
—— 喷泉的 `ACnr`/`ANre`、
Healing Ward 的 `Aoar`、
Disease Cloud 的 `Aap2`，
各带一个 `Art` 而没有词
—— 而地图刻意用它藏被动。
DotA v6.71b 有 32 个：
它的 "Spell Damage Reduction" 行、
它的英雄光晕、
以及 `A20L`，
即欺诈之雾给出的隐身
—— 一份 Rikimaru 大招的拷贝、
同样的 `Art` 和 `Buttonpos`、
1 级的词被清空、别无改动。
在真实客户端里，
被烟里的英雄那格卡是空的、
而 Rikimaru 的显示图标。

## 一个 Status buff 的标题是绿或红，且没有文件说哪个

悬停 Status 行图标升起同一块板：
buff 行的 `Bufftip` 压在
`Buffubertip` 之上。
**标题**带色
—— 正面 buff 绿
（Bloodlust、Unholy Frenzy、
Lightning Shield、Spirit Link）、
负面红（Curse、Slow）
—— 从 1.30.4 客户端读出，
其字形核经一张压缩截图
采样为 (14,246,18) 和 (227,10,9)：
纯 `|cff00ff00` / `|cffff0000` 对
（`.hud-tooltip-buff-positive`/`-negative`）。

安装里没有任何东西带那个颜色
或其后的极性。
`Bufftip` 是纯文本，
而 `AbilityBuffData.slk` 唯一的标志
`isEffect` 在 Bloodlust 和 Curse 上都是 0。
所以极性按驱散已经裁定的方式裁定
（spells.ts 的 `worthDispelling`）：
**由谁下的 buff**。
`SimBuff.hostile` 在 buff 落地处被盖章
（`applyBuffInternal` → `buffHostile`）：
由对持有者敌对的一方
（sim 的有向 `hostile`）下的是负面；
一个已消失或 NEUTRAL PASSIVE 的来源
（Fountain of Health 的光环）
回落到种类
—— 眩晕、减速、持续伤害
无论谁施放都是负面。
它在权威上裁定、
并作为一个位过线（codec 16），
因为一个客户端可能看不见施法者去问，
而 `UnitRemoveBuffsEx`/`UnitCountBuffsEx`
按同一个章排序。

标题下，
一个其技能有**多于一个**等级的 buff
打印自己的一行
`COLON_LEVEL_FORMAT` "Level: 2"
—— 灰、数字白
—— 与标题和正文各隔开半行
（从同一客户端读出，2026-12-14）。
Devotion Aura、Brilliance Aura 和
Frost Armor 带着它、
在 1 级也带；
War Drums、Bloodlust、Slow 和
Unholy Frenzy 只有一个等级、不带
（spells.ts 的 `buffLevel`）。
等级在 buff 落地处盖章
（`SimBuff.level`）并随之过线
（codec 20）。
同一光环的两个来源中取较强者。

## 一个施法者的 Rank 卡

一个可训练的施法者
（Priest、Sorceress、Shaman、
Witch Doctor、Spirit Walker、
两个 Druid、Banshee、Necromancer…）
在英雄放属性的地方有第三块：
`SimpleInfoPanel.fdf` 的
`SimpleInfoPanelIconRank`，
Damage 块的形状压在 `COLON_RANK` 上。
其中一切都是类型自己的：
图标是 `Casterupgradeart`
（一个没声明它的类型没有这块）、
名字 `Casterupgradename`
= Initiate / Adept / Master，
而角框里的数字是**所有者**
在该单位 `upgrades` 中
`caster` 类研究的等级
（`SimUnit.casterUpgrade`，
带在单位上好让敌人的也能被读，
像攻击和护甲数字那样）。
一次地图编辑经
`ucua`/`ucun`/`ucut` 到达它。

它的板，在 2、1 和 0（客户端自己的）：

    Rank:
    Name:  Master                                    (grey)
    Upgrade: Banshee Master Training - Level 2       (grey)
    Spells:
    - Curse …                                        Casterupgradetip at that level
    <blank>
    CASTER_UPGRADE_TIP                               from Adept up; an Initiate has none

一个 Initiate 的 Upgrade 行
在 0 处点名他**还没**拿到的研究：
"Priest Adept Training - Level 0"。
