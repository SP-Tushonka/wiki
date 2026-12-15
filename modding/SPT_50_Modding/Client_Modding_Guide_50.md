---
title: Client Modding Guide for SPT 5.0
description: From an empty folder to a working SPT 5.0 client plugin
published: true
date: 2026-12-15T00:00:00.000Z
tags: modding
editor: markdown
dateCreated: 2026-12-07T00:00:00.000Z
---

> This page applies to SPT version `5.0`
{.is-info}

This guide builds a small plugin with a raid timer. It shows a message when a raid starts, then tells you every five minutes how long you have been in it. It assumes you know C#. If you are new to it, start with the [Microsoft C# tutorials](https://learn.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/tutorials/).

If you are moving an existing 4.1 mod over, read [Porting client mods from 4.1](/modding/SPT_50_Modding/Porting_Client_Mods_41_to_50) after this page.

## Step 0: Tools

- The [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0).
- An IDE that supports .NET 10, such as [Visual Studio 2026](https://visualstudio.microsoft.com/) or [JetBrains Rider](https://www.jetbrains.com/rider/).
- [ILSpy](https://github.com/icsharpcode/ILSpy/releases/latest) or [dnSpyEx](https://github.com/dnSpyEx/dnSpy/releases/latest), to browse the game's types.

## Step 1: Development install

1. Make a separate SPT 5.0 install for development by following the [Bleeding Edge install instructions](/SPT_50/bleeding-edge-install-instructions). Do not develop on the install you play on.
2. Start the game once and let it reach the main menu. On the first launch BepInEx generates the interop assemblies in `[game folder]\BepInEx\interop`, which takes a few minutes. It does this again after every client or BepInXDX update.
3. Open `[game folder]\BepInEx\config\BepInEx.cfg` and set `Enabled = true` under `[Logging.Console]`. A console window then opens with the game and shows every log line.
4. Install [UnityExplorer](/modding/tutorials/UnityExplorer). You will use it to look at the running game.

## Step 2: Create the project

1. Create a class library:
   ```
   dotnet new classlib -n MyMod -f net10.0
   ```
2. Add the `nuget.config` and the SPT 5.0 package references from the [NuGet packages](/modding/NuGet_Packages) page.
3. Delete the generated `Class1.cs`.

Your IDE now shows [warnings for IL2CPP mistakes](/modding/NuGet_Packages#warnings-in-your-ide). Their codes start with `SPT`. Click a code to open the explanation.

## Step 3: The plugin class

```csharp
using BepInEx;
using BepInEx.Configuration;
using BepInEx.Logging;
using BepInEx.Unity.IL2CPP;

namespace MyMod;

[BepInPlugin("com.yourname.mymod", "My Mod", "1.0.0")]
[BepInDependency("com.sptushonka.core")]
public class Plugin : BasePlugin
{
    internal static ManualLogSource LogSource;
    internal static ConfigEntry<int> Interval;

    public override void Load()
    {
        LogSource = Log;
        Interval = Config.Bind("Raid timer", "Minutes between messages", 5, "How often the timer tells you how long you have been in the raid");

        new RaidStartPatch().Enable();

        LogSource.LogInfo("My Mod loaded");
    }
}
```

- `BasePlugin` replaces BepInEx 5's `BaseUnityPlugin`. It is not a Unity component, so it has no `Update`. `Load` runs once when BepInEx loads the plugin.
- `Config.Bind` creates a setting. BepInEx saves it in `BepInEx\config\com.yourname.mymod.cfg`, and players can change it in the mod settings in the game.
- The dependency on `com.sptushonka.core` makes your plugin load after SPT's core module. That module also installs the main thread dispatcher, which makes `await` resume on Unity's main thread.
- Give your plugin a GUID nobody else uses. Reverse domain style with your own name works well.

## Step 4: A patch

SPT's `ModulePatch` wraps Harmony. You name the method to patch and mark your static patch methods with `[PatchPrefix]`, `[PatchPostfix]`, `[PatchFinalizer]` or `[PatchReverse]`. Always patch this way. SPT will disable mods that use Harmony directly.

This patch runs when a raid starts. It shows a message and starts the timer from the next step.

```csharp
using System.Reflection;
using EFT;
using EFT.Communications;
using HarmonyLib;
using SPTushonka.Reflection.Patching;

namespace MyMod;

public class RaidStartPatch : ModulePatch
{
    protected override MethodBase GetTargetMethod()
    {
        return AccessTools.Method(typeof(GameWorld), nameof(GameWorld.OnGameStarted));
    }

    [PatchPostfix]
    public static void Postfix(GameWorld __instance)
    {
        Plugin.LogSource.LogInfo($"Raid started on {__instance.LocationId}");
        NotificationManager.DisplayMessageNotification("Raid timer started");
        __instance.gameObject.AddComponent<RaidTimer>();
    }
}
```

`Enable()` throws a `PatchException` when the target method does not exist or the patch fails to apply. Wrap each call in a `try` and `catch` if the rest of your mod should keep working without that patch.

Harmony's injected arguments work as usual. `__instance`, `__result`, `__state`, `__runOriginal` and the names of the original parameters all work. A prefix that returns `false` skips the original.

There are no transpilers on IL2CPP, because a game method has no IL to rewrite. Some patches never run, and others also run for methods you did not patch. Your IDE warns about both, and [Working with IL2CPP](/modding/SPT_50_Modding/Working_With_IL2CPP#patching) explains what to patch instead.

## Step 5: A component

Anything that needs to run every frame goes in a `MonoBehaviour`:

```csharp
using System;
using EFT.Communications;
using UnityEngine;

namespace MyMod;

public class RaidTimer : MonoBehaviour
{
    public RaidTimer(IntPtr pointer) : base(pointer)
    {
    }

    private float _elapsed;
    private float _sinceMessage;

    private void Update()
    {
        _elapsed += Time.deltaTime;
        _sinceMessage += Time.deltaTime;

        if (_sinceMessage < Plugin.Interval.Value * 60f)
        {
            return;
        }

        _sinceMessage = 0f;
        NotificationManager.DisplayMessageNotification($"Raid time: {_elapsed / 60f:0} min");
    }

    private void OnDestroy()
    {
        Plugin.LogSource.LogInfo($"The raid lasted {_elapsed / 60f:0.0} minutes");
    }
}
```

Every class that derives from a game or Unity type needs the `IntPtr` constructor. The game creates the native object and hands your class a pointer to it.

## Step 6: How the parts connect

Nothing in your dll starts by itself. BepInEx only calls `Load`, and everything else has to start from there.

1. `Load` enables the patch.
2. A raid starts. The game calls `GameWorld.OnGameStarted`, and your postfix runs right after it.
3. The postfix adds a `RaidTimer` to the game world. Unity now calls its `Update` every frame.
4. `Update` counts the time and shows the message.
5. The raid ends. The game destroys the game world and your timer with it, so the next raid starts with a new one.

Where you register something decides how long it runs:

| What | How to register it | How long it runs |
|---|---|---|
| A patch | `new RaidStartPatch().Enable()` in `Load` | Until the game closes or you call `Disable()` on it |
| A component for one raid | `__instance.gameObject.AddComponent<RaidTimer>()` in the raid start patch | Until the raid ends |
| A component that always runs | `AddComponent<MyComponent>()` in `Load` | Until the game closes |

You don't have to register the component class with IL2CPP. That happens the first time you add it. A class that game code creates first, for example from a prefab or from JSON, needs [one extra line](/modding/SPT_50_Modding/Working_With_IL2CPP#your-own-classes) in `Load`.

## Step 7: Build and deploy

Copy `MyMod.dll` to `[game folder]\BepInEx\plugins\MyMod\`. Copy `MyMod.pdb` next to it as well. With the pdb your exceptions show file names and line numbers.

To copy on every build, add this to the `.csproj` and set `GameDir` to your development install:

```xml
<PropertyGroup>
  <GameDir>C:\Games\SPT-5.0-BE</GameDir>
</PropertyGroup>

<Target Name="CopyToGame" AfterTargets="Build" Condition="'$(GameDir)' != ''">
  <Copy SourceFiles="$(TargetPath);$(TargetDir)$(TargetName).pdb" DestinationFolder="$(GameDir)\BepInEx\plugins\$(TargetName)" />
</Target>
```

Close the game before building. A running game locks the dll.

Release your mod as a zip that unpacks over the game folder, with the dll at `BepInEx\plugins\MyMod\MyMod.dll`.

Start a raid to try it. Set the interval to 1 minute while you test.

## Step 8: Logs

| File | What is in it |
|---|---|
| `[game folder]\BepInEx\LogOutput.log` | Everything BepInEx and the plugins log, plus Unity's own log lines |
| `[game folder]\tushonka.log` | The loader and preloader. Read this when the game closes before the BepInEx log exists |
| `[game folder]\tushonka.fault.<pid>.log` | A native crash report, written when the game crashes outside managed code |
| `[game folder]\Logs\` | The game's own logs, one folder per launch |

SPT's modules log a line such as `[Message:SPTushonka] Core: 12 patch(es) applied` after enabling their patches. When a client update renames something, that line names the patches that did not apply. Call `ModulePatch.Summarise("My Mod")` at the end of your `Load` to get the same line for your own patches.

## Reading the game's code

There is no game code to decompile on 5.0, but you still have several ways to find what to patch.

- **Interop assemblies.** Open `[game folder]\BepInEx\interop\Assembly-CSharp.dll` in ILSpy or dnSpyEx. Every type, field, property and method is there with its real name and signature, but the method bodies are only calls into IL2CPP. Every member is public, private ones included. The `[CallerCount]` attribute on a method tells you how many places in the game call it directly.
- **UnityExplorer.** Inspect live objects, read and change their fields, and call their methods while the game runs. See [UnityExplorer](/modding/tutorials/UnityExplorer).
- **The SPT 4.1 client.** Decompile `EscapeFromTarkov_Data\Managed\Assembly-CSharp.dll` from an SPT 4.1 install to see how a system worked in client `0.16.9.5`. Some of that code is still the same, but BSG changed other areas a lot. Use it as a starting point and confirm what you find on 5.0.
- **Native code.** For the exact behaviour of a method in this build, read it in IDA or Ghidra, yourself or with an AI assistant. [Reading the game's native code](/modding/SPT_50_Modding/Reading_Native_Code) walks through it.

## Next steps

- [Working with IL2CPP](/modding/SPT_50_Modding/Working_With_IL2CPP) for collections, casting, delegates, tasks, threads and the errors you are likely to hit.
- [UnityExplorer](/modding/tutorials/UnityExplorer) for finding things in the running game.

# See also
[SPT 5.0 Modding](/modding/SPT_50_Modding)
