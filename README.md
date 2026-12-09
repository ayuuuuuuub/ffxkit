# FFXKit

**After Effects Preset (`.ffx`) & Project (`.aep`) Downgrader — Web App & Encrypted CEP Extension**

[![Tests](https://img.shields.io/badge/tests-19%20passed-success)](tests/)
[![TypeScript](https://img.shields.io/badge/typescript-7.0-blue)](tsconfig.json)
[![Vite](https://img.shields.io/badge/vite-8.3-purple)](vite.config.ts)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

FFXKit is a client-side binary utility and Adobe After Effects CEP extension for downgrading `.ffx` animation presets and `.aep` project containers across After Effects versions (**AE 2026 down to CS5.5**) with non-destructive RIFX version-gate adjustment.

---

## Features

- **FFX Preset Downgrader (`.ffx`)** — Adjusts the big-endian `uint32` version gate in the `head` chunk while preserving keyframes, bezier easing curves, and plugin parameters.
- **AEP Project Downgrader (`.aep`)** — Downgrades After Effects project containers directly in the browser or inside After Effects.
- **Native Save Picker** — Prompts where to save downgraded files and confirms once written.
- **After Effects CEP Extension (`releases/FFXKit.zxp`)** — Dockable AE panel supporting:
  - One-click **Apply to Selected Layer** in the active composition
  - **Grab Open AE Project** from the active timeline
  - **Anti-Tamper & Encrypted Distribution** (SHA-256 integrity seal, encrypted HTML/JSX, self-defending obfuscated JS)
- **Motion Design Minimalistic Typography UI** — Clean monochrome obsidian interface with architectural hairline grid and kinetic typography.

---

## Repository Structure

```text
FFXKit/
├── releases/
│   ├── FFXKit.zxp              # Encrypted After Effects CEP extension package
│   └── FFXKit.zip              # Same package in .zip format
├── src/                        # React + TypeScript web application & binary engine
├── extension/                  # After Effects CEP extension source
│   └── com.ffxkit.downgrader/
├── scripts/
│   └── package-extension.js    # Encrypts, obfuscates & seals the .zxp/.zip package
├── tests/                      # Vitest test suite (19 tests)
├── index.html
├── package.json
└── vite.config.ts
```

---

## Installing the After Effects Extension (`.zxp`)

1. Download [`releases/FFXKit.zxp`](releases/FFXKit.zxp).
2. Install using **Anastasiy's Extension Manager** or **ZXPInstaller**.
3. If using an unsigned `.zxp`, enable `PlayerDebugMode` (`1`) in your system CSXS preferences:
   - **Windows Registry**: `HKEY_CURRENT_USER\Software\Adobe\CSXS.11` (and `CSXS.12`) -> String `PlayerDebugMode` = `1`
   - **macOS Terminal**: `defaults write com.adobe.CSXS.11 PlayerDebugMode 1`
4. Open After Effects -> **Window -> Extensions -> FFXKit Downgrader**.

---

## Development & Build

```bash
# Install dependencies
npm install

# Run development server (http://localhost:3000)
npm run dev

# Run unit tests
npm test

# Typecheck and build production web app
npm run build

# Build encrypted & tamper-sealed .zxp / .zip extension
npm run package:extension
```

---

## Credits

Crafted by **[Ayub](https://github.com/ayuuuuuuub)**.  
Licensed under the [MIT License](LICENSE).
