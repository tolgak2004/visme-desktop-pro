<h1 align="center">Visme Desktop Pro - Presentation and Infographic Studio for Windows 10/11</h1>

<p align="center"><i>Visme Desktop Pro builds slide decks, infographics, and social graphics from drag-and-drop templates with charts and animation timelines. This page documents hardware requirements, configuration paths, export formats, keyboard shortcuts, CLI flags, and troubleshooting for administrators and power users deploying the desktop client.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-23a5d5?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Visme Desktop Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://tolgak2004.github.io/visme-desktop-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#format-comparison">Format Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Visme Desktop Pro is the Windows client for the Visme content platform. It bundles the template library, chart engine, and animation timeline into a local application so projects can be authored offline and synced afterward.

### What It Does

The client renders scenes on a WebView2 canvas, manages a local project cache, and rasterizes or vectorizes output on export. Design assets are pulled from the cloud library once and cached under `%LOCALAPPDATA%` for offline reuse.

### Who It Is For

People who prepare recurring decks, training infographics, or social posts and want local file access, deterministic exports, and scriptable batch rendering. IT admins use the MSI and registry settings to standardize installs across managed fleets.

### What Ships in the Build

The installer delivers the main executable (`VismeDesktop.exe`), a headless helper (`visme-cli.exe`), a signed MSIX/EXE pair for per-user or machine-wide install, and a bundled font set. No external runtimes are required beyond the WebView2 Evergreen Runtime.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 21H2 (build 19044) | Windows 11 23H2 |
| CPU | 4-core x64, 2.0 GHz | 8-core x64, 3.0 GHz |
| RAM | 8 GB | 16 GB |
| GPU or display | DirectX 11, 1366x768 | DirectX 12, 1920x1080 |
| Storage | 4 GB free, SSD preferred | 15 GB free on NVMe |
| WebView2 | Evergreen Runtime 110+ | Evergreen Runtime current |

## Key Features

* **Offline Project Cache** , stores scenes and assets locally so edits continue without a network connection.
* **Template Insertion** , drags a library template onto the canvas and inherits the current theme palette.
* **Data-Driven Charts** , binds CSV or pasted tables to bar, line, and pie widgets with live refresh.
* **Animation Timeline** , keyframes object entry, exit, and motion paths per slide.
* **Batch Export** , renders a project or a folder of projects to PNG, PDF, or HTML in one queue.
* **Interactive HTML Output** , packages animations and hover states into a single self-contained HTML bundle.
* **Team Asset Library** , pulls shared brand colors, fonts, and logos from the linked workspace.
* **Presentation Mode** , presents full-screen with speaker notes on a secondary display.

## Configuration

| Path | Purpose |
| --- | --- |
| `%LOCALAPPDATA%\Visme\Pro\cache` | Rendered thumbnails, template previews, decoded assets |
| `%APPDATA%\Visme\Pro\settings.json` | Per-user preferences, keybinds, recent projects |
| `%APPDATA%\Visme\Pro\projects` | Default local project store when offline sync is disabled |
| `%PROGRAMDATA%\Visme\Pro\policies.json` | Machine-wide policy overrides pushed by IT |
| `%LOCALAPPDATA%\Visme\Pro\logs` | Rotating diagnostic logs per session |
| `%PROGRAMDATA%\Visme\Pro\fonts` | Fonts installed for all users by the MSI |

| Setting | Default | Notes |
| --- | --- | --- |
| Auto-start on login | Disabled | Toggle in Preferences, General; writes a Run key |
| Update channel | Stable | Options: Stable, Beta, Pinned; Pinned ignores auto-update |
| Log level | Info | Debug and Trace persist extra session data |
| Telemetry | Basic | Options: Off, Basic, Full; Off disables usage pings |
| Offline project store | Enabled | Disable to force cloud-only storage |
| Hardware acceleration | Enabled | Toggle if canvas flickers on older GPUs |
| Export DPI | 150 | Range 72 to 600; PDF honors DPI, HTML uses CSS pixels |

## Format Comparison

