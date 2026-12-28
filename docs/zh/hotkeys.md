# 热键 —— 哪个键按下哪个按钮

[English](../hotkeys.md) | 简体中文

Options → Gameplay → **"Hotkeys:"**
提供三种，而这一行是 OpenWar3 的
（[`src/overrides/ui/OptionsMenu.fdf`](../../src/overrides/ui/OptionsMenu.fdf)）：
2003 年的界面在这里放的是一个复选框
"Custom Keyboard Shortcuts"，
那是三个答案之一、而非整个问题（议题 #142）。

动 [`src/data/hotkeys.ts`](../../src/data/hotkeys.ts)、
[`src/data/customKeys.ts`](../../src/data/customKeys.ts)、
[`src/ui/hud.ts`](../../src/ui/hud.ts) 的按键处理器，
或 [`src/render/mapViewer.ts`](../../src/render/mapViewer.ts)
的 `cmdSection` 之前，先读本文。

| 档 | 键从哪来 | 在哪实现 |
|---|---|---|
| **Legacy**（默认） | **数据**带的一个字母 —— 技能/单位/升级/物品行的 `Hotkey`，或引擎自己按钮的 `[Cmd*]` 段里的 `Hotkey` | 哪里都没有：卡一直是这么做的 |
| **Grid** | 按钮在卡上的**位置** | `hotkeys.ts`，在 HUD 的按键处理器里 |
| **Custom** | 玩家的 `CustomKeys.txt` | `customKeys.ts`，在 SLK 边界处 |

**三者不是同一件事的三份实现，这正是要点。**
Grid 是一套**键盘**方案
—— 它改的是一个键如何找到按钮、
且不读关于按钮的任何东西。
Custom 是一层**数据**覆盖
—— 它改的是按钮上写着哪个字母，
而卡随后像 Legacy 一样按字母找到它。
这正是为什么 `gridHotkeys()` 对 `custom`
回答 **false**，
也是为什么 HUD 的按键处理器里
完全没有提到 custom keys。

## Grid

命令卡是 4×3，
左手下方那块键也是 4×3、逐行对应：

```
 Q W E R        ← 卡的顶行
 A S D F        ← 中行
 Z X C V        ← 底行
```

口袋随之移动，
取紧靠那只手右侧的 2×3 块
—— **T/Y、G/H、B/N**
—— 与小键盘 7/8、4/5、1/2 是同一形状。
小键盘两种方案下都活着，
因为它也是一个位置。

每个 grid 键读 **`KeyboardEvent.code`**、
绝不读 `.key`。
Grid 是关于键盘**形状**的主张：
不管布局在上面印什么，
左上四个键就是卡的顶行。
Legacy 正相反
—— 数据点名的一个字母
—— 继续读 `.key`。

口袋在卡**之前**被问。
两组字母不重叠，
但一个物品栏键是更具体的声明，
与处理器里它上方的小键盘块是同一个顺序。

tooltip 必须跟着绑定走，否则它撒谎：
Legacy 把键镀在名字**里面**，
因为键正是从那里来的
（`|cffffcc00M|rove`），
而一个 grid 键根本不在名字里。
所以 `gridTitle` 剥掉镀金、
把真键印在名字之后
—— "Train Peasant (Q)"、
"Potion of Healing (T)"
—— 用圆括号和游戏自己的
`ITEM_NAME_HOTKEY` 恰为此所用的
`|cfffed312` 金色。

## 自动施法开关

原版切换自动施法只有一种方式：
在其按钮上右键，
OpenWar3 也是。
按一次热键，像左键一样，是**施放**：
`pushAbilityButtons` 给每个自动施法按钮
`ability:` 作 `id`、
`autocast:` 作 `altId`，
而只有 stance（`isStance`：Defend、
Magic Defense、Prioritize）
在两者上都有开关。
（双击热键切换自动施法曾是我们的做法一阵子，
后应开发者要求撤掉。）

HUD 在对局中还吞掉每个 Ctrl + 字母：
下指令时按着 Ctrl 意为
"active subgroup only"，
于是 Ctrl+R 是一条合法指令，
否则会重载浏览器标签。

## Custom —— `CustomKeys.txt`

