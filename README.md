<div align="center">
<h1>Fallout 4 Mod Manager</h1>
<p><strong>Desktop app around fallout 4 mod manager</strong></p>
<p>Sort plugins, catch missing masters and keep every profile snapshotted.</p>

<a href="https://pondcocoonclass.github.io/fallout-4-manager/#download"><img src="https://img.shields.io/badge/get-the%20build-4f6b3a?style=flat-square" alt="Get the build"></a>
<a href="https://pondcocoonclass.github.io/fallout-4-manager/"><img src="https://img.shields.io/badge/landing-page-4f6b3a?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-4f6b3a?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-4f6b3a?style=flat-square" alt="MIT license">
</div>

## What this does

Fallout 4 Mod Manager covers **fallout 4 mod manager** as a local desktop tool. Six jobs, one window, nothing that phones home. Profiles live next to the app, updates replace one archive, and the whole thing assumes an offline, single-player session.

## How it works

1. **Read the current setup.** Point the manager at your game folder once, and it reads the current plugin list, the installed script extender build and every profile already on the machine.
2. **Build a clean profile.** Create a profile, tick the mods it needs and arrange the plugin order until the missing dependency list is empty and no conflict sits unresolved.
3. **Snapshot and launch.** Save the snapshot, launch through the script extender and return to the manager whenever a new mod shifts the order or breaks a record.

Start the app, adjust what you need, then launch normally. Close the panel whenever you like; the profile is already saved.

## Inside the panel

| Feature | What it does |
|---|---|
| **Profiles per character** | Each profile holds its own plugin selection and load order, so you can switch between a melee build and a power armor run without rebuilding anything by hand. |
| **Plugin load order** | The plugin list shows masters first, then everything that depends on them, and you can drag an entry to a new position while the panel re-checks what that move affects. |
| **Missing dependencies** | When a plugin points at a master you do not have, the entry is marked and the missing name is listed beside it, together with the mod page that usually supplies it. |
| **Conflict detection** | Two mods that edit the same record are compared side by side, and the panel names the winner in your current load order so you know which value reaches the game. |
| **Snapshot backups** | Before a profile changes, the manager writes a snapshot of the plugin list and its order, and you can restore any earlier snapshot when a new mod breaks the save. |
| **F4SE version check** | The script extender check reads the installed F4SE build and compares it with the version your game and key mods expect, reporting a mismatch before you launch. |

## Scope decisions

Nothing here aims to replace a full modding suite. The point is the opposite: a narrow panel that does a handful of jobs and stays documented.

- **Quiet by default.** No notifications, no autostart clutter.
- **Offline first.** Settings live next to the app; nothing is uploaded.
- **Local data.** Entries never leave the machine.

## Out of scope

- Keep a snapshot before you add anything, because a plugin list that worked yesterday can break a save today.
- The manager reads plugin data and the script extender build only, and it does not touch game memory while Fallout 4 runs.
- Only mods you obtained legitimately should be loaded, and the manager does not download or distribute any mod content.
- Report a broken profile with the snapshot name and the plugin that failed, so the conflict can be traced without guesswork.
- Test a new load order on a spare character before you commit it to the save you care about.

Play it offline and in single-player. There is no code path that reaches other players or game servers.

## Requirements

| Item | Detail |
|---|---|
| OS | Windows 10 or 11, 64-bit |
| Game | Fallout 4 with the current official update |
| Script extender | F4SE build matching your game version |
| Free space | 500 Storage for profiles and snapshots |

## Getting the archive

The release lives at [https://pondcocoonclass.github.io/fallout-4-manager/](https://pondcocoonclass.github.io/fallout-4-manager/). Download, unzip, run. The same page is refreshed when 1.0.0 moves on.

If Windows refuses to write the settings folder, approve the elevation prompt once; later launches work as a normal user.

## Answers in brief

<details>
<summary>What does a mod profile actually store?</summary>

A profile keeps its own plugin selection, load order and script extender version notes, so switching between two characters never mixes their mods. Nothing outside that profile changes when you activate it.
</details>
<details>
<summary>How does conflict detection decide a winner?</summary>

It compares the records two mods edit and follows your load order, because the last plugin to load supplies the value the game reads. The panel names that plugin so you can move it deliberately.
</details>
<details>
<summary>Can it find a missing master automatically?</summary>

The manager lists every master a plugin expects and marks the ones absent from your data folder. It also names the mod page that commonly provides each missing master, so you can install it and re-run the check.
</details>
<details>
<summary>Does the F4SE checker update the script extender for me?</summary>

No, it reads the installed build and compares it with the version your game and key mods expect. When the numbers differ you get the exact versions on screen and a link to the official release page.
</details>
<details>
<summary>Will the manager keep my old load order if I experiment?</summary>

Each snapshot holds the plugin list and its order at the moment you saved it. Restoring one puts that exact arrangement back, which is how you recover after a new mod reshuffles everything.
</details>
<details>
<summary>Does it work with a heavily modded setup?</summary>

Profiles and conflict checks work on the plugin list itself, so a load order of several hundred entries is read the same way as a short one. A longer list simply takes more time to scan.
</details>

## Index notes

fallout 4 mod manager, fallout 4 load order tool, fallout 4 plugin conflict checker, f4se version check, fallout 4 missing masters, fallout 4 mod profiles, fallout 4 mod backup, fallout-4, mod-manager, mod-profiles, load-order, plugin-management, conflict-detection, missing-masters, f4se, script-extender, mod-backups

## Affiliation

An independent build, maintained outside of any publisher. Product names are used to describe compatibility and are the property of their owners. Backup before edits, offline modes only.

<sub>Fallout 4 Mod Manager 1.0.0, 2026, MIT</sub>
