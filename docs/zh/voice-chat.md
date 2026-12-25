# 语音聊天（议题 #133）

[English](../voice-chat.md) | 简体中文

Warcraft III 1.30 没有游戏内语音，所以这里没有一样是游戏的 —— 形状是**我们的**、
也是开发者选的。被复用的只是游戏自己的聊天机制。

- **按键通话：** 按住 `/`（`e.code === "Slash"`，于是每种键盘布局上都是同一个键）。
  仅限 LAN 对局 —— 单人游戏没人可说话。打字时、按住修饰键时忽略，
  窗口失焦时释放。
- **谁听得见：** 聊天路由（`chatRecipients` 经 `voiceRecipients`，src/game/voice.ts）
  —— 默认 ALLIES，在 Advanced Options → **All Talk** 下为 EVERYBODY
  （`AdvancedOptions.allTalk`，面板第九行，仅开房游戏）。
  观战者只可能到达其他观战者。
- **线路：** 聊天再次拆分（src/game/matchLink.ts）。`vox` 只带音频由客户端 → 主机；
  主机从中继盖上发送者戳，并把 `voxs` 发给每个收听者。
  客户端绝不会被发给一个它无权收听的频道。
- **音频：** 16 kHz 单声道 8 位 µ-law（每个说话者约 16 KB/s），
  在 JSON 传输里以 base64 承载。麦克风在第一次按下时打开、
  两次按下之间保持静音（src/audio/voiceChat.ts）。
  它需要安全页面（localhost/https/Electron）。
- **HUD：** src/ui/voiceHud.ts，最多 4 块牌子（`VOICE_HUD_MAX`），
  沿右边缘、控制台正上方向下堆叠。每块牌子：种族符号
  （`UI\Glues\Loading\Backgrounds\Campaigns\<Race>Symbol.blp`）
  然后是名字，牌面**填满**说话者的颜色，
  按当前 Ally Color Mode 所涂的方式（`unitColor`，与聊天名字一样）
  —— 所以牌子本身就是队伍；没有单独的点。
  每 100 ms 重读一次，好让 Alt-A 重绘一块活牌子。
- **测试：** `tools/tests/voice-test.cjs`（路由、µ-law、说话者顺序）。
