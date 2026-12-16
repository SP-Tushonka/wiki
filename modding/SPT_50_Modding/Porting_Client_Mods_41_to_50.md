---
title: Porting Client Mods from SPT 4.1 to 5.0
description: A checklist for moving a BepInEx 5 client mod to SPT 5.0
published: true
date: 2026-12-16T00:00:00.000Z
tags: modding
editor: markdown
dateCreated: 2026-12-07T00:00:00.000Z
---

> This page applies to porting from SPT version `4.1` to `5.0`
{.is-info}

A 4.1 client mod does not load on 5.0 without changes. The game moved from Mono to IL2CPP and BepInEx moved from 5 to 6. You can keep most of your mod's logic, but the code around it changes. Work through the sections below in order, then read [Working with IL2CPP](/modding/SPT_50_Modding/Working_With_IL2CPP) for the details behind each step.

Server mods need far less. [Porting server mods](/modding/SPT_50_Modding/Porting_Server_Mods_41_to_50) covers those.

## 1. The project

- Change the target framework to `net10.0`. If your `.csproj` is the old non-SDK style, convert it to an SDK style project first.
- Remove every reference to files from a 4.1 install. That covers `Assembly-CSharp.dll`, the `UnityEngine.*` dlls, `0Harmony.dll`, `BepInEx.dll` and the `spt-*.dll` modules.
- Add the SPT 5.0 packages from [NuGet packages](/modding/NuGet_Packages). They also bring [warnings](/modding/NuGet_Packages#warnings-in-your-ide) for most of the mistakes below.
- Drop any Newtonsoft.Json reference that pointed at the game's copy. Use `System.Text.Json`, which comes with .NET 10, or ship your own Newtonsoft.Json package.

## 2. The plugin class

| 4.1 | 5.0 |
|---|---|
| `using BepInEx;` | `using BepInEx;` and `using BepInEx.Unity.IL2CPP;` |
| `class Plugin : BaseUnityPlugin` | `class Plugin : BasePlugin` |
| `void Awake()` | `public override void Load()` |
| `Logger.LogInfo(...)` | `Log.LogInfo(...)` |
| `Info.Metadata.Version` | `MetadataHelper.GetMetadata(this).Version` |
| `Update`, `OnGUI` and coroutines on the plugin | Move them to a `MonoBehaviour` and add it with `AddComponent<T>()` |
| `Chainloader.PluginInfos` | `IL2CPPChainloader.Instance.Plugins` |
| `Chainloader.DependencyErrors` | `IL2CPPChainloader.Instance.DependencyErrors` |
| `Config.Bind(...)` | Unchanged |

Every `MonoBehaviour` of yours needs a public constructor that takes an `IntPtr`:

```csharp
public class MyComponent : MonoBehaviour
{
    public MyComponent(IntPtr pointer) : base(pointer)
    {
    }
}
```

To check if another mod is installed, use `IL2CPPChainloader.Instance` where you used `Chainloader`:

```diff
- using BepInEx.Bootstrap;
+ using BepInEx.Unity.IL2CPP;

- if (Chainloader.PluginInfos.TryGetValue("com.other.mod", out var otherMod))
+ if (IL2CPPChainloader.Instance.Plugins.TryGetValue("com.other.mod", out var otherMod))
```

`otherMod.Metadata` works as before. `otherMod.Instance` is an `object` now, so cast it to `BasePlugin` to reach the other mod's `Config`.

## 3. SPT dependencies and namespaces

| 4.1 | 5.0 |
|---|---|
| `[BepInDependency("com.SPT.core")]` | `[BepInDependency("com.sptushonka.core")]` |
| `com.SPT.custom` | `com.sptushonka.custom` |
| `com.SPT.singleplayer` | `com.sptushonka.singleplayer` |
| `com.SPT.debugging` | `com.sptushonka.debugging` |
| `SPT.Reflection.Patching` | `SPTushonka.Reflection.Patching` |
| `SPT.Common.Http` | `SPTushonka.Common.Http` |
| `BepInEx\plugins\spt\spt-*.dll` | `BepInEx\plugins\sptushonka\SPTushonka.*.dll` |

`ModulePatch`, `[PatchPrefix]`, `[PatchPostfix]`, `[PatchFinalizer]`, `[PatchReverse]` and `RequestHandler.GetJson` keep their names. `[PatchTranspiler]` and `[PatchILManipulator]` are gone. Step 6 covers what to use instead.

## 4. Renamed types

BSG changed a lot between `0.16.9.5` and `1.3.5`. Some types and members your mod uses may have a new name or no longer exist.

To find where something went, search the interop `Assembly-CSharp.dll` in ILSpy or dnSpyEx for a method or field you used on it. You can also inspect the object in the running game with [UnityExplorer](/modding/tutorials/UnityExplorer), which shows its class name.

## 5. Reflection and private members

- Private fields, properties and methods of game types are public in the interop. Replace `AccessTools.Field(...).GetValue(...)`, `Traverse` and `FieldRef` calls with direct access.
- Game fields are properties now. `AccessTools.Field(typeof(X), "_foo")` returns null for them. Use `AccessTools.Property` when you still need reflection.
- `typeof(X).GetMethod(...)` and `AccessTools.Method(...)` still work for finding patch targets.

## 6. Patches

- **Transpilers and IL manipulators** need a rewrite, because IL2CPP has no IL to change. The usual replacement is a prefix that returns `false` and reimplements the method, or a pair of patches on the methods it calls.
- **Reverse patches** still call the original without your patches. A transpiler inside one has no game code to change. Use `Il2CppBaseCall.CreateBaseCall` to call a base implementation.
- **Check every target** after porting. The game may never run a patch that worked on Mono (`SPT0001`, `SPT0002`), or run it for other methods too (`SPT0003`). The [patching section](/modding/SPT_50_Modding/Working_With_IL2CPP#patching) explains what to patch instead.
- **Harmony patches** have to use [`ModulePatch`](/modding/SPT_50_Modding/Client_Modding_Guide_50#step-4-a-patch). SPT will disable mods that patch through `[HarmonyPatch]`, `Harmony.PatchAll` or `harmony.Patch` (`SPT0014`). When every mod patches the same way, the code is easier to read and to check with tools.

## 7. Code that touches game objects

- `as` and `is` checks on game types keep working, except for generic collections and arrays. Use `TryCast<T>()` for those.
- Game `List<T>` and `Dictionary<K, V>` are IL2CPP collections. `foreach` and LINQ work on them. Convert your own list with `ToIl2CppList()` before you pass it to a game method.
- Game structs that hold references, such as `MongoID`, can be `null` where they used to be zeroed. Assign them before use.
- Lambdas passed to game methods that take an `Il2CppSystem.Action` may need wrapping in `new Action(...)`.
- `StartCoroutine` takes your iterator as before. Await game tasks with `.AsManaged()`.
- Unity APIs still belong on the main thread. Background threads that touch game objects need `MainThread.AttachToIl2Cpp()`.

## 8. Unity 6

The client moved from Unity 2022.3 to Unity 6 (`6000.5.7f1`). Some Unity APIs are obsolete now, and the compiler warns about those. Others behave differently without a warning, so test what you use. Unity also removes engine methods the game never calls. The interop rebuilds most of them, and your IDE warns about the rest (`SPT0107`).

Rebuild your AssetBundles with Unity `6000.5.7f1`. Bundles built with 2022.3 can fail to load or render wrongly in Unity 6. The `unity6` branch of the [WTT SDK](https://github.com/WelcomeToThursday/WTT-SDK-Public/tree/unity6) is a Unity project set up for that version.

## 9. Test

1. Start the game with the BepInEx console open.
2. Check that your plugin's load message appears and that no patch logged an error or a warning about inlining.
3. Try every feature in a raid as well. A lot of code only runs there.
4. Quit the game and check that it closes. If it hangs, a background thread is most likely still attached to IL2CPP.

# See also
[SPT 5.0 Modding](/modding/SPT_50_Modding)
