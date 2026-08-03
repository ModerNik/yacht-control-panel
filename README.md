# Yacht Control Panel

A dashboard app for monitoring and controlling yacht systems — position, tanks, power, engines, environment, climate and alerts — from your phone, tablet, or the helm.

<p>
  <a href="https://github.com/ModerNik/yacht-control-panel/releases/latest">
    <img alt="Download on the App Store" src="https://tools.applemediaservices.com/api/badges/download-on-the-app-store/black/en-us?size=250x83" height="55">
  </a>
  <a href="https://github.com/ModerNik/yacht-control-panel/releases/latest">
    <img alt="Get it on Google Play" src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" height="55">
  </a>
</p>
<p>
  <a href="https://github.com/ModerNik/yacht-control-panel/releases/latest">
    <img alt="Download for Windows" src="https://img.shields.io/badge/Windows-Download-0078D6?style=for-the-badge&logo=windows&logoColor=white">
  </a>
  <a href="https://github.com/ModerNik/yacht-control-panel/releases/latest">
    <img alt="Download for macOS" src="https://img.shields.io/badge/macOS-Download-000000?style=for-the-badge&logo=apple&logoColor=white">
  </a>
  <a href="https://github.com/ModerNik/yacht-control-panel/releases/latest">
    <img alt="Download for Linux" src="https://img.shields.io/badge/Linux-Download-FCC624?style=for-the-badge&logo=linux&logoColor=black">
  </a>
</p>

---

## Table of contents

- [Yacht Control Panel](#yacht-control-panel)
  - [Table of contents](#table-of-contents)
  - [What it is](#what-it-is)
  - [How it works](#how-it-works)
  - [Main features](#main-features)
  - [Platforms](#platforms)
  - [Download](#download)
  - [License](#license)

## What it is

Yacht Control Panel is a single dashboard that replaces the scatter of gauges, panels, and switches on a boat's helm with one screen. It's built around one idea: **the chart is the app** — a live map fills the screen at all times, and everything else (tanks, power, engines, climate, alerts, logbook, documents) opens as a sheet in front of it rather than replacing it. Close the sheet and you're back to the chart, never a blank loading screen.

It ships as one codebase, three ways:

- **Desktop app** for the helm computer or a nav-station tablet running Windows, macOS, or Linux.
- **Mobile app** for a phone or tablet anywhere on board (iOS and Android).
- **Web app**, for a browser-based instance running on an onboard server or NAS.

## How it works

The panel is organized around the systems that actually matter on a boat:

- **Navigation** — position, speed over ground, heading, depth, and wind on a live chart, plus a passage logbook with season-level trip aggregates.
- **Documents** — vessel paperwork and its validity/expiry status.
- **Alerts** — configurable thresholds that surface problems across all of the above instead of making you go looking for them.

A **widget system** lets each person configure their own home screen from a catalogue of readouts (anchor watch, speed, depth, wind, heading, battery, tanks, engines, conditions, trip, power, circuits) in two sizes, added, removed, and reordered freely — the layout is remembered per device.

Everything is unit-aware: switch between metric and imperial (depth, volume, temperature, speed, distance) and every screen updates consistently, because unit conversion happens in one place rather than scattered across components. Light/dark theme and English/Russian are both supported, chosen automatically from the OS but overridable.

> **Current state:** this is a standalone dashboard shell — it isn't wired to a boat's NMEA network or sensors yet. Every reading you see today is realistic mock data standing in for that live feed. The UI, unit system, and layout are the finished product; the data source is the next milestone.

## Main features

- **Always-on chart** — the map never unmounts; every page is a sheet layered in front of it.
- **Configurable widget dashboard** — pick, size, and reorder the readouts you care about.
- **Full system coverage** — tanks, power, engines, climate, conditions, documents, and a passage logbook in one app.
- **Threshold-based alerts** — configurable per-system, so problems surface instead of hiding in a sub-menu.
- **Unit, theme, and language switching** — metric/imperial, light/dark, English/Russian, applied consistently everywhere.
- **One app, every device** — desktop, mobile, and web share the same codebase and the same feature set.
- **Self-updating desktop app** — Windows, macOS, and Linux builds check for and install new versions automatically.

## Platforms

| Platform | Formats |
| --- | --- |
| Windows | `.exe` installer (NSIS) |
| macOS | `.dmg`, `.zip` (Apple Silicon) |
| Linux | `.AppImage`, `.deb` |
| Android | `.apk` (Google Play listing planned) |
| iOS | `.ipa` (App Store listing planned) |

## Download

Grab the latest build for your platform from the [Releases page](https://github.com/ModerNik/yacht-control-panel/releases/latest). All builds on this repo are produced from the app's source and published here automatically when a new version is tagged.

## License

Proprietary — All Rights Reserved. This software is not open source; the binaries here are made available for download and use, but the source code is not licensed for reuse, modification, or redistribution.
