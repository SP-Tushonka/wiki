---
title: NuGet Packages
description: The packages to build client and server mods against
published: true
date: 2026-12-16T00:00:00.000Z
tags: modding
editor: markdown
dateCreated: 2026-12-07T00:00:00.000Z
---

> This page applies to SPT version `4.1` and `5.0`
{.is-info}

Client mods build against packages from the SP-Tushonka NuGet feed. You do not need a game install to compile, and nobody has to commit game files to a repository. Server mods use packages from nuget.org.

- [Server mods for SPT 4.1 and 5.0](#server-mods)
- [Client mods for SPT 5.0](#client-mods-for-spt-50)
- [Client mods for SPT 4.1](#client-mods-for-spt-41)

## Server mods

The packages are on nuget.org, so you can skip the SP-Tushonka feed for a server mod. Use version `4.1.*` for SPT 4.1 and `5.0.0-pre.*` for SPT 5.0.

| Package | What it is |
|---|---|
| `SPTushonka.Server.Core` | The server itself, with its services, helpers, database tables and configs |
| `SPTushonka.DI` | The `[Injectable]` attribute |
| `SPTushonka.Common` | Shared code such as the logger |
| `SPTushonka.Reflection` | `AbstractPatch`, for Harmony patches on server code. Only add it if you patch |
| `SPTushonka.Server.Web` | Pages and settings in the server's [web interface](/modding/SPT_41_Modding/server/Mod_Web_Pages). Only add it if your mod has some |

A server mod project for SPT 5.0:

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <OutputType>Library</OutputType>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="SPTushonka.Common" Version="5.0.0-pre.*" />
    <PackageReference Include="SPTushonka.DI" Version="5.0.0-pre.*" />
    <PackageReference Include="SPTushonka.Server.Core" Version="5.0.0-pre.*" />
  </ItemGroup>

</Project>
```

For SPT 4.1, only the three versions change. The namespaces start with `SPTarkov` on both, such as `SPTarkov.Server.Core` and `SPTarkov.DI`.

The [server mod examples](https://github.com/SP-Tushonka/server-mod-examples) have a project for most things a mod can do. They target 4.1, so change the versions to try one on 5.0. [Porting server mods from 4.1](/modding/SPT_50_Modding/Porting_Server_Mods_41_to_50) lists what else to change.

## The feed

Client mods need this feed. It lives at `https://nuget.sp-tushonka.com/v3/index.json`. Add this `nuget.config` next to your `.sln` or `.slnx`. It is the same for SPT 4.1 and 5.0.

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="NuGet" value="https://api.nuget.org/v3/index.json" />
    <add key="SP-Tushonka" value="https://nuget.sp-tushonka.com/v3/index.json" />
  </packageSources>
  <packageSourceMapping>
    <packageSource key="SP-Tushonka">
      <package pattern="BepInEx.*" />
      <package pattern="Il2CppInterop.*" />
      <package pattern="UnityEngine.Modules" />
      <package pattern="UnityEngine.Modules.IL2CPP" />
      <package pattern="EscapeFromTushonka.*" />
      <package pattern="SPTushonka.*" />
    </packageSource>
    <packageSource key="NuGet">
      <package pattern="*" />
    </packageSource>
  </packageSourceMapping>
</configuration>
```

Keep the source mapping. It makes NuGet take the packages listed there from the SP-Tushonka feed and everything else from nuget.org. The official BepInEx feed and nuget.org publish packages under the same `BepInEx.*` and `Il2CppInterop.*` ids. Without the mapping NuGet can pick one of those, and it will not match what SPT ships. The feed has the server packages too, so client and server projects can share this file.

## Client mods for SPT 5.0

| Package | Version to reference | What it is |
|---|---|---|
| `BepInEx.Unity.IL2CPP` | `6.0.0-be.*` | BepInXDX, the BepInEx 6 build SPT ships. Pulls in `BepInEx.Core`, HarmonyX and the Il2CppInterop runtime |
| `EscapeFromTushonka.GameLibs` | `1.3.5.1-*` | Reference-only interop assemblies of the game, such as `Assembly-CSharp`, `Comfort` and `Il2Cppmscorlib` |
| `SPTushonka.Modules` | `5.0.0-pre.*` | The SPT client modules. `SPTushonka.Reflection` holds `ModulePatch` and the IL2CPP helpers |

`UnityEngine.Modules.IL2CPP` (Unity `6000.5.7f1`), the `Il2CppInterop.*` packages and `SPTushonka.Analyzers.IL2CPP` come in as dependencies. You do not reference them yourself.

A client mod project for SPT 5.0:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>latest</LangVersion>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="BepInEx.Unity.IL2CPP" Version="6.0.0-be.*" IncludeAssets="compile" PrivateAssets="all" />
    <PackageReference Include="EscapeFromTushonka.GameLibs" Version="1.3.5.1-*" PrivateAssets="all" />
    <PackageReference Include="SPTushonka.Modules" Version="5.0.0-pre.*" IncludeAssets="compile" PrivateAssets="all" />
  </ItemGroup>

</Project>
```

`IncludeAssets="compile"` and `PrivateAssets="all"` keep every one of these files out of your build output. The game already has them, and shipping your own copy of BepInEx, the interop or the SPT modules breaks other mods.

### Warnings in your IDE

`SPTushonka.Analyzers.IL2CPP` finds IL2CPP mistakes while you type, such as a patch the game never runs or a class without its `IntPtr` constructor. `EscapeFromTushonka.GameLibs` brings it along, so the project above already has it.

- Click the code of a warning, such as `SPT0001`, to open the matching section of [Working with IL2CPP](/modding/SPT_50_Modding/Working_With_IL2CPP).
- Many warnings have a fix in the lightbulb menu.
- Some rules only show a hint. Visual Studio lists those under `Messages` in the `Error List`.
- `SPT0013`, for patches you never enable, only shows up after a build.

### About the game assemblies

The assemblies in `EscapeFromTushonka.GameLibs` are hollowed. They have every type, field and method signature but no method bodies, so they are for compiling only. At runtime your mod binds to the interop assemblies BepInEx generates in `[game folder]\BepInEx\interop` on first launch.

The version is the client version followed by the client build and a package revision. `1.3.5.1-48982.2` is client `1.3.5.1`, build `48982`, revision 2. `SPTushonka.Analyzers.IL2CPP` has the same version as the GameLibs it comes with. When the client updates, SPT and the feed move to the new build. Update the version in your project, rebuild and check that every patch still applies.

### Referencing a local install instead

You can reference the files straight out of an SPT install. That is useful when you need to test against a client build the feed does not have yet:

```xml
<PropertyGroup>
  <GameDir>C:\Games\SPT-5.0-BE</GameDir>
</PropertyGroup>

<ItemGroup>
  <Reference Include="$(GameDir)\BepInEx\core\BepInEx.Core.dll" Private="false" />
  <Reference Include="$(GameDir)\BepInEx\core\BepInEx.Unity.Common.dll" Private="false" />
  <Reference Include="$(GameDir)\BepInEx\core\BepInEx.Unity.IL2CPP.dll" Private="false" />
  <Reference Include="$(GameDir)\BepInEx\core\0Harmony.dll" Private="false" />
  <Reference Include="$(GameDir)\BepInEx\core\Il2CppInterop.Common.dll" Private="false" />
  <Reference Include="$(GameDir)\BepInEx\core\Il2CppInterop.Runtime.dll" Private="false" />
  <Reference Include="$(GameDir)\BepInEx\interop\*.dll" Exclude="$(GameDir)\BepInEx\interop\__Generated.dll" Private="false" />
  <Reference Include="$(GameDir)\BepInEx\plugins\sptushonka\SPTushonka.*.dll" Private="false" />
  <PackageReference Include="SPTushonka.Analyzers.IL2CPP" Version="1.3.5.1-*" PrivateAssets="all" />
</ItemGroup>
```

The last line adds the [warnings in your IDE](#warnings-in-your-ide), because they otherwise come with the GameLibs.

Do not commit these files. They come from the game and from your own install.

## Client mods for SPT 4.1

| Package | Version to reference | What it is |
|---|---|---|
| `BepInEx.Core` | `5.4.21` | BepInEx 5 and HarmonyX |
| `EscapeFromTushonka.GameLibs` | `0.16.9.5-40743.*` | Reference-only game assemblies of client `0.16.9.5.40743`, such as `Assembly-CSharp`, `Comfort` and `Newtonsoft.Json` |
| `SPTushonka.Modules` | `4.1.*` | The SPT client modules. `spt-reflection` holds `ModulePatch` |

`UnityEngine.Modules` (Unity `2022.3.43`) comes in as a dependency. You do not reference it yourself.

A client mod project for SPT 4.1:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>netstandard2.1</TargetFramework>
    <LangVersion>latest</LangVersion>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="BepInEx.Core" Version="5.4.21" IncludeAssets="compile" PrivateAssets="all" />
    <PackageReference Include="EscapeFromTushonka.GameLibs" Version="0.16.9.5-40743.*" PrivateAssets="all" />
    <PackageReference Include="SPTushonka.Modules" Version="4.1.*" IncludeAssets="compile" PrivateAssets="all" />
  </ItemGroup>

</Project>
```

- Every member of `Assembly-CSharp` is public in the package, so you can use the game's private fields and methods directly. Keep `AllowUnsafeBlocks` for that. Without it the game throws a `FieldAccessException` or `MethodAccessException` when your mod touches one.
- The assemblies have no method bodies here either. To read the game's code, open `[game folder]\EscapeFromTarkov_Data\Managed\Assembly-CSharp.dll` in dnSpy.
- The warnings in your IDE are for SPT 5.0 only.

# See also
[SPT 4.1 Modding](/modding/SPT_41_Modding)
[SPT 5.0 Modding](/modding/SPT_50_Modding)
