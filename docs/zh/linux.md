# Linux：AppImages，以及那个 32 位的

[English](../linux.md) | 简体中文

动 `electron/legacy/`、`tools/build-legacy-main.mjs`、根 `package.json` 里的
`linux32` 脚本，或 32 位 Linux 构建所钉住的 Electron 版本之前，先读本文。

## 两个 AppImage

| 文件 | 架构 | Electron | 更新器读取 |
|---|---|---|---|
| `OpenWar3-<version>.AppImage` | x86-64 | 项目自己的（44） | `latest-linux.yml` |
| `OpenWar3-<version>-i386.AppImage` | x86（32 位） | **18.3.15** | `latest-linux-ia32.yml` |

`pnpm release` 构建前者，`pnpm release:linux32` 构建后者
（不上传则是 `dist:linux32`）。它们是两次 electron-builder 运行，
因为 electron-builder 没有按架构区分的 `electronVersion`，
与 Windows 构建自带 `-c.electronVersion` 标志是同一个理由
（docs/windows.md）。

更新器自己什么都不需要。electron-builder 会按架构给非 x64 的
Linux 更新文件命名（`app-builder-lib` 的 `getArchPrefixForUpdateFile`），
而 electron-updater 请求以**运行中**进程的架构命名的文件
（`Provider.getChannelFilePrefix`：除非 `x64`，否则 `-linux` + `-ia32`）。
所以 32 位安装读 `latest-linux-ia32.yml` 并被提供 i386 AppImage，
而 64 位安装永远看不到它。唯一能弄坏这件事的方式，
是发布了 i386 AppImage 却没发布它的 yml：
那样 32 位玩家就永远听不到更新。

## 为什么是 Electron 18

Electron 在 **18.3.15** 之后停止发布 `linux-ia32`：
它的 19.0.0 发行版有 `linux-x64`、`linux-arm64` 和
`linux-armv7l` 资源、没有 `linux-ia32`，此后也再没有过。
所以一个 32 位 AppImage 要么是 Electron 18
（Chromium 100、Node 16.13，自 2022 年起停止支持），要么没有。
无论哪种页面都是同一个 bundle：渲染器原样跑在 Chromium 100 上
（es2022 目标，它用到的东西没有更晚的 —— 加入时核对过；
一个 `:has()`、一个 `structuredClone`、一个 `AbortSignal.timeout`
就会改变这点）。

缺口在**主**进程，而且被填在**一处**、位于外壳之前而非其内部：
`electron/legacy/compat.mjs`，由 `tools/build-legacy-main.mjs`
与 `electron/main.mjs`（在其后）一起打包成
`electron/main-legacy.cjs`（gitignored，由脚本重建）。
i386 构建用 `-c.extraMetadata.main` 把 `main` 指向该文件。

- **ES 模块主脚本**到 Electron 28 才出现 —— 所以 bundle 是 CommonJS。
- **`protocol.handle`**（Electron 25），`ow3-install://` 经它提供
  —— 适配到 `registerStreamProtocol` 上。
- **`Response`、`Readable.toWeb`、`globalThis.crypto`**（Node 17–19）
  —— `install.mjs` 和中继要够到的三个类 web 全局。
- **Chromium 100 回收自己的垃圾太晚。** 菜单加载会在渲染器的
  Oilpan 堆里留下 1–1.6 GB 垃圾，而 Chromium 约 15 s 后才回收；
  64 位进程扛得过去，32 位进程会耗尽地址空间
  （菜单画出来之前三次崩溃三次）。
  外壳在渲染器距上次低点增长 400 MB 时请求一次回收。
  实测过，allocator 没找到，数字写在该文件自己的注释里。

`pnpm dist:linux32` 之后的 `release/linux-ia32-unpacked/openwar3`
就是交付形态的构建。在 64 位机器上跑它需要 i386 的
NSS/NSPR/sqlite 库，apt 无需 root 就能下载
（`apt-get download libnss3:i386 libnspr4:i386 libsqlite3-0:i386`，
逐个 `dpkg -x`，把 `LD_LIBRARY_PATH` 指向结果）。
其 GitHub 发行版里的 64 位 Electron 18 能直接跑
`electron/main-legacy.cjs`，是测试外壳本身更快的办法
—— 同一个 Chromium，只是地址空间更大，
所以它能展示那堆垃圾而不死于它。

## 尚未解决的

峰值是被压低了、不是被消除：32 位构建在菜单加载期间
约 2.0 GB 常驻、约 2.7 GB 映射。
64 位内核上 32 位进程有 4 GB 地址空间；
32 位**内核**上只有 3 GB，余量比我们实测时更小。
真 32 位机器上的崩溃多半是这个，
而下一根杠杆是找出垃圾背后的那个 Blink 对象
（迄今的排除过程在 `compat.mjs` 里），而不是把阈值调得更低。
