# Cardputer menu reference

Every item in Poseidon’s menus — **154 tools** in all — each with complete usage instructions drawn straight from the firmware ([`src/menu.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/menu.cpp)), so it matches the build. Pick a category for its full per-item guide.

## 00 · The top level — Main menu

Each top-level entry opens a category submenu or a tool directly. Its mnemonic key is on the left; pick a category below for every item’s full usage.

| Key | Menu | Holds |
| --- | --- | --- |
| `w` | **WiFi** | WiFi recon + attacks + wardrive |
| `b` | **Bluetooth** | BLE scan / spam / HID / tracker |
| `i` | **IR** | Infrared blaster + remote |
| `t` | **Argus** | gotchi pet that hunts handshakes |
| `f` | **Feather** | nRF52840 BLE5 / Zigbee / MITM |
| `u` | **BadUSB** | USB-HID payload runner + 166 payloads |
| `n` | **Network** | Port scan / ping / DNS / connect |
| `j` | **SaltyJack** | LAN attack suite (homage to 7h30th3r0n3) |
| `r` | **Radio** | LoRa sub-GHz + GNSS (CAP-LoRa1262) |
| `o` | **Tools** | Flashlight / stopwatch / dice / ... |
| `m` | **Mesh** | PigSync ESP-NOW peer mesh |
| `5` | **Nodes** | Remote 5GHz + Zigbee via C5 mesh |
| `x` | **MIMIR** | Control MIMIR drop-box via USB-C |
| `p` | **PC Bridge** | TRIDENT screen mirror + remote KB |
| `s` | **System** | Files, clock, settings |
| `d` | **Mass Storage** | microSD -> USB drive (card reader) |
| `k` | **KERBEROS** | FIDO2 security key (U2F + CTAP2) |

**Authorized use only**

Use Poseidon only on equipment you own, or where you have written permission to test. Transmit rules differ by country (FCC, Ofcom, ETSI and others): check what is legal where you are before you transmit. Captured data can hold personal information, so handle it lawfully. If you are unsure whether a use is allowed, treat it as not allowed. Full text: [Legal](https://wilcox101-maker.github.io/poseidon_adv/legal.html) · [Safety and legal use](safety).

## 01 · Categories — Full usage, one page each

[21 items

### WiFi

The 2.4 GHz Wi-Fi suite on the hub's own radio. Each tool below has its full usage, straight from the firmware.

Full usage →](menu-wifi)[18 items

### Bluetooth

Bluetooth Low Energy tools on the hub's own radio: scanning, spoofing, spam and HID.

Full usage →](menu-ble)[15 items

### IR

The infrared blaster and learner, plus the one-shot Pranks. Your own equipment only.

Full usage →](menu-ir)[21 items

### Network

LAN discovery and the attack suite, run over a Wi-Fi STA connection. The broader SaltyJack toolkit has its own page.

Full usage →](menu-net)[23 items

### Radio hats

Sub-GHz (CC1101), nRF24 (2.4 GHz) and LoRa/GNSS (SX1262) — each needs the matching radio hat fitted.

Full usage →](menu-radio)[16 items

### Nodes (TRIDENT)

Commands the hub sends to a linked TRIDENT C5 node over ESP-NOW, reaching 5 GHz Wi-Fi and 802.15.4.

Full usage →](menu-nodes)[8 items

### Feather (nRF52)

An optional Adafruit nRF52840 Feather over UART adds BLE 5 PHYs and an 802.15.4 sniffer.

Full usage →](menu-feather)[13 items

### Tools and Hunt

Everyday utilities, Lab mode's guided exercises, and the hot/cold proximity Hunt.

Full usage →](menu-tools)[1 items

### Mesh

A lightweight ESP-NOW peer mesh between Cardputers (PigSync), separate from the node link.

Full usage →](menu-mesh)[12 items

### System

Files, clock, display, themes, screensavers and settings — all persisted to NVS.

Full usage →](menu-system)[6 tools

### Top-level tools

Argus, BadUSB, MIMIR, PC Bridge, Mass Storage, KERBEROS and SaltyJack — the tools on the main menu itself.

Full usage →](menu-other)

## 02 · How to read a card — What each item gives you

- **What it does and how to use it** — the item’s own on-device help (the `?` card), verbatim from the firmware.
- **Hotkeys** — the keys the tool reads, pulled from its source (shown where one source file backs one tool).
- **Authorized use** — flagged on anything that transmits or targets a device.
- **Related** — the sibling items in the same menu.
- **Implementation notes** — the handler’s own header comment, for developers.
- **Source** — a link to the exact handler file and entry point.

For a counted narrative inventory see [Arsenal](https://wilcox101-maker.github.io/poseidon_adv/arsenal.html); for terms, the [Glossary](glossary); for what is proven on hardware, [Bench status](status).

Keep reading
