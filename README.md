# Device Configurator

Android app for configuring MIKIsoft Bluetooth LE devices and updating their firmware.

It connects to one device at a time. It identifies the device from the firmware it runs and shows the matching screen:

- **DirMine** (firmware *Alpha* / *Omega*): live state, battery, actions, RF code learning, configuration, EEPROM erase.
- **OTA bootloader** (firmware *Orion*): firmware update from a file or from GitHub releases.

## Features

- **Scan**: lists nearby devices. *Supported only* hides everything that isn't a supported device.
- **Connect**: opening a device connects to it, and going back disconnects. When a device restarts (switching between application and bootloader, or after an EEPROM erase), the app reconnects by itself.
- **DirMine**:
  - Arm, disarm, toggle arm, rearm and trigger. Trigger asks for confirmation.
  - Learn RF codes for each action and clear learned codes.
  - **Basic settings**: battery type, LED brightness, buzzer volume, startup learn window, fire on power-down.
  - **Advanced settings** (behind a switch): servo, PIR, timing and radio (mode, FSK channel, wake-on-radio).
  - Battery shown as voltage or estimated percentage, depending on the battery type.
  - *Restart into bootloader* for a firmware update.
  - *Erase EEPROM* resets all settings and learned codes to factory defaults, after a warning.
- **Firmware update**:
  - Pick a package (`.zip` with `package.json`) from the phone, or download one from the releases of [mikisoft17/DirMineBLE](https://github.com/mikisoft17/DirMineBLE).
  - Release notes and the package changelog can be viewed before flashing.
  - Release candidates (`_RC`) need an extra confirmation.
  - Packages are checked before flashing: size, SHA-256, flash range, and that they support the device's hardware.
  - After flashing, the app can start the new firmware and check that the device reports the expected version.

## Requirements

- Android 10 (API 29) or newer, with Bluetooth LE.
- **Permissions**: *Nearby devices* (Bluetooth) on Android 12 and newer; *Location* on Android 10–11, which Android requires for Bluetooth scanning there. Internet is used only to read firmware releases from GitHub.

## Installation

1. Download `DeviceConfigurator-<version>-release.apk` from the [Releases](../../releases) page.
2. Open it on the phone. Android asks to allow installing apps from this source (your browser or file manager); allow it.
3. Google Play Protect may warn that the app is from an unknown developer. Choose to install anyway.

Updates are installed the same way, over the existing app. The app doesn't check for updates itself, so check the Releases page for new versions.
