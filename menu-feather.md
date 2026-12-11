# Feather (nRF52) — full usage

Every Feather (nRF52) menu item, each with complete usage instructions drawn from the firmware itself. Back to the [menu reference index](menu).

## 00 · About — Feather (nRF52): how to use each item

An optional Adafruit nRF52840 Feather over UART adds BLE 5 PHYs and an 802.15.4 sniffer.

Every tool below carries its full description from the firmware’s own help, the hotkeys it reads, its implementation notes, related items and its source file. Generated from [`src/menu.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/menu.cpp), so it matches the build. **8 items.**

**Authorized use only**

Use Poseidon only on equipment you own, or where you have written permission to test. Transmit rules differ by country (FCC, Ofcom, ETSI and others): check what is legal where you are before you transmit. Captured data can hold personal information, so handle it lawfully. If you are unsure whether a use is allowed, treat it as not allowed. Full text: [Legal](https://wilcox101-maker.github.io/poseidon_adv/legal.html) · [Safety and legal use](safety).

## 01 · Feather — 8 items

Breadcrumb: **Feather**. Mnemonic keys are on the left of each card.

### Scan

**Key** `s` · *Feather*

BLE 5 full scan (all PHYs).

Adafruit Bluefruit Feather nRF52840 over UART1 (G3 TX / G4 RX). Active scan on 1M + 2M + Coded PHYs. Lists MAC, RSSI, name, PHY. Captures BLE 5 LR beacons the ESP32-S3 NimBLE stack can't see.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Long Range](menu-feather#long-range) · [Sniffer](menu-feather#sniffer) · [Zigbee](menu-feather#zigbee) · [MITM](menu-feather#mitm) · [MITM Relay](menu-feather#mitm-relay) · [Scout+Strike](menu-feather#scoutstrike) · [WiFi+BLE Combo](menu-feather#wifible-combo)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf52_suite.cpp"><code>src/features/nrf52_suite.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">nrf52_suite.cpp — nRF52840 BLE 5.0 attack features.

Communicates with an Adafruit Feather nRF52840 Bluefruit over UART
(G3 TX, G4 RX on the top hat header). The Feather sits on the
Cardputer-Adv top GPIO header as a "hat" — mutually exclusive
with LoRa/Hydra/C5.

The Feather's built-in NeoPixel provides cyberpunk visual feedback
for every function: scanning, sniffing, attacks, captures.

Features:
  - BLE 5.0 Full Scan (all PHYs)
  - Long-Range BLE Scan (Coded PHY S=8, 4x range)
  - BLE Advertisement Sniffer (full decode + pcap)
  - 802.15.4 Zigbee Sniffer (alternative to C5 node)
  - BLE Connection MITM (requires nRF52 FW v2)</pre></details>

Source: [`src/features/nrf52_suite.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf52_suite.cpp) · `feat_nrf52_scan()`

### Long Range

**Key** `l` · *Feather*

BLE 5 Coded PHY S=8 (4x range).

Coded PHY S=8 scan — picks up advertisers up to ~4x typical BLE range. Useful for finding distant LR-mode trackers, industrial sensors, and LE Audio devices broadcasting on Coded.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-feather#scan) · [Sniffer](menu-feather#sniffer) · [Zigbee](menu-feather#zigbee) · [MITM](menu-feather#mitm) · [MITM Relay](menu-feather#mitm-relay) · [Scout+Strike](menu-feather#scoutstrike) · [WiFi+BLE Combo](menu-feather#wifible-combo)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf52_suite.cpp"><code>src/features/nrf52_suite.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">nrf52_suite.cpp — nRF52840 BLE 5.0 attack features.

Communicates with an Adafruit Feather nRF52840 Bluefruit over UART
(G3 TX, G4 RX on the top hat header). The Feather sits on the
Cardputer-Adv top GPIO header as a "hat" — mutually exclusive
with LoRa/Hydra/C5.

The Feather's built-in NeoPixel provides cyberpunk visual feedback
for every function: scanning, sniffing, attacks, captures.

Features:
  - BLE 5.0 Full Scan (all PHYs)
  - Long-Range BLE Scan (Coded PHY S=8, 4x range)
  - BLE Advertisement Sniffer (full decode + pcap)
  - 802.15.4 Zigbee Sniffer (alternative to C5 node)
  - BLE Connection MITM (requires nRF52 FW v2)</pre></details>

