**English** | [简体中文](README.zh-CN.md)

# FocusLens

A macOS screen recorder that automatically zooms in on mouse activity: record your screen with automatic zoom on the cursor, combined with synthetic cursor effects, crop, per-segment speed control, and MP4 / GIF export.

> This repository only publishes **official builds** and release notes. It does not contain source code.
> The source is maintained in a private repository; installers are built by CI and published here.

## Preview

### Automatic zoom-on-cursor recording

▶️ **[Watch the recording effect demo (MP4)](assets/recording-effect.mp4)**

While recording, FocusLens tracks the cursor and automatically zooms into the area you are working on. Click activity is clustered into editable zoom ranges, so the finished video guides the viewer's attention without hand-placed keyframes.

### Editor

![FocusLens editor: background and framing controls on the left, live preview on the right, and a multi-segment speed timeline along the bottom](assets/editor.png)

Everything happens in one window: adjust background, padding, corner radius and shadow on the left, preview in real time on the right, and split, delete or retime individual segments (2.2× shown) on the timeline. Save the project or export to MP4 / GIF from the top right.

## Download

**[⬇️ Download latest](https://github.com/yxw007/FocusLens/releases/latest)**

| File                            | Purpose                                   |
| ------------------------------- | ----------------------------------------- |
| `FocusLens-<version>-arm64.dmg` | Installer (recommended)                   |
| `FocusLens-<version>-arm64.zip` | App archive, used for future auto-updates |
| `latest.json`                   | Version manifest (used by in-app updates) |

Requirements: **macOS 14+, Apple Silicon (arm64)**. Intel Macs and Windows are not supported yet.

## Installation

1. Download `FocusLens-<version>-arm64.dmg`.
2. Open the dmg and drag **FocusLens** into Applications.
3. If macOS says the developer cannot be verified on first launch:
   - **macOS 15+**: open System Settings → Privacy & Security, then click **Open Anyway** at the bottom;
   - **macOS 14**: Control-click the app icon and choose **Open**.
4. Before your first recording, allow FocusLens in System Settings → Privacy & Security → **Screen Recording**, then restart the app.

> Current builds are ad-hoc signed and not notarized by Apple, so the manual step above is required on first launch.
> macOS may ask for Screen Recording permission again after each upgrade for the same reason.

## Features

- Full screen / custom area / window recording modes, floating desktop toolbar and countdown
- Automatic cursor-follow zoom; click clustering generates editable zoom ranges, manual framing supported
- Editor with trim, split, ripple delete, per-segment 0.25–4× speed, undo / redo
- Center crop presets: Original / 16:9 / 9:16 / 1:1, with live preview
- MP4 / GIF export with 4K / 1440p / 1080p / 720p / 480p and 10–60fps
- Recording library: search, rename, multi-select delete, reveal in Finder
- `.focuslens` project file association, double-click to reopen in the editor
- Simplified Chinese / English interface, follows system language

## Release notes

Each Release body contains the changes for that version and installation instructions;
machine-readable version info is available in `latest.json`.

## License

Proprietary software, copyright FocusLens. See [LICENSE](LICENSE).
