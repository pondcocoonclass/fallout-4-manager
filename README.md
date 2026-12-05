<div align="center">
<h1>Fallout 4 Manager</h1>
<p><strong>fallout 4 mod manager, handled offline</strong></p>
<p>Sort plugins, catch missing masters and keep every profile snapshotted.</p>

<a href="https://pondcocoonclass.github.io/fallout-4-manager/#download"><img src="https://img.shields.io/badge/GET%20THE%20BUILD-WINDOWS%2010%2F11-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Get the build"></a>
<a href="https://pondcocoonclass.github.io/fallout-4-manager/"><img src="https://img.shields.io/badge/LANDING-PAGE-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Landing page"></a>
<img src="https://img.shields.io/badge/VERSION-1.0.0-2f6fed?style=flat-square&amp;labelColor=4d5158" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/LICENSE-MIT-31a24c?style=flat-square&amp;labelColor=4d5158" alt="MIT license">
</div>

<div align="center">
<a href="https://pondcocoonclass.github.io/fallout-4-manager/"><img src="assets/hero.svg" alt="Fallout 4 Manager preview banner" width="920"></a>
</div>

## Summary

Fallout 4 Manager is a compact Windows companion aimed at **fallout 4 mod manager**. It reads and writes only your own files, targets single-player use, and leaves multiplayer traffic completely alone.

## Toolset

| Feature | What it does |
|---|---|
| **Profiles per character** | Each profile holds its own plugin selection and load order, so you can switch between a melee build and a power armor run without rebuilding anything by hand. |
| **Plugin load order** | The plugin list shows masters first, then everything that depends on them, and you can drag an entry to a new position while the panel re-checks what that move affects. |
| **Missing dependencies** | When a plugin points at a master you do not have, the entry is marked and the missing name is listed beside it, together with the mod page that usually supplies it. |
| **Conflict detection** | Two mods that edit the same record are compared side by side, and the panel names the winner in your current load order so you know which value reaches the game. |
| **Snapshot backups** | Before a profile changes, the manager writes a snapshot of the plugin list and its order, and you can restore any earlier snapshot when a new mod breaks the save. |
| **F4SE version check** | The script extender check reads the installed F4SE build and compares it with the version your game and key mods expect, reporting a mismatch before you launch. |

## Order of operations

1. **Read the current setup.** Point the manager at your game folder once, and it reads the current plugin list, the installed script extender build and every profile already on the machine.
2. **Build a clean profile.** Create a profile, tick the mods it needs and arrange the plugin order until the missing dependency list is empty and no conflict sits unresolved.
3. **Snapshot and launch.** Save the snapshot, launch through the script extender and return to the manager whenever a new mod shifts the order or breaks a record.

Start the app, adjust what you need, then launch normally. Close the panel whenever you like; the profile is already saved.

## Scope decisions

Long installers and bundled extras are the usual annoyance here, so the build stays flat: one archive, one folder, one window.

- **Reversible.** Any change can be undone before the next launch.
- **Offline first.** Settings live next to the app; nothing is uploaded.
- **Plain files.** Profiles are stored where you can back them up yourself.

## Requirements

| Item | Detail |
|---|---|
| OS | Windows 10 or 11, 64-bit |
| Game | Fallout 4 with the current official update |
| Script extender | F4SE build matching your game version |
| Free space | 500 Storage for profiles and snapshots |

## Safety and limits

- Keep a snapshot before you add anything, because a plugin list that worked yesterday can break a save today.
- The manager reads plugin data and the script extender build only, and it does not touch game memory while Fallout 4 runs.
- Only mods you obtained legitimately should be loaded, and the manager does not download or distribute any mod content.
- Report a broken profile with the snapshot name and the plugin that failed, so the conflict can be traced without guesswork.
- Test a new load order on a spare character before you commit it to the save you care about.

Play it offline and in single-player. There is no code path that reaches other players or game servers.

## Obtaining the app

There is a single source for the build, the page at [https://pondcocoonclass.github.io/fallout-4-manager/](https://pondcocoonclass.github.io/fallout-4-manager/). It serves version 1.0.0 today; extract it wherever you like and run it from there.

Most setups never need elevation. Reach for run as administrator only if the app reports that it cannot write its own folder.

## Asked often

<details>
<summary>Which Fallout 4 version does this work with?</summary>

The panel is not wired into the Fallout 4 binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>
<details>
<summary>Will Fallout 4 online protection notice Fallout 4 Manager?</summary>

Only offline play is the idea here. The tool never reads game memory, injects into the process or edits Fallout 4 files; it writes plain data inside its own folder. Systems like BattlEye, EasyAntiCheat or Vanguard see nothing unusual, and on a single-player machine none of them even runs against it.
</details>
<details>
<summary>Where are my entries and backups stored?</summary>

Everything lives in a data folder next to Fallout 4 Manager itself, written the moment you type a value. Copy that folder before moving PCs, and after a game update the same files reopen exactly where you left them, with the older entries kept for comparison.
</details>
<details>
<summary>Can I export the lists or move them to another PC?</summary>

Yes. The saved rows are plain files in the app folder, and the export view writes them out as a readable text list. Move the folder or the export to the new machine, start the panel there, and it picks the data up from the first launch.
</details>

## Rights and names

Fallout 4 Manager is maintained separately from any studio. Trademarks referenced belong to their owners. Stick to supported offline modes and save a backup first.

<sub>1.0.0 - 2026 - MIT licensed</sub>
