# Build from source

Two toolchains, one repo. PlatformIO builds the Cardputer and GODZILLA firmwares and runs the native tests; ESP-IDF builds the TRIDENT C5. The commands below are the ones CI runs.

## 01 · Toolchains — What to install

- **PlatformIO** (CLI or VS Code extension) — Cardputer, GODZILLA and native tests. Library pins are in [`platformio.ini`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/platformio.ini).
- **ESP-IDF 5.5+**, target `esp32c5` — for [`c5_node/`](https://github.com/wilcox101-maker/poseidon_adv/tree/master/c5_node).
- **Python 3** — the helper scripts in [`tools/`](https://github.com/wilcox101-maker/poseidon_adv/tree/master/tools).

```
git clone https://github.com/wilcox101-maker/poseidon_adv.git
cd poseidon_adv
```

## 02 · Cardputer builds — The hub profiles

CI builds these environments ([`.github/workflows/build.yml`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/.github/workflows/build.yml)):

```
pio run -e cardputer
pio run -e cardputer-launcher
pio run -e cardputer-launcher-dual
pio run -e cardputer-ota
pio run -e cardputer-linkdebug
```

| Env | For | Install |
| --- | --- | --- |
| `cardputer` | Standalone, owns the whole flash | `pio run -e cardputer -t upload` (factory image at 0x0) |
| `cardputer-launcher` | bmorcelli Launcher, single app slot (0x170000) | Launcher installs `firmware.bin` only |
| `cardputer-launcher-dual` | Dual-app Launcher layout (0x1E0000) | App-only update via Launcher |
| `cardputer-ota` | Update an installed unit over Wi-Fi | `pio run -e cardputer-ota -t upload --upload-port <ip>` |
| `cardputer-linkdebug` | Extra link logging for the monitor | Dev/bench use |

## 03 · GODZILLA builds — The detection node

```
pio run -e godzilla            # Waveshare 1.85B (round)
pio run -e godzilla-amoled206  # Waveshare AMOLED-2.06
pio run -e godzilla-es3c28p    # 2.8" ES3C28P (bench-verified)
```

CI also builds the Launcher variants `godzilla-launcher` and `godzilla-es3c28p-launcher`. The board is chosen at build time; [`godzilla_node/main/gz_board.h`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/godzilla_node/main/gz_board.h) dispatches to one header per board and `GZ_BOARD_HAS_*` flags compile out parts a board lacks. The UI is LVGL 9.2.2, and its screens can be rendered on a PC with [`tools/render_godzilla/`](https://github.com/wilcox101-maker/poseidon_adv/tree/master/tools/render_godzilla). To add a board, see [Adding a GODZILLA board](boards).

## 04 · TRIDENT C5 — ESP-IDF build

```
idf.py -C c5_node build
idf.py -C c5_node -p <UART port> flash monitor
```

- Flash over the CH343 UART port, not the native USB-JTAG port.
- Raw management frames need a patched `libnet80211`: [`tools/patch_libnet80211.sh`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/tools/patch_libnet80211.sh). Re-check it after any toolchain change.
- A 1 MB app partition in the build means a stale `c5_node/sdkconfig` — delete it (see [Troubleshooting](troubleshooting)). The committed table gives a 2 MB app.
- `C5_BENCH=1` builds the bench image (wired Ethernet autostart + onboard web UI). Off in the stock image; not yet bench-verified.

## 05 · Tests and CI — What runs on every push

```
pio test -e native-test
```

Native tests live in [`test/`](https://github.com/wilcox101-maker/poseidon_adv/tree/master/test), one folder per unit — protocol layout, classifiers, GODZILLA UI logic and more. They run on your PC with no board attached, because the pure logic is kept in headers that compile for the host.

[`.github/workflows/build.yml`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/.github/workflows/build.yml) builds every Cardputer profile and all GODZILLA boards, compiles the C5 node (stock and bench), runs the native tests, and checks release metadata, the README banner ([`tools/banner.py`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/tools/banner.py)) and the link-monitor protocol table ([`tools/gen_monitor_protocol.py`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/tools/gen_monitor_protocol.py)). [`.github/workflows/pages.yml`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/.github/workflows/pages.yml) then publishes `docs/`, including this wiki, and fills The Dock with that green build’s images. Binaries are never committed.

## 06 · Build artifacts — What comes out, and what to flash

| File (in .pio/build/<env>/) | What |
| --- | --- |
| `firmware.bin` | The app only — what a launcher installs |
| `firmware.factory.bin` | Bootloader + partitions + app — a full flash that clobbers a launcher. Do not hand it to Launcher. |
| `bootloader.bin`, `partitions.bin` | Components of the factory image |

Release packaging: `scripts/prepare_deepwater_release.ps1 -Version <x.y.z>` refreshes [`release_binaries/`](https://github.com/wilcox101-maker/poseidon_adv/tree/master/release_binaries) and its SHA-256 sums; the on-device UI smoke test is `scripts/test_deepwater_ui.ps1 -Port COM<n>`. Full steps: [`RELEASE_CHECKLIST.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/RELEASE_CHECKLIST.md). See also [Cutting a release](contribute#release).

Keep reading
