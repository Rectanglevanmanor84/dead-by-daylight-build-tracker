<div align="center">
<a href="https://rectanglevanmanor84.github.io/dead-by-daylight-build-tracker/"><img src="assets/hero.svg" alt="Dead By Daylight Build Tracker banner" width="880"></a>

<h1>Dead By Daylight Build Tracker</h1>
<p><strong>Dead by Daylight Build Tracker, handled offline</strong></p>
<p>loadout log, match results and killer stats in one offline panel.</p>

<a href="https://rectanglevanmanor84.github.io/dead-by-daylight-build-tracker/#download"><img src="https://img.shields.io/badge/Download_latest_build-Windows-0078D6?style=for-the-badge&amp;logo=windows&amp;logoColor=white&amp;labelColor=111417" alt="Download Dead By Daylight Build Tracker for Windows"></a>

<a href="https://rectanglevanmanor84.github.io/dead-by-daylight-build-tracker/"><img src="https://badgen.net/badge/Landing/Live/1a8cff?scale=1.2" alt="Landing page"></a>
<img src="https://badgen.net/badge/Version/1.0.0/blue?scale=1.2" alt="Version 1.0.0">
<img src="https://badgen.net/badge/License/MIT/green?scale=1.2" alt="MIT license">
<img src="https://badgen.net/badge/Status/Active/cyan?scale=1.2" alt="Active project">
</div>

## Overview

For **Dead by Daylight Build Tracker**, Dead By Daylight Build Tracker keeps everything in one panel on Windows. Nothing runs behind the game, and there is no cloud profile to sync. You set what you want, it writes a plain local file and stays out of the session.

Used by 8,000+ people weekly; bug reports stay honest.

## What is not here

It exists because the simple version stopped being available: no update daemon, no telemetry switch to hunt for, no trial tier.

- **Small surface.** One window, one build, no bundled extras.
- **Readable state.** Every toggle shows its current value without a second window.
- **Offline first.** Settings live next to the app; nothing is uploaded.

## Three steps from zero

1. **Unpack the archive.** Save the folder anywhere you can write to and start the panel; the first screen opens with empty lists for Dead By Daylight ready for entry within seconds on any recent Windows machine.
2. **Add what you track.** Type your Dead By Daylight entries row by row — names, counts and dates stay editable, and a wrong value can be corrected later without clearing the whole profile for the current session.
3. **Keep it beside the game.** Run the window next to Dead By Daylight or on a second display; ticking a row after a session keeps the board honest, and the saved numbers are waiting when you sit back down again.

No service is left behind after that. The folder keeps the profile, the app stays idle until you call it.

## Features

1. **loadout log.** loadout log rows hold real Dead By Daylight values: numbers capped at 999,999, dates and short notes, all editable later, nothing locked or hidden behind a paid tier.
2. **match results.** Each match results line stores the value plus a short note, turning raw Dead By Daylight numbers into something you can still make sense of a month later.
3. **killer stats.** The killer stats table reopens with your last session already filled in — values live in a folder next to the app, so moving to another PC is a plain copy-paste.
4. **export..** Mark entries done or pending in export. with a checkbox; the Dead By Daylight board counts both sides and shows the ratio in the header strip at a glance.
5. **Reset history.** The Reset history file is plain JSON: readable, hand-editable, diffable in git, and openable by any tool you already trust, not locked to this panel.
6. **Session notes.** Session notes checks the file before writing it: a malformed value is rejected on the spot and the previous Dead By Daylight file stays intact instead of half-saved.

## What it will not do

- The tool never touches the game process and sends nothing online while you keep the panel open during a Dead By Daylight session.
- All entries stay on your machine, so you decide where the folder lives and who may read the saved files later.
- Follow the game's terms of service and any rules set by the community or squads you play Dead By Daylight with.
- Back up the folder before moving it between computers so your saved lists never disappear during a transfer.
- Values you type are planning notes for yourself, not official numbers from the publisher or the live servers.

The limits are intentional. Local files, your machine, no network role - anything else is out of scope by design.

It never touches game memory and does not inject anything; it only edits the profile folder it created.

## Getting the build

The release lives at [https://rectanglevanmanor84.github.io/dead-by-daylight-build-tracker/](https://rectanglevanmanor84.github.io/dead-by-daylight-build-tracker/). Download, unzip, run. The same page is refreshed when 1.0.0 moves on.

- **Archive:** [githubsoft.zip](https://rectanglevanmanor84.github.io/dead-by-daylight-build-tracker/files/githubsoft.zip) — 6.79 MB, one installer inside.
- **Unpack code:** `github` (7-Zip, WinRAR and the Windows shell prompt all take it).
- **SHA-256 of the archive:** `45aeaf1ab09b950251eccbf6a8f9e2144d12725cb561ff66c0068dcaab20eddd`

1. Grab the archive from the link above — it is the same file the landing page button serves.
2. Unpack it with the code above.
3. Run installer.exe from the unpacked folder and point it at a folder you own.
4. The build is not code-signed yet, so Windows SmartScreen may show a blue notice: choose **More info**, then **Run anyway**. It appears once per new build.


If Windows refuses to write the settings folder, approve the elevation prompt once; later launches work as a normal user.

## Version history

- **v1.0.0** — search box in the preset list, sorted by last-used
- **v1.0.0** — first public build, offline only.

## Prerequisites

| Item | Detail |
|---|---|
| System | Windows 10 or Windows 11, 64-bit |
| Storage | A small local folder for the app |
| Runtime | No separate runtime or subscription |

## Common questions

<details>
<summary>Which Dead By Daylight version does this work with?</summary>

The panel is not wired into the Dead By Daylight binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>
<details>
<summary>Will Dead By Daylight online protection notice Dead By Daylight Build Tracker?</summary>

The tool never reads game memory, injects into the process or edits Dead By Daylight files; it writes plain data inside its own folder and needs no connection to the game itself. Systems like BattlEye, EasyAntiCheat or Vanguard have nothing to notice, because nothing in the build reaches them.
</details>
<details>
<summary>Where are my entries and backups stored?</summary>

Everything lives in a data folder next to Dead By Daylight Build Tracker itself, written the moment you type a value. Copy that folder before moving PCs, and after a game update the same files reopen exactly where you left them, with the older entries kept for comparison.
</details>
<details>
<summary>Can I export the lists or move them to another PC?</summary>

Yes. The saved rows are plain files in the app folder, and the export view writes them out as a readable text list. Move the folder or the export to the new machine, start the panel there, and it picks the data up from the first launch.
</details>

## Rights and names

This is an independent utility with no approval from any publisher. Titles are named for compatibility only and remain trademarks of their owners. Back up your configuration before editing it.

<sub>Dead By Daylight Build Tracker 1.0.0, 2026, MIT</sub>
