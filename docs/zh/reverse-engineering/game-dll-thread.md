# 逆向工程来源："Reverse Engineer Game.dll"（Hive Workshop 帖子 268718）

[English](../../reverse-engineering/game-dll-thread.md) | 简体中文

> **来源：** https://www.hiveworkshop.com/threads/reverse-engineer-game-dll.268718/（共 3 页）
> **抓取于：** 2026-07-03（hiveworkshop 对普通抓取器返回 403 —— 用浏览器 User-Agent 拉取；见 `docs/REFERENCES.md`）。
> **为什么放在这里：** 用户要求把这个帖子存档在本地，**尤其是 "A Void" 的发帖**，
> 作为让 OpenWar3 表现得像真实引擎的参考。A Void 从 `Game.dll` 里提取了 C++ **源文件字符串**
> 和 **`Game.pdb` 内部源码树**，它暴露了暴雪真正的类名与模块布局。

## 为什么这对 OpenWar3 重要

这里最有用的一份材料是 A Void 的**第 1 帖**：编译进 `Game.dll` 的字面字符串转储。
从中能得到两样我们可以照着建的东西：

1. **引擎真正的类/文件名**（来自 `.cpp`/`.h` 字符串）。这些是我们正在重造的子系统的
   地面真相名 —— 给自己的模块命名时对上它们，映射关系就一直清楚：
   - 玩法对象：`CWidget.cpp`、`CUnit`、`CItem.cpp`、`CDestructable.cpp`、`CAbilityAttack.cpp`、
     `CAbilityMove.cpp`、`NetUnit.cpp`、`CCaptainAI.cpp`。
   - 引擎/UI + 配置：`Engine.cpp`、`CGameUI.cpp`、`CMiscCustom.cpp`、`CPreferencesWar3.cpp`。
   - UI 框架（来自 `Game.pdb` 树）：`engine\source\frame\`（`CHighlightFrame`、`CEditBox`、
     `CSimpleMessageFrame`）、`engine\source\framedef\IFrameDef.h`、`engine\source\fdfile\FDFile.h` +
     `MenuHashNode.h` —— 即驱动控制台/HUD 的 **FDF/TOC frame 系统**。`engine\source\gxu\IGxuFont.h`
     是字体子系统。
   - 菜单（"glue"）：`war3\source\glue\` —— `CSinglePlayerMenu`、`CSkirmish`、`CCampaignMenu`、`CMinimapImage`、
     那些 `CBattleNet*` 面板、`CViewReplayScreen`、`CLoadSavedGameScreen`。
   - World Editor 对象数据：`war3\source\worldedit\` —— `WECustomObjectData`、`CCustomObjectData`。

2. **确认引擎所读的数据文件名与资源名** —— 拿它们与我们的数据层交叉核对：
   `Units\MiscData.txt`、`Units\MiscGame.txt`、各族的 `*UnitFunc/Strings`、`*AbilityFunc/Strings`、
   `*UpgradeFunc/Strings` 表、`Units\ItemFunc.txt`/`ItemStrings.txt`、`Units\CommandFunc.txt`/`CommandStrings.txt`、
   `CustomKeys.txt`，以及 `common.j`/`common.ai`、`%o.w3u/.w3t/.w3a/.w3h/.w3q/.w3b/.w3d` 对象数据扩展名，
   还有 `ReplaceableTextures\Selection\SpellAreaOfEffect.blp` 和 `ReplaceableTextures\CommandButtons\BTNTemp.blp` 之类的 UI 美术。

> ⚠️ **法律/使用边界（A Void 与 Dr Super Good 在帖中也都这么说）：** 修改或再分发 `Game.dll`
> 违反暴雪的 EULA。OpenWar3 **不**使用、不附带、也不从暴雪二进制派生。我们只把这些字符串
> 当作*行为与命名的文档* —— 一张"我们自己干净地重建什么"的地图 —— 绝不是可以照搬的代码。

## 帖子技术摘要（所有参与者）

- **前提（aple、edo494）：** `Game.dll`（约 11 MB）装着玩法的大头：UI、单位选中、
  英雄/建筑/物品/widget 的类型判定、技能/触发器执行（外加免 CD 补丁）。从零重写一个可直接替换的
  `Game.dll` 被判定**不可行** —— 整个 DLL 大半是代码，而替代品必须保留导出函数名，否则游戏起不来 / 空指针崩溃。
  反汇编产出的是可编译、但名字全是垃圾的 C/C++。
- **语言：** 确认是 **C++**（A Void、DracoL1ch）—— 与那些 `.cpp` 字符串一致。
- **人们实际做的是注入、不是替换：** 可行的做法（ENAleksey 的 *RenderEdge*，
  以及更早的 *SharpCraft* / *Reinventing the Craft*）是一个**自定义 .exe，把一个库注入** WC3，经 **EasyHook**、
  钩住 Direct3D，然后在原版之上**画一套新 UI**（旧 UI 无法移除/编辑；黑边靠 ZUKMAN 的渲染 hack 去掉）。
  提到的代价：**破坏官方多人游戏**、在老机器上损失性能；WC3 基本是单线程的（DracoL1ch）。

- **RenderEdge 加上的可扩展性（ENAleksey）** —— 可当作"玩家期待哪些行为"的菜单：
  - 自定义 JASS **输入 native**：`GetMouseX/Y`、`GetMouseTerrainX/Y/Z`、`IsMouseOverUI`、`GetWheelDelta`、
    `SetMousePos`，以及 `TriggerRegisterMouseWheelEvent` / `TriggerRegisterMouseMoveEvent`。
  - 一套**自定义 GUI 控件系统**，带 `CtrlSetText`、`CtrlSetDepth`、`CtrlSetColor`、`CtrlSetAngle` 之类的 native
    （控件可以用 `.blp` 贴图换肤）。
- **值得注意的参与者：** GhostWolf（*mdx-m3-viewer* 的作者、我们渲染的基础）、TriggerHappy、0x41414141、
  DracoL1ch、Dr Super Good —— 也就是我们其他参考来源所在的同一个逆向社区。

---

## A Void —— 全部发帖（逐字存档，去掉了引用样板）

### A Void —— 第 1 帖（第 1 页）—— 提取出的 Game.dll 字符串

不知道有没有帮助，我手上有一份从 Game.dll 里提取的 Warcraft 3 源码字符串。我把它贴在这里。

<details>
<summary>完整字符串转储（路径、.cpp/.h 名、资源引用、Game.pdb 源码树）</summary>

```text
Warcraft 3 was coded in C++ based on the frequent .cpp files in the source code.

		Game.dll

