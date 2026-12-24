<div align="center">

<img src="FocusFlow/src-tauri/icons/icon.png" width="84" alt="">

# FocusFlow

**Screen recording that edits itself**

[![Release](https://img.shields.io/github/v/release/UmarAlMukhtar/FocusFlow?color=111111)](https://github.com/UmarAlMukhtar/FocusFlow/releases)
[![Downloads](https://img.shields.io/github/downloads/UmarAlMukhtar/FocusFlow/total?color=111111)](https://github.com/UmarAlMukhtar/FocusFlow/releases)
[![Platform](https://img.shields.io/badge/platform-Windows-111111)](#install)
[![License](https://img.shields.io/github/license/UmarAlMukhtar/FocusFlow?color=111111)](LICENSE)

[Website](https://focusflow.demosnap.tech/) | [Download](https://github.com/UmarAlMukhtar/FocusFlow/releases) | [Demo video](https://youtu.be/NfqgOWDMl8A) | [Slides](https://gamma.app/docs/Turn-Raw-Recordings-Into-Polished-Tutorials-Automatically-qjdjzxy1zv4jb4f) | [Roadmap](docs/ROADMAP.md)

![A recording that FocusFlow zoomed and panned by itself](docs/gifs/demo.gif)

</div>

FocusFlow records your screen on Windows, remembers where you click and drag, and turns that into zooms, pans and click ripples when you export. You get a finished tutorial or demo as an MP4 without opening a video editor. Everything happens on your computer, there is no account and no upload.

## Install

1. Download the `.msi` from the [releases](https://github.com/UmarAlMukhtar/FocusFlow/releases).
2. Run it and open FocusFlow from the Start menu.

FFmpeg is included, you don't have to set it up.

> [!NOTE]
> The installer is not code-signed yet, so Microsoft Defender SmartScreen may warn you. You can read the source code here first. If you trust the release, choose **More info**, then **Run anyway**.

## Use it

<img height="54" src="https://art.maximjsx.com/api/keys?keys=ctrl%2Bshift%2Br&look=dark&height=64" alt="Ctrl + Shift + R"> starts a recording, <img height="54" src="https://art.maximjsx.com/api/keys?keys=ctrl%2Bshift%2Bs&look=dark&height=64" alt="Ctrl + Shift + S"> stops it.

1. Choose what to record: the screen, a region you draw, or one window.
2. Press **Record**. A countdown runs from 3, then the recording starts.
3. Click and drag through your workflow as usual.
4. Stop, then press **Export**. The result is `edited.mp4` in the folder of that session.

| Record | Export |
|---|---|
| ![Recording in progress](docs/screenshots/recording-state.png) | ![Export with its progress](docs/screenshots/export-state.png) |
| **Start screen** | **Files of a session** |
| ![FocusFlow start screen](docs/screenshots/main-ui.png) | ![Session folder with the clicks, the timeline and both videos](docs/screenshots/edited-video.png) |

| Mode | Records | Good for |
|---|---|---|
| Screen | The whole primary monitor | Work across several apps |
| Region | A rectangle you draw | Leaving out toolbars or private parts of the screen |
| Window | One app window, even while you move it | Demos of a single app, clicks outside it are ignored |

## How a recording becomes a video

```mermaid
flowchart LR
    R["Recording"] --> V["screen.mp4"]
    R --> C["clicks.json<br/>drags.json"]
    C -->|"actions within 300 ms are merged"| T["timeline.json"]
    T --> F["FFmpeg filters<br/>zoom, pan, ripples"]
    V --> F
    F --> E["edited.mp4"]
```

The camera zooms in 2.3x by default and eases in and out of every move. Zoom strength and the speed of zooms and pans can be changed in the settings.

<details>
<summary>What the export does step by step</summary>

1. Camera positions are calculated from `timeline.json` with ease-in-out cosine curves, including the zoom level and the x and y offsets.
2. A filter script for FFmpeg is written: `trim` and `setpts` for the segments, `zoompan` for the camera, and drawing filters for the click ripples.
3. The bundled FFmpeg runs that script and reports its progress to the app. `edited.mp4` only appears once it is complete.

</details>

<details>
<summary>Architecture</summary>

```mermaid
flowchart TD
    subgraph Frontend [React frontend]
        UI[React UI] -->|IPC invokes| Cmds[Tauri commands]
        Events[Tauri event listener] -->|State updates| UI
    end

    subgraph Backend [Tauri Rust backend]
        Cmds --> StateMachine[Recorder state machine]
        StateMachine --> RecService[Recorder service]
        RecService --> CaptureScreen[FFmpeg screen capture]
        RecService --> CaptureWin[windows-capture API]
        RecService --> ClickHook[Global mouse hook]
        ClickHook --> JSONStore[clicks.json and drags.json]
        CaptureScreen & CaptureWin --> VideoStore[screen.mp4]
        JSONStore --> TimelineGen[Timeline compiler]
        TimelineGen --> TimelineJSON[timeline.json]
        TimelineJSON & VideoStore --> ExportService[Export service]
        ExportService --> FFmpegScript[FFmpeg filter compiler]
        FFmpegScript -->|FFmpeg executable| MP4[edited.mp4]
        ExportService -->|Progress events| Events
    end
```

The frontend is React, TypeScript, Tailwind CSS and Vite, the backend Rust with Tauri v2. Screen and region recording use FFmpeg, window recording uses the Windows Graphics Capture API through `windows-capture`. Mouse events come from a global Windows hook. More in [docs/architecture.md](docs/architecture.md).

</details>

## Limits

- Version 0.1.1 records no sound. Microphone recording is finished in this repository and planned for 0.2.0, system audio for 0.3.0.
- If you make a window larger while recording it, the new area may stay black.
- The timeline can't be edited by hand yet.
- Windows only, there is no macOS or Linux version.

Everything that is planned is in the [roadmap](docs/ROADMAP.md).

## Contributing

[CONTRIBUTING.md](CONTRIBUTING.md) covers the setup, the code style and what to test, [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) the prerequisites and build commands.

<details>
<summary>Release checklist for maintainers</summary>

- [ ] Run `cargo check` from `FocusFlow/src-tauri/`.
- [ ] Run `cargo build` from `FocusFlow/src-tauri/`.
- [ ] Run `pnpm run build` from `FocusFlow/`.
- [ ] Run `pnpm tauri build` from `FocusFlow/`.
- [ ] Record and export a session with the microphone on.
- [ ] Record and export a session with the microphone off.
- [ ] Generate and publish a SHA256 checksum for the MSI installer.

</details>

<div align="center">
<sub><a href="LICENSE">MIT</a> | Maintained by <a href="https://umaralmukhtar.dev/">Umar Al Mukhtar Ibrahimkutty</a></sub>
</div>
