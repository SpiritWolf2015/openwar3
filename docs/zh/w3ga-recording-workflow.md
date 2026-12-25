# 无人值守录一份 `.w3ga` —— computer-use 工作流

[English](../w3ga-recording-workflow.md) | 简体中文

这是一份给**有 computer use**（能看桌面、能点）的 agent 用的 runbook，
把一份 `.w3g` 在没人碰键盘的情况下变成一份 `.w3ga`。
`.w3ga` 是什么、以及这里点名的工具，
都在 [`docs/w3ga.md`](../w3ga.md)。先读那份。

**状态：2026-12-20 由一个 agent 端到端跑通**，
用 [computer-use-linux](https://github.com/agent-sh/computer-use-linux)，
在同一次游戏会话里一份接一份地跑了数份回放。
下面的位置是**游戏窗口自己**的像素
（1920×1080，窗口上 `relative: true`），
从它的截图读出；
每次点击前仍要截一张图，
因为一道正在滑入的菜单还没停在它将要停的地方。

## 为什么非要屏幕不可

除回放之外的一切都是一条命令。
回放不是，只为一个理由：Reforged 只有被 Battle.net app 启动时才是**已登录**到达的。
由它的 exe 启动 —— 隐藏与否 ——
它会停在自己的 Battle.net 登录处（见下"在隐藏 display 里试"）。
于是游戏必须由开发者真实桌面上、app 里 **Play** 的一次点击打开，
回放从它的菜单里启动。
它不能在后台跑：computer use 驱动可见的屏幕，
而游戏在回放的整段时间里把它接管。
在开发者不用这台机器时跑它。

## 规则

- **绝不打密码、邮箱或验证码。** 如果游戏或 app 显示登录，
  停下并告诉开发者。那是他们的事。
- 只点 Battle.net app 和 Warcraft III。桌面上别的都不属于这里。
- 不改动游戏的任何东西：不换地图、录像原样拷贝。
  写进游戏文件夹的唯一文件是那份拷贝
  `Replays\w3ga\current.w3g`，watcher 做完会移除它。
- 如果游戏崩了，它的崩溃对话框的 **Send to Blizzard** 是勾上的：
  取消勾选，然后 **Close**，再用 **Play** 重启。

## 这台机器上的路径

| | |
|---|---|
| 游戏文档（`$DOCS`） | `/home/owner/Games/battlenet/pfx/drive_c/users/steamuser/Documents/Warcraft III` |
| Battle.net app | 已在 Proton 下运行（`~/Games/battlenet/run.sh`）；若没有，请开发者启动并登录 |
| 游戏所见的回放 | Replay 列表 → 文件夹 `w3ga` → `current` |

## 步骤

1. **构建工具**（每份 checkout 一次）。

   ```bash
   npx tsc -p tools/tsconfig.w3g.json
   ```

2. **准备。** 把录像拷成 `Replays\w3ga\current.w3g`，不改。

   ```bash
   node tools/replay-converter/record.cjs prepare <replay.w3g> --docs "$DOCS"
   ```

   录像的地图必须在录像所说的位置
   （一份 W3Champions 回放在 `Maps\W3Champions\…`），
   与它被打出时完全一致。

3. **后台起 watcher。** 它需要游戏**在跑**
   （API 的那一段是游戏的），打开 API、
   等这份录像的地图一次全新开始、
   把它采到结尾、并在录像旁写出 `<replay>.w3ga`。
   它是唯一知道回放结束了的东西
   —— 别从屏幕判断那个。

   ```bash
   node tools/replay-converter/record.cjs watch <replay.w3g> --docs "$DOCS"
   ```

   如果它说没有 Observer API 段，游戏还没跑起来：先做第 4 步。

4. **打开游戏 —— 或留着已开着的那个。** 各份回放之间不需要重启。
   若 Warcraft III 没在跑，在 Battle.net app 里：
   Warcraft III 标签 → **Play**（左下蓝色按钮），
   等主菜单（约 20–45 s）。
   这里出现登录就是停下（规则）。
   如果它**在**跑、还在上份回放里，先按第 7 步的出去方式离开它。

5. **打开回放**，从主菜单：**REPLAY**
   （右侧面板第三个按钮，
   面板停稳后约 (1548, 661)
   —— 它是滑入的，滑动期间一次点击什么都不做）
   → 打开文件夹 **w3ga**（在它那行点两次、约 (138, 362)、
   相隔 0.1 s；一次点击只选中它）
   → `current.w3g` 那行被选中、右面板显示
   回放的地图、玩家和时长 —— 核对它们是这份的
   → **WATCH**（右下，约 (1647, 846)）。
   那行右端的红色垃圾桶会删掉回放：
   绝不点靠近一行右端的地方。
   列表在一次会话内记得文件夹，于是下次打开就在 `w3ga` 里。

   不要把回放作为 app 的 "additional command line arguments"
   （`-loadfile …`）传进去：
   存着它时，游戏起来停在登录处。
   app 里游戏的设置必须为空。

6. **把速度设到 4X。** 回放以 **1X** 开始。
   回放面板在右下（"Replay Vision"、
   已过时间和速度，然后四个按钮：暂停、更快、更慢、重来）。
   点 **faster**（双上箭头，约 (1740, 776)）**两次**、
   相隔 0.4 s，直到面板读 **4X Speed**。
   速度就是细节：API 每 200 ms **墙上**时间刷新，
   于是一个样本落在每 0.2 游戏秒 × 速度
   —— 4X 时 0.8 s（一局 25 分钟约 6½ 分钟）、
   8X 时 1.6 s、64X 时 12.8 s。
   样本之间丢的只有它变化的**时刻**，
   凡是一个总量的（采到的金、造成的伤害、击杀）都不丢。
   之后别动屏幕：不暂停、不 seek（往回 seek 会把录制以 INCOMPLETE 结束）。

7. **等 watcher，再离开回放。** watcher 打印 `the replay has ended`
   和一段总结。只有到那时：**F10** → **End Game**（约 (960, 573)）
   → **Quit Mission**（约 (960, 306)；**不是** Exit Game，那会关掉 Warcraft III）
   → Match Results 屏 → **BACK**（左下，(115, 1041)）
   → 主菜单，准备第 2 步的下一份回放。
   游戏对局内菜单把对按钮的**第一**次点击当作 hover：
   每个按钮点两次、相隔 0.8 s。

8. **核对结果。** 总结必须说 `complete`、
   且时长与录像相差一两秒内。
   各位玩家的 `mined` 金与木可以和对局自己的页面比
   （W3Champions 显示它们）—— 它们是游戏自己的计数器、应当一致。

9. **转换它。** `.w3ga` 在 `.w3g` 旁时：

   ```bash
   node tools/replay-converter/convert.mjs <replay.w3g>
   ```

   写出 `<replay>.o3r`，即被引导到 `.w3ga` 的 OpenWar3 回放，
   并通过播回来核对
   （[`tools/replay-converter/README.md`](../../tools/replay-converter/README.md)）。

## 学到的

- 游戏可以在各份回放之间一直开着；
  `prepare` → Replay → `w3ga` → `current` → Watch 就是整个循环。
- app 的游戏设置里存着一个 `-loadfile` 实参，会让游戏起来停在登录处；
  没有它，Play 是登录状态。
- app 启动过它一次之后从 shell 启动游戏
  —— 或很快地重启它 —— 会停在登录处。
  靠那次点击启动它。
- 退出一次回放崩过游戏一回（一次会话跑了很多份之后）。
  崩溃对话框是游戏自己的；用 Play 重启仍是登录状态。

## 在隐藏 display 里做 —— 试过，行不通（2026-12-20）

游戏由它的 exe 启动进一个嵌套 X display
（一个 1920×1080 的 Xephyr，作为窗口显示好让开发者能够到；
游戏画 1920×1080，更小的 display 会把登录表单切掉）。
只往那个 display 里送输入是可行的
（在 `:77` 上 XTest，绝不用 `:0`）：Options 和 Back 都应答了。但：

- 开发者在那里登录了，而游戏随后停在它的狮子门屏上
  （只有 Options 和 Exit Game）、从没到主菜单。
  Options → Back 也没把它推过去。
- 同一 display 里一次全新启动直接回到登录表单，
  且 "Keep me logged in" 勾着。
  游戏自己的登录在 app 之外的一次重启中存活不下来。

于是真实桌面上 Battle.net app 的 **Play** 仍是唯一登录状态的启动。
驱动它需要一个 Linux 上的桌面控制工具；
[agent-sh/computer-use-linux](https://github.com/agent-sh/computer-use-linux)
（MIT，支持 X11 Cinnamon）是这里装的那个：
Claude Code 插件
（`claude plugin marketplace add agent-sh/computer-use-linux`，
随后 `claude plugin install computer-use-linux@computer-use-linux`），
其 launcher 取它钉住的 release 二进制并核对 sha256。
在 X11 上它经 **`xdotool`** 送输入
（`sudo apt install xdotool`）；
它的就绪检查是 `computer-use-linux doctor`。
