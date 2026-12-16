---
title: SPT 5.0 Modding
description: Making client and server mods for SPT 5.0
published: true
date: 2026-12-16T00:00:00.000Z
tags: modding
editor: markdown
dateCreated: 2026-12-07T00:00:00.000Z
---

> This page applies to SPT version `5.0`
{.is-info}

> SPT 5.0 is in Bleeding Edge testing. Packages and APIs can still change between builds.
{.is-warning}

SPT 5.0 runs on the current Escape From Tarkov client, `1.3.5.1.48982`. That client uses IL2CPP on Unity `6000.5.7f1`. The game's code is native code in `GameAssembly.dll`, so there is no `Assembly-CSharp.dll` with readable code anymore. Client mods load through [BepInXDX](https://github.com/SP-Tushonka/BepInXDX), SPT's build of BepInEx 6, and run on .NET 10.

BepInXDX comes with SPT's own build of Il2CppInterop, the library that lets .NET code talk to an IL2CPP game. Together they fix problems specific to this client and bring modding closer to how it worked on Mono. `is` and `as` see an object's real type, game collections work with LINQ, game events are ordinary C# events, game methods accept lambdas and iterators, and assets your mod holds on to are not unloaded under it. Guides written for other IL2CPP games often work around things these builds already handle.

Client mods need the most changes. Server mods work the same way they did on SPT 4.1, but many of the game's items, quests and data types changed.

## Pages

- [NuGet packages](/modding/NuGet_Packages) lists the packages to build client and server mods against, how to set up the SP-Tushonka feed, and the warnings the packages bring to your IDE.
- [Client modding guide](/modding/SPT_50_Modding/Client_Modding_Guide_50) takes you from an empty folder to a working plugin with a patch.
- [Working with IL2CPP](/modding/SPT_50_Modding/Working_With_IL2CPP) covers what changed from Mono and the errors you are likely to meet.
- [Porting client mods from 4.1](/modding/SPT_50_Modding/Porting_Client_Mods_41_to_50) is a checklist for moving an existing client mod over.
- [Porting server mods from 4.1](/modding/SPT_50_Modding/Porting_Server_Mods_41_to_50) lists what changed for server mods and how to fix it.
- [UnityExplorer](/modding/tutorials/UnityExplorer) shows how to inspect the running game, which replaces much of what dnSpy did on 4.1.
- [Reading the game's native code](/modding/SPT_50_Modding/Reading_Native_Code) names the game's functions in IDA or Ghidra, and covers reading them yourself or with an AI assistant through MCP.

## What changed for client mods

| | SPT 4.1 | SPT 5.0 |
|---|---|---|
| Game runtime | Mono | IL2CPP |
| Mod runtime | Mono (.NET Framework) | .NET 10 (CoreCLR) |
| Mod loader | BepInEx 5 | BepInXDX (BepInEx 6) |
| Plugin base class | `BaseUnityPlugin` | `BasePlugin` |
| Game assemblies | Real code you can decompile | Generated interop wrappers in `BepInEx\interop` |
| SPT modules | `spt-*.dll` in `BepInEx\plugins\spt` | `SPTushonka.*.dll` in `BepInEx\plugins\sptushonka` |
| Patch types | Prefix, postfix, finalizer, reverse and transpiler | Prefix, postfix, finalizer and reverse |

## What did not change

- Mods are still C# and still use Harmony.
- `Config.Bind` works as before, and settings show up in the Configuration Manager (<kbd>F1</kbd> by default).
- Server mods keep their namespaces, load order, routers and config injection.
- Plugins go in `[game folder]\BepInEx\plugins`, server mods in `[game folder]\SPT_Runtime\user\mods`.

## Getting help

Ask in the mod development channels on the [SPT Discord server](https://discord.sp-tushonka.com/). Problems with BepInXDX itself go on its [issue tracker](https://github.com/SP-Tushonka/BepInXDX/issues).

# See also
[Modding Resources](/modding/Modding_Resources)
