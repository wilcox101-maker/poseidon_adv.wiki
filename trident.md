# TheTRIDENTC5 node

An ESP32-C5 companion the hub drives over ESP-NOW to reach radios the S3 can’t: 5 GHz Wi-Fi and 802.15.4 (Zigbee/Thread). Optionally a wired-Ethernet node-host over a W5500.

## 01 · What it is — The active node

| Part | Detail |
| --- | --- |
| Chip | ESP32-C5: 5 GHz + 2.4 GHz Wi-Fi, 802.15.4 (Zigbee/Thread) |
| Firmware | ESP-IDF 5.5+, target `esp32c5`, in [`c5_node/`](https://github.com/wilcox101-maker/poseidon_adv/tree/master/c5_node) |
| Partition | 2 MB app (grown from 1 MB; offsets unchanged, so NVS survives a reflash) |
| Link | ESP-NOW v2, wire v5, to the Cardputer. SaltyJack never routes through it. |
| Flash port | CH343 UART (VID 1A86:55D3), not the native USB-JTAG (303A:1001) |

The hub shows it under **Nodes** and admits it by MAC and capability, not by name. On air it announces as `C5-XXXX` (or `BUOY-XXXX` on the wired node-host build below). Why it exists: the host S3 has no 5 GHz or 802.15.4 radio, so TRIDENT carries them and streams results back.

## 02 · Command set — What the hub can ask it to do

Driven from the Cardputer’s **Nodes** menu (full list: [the Nodes menu reference](menu-nodes)). Passive items run without transmitting; active ones follow [authorized use](safety).

| Key | Item | What it is |
| --- | --- | --- |
| `s` | Status | Show connected C5 nodes |
| `5` | Scan 5G+2G | Remote dual-band WiFi scan |
| `z` | Zigbee sniff | Remote 802.15.4 capture |
| `d` | Deauth 5G | 5 GHz deauth attack via C5 |
| `p` | PMKID 5G | 5 GHz PMKID capture via C5 |
| `n` | Nuke 5G + HS | Deauth-all + handshake capture, 5 GHz |
| `r` | Probe sniff | Log probe requests (passive) |
| `w` | Deauth detect | Spot deauth/disassoc (passive) |
| `h` | Client hunt | Find STAs per AP (passive) |
| `a` | Activity sweep | Per-channel peak RSSI |
| `g` | Diagnostics | Per-node link + health |
| `b` | Beacon spam | Fake AP flood (2.4/5 GHz) |
| `c` | CIW inject | SSID-injection fuzz beacons |
| `o` | AP clone | SoftAP honeypot of a scanned AP |
| `k` | Karma | Auto-clone a probed SSID |
| `x` | GODZILLA dets | Detections from GODZILLA nodes |

Tier 1 is the passive suite (probe sniff, deauth-detect, client hunt, activity sweep, diagnostics); Tier 2 adds the SoftAP/TX surface (beacon spam, CIW, AP clone, Karma). The wire types behind these are on the [protocol page](protocol).

## 03 · Onboard web UI — HTTP status and control

A bench build can serve a small HTTP status/control page over the wired Ethernet ([`c5_node/main/web_ui.c`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/c5_node/main/web_ui.c), page in [`c5_node/main/web/`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/c5_node/main/web)). It shows link/IP, time, capabilities, ESP-NOW peers, uptime, heap and firmware, and its control POSTs build a frame and run the *same* dispatch as the ESP-NOW receive path. It is password-capable but open by default, bound to the wired interface only (so the offensive SoftAP never exposes it), and compiled out of the stock image.

**Desk-only**

The web UI ships only in the `C5_BENCH=1` build and is not yet bench-verified.

## 04 · W5500 wired Ethernet — The node-host rig and its custom driver

A `NODE-HOST` build turns the C5 into a wired uplink by driving a **WZnet W5500** SPI-Ethernet module (tested with an HW-884 / HanRun RJ45). This is what lets a node reach a LAN or a laptop without Wi-Fi.

### Wiring (ESP32-C5 → W5500)

| W5500 pin | C5 GPIO | Note |
| --- | --- | --- |
| SCLK | 6 | A dedicated SPI bus, away from the strapping pins (2, 7, 27, 28), the LED (27) and the in-package flash |
| MOSI | 5 |
| MISO | 4 |
| CS | 10 |
| INT | 9 | Mandatory — the driver needs the interrupt line |
| RST | 8 | Hardware reset at init, so a wedged chip recovers |
| VCC / GND | 5V / GND | Power from 5V (the module’s own 3.3 V LDO); common ground |

### Why a custom driver

It is the standard ESP-IDF 5.5 SPI-Ethernet flow wired up for this headless board: it brings up a dedicated SPI bus, creates the W5500 MAC+PHY via the `espressif/w5500` managed component, installs the driver, gives it a derived MAC (SPI modules have no MAC EEPROM), attaches an Ethernet netif with a DHCP client, and starts SNTP once it has an IP. A boot probe reads the W5500 `VERSIONR` register and logs a plain-language diagnosis (`0x04` = chip talking; `0x00` = power/reset or MISO/CS miswired; `0xFF` = CS not asserting). Source: [`c5_node/main/node_host_eth.c`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/c5_node/main/node_host_eth.c).

### Build and setup

- Built by the `C5_BENCH=1` knob (Ethernet autostart + web UI together); CI builds a `c5-node-bench` image. Off in the stock image.
- DHCP by default; if no lease arrives ~12 s after link-up, a bench build falls back to a static `192.168.137.50/24` (the Windows ICS subnet), so a W5500 wired straight to a laptop works with no router.
- The periodic hello line carries the wired state (`eth=up ip=…` / `eth=no-link` / `eth=down`) so you can see it without catching the boot log.
- On this build the node announces as `BUOY-XXXX` (Node:Buoy). The name is display-only; the hub still admits it by MAC and capability.

**Desk-only, not bench-verified**

The W5500 node-host rig builds in CI and has been exercised at the desk, but the SPI link has not passed a bench test yet. Treat it as in-development. Mini W5500 modules are 3.3 V logic. There is also a separate *hub-side* W5500 for SaltyJack LAN (Bruce-style on the Cardputer’s shared SPI), whose driver is likewise still in development — see [Networking](https://wilcox101-maker.github.io/poseidon_adv/saltyjack-networking.html).

## 05 · Flashing and status — Getting firmware on, and what’s proven

```
idf.py -C c5_node -p <UART port> flash monitor
```

Or pick **TRIDENT C5** in [the Dock](https://wilcox101-maker.github.io/poseidon_adv/flash/). By hand the images go at `0x2000` (bootloader), `0x8000` (table) and `0x10000` (app). Flash it *with* the Cardputer so both run v5.

| Item | State |
| --- | --- |
| ESP-NOW v2, v5 link, large frames | Bench (POS-AUDIT-127) |
| 5 GHz + 2.4 GHz scan into one hub list | Bench (POS-AUDIT-125/127) |
| 2 MB partition boots | Bench |
| Most individual TX/recon commands | Host (built, not bench-logged) |
| W5500 wired Ethernet + web UI | Desk-only |
| C5 GPIO expander | Planned (design spec) |

Live grading: [Bench status](status). Flash-tooling tips: [`docs/firmware-targets.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/firmware-targets.md). Debugging the link: [Nodes and the link](nodes).

Keep reading