.RoE.Ro

Race.mpq

tx.mpq

War3X_med.mpq

War3_med.mpq

War3X_low.mpq

War3_low.mpq

War3XLocal.mpq

War3X.mpq

War3.mpq

War3Patch.mpq

oSkin.txt

.\CMiscCustom.cpp

o.\CPreferencesWar3.cpp

ui\startupstrings.txt

8LoFramedefErrors.log

UI\war3skins.txt

UI\FrameDef\FrameDef.toc

.\Engine.cpp

config.txt

war3mapMap.tga

war3mapMap.blp

Units\MiscGame.txt

UI\SoundInfo\MiscData.txt

UI\MiscUI.txt

UI\MiscData.txt

Units\MiscData.txt

advapi32.dll

%c.mpq

Path.tga

ReplaceableTextures\Selection\SpellAreaOfEffect.blp

25.0

.\CAbilityAttack.cpp

 o.\CAbilityMove.cpp

%o.w3u

%o.w3t

%o.w3a

%o.w3h

%o.w3q

%o.w3b

2oo.w3d

%s%s%s.mdl

o.\CDestructable.cpp

%s_portrait.mdx

%s.mdx

.\CWidget.cpp

o.\CItem.cpp

.\NetUnit.cpp

ocommon.ai

common.j

