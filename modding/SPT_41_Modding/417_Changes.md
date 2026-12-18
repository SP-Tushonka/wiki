---
title: Mod Changes - 4.1.6 to 4.1.7
description: What might break for client and server mods between SPT 4.1.6 and 4.1.7, and how to fix it.
published: true
date: 2026-12-18T00:00:00.000Z
tags: modding, migration
editor: markdown
dateCreated: 2026-12-18T00:00:00.000Z
---

> This page applies to SPT version `4.1`
{.is-info}

> If your mod adds traders, quests, clothing or web pages, read those sections first.
{.is-warning}

A list of changes from 4.1.6 to 4.1.7 that can break a mod. Most of them concern server mods. The game assembly is the same file as on 4.1.6, so client mods keep their class and field names.

## Flea prices

The server now uses the flea price your mod sets as it is, through `CustomItemService` or in `templateTable.Prices`. On 4.1.6 it added a price based on the handbook on top, so your items cost less on 4.1.7. Raise your price if you want the old one back.

If a trader pays more for the item than your flea price, the server raises the flea price to that amount.

## Traders, quests and clothing have to exist at startup

Once the `IOnLoad` classes of all mods have run, the server compares each profile with the database. It takes out everything the database doesn't have and stores it in the profile under `disabledModdedContent`. That covers items, traders, quests, clothing, builds, crafts, achievements, mastering, insurance and flea offers. The content goes back into the profile on the first start that has the mod again. Modded items on the scav are the exception, the server deletes those. Players get a mail that lists what went out and what came back.

If your mod adds a trader, quest or clothing later than that, players lose their progress with it on each start. Examples are content you add from `IOnUpdate`, from a route or from a task you don't await. Add it from an `IOnLoad` and await the work.

The config options `removeModItemsFromProfile` and `removeInvalidTradersFromProfile` are gone. `purgeDisabledModdedContent` in `core.json` replaces both and deletes the stored content. The two C# properties still exist but do nothing.

The server doesn't look at data your own mod keeps in the profile. If that data can hold items or quests from other mods, you can store and restore those entries the same way. Derive a class from `AbstractDisabledModdedContentHandler` and mark it `[Injectable]`.

## Quest files

### Reward items follow the findInRaid flag

The server used to mark all reward items as found in raid. It now leaves the mark off when the reward says `"findInRaid": false`. Set the flag to `true` or remove it if your reward should count as found in raid.

### Trader standing keeps its decimals

The server used to round the standing a quest asks for to a whole number. A quest that needs 0.25 standing was open to everyone with 0 or more.

| Start condition | Player has | 4.1.6 | 4.1.7 |
| --- | --- | --- | --- |
| `TraderStanding` `>=` `0.25` | 0.1 | open | locked |

Check that players can reach the values in your quests.

## Web pages

### Visitors have to sign in

On 4.1.6 anyone who could reach the server could open a mod page without `[Authorize]`. On 4.1.7 your page asks for a sign-in unless you say otherwise. You won't see this while testing, because the server signs you in by itself when you open the page on the same PC.

Add `[AllowAnonymous]` to a page that should stay public.

```razor
@page "/my-mod/leaderboard"
@using Microsoft.AspNetCore.Authorization
@attribute [AllowAnonymous]
```

Controllers and other endpoints keep their own rules.

### One bad route turns off all pages of your mod

The server now checks the `@page` routes of each mod. An invalid route, an unknown constraint or a route that another page already uses gives this error, and the server loads none of your pages.

```
SIC pages from mod <name> were not loaded because of a bad page route.
```

### The layout has a navigation bar

`BaseMudBlazorLayout` shows a 72 pixel wide navigation bar on the left instead of the home button. On windows up to 640 pixels wide, the bar sits at the bottom. Check elements that you pin to the left or bottom edge. Pages without a `@layout` line look the same as before.

### SIC components

We rebuilt the SIC pages and renamed or removed many of their components and models. The preset methods of `ConfigEditorService` changed too. `IModBlazorMetadata`, `IConfigEditorConfigProvider` and `ConfigEditorConfigRegistration` work as before.

