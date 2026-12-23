---
title: Known SPT 5.0 Issues
description: Known SPT issues and possible fixes for SPT 5.0.
published: true
date: 2026-12-23T00:00:00.000Z
tags: 
editor: markdown
dateCreated: 2026-12-23T00:00:00.000Z
---

> This page applies to SPT version `5.0`
{.is-info}

## `Fatal error: The required BattlEye service is not running`
Your antivirus deleted `[game folder]\version.dll`, or the install never finished writing it.

That file is SPT's loader. Without it nothing turns the game into SPT, so it starts up as Live and asks Windows for BattlEye.

**Do not install BattlEye and do not start the BattlEye service.** It gets you past this message and into a crash a few seconds later instead.

1. Check that `[game folder]\version.dll` exists.
2. If it doesn't, look in your antivirus quarantine and restore it.
3. Add the whole game folder to your antivirus exceptions. See [Antivirus deletes files from the game folder](#antivirus-deletes-files-from-the-game-folder) below.
4. If it can't be restored, install SPT again with the [SPT Installer](https://sp-mod.com/installer). Create the empty install folder first and add it to your antivirus exceptions. Without that the file gets taken again while the installer writes it.

## The game closes instantly when pressing Start Game
If you're on Windows 11, check Smart App Control first. In `Windows Security` > `App & browser control` > `Smart App Control settings` select `Off`, then restart your PC.

Smart App Control blocks unsigned files as Windows loads them. The files stay where they are and the game closes without putting anything on screen, so there's nothing to see other than the game disappearing.

If you have BitDefender installed add the whole game folder to the exceptions list in both the "Antivirus" as well as "Advanced Threat Defense".
Reportedly Malwarebytes and Kaspersky also have this issue.

## Antivirus deletes files from the game folder
SPT has to change the game while it starts, and that looks a lot like what malware does. Antivirus products guess wrong about it and delete the files, usually without saying much.

The files that get taken are:
- `[game folder]\version.dll`
- `[game folder]\winhttp.dll`
- `[game folder]\GameAssembly.dll`
- `[game folder]\BepInEx\core\*.dll`

Add the whole game folder as an exception and restore anything already quarantined. Anything you can't restore means installing SPT again, since the installer is what puts these files there.

To check what Microsoft Defender took, open `Windows Security` > `Virus & threat protection` > `Protection history`.

## `Could not load file or assembly 'X'. An Application Control policy has blocked the file.`
In `Windows Security` > `App & browser control` > `Smart App Control settings` select `Off`.

## The launcher fails to patch the game and names a file
Something is holding that file or refusing to write to it. In order:
- Close the game and the launcher. Patching cannot touch files the game has open.
- Add the game folder to your antivirus exceptions.
- Check that the game folder isn't in Documents, Desktop or OneDrive. Controlled folder access blocks writes to those.

## Server doesn't launch or closes immediately
From [here](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) download the latest version of **both**:
- `ASP.NET Core Runtime`
- `.NET Desktop Runtime`

Take the newest `10.0.x` on that page. Anything newer than the version the launcher asks for is fine, it does not have to match.

If it tells you that you already have them installed, then use the repair option. Restart your PC after.

<div style="margin-top: 20px;"></div>
<img src="/runtimes.png" alt=".NET runtimes" width=400 style="display: block; margin: 0 auto;">

If that didn't help, verify that your SPT install path doesn't have any special characters (`;,[]{}` etc.).

## Working out how far the game got
When the game closes on its own, these three files say which step it reached. Check them in this order.

| File | Written by | What it means |
|---|---|---|
| `[game folder]\tushonka.log` | SPT's loader | The loader ran. If it's older than your last attempt, `version.dll` never loaded. |
| `[game folder]\BepInEx\LogOutput.log` | BepInEx | The loader, the game and the mod runtime all came up. |
| `[game folder]\BepInEx\ErrorLog.log` | BepInEx | A crash was caught and written out. |

A `tushonka.fault.*.log` next to them means the game crashed and the loader wrote a report. Attach it when you open a ticket.

# See also
[Reporting Issues](/Reporting_Issues)
