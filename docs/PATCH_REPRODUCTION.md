# Local patch reproduction

Read the [README](../README.md) for authorization and limitations. This procedure applies only to the exact local framework artifact checked by the patch script.

## Normal path

Use a dedicated PlatformIO core directory and run the installer from the repository root:

```sh
export PLATFORMIO_CORE_DIR="$HOME/.platformio-rf-revenge"
./tools/setup.sh
```

The platform release is pinned to `55.03.311` in `platformio.ini`. The script builds once to prepare the `rfclown_alt` dependencies, validates and patches the archive in the core directory if needed, cleans and rebuilds, then runs host checks. It does not flash unless explicitly requested. Success does not guarantee hardware operation, RF behavior, or compatibility with a different dependency version.

Without `PLATFORMIO_CORE_DIR`, the default is `$HOME/.platformio`: the patch changes a shared global package in place and can affect other projects using it. The patcher creates `libnet80211.a.bak-orig` alongside the archive if that backup does not already exist; an existing backup is not replaced. Isolate the core directory before the first build to avoid changing the shared installation.

An existing backup may not correspond to the currently installed package, for example after a package update. Before restoring, verify its provenance and compatibility with the current package and preserve any files you may need. Do not copy the backup over the archive blindly; if its provenance or compatibility is uncertain, obtain a clean copy of the matching package instead. After any restoration, clean and rebuild the firmware so it is linked against the restored archive.

## Advanced manual path

For inspection or troubleshooting, use the same isolated core directory, build once to install dependencies, patch, then clean and rebuild so the firmware is linked against the patched archive:

```sh
export PLATFORMIO_CORE_DIR="$HOME/.platformio-rf-revenge"
pio run -e rfclown_alt
python3 tools/patch_libnet80211.py --library "$PLATFORMIO_CORE_DIR/packages/framework-arduinoespressif32-libs/esp32/lib/libnet80211.a" --objdump "$PLATFORMIO_CORE_DIR/packages/toolchain-xtensa-esp-elf/bin/xtensa-esp32-elf-objdump"
pio run -e rfclown_alt --target clean
pio run -e rfclown_alt
```

The script accepts only the expected archive member, function entry, byte layout, relocation, and disassembly. It creates a `.bak-orig` copy only before its first replacement. If the archive is already patched, it validates that state and exits without writing. Any mismatch is a stop condition: do not force offsets or infer compatibility.
