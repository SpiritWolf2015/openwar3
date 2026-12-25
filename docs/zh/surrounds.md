# 围杀与身体阻挡

[English](../surrounds.md) | 简体中文

动 `issueFollow`、`tickFollow`、`bodyBlocks`、`BODY_BLOCK_TIME`
或一次 Stop 对一个行走单位做什么之前先读本文
（都在 [`src/sim/world.ts`](../../src/sim/world.ts)）。
规则由 [`tools/tests/sim-surround-test.cjs`](../../tools/tests/sim-surround-test.cjs)
钉住。议题 #458。

## 来源

- **数据。** `Units\MiscData.txt` 的 "// follow ranges"：
  `FollowRange=300`、`StructureFollowRange=100`。
  `Units\CommandStrings.txt` 的 [CmdMove]："Issuing a move order onto a target unit will cause your
  unit to follow the target using move orders."
- **三份围杀教程**，录在真实客户端里：Grubby 的（下面时间记作 G）、
  GoTeRRoR 的（T）和 Inspirable 的（I）。逐句转录、逐帧量过片段。
- **hiveworkshop 352974**（Dr Super Good；见 [REFERENCES.md](../REFERENCES.md)）：
  "The engine simply makes both units stop and wait for a pathing update."

## 玩家怎么做

1. 抢到前面，然后对目标狂按 **Move**、不是 Attack（G 2:49-3:12、T 2:35-3:14、
   I 4:02-5:20）。一个攻击者停在自己武器的触及处、会留下缺口。
2. 四具身体摆成 **+** 能困住一个单位，摆成 **X** 不能（T 0:38-2:25）。
   三具只有在拿一棵树或一栋建筑当第四具时才成（I 5:46-6:08）。
3. 一旦合围，就攻击，或按 **Hold Position**，好让没人追出圈外（G 1:38、T 1:23）。
4. 手动做法：让一个从目标旁走过、并在它旁边按 **Stop**（G 1:15-1:36）。
5. 一个跑掉的，由一具一直留在它前面的单位截断，其余重新围上（G 5:06-5:16、
   T 5:33-6:52）。

## 规则

| 规则 | 值从哪来 |
| --- | --- |
| 对一个会走的单位下 Move 是一次**跟随**。 | CmdMove 的 tooltip |
| 它在 300 内、壳对壳停下；对建筑是 100。 | MiscData.txt |
| 每按一次，让已在范围内的单位再往里走 `FOLLOW_PUSH` = 0.5 s。这就是一次按下留下一圈松的、狂按才把它压紧的原因。 | 行为见 G 2:49-3:12 与 T 2:54。半秒是**对着片段拟合的**，不是游戏的值 |
| 一个敌人的跟随者绝不自己挑事，于是一圈合上的围就一直合着。 | 从片段读出 |
| 重复下命令不重置卡住的时钟。 | 我们的：狂按过去比按一次卡得更厉害 |
| 挡路的一具身体，让一个单位在一次 Move 上停 `BODY_BLOCK_TIME` = 1.0 s，之后才找绕路。**是谁的身体毫无区别。** | G 5:10.6：一个被一只 Ghoul 挡住的 Abomination 一秒后还没绕过去。**是一个下限，不是一个读数** |
| 一次新点击立刻重新规划，于是阻挡者得一直动。 | 我们的 |
| 两具迎头相撞的单位被直直推开、绝不互相滑过。 | 我们的，依 352974 |
| 在路过目标时被命令跟随、且已经近到不能再近的单位，就停在那儿。 | 我们的。它过去会把自己原来的路走完、对之后每次点击充耳不闻 |
| Stop 把单位停在原地（过去它会往网格上跳最多 20 单位）。 | 我们的，来自第 4 步 |

## 我们的和他们的

所有权在以上任何一条里都不起作用（开发者的规定，
测试把两者比到百分之一秒）。附近有两件事**要**问单位是谁的，
而两者都不是阻挡：

- 一个**自己一方**、**无事可做**的单位，在另一个自己人走进它时会让开
  （`mayMakeWay`）；在 Hold、跟随或战斗中的，就同别人一样站着不动；
- 两个自己人迎头卡住很久时，会让其中一个先走（`tickJam`）。

那次按住只发生**一次**。时间一到，寻常的应对接手：修路、规划新路、等待。
每次修路失败就重启它，会让一个单位在一长队前面永远停着。

+ 与 X 不需要自己的规则：它们从 32 单位的格子和每具身体对它们的阻挡里
自然得出（[REFERENCES.md](../REFERENCES.md)，寻路）。

一群被命令跟随朋友的单位，过去会被扇成围着它的一圈槽位。
游戏没有这种东西，玩家的命令也不再要求它；
自定义地图的电脑仍传自己的偏移。

## 开放

- 一具身体真正挡住一个行走者多久、以及是否因单位而异。
  一张在真实客户端里记录位置的 trigger 地图能定下这两个常量。