op(.o

x.o.\CCaptainAI.cpp

units\critters\VillagerKid\VillagerKid.mdl

sound\interface\mouseclick2.wav

sound\interface\mouseclick1.wav

.\CGameUI.cpp

CustomKeys.txt

Units\ItemFunc.txt

Units\CommandFunc.txt

Units\Telemetry.txt

Units\ItemStrings.txt

Units\CommandStrings.txt

Units\NeutralUpgradeFunc.txt

Units\UndeadUpgradeFunc.txt

Units\OrcUpgradeFunc.txt

Units\NightElfUpgradeFunc.txt

Units\HumanUpgradeFunc.txt

Units\CampaignUpgradeFunc.txt

Units\NeutralUpgradeStrings.txt

Units\UndeadUpgradeStrings.txt

Units\OrcUpgradeStrings.txt

Units\NightElfUpgradeStrings.txt

Units\HumanUpgradeStrings.txt

Units\CampaignUpgradeStrings.txt

Units\ItemAbilityFunc.txt

Units\UndeadAbilityFunc.txt

Units\OrcAbilityFunc.txt

Units\NightElfAbilityFunc.txt

Units\NeutralAbilityFunc.txt

Units\HumanAbilityFunc.txt

Units\CommonAbilityFunc.txt

Units\CampaignAbilityFunc.txt

Units\ItemAbilityStrings.txt

Units\UndeadAbilityStrings.txt

Units\OrcAbilityStrings.txt

Units\NightElfAbilityStrings.txt

Units\NeutralAbilityStrings.txt

Units\HumanAbilityStrings.txt

Units\CommonAbilityStrings.txt

Units\CampaignAbilityStrings.txt

Units\UndeadUnitFunc.txt

Units\OrcUnitFunc.txt

Units\NightElfUnitFunc.txt

Units\NeutralUnitFunc.txt

Units\HumanUnitFunc.txt

Units\CampaignUnitFunc.txt

Units\UnitGlobalStrings.txt

Units\UndeadUnitStrings.txt

Units\OrcUnitStrings.txt

Units\NightElfUnitStrings.txt

Units\NeutralUnitStrings.txt

Units\HumanUnitStrings.txt

Units\CampaignUnitStrings.txt

oabilities\weapons\spear\spearmissile.mdl

Abilities\Spells\Other\TempSpellArt\TempSpellArt.mdl

ReplaceableTextures\CommandButtons\BTNTemp.blp

ReplaceableTextures\Selection\SpellAreaOfEffect.blp

SoundManagerLog.txt

 %-4.1f

%5.2f

4oUI\TipStrings.txt

%s%s.w3z

UI\HelpStrings.txt

ui\widgets\escmenu\human\observer-icon.blp

Sound\Music\mp3Music\PH1.mp3

.\CMultiBoard.cpp

Environment\DNC\DNCLordaeron\DNCLordaeronTerrain\DNCLordaeronTerrain.mdl

Environment\DNC\DNCLordaeron\DNCLordaeronUnit\DNCLordaeronUnit.mdl

.\CWorldFrameWar3.cpp

9o.\CBuildMode.cpp

o.\CBuildFrame.cpp

.\CGameWar3.cpp

maps\campaign\War3XBonusCredits.w3x

maps\campaign\War3XRegularCreditsIce.w3x

maps\campaign\BonusCredits.w3m

maps\campaign\WarcraftIIICredits.w3m

blizzard.j

scripts\common.j

o0.03

Campaigns.w3v

o%s\Campaigns.w3p

.\CFogOfWarMap.cpp

VAo.\CPlayerWar3.cpp

selection.log

.\CSelectionWar3.cpp

o.\CGameState.cpp

ZEo.\Jass.cpp

Nodes.h

.\Compile.cpp

Eo.\Instance.cpp

.\scanner.cpp

.\parser.cpp

Fo.\Agile.cpp

 %4.2f

 %4.2f

Go.\CAgent.cpp

Go.\Integer.cpp

o0AGo.\Position.cpp

.\FloatProp.cpp

.\AgentRef.cpp

Ho.\CAgentBase.cpp

Ho.\ipse_thread.cpp

256.0

16.0

10.0

-128000.0

.\cproximitymap.cpp

.\agent_.cpp

.\cmemblock.cpp

.\FileCache.cpp

\%s%08x.pre

.\CDataAllocator.cpp

.\Prop.cpp

.\Status.cpp

ZLo0ULo.\RCString.cpp

fLo.\CDataRecycler.cpp

fLo.\CDataStoreChunked.cpp

o.\Database.cpp

Lo.db

.\SysMessage.cpp

.\TextBlock.cpp

.\Profile.cpp

.\Sprite.cpp

.\Lightning.cpp

.\Texture.cpp

_mip%d.tga

8No 8No.\GfxSingletonManager.cpp

No.\Tokenizer.cpp

No.\SprAnimList.cpp

No.\SprLinkTable.cpp

Po.\ModelCreate.cpp

Doodads\Cinematic\ArthasIllidanFight\ArthasCape%s.mrf

.\WorldMatrix.cpp

.\MdlAnim.cpp

.\Interp.cpp

B.\CGxDevice\CGxDevice.cpp

Ro.\CGxDeviceD3d\CGxDeviceD3d.cpp

BlizzardCursor.cur

WAR3.ICO

WAR3X.ICO

Ro.\CGxDeviceOpenGL\CGxDeviceOpenGl.cpp

.\GxMovie\GxVideo.cpp

d3d8.dll

.\CGxDeviceD3d\CGxD3dScene.cpp

So.\CGxDeviceD3d\CGxD3dPrim.cpp

%d.%d

.\CGxDeviceOpenGL\CGxOglTexture.cpp

.\CGxDeviceOpenGL\CGxOglScene.cpp

.\CGxDeviceOpenGL\CGxOglPrim.cpp

.\NetGameStore.cpp

Replay\LastReplay.w3g

TempReplay.w3g

Battle.net

font\font.ccd

font\font.clh

font\font.exp

font\font.gid

UI\Widgets\BattleNet\chaticons\iconselection-border-disabled.blp

UI\Widgets\BattleNet\chaticons\iconselection-border-hilight.blp

UI\Widgets\BattleNet\chaticons\iconselection-border-active.blp

UI\Widgets\Glues\Minimap-Unknown.blp

ui\widgets\glues\icon-folder-up.blp

ui\widgets\glues\icon-folder.blp

ui\widgets\glues\icon-file.blp

ui\widgets\glues\icon-file-ums.blp

ui\widgets\glues\icon-file-melee.blp

ui\widgets\glues\dialogbox-question.blp

ui\widgets\glues\dialogbox-error.blp

ui\widgets\glues\dialogbox-message.blp

UI\Widgets\BattleNet\friends-nonmutual.blp

UI\Widgets\BattleNet\friends-mutual.blp

UI\Widgets\BattleNet\friends-privategame.blp

UI\Widgets\BattleNet\friends-publicgame.blp

UI\Widgets\BattleNet\friends-chatroom.blp

UI\Widgets\BattleNet\friends-online.blp

UI\Widgets\BattleNet\friends-offline.blp

UI\Widgets\BattleNet\chaticons\clan-orc-initiate.blp

UI\Widgets\BattleNet\chaticons\clan-orc-leader.blp

UI\Widgets\BattleNet\chaticons\clan-orc-officer.blp

UI\Widgets\BattleNet\chaticons\clan-orc-member.blp

UI\Widgets\BattleNet\bnet-userlist-back.blp

UI\Widgets\BattleNet\bnet-userlist-mod-back.blp

UI\widgets\BattleNet\bnet-tooltip-background.blp

UI\widgets\BattleNet\bnet-tooltip-border.blp

UI\Widgets\Glues\ThumbsDown-Disabled.blp

UI\Widgets\Glues\ThumbsDown-Down.blp

UI\Widgets\Glues\ThumbsDown-Up.blp

UI\Widgets\Glues\ThumbsUp-Disabled.blp

UI\Widgets\Glues\ThumbsUp-Down.blp

UI\Widgets\Glues\ThumbsUp-Up.blp

UI\Widgets\BattleNet\chaticons\tier1-orc.blp

UI\Widgets\Glues\GlueScreen-Checkbox-CheckDisabled.blp

UI\Widgets\Glues\GlueScreen-Checkbox-Check.blp

UI\Widgets\Glues\GlueScreen-Checkbox-BackgroundDisabled.blp

UI\Widgets\Glues\GlueScreen-Checkbox-BackgroundPressed.blp

UI\Widgets\Glues\GlueScreen-Checkbox-Background.blp

ui\widgets\glues\Icon-Map-AuthentificationFail.blp

ui\widgets\glues\Icon-Map-Unknown.blp

ui\widgets\glues\Icon-Map-Blizzard.blp

ui\widgets\glues\Icon-Map-Authenticated.blp

ui\widgets\battlenet\chaticons\bnet-unknown.blp

%s%s%s%s.w3g

%s\%s_%s.w3g

units\orc\peon\peon_portrait.mdl

%s.mdl

%s_portrait.mdl

Maps\Test\OrcVsOrc.w3m

%d.%d.%d.%d

War3Patch_med.mpq

War3Patch_low.mpq

Frozen Throne.exe

Warcraft III.exe

UI\Glues\ScoreScreen\scorescreen-silverbannerborder.blp

UI\Glues\ScoreScreen\scorescreen-goldbannerborder.blp

UI\Glues\ScoreScreen\scorescreen-hero-archmage.blp

UI\Glues\ScoreScreen\ScoreScreen-BottomBar\ScoreScreen-BottomBar.mdl

UI\Glues\ScoreScreen\ScoreScreen-CenterBar\ScoreScreen-CenterBar.mdl

YoUI\Glues\BattleNet\PlaceholderAd\WelcomeToBattleNet.png

UI\Widgets\BattleNet\bnet-tab-up.blp

UI\Widgets\BattleNet\bnet-tab-down.blp

BattleNet\bnserver-WAR3.ini

ui\widgets\battlenet\chaticons\iconindex_bel.txt

%sMovies\%s.mpq

UI\Captions\%s.txt

.\FrameDef.cpp

.\SetupFrame.cpp

.\FDFile.cpp

.\Handlers\FrameHandlers.cpp

o.\Handlers\EditBoxHandlers.cpp

o.\IFDFile.cpp

o.\Handlers\MenuHashNode.cpp

7_o.\Handlers\HighlightFrameHashNode.cpp

g_o.\Handlers\BackdropFrameHandlers.cpp

.\Handlers\TextFrameHandlers.cpp

_o.\CLayer.cpp

.\CControl.cpp

o.\CSimpleButton.cpp

.\CSimpleMessageFrame.cpp

0o.\CFrame.cpp

o.\CSimpleFrame.cpp

.\CScreenFrame.cpp

oFRIZQT__.TTF

3o.\CDialog.cpp

o.\CSimpleTop.cpp

o.\CSimpleRender.cpp

o%s.blp

o.\CSimpleStatusBar.cpp

o.\CSpriteFrame.cpp

.\CCheckBox.cpp

ao.\CMenu.cpp

3.\CTextFrame.cpp

o.\CPopupMenu.cpp

.\CEditBox.cpp

laoplao.\CControlSet.cpp

.\CBackdropGenerator.cpp

.\CTextArea.cpp

ao l3o.\CTextButtonFrame.cpp

ao.\CSlider.cpp

o.\CSimpleCheckbox.cpp

bo.\CModelFrame.cpp

bo l3o.\CButtonFrame.cpp

.\CMessageFrame.cpp

o.\CHighlightFrame.cpp

Pbo.\CScrollBar.cpp

mbo.\CListBox.cpp

.\CChatDisplay.cpp

bo.\CFramePoint.cpp

bo.\CInputObserver.cpp

.\EvtSched.cpp

fLo.\EvtTimer.cpp

.\NetProvider.cpp

.\NetProviderBNET.cpp

.\NetProviderLOOP.cpp

.\NetProviderLTCP.cpp

eo.\NetCommon.cpp

fo.\NetRouter.cpp

go.\NetClient.cpp

bncache.dat

.\BattleNetCache.cpp

.\BattleNetChat.cpp

ko.\W32\OsGui.cpp

ko.\W32\OsBattleNet.cpp

%s\bnupdate.exe

Prepatch.lst

kernel32.dll

.\W32\Time.cpp

o.\W32\OsSnd.cpp

VORT_DLS.DLL

S3BASE.DLL

GenuineIntelAuthenticAMDCyrixInsteadCentaurHalls.\W32\OSSystem.cpp

8BLZ2112.HTM

.\W32\OsLock.cpp

OsNetLog.txt

o.\W32\OsTcp.cpp

ws2_32.dll

mswsock.dll

Wno.\W32\OsClipboard.cpp

.\W32\OsCall.cpp

calldump.log

.\W32\OsISndCache.cpp

.\SHA.cpp

Maiev.mod

.\WardenClient.cpp

3ooMisc.txt

%%.%df

UI\TriggerStrings.txt

UI\TriggerData.txt

UI\WorldEditLayout.txt

UI\AIEditorData.txt

UI\UnitEditorData.txt

UI\WorldEditGameStrings.txt

UI\WorldEditStrings.txt

UI\WorldEditData.txt

UI\WorldEditStartupStrings.txt

2soPreview.tga

Map.tga

War3.exe

WEUTiming.txt

TerrainMemory.txt

 setting to 1.0

 %.0f)

