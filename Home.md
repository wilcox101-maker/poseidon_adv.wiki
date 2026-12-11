# The Poseidon wiki

Everything useful for running Poseidon and for building on it, drawn from the code itself. New here? Read **What it is** below, then follow **Use it** with a Cardputer in hand, or **Build it** to change the firmware.

## 01 · What it is — One keyboard hub, two kinds of node

Poseidon is an educational RF and embedded-security lab for the M5Stack Cardputer ADV. The Cardputer is the hub you hold. Two kinds of node extend it over a single ESP-NOW link:

- Hub **[Cardputer ADV](hub)** (ESP32-S3): keyboard, screen, 2.4 GHz Wi-Fi, BLE, IR, and optional radio hats for Sub-GHz, nRF24 and LoRa.
- Node **[TRIDENT](trident)** (ESP32-C5): an active node for 5 GHz Wi-Fi and 802.15.4 (Zigbee and Thread) — radios the S3 physically cannot reach.
- Node **[GODZILLA](godzilla)** (ESP32-S3 touch board): a passive detection head that lists nearby Wi-Fi and BLE devices on its own screen and reports them to the hub.

### Why this shape

Active node, passive node and a keyboard host on one protocol is the part that is genuinely new for an ESP32 project. It keeps each radio on the chip that has it, stays passive wherever it can, and runs on hardware with no PSRAM. Poseidon is a fork of [Evil0ctopus/poseidon\_adv](https://github.com/Evil0ctopus/poseidon_adv), credited as upstream; this wiki describes the fork on its `master` branch.

**Authorized use only**

Use Poseidon only on equipment you own, or where you have written permission to test. Transmit rules differ by country (FCC, Ofcom, ETSI and others): check what is legal where you are before you transmit. Captured data can hold personal information, so handle it lawfully. If you are unsure whether a use is allowed, treat it as not allowed. Full text: [Legal](https://wilcox101-maker.github.io/poseidon_adv/legal.html) · [Safety and legal use](safety).

## 02 · The three products — Each has its own page

[Hub

### Cardputer ADV

The ESP32-S3 keyboard handheld you hold. 2.4 GHz Wi-Fi, BLE and IR, optional radio hats, and the whole Deepwater menu.

Open →](hub)[Active node

### TRIDENT C5

An ESP32-C5 companion for 5 GHz Wi-Fi and 802.15.4, driven over ESP-NOW — plus the W5500 wired-Ethernet node-host rig.

Open →](trident)[Passive node

### GODZILLA

A passive detection head on three ESP32-S3 touch boards: screens, detection families, Recon, and reports to the hub.

Open →](godzilla)

## 03 · Use it — For people running the kit

[01

### Getting started

What you need, how to flash each board with the real offsets, and a first-boot walkthrough.

Open →](start)[02

### Cardputer menu reference

Every menu and item, straight from the firmware's own menu table.

Open →](menu)[03

### Nodes and the link

How the hub finds its nodes, the ESP-NOW link, and the serial link monitor.

Open →](nodes)[04

### Troubleshooting and FAQ

Symptom, cause and fix for the common problems, plus answers to common questions.

Open →](troubleshooting)[05

### Glossary

The terms the rest of the wiki and the Arsenal use.

Open →](glossary)[06

### Safety and legal use

What authorized use means in practice, and how to stay within the law.

Open →](safety)

## 04 · Both — What is proven on real hardware

[07

### Bench status

Every feature graded bench, host or planned, each with its source. Read live from the repo.

Open →](status)

## 05 · Build it — For people changing the firmware

[08

### Build from source

Toolchains and the exact commands CI runs for every target, with the build artifacts explained.

Open →](build)[09

### Architecture

Repo map, the three firmwares, the task model, settings storage, and the design constraints that shape the code.

Open →](architecture)[10

### ESP-NOW protocol

The v5 wire format with field-by-field tables, message and detection types, and the capability bits.

Open →](protocol)[11

### Adding a GODZILLA board

A worked example of porting the detection node to a new ESP32-S3 display board.

Open →](boards)[12

### Contributing and releasing

How changes land, how to test, how a release is cut, upgrading between versions, and the licence.

Open →](contribute)

## 06 · Reference — Nothing skipped

[13

### Coverage matrix

Every target, board, menu, screen, tool, script, doc, protocol frame and release mapped to its wiki page.

Open →](coverage)

### Deeper pages elsewhere on the site

- [Arsenal](https://wilcox101-maker.github.io/poseidon_adv/arsenal.html) — the full counted feature inventory, menu by menu.
- [Hardware](https://wilcox101-maker.github.io/poseidon_adv/hardware.html) — boards, hats and full pin maps.
- [Networking](https://wilcox101-maker.github.io/poseidon_adv/saltyjack-networking.html) — the SaltyJack LAN toolkit, STA and SoftAP paths.
- [Install](https://wilcox101-maker.github.io/poseidon_adv/install.html) and [The Dock](https://wilcox101-maker.github.io/poseidon_adv/flash/) — browser flashing.
- [Link monitor](https://wilcox101-maker.github.io/poseidon_adv/monitor/) — decoded hub and node serial logs in one timeline.
- [Roadmap](https://wilcox101-maker.github.io/poseidon_adv/roadmap.html) — what shipped and what is next.

Keep reading