| Export Format | Output type | Typical file size (10 slides) | Animation support | When to pick |
| --- | --- | --- | --- | --- |
| PNG (per-slide) | Raster images | 4 to 9 MB | None | Slide thumbnails, LMS uploads |
| PDF | Vector plus raster mix | 2 to 6 MB | None | Print handouts, email attachments |
| Interactive HTML | Self-contained bundle | 8 to 20 MB | Full timeline | Web sharing, kiosk playback |
| MP4 (beta) | Video render | 30 to 90 MB | Full, fixed frame rate | Social reels, recorded walkthroughs |
| SVG (charts only) | Vector | 40 to 300 KB | None | Embedding charts in web pages |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| New project | Ctrl+N |
| Open project | Ctrl+O |
| Save project | Ctrl+S |
| Export current project | Ctrl+E |
| Duplicate selected object | Ctrl+D |
| Group selection | Ctrl+G |
| Bring forward | Ctrl+] |
| Toggle presentation mode | F5 |
| Toggle grid and guides | Ctrl+' |
| Zoom to fit canvas | Ctrl+0 |
| Insert chart widget | Ctrl+Shift+C |

## Command-Line Options

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--export` | file path | Exports a project to the format inferred from extension |
| `--format` | `png`, `pdf`, `html`, `mp4` | Overrides the export format |
| `--batch` | folder path | Renders every project in a folder sequentially |
| `--dpi` | integer | Sets raster export resolution |
| `--offline` | none | Skips sync and asset fetch during export |
| `--log-level` | `info`, `debug`, `trace` | Sets verbosity for the helper session |
| `--profile` | folder path | Uses an alternate user profile directory |
| `--version` | none | Prints client and helper version strings |

```bash
visme-cli.exe --batch "C:\Decks\Q3" --format pdf --dpi 200 --offline --log-level debug
```

| Exit Code | Meaning |
| --- | --- |
| 0 | Export completed successfully |
| 2 | Invalid flag or argument |
| 3 | Project file missing or corrupt |
| 4 | WebView2 runtime not detected |
| 5 | Export aborted by license or policy |

## Troubleshooting

### Blank canvas after launch

The editor shows the toolbar but the canvas area renders white or blank.

1. Confirm the WebView2 Evergreen Runtime is installed and current.
2. Disable Hardware acceleration in Preferences and restart the client.
3. Delete the contents of `%LOCALAPPDATA%\Visme\Pro\cache`.
4. Launch with `visme-cli.exe --log-level debug` from the same install and inspect `%LOCALAPPDATA%\Visme\Pro\logs`.

### Export hangs at 95 percent

PDF or HTML export stalls at the final packaging stage.

1. Run the same export with `--offline` to rule out a stalled asset fetch.
2. Verify free space on the drive holding the export destination.
3. Remove linked charts bound to remote CSV sources and re-export.
4. Delete partial output files in the destination folder before retrying.

### Sync conflict after offline editing

A project edited offline shows a duplicate or merge warning on reconnect.

1. Open the conflict dialog and choose Keep Local or Keep Cloud per file.
2. If the dialog is missing, inspect `%APPDATA%\Visme\Pro\projects` for `.conflict` copies.
3. Re-enable the Offline project store only after the merge resolves.

### Fonts render differently on another PC

Text reflows or falls back when the deck opens on a different machine.

1. Use only fonts marked as bundled in the font picker.
2. Export to PDF to lock layout before sharing.
3. Install shared fonts from `%PROGRAMDATA%\Visme\Pro\fonts` on the recipient machine.

## FAQ

### Can Visme Desktop Pro open projects created in the browser version?

Yes. Cloud-synced projects appear automatically once signed in. Projects saved only in browser local storage must be exported as a project bundle and imported through File, Import.

### How are team brand assets distributed to managed machines?

Admins drop brand color, font, and logo definitions into `%PROGRAMDATA%\Visme\Pro\policies.json`. On next launch the client loads the policy file and overrides per-user library defaults.

### Does interactive HTML export require an internet connection to view?

No. The HTML bundle embeds fonts, images, and the animation runtime, so it plays from a local folder or USB drive. External links inside slides still require network access.

## Notes

Visme is a trademark of its respective owner. Visme Desktop Pro is distributed by its publisher; Windows, WebView2, and DirectX are Microsoft marks. Behavior described here reflects the current stable channel and may differ in Beta or Pinned builds.