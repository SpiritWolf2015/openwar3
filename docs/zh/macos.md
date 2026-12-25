# macOS 上的 OpenWar3

[English](../macos.md) | 简体中文

## 安装与更新

从 [Releases](https://github.com/elevchyt/openwar3/releases) 下载
`OpenWar3-<version>-universal.dmg`。
一个镜像同时覆盖 Apple Silicon 和 Intel。
打开镜像、把 OpenWar3 拖进 Applications、退出镜像再启动应用。
如果游戏在 `/Applications/Warcraft III` 或
`~/Applications/Warcraft III`（暴雪安装器放它的地方），
或在你把 OpenWar3 拖进去的那个文件夹里，应用会自己找到它
（`electron/locate.mjs`）；否则在提示时选择你的 Warcraft III 文件夹。

### 首次启动："Apple could not verify…"

应用带的是一份 **ad hoc 签名**。Apple 没有验证开发者、也没有公证过该应用，
于是 macOS 拒绝启动下载来的头一次。先读
[Apple 关于安全打开应用的指南](https://support.apple.com/en-us/102445)，
再决定是否打开它。要一次、永久地打开它：

1. 在 Applications 里双击 OpenWar3。macOS 说无法验证它；点 **Done**。
2. 打开 **System Settings → Privacy & Security**，滚到 *Security*，
   在关于 OpenWar3 那行旁边点 **Open Anyway**，用密码确认。

或者，在终端里把下载来的隔离标志从应用上去掉：

```sh
xattr -dr com.apple.quarantine /Applications/OpenWar3.app
```

你自己构建的那份永不被隔离。
第一次用 Voice Control 或语音聊天时 macOS 要麦克风，
第一次打开 LAN 界面时要本地网络；
两者日后都能在 Privacy & Security 下改。

### 更新

启动时应用向 GitHub 问最新 release（`electron/macUpdates.mjs`）。
当它带一个更新的 DMG 时，
游戏问出与别的平台相同的 "A new version of OpenWar3 is available"，
而 **Yes** 在浏览器里打开那个 DMG。
退出 OpenWar3、用新镜像里的那份替换应用；
新那份你得再走一遍 *Open Anyway*。
它不像 Windows 与 Linux 构建那样能替换自己：见 [签名](#签名)。

## 在 Mac 上构建

装好 Xcode Command Line Tools、Node 24 和
[钉住的 pnpm 版本](../../CONTRIBUTING.md#setup)。
在仓库根目录运行

```sh
pnpm install --frozen-lockfile
pnpm dist:mac
pnpm app:test
```

应用和磁盘镜像落在 `release/`。
不需要游戏数据、Apple 凭据或 GitHub token。
要冒烟测这个包，把应用从镜像里拷出来、启动它，
并确认在一个全新 profile 上它走到了文件夹选择器。
带本地安装时，检查退出再打开应用后那个文件夹被记住。

## 从 GitHub 发布

[macOS release](../../.github/workflows/macos-release.yml)
在一个 release 发布时运行。
Mac runner 检出 tag、拿它的版本对 `package.json` 核对、
构建 DMG、跑桌面测试、以只读方式挂载镜像。
它在启动器和 Electron framework 里核对两种架构，
并验证应用签名。
另一个有写权限的 job 只把 DMG 挂到已有的 release 上。
网站的 [`/download/macos` 路由](../../web/lib/github.ts)
已经在最新 release 上找那个文件。

Actions 页或 GitHub CLI 上有两种手动运行。

```sh
# 构建所选 ref，把 DMG 作为 workflow artifact 留七天。
gh workflow run macos-release.yml --ref main

# 构建一个已有的 release tag 并上传它的 DMG，替换同名文件。
gh workflow run macos-release.yml --ref main -f tag=v0.4.52
```

带 tag 的那次用该 tag 上的代码，
包括那个版本的桌面外壳。
核对 workflow 成功、且 DMG 出现在 `gh release view <tag>` 里。

## 签名

DMG 是 ad hoc 签名的（package.json 里 `mac.identity` = `-`）、
没有公证，于是不涉及 Apple Developer 账号或 secret。
两个后果被专门绕开：

- **Entitlements。** 即便在 ad hoc identity 下，
  electron-builder 也用 hardened runtime 签名，
  而 hardened runtime 会把麦克风拒给一个没有
  `com.apple.security.device.audio-input` 的应用：
  `getUserMedia` 失败、macOS 连问都不问。
  我们自己的 [`packaging/entitlements.mac.plist`](../../packaging/entitlements.mac.plist)
  是 electron-builder 默认那三个加上这一个，
  而 release workflow 会让缺了它的构建失败。
- **不能自更新。** Squirrel.Mac（electron-updater 在 Mac 上用的）
  只在一份新构建满足运行中那份的 designated requirement 时才接受它，
  而 ad hoc 签名的 requirement 就是它自己的哈希，
  别的构建满足不了。它还需要 DMG 旁有一个 ZIP 和 `latest-mac.yml`。
  所以 Mac 上只告知 release、由玩家自己去取（[更新](#更新)）。
  有了 Developer ID 和公证，electron-builder 的
  [auto-update](https://www.electron.build/docs/features/auto-update/)
  就能接手。

## Mac 自己独有的外壳行为

- **菜单栏。** Windows 和 Linux 完全没有应用菜单
  （单独一个 Alt 把它抬到游戏上方）。
  Mac 有 app 菜单、Edit 菜单和 Minimize，
  因为 Cmd+Q、Cmd+H 和文本框里的复制粘贴都住在那儿；
  仍没有 reload、Cmd+W 或 zoom（`electron/main.mjs` 里的 `macMenu`）。
- **关窗口就退出。** 不是 Mac 文档类应用的惯例：
  一个没窗口却还在跑的进程，会让主机的 relay 和 LAN beacon 一直开着、
  房间也一直开着。
