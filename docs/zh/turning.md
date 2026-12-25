# 转向

[English](../turning.md) | 简体中文

一个单位如何转到新朝向，以及什么在等它。代码：
[`src/sim/world.ts`](../../src/sim/world.ts) 里的转向 pass 与
`setUnitFacing` / `propWindowOf` / `facesTarget`，
本体在 [`src/sim/orient.ts`](../../src/sim/orient.ts)；
由 `tools/tests/sim-turning-test.cjs` 钉住。

## 两种朝向

游戏保留两个，论坛帖里几乎每一处矛盾都是有人测了这个、
却描述了另一个。

| | `SimUnit.facing` | `SimUnit.bodyFacing` |
|---|---|---|
| 是什么 | 单位**瞄准**哪里 | 它的身体指向哪里 |
| 按什么转 | `turnRate`（`umvr`），每 0.03 s 的弧度数，**无上限** | `orientInterp`（`uori`），九条曲线之一 |
| 决定 | 何时可以起步、挥击、施法 | 什么都不决定 |
| 被谁看见 | sim | 玩家，以及脚本的 `GetUnitFacing` |

所以一个（转向速率 0.6 的）Footman 被命令沿来路走回去时，
约十分之一秒后就起步了，而身体还差大半圈没转过来。
"最大转向速度 381.95°/s"（Dr Super Good，
[hiveworkshop 300224](https://www.hiveworkshop.com/threads/unit-turning-mechanics.300224/)）
是曲线 0 的最高速度，不是对转向速率的限制。

转向没有**游戏性常量**：它按单位类型。旁边唯一那个常量是
`AttackHalfAngle`（`Units\MiscData.txt`，0.5 rad），
一次挥击和一次瞄准施法都等它，
而地图自己的 `war3mapMisc.txt` 可以重述它。

## 什么在等瞄准

- **推进窗口**（`UnitData` 的 `propWin`，度；`uprw`；
  `SetUnitPropWindow`）：偏离其朝向超过这个值时，单位原地转身。
  836 行里 730 行是 60°，攻城器械 30°，船 15°，
  Locust 170°。一个脚本的窗口 0 把单位定住；
  它照样转身、挥击和施法。
  短于一个寻路格的一段路程豁免
  （我们的：绕过墙角不算新朝向）。
- **`AttackHalfAngle`**，用于挥击和施法。实测：
  最慢曲线上的单位与最快曲线上的单位在同一刻落下打击，
  而身体仍转开着。
- **会走的东西上转向速率为 0** 约等于每秒 2.5°，
  于是它永远到不了。建筑的 `-` 不同：它从不转向。

## 曲线

按每 0.03 s 一帧，`left` 是还差的角度（走短的一边，每帧重问）：

    speed += accel toward the target, no more than ±top
    coming in: speed ≤ top · min(1, (left / brake) ^ ease), and again · left / top once left < top
    left < 0.001: there

| `orientInterp` | accel | top | ease | brake | 180° | 谁在用 |
|---|---|---|---|---|---|---|
| 0 | .07 | .2 | .25 | .2 | 0.5 s | Footman、Peasant、Archer、Ghoul |
| 1 | .03 | .1 | .25 | .2 | 1.0 s | Gryphon、Kodo、Mortar Team、Siege Engine、Abomination |
| 2 | .015 | ≥ .34 | .25 | .8 | 0.6 s | Sorceress、Water Elemental、Banshee、Flying Machine |
| 3 | .005 | .1 | .5 | 1.2 | 1.4 s | 船、Ancients、Chimaera |
| 4 | .04 | .15 | .6 | 1.2 | 0.8 s | Knight、Archmage、Raider |
| 5 | .05 | .18 | .6 | 1.2 | 0.7 s | Grunt |
| 6 | .1 | .3 | .4 | .8 | 0.4 s | 无原生单位 |
| 7 | .003 | .08 | .5 | 1.2 | 1.8 s | 无原生单位 |
| 8 | .001 | .05 | .5 | 1.4 | 3 s | 无原生单位 |

（时间是到约 5° 以内，即肉眼认为"转完了"。）

## 触发器的转向

`SetUnitFacing` 忽略单位的转向速率：瞄准立刻到位，
身体再转过来。它对正在行走的单位什么也不做。
`SetUnitFacingTimed` 以（剩下角度 ÷ duration）
一个恒定速度转瞄准；0.05 s 时一帧内就到位。
`BlzSetUnitFacingEx`（1.31+）把两者一并吸附。

一个脚本若每 tick 从 `GetUnitFacing` 把单位转一点点来操舵，
它其实是从**身体**在转 —— 而身体还落后于上一条指令。
Azeroth Grand Prix 每 0.05 s 要 3°，
而它的车（Siege Engines，曲线 1）每秒转过 48.9°，不是 60°。

## 未完成

- 真实单位在瞄准转过来期间会沿**瞄准**走，
  所以转向速率慢的（0.1：船）会走出一段短弧。
  我们走的是直的一段。
- 真实的 `SetUnitFacingTimed` 差 7–10° 就停。我们到位。

## 是怎么测出来的

在 Wine 下的真实 1.30.4 客户端上，2026-12-13，
桌面空着、不发任何输入。这是任何触发器能回答的问题的通用配方：

1. `Xephyr :77 -parent <window>`，parent 是一个创建但从不映射的窗口。
   它渲染在 llvmpipe 上。
2. 一份带我们自己的 `war3map.j` 和 `war3map.w3u` 的
   `(2)EchoIsles.w3x` 拷贝，用 mdx-m3-viewer 的 MPQ archive 写出。
   它的 `save()` 会丢掉 512 字节的 `HM3W` 头，
   而客户端忽略没有它的地图：把它放回去。
3. `DISPLAY=:77 flatpak run --user --nosocket=pulseaudio --filesystem=home org.winehq.Wine "Warcraft
   III.exe" -loadfile 'Maps\x.w3x' -launch -windowmode windowed`，
   地图放在 `Documents\Warcraft III\Maps`。
   `-loadfile` 必须**在最先**，且 `DISPLAY` 必须在沙箱之外设置。
4. 脚本以 0.01 s 计时器采样、用 `Preload` 记录，
   `PreloadGenEnd("x.txt")` 把它写到
   `Documents\Warcraft III\CustomMapData\`。
   一个编译不过的脚本就是一张加载不了的地图、且不报错
   （`BlzSetUnitFacingEx` 不在 1.30.4 里）。
