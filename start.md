# Getting started

From a bare Cardputer to a working hub, then add nodes. Flash every board from the same build: hub and nodes must speak the same protocol version.

## 01 · What you need — Hardware and a browser

| Item | Needed? | Notes |
| --- | --- | --- |
| M5Stack Cardputer ADV | Yes | The hub. ESP32-S3FN8: 8 MB flash, 512 KB SRAM, no PSRAM (Poseidon needs none). |
| USB-C data cable | Yes | Some cables only charge. If no port appears, try another cable first. |
| Chrome or Edge, on a desktop | For web flashing | Browser flashing uses Web Serial, which Firefox and Safari do not support. |
| microSD card (FAT32) | Optional | Holds logs, captures, `.sub` libraries and BadUSB payloads on the hub; Recon logs on GODZILLA. |
| TRIDENT ESP32-C5 board | Optional | Adds 5 GHz Wi-Fi and 802.15.4. See [the TRIDENT node](trident). |
| GODZILLA board | Optional | One of three ESP32-S3 touch boards; the 2.8″ ES3C28P is the bench-verified one. |
| Hydra RF cap or LoRa cap | Optional | Sub-GHz (CC1101) and nRF24, or LoRa (SX1262) and GNSS. Fit only one at a time. |

## 02 · Flash the hub — Put Poseidon on the Cardputer

### In the browser (easiest): The Dock

Open [The Dock](https://wilcox101-maker.github.io/poseidon_adv/flash/) in Chrome or Edge, choose **Cardputer ADV**, plug the board in and pick its serial port. The Dock flashes the newest build that passed CI on `master` and verifies each image's SHA-256 in the browser before it writes. This is a development build, not a tagged release.

### A tagged release

Tagged builds are on [GitHub Releases](https://github.com/wilcox101-maker/poseidon_adv/releases); M5Burner also lists Poseidon (step-by-step with pictures on [Install](https://wilcox101-maker.github.io/poseidon_adv/install.html)). A full factory image, `poseidon-factory.bin`, is written at offset `0x0`.

### Under bmorcelli's Launcher

Install the app-only `poseidon-launcher.bin` from Launcher's own installer. Never give Launcher a factory image — it overwrites Launcher itself. Offsets per layout (single-app app slot `0x170000`, dual-app `0x1E0000`): [`docs/firmware-targets.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/firmware-targets.md).

**Why the offsets differ**

A factory image owns the whole flash and boots from `0x0`. A launcher keeps its own bootloader and menu, and installs apps into a partition slot higher up, so an app-only BIN is linked to that slot’s offset. Flash the wrong kind and either the app lands where nothing boots it, or it erases the launcher.

## 03 · First boot — What you see, and the keys

After flashing, unplug and plug back in. Poseidon shows a short boot reveal (any key skips it), then the main menu. The keyboard drives everything.

| Key | Does |
| --- | --- |
| `;` `.` | Move up and down (the up/down arrows printed on those keys) |
| `,` `/` | Move left and right |
| `Enter` | Open a submenu, or run the highlighted item |
| `` ` `` (backtick) | Back, or cancel. `Fn`+`` ` `` and `Ctrl`+`[` do the same. |
| `?` or `=` | Show a help card for the highlighted item |
| `Ctrl`+`/` | Cycle longer on-screen shortcut hints |
| A letter key | Jump straight to the item with that mnemonic (shown beside each row) |

Nav keys come through as the raw punctuation and the menu layer turns them into moves, so when you are typing text (an SSID, a filename) those same keys type normally. Source: [`src/input.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/input.cpp). Destructive actions ask you to confirm first.

## 04 · A first worked example — Scan the Wi-Fi around you

A passive scan is the safe way to learn the interface — it only listens.

1. From the main menu press `w` for **WiFi**.
2. Press `s` for **Scan**. Poseidon lists nearby access points with channel and signal strength.
3. Use `;` and `.` to move through the list; press `?` on a row for detail.
4. Press `` ` `` to go back.

Everything in the [menu reference](menu) is reached the same way. Receiving your own and nearby signals is generally fine; anything that transmits or targets a device is governed by [authorized use](safety).

## 05 · Add the nodes — TRIDENT and GODZILLA

In [The Dock](https://wilcox101-maker.github.io/poseidon_adv/flash/), choose **TRIDENT C5** or your GODZILLA board. By hand, the C5 images go at `0x2000` (bootloader), `0x8000` (partition table) and `0x10000` (app); flash over the board's CH343 UART port, not the native USB-JTAG port, to avoid a handshake hang.

**Flash hub and nodes together**

The hub and nodes talk ESP-NOW wire version 5, and v5 and the older v4 do not interoperate. After any upgrade, flash every board from the same build. There is no pairing step: a node broadcasts an announcement every few seconds and the hub lists it under **Nodes**. See [Nodes and the link](nodes).

Full target → use-case → install matrix: [`docs/firmware-targets.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/firmware-targets.md).

Keep reading