Source: [`src/features/nrf52_suite.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf52_suite.cpp) · `feat_nrf52_longrange()`

### Sniffer

**Key** `n` · *Feather*

All BLE adv + decode + pcap.

Passive sniff every BLE advertisement on every channel. Streams decoded packets to the screen and dumps a pcap to SD for offline Wireshark.

**Related:** [Scan](menu-feather#scan) · [Long Range](menu-feather#long-range) · [Zigbee](menu-feather#zigbee) · [MITM](menu-feather#mitm) · [MITM Relay](menu-feather#mitm-relay) · [Scout+Strike](menu-feather#scoutstrike) · [WiFi+BLE Combo](menu-feather#wifible-combo)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf52_suite.cpp"><code>src/features/nrf52_suite.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">nrf52_suite.cpp — nRF52840 BLE 5.0 attack features.

Communicates with an Adafruit Feather nRF52840 Bluefruit over UART
(G3 TX, G4 RX on the top hat header). The Feather sits on the
Cardputer-Adv top GPIO header as a "hat" — mutually exclusive
with LoRa/Hydra/C5.

The Feather's built-in NeoPixel provides cyberpunk visual feedback
for every function: scanning, sniffing, attacks, captures.

Features:
  - BLE 5.0 Full Scan (all PHYs)
  - Long-Range BLE Scan (Coded PHY S=8, 4x range)
  - BLE Advertisement Sniffer (full decode + pcap)
  - 802.15.4 Zigbee Sniffer (alternative to C5 node)
  - BLE Connection MITM (requires nRF52 FW v2)</pre></details>

Source: [`src/features/nrf52_suite.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf52_suite.cpp) · `feat_nrf52_sniff()`

### Zigbee

**Key** `z` · *Feather*

802.15.4 sniffer (Zigbee/Thread).

IEEE 802.15.4 sniffer. Picks up Zigbee, Thread, OpenThread, Matter-over-Thread mesh traffic. Alternative to C5 if you don't have the C5 node nearby.

