# Windows：安装器，以及应用在哪儿找到游戏

[English](../windows.md) | 简体中文

动 `packaging/windows-installer.nsh`、根 `package.json` 的
`win`/`nsis` 块、`electron/locate.mjs`，
或 Windows 构建所钉住的 Electron 版本之前，先读本文。

## 一个安装器，两种架构

`pnpm dist:win`（以及同样会上传的 `pnpm release:win`）
构建**一个** `OpenWar3-Setup-<version>.exe`，
里面装着一个 64 位和一个 32 位应用。
electron-builder 把两份归档都打进安装器，
并解出运行中的 Windows 能执行的那份，
于是落地页上没有"我该下哪个"的问题。
它在 Linux 上构建，只有一个 Windows 程序必须跑：
`makensis` 随 electron-builder 附带，
可执行文件的图标/版本资源在 JavaScript 里编辑（`resedit`），
但卸载器是**编译一个桩安装器并运行它**造出来的，
在 Linux 上即 `spawn wine` —— `PATH` 上没有 `wine`
时构建会在最后一步以 `wine process failed ENOENT` 失败。
任何 Wine 都行；没有 root 时 Flathub 的可以当 shim：

```sh
flatpak install --user flathub org.winehq.Wine/x86_64/stable-25.08
printf '#!/bin/sh\nexec flatpak run --user --filesystem=home org.winehq.Wine "$@"\n' > ~/bin/wine && chmod +x ~/bin/wine
```

在 Wine 下安装器只适合检查**页面**和**文件**，
不适合相信它的"OpenWar3 是否在运行？"检查：
Wine 的 `powershell.exe` 和 `findstr.exe` 桩都答 "yes"，
于是每次安装都停在 "OpenWar3 is running"。
用 `WINEDLLOVERRIDES="findstr.exe,powershell.exe=d"` 跑它可绕过。
那是 Wine 的产物，不是安装器的 bug。

**Windows 构建跑在 Electron 43 上，而非项目其余部分用的 44。**
Electron 44 停止发布 `win32-ia32` 二进制
（electron/docs/breaking-changes.md，
"Removed: Windows 32-bit (ia32) and Linux 32-bit ARM (armv7l) support"），
而 43 是最后一条还有它们的线 —— 支持到 2027 年 1 月。
钉住方式是在两个 `win` 脚本里加 `-c.electronVersion=43.7.0`，
因为 electron-builder 没有按平台区分的 `electronVersion`。
等 43 到生命周期终点，选择是丢掉 32 位
（拿掉该标志并一并拿掉 `ia32` 架构）或留在 43；
无论哪种渲染器 bundle 都一样。

32 位渲染器拿不到 64 位所获的 4 GiB V8 堆，
于是 `electron/main.mjs` 为 `ia32` 声明 1536 MiB。

## 安装器要自己的一个文件夹

`packaging/windows-installer.nsh` 是 `include` 进
electron-builder 的 assisted installer 的。
它加了欢迎页、无头测试工具的启动器（下）和一道卸载器守卫，
别无其他：
目录页是 electron-builder 自己的，
预填 `Program Files\OpenWar3`（重装时是上次安装的文件夹），
且安装器从不询问 Warcraft III 是否在那儿。

