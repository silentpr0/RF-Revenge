# RF Revenge for RF-Clown

![RF Revenge identity](assets/rf-revenge.png)

RF Revenge is independent firmware for the ESP32-based RF-Clown V2 device. It supports an SSD1306-class OLED, status LED, three buttons, and up to three nRF24 radios.

## Origin and hardware credit

I bought an RF-Clown 2.0 to explore RF gadgets. I considered the hardware good and wanted different firmware for my personal requirements, so I wrote this firmware from scratch for the documented device. I used original project material only as a hardware and pinout reference. After my own testing, I decided to share this work with the community.

Thank you to [CiferTech and the RF-Clown project](https://github.com/cifertech/RF-Clown) for documenting the hardware. RF Revenge is an independent firmware project, not a statement about the quality of the original firmware. The projects document different user-facing choices: RF-Clown documents its BLE/Bluetooth-oriented hardware project, Arduino and precompiled-binary flashing flow, and mode-indicating LED; RF Revenge documents a PlatformIO build, host checks, explicit-port flashing, diagnostics, NVS-backed settings, passive Wi-Fi proximity, management-frame test controls, 2.4 GHz JAM controls, and bounded safety controls.

![Board](assets/board.png)

## Current capabilities

- **2.4G Wi-Fi Proximity:** Passively discovers visible Wi-Fi networks. You can lock the selected BSSID; the display uses exponentially smoothed RSSI, a 15-bar indicator, and a rising, falling, or stable trend. This is a proximity-oriented display, not a distance measurement or proof of identity.
- **Wi-Fi De-Auth:** A compile-enabled Wi-Fi management-frame test control in the current build. It obtains selection data from a Wi-Fi scan, displays the channel and BSSID, requires a local warning and countdown, and offers a 30-second to 5-minute session selection through the interface. When the UI is in `DEAUTH`, serial commands `1`–`9` set the session cap to 10–90 seconds, respectively. Holding Select cancels or stops it. It does not promise a client-disconnect outcome.
- **2.4G Jam:** A compile-enabled control named `2.4 GHz JAM` in the interface. Up to three nRF24 radios can operate through this path. It requires local warning and countdown, has a selected 30-second to 5-minute session, and stops on a Select hold. A watchdog attempts to cut carrier/radio control when the main-loop heartbeat is stale; it cannot guarantee shutdown under every failure. Starting is blocked when that watchdog is unavailable. No physical RF effect is claimed.
- **GFSK MAP & KILL:** A MAP profile that first asks for a band, then runs a mapping window with radio A scanning and radios B and C off. It samples nRF24 RPD activity; for the Wi-Fi band, it also passively seeds the histogram from an ESP32 Wi-Fi scan because RPD does not latch OFDM. The UI shows the map, histogram, and diagnostic status, then selects a bounded subset of channels above a noise floor. Only after mapping can the normal JAM session transition occur, still subject to its local arm and safety controls. I found this channel-selection workflow personally useful and surprising in controlled testing; this is not a claim of performance against devices, protocols, or conditions on air.
- **Diagnostics:** Reports OLED, I2C, status LED, and detected nRF24 health. Safe boot powers down external radios.
- **Settings:** Persists LED enabled state, LED brightness, and TX-power selection in ESP32 NVS. The interface can signal an error if saving does not succeed.

The main menu contains `2.4G Wi-Fi Proximity`, `Wi-Fi De-Auth`, `2.4G Jam`, `Settings`, `About`, and `Diagnostics`. The De-Auth and Jam entries are compile-gated and enabled in the current documented build.

## Build and flash

From the repository root, isolate PlatformIO's core directory and run the setup, guarded-patch, clean rebuild, and host-check path:

```sh
export PLATFORMIO_CORE_DIR="$HOME/.platformio-rf-revenge"
./tools/setup.sh
```

The script first builds to prepare dependencies, validates and patches `libnet80211.a` in the PlatformIO core directory, then cleans and rebuilds before running host checks. The platform release is pinned to `55.03.311`. Without the export, the patch modifies the shared `$HOME/.platformio` package and may affect other projects; the patcher creates a `.bak-orig` backup if one does not already exist. It does not flash by default. See [Patch reproduction](docs/PATCH_REPRODUCTION.md).

Flashing is explicit. Verify the device port yourself, then pass that exact port:

```sh
./tools/setup.sh --flash /dev/ttyUSB0
```

## Safety and limits

Operate only where you have established permission for the equipment, spectrum, site, and activity. Keep transmission-related testing isolated from third-party equipment and shared spectrum. The normal De-Auth and JAM sessions have visible arm/countdown and bounded session controls; Select hold cancels or stops those sessions. Not every transmission uses that flow: serial command uppercase `R` runs an RPD self-test that can emit a carrier outside the JAM warning, countdown, and session controls. It does not arm the JAM watchdog; a hang before shutdown can leave transmission running. Do not send it inadvertently. Successful software steps or flashing do not guarantee hardware operation, RF behavior, permission, compatibility with other dependency versions, or suitability in every environment.

## Documentation

- [User manual](docs/USER_MANUAL.md)
- [Patch reproduction](docs/PATCH_REPRODUCTION.md)
- [MIT License](LICENSE)
