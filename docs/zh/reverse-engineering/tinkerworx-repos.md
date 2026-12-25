# 逆向工程来源：TinkerWorX 的 Warcraft III 仓库

[English](../../reverse-engineering/tinkerworx-repos.md) | 简体中文

用户作为来源加入的两个参考仓库。两者都记录**真实**引擎是怎么组织的。和
[`../REFERENCES.md`](../REFERENCES.md) 里每一份参考一样：**当作假设对待，在拿它们建东西之前，
先对着真实游戏数据 / 观察到的行为验证。** OpenWar3 不含任何暴雪代码 —— 我们用它们给自己干净的
实现命名、定形状，绝不复制二进制或搬来的代码。

---

## 1. TinkerWorX/warcraftIII —— 逆向出的引擎结构（C/C++ 头文件 + IDA）

<https://github.com/TinkerWorX/warcraftIII> —— *"reverse engineered material for Warcraft III plus scripts/utilities to
reverse it further."* 核心游戏对象的 IDA-Pro 导出的类布局。**对玩法来说这个价值最高。**

文件：`CAgent.h` / `CAgentWar3.h` / `CAgent_VTable.h`、`CSelectable.h`、`CUnit.h` / `CUnit_VTable.h` / `CUnitRefList.h`、
`CAbility.h`、`AbilityLevelData.h`、`AbilityUIDef.h`、`AbilDataCacheNode.h`、`CWidget.h` / `CWidget_VTable.h`、
`CWar3Image.h`、`Vector2.h` / `Vector3.h`、`StringArray.h` / `CharArray.h`，以及 `IDA/Map Natives.idc` /
`IDA/Map Storm Imports.idc`（给 JASS-native 和 Storm 导入 thunk 命名的 IDA 脚本）。

**类继承关系（来自头文件）：** `CAgent` → `CWidget` → `CSelectable` → `CUnit`。所有可选中/可下令的东西
都派生自 `CWidget`；多态经 `*_VTable` 结构体实现。

**值得知道的逆出来的字段（名字是逆出来的，不是原始的 `field_XX`）：**

- **`CUnit`** —— 引擎给每个单位按**命令类别**各挂一个 *ability 对象*：
  `attackAbility`、`moveAbility`、`heroAbility`、`buildAbility`、`inventoryAbility`（都是 `void*` → `CAbility`）。
  还有 `float defense`、`int userData`、偏移 **[0x284]** 处的 `Vector3 position`。
  - **与 OpenWar3 直接相关：** 我们的命令卡正是这么组织的 —— Move/Attack/Build 以及
    **Hero Abilities（学技能）按钮与 `moveAbility` / `attackAbility` / `buildAbility` / `heroAbility` 一一对应**。
    扩展命令系统时，把命令建模成单位上的 ability 对象，而不是东一处西一处地加分支。
- **`CAbility`** —— `CUnit* owner`（拥有该技能的单位）+ `int abilityId`（rawcode）。
- **`AbilityLevelData`** —— 每等级的技能数值，与 World Editor 的字段精确对应：
  `statsTargetsAllowed`、`statsCastingTime`、`statsDurationNormal`、`statsDurationHero`、`statsManaCost`、
  `statsCooldown`、`statsAreaOfEffect`、`statsCastRange`、`dataA`…`dataI`（每个技能自己的 "Data" 字段）、`unitId`、
  `buffId`。拿它当作我们技能数据记录的形状。

## 2. TinkerWorX/Blizzard.Net.Warcraft3 —— 托管版 WC3 数据结构（C#）

<https://github.com/TinkerWorX/Blizzard.Net.Warcraft3> —— MIT 许可的 C# 库，"for dealing with Warcraft III"。
有用的部分是 `Blizzard.Net.Warcraft3/Statistics/` —— 一份干净、带名字的 WC3 **游戏/录像统计数据**模型：
`UnitInfo`、`StructureInfo`、`HeroInfo`、`ItemInfo`、`PlayerItemInfo`、`AbilityInfo`、`UpgradeInfo`、`ShopInfo` /
`ShopGoodInfo`、`BuildQueueInfo` / `BuildQueueType`、`ObserverGame` / `ObserverData`、`PlayerInfo`、
`PlayerGameResult`，以及枚举 `PlayerRace`、`PlayerType`、`PlayerSlotState`、`RacePreference`、`AiDifficultyPreference`。

**我们怎么用：** 当作枚举值与记录形状的交叉核对（种族 id、玩家 slot/type 状态、建造队列类别、
引擎追踪哪些每单位/每英雄/每物品的统计）。它是数据/录像模型、不是引擎内部 —— 对玩法保真度而言
优先级低于 `warcraftIII` 的头文件，但是一份整洁的命名参考。

---

*抓取/整理于 2026-07-03。配套的 Game.dll 字符串转储存档见 [`game-dll-thread.md`](./game-dll-thread.md)。*
