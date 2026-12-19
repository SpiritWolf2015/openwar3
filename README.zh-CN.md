# OpenWar3

[English](README.md) | 简体中文

<img src="public/demoscreens/game2.avif" width="800">
<img src="public/demoscreens/game1.avif" width="800">

用 TypeScript 重制的 **Warcraft III** 引擎。**不附带任何暴雪素材** —— 运行时读取你自己的游戏安装目录。几乎所有带《冰封王座》的经典版 Warcraft III 都能用，从 1.17 到 1.31.1；推荐 **Warcraft III 1.29**，也就是 Battle.net 在重制版之外提供的 "Warcraft III (Legacy)" 安装。无论哪个版本，游戏数据都会被统一到当前平衡性补丁（[实现方式](docs/versions.md)）。

## 特性

- **跨平台** —— Windows、Linux、macOS
- **多人游戏断线重连** —— 掉线不再等于丢掉一局
- **Computer+** —— 更聪明、且绝不作弊的对战 AI（[工作原理](docs/computer-plus.md)）
- **超大编队** 与 **全选部队热键**（-）
- **内置地图下载器** —— 在地图列表里搜索并下载 EpicWar 地图，在游戏内浏览 Hive Workshop 和 wc3maps；局域网对战时若缺少主机地图会自动获取
- **热键编辑器** —— 在游戏内重绑任意命令卡并保存到 `CustomKeys.txt`
  （选项 → 游戏性 → 热键：自定义；[工作原理](docs/hotkeys.md#the-editor-issue-156)）
- **语音控制** 无障碍模式
- 多人游戏中的**按键通话语音聊天**

## 快速开始

从 [Releases](../../releases) 下载桌面应用，运行后指向你的 Warcraft III 文件夹。它会记住该目录并自动更新。

从源码运行：

```bash
pnpm install
pnpm dev     # http://localhost:5173
pnpm app     # 桌面应用（需先执行 pnpm build）
pnpm test    # 运行全部检查；没有游戏安装时，依赖数据的测试会跳过
```

桌面应用开箱即支持局域网与在线对战 —— 见 [docs/multiplayer.md](docs/multiplayer.md)。

想参与贡献？先读 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 法律声明

原创代码，不含任何受版权保护的素材。游戏文件仅本地读取，绝不上传。
采用 [MIT 许可证](LICENSE)。