## Quests and bot templates share data with the database

The server used to make a full copy of each quest it sends and of the template of each bot it generates. Those copies took a lot of memory. The server now copies only the parts it changes itself, and we made this change because of the memory it saves.

Two places now hand you database objects. A change you make there stays until the server restarts and affects all players.

| Where | Still a copy | Shared with the database |
| --- | --- | --- |
| `GetClientQuests` on `QuestHelper` and `QuestController` | The quest and its `Rewards` dictionary | Conditions, reward lists and everything else inside the quest |
| `botJsonTemplate` in `BotGenerator.GenerateBot` | Inventory, chances, appearance and item generation | `BotDifficulty`, `BotExperience`, `FirstNames`, `LastNames`, `BotHealth` and `BotSkills` |

If your patch changes one of the shared parts, copy that part first.

```csharp
botJsonTemplate.BotHealth = cloner.Clone(botJsonTemplate.BotHealth);
```

## Skill points also raise linked skills

`ProfileHelper.AddSkillPointsToPlayer` now raises the skills that grow with the one you add to.

| You add 10 points to | The server also adds |
| --- | --- |
| Strength or Endurance | 2.5 Health |
| Attention, Intellect or Perception | 2 Charisma |
| Crafting | 0.66 Intellect and 0.13 Charisma |

Remove your own call for the linked skill if you have one. Otherwise the player gets those points twice.

## GenerateDialogueList needs a rebuild

`DialogueController.GenerateDialogueList` has two new optional parameters. Your code compiles as it is, but a mod built against 4.1.6 throws a `MissingMethodException` when it calls the method. Rebuild it with the 4.1.7 packages.

```diff
- GenerateDialogueList(MongoId sessionId)
+ GenerateDialogueList(MongoId sessionId, int offset = 0, int? limit = null)
```

## Patches and reflection

### CreateAssorts has a second overload

`FenceService.CreateAssorts` now exists twice. A lookup by name alone throws an ambiguous match, so pass the parameter types. The version with three parameters runs for all of Fence's offers.

```diff
- AccessTools.Method(typeof(FenceService), "CreateAssorts")
+ AccessTools.Method(typeof(FenceService), "CreateAssorts", [typeof(GenerationAssortValues), typeof(int), typeof(TraderAssort)])
```

### Methods that became public

`InventoryHelper.GetStashSlotMap`, `InventoryHelper.GetSortingTableSlotMap` and `RagfairOfferService.UnstackOfferItems` are public now. `GetMethod` with only `BindingFlags.NonPublic` returns `null` for them. `AccessTools.Method` still finds them.

### Methods the server no longer calls

A patch on one of these still applies but never runs.

| Method | Replaced by |
| --- | --- |
| `ProfileExtensions.UnlockHideoutWallInProfile` | `HideoutHelper.StartHideoutWall` |
| `ProfileFixerService.CheckForAndRemoveInvalidTraders` | `DisabledModdedContentService` |
| `ProfileValidatorHelper.CheckForOrphanedModdedData` | `DisabledModdedContentService` |

## Client mods

- `BundleManager.GetBundleFilePath` returns a full path. It used to be relative to the game folder.
- `FakeCertificateHandler.ValidateCertificate` is public. A class that overrides it has to use `public override` too.

## Smaller changes

- Players now see the text you pass to `HttpResponseUtil.AppendErrorToOutput`. If you left out the error code, the client used to reload the profile without showing your text.
- When a quest fails, the server removes the quest items it asked for, unless another running quest needs them.
- The `itemTypeLimits` for Fence in `trader.json` work now. If your mod sets them, Fence offers fewer items of those types than before.
- The server reads the visitor's address from `X-Forwarded-For` only if the proxy runs on the same PC or is listed under `trustedProxies` in `http.json`.
- We no longer publish the `SPTushonka.Server.Assets` package.

# See also

[SPT 4.1 Modding](/modding/SPT_41_Modding)
[Mod web pages](/modding/SPT_41_Modding/server/Mod_Web_Pages)
