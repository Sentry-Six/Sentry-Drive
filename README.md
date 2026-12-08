<h1 align="center">Sentry Drive</h1>

<p align="center">
  <strong>Your drives, visualized.</strong><br>
  Drive routes. FSD tracking. All local. Privacy-first.
</p>

<p align="center">
  <a href="https://github.com/Sentry-Six/Sentry-Drive/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Sentry-Six/Sentry-Drive"></a>
  <a href="https://discord.gg/9QZEzVwdnt"><img alt="Discord" src="https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white"></a>
  <a href="https://opencollective.com/sentry-six"><img alt="Open Collective" src="https://img.shields.io/badge/Open%20Collective-donate-7FADF2?logo=opencollective&logoColor=white"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/License-MIT-yellow.svg"></a>
</p>

---

Sentry Drive by Sentry Six is a desktop app for visualizing and analyzing your drive history. Meant to be used in conjunction with Sentry USB or TeslaUSB, you can track your self-driving stats, distance driven, drives made, etc. all on your computer! Simply point it to your TeslaCam folder and start processing. See every drive - where you used Full Self Driving, every disengagement, duration, average and max speed, and more!

Sentry Drive is one of the free tools from the [Sentry Six](https://sentry-six.com) project, alongside [Sentry Studio](https://github.com/Sentry-Six/Sentry-Six) (desktop TeslaCam viewer), [Sentry USB](https://github.com/Sentry-Six/Sentry-USB-Rusty) (Raspberry Pi smart dashcam drive), [Dash USB](https://github.com/Sentry-Six/Dash-USB) (Raspberry Pi USB drive for GM vehicles), and [Sentry Connect](https://sentry-six.com/sentry-connect/) (iPhone companion app for Sentry USB). Not affiliated with Tesla, Inc. Unrelated to the Sentry (sentry.io) error-monitoring service.

<img width="2560" height="1369" alt="Sentry Drive showing drives on a map" src="https://github.com/user-attachments/assets/ed8af61f-33b4-4b83-82c3-413977013d15" />

## How It Works
Sentry Drive works by taking advantage of the SEI data embedded in TeslaCam files! By reading that data, we extract and process that data so that your drives are overlaid on top of a map. The data shares information such as GPS data, self-driving state, speed, pedal presses, and more. Your drive data is processed and stored locally on your computer and is never uploaded to us. A few optional, clearly-labeled features do contact third-party services when you use them — see [Privacy & Data](#privacy--data) below.

## Features
- **Visualize your Recent Drives**
<br> With TeslaUSB, Sentry USB, and Tesla's 2025 Holiday Update (2025.44.25 or newer), you can save and visualize your drives. Every single one.
- **Visualize your Charging Stops**
<br> Using Sentry USB's BLE telemetry feature, you can track and see every charging stop you make - whether at home or at a Supercharger.
- **Check Drives (ALPHA)**
<br> Using the public OSRM routing service (router.project-osrm.org), attempt to fix drives that may be broken. You can also check for previous Summon driving.
<br> **Note:** _Feature is currently in ALPHA and may not work as expected. Bridged gaps will appear as manual._
- **Full Self Driving Analytics**
<br> Track your FSD usage - even with Hardware 3.
- **Drive Tagging**
<br> Add tags to your drives for your organization.
- **Drive Timelines**
<br> Observe each drive in detail at your own pace - up to 10x speed.
- **Import from 3rd Party Sources**
<br> Import your drives from Tessie or Teslascope for a more extensive drive history!
<br> **Note:** _Imported drives do not affect FSD score._
- **Privacy Zones**
<br> Draw a circle around Home, Work, or any other spot, then remove the drives that start or end inside it.

### Sentry USB-Compatible
Running Sentry USB? You can import your drive data! Simply locate your drive-data.json and load it! If it's in your TeslaCam folder, it'll automatically locate and load it for you. Any telemetry included in your drive-data.json is also loaded, such as location and state of charge!

## Platforms
This application is available for Windows 10 or later, macOS 13 or later, and Linux on x64 (AppImage and .deb). [Check the releases tab](https://github.com/Sentry-Six/Sentry-Drive/releases) for the latest version:

- Windows: `Sentry-Drive-Setup-<version>.exe`
- macOS: `Sentry-Drive-<version>-universal.dmg`
- Linux: `Sentry-Drive-<version>.AppImage` or `sentry-drive_<version>_amd64.deb`

The Mac version is one universal download that runs natively on Apple silicon and Intel Macs. It is signed and notarized by Apple, so it opens normally.

## Privacy & Data
Sentry Drive is local-first: your TeslaCam footage, SEI telemetry, GPS data, tags, and analytics live only on your computer and are never uploaded to us. The following features do communicate with third parties, and only as described:

- **Map tiles** — Drives are drawn on an OpenStreetMap map served by our map server at tiles.sentryusb.com (built with [VersaTiles](https://versatiles.org)). Because the tiles requested depend on where your drives took place, the map server sees your approximate drive locations as part of normal map rendering.
- **Reverse Geocoding** — Your departure and arrival locations are determined using GPS points from your drive data OR from your Tesla's own geocoding. Geocoding is determined via [Nominatim](https://nominatim.openstreetmap.org), OSM's geocoder, by default; you can choose a different provider in Settings > Location Labels.
- **Fix Broken Drives (OSRM)** — When you use this feature, drive coordinates are sent to the public [OSRM](https://project-osrm.org/) (Open Source Routing Machine) routing service to reconstruct missing route segments.
- **3rd Party Import** — When you import from Tessie or Teslascope, the app connects to the respective service using an API token you provide to fetch your drive history. That data is governed by your relationship with [Tessie](https://tessie.com/privacy) and [Teslascope](https://teslascope.com/legalese/privacy).
- **Supercharger Catalog Refresh** — Superchargers are identified from a bundled OpenStreetMap snapshot. If you choose to refresh the catalog in Settings, the app downloads updated charger locations from the public OpenStreetMap Overpass API.
- **Updates** — The app checks GitHub Releases (and the changelog on GitHub) for new versions. Update checks contact only GitHub.

This is a summary; the full Sentry-Six Privacy Policy is at [sentry-six.com/privacy](https://sentry-six.com/privacy).

## Development
Sentry Drive is a [Tauri 2](https://tauri.app) app: a Rust backend (`src-tauri/`) with a web UI (`src/renderer/`). You need [Node.js](https://nodejs.org) 24, [Rust](https://rustup.rs) (stable), and the [Tauri prerequisites](https://tauri.app/start/prerequisites/) for your OS (on Linux: `libwebkit2gtk-4.1-dev`, `librsvg2-dev`, `libayatana-appindicator3-dev`, `patchelf`, `libdbus-1-dev`).

```bash
npm ci                 # Tauri CLI
npm run dev            # run the app
npm test               # renderer and drive-calc tests (Node)
cargo test --manifest-path src-tauri/Cargo.toml --lib   # backend tests
npm run build          # release build for this machine (add -- --target universal-apple-darwin for one Mac app)
```

- `THIRD-PARTY-NOTICES.txt` holds Sentry Drive's license and those of the libraries, fonts, map data and Rust crates it's built with. It ships with every package and opens from Settings › Support › Licenses. After changing dependencies, run `python3 -I scripts/third-party-notices.py` (CI checks it's current).
- `npm run update:superchargers` regenerates the bundled Supercharger catalog (`assets/tesla-superchargers.json`) from OpenStreetMap.
- Releases are built by `.github/workflows/build.yml` when a GitHub release is published. Besides the installers and the Tauri updater manifest (`latest.json`), it publishes `latest-mac.yml`, `latest.yml` and `latest-linux.yml` so installs of the old Electron version (1.6.x and earlier) update straight to the current version.

## Support

Sentry Six is built by a small volunteer team. Donations through [Open Collective](https://opencollective.com/sentry-six) pay for our server, domains and Apple Developer account, and the rest goes to the hardware we test on. Every expense is public.

## Credits
Originally created by [JeffFromTheIRS](https://github.com/JeffFromTheIRS), derived from the [Sentry USB project](https://github.com/Sentry-Six/Sentry-USB-Rusty). UI made with the help of Claude.