xo.\blp.cpp

%s%s\%s.tga

.\CONSOLE.CPP

o.\tga.cpp

.\funcs.cpp

o.\GxuLight.cpp

.\GxuFont.cpp

C%2.2x%2.2x%2.2x%2.2x

.\GxuFontUtil.cpp

.\IGxuFontGlyph.cpp

001.003

001.002

001.001

001.000

5.\MsgBuffer.cpp

.\Param.cpp

o.\AsyncFile.cpp

COMCTL32.dll

WINMM.dll

KERNEL32.dll

comdlg32.dll

ADVAPI32.dll

WININET.dll

Storm.dll

ijl15.dll

MSVCR80.dll

WSOCK32.dll

mss32.dll

OPENGL32.dll

IMM32.dll

USER32.dll

GDI32.dll

SHELL32.dll

ole32.dll

Game.dll

757G7.8

Race.mpq

		Game.dll wDrive

e:\drive1\temp\buildwar3x\war3\source\Data.h

e:\Drive1\temp\buildwar3x\Storm\H\stpl.h

e:\drive1\temp\buildwar3x\war3\source\world\WorldCampaign.cpp

e:\drive1\temp\buildwar3x\war3\source\world\WorldLoad.cpp

e:\drive1\temp\buildwar3x\war3\source\unit\CAbilityMassTeleport.cpp