它过去会。目录页曾被改标签成索要
**Warcraft III 文件夹**、拒绝任何不是 1.30.4 安装的东西，
并把应用放进 `<Warcraft III>\OpenWar3\`。
那把所有副本放在别处或另一个版本的玩家挡在门外，
而换来的东西应用自己本来就会做：
游戏在**首次启动**时被找到或被选中（下一节），
所以安装器没必要知道它在哪。
欢迎页点名推荐安装和受支持的构建
（`OW3_RECOMMENDED_VERSION`、`OW3_SUPPORTED_BUILDS`，
`pnpm app:test` 会拿它们对照 `src/vfs/version.ts` 检查）。

`perMachine` 是开着的：这次改动之前的安装是机器级的，
一次更新得在它所在处找到它
（electron-builder 从 HKLM 读 `InstallLocation`），
这也意味着一个旧的 `<Warcraft III>\OpenWar3\` 安装
会就地继续更新。

### 无头测试工具的启动器

64 位安装还在 `OpenWar3.exe` 旁得到一个
**OpenWar3 Headless Tests.exe**（docs/headless-tests.md）。
它是该工具在 Windows 上唯一的门：
按开发者的选择没有 Start Menu 项、也没有桌面快捷方式。
它是第二个、极小的 NSIS 程序
（`packaging/headless-tests-launcher.nsi`，
一个静默的"安装器"、其唯一 section 是
`Exec '"$EXEDIR\OpenWar3.exe" --test-lab'`），
于是它不需要构建还没有的编译器。
它由构建的 `afterPack` 钩子编译
（`packaging/after-pack.cjs`，
任何脚本下的每个 Windows 构建都用），
用 electron-builder 自己的 makensis，
产出 `build/headless-tests-launcher.exe`
（像 `build/` 其余部分一样被忽略）。
**不是**靠安装器脚本里的 `!makensis`，
那个试过：在 Linux 上该指令从 shell 的 `$_` 变量
—— shell 最后启动的那个程序 ——
挑编译器来跑，于是在一个 wrapper 下跑了 `/usr/bin/timeout`、
而在 `pnpm dist:win` 下什么都没跑。
它的图标是 `build/headless-tests.ico`，
由 `tools/make-icon.mjs` 在每次 `dist:win` 写出。
卸载器的 `RMDir /r` 把它随应用一起移除。
想在没有 Windows 机器时试它，
把它放在任意一个 `OpenWar3.exe` 旁、在 Wine 下运行：
它会用 `--test-lab` 启动那个 exe。

### 那个坑：卸载器整个删掉 `$INSTDIR`

electron-builder 的卸载器是 `RMDir /r $INSTDIR`。
模板只在所选路径不*包含* "OpenWar3" 时才追加 `\OpenWar3`，
于是一个位于 `D:\OpenWar3 stuff\` 下的 Warcraft III 文件夹
可能被直接安装进去，而旧安装按设计就坐在游戏文件夹里。
所以 `customRemoveFiles` 绝不删除持有 `.build.info`
或 `Warcraft III.exe` 的文件夹，
不管是谁把它放进注册表的 —— 留着它。

## 应用在首次启动时找到游戏

只要能找到游戏，应用就从不显示文件夹选择器。
窗口打开之前，只要没有记住任何有效内容，
`electron/main.mjs` 就问 `detectInstall`，
并像记住选中的文件夹那样原样记住找到的东西。
它先找可执行文件自己的祖父目录
（`<Warcraft III>\OpenWar3\OpenWar3.exe`
—— 旧安装器放应用之处，玩家现在仍可能选择那里），
然后经 `reg.exe` 查下面这张注册表清单
（不用原生模块，那得为两种架构各构建一份），
再查启动器的默认文件夹。
同一个"在应用旁边"的查找也适用于丢进游戏文件夹的
AppImage，那里算数的是 AppImage **文件**的文件夹
（`APPIMAGE`）而非它的挂载点。
什么都没找到就意味着加载门禁的文件夹选择器，不变。

| 位置 | 谁写的 |
|---|---|
| `HKCU\Software\Blizzard Entertainment\Warcraft III` → `InstallPath` | 经典安装器；Battle.net 启动器保留了它 |
| `HKLM\SOFTWARE\(WOW6432Node\)Blizzard Entertainment\Warcraft III` → `InstallPath` | 同上，机器级 |
| `HKLM\SOFTWARE\(WOW6432Node\)Microsoft\Windows\CurrentVersion\Uninstall\Warcraft III` → `InstallLocation` | 启动器的卸载条目 |
| `Program Files (x86)\Warcraft III`、`Program Files\Warcraft III` | 启动器的默认 |

这些一个都不被信任：每个候选都过选择器所问的
同一道版本检查（`electron/install.mjs` 的
`looksLikeInstall`），于是陈旧值只是下一行而已。

## 未签名

安装器没有代码签名，所以首次运行时 SmartScreen 会说
"Windows protected your PC"（**More info → Run anyway**）。
签名是买证书、不是改代码：
设 `CSC_LINK`/`CSC_KEY_PASSWORD`（或 `win.azureSignOptions`），
electron-builder 会给应用和安装器都签名。
