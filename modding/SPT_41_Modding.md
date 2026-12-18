---
title: SPT 4.1 Modding
description: Making client and server mods for SPT 4.1
published: true
date: 2026-08-08T13:01:14.476Z
tags: 
editor: markdown
dateCreated: 2026-08-08T13:01:11.816Z
---

> This page applies to SPT version `4.1`
{.is-info}

SPT 4.1 runs on game client `0.16.9.5.40743`, which uses Mono on Unity `2022.3.43`. Client mods load through BepInEx 5, and you can read the game's code in `Assembly-CSharp.dll` with dnSpy.

## Client mods

- [Client modding quick guide](/modding/tutorials/Client_Modding_Quick_Guide) takes you from installing the tools to a first mod.
- [NuGet packages](/modding/NuGet_Packages) lists the packages to build your mod against, with a project file for SPT 4.1.
- [UnityExplorer](/modding/tutorials/UnityExplorer) shows how to inspect and change the running game.
- [Debugging with dnSpy](/modding/tutorials/debug_dnSpy) covers breakpoints in the game client.
- [Moving client mods from 4.0](/modding/SPT_41_Modding/Client_40_to_41) lists what changed since 4.0.
- [Class name mappings](/modding/SPT_41_Modding/client/Class_Name_Mappings) lists the old 4.0 class names with their 4.1 names.

## Server mods

- [Server mod examples](https://github.com/SP-Tushonka/server-mod-examples) has small projects to start from.
- [NuGet packages](/modding/NuGet_Packages#server-mods) lists the server packages.
- [Moving server mods from 4.0](/modding/SPT_41_Modding/Server_40_to_41) lists what changed since 4.0.
- [Changes since 4.1.3](/modding/SPT_41_Modding/Server_413_Changes) lists what can break a server mod after 4.1.3.
- [Mod web pages](/modding/SPT_41_Modding/server/Mod_Web_Pages) covers pages and settings in the server's web interface.

## Client and server mods

- [Changes since 4.1.4](/modding/SPT_41_Modding/414_Changes) lists what can break either kind of mod after 4.1.4.
- [Changes from 4.1.6 to 4.1.7](/modding/SPT_41_Modding/417_Changes) lists what can break either kind of mod on 4.1.7.
- [Enum extensions](/modding/SPT_41_Modding/EnumExtensions) shows how to add values to the game's and the server's enums.

# See also
[SPT 5.0 Modding](/modding/SPT_50_Modding)
[Modding Resources](/modding/Modding_Resources)