e:\drive1\temp\buildwar3x\engine\source\agile\FloatModifier.h

e:\drive1\temp\buildwar3x\engine\source\agile\IntegerListener.h

e:\drive1\temp\buildwar3x\engine\source\agile\PositionListener.h

e:\drive1\temp\buildwar3x\engine\source\agile\FloatListener.h

e:\drive1\temp\buildwar3x\war3\source\unit\CAbilityEvasion.cpp

e:\drive1\temp\buildwar3x\war3\source\unit\CAbilityCouple.cpp

e:\drive1\temp\buildwar3x\war3\source\unit\CAbilityCriticalStrike.cpp

e:\drive1\temp\buildwar3x\war3\source\unit\CAbilitySilence.cpp

e:\drive1\temp\buildwar3x\war3\source\unit\CUnitDatabase.cpp

e:\drive1\temp\buildwar3x\war3\source\unit\CCustomData.cpp

e:\drive1\temp\buildwar3x\war3\source\unit\CUnit_Visibility.cpp

e:\drive1\temp\buildwar3x\war3\source\unit\CUnitUI.cpp

e:\drive1\temp\buildwar3x\engine\source\agile\MovementRequest.h

e:\drive1\temp\buildwar3x\war3\source\unit\CUnit_Enum.cpp

e:\drive1\temp\buildwar3x\war3\source\unit\CUnit_Vision.cpp

