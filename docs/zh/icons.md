# OpenWar3 派生的图标，以及最后的兜底

[English](../icons.md) | 简体中文

一个命令按钮图标按此顺序来自四处之一：

1. **安装** —— `ReplaceableTextures\CommandButtons\BTN*.blp`、
   `PassiveButtons\PASBTN*.blp`、
   `CommandButtonsDisabled\DIS(PAS)BTN*.blp`，
   或地图自己导入的文件。
2. **我们自己的美术** —— 为较新补丁加入的对象所画的图标
   （Ritual Dagger、Sundering Blades、Gargoyle Prioritize），
   是 `src/patches/art/` 里的 PNG，
   由 `node tools/patch-art.mjs` 烘成 BLP，
   并在较新游戏所用的路径上提供（docs/patches.md）。
3. **从安装派生** —— `src/vfs/derivedArt.ts`，挂载后计算一次。
4. **占位符** —— 一块平涂的品红方块 (255, 0, 255)，
   给上面谁都供不出的图标。

动 `src/vfs/derivedArt.ts`、`src/assets/blpEncode.ts`、
`isButtonIcon`（src/data/commandStrings.ts）
或 `iconAt`（src/data/abilities.ts）之前先读本文。

在每一步，一个 `Art` 所点名的**路径**都是纹理、不是文件
（`iconFileCandidates`）：游戏会为写成 `.tga` 的路径画 `.blp`
—— 编辑器输出作者输入的那个扩展名 ——
也会为根本没写扩展名的路径画。
DotA v6.77b AI 把 20 个图标命名成 `.tga`
（其中有 Drow Ranger 的 `BTNBansheeRanger.tga`）、
32 个不带扩展名，而每一个在存储或地图里都是 `.blp`。
`MapViewerScene.iconFile` 为每个候选先问地图归档、再问安装。
那之后剩下的，就是地图真的从未附带的路径
（DotA 点名 `PassiveButtons\BTNNaixPoison.blp`，
却附带 `CommandButtons\BTNNaixPoison.blp`），
真实客户端同样画不出来。

## 从命令图标派生被动图标

较新补丁点名的美术是 1.30.4 安装没有的，
而其中几乎全部是它**确实有**的某个图标的 PASSIVE 孪生：
1.32 的升级徽章（`[Aobs] Art=…\PASBTNBerserk.blp`，
而 1.30.4 有 `BTNBerserk.blp`、没有 `PASBTNBerserk.blp`）。
一个 PASBTN 不是新美术。它是 BTN 自己的图案
去掉按钮倒角、并把边缘压暗进框里。

一圈圈从边缘往里实测（环 = `min(x, y, w-1-x, h-1-y)`），
在 1.30.4 **两半都有**的那几对
—— Evasion 与 Critical Strike —— 上，
以及 2.0.4 自己的 `PASBTNBerserk` 对
1.30.4 的 `BTNBerserk` 上，
被动图标等于命令图标乘以下系数：

| 环 | 0–3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12+ |
|---|---|---|---|---|---|---|---|---|---|---|
| × | 0 | 0.35 | 0.36 | 0.42 | 0.57 | 0.72 | 0.83 | 0.91 | 0.97 | 1 |

—— 环 0–3 是 BTN 的亮倒角，它们归黑；
4–11 是逐渐淡出的内阴影。
应用到 `BTNEvasion` 后与真实 `PASBTNEvasion`
相差 **3.2 / 255**（每通道均值），
而带边框的 BTN 原样是 31.5；
Critical Strike 是 3.4 对 27.8。
图标不是 64×64 时这些环按尺寸缩放。
结果由 `src/assets/blpEncode.ts`
重新编码为调色板 BLP1（256 色中位切分、完整 mip 链）
—— 与我们画出的图标在 `patch-art.mjs` 里用的是同一个编码器，
所以两者是一种格式。

**禁用的被动图标无需计算**：`DISPASBTN<X>` 与
`DISBTN<X>` 相差不过一两级
（1.30.4 的 Evasion 对、2.0.4 的 Berserk 对），
于是缺的那个就按该文件逐字节提供。
灰化孪生绝不用滤镜伪造 —— AGENTS.md 的规则
—— 而这里也不必。

## 何时发生

