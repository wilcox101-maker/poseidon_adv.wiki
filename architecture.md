# Architecture

Three firmwares share one wire protocol and a set of classifiers. The code is shaped by two hard limits: no PSRAM and a nearly-full flash slot.

## 01 · Repo map — Where things live

| Path | What |
| --- | --- |
| [`src/`](https://github.com/wilcox101-maker/poseidon_adv/tree/master/src) | Cardputer hub firmware (Arduino). Menus in `menu.cpp`, one file per feature in `features/`, the C5 link in `c5_cmd.*` |
| [`c5_node/`](https://github.com/wilcox101-maker/poseidon_adv/tree/master/c5_node) | TRIDENT ESP32-C5 firmware (ESP-IDF). Protocol header in `main/proto.h` |
| [`godzilla_node/`](https://github.com/wilcox101-maker/poseidon_adv/tree/master/godzilla_node) | GODZILLA detection node (Arduino + LVGL), one tree for three boards (`main/gz_*`) |
| [`lib/`](https://github.com/wilcox101-maker/poseidon_adv/tree/master/lib) | Shared libraries |
| [`test/`](https://github.com/wilcox101-maker/poseidon_adv/tree/master/test) | Native unit tests, one folder per unit |
| [`tools/`](https://github.com/wilcox101-maker/poseidon_adv/tree/master/tools) | Generators and checks: banner, flash-site, monitor protocol table, screen renderers, the libnet80211 patch |
| [`scripts/`](https://github.com/wilcox101-maker/poseidon_adv/tree/master/scripts) | Release packaging and on-device test scripts (PowerShell) |
| [`docs/`](https://github.com/wilcox101-maker/poseidon_adv/tree/master/docs) | This site, The Dock, the link monitor, and engineering notes |
| [`platformio.ini`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/platformio.ini) | Every PlatformIO environment and the library pins |

## 02 · The three firmwares — Hub, active node, passive node

- **Hub** (Cardputer, ESP32-S3, Arduino): owns the UI and sends commands. It merges detections from every GODZILLA in range into one view.
- **Active node** (TRIDENT, ESP32-C5, ESP-IDF): runs commands on radios the hub lacks (5 GHz, 802.15.4) and streams results back. It never routes SaltyJack LAN traffic.
- **Passive node** (GODZILLA, ESP32-S3, Arduino + LVGL): scans BLE and Wi-Fi itself, classifies with the same classifiers as the hub, and publishes detections. It runs no transmit tools.

The hub and C5 keep their protocol headers byte-identical ([`src/c5_cmd.h`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/c5_cmd.h) mirrors [`c5_node/main/proto.h`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/c5_node/main/proto.h), pinned by `static_assert`), so the two can be reasoned about from one file. Detail: [ESP-NOW protocol](protocol).

## 03 · The task model — What runs concurrently

Work that must not block the UI runs in its own FreeRTOS task, created on demand and torn down when the tool exits. Channel-hopping scanners, capture drains, the SFX player, the LED effects, GPS, the GODZILLA UI and Recon logger, and the C5 link each have one. Named examples from the source:

`scan` `deauth` `pmkid` `probe` `spectrum` `clients` `karma` `bspam` `ciw` `apclone` `mesh` `mesh_rx` `gps` `sfx` `led_fx` `gz_ui` `gz_recon` `c5_nx` `ser_cmd` `nh_time` …

Because SRAM is shared with the radios and display, tasks use fixed stacks and small pooled buffers rather than growing the heap. A “drain” task empties a capture ring to the screen or SD so the capture task itself never stalls.

## 04 · Settings and storage — NVS namespaces and the SD card

Settings persist to ESP32 NVS (non-volatile storage), grouped into namespaces so one feature’s keys never collide with another’s. The ones in the tree include:

`poseidon` (core) · `pui` (UI) · `pscr` (screensaver) · `pamb` (ambient) · `sfx` (sound) · `gps` · `kerberos` · `autotest` · `triton_xp`.

Large and variable data — `.sub` libraries, BadUSB payloads, captures, Recon CSVs, pcaps — live on the microSD, not in flash, to keep the app within its slot.

## 05 · Design constraints — Why the code looks the way it does

- **No PSRAM.** No full-screen frame buffers; fixed/pooled draw state throughout. A profile that enables PSRAM flags at boot — expected on this hardware.
- **Tight flash.** The hub app is ~85% of its slot (~2.83 MB of 3.34 MB). New features prefer fixed buffers over heap/`String`, and keep assets on SD. Watch **System → Heap**.
- **Compile out, never fake.** GODZILLA hides parts a board lacks behind `GZ_BOARD_HAS_*` rather than stubbing them, so the screen never shows a reading the board can’t take.
- **Pure logic is native-tested.** Parsers, classifiers and UI maths live in headers that build on a PC, so they run in CI with no hardware and a logic regression is caught before flash time.
- **Additive wire protocol.** New message types are appended, never renumbered, so a newer board and an older one still interoperate on what they share.

Keep reading