e:\drive1\temp\buildwar3x\war3\source\unit\CUnit_Ownership.cpp

e:\drive1\temp\buildwar3x\war3\source\unit\CMissile.cpp

e:\drive1\temp\buildwar3x\engine\source\base\CDataStore.h

e:\drive1\temp\buildwar3x\war3\source\ui\CTimerDialog.h

e:\drive1\temp\buildwar3x\war3\source\ui\CScriptDialog.h

e:\drive1\temp\buildwar3x\war3\source\ui\CChatDialog.h

e:\drive1\temp\buildwar3x\war3\source\ui\CLogDialog.h

e:\drive1\temp\buildwar3x\war3\source\ui\CAllianceSlot.h

e:\drive1\temp\buildwar3x\war3\source\ui\CAllianceDialog.h

e:\drive1\temp\buildwar3x\war3\source\ui\CResourceBar.h

e:\drive1\temp\buildwar3x\war3\source\ui\CHeroLevelBar.h

e:\drive1\temp\buildwar3x\war3\source\ui\CBuildTimeIndicator.h

e:\drive1\temp\buildwar3x\war3\source\ui\CInfoPanelBuildingDetail.h

e:\drive1\temp\buildwar3x\war3\source\ui\CInfoPanelUnitDetail.h

e:\drive1\temp\buildwar3x\war3\source\ui\CInfoPanelItemDetail.h

e:\drive1\temp\buildwar3x\war3\source\ui\CInfoPanelDestructableDetail.h

e:\drive1\temp\buildwar3x\war3\source\ui\CReplayPanel.h

e:\drive1\temp\buildwar3x\war3\source\ui\CGameResultDialog.h

e:\drive1\temp\buildwar3x\war3\source\ui\CEscMenuMainPanel.h

e:\drive1\temp\buildwar3x\war3\source\ui\CEscMenuOptionsPanel.h

e:\drive1\temp\buildwar3x\war3\source\ui\CGameSaveSplashDialog.h

e:\drive1\temp\buildwar3x\war3\source\ui\CEscMenuSaveGamePanel.h

e:\drive1\temp\buildwar3x\war3\source\ui\CSuspendDialog.h

e:\drive1\temp\buildwar3x\war3\source\ui\CUnresponsiveDialog.h

e:\drive1\temp\buildwar3x\war3\source\ui\CUpperButtonBar.h

e:\drive1\temp\buildwar3x\war3\source\ui\CChatEditBar.h

e:\drive1\temp\buildwar3x\war3\source\ui\CSimpleConsole.h

e:\drive1\temp\buildwar3x\war3\source\ui\CQuestDialog.h

e:\drive1\temp\buildwar3x\war3\source\ui\CCinematicPanel.h

e:\drive1\temp\buildwar3x\war3\source\ui\CQuestLists.h

e:\drive1\temp\buildwar3x\war3\source\ui\CLeaderboard.h

e:\drive1\temp\buildwar3x\war3\source\ui\CMultiboard.h

e:\drive1\temp\buildwar3x\engine\source\agile\PositionModifier.h

e:\Drive1\temp\buildwar3x\Storm\H\SAPIEXTEND.H

e:\drive1\temp\buildwar3x\war3\source\ui\CSkinManager.h

e:\drive1\temp\buildwar3x\war3\source\ui\CSoundManagerI.h

e:\drive1\temp\buildwar3x\war3\source\game\HashKeyStripacked.h

e:\Drive1\temp\buildwar3x\War3\Source\CAgentWar3.h

e:\drive1\temp\buildwar3x\war3\source\game\CFogMaskTable.h

e:\drive1\temp\buildwar3x\engine\source\jass2\Nodes.h

e:\drive1\temp\buildwar3x\engine\source\jass2\Instance.h

e:\drive1\temp\buildwar3x\engine\source\jass2\Compile.h

e:\drive1\temp\buildwar3x\engine\source\agile\CAgent.h

e:\Drive1\temp\buildwar3x\Storm\H\SAPIExtend.h

e:\drive1\temp\buildwar3x\engine\source\base\Status.h

e:\drive1\temp\buildwar3x\engine\source\anim\Interp.h

e:\drive1\temp\buildwar3x\war3\source\glue\CDialogWar3.h

e:\drive1\temp\buildwar3x\war3\source\glue\CListBoxWar3.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetUserListBox.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetNewsBox.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetFriendsListBox.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetClanMateListBox.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetStatusBox.h