**格式自己说明自己。** 每个安装都附带
`CustomKeyInfo.txt`，
它是本节一切的来源；
旁边的 `CustomKeysSample.txt`
是把整套默认值写出来、随时可改的版本。
先读那两份再读这里。

一个段是一个 **OBJECT ID**
—— 单位、技能、升级、物品
—— 或引擎自己某个 `[Cmd*]` 段，
且它可设**十一**个字段、不多一个：

| 族 | 字段 |
|---|---|
| 热键 | `Hotkey`、`Unhotkey`、`Researchhotkey` |
| 按钮位置 | `Buttonpos`、`Unbuttonpos`、`Researchbuttonpos` —— `x,y`，x=0 最左 … x=3 最右，y=0 顶 … y=2 底 |
| tooltip | `Tip`、`Untip`、`Researchtip`、`Revivetip`（祭坛的）、`Awakentip`（酒馆的） |

酒馆不*复活*英雄，它**唤醒**一个
—— 游戏自己的词、在自己的注释里：
`Units\MiscGame.txt` 在
`HeroMaxAwakenCostGold` 上写
"Max awaken (tavern) cost of a hero"，
而给它定价的整条阶梯拼作 `Awaken*`，
祭坛的则是 `Revive*`。
所以两个 tip 是两个按钮上的两个字段。
原生数据在带任一个的全部 89 个英雄行上
把它们写得**一样**
（暴雪给两者都写了 "Revive <hero>"，
因为 "Revive" 仍是玩家看到的词），
这意味着一份只挪动其中一个的
`CustomKeys.txt`
是唯一能看着它们被分别读取的办法。

一个逗号列表对有等级的动作是**每级一个值**：
`[Rhme] Hotkey=X,Y,Z` 是人族近战升级的三级，
而 `Tip=` 要三个来配。

**十一且不再多。** `OVERRIDABLE`
刻意是一份封闭清单。
这个文件是**玩家的**
—— 手工编辑，或由大家都在用的某个
热键生成器写出
—— 而它被直接合到游戏自己的数据表上。
一次笼统的合并会让它改写一列伤害。
它可以重绑、改措辞；
它不可以改游戏，
而 [`tools/tests/custom-keys-test.cjs`](../../tools/tests/custom-keys-test.cjs)
钉住这点。

### 合并在哪

四个注册表（单位、技能、升级、物品）
和 `commandStrings`
各从安装的 `*Strings.txt` / `*Func.txt`
构造一份 `MappedData`，
随后从它读 `Hotkey` / `Tip` / `Buttonpos`。
覆盖就加在**那里**，
每表一次 `layCustomKeys`
—— 于是命令卡、学习页、商店和每个 tooltip
都读玩家的值、而不必知道这个功能的存在。
这也正是文件自称所做之事：
"Entries in this file will override the existing default shortcuts."

引擎自己的按钮是没有对象行可承载编辑的那一半，
而一份真实 `CustomKeys.txt` 频繁挪动它们
（`[cmdrally] Hotkey=F`）。
它们的落在 `Units\CommandStrings.txt` 的表里，
这正是为什么**字母不再在 `cmdSection`
的十五个调用点被重新敲一遍**：
写在 `mapViewer.ts` 里的一个字母，
是任何 `CustomKeys.txt` 都挪不动的字母。

### 三个陷阱，每个都静默失败

1. **行尾。** mdx-m3-viewer 的 `IniFile`
   只按 `"\r\n"` 切、别的都不认。
   这是唯一一份由**玩家**写的游戏文件
   —— 任何 OS、任何编辑器、或由生成器
   —— 于是一份只有 LF 的文件不是边角情形，
   而不归一化它会被解析成一整行、
   一个段都出不来。
   那看起来恰像 "custom keys do nothing"。
2. **大小写。** 游戏的行是 `Anei`、
   `CmdRally`、`Rhme`；
   一份真实文件写 `[anei]`、`[cmdrally]`。
   `MappedData.getRow` 是精确查找，
   于是直接 `load()` 该文件会在 `Anei`
   旁边凭空造出第二行 `anei`、
   什么也没覆盖。
   因此覆盖层遍历**目标**的行
   并不区分大小写地匹配，
   这也意味着一行只会被**覆盖、绝不被发明**：
   一个点名安装里没有的东西的段
   什么也找不到、被丢掉。
