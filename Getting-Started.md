# Getting Started / Flashing

**Canonical sources (edit these, not the wiki):**
- [README → Quick Start & Installation](https://github.com/wilcox101-maker/poseidon_adv/blob/master/README.md#quick-start--installation)
- [docs/firmware-targets.md](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/firmware-targets.md) — the build-target → use-case → install-method reference

## Which build do I flash?

| Use case | PlatformIO env | Install |
| --- | --- | --- |
| Standalone, no Launcher | `cardputer` | `pio run -e cardputer -t upload` (full factory image) |
| Standard bmorcelli Launcher | `cardputer-launcher` | Launcher → **Install from SD** / WebUI, using `firmware.bin` only |
| Dual-app Launcher (POSEIDON+Meshtastic) | `cardputer-launcher-dual` | App-only via Launcher; never a factory image |
| Update over Wi-Fi | `cardputer-ota` | `pio run -e cardputer-ota -t upload --upload-port <ip>` |

Build artifacts live in `.pio/build/<env>/`:
- `firmware.bin` — the app only; this is what Launcher installs.
- `firmware.factory.bin` — bootloader + partitions + app. **Full flash; clobbers the Launcher.** Never hand this to Launcher.

Released binaries are attached to each [GitHub release](https://github.com/wilcox101-maker/poseidon_adv/releases/latest); verify against `SHA256SUMS.txt`.

## ⚠️ Launcher offsets — read the device, not the CSV

**Do not trust a fixed offset or the repo's launcher CSVs for a raw serial write.** Launcher layouts differ per unit — the app slot has been seen at `0x170000` on one install and `0x340000` on another. A raw `esptool write_flash <wrong-offset> firmware.bin` can land in the middle of the Launcher partition and brick the boot ("No bootable app partitions").

Before any raw write, read the real table:
```
esptool.py --chip esp32s3 -p <COM> read_flash 0x8000 0x1000 ptable.bin
python <...>/gen_esp32part.py ptable.bin
```
…then build with a CSV whose app offset matches, **or** (preferred) just use Launcher's own *Install from SD* with `firmware.bin` and let Launcher place it.

## C5 TRIDENT node

Flash over the C5's **CH343 UART** port (not the native USB-JTAG), dio / 80 MHz / 4 MB:
```
idf.py -C c5_node -p <UART-COM> flash
```
Full detail on the **[[C5 TRIDENT Node]]** page.

## Build + validate

See [README → Building and validation](https://github.com/wilcox101-maker/poseidon_adv/blob/master/README.md#building-and-validation):
```
pio run -e cardputer -e cardputer-launcher -e cardputer-launcher-dual
pio test -e native-test
```
