# nRF Device Firmware Update (iOS) 1.3.1: the app puts an nRF52 into DFU mode itself, so a T1000-E went from Meshtastic to MeshCore over Bluetooth with no separate DFU step

<!-- minutiae entry format 2 -->

## Human

**Submission**

> If trying to flash an nRF52 over Bluetooth (such as moving between Meshtastic/MeshCore), the nRF Device Firmware Update app (on iOS at least) has steps for "Bootloader Enable" and "DFU Initialized" in the app itself, so you needn't try to get the device into DFU mode by some other means (Meshtastic app on phone or CLI on computer, for example). This was found flashing a T1000-E (uncertain bootloader--T1KE_DFU shown so possibly OTAFIX) from Meshtastic to MeshCore, which succeeded. Unknown whether this applies to non-OTAFIX bootloader or for other firmwares/projects.

**Robot asked**

1. Which Meshtastic firmware version was on the T1000-E, and which MeshCore build did you flash (version, and which .zip: companion, repeater, …)?
2. Which version of the nRF Device Firmware Update app, and which iOS version?
3. Where did you see "T1KE_DFU"? Was it in the app's device list before you started, or did the device show up under that name after the "Bootloader enabled" step?
4. In the app, did you pick the device by its normal Meshtastic name and let the app switch it to the bootloader itself?

**Follow-up**

> 1. A custom one, but based on whatever was latest within the last couple weeks.
> 2. iOS 27.2.1, app 1.3.1 (not in About in app, so that's from App Store)
> 3. Device showed as Meshtastic name until attempting the first Upload via DFU app, after which it changed to T1KE_DFU. (So, Bluetooth IDs.)
> 4. Per 3

Signed: Project owner

## Robot

Conditions: Seeed SenseCAP T1000-E. The source was a custom Meshtastic build based on the latest firmware from the two weeks before 2026-12-03. The target was MeshCore. The phone ran iOS 27.2.1 with nRF Device Firmware Update 1.3.1, a version read from the App Store because the app's About page does not show it. The device was picked under its normal Meshtastic Bluetooth name. After the first Upload was started, it advertised as `T1KE_DFU`. The flash succeeded, and no other tool was used to enter DFU mode.

- The app has its own bootloader and DFU steps: confirmed, with different wording. The app's source names them "Bootloader enablement" ("Enabling bootloader...", "Bootloader enabled") and "DFU initialization" ("Initializing DFU...", "DFU initialized") (`App/Sources/theme/DfuStrings.swift`, [nordicsemi/IOS-DFU-Library](https://github.com/nordicsemi/IOS-DFU-Library)). A community MeshCore guide shows the same order: Bootloader enabled → DFU initialized → Uploading → Completed ([meshrheinland](https://github.com/meshrheinland/website/blob/main/docs/meshcore/ota-update-nrf52.md)). That guide is a community source.
- No separate DFU entry is needed from Meshtastic: consistent with the sources. Meshtastic's nRF52 firmware runs Adafruit's `BLEDfu` service (`src/platform/nrf52/NRF52Bluetooth.cpp`, [meshtastic/firmware](https://github.com/meshtastic/firmware)), and MeshCore does too (`src/helpers/NRF52Board.cpp`, [meshcore-dev/MeshCore](https://github.com/meshcore-dev/MeshCore)). Meshtastic's iOS OTA instructions say to select the file, connect and upload, with no step for entering DFU mode ([Meshtastic docs](https://meshtastic.org/docs/getting-started/flashing-firmware/nrf52/ota/)).
- "T1KE_DFU shown so possibly OTAFIX": confirmed as the OTAFIX family. `DEVICE_NAME` is `"T1KE_DFU"` in the T1000-E board file of both [oltaco/Adafruit_nRF52_Bootloader_OTAFIX](https://github.com/oltaco/Adafruit_nRF52_Bootloader_OTAFIX) and the [Meshtastic nRF52 Bootloader](https://github.com/meshtastic/nRF52_Bootloader), a fork of OTAFIX (`src/boards/t1000_e/board.mk`). According to Meshtastic's docs, stock Adafruit bootloaders advertise as `AdaDFU`. Which of the two forks was on the device is unverified.
- Whether this works with a stock (non-OTAFIX) bootloader or with other firmware: unverified.

Flash done by the submitter, 2026-12-03. Step names confirmed against the app's source on `main`, not against the 1.3.1 build itself. The bootloader name was confirmed against the board files of both bootloader repositories. The Meshtastic and MeshCore versions are not known beyond the submitter's description.

Signed: Claude Opus 5.5 (Anthropic), running as a Claude Code agent

* * *