**Related:** [Scan](menu-feather#scan) · [Long Range](menu-feather#long-range) · [Sniffer](menu-feather#sniffer) · [MITM](menu-feather#mitm) · [MITM Relay](menu-feather#mitm-relay) · [Scout+Strike](menu-feather#scoutstrike) · [WiFi+BLE Combo](menu-feather#wifible-combo)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf52_suite.cpp"><code>src/features/nrf52_suite.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">nrf52_suite.cpp — nRF52840 BLE 5.0 attack features.

Communicates with an Adafruit Feather nRF52840 Bluefruit over UART
(G3 TX, G4 RX on the top hat header). The Feather sits on the
Cardputer-Adv top GPIO header as a "hat" — mutually exclusive
with LoRa/Hydra/C5.

The Feather's built-in NeoPixel provides cyberpunk visual feedback
for every function: scanning, sniffing, attacks, captures.

Features:
  - BLE 5.0 Full Scan (all PHYs)
  - Long-Range BLE Scan (Coded PHY S=8, 4x range)
  - BLE Advertisement Sniffer (full decode + pcap)
  - 802.15.4 Zigbee Sniffer (alternative to C5 node)
  - BLE Connection MITM (requires nRF52 FW v2)</pre></details>

Source: [`src/features/nrf52_suite.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf52_suite.cpp) · `feat_nrf52_zigbee()`

### MITM

**Key** `m` · *Feather*

BLE 5 connection follow + hijack.

Selectively follow a BLE connection, jam the slave on its hop channel and hijack the link. BTLEJack-style, but with full BLE 5 PHY support. Requires nRF52 FW v2.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-feather#scan) · [Long Range](menu-feather#long-range) · [Sniffer](menu-feather#sniffer) · [Zigbee](menu-feather#zigbee) · [MITM Relay](menu-feather#mitm-relay) · [Scout+Strike](menu-feather#scoutstrike) · [WiFi+BLE Combo](menu-feather#wifible-combo)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf52_suite.cpp"><code>src/features/nrf52_suite.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">nrf52_suite.cpp — nRF52840 BLE 5.0 attack features.

Communicates with an Adafruit Feather nRF52840 Bluefruit over UART
(G3 TX, G4 RX on the top hat header). The Feather sits on the
Cardputer-Adv top GPIO header as a "hat" — mutually exclusive
with LoRa/Hydra/C5.

The Feather's built-in NeoPixel provides cyberpunk visual feedback
for every function: scanning, sniffing, attacks, captures.

Features:
  - BLE 5.0 Full Scan (all PHYs)
  - Long-Range BLE Scan (Coded PHY S=8, 4x range)
  - BLE Advertisement Sniffer (full decode + pcap)
  - 802.15.4 Zigbee Sniffer (alternative to C5 node)
  - BLE Connection MITM (requires nRF52 FW v2)</pre></details>

Source: [`src/features/nrf52_suite.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf52_suite.cpp) · `feat_nrf52_mitm()`

### MITM Relay

**Key** `r` · *Feather*

Active BLE GATT proxy.

Connect outbound to a real BLE peripheral while advertising a clone of it to the victim. Relays every GATT op between them, logs to SD.

**Hotkeys:** `M` `R` `S` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-feather#scan) · [Long Range](menu-feather#long-range) · [Sniffer](menu-feather#sniffer) · [Zigbee](menu-feather#zigbee) · [MITM](menu-feather#mitm) · [Scout+Strike](menu-feather#scoutstrike) · [WiFi+BLE Combo](menu-feather#wifible-combo)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf52_ble_mitm_relay.cpp"><code>src/features/nrf52_ble_mitm_relay.cpp</code></a>.</p><pre class="hdr">nrf52_ble_mitm_relay.cpp — BLE MITM Transparent Relay.

STRATEGY:
  1. ESP32 NimBLE scans and user selects target BLE peripheral
  2. nRF52 clones target's advertisement data
  3. ESP32 advertises as the clone (fake GATT server) — phone
     connects to us thinking we're the real device
  4. nRF52 connects to the real device as a client
  5. All traffic is relayed through POSEIDON — we can read,
     log, and optionally modify L2CAP/ATT/GATT payloads

This is the most complex dual-radio attack: full transparent
proxy between a phone and a BLE peripheral.

NeoPixel: MITM split-screen (red/magenta with vaporwave boundary)</pre></details>

Source: [`src/features/nrf52_ble_mitm_relay.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf52_ble_mitm_relay.cpp) · `feat_nrf52_ble_mitm_relay()`

### Scout+Strike

**Key** `k` · *Feather*

Recon → pick → kill workflow.

Two-phase attack pipeline: scout (passive scan + classify), operator picks target, strike (jam / disconnect / deauth via ESP32 fallback).

**Hotkeys:** `D` `F` `R` `S` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-feather#scan) · [Long Range](menu-feather#long-range) · [Sniffer](menu-feather#sniffer) · [Zigbee](menu-feather#zigbee) · [MITM](menu-feather#mitm) · [MITM Relay](menu-feather#mitm-relay) · [WiFi+BLE Combo](menu-feather#wifible-combo)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf52_scout_strike.cpp"><code>src/features/nrf52_scout_strike.cpp</code></a>.</p><pre class="hdr">nrf52_scout_strike.cpp — Scout &amp; Strike dual-radio BLE attack.

Phase 1 (SCOUT): ESP32 NimBLE smart scan — names, services, RSSI.
Phase 2 (STRIKE): nRF52 raw sniff / flood / disconnect on target.</pre></details>

Source: [`src/features/nrf52_scout_strike.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf52_scout_strike.cpp) · `feat_nrf52_scout_strike()`

### WiFi+BLE Combo

**Key** `c` · *Feather*

Deauth → BLE pairing capture.

ESP32-S3 deauths a target smart-home device off WiFi; nRF52 is already listening to capture the BLE provisioning handshake when the device falls back to BLE setup mode. Unique to POSEIDON.

**Hotkeys:** `S` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-feather#scan) · [Long Range](menu-feather#long-range) · [Sniffer](menu-feather#sniffer) · [Zigbee](menu-feather#zigbee) · [MITM](menu-feather#mitm) · [MITM Relay](menu-feather#mitm-relay) · [Scout+Strike](menu-feather#scoutstrike)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf52_wifi_ble_combo.cpp"><code>src/features/nrf52_wifi_ble_combo.cpp</code></a>.</p><pre class="hdr">nrf52_wifi_ble_combo.cpp — WiFi + BLE Coordinated Attack.

STRATEGY:
  1. ESP32 deauths a smart home device off its WiFi network
  2. Device falls back to BLE provisioning/pairing mode
  3. nRF52 is already listening to capture the BLE provisioning
     handshake or hijack the setup process

This is uniquely POSEIDON — no other handheld can deauth WiFi
and immediately attack BLE fallback on the same target.

NeoPixel: COMBO_DEAUTH (red strobe) → COMBO_WAIT (amber pulse) →
          COMBO_CAPTURE (gold burst)</pre></details>

Source: [`src/features/nrf52_wifi_ble_combo.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf52_wifi_ble_combo.cpp) · `feat_nrf52_wifi_ble_combo()`

Keep reading
