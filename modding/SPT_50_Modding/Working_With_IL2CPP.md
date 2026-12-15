---
title: Working with IL2CPP
description: What behaves differently for SPT 5.0 client mods, and the errors you are likely to meet
published: true
date: 2026-12-15T00:00:00.000Z
tags: modding
editor: markdown
dateCreated: 2026-12-07T00:00:00.000Z
---

> This page applies to SPT version `5.0`
{.is-info}

On SPT 4.1 your mod and the game shared one Mono runtime, so a game object was an ordinary C# object. On SPT 5.0 the game runs in IL2CPP and your mod runs in .NET 10 next to it. Every game object you touch is an interop wrapper, a small C# object that holds a pointer to the native object and turns your calls into IL2CPP calls. Most code reads the same as before. This page covers the code that has to change.

Your IDE marks most of the mistakes on this page while you type. The number in brackets behind a mistake, such as `SPT0101`, is the warning you get for it. [Warnings in your IDE](/modding/NuGet_Packages#warnings-in-your-ide) explains where they come from.

The helpers on this page live in `SPTushonka.Reflection.Il2Cpp`, which comes with the `SPTushonka.Modules` package.

## Visibility

- Every member of a game type is public in the interop, private fields and methods included. Use them without `AccessTools.Field` or `Traverse`.
- Game fields are properties in your mod. You can read and write them, but you can't pass one by `ref`. Reflection that looks for a field finds nothing (`SPT0008`).

## Casting

The wrapper you get has the object's own class. A method declared to return `Player` hands you a `LocalPlayer` wrapper when the object is the local player, so `is`, `as` and casts work as they did on Mono.

```csharp
if (player is LocalPlayer localPlayer) { }
```

C# casts fail in two cases:

- Generic game classes and arrays, such as a `List<Player>` stored in a field typed `Il2CppSystem.Object` (`SPT0101`). Use `TryCast<T>()`, which checks the real IL2CPP class. It returns null when the object is not a `T`. `Cast<T>()` throws instead.
- Structs and enums the game hands you as an interface such as `Il2CppSystem.IComparable` (`SPT0102`). Use `TryUnbox`:

```csharp
if (value.TryUnbox<EPlayerSide>(out var side)) { }
```

Guides written for other IL2CPP games use `TryCast` everywhere. On SPT you only need it for generic classes and arrays.

## Strings, arrays and collections

- `string` converts both ways on its own when you call game methods.
- Game arrays are `Il2CppReferenceArray<T>` for objects, `Il2CppStructArray<T>` for primitives and enums, and `Il2CppStringArray` for strings. You can assign a C# array to them. They support indexing, `Length` and `foreach`.
- Game collections are `Il2CppSystem.Collections.Generic.List<T>`, `Dictionary<TKey, TValue>` and so on. They also implement .NET's `IEnumerable<T>`, `IList<T>` and related interfaces, so `foreach` and LINQ work on them.

```csharp
var bots = gameWorld.AllAlivePlayersList.Where(player => player.IsAI).ToList();
```

Every element still comes through an IL2CPP call. When you walk the same collection many times, copy it once. `ToIl2CppList` goes the other way and turns your .NET collection into one for the game.

```csharp
using SPTushonka.Reflection.Il2Cpp;

List<Player> players = gameWorld.AllAlivePlayersList.ToManagedList();
Il2CppSystem.Collections.Generic.List<string> ids = myIds.ToIl2CppList();
```

`ToManagedDictionary` and `ToIl2CppDictionary` do the same for dictionaries. `ToManaged` and `ToIl2Cpp` convert `DateTime`, `TimeSpan` and their nullable forms.

A game list, dictionary or other generic game class only takes types the game knows. `List<string[]>` and `Singleton<MySettings>` compile and then throw (`SPT0106`).

| Your type | Use instead |
|---|---|
| `string[]`, `int[]`, `Player[]` | `Il2CppStringArray`, `Il2CppStructArray<int>`, `Il2CppReferenceArray<Player>` |
| .NET's `List<T>` and `Dictionary<TKey, TValue>` | The versions in `Il2CppSystem.Collections.Generic` |
| A class of your own | The same class derived from `Il2CppSystem.Object`, with the constructor from [your own classes](#your-own-classes) |
| An enum of your own | `int`, or call `EnumInjector.RegisterEnumInIl2Cpp<T>()` first |

## Value types

Simple structs such as `Vector3`, `Quaternion` and `Color` are real structs and behave as you expect.

Game structs that contain references, such as `MongoID` and `DamageInfo`, are classes in the interop. Their `default` is null, and so is a field of that type nobody assigned (`SPT0103`, `SPT0104`). On Mono both were a zeroed struct. Assign these fields before you use them, or your code throws a `NullReferenceException`.

`System.Text.Json` can't handle these types on its own. Add a converter for them to your `JsonSerializerOptions` (`SPT0105`).

## Delegates and events

Game delegates are `Il2CppSystem.Action`, `Il2CppSystem.Func<T>` and friends. A .NET delegate converts to them on its own. A lambda has no type yet, so wrap it first.

```csharp
Il2CppSystem.Action callback = new Action(() => Plugin.LogSource.LogInfo("Done"));
```

Instance methods of game types also take a lambda directly. Game events work like any C# event.

```csharp
firearmController.OnShot += OnShot;
firearmController.OnShot -= OnShot;
```

To remove a lambda again, keep it in a variable and use that same variable for `+=` and `-=`.

## Tasks and coroutines

The game's async methods return `Il2CppSystem.Threading.Tasks.Task`, which C# can't `await`. Convert the task with `AsManaged`. A `Task<T>` gives you its result.

```csharp
using SPTushonka.Reflection.Il2Cpp;

await gameTask.AsManaged();
var result = await gameTaskWithResult.AsManaged();
```

`ToIl2Cpp()` goes the other way and turns your `Task` into a game task. Use it when a prefix replaces an async game method.

```csharp
[PatchPrefix]
public static bool Prefix(ref Il2CppSystem.Threading.Tasks.Task __result)
{
    __result = MyReplacementAsync().ToIl2Cpp();
    return false;
}
```

`StartCoroutine` takes your iterator directly.

```csharp
StartCoroutine(MyRoutine());
```

## Threads

Unity APIs and almost every game method must run on the main thread, as on 4.1 (`SPT0202`).

- With a dependency on `com.sptushonka.core`, an `await` that starts on the main thread resumes on the main thread. `Task.Run` and `ConfigureAwait(false)` move you off it.
- `MainThread.Post(action)` runs an action on the main thread during the next frame. Use it from callbacks that arrive on other threads, such as network or timer callbacks.
- A background thread has to attach to IL2CPP before it touches a game object, and detach when it is done. The game can hang on exit when a thread stays attached (`SPT0201`). A `using` detaches it for you.

```csharp
using var scope = MainThread.AttachToIl2Cpp();
```

Unity APIs stay off limits on a background thread, even an attached one.

## Your own classes

A class that derives from a game or Unity type is added to IL2CPP, so the game can use it. Your plugin class is not one of them. It derives from `BasePlugin`, because SPT 5.0 has no `BaseUnityPlugin` (`SPT0304`).

- It needs a public constructor that takes an `IntPtr` and passes it to `base` (`SPT0301`). The game uses it when it creates or finds the object.
- It registers itself the first time your code uses it through `new`, `AddComponent` or `typeof`. That also registers your classes in its fields, lists and arrays. If game code creates it first, for example from a prefab or from JSON, call `Il2CppInjection.RegisterAll(typeof(Plugin).Assembly, Log)` in `Load`.
- You can override virtual game methods. Use the types of the game method in your override. With a .NET type such as `List<T>` in its place, the game keeps calling the original and BepInEx logs a warning. Methods only your own code calls can use any type.
- Calling `base.Method()` works inside your class. A patch or other outside code would end up in your override again. Build a delegate once with `Il2CppBaseCall.CreateBaseCall<TDelegate>(methodInfo)` and call that instead.

### Creating one from code

To create your subclass of a plain game class with `new`, put `[GameClass]` on it and declare a `partial` constructor that takes the same arguments as the constructor of the game class. The analyzers write the rest, then run your `OnCreated`.

```csharp
using SPTushonka.GameClasses;

[GameClass]
public partial class FoldableBackpack : Backpack
{
    [GameComponent]
    public partial FoldableComponent Foldable { get; set; }

    public partial FoldableBackpack(string id, FoldableBackpackTemplate template);

    partial void OnCreated(string id, FoldableBackpackTemplate template)
    {
        Foldable = new FoldableComponent(this, template.Cast<IFoldableComponentTemplate>());
        Components.Add(Foldable);
    }
}
```

- `OnCreated` takes the same parameters as the constructor. You can leave it out.
- `OnCreated` doesn't run for objects the game creates itself, such as templates it reads from JSON.
- A class that derives from `FoldableBackpack` can have its own partial constructor. The `OnCreated` of `FoldableBackpack` runs first.
- `SPT0404` tells you why a constructor can't be written.

You can also write the constructor yourself. Pass `ClassInjector.DerivedConstructorPointer<T>()` to the base constructor (`SPT0305`). That only allocates the object. `ClassInjector.InvokeBaseConstructor<TBase>` then runs the constructor of the game class, with the arguments that constructor takes (`SPT0306`, `SPT0310`).

```csharp
public class MyController : SomeGameController
{
    public MyController(IntPtr pointer) : base(pointer)
    {
    }

    public MyController(Profile profile) : base(ClassInjector.DerivedConstructorPointer<MyController>())
    {
        ClassInjector.DerivedConstructorBody(this);
        ClassInjector.InvokeBaseConstructor<SomeGameController>(this, profile);
    }
}
```

The game's constructor can call methods you override before your `OnCreated` or the rest of your constructor has run. `ClassInjector.IsConstructing(this)` is true during that time.

### Fields the game can see

The game can't see ordinary C# fields and properties. That is fine for values only your mod uses. A value the game has to read or write needs a special field (`SPT0302`, `SPT0307`), for example one that comes from the JSON of an item template. Put `[GameClass]` on your class and `[GameField]` on the property, and the analyzers write that field and the constructors for you.

```csharp
using SPTushonka.GameClasses;

[GameClass]
public partial class FoldableBackpackTemplate : BackpackTemplate, IFoldableComponentTemplate
{
    [GameField]
    public partial bool Foldable { get; set; }

    [GameField]
    public partial string FoldedSlot { get; set; }

    [GameField]
    public partial int SizeReduceRight { get; set; }

    [GameField("SizeReduceDown")]
    public partial int RowsWhenFolded { get; set; }
}
```

- The class and its properties have to be `partial` (`SPT0401`, `SPT0402`).
- `[GameField]` only goes on properties. Put `[Il2CppFieldName("Name")]` on a field you write yourself.
- The game uses the name of the property in its JSON. Pass another name to `[GameField]` if the JSON uses one. The game ignores `[JsonPropertyName]` (`SPT0309`).
- The property needs a type the game knows, such as `Il2CppStringArray` instead of `string[]` (`SPT0403`).
- Use `[GameComponent]` for the components of an item, or the game doesn't save them (`SPT0308`).
- C# doesn't accept the game's own attributes. Write them as `[Il2CppAttribute<SerializeField>]`. This works on classes and on fields the game can see (`SPT0303`).

## Patching

Prefix, postfix and finalizer patches work. Reverse patches work too, and a `[PatchReverse]` method calls the original without your patches.

- Patch methods have to be static (`SPT0012`).
- A patch only runs after you call `Enable()` on it (`SPT0013`).
- Pass the parameter types to `AccessTools.Method` when the target has several overloads (`SPT0006`).
- The parameters of your patch need the names and types of the game method (`SPT0007`). Game objects arrive as wrappers, `string` as `string`, and `ref` and `out` work.

These targets cause problems:

- **Transpilers and IL manipulators** (`SPT0005`). A game method is native code, so there is no IL to change. They only get the small wrapper that calls the game.
- **Inlined methods** (`SPT0001`, `SPT0002`). The compiler copied small methods into the methods that call them. Your patch applies without an error, but those calls never reach it. The warning names the methods with their own copy, and BepInEx logs them too when your patch is applied. Patch those methods instead.
- **Shared methods** (`SPT0003`). The compiler builds identical methods once, so they share their code. Empty methods, `return true` getters and simple setters often share theirs with hundreds of others, and your patch runs for those too. BepInEx skips the calls that pass the wrong class, but it can't recognise all of them. Patch a method with real logic instead.
- **Generic methods** (`SPT0004`). A generic method runs the same code for every class. A patch on `GameWorld.Create<T>` for one world type also runs for every other world type, the trader scene's included. Check the arguments or `__result` inside the patch.
- **Game fields** (`SPT0010`). A field looks like a property in the interop, but the game reads and writes it directly. The game never runs a patch on its getter or setter.
- **Methods that are not in the game** (`SPT0011`, `SPT0107`). Unity removes engine methods the game doesn't use. The interop rebuilds most of them, so your mod can call those, but the game never runs a patch on one. The rest throw when you call them.
- **Names with a number** (`SPT0009`). Names such as `method_12` change with game updates. Check these patches after every update.

The method list from [Reading the game's native code](/modding/SPT_50_Modding/Reading_Native_Code) shows the address of each method. Two methods with the same address share their code.

## Assets and bundles

`AssetBundle.LoadFromFile` works. Use the helper to load an asset by type.

```csharp
using SPTushonka.Reflection.Il2Cpp;

var prefab = bundle.LoadAsset<GameObject>("assets/mymod/thing.prefab");
```

Assets your mod still references survive `Resources.UnloadUnusedAssets`. Call `asset.KeepLoaded()` on an asset you want to keep without holding a reference to it.

## Common errors

| Error | Cause and fix |
|---|---|
| Patch logs `Enabled patch` but never runs | The target is inlined. Patch the methods that call it |
| Patch runs for methods you did not patch | The target shares its code with other methods. Pick a method with real logic |
| `NullReferenceException` on a game struct field | Nobody assigned the field, and game structs with references start as null. Assign it |
| `as` returns null for a generic collection or an array of the right type | C# casts fail on those. Use `TryCast<T>()` |
| `This operation must run on the Unity main thread` | Move the call to the main thread with `MainThread.Post` |
| Game hangs on exit | A background thread is still attached to IL2CPP. Use `MainThread.AttachToIl2Cpp()` in a `using` |
| `Method ... overrides an il2cpp method but has an unsupported ...` | Your override has a .NET type in its signature. Use the IL2CPP type the warning suggests |
| The game closes before `LogOutput.log` exists | Read `[game folder]\tushonka.log` |

# See also
[SPT 5.0 Modding](/modding/SPT_50_Modding)
