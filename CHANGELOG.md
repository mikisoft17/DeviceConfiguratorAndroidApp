# Changelog

All notable changes to Device Configurator are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.1] - 2026-12-29

### Changed
- New app icon: the MIKIsoft robotic dog with a cogwheel, also as a themed icon on Android 13 and newer.
- The event log on the device screens is shown only in debug builds.

## [1.0.0] - 2026-12-29

First release.

### Added
- Scan for nearby devices, with a *Supported only* filter for DirMine and OTA bootloader devices.
- Device identification from Device Information: DirMine (firmware Alpha / Omega) and OTA bootloader (Orion).
- One device at a time: opening a device connects, going back disconnects. When a device restarts, the app shows *Reconnecting* and reconnects by itself, for up to 30 s.
- DirMine:
  - Live state and motion, battery as voltage or estimated percentage depending on the battery type.
  - Arm, disarm, toggle arm, rearm, trigger, RF code learning and clearing.
  - Configuration with basic settings (battery type, LED brightness, buzzer volume, startup learn window, fire on power-down) and advanced settings (servo, PIR, timing, radio).
  - EEPROM erase, restart into bootloader.
- OTA bootloader:
  - Firmware update from a package file or from GitHub releases of mikisoft17/DirMineBLE.
  - Release notes and changelog viewer.
  - Release candidate confirmation, package and hardware compatibility checks.
  - Optional start of the new firmware with a version check.

[Unreleased]: https://github.com/mikisoft17/AndroidApp/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/mikisoft17/AndroidApp/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/mikisoft17/AndroidApp/releases/tag/v1.0.0