e:\drive1\temp\buildwar3x\war3\source\glue\CCheckListBox.h

e:\drive1\temp\buildwar3x\war3\source\glue\CMapList.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetIconSelectBox.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetProfileListBox.h

e:\drive1\temp\buildwar3x\war3\source\glue\CMapPreferenceBox.h

e:\drive1\temp\buildwar3x\war3\source\glue\CCampaignListBox.h

e:\drive1\temp\buildwar3x\war3\source\glue\CPlayerSlot.h

e:\drive1\temp\buildwar3x\war3\source\glue\CTeamSetup.h

e:\drive1\temp\buildwar3x\war3\source\glue\COptionsMenu.h

e:\drive1\temp\buildwar3x\war3\source\glue\CAdvancedOptionsDisplay.h

e:\drive1\temp\buildwar3x\war3\source\glue\CAdvancedOptionsPane.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetChatroom.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetChatActionMenu.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetTeamInvitation.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetClanPane.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetClanInvitation.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetChatPanel.h

e:\drive1\temp\buildwar3x\war3\source\glue\CMapInfoPane.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetCustomJoinPanel.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetMain.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetProfilePanel.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetTeamPanel.h

e:\drive1\temp\buildwar3x\war3\source\glue\CGameChatroom.h

e:\drive1\temp\buildwar3x\war3\source\glue\CTitle.h

e:\drive1\temp\buildwar3x\war3\source\glue\CLoading.h

e:\drive1\temp\buildwar3x\war3\source\glue\CMainMenu.h

e:\drive1\temp\buildwar3x\war3\source\glue\CLocalMultiplayerJoin.h

e:\drive1\temp\buildwar3x\war3\source\glue\CLocalMultiplayerCreate.h

e:\drive1\temp\buildwar3x\war3\source\glue\CScoreScreen.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetCustomCreatePanel.h

e:\drive1\temp\buildwar3x\war3\source\glue\CCampaignMenu.h

e:\drive1\temp\buildwar3x\war3\source\glue\CSinglePlayerMenu.h

e:\drive1\temp\buildwar3x\war3\source\glue\CViewReplayScreen.h

e:\drive1\temp\buildwar3x\war3\source\glue\CLoadSavedGameScreen.h

e:\drive1\temp\buildwar3x\war3\source\glue\CSkirmish.h

e:\drive1\temp\buildwar3x\war3\source\glue\CAdBanner.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetScheduledGame.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetCustomLoadPanel.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetStandardPanel.h

e:\drive1\temp\buildwar3x\war3\source\glue\CMinimapImage.h

e:\drive1\temp\buildwar3x\war3\source\glue\CLocalMultiplayerLoad.h

e:\drive1\temp\buildwar3x\war3\source\glue\CBattleNetFriendsPane.h

e:\drive1\temp\buildwar3x\war3\source\glue\CCustomCampaignMenu.h

e:\drive1\temp\buildwar3x\engine\source\frame\CHighlightFrame.h

e:\drive1\temp\buildwar3x\engine\source\frame\CEditBox.h

e:\drive1\temp\buildwar3x\engine\source\framedef\IFrameDef.h

e:\drive1\temp\buildwar3x\engine\source\fdfile\FDFile.h

e:\drive1\temp\buildwar3x\engine\source\fdfile\handlers\MenuHashNode.h

e:\drive1\temp\buildwar3x\engine\source\frame\CSimpleMessageFrame.h

e:\drive1\temp\buildwar3x\war3\source\worldedit\WECustomObjectData.h

e:\drive1\temp\buildwar3x\war3\source\worldedit\CCustomObjectData.h

e:\drive1\temp\buildwar3x\engine\source\base\MsgBuffer.h

e:\drive1\temp\buildwar3x\engine\source\gxu\IGxuFont.h

e:\Drive1\temp\buildwar3x\War3\bin\Game.pdb

Also keep in mind that modification of the source code or Game.dll is strictly prohibited by Blizzard. Hive doesn't support such actions as Blizzard could take this site down if that happened. What you're asking for wont happen, nobody will spend tons of hours reverse engineering it only for it to be hunted down by Blizzard.

Reverse engineering a game is a serious crime, it also is dangerous as you would be sued or had to pay the toll.

You should read End User License Agreement.

			Attachments

-

			Game.dllnodrive.txt

				Game.dllnodrive.txt

					9.5 KB

					&middot; Views: 654

-

			Game.dllwithdrive.txt

				Game.dllwithdrive.txt

					7.7 KB

					&middot; Views: 564
