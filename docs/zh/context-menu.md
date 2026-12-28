# 右键菜单

[English](../context-menu.md) | 简体中文

**OpenWar3 里每一个右键菜单都是
[`src/ui/contextMenu.ts`](../../src/ui/contextMenu.ts)。**
别再画一个，也别为某一个界面重新改它的样式：
带着你的行调 `openContextMenu`。

```ts
import { closeContextMenu, openContextMenu } from "./contextMenu";

openContextMenu(x, y, {            // 客户端像素：事件的 clientX / clientY
  title: "Echo Isles",             // 可选：被点的是什么，用标签金色
  items: [
    { label: "Open file location", onPick: () => reveal(path) },
    { label: "Favourite", checked: true, key: "F", onPick: toggle },
    { label: "Sort by", items: [ … ] },           // 子菜单
    "-",                                          // 分隔线
    { label: "Delete", danger: true, onPick: ask }, // 红色：不可撤销
  ],
});
```

它把自己放在窗口内，在外面按下、Escape、滚动、resize 或窗口失焦时关闭，
并在弹出期间接管键盘（方向键、Enter、某行的 `key`）。
手柄的 D-pad 只走它的行、不干别的（`MENU_ROWS`，`src/ui/gamepad.ts`）。
一个能弹出菜单的界面在自己的 `dispose` 里调 `closeContextMenu()`。

## 外观

Warcraft III 自己只有一个右键菜单：Battle.net 聊天室在名字上弹出它
（`UI\FrameDef\Glue\BattleNetChatActionMenu.fdf`；
`UI\MiscUI.txt` 的 [FontHeights] 称它为
"items in the right-click context menu in Battle.net"
并给出其类型 0.011）。它的形状就是那个菜单的 ——
一个标题、其下的行、角落在指针处。
它的**美术**是 glue PULLDOWN 下拉出来的列表
（`StandardPopupMenuMenuTemplate`：蓝色倒角边框、
指针所指行上的金色），是开发者从五种变体里挑出来的（"Menu blue"）。
勾选、图标、按键提示、分隔线和子菜单是我们的。
美术在玩家安装挂载时从其中读出（`setContextMenuSkin`，`main.ts`），
样式是 `src/style.css` 里的 `.ctx-*` 块。

## 新增一个的规则

- **在 FDF 列表上**，设 `ListControl.onContext = (value, x, y) => …`
  （`src/ui/fdf/widgets.ts`）。右键不会选中它落在的那一行，
  而灰掉的行仍会应答。
- **在此处不可能生效的行就不放进去**；别把它灰掉、也别让它失败。
  若一行都不剩，就不弹菜单。
- **任何不可撤销的事都先问**，用菜单自己的 Yes/No 框：
  `showGlueDialog({ buttons: "yesno", dimmed: true, … })`。
  `dimmed` 是我们自己的模态框所立其上的暗色背景。
  在问题里点名那样东西，并在之后的 `"ok"` 框里说明哪里失败了。
- **措辞**取自游戏的 `GlobalStrings.fdf`（它有 `DELETE`、
  `DELETE_REPLAY_MESSAGE`），否则取我们的
  `src/overrides/ui/GlobalStrings.fdf`。

## 现有的菜单

| 位置 | 行 |
|---|---|
| 一张地图，在 Custom Game 与多人创建界面上（`src/ui/mapBrowser.ts`） | Open file location、Delete |
| 一次回放，在 View Replay 上（`src/ui/fdfViewReplay.ts`） | Open file location、Delete |
| 一个存档，在 Load Saved Game 和 F10 菜单的 Save、Load 面板里（`src/ui/saveMenu.ts`） | Open file location、Delete |

各自能做什么取决于游戏怎么跑着
（`src/assets/mapFiles.ts`、`ReplaySink.reveal`、
`SaveSink.reveal`）：

| | Open file location | Delete |
|---|---|---|
| 桌面应用 | Electron 的 `shell.showItemInFolder`：Windows 上是选中该文件的资源管理器，Linux 上是文件管理器（`org.freedesktop.FileManager1`）。Linux 上会先把全屏游戏最小化，否则窗口开在它下面。 | 一张地图进系统回收站，没有回收站的地方就删除。一次回放或一个存档被删除。 |
| `pnpm dev` | 同上，经开发服务器，仅对本机页面有效（`tools/shell-files.ts`） | 同上 |
| Android | 地图的**文件夹**，在 Files 应用里（Android 无法指向单个文件）。不用于回放或存档，它们在应用私有存储里。 | 删除：被选中的文件夹背后没有回收站 |
| 浏览器标签页 | 没有：页面打不开文件夹 | 一张地图，若文件夹是以写权限选中的。一次回放或一个存档，从浏览器存储里 |

页面点名一个文件，由外壳裁定它是否可被触碰：`mapOnDisk`
（`electron/install.mjs`）只对安装自己 `Maps\` 下的
`.w3m`/`.w3x` 应答，Android 存储应用同一规则。
`tools/tests/map-files-test.mjs` 测的多半是它们拒绝什么。
