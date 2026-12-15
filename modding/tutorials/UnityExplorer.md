---
title: UnityExplorer
description: Inspect and change the running game with UnityExplorer
published: true
date: 2026-12-07T00:00:00.000Z
tags: modding
editor: markdown
dateCreated: 2026-12-07T00:00:00.000Z
---

> This page applies to SPT version `4.1` and `5.0`
{.is-info}

UnityExplorer is an in-game window for browsing scenes, inspecting objects, editing their values, calling their methods and running C# while the game runs. On SPT 5.0 it replaces much of what reading decompiled code did on 4.1, because the game's code can no longer be decompiled.

SPT maintains [its own build of UnityExplorer](https://github.com/SP-Tushonka/UnityExplorerXDX). It finds Escape From Tarkov's types in Object Search, and it has a build for BepInXDX, the BepInEx that SPT 5.0 ships.

UnityExplorer is a development tool. Do not make a released mod depend on it and do not ship it with your mod.

## Installing

1. Download the build for your SPT version from the [latest release](https://github.com/SP-Tushonka/UnityExplorerXDX/releases/latest):

| SPT version | Download |
|---|---|
| 5.0 | [UnityExplorer.BepInXDX.IL2CPP.zip](https://github.com/SP-Tushonka/UnityExplorerXDX/releases/latest/download/UnityExplorer.BepInXDX.IL2CPP.zip) |
| 4.1 | [UnityExplorer.BepInEx5.Mono.zip](https://github.com/SP-Tushonka/UnityExplorerXDX/releases/latest/download/UnityExplorer.BepInEx5.Mono.zip) |

2. Open the zip and copy the `plugins\sinai-dev-UnityExplorer` folder into `[game folder]\BepInEx\plugins\`.
3. Start the game and press <kbd>F7</kbd> to open or close the window.

Other UnityExplorer builds, including the original and the stock BepInEx 6 IL2CPP build, do not run on SPT 5.0.

## Finding objects

The **Object Explorer** panel has two tabs.

- **Scene Explorer** lists every loaded scene and its GameObjects as a tree. `DontDestroyOnLoad` holds objects that live for the whole session, such as the BepInEx manager object that carries plugin components.
- **Object Search** finds objects by type. Pick `UnityObject`, type a class name such as `EFT.Player` and search. Results include subclasses, so searching `EFT.Player` in a raid lists the local player, other players and bots. The `Singleton` search finds classes with a static `Instance`.

**Mouse Inspect** in the Inspector panel picks the object under the cursor. `World` hits objects with a collider, `UI` hits interface elements.

## Inspecting and changing values

Click any result to open it in the **Inspector**.

- A GameObject opens with its Transform and its components. Click a component to inspect it.
- Other objects open in the reflection inspector, which lists their fields, properties and methods. On SPT 5.0 private members show up too, since the interop makes them all public.
- Edit a value and press <kbd>Enter</kbd> or `Apply`. Values do not refresh by themselves unless you tick `Auto-update`.
- You can call methods with arguments you type in.
- Use the filter at the top to shorten a long member list.

Do this before you write a patch. It shows you which field holds a value and what a method does with your arguments.

## C# console

The **C# Console** compiles and runs C# in the game. Game and Unity types are available.

```csharp
var world = Comfort.Common.Singleton<EFT.GameWorld>.Instance;
Log(world.LocationId);
Inspect(world.MainPlayer);
```

`Log` writes to UnityExplorer's log panel, `Inspect` opens an object in the Inspector, and `Copy` and `Paste` share values with the clipboard panel. The `Welcome` dropdown in the console lists every helper. It also lists the scripts you save in `sinai-dev-UnityExplorer\Scripts\`. UnityExplorer runs a script named `startup.cs` when the game starts.

The rules on [Working with IL2CPP](/modding/SPT_50_Modding/Working_With_IL2CPP) apply in the console on SPT 5.0 too. For example, a game task needs `.AsManaged()` before you can await it.

## Hooks

The **Hooks** panel patches a method while the game runs. Use it to check whether a method runs and with what arguments. Enter a class, pick the method and edit the generated source if you need more than logging.

On SPT 5.0 only `Prefix`, `Postfix` and `Finalizer` work. If a hook never runs, the compiler may have inlined the method. [Patching on IL2CPP](/modding/SPT_50_Modding/Working_With_IL2CPP#patching) explains that.

## Freecam

The **Freecam** panel gives you a free flying camera that keeps working with the window closed. It can take over the game's camera or use a separate one.

## Settings

Settings are in the `Options` tab and in `[game folder]\BepInEx\config\com.sinai.unityexplorer.cfg`.

- `UnityExplorer Toggle` changes the <kbd>F7</kbd> key.
- If the window does not appear or breaks during startup, raise `Startup Delay Time` to 5 or 10 seconds.
- If the game stops taking mouse or keyboard input while the window is open, set `Disable EventSystem override` to `true`.
- `World Mouse-Inspect Keybind` and `UI Mouse-Inspect Keybind` start Mouse Inspect from a key, without opening the window first.

A search over every object and an inspector with `Auto-update` on can lower your frame rate. Close the window when you are not using it.

## Reporting problems

Problems with SPT's UnityExplorer build go on its [issue tracker](https://github.com/SP-Tushonka/UnityExplorerXDX/issues). Mention your SPT version and attach `[game folder]\BepInEx\LogOutput.log`.

# See also
[SPT 4.1 Modding](/modding/SPT_41_Modding)
[SPT 5.0 Modding](/modding/SPT_50_Modding)
[Modding Resources](/modding/Modding_Resources)
