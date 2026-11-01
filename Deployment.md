# 📦 Packaging & Distribution Guide

VisualMark Studio compiles into fully standalone desktop executables and installers across Windows, Linux, and macOS without requiring Node.js or Python to be pre-installed on the user's machine.

---

## 🛠️ Build Pipeline Overview

```
[FastAPI Python Code] ──(PyInstaller)──> [server.exe / server Sidecar]
                                                │
[React 18 / Monaco]   ──(Vite Build)───> [dist/ HTML/JS]
                                                │
                                       (Electron-Builder)
                                                │
                    ┌───────────────────────────┼───────────────────────────┐
                    ▼                           ▼                           ▼
            [Windows NSIS Setup]       [Linux AppImage & deb]         [macOS DMG & Zip]
```

---

## 🚀 Step-by-Step Build Instructions

### Step 1: Compile the Python Sidecar Daemon
The FastAPI documentation engine is frozen into a standalone binary (`server.exe` on Windows, `server` on Linux/macOS):

```bash
cd backend
python build_sidecar.py
```

* **Output Artifact:** `frontend/resources/backend-sidecar/server/`
* *Note:* Requires PyInstaller (`pip install pyinstaller`). Automatically applies `chmod +x` permissions on Unix platforms.

---

### Step 2: Build the Frontend Production Assets
Compile the React frontend bundle with Vite:

```bash
cd ../frontend
npm run build
```

* **Output Artifact:** `frontend/dist/`

---

### Step 3: Package the Desktop Application

#### Target A: Windows Setup Installer (NSIS)
Creates a complete per-user setup wizard with Start Menu shortcuts, Desktop icons, auto-updater integration, and `.md` file associations without requiring Administrator elevation:

```bash
npm run electron:dist:win
```
* **Output Artifact:** `frontend/release/VisualMark-Studio-Setup.exe`

#### Target B: Linux (AppImage & Debian Package)
Creates a universal plug-and-play AppImage that runs on any Linux distribution with zero install, plus a `.deb` package:

```bash
npm run electron:dist:linux
```
* **Output Artifacts:** `frontend/release/VisualMark-Studio-<version>-x64.AppImage`, `frontend/release/VisualMark-Studio-<version>-x64.deb`

#### Target C: macOS (Apple Silicon & Intel DMG)
Creates standard drag-and-drop `.dmg` installers and `.zip` archives for both Apple Silicon (`arm64`) and Intel (`x64`):

```bash
npm run electron:dist:mac
```
* **Output Artifacts:** `frontend/release/VisualMark-Studio-<version>-<arch>.dmg`

#### Target D: Build for Current Host OS
```bash
npm run electron:dist
```

---

## 🛡️ Operating System Security Guidance

### Windows SmartScreen
Because VisualMark Studio is open-source and distributed without an expensive corporate EV code-signing certificate, Windows SmartScreen may display an *"Unrecognized app"* warning on initial launch:
* **For Users:** Click **More info** → **Run anyway** to launch the installer.

### macOS Gatekeeper
macOS Gatekeeper blocks unnotarized binaries by default:
* **For Users:** Right-click `VisualMark Studio.app` in `/Applications` → select **Open** → click **Open Anyway**.
* Alternatively, run in Terminal: `xattr -cr /Applications/VisualMark\ Studio.app`

---

*Return to [Home](Home) or continue to [Contributing Guidelines](Contributing).*