```

</details>

### A Void —— 第 2 帖（第 1 页）

> _（引用 aple）_


没关系，这说得通。Warcraft 3 的潜力被这些封闭的限制毁掉了不少。要是能改 UI、或者往里加新东西就太棒了。

### A Void —— 第 3 帖（第 1 页）

> _（引用 ENAleksey）_

抱歉，跑不起来。它说找不到 Game.dll，可文件就在那儿。我试过以管理员身份运行……

编辑：现在能跑了，但没有天空，而且卡到大概每秒 1 帧。

### A Void —— 第 4 帖（第 1 页）

我刚把 Nirvana 和 RenderCraft 解压出来、把文件设成以管理员身份运行。我用的是 Windows 10。它报 No Game.dll 错误，而在窗口模式下点它之后游戏跑起来了，非常卡，也没有天空；换成全屏运行就崩溃。
[image]
			[image]

另外想当面谢谢你做了这个 mod，太了不起了！哪天用它做点什么会很有意思。真好奇你做这么个东西花了多久……

### A Void —— 第 5 帖（第 1 页）

> _（引用 ENAleksey）_

我在 Warcraft 3 文件夹里用 d3d8/d3d9.dll。原因可以参看我签名里的 Warcraft 3 in Windows 10。

是的，我确实把那些程序设成了以管理员身份运行。我也试过移走 d3d8/d3d9.dll，天空出来了，但 No Game.dll 错误还在，而且游戏还是很卡。

### A Void —— 第 6 帖（第 1 页）

> _（引用 Dr Super Good）_

狡猾的暴雪会发个新的 War3 补丁来弄坏这个 mod。

#ENAleksey

好，能跑了！唯一的问题是它卡！

它和 8 MB Map Size Limit Remover (https://www.hiveworkshop.com/forums/tools-560/warcraft-iii-bypass-map-file-size-limit-ver-6-a-259571/) 以及 D3D9.dll (https://www.hiveworkshop.com/threads/warcraft-3-windows-10-os.269225/post-2723092) 冲突。只好把那些都移走了。

### A Void —— 第 7 帖（第 1 页）

> _（引用 ENAleksey）_

我注意到往地平线看的时候就开始卡。看地面、或者镜头贴近地面时就很流畅。

也许是远裁剪距离的问题？不过这个 mod 真的了不起，而且很好看！我一开始还以为是 Skyrim。
[image]

### A Void —— 第 8 帖（第 1 页）

> _（引用 ENAleksey）_


还是卡。我说过了，可能就是远裁剪距离导致的，要不要试着把远裁剪距离调低一点？

### A Void —— 第 9 帖（第 1 页）

> _（引用 ENAleksey）_


我把 +ReShade.dll 改成 -ReShade.dll 之后地图就打不开了：
[image]

### A Void —— 第 10 帖（第 1 页）

> _（引用 Dr Super Good）_

是啊，当然！我能开最高画质玩 Far Cry 3，却玩不了一个画质增强过的 Warcraft 3 mod。听着真合理。

> _（引用 Ezekiel12）_

第 1 步 —— 下载 Nirvana (http://www.moddb.com/mods/warcraft-iii-nirvana/downloads/warcraft-iii-nirvana-release-10)，把文件放进你的 Warcraft 3 安装目录。

第 2 步 —— 下载 RenderEdge，把文件放进你的 Warcraft 3 安装目录，必要时覆盖。

第 3 步 —— 把 Nirvana.exe、SharpCraft.exe、EasyHook32Svc.exe 和 EasyHook6432Svc.exe 设成以管理员身份运行。

第 4 步 —— 运行 [RenderEdge] Start.bat 或 [RenderEdge] Start -window.bat 来启动 Warcraft 3。

第 5 步 —— 完成！

还有……视频在这儿。

### A Void —— 第 11 帖（第 2 页）

> _（引用 Ezekiel12）_


能不能用 Windows 7 兼容模式跑这个程序？试着暂时关掉杀毒软件。

### A Void —— 第 12 帖（第 2 页）

> _（引用 DracoL1ch）_


Jass 跟这有什么关系？Warcraft 3 是用 C++ 写的。

### A Void —— 第 13 帖（第 2 页）

好消息啊 ENAleksey。看着太惊艳了：能搭自己的界面 GUI、有正确的宽高比（宽屏支持）、把界面整个去掉（没有黑边。

### A Void —— 第 14 帖（第 2 页）

不是 game.dll，是一个自定义 .exe 和一个由它注入 Warcraft 3 的自定义库（像 SharpCraft 或 Reinventing the Craft 那样）。官方多人游戏没戏，而且在旧电脑上性能会大幅下降。

新界面画在旧界面之上，因为旧界面没法移除（也没法编辑）；黑边是靠用 ZUKMAN 的 hack 渲染游戏画面去掉的，作者在他的库里改过那个 hack。基本上这适合单人项目。

编辑：等你把 native 做完之后，要是能有 GUI 函数就太好了。

### A Void —— 第 15 帖（第 3 页）

我这边跑不起来，一启动地图就崩。

