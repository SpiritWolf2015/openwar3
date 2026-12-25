# Android 应用

[English](../android.md) | 简体中文

Android 上的 OpenWar3 是桌面应用所服务的
同一份 `dist/`，
在 Android 自己的 WebView 里，
由 [Capacitor](https://capacitorjs.com) 包住。
它是一个侧载 APK —— 不是商店应用
—— 一次性找到玩家的 Warcraft III 文件夹、
把我们的文件放在应用私有存储里，
并像桌面应用一样从 GitHub release 自更新。

动 [`android/`](../../android/)、
[`src/platform/android.ts`](../../src/platform/android.ts)、
[`src/ui/touchControls.ts`](../../src/ui/touchControls.ts)、
`src/ui/hud.ts` 里的触摸按钮
（`buildTouchButtons`）
或 [`tools/release-android.mjs`](../../tools/release-android.mjs)
之前，先读本文。

## 形状：同一座桥背后的第二个外壳

Electron 不在 Android 上跑，
`electron/*.mjs`（Node）一个都不跟着来。
让这次移植很小的原因是：
页面从不直接与桌面外壳对话：
它要的一切都经**一个**对象
`window.ow3native`
（`electron/preload.cjs`），
而页面在浏览器里本就无需它即可启动。
Android 应用是那个对象的第二份实现：

| 桌面（Electron） | Android |
|---|---|
| `ow3-install://` scheme，从磁盘读（`electron/install.mjs`） | 玩家所选的 Storage Access Framework 树，由请求钩子在 `https://localhost/_ow3install/…` 提供（`InstallStore.java`、`OW3WebViewClient.java`）—— 同样两条路由、同样的 ranged 读，range 写在 QUERY 里（见"读取安装"） |
| 数据文件夹（`electron/dataDir.mjs`）：`replays/`、`saves/`、`CustomMapData/`、`.logs/` | 应用私有存储（`Context.getFilesDir()`，Capacitor 的 `Directory.Data`），同样的文件夹名，各 store 移植到 TS、基于 `@capacitor/filesystem`（`src/platform/android.ts`） |
| `electron-updater`（`electron/updates.mjs`） | `Updater.java`：最新 GitHub release 的 `OpenWar3-<version>-android.apk`，交给系统安装器 |
| Exit Program → `window.close()` | `ow3native.exit` → `App.exitApp()` |
| Escape 键 | BACK 按钮（作为 Escape 派发） |

一个没有 Android 含义的成员被**留在外面**，
而页面本就把它读作"一个更老的外壳"：
`vsync`、`renderer` 和 `gpu`
（Chromium 启动开关 —— WebView 没有）、
LAN beacon（`servers` 答 nobody）、
`mapSites`（无嵌入式 web view）、
`replays.watchVersion`。
`isDesktopApp()` 在 Android 上也为 true：
它意为"一个记得安装并保存我们文件的外壳"，
正是门禁和各 store 所问的。

## 东西放在哪

- **我们的文件**
  —— `/data/data/dev.elevchyt.openwar3/files/{replays,saves,CustomMapData,.logs}`。
  应用私有：无权限、别的应用读不到，
  且 Android 在卸载应用时移除它们。
  WebView 自己的 localStorage/IndexedDB
  （选项、档案、战役进度）
  住在同一个应用文件夹下。
- **Warcraft III 文件夹**
  —— 玩家放哪儿都行（经 USB 从 PC 拷来）。
  应用经 `ACTION_OPEN_DOCUMENT_TREE` 拿到它，
  并对那一棵树保留一个 PERSISTABLE grant，
  于是只问一次，与桌面一样。
  不请求任何存储权限。
  对那里仅有的写入是桌面的两处：
  `CustomKeys.txt`（热键编辑器）
  和 `Maps\Download\`（一张 LAN 地图）。
- 选择处的版本检查仍是 `looksLikeInstall`
  （`InstallStore.PLAYABLE_STORES` 必须与
  `electron/install.mjs` 的
  `REQUIRED_VERSION`/`NORMALIZED_STORES` 一致）。

## 触摸控制

WC3 没有触摸输入，
于是手势是开发者的，
且每一个都是经手柄的画出来的光标
（`virtualMouse`，ui/gamepad.ts）
重放的**鼠标**手势
—— 游戏里每个处理器看到的是普通鼠标：

| 手势 | 鼠标 |
|---|---|
| 单指轻点 | 左键 —— 在**金矿**上它只把光标移过去（见下） |
| 双指轻点 | 右键（在第一指处；同时落下时在两者之间） |
| 轻点，然后轻点并按住（并拖） | 左键按住 —— 选中框 |
| 轻点、轻点 | 双击左键 —— 屏上该类型每个单位；在金矿上，是选中它的那一次点击 |
| 单指拖 | 中键按住 —— 拖拽平移（菜单上：滚动手指下的列表） |
| 双指移动 | 同时拖动并缩放地图，每指各自按住地面一点（菜单上：滚轮） |
| 在小地图上单指拖 | 视角跟着手指走 —— 只有视角，没有任何按键落下（那里的一次 TAP 是上面的左键：它移动视角，或把已待发的命令瞄准那里） |

**双指地图手势**
（render/mapViewer.ts 的
`touchGrab`/`touchDrag`，
算术在 render/touchCamera.ts）
是唯一**不**说成鼠标的手势：
滚轮按档缩放、中键平移按速率，
两者都不让手指按住地图上的一点。
每指下方的地面在 grab 时取
（在过焦点的平面上，
手指按下期间它不再跟随地形），
而每次移动解出让那两个点回到手指下的镜头：
先给出 spread 与中点的地面答案，
再在**屏幕**上拟合
（对 focus 和 distance 的 Gauss-Newton）。
一次扭转无法跟随
—— WC3 的镜头不转
—— 拟合随后折中。
边界是鼠标的：
地图的 camera bounds
（脚本可能把它设成一间房），
以及 "Maximum Zoom"
（近端是 700 而非滚轮的 1250）。
到边界时手指打滑，
回到界内后重新贴回各自的点。
任一指抬起结束手势，
过场、脚本镜头或暂停也结束。

时序取自各 touch 自己的 `timeStamp`、
绝不用 `performance.now()` 或计时器：
一场画得慢的对局会晚交付事件，
而一个与抬手竞速的计时器
把双击变成了按住。
浏览器自己对一次触摸的读法
（可信的 `pointerType: "touch"` 事件、
兼容性鼠标事件）
在任何东西看到之前被 window 处拦住
—— `touchControls` 在 `main.ts` 里
紧接 `ui/fullscreen` 之后 import，
好让它的捕获监听器跑在手柄的之前，
后者会把一次可信 pointerdown
读成真实鼠标把指针拿回去。
触摸模式下边缘滚动关闭
（光标停在最后一根手指所在处）。

**光标始终被画出来**（开发者的规定：下面的点击按钮和金矿轻点都靠它瞄准）。
在第一次触摸之前它立在屏幕正中，`keepCursor`
在两次触摸之间每秒重读五次，
所以加载屏或过场之后它会自己回来，
并在某个按钮待发一条命令的那一刻变成准星。
过场仍会隐藏它，与原版一致。

触摸模式在以下情况开启：
Android 应用在有触摸屏的设备上
（`maxTouchPoints`）、
唯一指针是 coarse 的浏览器，
以及带 `?touch`
（在桌面用 Chrome 的触摸模拟测，
或经 CDP `Input.dispatchTouchEvent`
—— 给双击显式 `timestamp`，
无头 SwiftShader 页面远比一只手慢）。

**那些按钮**（仅触摸模式、仅玩家）。
它们的面是**我们**画的
（`ui/touchIcons.ts`，
命令按钮风格的 SVG，
由开发者从画出的选项里挑）
—— 绝不是游戏的美术：

- **Town**（一座城堡），最左边：
  选中并居中玩家的下一栋建筑
  —— 主大厅、祭坛、单位生产建筑、
  升级建筑、塔、商店、
  然后农场及其余
  —— 手柄的 L2 轮切
  （`rts.ts` 的 `buildingRank`）。
  中间任何别的按下或按键
  让它从大厅重新开始
  （`cycleBuilding(restart)`）。
- **Army**（三顶头盔），在它下面、
  与闲置工人按钮齐平：
  "-" 键 —— 选中每个军队单位；
  双击还跳镜头。
- **Left Click** 与 **Right Click**
  （一只点亮该键的鼠标），
  并排在最右边同一高度、
  比其他大一半：
  在手指落到按钮上**之前**
  光标所站处的一次点击
  （`clickBeforeTouch`
  —— 点按钮把光标移到了它上面）。
  光标坐在玩家最后触摸之处。

**金矿要双击**
（开发者的规则、唯一的例外）：
一个矿的 pick 触及石头周围 300 单位
（`rts.ts` 的 `minePickAt`），
于是本意点它旁边地面的单击
老是选中了它。
一次本会选中矿的单击
—— 裸矿、或建在一个上的
Haunted / Entangled Gold Mine
（其建筑、或同样 300 单位内的石头）；
它下面没别的东西、无 armed 指令、
点在世界上而非 HUD 上
（`tapSelectsMine`、`selectsMineAt`）
—— 只把光标放到它上；
双击（或 Left Click 按钮）才选中它。
- **Chat**（一卷话轴），
  在控制台右下角、盖在它的 frame 上：
  打开或收起聊天行
  （手柄的 L3+R3 路径）。
  聚焦该行会唤起手机键盘，
  而触摸模式下该行骑在 frame **顶部**、避开它
  （见"键盘"）。

## 小屏幕

一部手机的舞台约 426 CSS 像素高。
每个 HUD 长度都是 `--stage-h` 的一个分数，
但少数控制台尺寸是固定像素、
其 `clamp()` 的下限也是
—— 1080p 上看不出来
（那里按比例算出的尺寸更大），
在手机上却决定一切：
一格的 `min-height: 34px`
让每行命令卡比它的格高 6px
（第三行跑出屏幕），
而属性图标的 34px、
12–17px 的名字、"Training" 标签和队列数字
在一个只有 40% 高的面板里
仍以 1080p 的尺寸立着。
它们被写成 `--hud-px`
（style.css 的 `:root`），
一个在 1080 行及以上等于 1px、
并随其下舞台缩小的像素，
于是桌面不变、
而手机保持桌面的比例。
地图列表的工作环用同一个单位。

## 手柄

一台像 Super Console X 的电视盒
没有触摸屏、用手柄玩，
于是 Android 应用**自己配对一个手柄**
（ui/gamepad.ts 的 `autoPair`）：
页面能看见的任何手柄
都无需 START 按下、
无需 Detect Gamepad 窗口即被配对，
除非玩家把那一个解配了（Options）。
WebView 只在一个手柄的某个按钮被按下后
才把页面显示给它；
除 `gamepadconnected` 外，
应用在没有手柄配对时每秒看一次
（`AUTO_PAIR_LOOK_MS`）。
没有触摸屏时触摸层保持关闭，
于是这样的盒子没有手指按钮。

## 默认值

`ANDROID_DEFAULTS` 在 data/options.ts：
Android 上与那张表不同的东西
—— 命令按钮上印出的热键
（`showHotkeys`）关闭，
因为没有键盘去按它；
Antialiasing（`antialias`）也关，
一个多重采样世界缓冲在移动 GPU 上是真开销。
一个已存的值仍然胜出
—— 除了一行在该行有 Android 默认值之前
写下的值：OK 写每一行，
于是那样一个值是桌面的，
且被丢掉一次
（`ANDROID_MARKS`，每行一个 store 标记）。
弱 GPU 提示（ui/weakGpu.ts）
在 Android 上从不问：
每部手机都是移动 GPU，
而它的答案（720p、每行最低）
是笔记本的。

## 更新

`Updater.java` 在启动几秒后
问 `api.github.com/repos/elevchyt/openwar3/releases/latest`，
并在 release 的 tag 比应用的
`versionName` 新**且** release 带
`OpenWar3-<tag>-android.apk` 时提供更新。
流程是桌面的
（玩家说要之前什么都不取）：
下载到 `cache/updates/`、
检查它**是** OpenWar3、
然后经 FileProvider 交给系统安装器。
Android 总会对侧载应用要求玩家确认安装，
且第一次还要求他们允许
OpenWar3 安装应用
（`REQUEST_INSTALL_PACKAGES`）
—— 那个界面为他们打开，
他们回来时安装继续。

`versionName` 是 `package.json` 的 version，
而 `versionCode` 把它打包
（0.4.30 → 4030；
`android/app/build.gradle`），
于是改 `package.json` 仍是版本升级的全部。

## 签名密钥 —— 唯一不可重做的一件事

Android 只在更新与已装应用由**同一把**密钥
签名时才安装。
丢钥匙意味着每个玩家都必须卸载
（丢掉存在应用存储里的存档）
并重装。

**那把**密钥造于 2026-12-09
（RSA 4096、alias `openwar3`、
store 与 key 一个密码的 PKCS12 库；
证书 SHA-256
`73:E8:EC:87:0C:CE:24:11:F9:99:13:DB:D8:CB:F3:0E:3D:7F:ED:13:29:B9:C3:AF:6F:A0:F9:E7:C1:90:E0:8C`
—— 对任何 release APK 跑
`apksigner verify --print-certs` 必须显示它）。
它住在仓库的 Actions secrets 里，
而 release 在 **GITHUB** 上构建：

| Secret | |
|---|---|
| `OW3_KEYSTORE_BASE64` | `.jks`，base64 |
| `OW3_KEYSTORE_PASSWORD` | 其密码 |
| `OW3_KEY_ALIAS` | `openwar3` |
| `OW3_KEY_PASSWORD` | 同一个密码 |

一个 secret 无法从 GitHub 读回来，
所以 secrets 是密钥被**使用**之处、
不是它的备份：
把 `.jks` 及其密码也妥善留在 GitHub 之外。

### 从 GitHub 发布

`.github/workflows/android-release.yml`
用从那些 secrets 解出的密钥跑
`tools/release-android.mjs --publish`。
它在一个 release 被 **PUBLISHED** 时自行触发，
也可从 Actions 标签手动触发
（`gh workflow run android-release.yml -f tag=v0.4.31`；
无 tag = 最新 release）
—— 无论哪种都构建该 **TAG**
并把 `OpenWar3-<version>-android.apk`
上传到它上面、替换已有的一个。
GitHub 从被打 tag 的 commit 跑
`release` 事件的 workflow、
从默认分支跑手动的那次，
于是 workflow 文件必须在 `main` 上
（且在 tag 里）才能跑。

### 从一台机器发布

`tools/release-android.mjs` 拒绝在没有密钥时
构建 release，
它以 `android/keystore.properties`
（gitignored）的形式被交给密钥：

```
storeFile=/path/to/openwar3-release.jks
storePassword=…
keyAlias=openwar3
keyPassword=…
```

或以 `OW3_KEYSTORE_FILE`/
`OW3_KEYSTORE_PASSWORD`/`OW3_KEY_ALIAS`/
`OW3_KEY_PASSWORD`。
一个 **DEBUG** 构建
（`--debug`，或 `gradlew assembleDebug`）
用 SDK 自己的 debug key 签名，
于是一部带着它的手机
必须先卸载它才能装 release APK
（反之亦然）。

## 构建

需要 JDK 21（`JAVA_HOME`）
和 Android SDK
（`ANDROID_HOME`，默认 `~/Android/Sdk`）。

- `pnpm android:sync` —— 构建 `dist/` 并拷进 `android/`。
- `pnpm dist:android:debug` —— 一个 debug APK
  （SDK debug key）在 `release/`，供设备上测试。
- `pnpm dist:android` —— 签名的 release APK，
  `release/OpenWar3-<version>-android.apk`。
- `pnpm release:android` —— 那个，
  上传到 `v<version>` release（`gh release upload`）。
  这是 workflow 所跑的；
  在机器上它需要密钥（见"从一台机器发布"）。

**每个 release 都附带一个 APK，且由 workflow 构建**
（"从 GitHub 发布"）：
照常切桌面 release
（`release`、`release:win`、
`release:linux32`、发布草稿），
而发布动作触发 `Android release`，
它把 `OpenWar3-<version>-android.apk` 传上去。
随后**检查**它：
`gh run list --workflow android-release.yml`
显示该 tag 的一次绿色运行，
且 release 列出那个 APK。
若没有运行启动
（由 workflow token 发布的 release，
或在 workflow 上 `main` 之前切的 tag），
手动启动它：
`gh workflow run android-release.yml -f tag=vX.Y.Z`。
应用的更新器只读 **PUBLISHED** 的最新 release，
于是 workflow 所花的那几分钟里
Android 玩家只是看到上一个版本
—— 什么都不会坏。

`android/app/src/main/assets/public`
是被拷来的 `dist/`、且 gitignored；
`cap sync` 重新填满它。

## 读取安装

两个坑，都在第一台手机上发现。
`data.NNN` 的一片按
`/file?path=…&range=start-end` 请求，
绝不用 `Range` 头：
WebView 会把一次请求的 `Range`
对被拦截的响应**再**应用一次
（它在交给它的流里跳过 `start` 字节），
于是一切不从字节 0 开始的片
都以 `net::ERR_FAILED` 失败、
加载门禁说 "Failed to fetch"。
HEAD 应答里的 `X-OW3-Ranges: query`
正是告诉 `rangedReader`
（assets/remoteInstall.ts）用那种方式问；
桌面外壳和开发服务器仍读那个头。
且一片是**流式**的
（`InstallStore.RangeStream`），
绝不读进一个数组：
挂载最大的一片是 117 MB，
配上 FileChannel 的临时拷贝
就超过了应用 256 MB 堆、
以 OutOfMemoryError 杀掉整个应用。

一个 1.2x 安装的 MPQ 按需读取
（assets/syncRange.ts，
MPQ 解析器的 `ow3LoadLazy`）：
读取器是同步的，
于是它经 JavaScript 接口
（`ow3InstallSync.read64`，
InstallSyncReader.java）
一次向应用要 256 KB
—— 经请求钩子，
一次同步片在 Snapdragon 835 上
约 60 ms 一兆字节，
WebView 把 body 以小块拖过它的网络流水线；
接口以一份（base64）交出
（超过 127 的 char 串过得慢得多）。
页面继续解码时，
接下来八个块用普通请求提前要好：
一次加载几乎按顺序读一个归档。

加载还把两项开销挪离页面线程：
一张 BLP 贴图的 JPEG 链
在两三个 worker 里解码
（render/blpDecode.ts；
贴图立刻由它最小的 mipmap 造出、
稍后拿到整条链；
一个加载失败或崩掉的 worker
把它的贴图交回页面解码），
且 viewer 从内存拿到每项资产的字节
（一个 `ow3mem:` url，
render/assetSolver.ts），
而非每文件一个 Blob 和一个 object url。
Mini RPG 在那台手机上的加载界面：
约 40 s → 约 25 s。

## 地图的右键菜单

双指在地图上轻点弹出它
（[`context-menu.md`](../context-menu.md)）。
"Open file location"
在系统 Files 应用里打开地图的**文件夹**
（`revealMap`：文件夹自身 document 的一次 VIEW
—— Android 没有"显示这一个文件"），
并在设备没有 Files 应用时说明。
Delete 经读取安装所用的同一个 SAF grant
（`InstallStore.deleteMap`），
且是永久的：
被选中的文件夹背后没有回收站。
一次回放只有 Delete，
因为应用私有存储不在任何 Files 应用里。
已编译、尚未在设备上试过。

## 键盘

activity 是
`windowSoftInputMode="adjustNothing"`：
键盘**盖在**游戏上、页面保持尺寸
（触摸模式把聊天行移到 frame 顶部、避开它）。
改成 resize 时，
游戏被压进键盘上方那条带里，
而菜单界面在每次 `resize` 上重建布局
（`ui/fdf/render.ts`），
那会替换掉正在被输入的那个 input，
于是键盘刚打开就关上。

## 图形：扮成 WebGL 1 的 WebGL 2

应用跑的第一台手机
（motorola edge 50 neo、
Mali-G615 MC2、System WebView 158）
有一个**没有 float 贴图**的 WebGL 1
—— 它列出 `OES_texture_float_linear`
却不列 `OES_texture_float`
—— 以及一个完整的 WebGL 2。
渲染器全程是 WebGL 1、
且没有 float 贴图就抛，
于是启动探测（`render/webglSupport.ts`）
现在改交给它 WebGL 2、并适配
（`render/webgl2Compat.ts`）：
那些特性在 WebGL 2 里成为 core 的
WebGL 1 扩展以 core 调用作答，
而一张 FLOAT 贴图拿到
WebGL 2 要求的 sized format
—— 地形的 ALPHA / LUMINANCE_ALPHA
高度图按 WebGL 1 采样它们的方式
加宽到 RGBA。
一台 WebGL 1 正常的机器从不被适配。
`?dev&webgl2` 在桌面强制适配器
以便与那里真正的 WebGL 1 对照。
无 WebGL 界面在 Android 上
从不提供 Software rendering：
WebView 的 GPU 是系统的、没有开关。

页面在摄像头挖孔下排版
（`index.html` 里的 `viewport-fit=cover`，
由 Chromium 140 起的 WebView 遵守），
系统栏被隐藏
（`capacitor.config.ts` 的 SystemBars、
`MainActivity`）
—— 没有它 WebView 会在挖孔前停下、
留一条灰带。

在手机上调试：
debug 构建的 WebView 可经 USB 检查
—— `adb forward tcp:9444 localabstract:webview_devtools_remote_$(adb shell pidof dev.elevchyt.openwar3)`，
随后 CDP 在 `http://127.0.0.1:9444/json`
（或 `chrome://inspect`）。

## Android 上（还）没有的

- **托管一局 LAN 游戏**
  —— 中继是 Node（`electron/server.mjs`），
  UDP beacon 也是。
  一部手机可以按地址加入一个在线房间
  或一台桌面的 LAN 房间。
- **地图站点的 web view**
  —— EpicWar 搜索经桌面外壳或开发服务器；
  Android 上那个对话框两者都没有。
- **语音控制**
  —— 没有 "." 键可按住，
  且 Whisper 的线程需要跨源隔离的页面。
- **性能**是手机的：
  Video 选项里最低预设和 Resolution 档是杠杆。

## 手机上的性能

`render/mobilePerf.ts` 装着 Android 应用的杠杆，
每个关掉时都是桌面的行为
（`mobilePerf()` 是 Android bridge，
或 `?mobileperf` 在桌面测它们）。
在 Snapdragon 835 上、
一个 4 人对战开局（约 160 单位）实测：
之前约 30 fps、之后 55–59。

- **sim 以 20 Hz 步进**
  （`SIM_HZ_MOBILE`），
  仅单人自己的游戏
  （联网对局和回放保留各自速率；
  一次回放记录 `simHz`），
  其每步预算按 `SimWorld.stepMul` 缩放；
  每步在下一步到期之前的各帧上**切片**
  （`advanceSliced`），
  而身体与导弹在一个渲染时钟上
  于最后三个已完成步之间绘制
  （`RtsController.interpolate`）。
  **真实时间优先**：
  一帧取该步工作的一份
  （`sliceStepMs`，实测），
  让它在下一步到期时完成，
  而一旦那一步**到期**，
  进行中的步立刻完成、
  其后欠的也完成
  （每帧三个、最多欠四个）
  —— 让路的是帧率、绝不是游戏的时钟。
  （固定每帧 3 ms 曾让 Mini RPG 在
  Exynos 9611 上以真实时间三分之一跑。）
  一个切片的游戏不记录回放：
  两次切片之间的一个输入
  在一个步里没有位置。
  一次 **SAVE** 先把进行中的步跑到尾
  （`finishSlicedStep`），
  于是文件总是两步之间的世界。
- **休眠单位**（`DORMANT_STRIDE`，
  `SimWorld.dormantStride`）：
  一个闲置、身上没什么、
  1536 单位内无敌人的单位
  每第 4 个切片步才轮到它一次、
  带着它被欠的时间
  —— Mini RPG 约 440 只森林怪里约 400 只。
  **自动施法搜索**走每步一张
  512 单位格的网格、而非世界
  （一个步中途闪现的单位在下一步被找到）。
- **viewer**：屏幕外的格轮流 tick
  （`ow3HiddenStride`）、
  地图摆设在屏幕外不留时钟
  （`ow3Static`）
  且在视野内以 15 Hz 重新摆姿
  （`ow3StaticStride`）、
  更细的裁剪网格
  （`ow3GridCell` 1024）、
  穿同一副共享骨架的摆设被**实例化**绘制
  （`ow3Instancing`，
  `ModelInstance.ow3BatchKey`）、
  地形可见行每次 pass 一次绘制
  （TerrainCull）、
  没有一块在视野内的悬崖模型被跳过。
- **GL 状态缓存**
  （render/glStateCache.ts）
  丢掉那些设置已设置之物的调用
  —— 占全部调用一半以上；
  GPU 命令线程减半。
  现在它在**每个**构建里都开着，
  不只这里。
  属性数组与指针按 vertex array object 保存
  （viewer 过去在每次换 program 时
  把每个数组关了又开）。
- **半速工作**：
  HUD 的卡 / 包+英雄在交替帧、
  小地图的迷雾读每第三次重绘、
  战争迷雾以 5 Hz 重读且其 pass 摊到各帧、
  勋章 15 Hz、
  镜头外单位每隔一帧同步、
  按钮的闪光 30 Hz、
  在步落地的帧上重读穿戴哪些 buff 和光环、
  **什么都没改的 DOM 写入**被跳过
  （`installDomWriteGuards`）。

一个 **profiling 构建**
（`OW3_PERF_CONSOLE=1`）：
页面每秒的相位耗时进 logcat
（`[perf]`，src/dev/perfLog.ts）、不压缩，
而 `am broadcast -a <package>.PROFILE --ei secs N [--es mode trace]`
把一份 V8 CPU profile 或 Chrome trace
写到 `Android/data/<package>/files`
（PerfProfiler.java
—— 应用连到自己的 DevTools socket）。
`--es mode set --es key <name> --ez on <bool>`
翻转一个具名实验标志（`perfFlag`）供 A/B 跑。
