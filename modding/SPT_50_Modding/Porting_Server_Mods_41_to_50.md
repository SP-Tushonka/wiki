---
title: Porting Server Mods from SPT 4.1 to 5.0
description: What changed for server mods between SPT 4.1 and 5.0, and how to fix it
published: true
date: 2026-12-16T00:00:00.000Z
tags: modding, migration
editor: markdown
dateCreated: 2026-12-16T00:00:00.000Z
---

> This page applies to porting from SPT version `4.1` to `5.0`
{.is-info}

> Rebuild your mod for 5.0 before you install it. The server loads no mods at all while one of them still targets 4.1.
{.is-warning}

Most of the 4.1 API is still there. Namespaces, load order, routers and config injection work as before, and 23 of the 24 [server mod examples](https://github.com/SP-Tushonka/server-mod-examples) build on 5.0 after a version change. The game data changed a lot more, so test your mod even when it builds without errors.

Is your mod still on 4.0? Start with [moving server mods from 4.0](/modding/SPT_41_Modding/Server_40_to_41) and [changes since 4.1.3](/modding/SPT_41_Modding/Server_413_Changes), then come back here.

## 1. The project

- Change the `SPTushonka.*` packages to `5.0.0-pre.*`. [NuGet packages](/modding/NuGet_Packages#server-mods) has a full project file.
- Keep `net10.0` as the target framework. Both the .NET 10 and the .NET 11 SDK can build a mod for 5.0.
- Change the SPT version in your metadata:

```diff
- public Range SptVersion { get; init; } = new("~4.1.0");
+ public Range SptVersion { get; init; } = new("~5.0.0");
```

## 2. Properties that are no longer nullable

5.0 removed the `?` from 237 properties. You will meet these the most:

| Type | Properties |
|---|---|
| `TemplateItemProperties` | `Weight`, `Width`, `Height`, `StackMaxSize`, `QuestItem`, `CanSellOnRagfair` and 33 more |
| `Slot` | `Id`, `Parent`, `Required`, `MergeSlotWithChildren` |
| `TraderLoyaltyLevel` | All of them |
| `HideoutProduction` | `AreaType`, `ProductionTime`, `Count`, `Locked`, `Continuous` |
| `LocationBase` | `EscapeTimeLimit`, `MaxPlayers`, `BotStop` and 44 more |
| `SpawnpointTemplate` | `Position`, `Rotation`, `IsAlwaysSpawn`, `IsContainer` |

Remove `.Value`, `.HasValue`, `??` and `GetValueOrDefault()` where you read them:

```diff
- var stackSize = item.Properties.StackMaxSize.GetValueOrDefault(1);
+ var stackSize = item.Properties.StackMaxSize;
```

## 3. Custom items

`CustomItemService.CreateItemFromClone` works as it did on 4.1. The clone keeps every value you leave out of `OverrideProperties`.

## 4. Item and quest names

BSG sorted items into new categories, so 550 names in `ItemTpl` changed. Most only have a new start:

| 4.1 | 5.0 |
|---|---|
| `FACECOVER_` | `MASK_`, `BALLISTICMASK_` or `GASMASK_` |
| `HEADWEAR_` | `HELMET_` or `HAT_` |
| `VEST_` | `CHESTRIG_` or `PLATECARRIER_` |
| `ARMORPLATE_` | `PLATES_` |
| `ARMOREDEQUIPMENT_` | `FACESHIELDS_` or `HELMETARMOR_` |
| `HEADPHONES_` | `HEADSET_` or `HELMETHEADSET_` |
| `KNIFE_` | `ONEHANDEDLONGMELEE_`, `ONEHANDEDSHORTMELEE_` or `TWOHANDEDMELEE_` |
| `MACHINEGUN_` | `LMG_` or `SAW_` |
| `RANDOMLOOTCONTAINER_` | `EVENTCONTAINER_`, `ARENACONTAINER_`, `LOCATIONCONTAINER_` or `PROMOCONTAINER_` |

The ids stayed the same. Look up the old id in [ItemTpl.cs](https://github.com/SP-Tushonka/server-csharp/blob/5.0x-dev/Libraries/SPTushonka.Server.Core/Models/Enums/ItemTpl.cs) to find the new name. Names in `Weapons` changed too.

### Names that now mean something else

These names still compile and now point to another quest or item:

| Name | Id on 4.1 | Id on 5.0 |
|---|---|---|
| `QuestTpl.THE_PUNISHER_PART_1` | `59c50a9e86f7745fef66f4ff` | `59c512ad86f7741f0d09de9b` |
| `QuestTpl.THE_PUNISHER_PART_2` | `59c50c8886f7745fed3193bf` | `59c50a9e86f7745fef66f4ff` |
| `QuestTpl.THE_PUNISHER_PART_3` | `59c512ad86f7741f0d09de9b` | `59c50c8886f7745fed3193bf` |
| `QuestTpl.SEW_IT_GOOD_PART_2` | `5ae4495c86f7744e87761355` | `5ae4497b86f7744cf402ed00` |
| `QuestTpl.SEW_IT_GOOD_PART_3` | `5ae4496986f774459e77beb6` | `5ae4495c86f7744e87761355` |
| `QuestTpl.SEW_IT_GOOD_PART_4` | `5ae4497b86f7744cf402ed00` | `5ae4496986f774459e77beb6` |
| `QuestTpl.THE_TARKOV_SHOOTER_PART_6` | `5bc4836986f7740c0152911c` | `5bc4856986f77454c317bea7` |
| `QuestTpl.THE_TARKOV_SHOOTER_PART_7` | `5bc4856986f77454c317bea7` | `5bc4893c86f774626f5ebf3e` |
| `ItemTpl.STOCK_AR15_COLT_A2_BUFFER_TUBE` | `5a33ca0fc4a282000d72292f` | `68a63c5ce1fb670852024661` |

5.0 also dropped 81 of the 558 quests from 4.1. Use `templateTable.Quests.TryGetValue` when you change one of SPT's quests.

## 5. Item categories

777 items have a new parent. Helmets and hats, for example, moved from `HEADWEAR` to the new `HELMET` and `HAT` categories below it. A direct check on `Parent` no longer finds them, `IsOfBaseclass` does:

```diff
- if (item.Parent == BaseClasses.HEADWEAR)
+ if (itemHelper.IsOfBaseclass(item.Id, BaseClasses.HEADWEAR))
```

Quest items and dogtags left their old category altogether. Check for `BaseClasses.QUEST_ITEM` and `BaseClasses.DOGTAGS`.

## 6. Quests and maps from your own files

Quests and maps have more required properties. If your JSON leaves one out, loading it throws an error that names the missing ones. In C# you get compiler error `CS9035`.

Quests written for 4.1 are often missing these five:

```json
"status": 0,
"progressSource": "eft",
"rankingModes": [],
"gameModes": [],
"arenaLocations": []
```

`QuestName` and `KeyQuest` are gone from the `Quest` class. Quests also need all their message texts, such as `startedMessageText` and `declinePlayerMessage`.

For a custom map, start from the `base.json` of a 5.0 map. `LocationBase` has more than 60 required properties now.

SPT's own 4.1 items, traders, hideout recipes, profile editions and bots load on 5.0 as they are. Files you based on them should load too.

## 7. Quest text

SPT's quests now carry their own text in `Localization`, and the game uses it over the global locale. To change the text of one, change it there:

```csharp
var quest = templateTable.Quests["5936d90786f7742b1420ba5b"];
quest.Localization["en"][$"{quest.Id} description"] = "New text";
```

Custom quests can keep their text in the global locale, where `CustomQuestService` puts it.

## 8. Item locations

`Item.Location` was an `object`. It is an `ItemLocationOrIndex` now, which holds a grid position or the index of a cartridge stack. Wrap what you assign, and read it through `Value`:

```diff
- item.Location = new ItemLocation { X = 1, Y = 2, R = ItemRotation.Horizontal };
+ item.Location = new ItemLocationOrIndex(new ItemLocation { X = 1, Y = 2, R = ItemRotation.Horizontal });

- if (item.Location is ItemLocation location)
+ if (item.Location?.Value is ItemLocation location)
```

`item.GetParsedLocation()` still returns the grid position.

`ItemLocationOrIndex` is a C# 15 union. With the .NET 11 SDK and `<LangVersion>15</LangVersion>` in your project, the two old lines compile as they are. The same goes for `CustomizationProperties.Prefab`. `StringOrInt` takes one value now, so `new StringOrInt("text", null)` becomes `new StringOrInt("text")`.

## 9. Bots

The bot types `usec` and `bear` are gone. PMC gear, loot and appearance are in `pmcusec` and `pmcbear`:

```diff
- var usec = botTable.Types["usec"];
+ var usec = botTable.Types[Roles.PmcUsec];
```

`Roles` is in `SPTarkov.Server.Core.Constants`. Rename files and config keys that use the old names as well.

## 10. New maps and more loot

5.0 adds the locations `icebreaker`, `laboratory_dark`, `laboratory_event`, `factory_event`, `sandbox_start` and `lighthouse2`, and gives `terminal` its own loot. If your mod keeps settings per map, use `TryGetValue` and give maps without settings a default.

The loose loot data comes from the current game and places 2 to 6 times as many items as 4.1, depending on the map. Lower your multipliers if your mod raises loose loot.

## 11. Moved and removed

### Quest helpers

`QuestHelper` was split up. The methods keep their names unless noted:

| Method | Now in |
|---|---|
| `DoesPlayerLevelFulfilCondition`, `PlayerLevelFulfillsQuestRequirement`, `TraderLoyaltyLevelRequirementCheck`, `TraderStandingRequirementCheck` | `QuestAvailabilityHelper` |
| `ShowEventQuestToPlayer`, `QuestIsForOtherSide`, `QuestIsProfileBlacklisted`, `QuestIsProfileWhitelisted` | `QuestAvailabilityHelper` |
| `GetQuestNameFromLocale`, `GetQuestLocaleIdFromDb`, `GetMailItemRedeemTimeHoursForProfile` | `QuestMessageHelper` |
| `GetMessageIdForQuestStart`, which takes the quest now | `QuestMessageHelper` |
| `IncrementSoldToTraderCounters` | `SellToTraderQuestHelper` |

### Configs and features

| 4.1 | 5.0 |
|---|---|
| `RagfairConfig.TieredFlea` | Gone. The level comes from `RagfairLevelToTrade` on each item |
| `PmcConfig.CustomPmcWaves`, `PmcConfig.RemoveExistingPmcWaves` and `PmcWaveGenerator` | Gone. Change `BossLocationSpawn` on the map |
| `LocationConfig.ScavRaidTimeSettings` and `RaidTimeAdjustmentService` | Gone. Scav raids run their full length |
| `LocationConfig.ReserveRaiderSpawnChanceOverrides` | Gone. Change `BossLocationSpawn` on the map |
| `InRaidConfig.PlayerScavHostileChancePercent` | Gone |
| Event methods on `SeasonalEventService` | Most are in `SeasonalEventEffects` |
| `SeasonalEventType.NewYears` and `SeasonalEventType.AprilFools` | Gone |

### Changed types

| Member | 4.1 | 5.0 |
|---|---|---|
| `QuestStatus.StartTime`, `QuestStatus.AvailableAfter` | `double` | `long` |
| `TraderInfo.SalesSum`, `TraderInfo.NextResupply` | `double` | `long` |
| `TaskConditionCounter.Value` | `double` | `int` |
| `Production.ProductionTime` | `double` | `int` |
| `Quest.Status` | `int` | `QuestStatusEnum` |
| `IChatMessageHandler.Process` | `void` | `ValueTask` |

Return `ValueTask.CompletedTask` from `Process` if your chat reply has nothing to wait for.

### Routes

- `/client/quest/list` and `/client/items/prices/` are streamed now. A route that edits their output gets an empty string. [Changes since 4.1.3](/modding/SPT_41_Modding/Server_413_Changes#the-largest-routes-are-streamed-instead-of-returning-a-string) shows what to do instead.
- `/raid/profile/scavsave`, `/singleplayer/scav/traitorscavhostile`, `/singleplayer/settings/bot/limit/`, `/singleplayer/settings/bot/maxCap` and `/singleplayer/settings/getRaidTime` are gone.

## 12. Bundles

Rebuild the AssetBundles your mod ships with Unity `6000.5.7f1`. [Porting client mods](/modding/SPT_50_Modding/Porting_Client_Mods_41_to_50#h-8-unity-6) has a link to a Unity project set up for that version.

## 13. Test

1. Start the server and check that it lists your mod without errors.
2. Look at your items, traders and quests in game. Wrong sizes and missing icons only show there.
3. Play a raid on an old map and on a new one.

# See also
[SPT 5.0 Modding](/modding/SPT_50_Modding)
[Porting client mods from 4.1](/modding/SPT_50_Modding/Porting_Client_Mods_41_to_50)
