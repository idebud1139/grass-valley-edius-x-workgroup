<h1 align="center">Grass Valley Edius X Workgroup - Broadcast NLE for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-1f6feb?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><i>Grass Valley Edius X Workgroup - multicam editing, proxy workflow, shared project collaboration, broadcast NLE</i></p>

<p align="center"><img src="./assets/cover.png" alt="Grass Valley Edius X Workgroup on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Setup on Windows 10/11</h2>

<p align="center">
  <a href="https://idebud1139.github.io/grass-valley-edius-x-workgroup/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added an expanded proxy preset editor under Settings > Proxy that lets you star, pause, and prioritize background proxy generation for long UHD clips.
* Fixed a crash in the multicam QuickTrac synchronization step when a synced group exceeded 16 angles.
* Improved project bin load time on shared storage by caching remote thumbnail lookups for the duration of the session.
* Removed the legacy XDCAM SD-only export profile from the clip export dialog.
* Fixed an AAF re-import issue that dropped the audio channel mapping on clips with more than eight channels.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.1.3 | 2026-02-10 | Proxy preset editor, multicam crash fix, shared bin caching |
| 2026.1.0 | 2026-01-14 | 16-angle multicam sync, UHD proxy queue, AAF channel fix |
| 2025.3.2 | 2025-11-19 | QuickTrac stability, bin search speed, project lock fix |
| 2025.3.0 | 2025-10-07 | Shared project locking, new render queue controls |
| 2025.2.1 | 2025-08-22 | XDCAM export profiles, timecode overlay fix |

## Core features

* Synchronize up to 16 camera angles in the multicam editor with QuickTrac audio-based alignment.
* Generate and switch between editing proxies for UHD and 8K source media during timeline work.
* Share projects, bins, and sequences across a workgroup with per-user edit locking and status indicators.
* Consolidate and relocate media across project folders while keeping timeline links intact.
* Export deliverables to XDCAM, P2, and MXF profiles with per-channel audio mapping.
* Import and round-trip AAF and XML sequences with other applications.
* Manage render jobs in a queue with per-job priority, pause, and resume.
* Track timecode and burn-in overlays directly in the source and program monitors.
​
## Migration from previous versions

Projects created in 2025.x open directly in 2026.1, but the legacy SD-only XDCAM export profile is no longer available after upgrade, so any saved export presets that reference it must be recreated using an HD or UHD profile. Proxy files generated under 2025.x are still recognized, though they are queued for regeneration the first time the preset editor is opened. Workgroup lock behavior now follows the shared project setting rather than a per-machine flag, so review lock preferences on each workstation after install.

Before upgrading, close all Edius X instances and back up the project settings folder under `C:\Users\<user>\Documents\Grass Valley\Edius X\Settings`. Install the 2026.1.3 update over the existing installation, then launch Edius X once as administrator so the workgroup database schema is migrated. Use the settings import option in the first-run dialog only if you want to restore custom keyboard layouts or export presets from the backup.

## FAQ
​
### Do proxy files need to be regenerated after updating to 2026.1.3?
Not immediately. Existing 2025.x proxies remain usable, but clips flagged by the new preset editor are queued for regeneration the next time the project is opened.

### Can a 16-angle multicam group still open on a workstation running 2025.x?
No. Groups with more than 16 angles and the updated QuickTrac data are readable only in 2026.1 or later. Keep all workgroup workstations on the same 2026.1 update level.
​
### Where did the SD-only XDCAM export preset go?
It was removed in 2026.1.0. Recreate any preset that used it from the HD or UHD XDCAM profiles in the clip export dialog.

### Does the workgroup database require a separate migration step?
The schema migrates automatically the first time Edius X is launched as administrator after the update. No separate tool or command is required.

## Notes

Edius is a trademark of Grass Valley USA, LLC. This page references product features and release information for identification purposes only. Grass Valley and Edius are not affiliated with the maintainers of this page. Feature availability can vary by license and installed update level.

<!-- m:3085db4ba2 -->
