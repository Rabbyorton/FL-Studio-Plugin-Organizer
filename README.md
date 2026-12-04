# FL Studio Plugin Organizer

A Windows desktop tool that reorganizes your FL Studio Plugin Database into clean, vendor-named folders — so Effects and Generators are browsable by maker instead of as one flat list.

## Overview

FL Studio's built-in Plugin Manager doesn't provide vendor-based organization out of the box. FL Studio Plugin Organizer is a lightweight companion app that fills that gap: it scans your FL Studio Plugin Database and automatically reorganizes presets into vendor folders for both Effects and Generators, so you can browse your plugins in a clean, logical structure.

Your original FL Studio Plugin Database is never modified — the organized vendor structure is written only to the output folder you choose, so you can safely review it or merge it into your workflow.

## Screenshot

![FL Studio Plugin Organizer](Screenshot%20(86).png)

## Features

- **Automatic vendor grouping** — Effects and Generators (VST / VST3) are arranged into vendor-named folders
- **Reads the real plugin database** — scans FL Studio's `.fst` / `.nfo` / `.png` preset files and their metadata
- **Non-destructive by design** — the source Plugin Database is left untouched; everything is copied to the output folder
- **Live statistics dashboard** — real-time counts for scanned, copied, skipped, and errored items while organizing
- **Modern CustomTkinter UI** — clean, dark desktop interface
- **Portable Windows executable** — a one-file build via PyInstaller; no Python installation required on the target machine

## Tech Stack

- **Language:** Python (`.pyw` entry point, windowed — no console)
- **UI:** CustomTkinter (see `requirements.txt`)
- **Packaging:** PyInstaller, one-file, no-console build (see `Build.bat`)
- **Platform:** Windows, for use with FL Studio's Plugin Database

## Project Structure

```
FL-Studio-Plugin-Organizer/
├── FLPLUGIN-ARRENGER.pyw   # Main application (CustomTkinter GUI + organizer logic)
├── Build.bat               # PyInstaller one-file build script
├── requirements.txt        # Python dependency: customtkinter
├── Screenshot (86).png     # Application screenshot
├── .gitignore
├── LICENSE
└── README.md
```

## Getting Started

### Option 1 — Run the portable executable

Build once (see below) or use a prebuilt executable: run **FL Studio Plugin Organizer** — no Python installation is required on the target machine.

### Option 2 — Run from source

```bash
git clone https://github.com/Rabbyorton/FL-Studio-Plugin-Organizer.git
cd FL-Studio-Plugin-Organizer
pip install -r requirements.txt
pythonw FLPLUGIN-ARRENGER.pyw
```

### Build the executable

On Windows, run:

```bat
Build.bat
```

This invokes PyInstaller with `--onefile --noconsole` and produces `FL Studio Plugin Organizer.exe` in the `dist/` folder.

## Usage

1. **Scan plugins in FL Studio** — first, run FL Studio's Plugin Manager and perform a full scan so your plugin database is up to date.
2. **Run FL Studio Plugin Organizer** — open the app, verify the **Source Path** points to your FL Studio *Installed* plugin database folder, and choose an **Output Path**. By default, a new `Organized_FL_Plugins` folder is created on your Desktop, but you can change this to any location you prefer.
3. **Click "Organize Plugins"** — the app scans your Effects and Generators (VST / VST3), reads the preset metadata, and arranges your `.fst` / `.nfo` / `.png` files into vendor-named folders while showing live statistics for scanned, copied, skipped, and errored items in the CustomTkinter dashboard.
4. **Review and use the organized database** — your original FL Studio Plugin Database remains untouched; the organized vendor structure is written only to the chosen output folder, so you can safely review or merge it into your workflow.

## Current Status

Public repository with a working application: scan, vendor-folder organization, and live statistics are implemented, along with the PyInstaller build script for a portable one-file Windows executable.

## Notes / Limitations

- Windows / FL Studio only — the tool works on FL Studio's Plugin Database format (`.fst` / `.nfo` / `.png`).
- A fresh Plugin Manager scan inside FL Studio is required first, otherwise the database the app reads will be out of date.
- The app copies files; it does not move or delete anything from the source database.
- The main source file is currently named `FLPLUGIN-ARRENGER.pyw`; `Build.bat` references that exact filename, so rename both together if you rename one.

## License

Released under the MIT License — see the `LICENSE` file in this repository.

Copyright © 2026 Rabbyorton.