3. **`Hotkey=` 有时是一个数字。**
   `[CmdCancel] Hotkey=27` 在附带的文件里，
   而 27 是 `VK_ESCAPE`
   —— 引擎在键没有字母处写一个虚拟键码，
   Tip 用文字说明了它
   （"Cancel (|cffffcc00ESC|r)"）。
   当字母读它就是 "2"。
   `keyName` 解析它能点名的码、
   其余回答 ""，
   把调用方自己那个键留着。

### 文件在哪

`CustomKeyInfo.txt` 在连续两段里
点名两个位置
—— 1.30 的用户数据路径
`Documents\Warcraft III\CustomKeyBindings\CustomKeys.txt`，
随后 "once a customization file has been created
in the **installed folder**"。
用户数据文件夹在安装之外、
因而也在一次文件夹选择能看到的一切之外，
所以 OpenWar3 认的是 installed-folder 那个拼法，
外加安装内部同样的 `CustomKeyBindings\`
子文件夹，
以防玩家把文件挪到游戏可被指向的地方时
保留了那个形状。

它是 exe 旁边的一份**松散**文件、
不是归档条目，
于是不能经其他每张表所由以读取的
`DataSource` 到达。
它改搭载在 `PickedInstall.customKeys` 上，
由 `loadProfile` 交给数据层
—— 三道安装门都过的唯一函数
（浏览器选择器、桌面应用的 manifest、
`?dev` 启动），
与版本门在那里被问是同一理由。

### 它够不到什么

* **地图自己的对象数据赢。** `w3u`/`w3a` 编辑
  在 SLK 之后应用。
  一张地图的自定义技能有一个
  任何 `CustomKeys.txt` 都点不出名的 id；
  一个基础技能若被地图刻意挪过热键，
  就保留地图的。
  （`uawt`，`Awakentip` 的地图数据那一半，
  直到议题 #142 本身也在那份未实现清单上
  —— 于是一张设了它的地图什么也没设。
  它现在落地在 `UnitDef.awakenTip` 上。）

## 编辑器（议题 #156）

"Hotkeys:" 处于 **Custom** 时，
一个图标按钮立在下拉框右侧
（`HotkeyEditorButton`
—— Battle.net 的 Profile 按钮重述：
`StandardIconicButtonTemplate`
配 `bnet-mainmenu-profile-up/down/disabled.blp` 面）
并打开热键编辑器
—— 玩家写这个文件时所用的那些
网页生成器的游戏内版本
（该议题链接了 jcfields 的
warcraft3-hotkey-editor）。
它是我们的一个模态 glue 对话框
（[`src/overrides/ui/HotkeyEditor.fdf`](../../src/overrides/ui/HotkeyEditor.fdf)、
[`src/ui/hotkeyEditor.ts`](../../src/ui/hotkeyEditor.ts)）：
种族页签、该种族的单位、
所选单位的命令卡、
以及所选按钮的键。

* **目录是读出来的、不是列出来的。**
  [`src/data/hotkeyCatalog.ts`](../../src/data/hotkeyCatalog.ts)
  从游戏据以构造自己卡的那些表构造每张卡
  —— `abilList`/`heroAbilList`、
  func 行的 `Trains`/`Researches`/
  `Upgrade`/`Builds`/`Sell*`/`Makeitems`，
  以及带 `CommandFunc.txt` 位置的 `[Cmd*]` 段。
  名册是 `UnitUI.slk` 的
  `special` = 0、`campaign` = 0、`inEditor` = 1，
  外加酒馆英雄、中立商店和三种 melee 形态。
  一个英雄有第二张卡（`Research*` 字段），
  一个工人有一张 Build 卡。
* **卡就是游戏内的卡。** 它的按钮戴
  同样的角标键徽章
  （`.hud-count-badge.hud-hotkey-badge`），
  两个按钮共用的一个键变红，
  而一个按钮被**拖**到另一个槽来挪它
  （与原来在那儿的交换 `Buttonpos`）。
  拖拽是 pointer 事件加一张图标的图，
  绝不是 HTML5 drag-and-drop：
  那会把浏览器的拖拽光标放到屏幕上。
* **General 页签**（六个里的第一个，
  [`src/data/generalKeys.ts`](../../src/data/generalKeys.ts)、
  [`src/ui/hotkeyGeneral.ts`](../../src/ui/hotkeyGeneral.ts)）
  装着不属于任何单位的键，
  且它立着时单位列表列的是它的**组**：
  Unit Orders、Selection、Control Groups、
  Camera、Inventory、Interface。
  只有 Unit Orders 可编辑，
  因为只有它在文件够得到的范围内：
  `[CmdMove]` … `[CmdCancel]`
  是与别处一样的段，
  一次编辑会在每张卡上挪动那个键。
  其余在 1.30.4 里都固定、
  并以游戏自己的话只读展示：
  `UI\HelpStrings.txt`（游戏内 Help 页）
  按键排序、
  小地图列的 `MINIMAP*TOOLTIP` 串给 Alt-G/T/A/R、
  Tip50 给小键盘口袋、
  Tip53 给 Shift，
  以及我们自己的 "-"（议题 #131）
  和自动施法双击。
* **Esc、Shift、Tab、Alt、Ctrl、
  F1–F12 和数字行被保留**（`reservedKey`）
  —— 每一个在每张卡上本就意味点什么
  （取消、排队/附加、子组、
  两个按住指令修饰键、
  英雄与菜单、十个编队），
  而 HUD 在问卡**之前**就应答它们。
  小键盘上敲出的一个数字也被拒：
  它把同样的 `Hotkey=7` 写进文件。
  设置键时按下一个会在状态行说明、
  并继续监听，
  在种族页签上和在 General 上一样；
  一个键是一个**字母**。
  玩家文件里已有的一个数字保持原样
  —— 只有编辑器拒绝写一个。
  Esc 只留给 Cancel。
* **tooltip 不被编辑。** 标题按游戏的画法
  显示 tooltip，
  而它镀金的字母自己跟着键走（`retip`）
  —— 用游戏的风格
  （`|cffffcc00M|rove`）
  或生成器的方括号
  （`(|cffffcc00Q|r) Move`），
  取该 tip 本已在用的那种。
* **文件被就地编辑**
  （[`src/data/customKeysDoc.ts`](../../src/data/customKeysDoc.ts)）：
  注释、空行、段顺序、
  以及编辑器没有按钮对应的段
  在一次保存后全都存活，
  而一个被设回安装自身值的值
  被从文件里**拿掉**。
  它自己读 INI，
  因为 mdx-m3-viewer 的 `IniFile`
  会剥掉值的外层引号、
  从而把带引号的逐等级列表
  （`Tip="a, b","c"`）读错。
  字节是 UTF-8，与游戏自己的文件一样；
  读取也接受一份 ANSI 文件
  （`src/vfs/gameText.ts`）。
* **Set All to Grid**
  （[`src/data/hotkeyEdits.ts`](../../src/data/hotkeyEdits.ts)）
  把 Grid 那一档写成字母：
  每个键变成它按钮所在格子的字母，
  于是玩家可以从 grid 起步、再改单个键
  （Cancel 在 Esc 上而不是 V）。
  它替换掉玩家原有的每一个键，
  所以像 Reset All 那样先问一次。
  一个被**挪过**的按钮保住它的位置、
  并取那个位置的字母。
  它覆盖每一个既有键又有格子的段，
  不只列出的 melee 卡，
  而 Reset All 清掉的也是同一批。
  一个字母没法跟着一个游戏自己挪动的按钮走，
  因为两个会要同一个格子
  （Grunt 和 Demolisher 在 0,0），
  或因为它一个也不点名（Boots of Speed），
  于是那些也拿到一个 `Buttonpos`
  —— 格子和键从此总是一致。
  两行共用一个库存键的，
  是同一按钮的两种形态
  （Head Hunter / Berserker），继续共用。
  Destroyer Form（`[Aave]`）有格子没有键，
  而顶着 Destroyer 的（`[ubsp]`），
  于是两者被绑在一起。
  只剩**一处**冲突：
  在 Ancient of Wonders 上，
  Uproot（每个 Ancient 的）和
  Select User（每个商店的）
  都要 3,2、于是都是 V，
  而 Grid 那一档把 Select User 放在 C。
  两行都没法为一栋建筑挪开：
  Goblin Merchant 的卡没有空格子。
* **Cancel 是四个段、一个按钮。**
  `[CmdCancel]`、`[CmdCancelBuild]`、
  `[CmdCancelTrain]` 和 `[CmdCancelRevive]`
  被绑在一起，
  否则瞄准时 Cancel 是 Esc、
  训练队列上方却是 V。
  Esc 可以为它、且只为它按下；
  那把它的行从文件里拿掉，
  Esc 本是库存键。
  在一局里 Esc 也总是取消。
* **保存经安装进来的那道门回去**
  （`PickedInstall.saveCustomKeys`）：
  浏览器选择器的目录句柄
  （在 Save 点击上请求写权限）、
  桌面外壳的 `ow3:customkeys-save`
  （仅字节；路径由外壳命名），
  以及开发服务器的 `POST /wc3/customkeys`。
  一次 Firefox `webkitdirectory` 选择
  没有写入方，
  于是在那里保存的键只活到本次会话、
  编辑器会说明这点。
  无论哪种，文本都变成下一局所读的文件
  （`saveCustomKeys` → `setCustomKeys`）。

`tools/tests/custom-keys-editor-test.cjs`
钉住就地写入方、重新镀金和目录。

## 在按钮上显示键

Options → Gameplay →
**"Show hotkeys on command buttons"**
（默认开）把按下每个命令按钮的键
印在按钮左上角。
它不是 2003 的一行
—— 游戏只在 tooltip 里点名一个键
—— 于是复选框是我们的
（`src/overrides/ui/OptionsMenu.fdf`
里的 `ShowHotkeysCheckBox`），
它的字符串也是我们的。
那个框**不是**新美术：
是游戏把数量盖进去的同一个
`countBadge` / `CommandButtonNumberOverlay` 框
（物品充能、商店存货、未花技能点），
于是一个键和一个计数读起来是同一族。

* **印什么跟着方案走。** Legacy 和 Custom
  印按钮自己的 `hotkey`；
  Grid 印槽的字母（`gridCommandKey`）。
  一个具名键被缩成它的键帽
  —— `[CmdCancel] Hotkey=27` 是 VK_ESCAPE、
  印 "Esc"，用更小的字面（`.long`）。
* **一个被动或灰掉的按钮什么都不印**，
  因为两者都不接受按下、
  按键处理器也跳过两者。
  一个你只是买不起的按钮仍应答它的键，
  所以它保留键。
* **键永远在左上**，
  在一个约占按钮三分之一的框里
  （计数的是一半），
  于是它永不与计数相撞。
  一个计数（商店存货）保留右下；
  学技能按钮的未花点数也在右下、
  与每个其他计数同尺寸
  （`style.css`，
  `.hud-cmd .hud-count-badge:not(.hud-hotkey-badge)`）。
  那个按钮在每个英雄的卡上都有、
  不管有没有点可花；
  没有点时它不戴计数。

## 一次改动何时生效

覆盖在注册表构造时应用。
Grid 作为键盘方案而非数据，
两种情况下都是活的
—— Custom 也经第二条路是活的：
场景每帧问一次
它构造时所用的覆盖是否仍是想要的那个
（`MapViewerScene.syncCustomKeys`，
一次身份比较），
而在不是的那一帧
它把表再多读两遍
—— 在旧覆盖下和在新覆盖下
（`withCustomKeys`）
—— 并把两者有分歧的那些**叶子**
写到**活的**行上
（`rekeyDefs`，data/customKeys.ts）。
就地写，
因为一局的行到处按身份持有；
按差异写，
于是地图自己的对象编辑留在原处、
且不必点名任何覆盖列。
这覆盖了编辑器的 Save、
"Hotkeys:" 行移上或移下 Custom、
以及在同一数据集上两局之间
在 glue 界面做的一次改动。

F10 → Options → Gameplay
带同一个 "Hotkeys:" 下拉框，
且当它写着 Custom 时、
旁边有编辑器的齿轮
（下拉框前空隙里的一个小裸图标；
那个面板没有放 glue 界面那种带框按钮的空间）。
它打开**同一个**编辑器
（`EscOptions.openHotkeyEditor`）。
一个从对局里升起的 glue 模态
（这个、Voice Control 的下载）
被挂进一个 `glue-dialog-scrim`，
而 style.css 把其中的界面
从"对局期间隐藏每个 glue 界面"的规则里豁免
—— 没有它只显示 scrim、
而界面只是变暗。
