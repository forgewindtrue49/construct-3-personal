<h1 align="center">Construct 3 Personal - 2D and 3D Game Engine on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0891b2?style=flat&labelColor=1f2328" alt="Version v1.0"></p>

<p align="center"><i>Construct 3 Personal - event sheet logic, drag and drop editor, one-click export, game development</i></p>

<p align="center"><img src="./assets/cover.png" alt="Construct 3 Personal on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">Quick Setup for Windows</h2>

<p align="center">
  <a href="https://forgewindtrue49.github.io/construct-3-personal/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added the ability to export single-file HTML5 builds with embedded assets directly from the Export dialog.
* Fixed a crash when opening event sheets that referenced a deleted animation on a sprite object.
* Improved project load time for projects with more than 200 event sheets by caching parsed event blocks.
* Updated the bundled NW.js runtime to 0.94.0 for desktop exports, resolving a Windows 11 taskbar icon issue.
* Removed the legacy Advanced Minify toggle from Project Properties, since the standard minifier now covers those cases.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Embedded HTML5 export, event sheet crash fix |
| 2026.1 | 2026-01-14 | NW.js 0.94, faster project load, minifier default |
| 2025.9 | 2025-09-24 | 3D mesh editing tweaks, layout undo fix |
| 2025.8 | 2025-08-19 | Mobile preview over Wi-Fi, font fallback fixes |
| 2025.7 | 2025-07-08 | Timeline editor snapping, keyboard shortcut remap |

## Core features

* Build 2D and 3D games using drag and drop editing and event sheet logic instead of code.
* Export projects to web (HTML5) and mobile (Android, iOS via Cordova) with a single click.
* Choose from over 30 bundled object types including sprites, tilemaps, particles, and 3D shapes.
* Preview projects instantly in a built-in browser or desktop viewer without leaving the editor.
* Animate object properties with the timeline editor and trigger events on keyframes.
* Manage levels, variables, and global assets through the project manager and layout views.
* Support for remappable keyboard, mouse, and gamepad input through the built-in input library.

## Migration from previous versions

Projects saved in 2025.x open directly in 2026.x with no conversion step. The main changes are the removed Advanced Minify toggle in Project Properties (behavior is now always on) and updated NW.js export targets, which means existing desktop export presets should be re-saved before publishing. Event sheet files and layout formats are unchanged.

Before upgrading, copy your project folder to a backup location on Windows, ideally to a separate drive or cloud-synced folder. Then install 2026.x over the existing installation using the Windows installer, which preserves your recent projects list in `%APPDATA%\Construct`. After launch, re-save any desktop export presets so they pick up the new NW.js runtime.

## FAQ
​
### Does the 2026.2 update change how HTML5 exports are packaged?

No change to the default folder export, but there is a new single-file option in the Export dialog. Existing export settings remain valid and no project edits are required.

### Can I open a project created in an older 2019 build?

Yes. Old .c3p files open in 2026.x, and the editor runs a conversion pass on first save. Back up the original file first in case you need to go back.

### Why did my desktop export stop showing the taskbar icon after upgrading?

This was caused by the older NW.js runtime and is resolved in 2026.1 with NW.js 0.94.0. Re-export the project after the update and the icon will appear correctly.

### Is the timeline editor available for existing projects?

Yes. The timeline editor can be added to any project via the layout's timeline bar, regardless of when the project was created. No migration is needed.

## Notes

Construct 3 is a product of Scirra Ltd. Construct, Construct 3, and the Construct logo are trademarks of Scirra Ltd. All other product names and trademarks are the property of their respective owners.

<!-- m:107be133d8 -->