`DerivedArtDataSource` 是**最外层** VFS 层
（vfs/loader.ts，两种安装都是），
所以它从下层所提供的一切派生
—— 打过补丁的表、我们自己的美术、edition 的数据集。
`prepare()` 紧接挂载之后跑一次：
它读取对象表所在的所有 `*Func.txt`，
收集它们点名的每个 PASBTN（及其 DISPASBTN 孪生），
并派生安装缺少的那些 —— 2.0.4 链上 34 个图标，
远不到一秒。挂载时没有任何东西点名的路径
（一张自定义地图的数据）在第一次被问到时派生并缓存。

只有源存在的 PASBTN/DISPASBTN 才被派生，
且 `exists()` 恰好对那些回答 true，
于是其他每个读者仍看到一个诚实的安装。

## 较新构建的图标，用现成的应答

1.31.1–2.0.4 的表以非 HD 键点名的三个图标
在任何 1.30.4 安装里都不存在、也还不是我们该画的。
每个都按同一主题的现成图标逐字节提供，
`BTN` 和 `DISBTN`  alike（`ICON_ALIAS`，开发者挑的）：
`BTNRexxar` 是 `BTNBeastMaster`，
`BTNMalFurionWithoutStag` 是 `BTNFurion`，
`BTNAmbushDay` 是 `BTNAmbush`。
它们只对一张使用了那些对象却未重述图标的
较新格式地图有意义。
同一张表也应答**更老**的构建：
1.17a 没有 `BTNIncinerateOn`/`BTNIncinerateOff`
（1.18 画了这一对），两者都是它普通的 `BTNIncinerate`。
1.17a 还缺四张 Azeroth Grand Prix 卡丁车图标
（`BTNDwarfCar`、`BTNOrcCar`、`BTNUndeadCar`、`BTNDiabloCar`），
目前还没有东西应答它们。
等哪天有了我们自己画的图标，
它放进 `src/patches/art/` 并因位于更下层而胜出。

## 每级一个图标

少数行按**等级**各点名一个图标
—— `[Ahlh] Art=…\PASBTNHumanLumberUpgrade1.blp,…\PASBTNHumanLumberUpgrade2.blp`
—— 把它当一条路径读就点名了一个不存在的文件。
`AbilityDef.icons` 是那个列表、`icon` 是它的第一个，
命令卡画 `iconAt(def, level)`。
一次设置美术的地图对象编辑只替换 `icon`，
此后 `icon` 胜出。
等级本身来自 `rlev`，
即抬高一项技能等级的升级效果
（`[Rhlh] effect2=rlev code2=Ahlh`，
`SimWorld.sumUpgradeBonuses`）。
一个徽章 `Requires` 它自己的研究，
于是从零起步：
Improved Lumber Harvesting 显示第一个图标，
Advanced 显示第二个。
一个单位**本已有**的技能从 1 起步
（Skeletal Mastery 的 Raise Dead、
Upgrade Pulverize）。

## 最后的兜底

一个既找不到又派不出的图标，
被画成**平涂品红方块**（255, 0, 255）
—— 原版游戏里"这块美术缺失"的方块 ——
而非一个空槽，于是它背后的技能或物品
仍在那儿可见、可点
（`MapViewerScene.blpIcon`，`MISSING_ICON_URL`）。
它过去是 `BTNTemp.blp`，那是个真图标、读起来也像个真图标。
两样东西刻意**不**给占位符：
灰化的 `DIS*` 图标（其兜底是活美术，
于是缺一对会得到两次同一个方块）
以及根本不是按钮图标的路径
（模型的贴图，`isButtonIcon`）。
而一行 `Art` **为空**不算"美术缺失"：
游戏不为它画按钮（Frost Attack 的 `[Afrb]`），
我们也不画。

`tools/tests/derived-art-test.cjs` 拿真实安装核对以上全部。

## 1.30 挪走的贴图

`Textures\Clouds8x8.blp` 以及 MPQ 时代另外约六十个
`Textures\` 文件，在 1.30.4 的存储里不在那个名字下，
但它们的字节在、在另一个名字下
（`ReplaceableTextures\Weather\…`）。
一张地图导入的模型仍点名旧路径，
于是 `movedTexture`（src/vfs/derivedArt.ts）提供它们。
