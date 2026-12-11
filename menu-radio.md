# Radio hats — full usage

Every Radio hats menu item, each with complete usage instructions drawn from the firmware itself. Back to the [menu reference index](menu).

## 00 · About — Radio hats: how to use each item

Sub-GHz (CC1101), nRF24 (2.4 GHz) and LoRa/GNSS (SX1262) — each needs the matching radio hat fitted.

Every tool below carries its full description from the firmware’s own help, the hotkeys it reads, its implementation notes, related items and its source file. Generated from [`src/menu.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/menu.cpp), so it matches the build. **23 items.**

**Authorized use only**

Use Poseidon only on equipment you own, or where you have written permission to test. Transmit rules differ by country (FCC, Ofcom, ETSI and others): check what is legal where you are before you transmit. Captured data can hold personal information, so handle it lawfully. If you are unsure whether a use is allowed, treat it as not allowed. Full text: [Legal](https://wilcox101-maker.github.io/poseidon_adv/legal.html) · [Safety and legal use](safety).

## 01 · Radio › Sub-GHz — 9 items

Breadcrumb: **Radio › Sub-GHz**. Mnemonic keys are on the left of each card.

### Broadcast

**Key** `b` · *Radio › Sub-GHz*

Categorized .sub file TX library.

Browse /poseidon/signals/ on SD by category: cars, pranks, Tesla, home automation, custom. Pick a Flipper .sub file and transmit. Waveform preview + multi-play.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan/Copy](menu-radio#scancopy) · [Record RAW](menu-radio#record-raw) · [Play .sub](menu-radio#play-sub) · [Analyzer](menu-radio#analyzer) · [Brute force](menu-radio#brute-force) · [Jammer](menu-radio#jammer) · [Finder](menu-tools#sub-ghz-finder) · [Jam Detect](menu-radio#jam-detect)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/subghz_broadcast.cpp"><code>src/features/subghz_broadcast.cpp</code></a>.</p><pre class="hdr">subghz_broadcast.cpp — categorized .sub file browser + transmitter.

Browses /poseidon/signals/ on SD, organized by category:
  cars/     — garage doors, key fobs, gates
  pranks/   — doorbells, pagers, fans, outlets
  tesla/    — charge port opener
  custom/   — user recordings

Reads Flipper + Bruce .sub format, transmits via CC1101 + RMT.</pre></details>

Source: [`src/features/subghz_broadcast.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/subghz_broadcast.cpp) · `feat_subghz_broadcast()`

### Scan/Copy

**Key** `s` · *Radio › Sub-GHz*

Freq scanner + signal decoder.

Sweeps sub-GHz frequencies (300-928 MHz), locks the strongest, decodes with RCSwitch. Shows value, protocol, RSSI. Logs to SD.

**Hotkeys:** `+` `-` `=` `?` `A` `R` `S` — what each does is in the description above; `?` on the item shows the same help on-device.

**Related:** [Broadcast](menu-radio#broadcast) · [Record RAW](menu-radio#record-raw) · [Play .sub](menu-radio#play-sub) · [Analyzer](menu-radio#analyzer) · [Brute force](menu-radio#brute-force) · [Jammer](menu-radio#jammer) · [Finder](menu-tools#sub-ghz-finder) · [Jam Detect](menu-radio#jam-detect)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/subghz_scan.cpp"><code>src/features/subghz_scan.cpp</code></a>.</p><pre class="hdr">subghz_scan.cpp — CC1101 raw signal detector + capture.

Uses interrupt-driven edge counting on GDO0 to detect signal bursts,
then captures timing data via tight polling loop. No RCSwitch.</pre></details>

Source: [`src/features/subghz_scan.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/subghz_scan.cpp) · `feat_subghz_scan()`

### Record RAW

**Key** `r` · *Radio › Sub-GHz*

RMT pulse capture (up to 20s).

Records raw signal pulses from CC1101 GDO0 using the ESP-IDF RMT peripheral at 1us resolution. Saves as Flipper-compatible .sub file.

**Hotkeys:** `+` `-` `=` `?` `A` `R` `S` — what each does is in the description above; `?` on the item shows the same help on-device.

**Related:** [Broadcast](menu-radio#broadcast) · [Scan/Copy](menu-radio#scancopy) · [Play .sub](menu-radio#play-sub) · [Analyzer](menu-radio#analyzer) · [Brute force](menu-radio#brute-force) · [Jammer](menu-radio#jammer) · [Finder](menu-tools#sub-ghz-finder) · [Jam Detect](menu-radio#jam-detect)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/subghz_record.cpp"><code>src/features/subghz_record.cpp</code></a>.</p><pre class="hdr">subghz_record.cpp — RAW signal recording via RMT peripheral.

Captures precise pulse timings from CC1101 GDO0 into a buffer,
then saves as a Flipper-compatible .sub file on SD.</pre></details>

Source: [`src/features/subghz_record.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/subghz_record.cpp) · `feat_subghz_record()`

### Play .sub

**Key** `p` · *Radio › Sub-GHz*

Replay any .sub file from SD.

Loads .sub files from /poseidon/ on SD and replays the RAW pulse data through CC1101 TX. Supports Flipper + Bruce formats.

**Hotkeys:** `?` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Broadcast](menu-radio#broadcast) · [Scan/Copy](menu-radio#scancopy) · [Record RAW](menu-radio#record-raw) · [Analyzer](menu-radio#analyzer) · [Brute force](menu-radio#brute-force) · [Jammer](menu-radio#jammer) · [Finder](menu-tools#sub-ghz-finder) · [Jam Detect](menu-radio#jam-detect)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/subghz_replay.cpp"><code>src/features/subghz_replay.cpp</code></a>.</p><pre class="hdr">subghz_replay.cpp — replay .sub files (Flipper + Bruce compatible).

Reads RAW_Data pulse timings from .sub files on SD, replays them
through CC1101 TX using precise RMT timing.</pre></details>

Source: [`src/features/subghz_replay.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/subghz_replay.cpp) · `feat_subghz_replay()`

### Analyzer

**Key** `a` · *Radio › Sub-GHz*

Spectrum + waterfall + oscilloscope.

Three visualization modes: bar spectrum with color-coded RSSI + peak hold, waterfall spectrogram heatmap, live waveform scope.

**Hotkeys:** `+` `-` `=` `R` — what each does is in the description above; `?` on the item shows the same help on-device.

**Related:** [Broadcast](menu-radio#broadcast) · [Scan/Copy](menu-radio#scancopy) · [Record RAW](menu-radio#record-raw) · [Play .sub](menu-radio#play-sub) · [Brute force](menu-radio#brute-force) · [Jammer](menu-radio#jammer) · [Finder](menu-tools#sub-ghz-finder) · [Jam Detect](menu-radio#jam-detect)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/subghz_spectrum.cpp"><code>src/features/subghz_spectrum.cpp</code></a>.</p><pre class="hdr">subghz_spectrum.cpp — professional spectrum analyzer + waterfall.

Three visualization modes with polished rendering:
  1. Bar spectrum: gradient bars + peak hold + grid + dBm scale
  2. Waterfall: scrolling heatmap spectrogram
  3. Waveform: live oscilloscope with grid + trigger level</pre></details>

Source: [`src/features/subghz_spectrum.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/subghz_spectrum.cpp) · `feat_subghz_spectrum()`

### Brute force

**Key** `f` · *Radio › Sub-GHz*

Came/Nice/Linear/Chamberlain.

Iterates all possible codes for fixed-code protocols: Came 12bit, Nice 12bit, Chamberlain 9bit, Linear 10bit, Holtek 12bit, Ansonic.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Broadcast](menu-radio#broadcast) · [Scan/Copy](menu-radio#scancopy) · [Record RAW](menu-radio#record-raw) · [Play .sub](menu-radio#play-sub) · [Analyzer](menu-radio#analyzer) · [Jammer](menu-radio#jammer) · [Finder](menu-tools#sub-ghz-finder) · [Jam Detect](menu-radio#jam-detect)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/subghz_bruteforce.cpp"><code>src/features/subghz_bruteforce.cpp</code></a>.</p><pre class="hdr">subghz_bruteforce.cpp — protocol-specific code brute force.

Supports fixed-code protocols: Came 12bit, Nice 12bit, Linear 10bit,
Chamberlain 9bit, Holtek 12bit, Ansonic 12bit.</pre></details>

Source: [`src/features/subghz_bruteforce.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/subghz_bruteforce.cpp) · `feat_subghz_bruteforce()`

### Jammer

**Key** `j` · *Radio › Sub-GHz*

Sub-GHz intermittent + full TX.

Intermittent jammer with random-width pulses or continuous carrier. 20-second safety cap. Adjustable frequency.

**Hotkeys:** `+` `-` `=` `M` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Broadcast](menu-radio#broadcast) · [Scan/Copy](menu-radio#scancopy) · [Record RAW](menu-radio#record-raw) · [Play .sub](menu-radio#play-sub) · [Analyzer](menu-radio#analyzer) · [Brute force](menu-radio#brute-force) · [Finder](menu-tools#sub-ghz-finder) · [Jam Detect](menu-radio#jam-detect)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/subghz_jammer.cpp"><code>src/features/subghz_jammer.cpp</code></a>.</p><pre class="hdr">subghz_jammer.cpp — intermittent + continuous carrier jammer.

Two modes:
  Intermittent: random-width pulses to disrupt without saturating
  Full carrier: constant TX for maximum denial (20s safety cap)</pre></details>

Source: [`src/features/subghz_jammer.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/subghz_jammer.cpp) · `feat_subghz_jammer()`

### Finder

**Key** `h` · *Radio › Sub-GHz*

Hot/cold signal locator.

Walk around with the device — big thermometer bar goes from blue (cold/far) to red (hot/close). Beep rate increases near the source. Find hidden transmitters, cameras, key fobs.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Broadcast](menu-radio#broadcast) · [Scan/Copy](menu-radio#scancopy) · [Record RAW](menu-radio#record-raw) · [Play .sub](menu-radio#play-sub) · [Analyzer](menu-radio#analyzer) · [Brute force](menu-radio#brute-force) · [Jammer](menu-radio#jammer) · [Jam Detect](menu-radio#jam-detect)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/rf_finder.cpp"><code>src/features/rf_finder.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">rf_finder.cpp — hot/cold RF signal locator.

Two modes:
  nRF24: track a specific channel or discovered device address
  CC1101: track a sub-GHz frequency via RSSI

Display: large thermometer bar (blue→cyan→green→yellow→red),
numeric dBm/strength, direction arrows, and audio beep whose
rate increases as signal gets stronger.</pre></details>

Source: [`src/features/rf_finder.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/rf_finder.cpp) · `feat_subghz_finder()`

### Jam Detect

**Key** `d` · *Radio › Sub-GHz*

RSSI anomaly monitor.

Learns the noise floor on a picked frequency for 10 seconds, then alerts on sustained spikes above baseline +15 dBm — the signature of a jammer or sustained TX in the band. Fires a red overlay + siren, logs timestamp + peak RSSI under /poseidon/captures/subghz/. Peer to the WiFi deauth detector. Use it to verify your jammer actually works or to flag hostile RF interference near a target.

**Hotkeys:** `?` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Broadcast](menu-radio#broadcast) · [Scan/Copy](menu-radio#scancopy) · [Record RAW](menu-radio#record-raw) · [Play .sub](menu-radio#play-sub) · [Analyzer](menu-radio#analyzer) · [Brute force](menu-radio#brute-force) · [Jammer](menu-radio#jammer) · [Finder](menu-tools#sub-ghz-finder)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/subghz_jam_detect.cpp"><code>src/features/subghz_jam_detect.cpp</code></a>.</p><pre class="hdr">subghz_jam_detect — RSSI anomaly monitor.

Passive baseline-learning peer to the WiFi deauth detector: watches
the CC1101 RSSI floor on a chosen frequency, learns the noise
baseline during the first 10 seconds, then alerts on sustained
spikes above baseline — the signature of a jammer or active TX in
the band.

Detection logic:
  - 10-second warmup: compute running mean + max of the RSSI floor.
  - Runtime: RSSI ≥ baseline_mean + 15 dBm for ≥ 5 consecutive samples
    (≈500 ms of sustained elevated noise) = JAM. Screen flashes red +
    a two-tone siren fires.
  - After alert, a 2-second cooldown before re-arming.

Use cases:
  - Paired with the wardrive/scan flow to detect if a nearby CC1101
    jammer is drowning a band you're trying to capture in.
  - Honeypot-style: leave running on 433.92 near a target car, log
    alerts to SD with timestamp + peak RSSI.</pre></details>

Source: [`src/features/subghz_jam_detect.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/subghz_jam_detect.cpp) · `feat_subghz_jam_detect()`

## 02 · Radio › nRF24 — 6 items

Breadcrumb: **Radio › nRF24**. Mnemonic keys are on the left of each card.

### Sniffer

**Key** `s` · *Radio › nRF24*

Promiscuous ESB device discovery.

Travis Goodspeed promiscuous trick — discovers wireless HID devices (Logitech, Microsoft, Dell). Shows address, channel, device type. CRC16-validated packet capture with auto-fingerprinting.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [MouseJack](menu-radio#mousejack) · [BLE Spam](menu-radio#ble-spam) · [Scanner](menu-radio#scanner) · [Jammer](menu-radio#jammer-1) · [Finder](menu-tools#24-ghz-finder)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf24_suite.cpp"><code>src/features/nrf24_suite.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">nrf24_suite.cpp — comprehensive nRF24L01+ pentesting toolkit.

Features:
  - Promiscuous sniffer (Travis Goodspeed SETUP_AW=0 trick)
  - MouseJack: device fingerprint + Logitech/MS HID injection
  - BLE spam: ADV_IND via nRF24 with CRC24 + whitening
  - Expanded jammer: CW carrier + data flood, 10 presets
  - 2.4 GHz scanner with protocol identification
  - ESB packet replay</pre></details>

Source: [`src/features/nrf24_suite.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf24_suite.cpp) · `feat_nrf24_sniffer()`

### MouseJack

**Key** `m` · *Radio › nRF24*

HID keystroke injection.

Injects keystrokes into discovered wireless keyboards. Supports Logitech Unifying (0xC1 HID) and Microsoft (XOR checksum). Type a string and inject as if typed on the target.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Sniffer](menu-radio#sniffer) · [BLE Spam](menu-radio#ble-spam) · [Scanner](menu-radio#scanner) · [Jammer](menu-radio#jammer-1) · [Finder](menu-tools#24-ghz-finder)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf24_suite.cpp"><code>src/features/nrf24_suite.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">nrf24_suite.cpp — comprehensive nRF24L01+ pentesting toolkit.

Features:
  - Promiscuous sniffer (Travis Goodspeed SETUP_AW=0 trick)
  - MouseJack: device fingerprint + Logitech/MS HID injection
  - BLE spam: ADV_IND via nRF24 with CRC24 + whitening
  - Expanded jammer: CW carrier + data flood, 10 presets
  - 2.4 GHz scanner with protocol identification
  - ESB packet replay</pre></details>

Source: [`src/features/nrf24_suite.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf24_suite.cpp) · `feat_nrf24_mousejack()`

### BLE Spam

**Key** `b` · *Radio › nRF24*

Fake BLE advertisements via nRF24.

Broadcasts spoofed BLE ADV\_IND packets with random MACs and fake device names (AirPods, Galaxy Buds, etc). Full CRC24 + whitening. Floods all 3 BLE advertising channels.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Sniffer](menu-radio#sniffer) · [MouseJack](menu-radio#mousejack) · [Scanner](menu-radio#scanner) · [Jammer](menu-radio#jammer-1) · [Finder](menu-tools#24-ghz-finder)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf24_suite.cpp"><code>src/features/nrf24_suite.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">nrf24_suite.cpp — comprehensive nRF24L01+ pentesting toolkit.

Features:
  - Promiscuous sniffer (Travis Goodspeed SETUP_AW=0 trick)
  - MouseJack: device fingerprint + Logitech/MS HID injection
  - BLE spam: ADV_IND via nRF24 with CRC24 + whitening
  - Expanded jammer: CW carrier + data flood, 10 presets
  - 2.4 GHz scanner with protocol identification
  - ESB packet replay</pre></details>

Source: [`src/features/nrf24_suite.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf24_suite.cpp) · `feat_nrf24_ble_spam()`

### Scanner

**Key** `a` · *Radio › nRF24*

2.4 GHz spectrum + protocol ID.

126-channel RPD sweep with gradient color bars, peak hold, and protocol identification markers (WiFi ch1/6/11, BLE adv, Zigbee).

**Related:** [Sniffer](menu-radio#sniffer) · [MouseJack](menu-radio#mousejack) · [BLE Spam](menu-radio#ble-spam) · [Jammer](menu-radio#jammer-1) · [Finder](menu-tools#24-ghz-finder)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf24_suite.cpp"><code>src/features/nrf24_suite.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">nrf24_suite.cpp — comprehensive nRF24L01+ pentesting toolkit.

Features:
  - Promiscuous sniffer (Travis Goodspeed SETUP_AW=0 trick)
  - MouseJack: device fingerprint + Logitech/MS HID injection
  - BLE spam: ADV_IND via nRF24 with CRC24 + whitening
  - Expanded jammer: CW carrier + data flood, 10 presets
  - 2.4 GHz scanner with protocol identification
  - ESB packet replay</pre></details>

Source: [`src/features/nrf24_suite.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf24_suite.cpp) · `feat_nrf24_scanner()`

### Jammer

**Key** `j` · *Radio › nRF24*

CW carrier + data flood, 7 presets.

Two jam modes: continuous wave carrier (most effective) or data flood. Presets: BLE, WiFi ch1/6/11, Zigbee, drone RC, wireless HID. 20s safety cap.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Sniffer](menu-radio#sniffer) · [MouseJack](menu-radio#mousejack) · [BLE Spam](menu-radio#ble-spam) · [Scanner](menu-radio#scanner) · [Finder](menu-tools#24-ghz-finder)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf24_suite.cpp"><code>src/features/nrf24_suite.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">nrf24_suite.cpp — comprehensive nRF24L01+ pentesting toolkit.

Features:
  - Promiscuous sniffer (Travis Goodspeed SETUP_AW=0 trick)
  - MouseJack: device fingerprint + Logitech/MS HID injection
  - BLE spam: ADV_IND via nRF24 with CRC24 + whitening
  - Expanded jammer: CW carrier + data flood, 10 presets
  - 2.4 GHz scanner with protocol identification
  - ESB packet replay</pre></details>

Source: [`src/features/nrf24_suite.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/nrf24_suite.cpp) · `feat_nrf24_jammer()`

### Finder

**Key** `h` · *Radio › nRF24*

Hot/cold 2.4 GHz locator.

Walk around — the meter shows signal strength on a specific channel. Blue=cold, red=hot. Beep rate increases as you approach the source. Find hidden cameras, rogue APs, wireless devices.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Sniffer](menu-radio#sniffer) · [MouseJack](menu-radio#mousejack) · [BLE Spam](menu-radio#ble-spam) · [Scanner](menu-radio#scanner) · [Jammer](menu-radio#jammer-1)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/rf_finder.cpp"><code>src/features/rf_finder.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">rf_finder.cpp — hot/cold RF signal locator.

Two modes:
  nRF24: track a specific channel or discovered device address
  CC1101: track a sub-GHz frequency via RSSI

Display: large thermometer bar (blue→cyan→green→yellow→red),
numeric dBm/strength, direction arrows, and audio beep whose
rate increases as signal gets stronger.</pre></details>

Source: [`src/features/rf_finder.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/rf_finder.cpp) · `feat_nrf24_finder()`

## 03 · Radio › LoRa/Mesh — 8 items

Breadcrumb: **Radio › LoRa/Mesh**. Mnemonic keys are on the left of each card.

### Scan

**Key** `s` · *Radio › LoRa/Mesh*

Passive RX on selected band.

Tunes the SX1262 to 433/868/915 MHz or Meshtastic LongFast and listens for LoRa packets. RSSI + SNR + payload hex logged to SD.

**Related:** [Beacon](menu-radio#beacon) · [Mesh LF](menu-radio#mesh-lf) · [Analyzer](menu-radio#analyzer-1) · [Mesh Chat](menu-radio#mesh-chat) · [Mesh Nodes](menu-radio#mesh-nodes) · [Mesh Page](menu-radio#mesh-page) · [Mesh Pos](menu-radio#mesh-pos)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/radio_lora.cpp"><code>src/features/radio_lora.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">radio_lora.cpp — LoRa + GNSS features for the CAP-LoRa1262 hat.

  R-s  Scan      passive RX, band picker, RSSI + payload hex -&gt; SD
  R-b  Beacon    TX "POSEIDON:&lt;uptime&gt;:&lt;lat&gt;,&lt;lon&gt;" every 3s
  R-m  Mesh LF   Meshtastic LongFast US listener (header-only decode)
  R-g  GPS fix   live NMEA: lat/lon/alt/sats/hdop, UTC time</pre></details>

Source: [`src/features/radio_lora.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/radio_lora.cpp) · `feat_lora_scan()`

### Beacon

**Key** `b` · *Radio › LoRa/Mesh*

TX POSEIDON ping every 3s.

Transmits POSEIDON:<uptime>:<lat>,<lon> on the chosen band every 3 seconds. Range-testing with a second LoRa device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-radio#scan) · [Mesh LF](menu-radio#mesh-lf) · [Analyzer](menu-radio#analyzer-1) · [Mesh Chat](menu-radio#mesh-chat) · [Mesh Nodes](menu-radio#mesh-nodes) · [Mesh Page](menu-radio#mesh-page) · [Mesh Pos](menu-radio#mesh-pos)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/radio_lora.cpp"><code>src/features/radio_lora.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">radio_lora.cpp — LoRa + GNSS features for the CAP-LoRa1262 hat.

  R-s  Scan      passive RX, band picker, RSSI + payload hex -&gt; SD
  R-b  Beacon    TX "POSEIDON:&lt;uptime&gt;:&lt;lat&gt;,&lt;lon&gt;" every 3s
  R-m  Mesh LF   Meshtastic LongFast US listener (header-only decode)
  R-g  GPS fix   live NMEA: lat/lon/alt/sats/hdop, UTC time</pre></details>

Source: [`src/features/radio_lora.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/radio_lora.cpp) · `feat_lora_beacon()`

### Mesh LF

**Key** `m` · *Radio › LoRa/Mesh*

Meshtastic LongFast US listener.

Tunes 906.875 MHz with LongFast US params (SF11 BW250 CR4/5). Parses Meshtastic packet headers: FROM/TO nodeId, packet ID.

**Related:** [Scan](menu-radio#scan) · [Beacon](menu-radio#beacon) · [Analyzer](menu-radio#analyzer-1) · [Mesh Chat](menu-radio#mesh-chat) · [Mesh Nodes](menu-radio#mesh-nodes) · [Mesh Page](menu-radio#mesh-page) · [Mesh Pos](menu-radio#mesh-pos)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/radio_lora.cpp"><code>src/features/radio_lora.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">radio_lora.cpp — LoRa + GNSS features for the CAP-LoRa1262 hat.

  R-s  Scan      passive RX, band picker, RSSI + payload hex -&gt; SD
  R-b  Beacon    TX "POSEIDON:&lt;uptime&gt;:&lt;lat&gt;,&lt;lon&gt;" every 3s
  R-m  Mesh LF   Meshtastic LongFast US listener (header-only decode)
  R-g  GPS fix   live NMEA: lat/lon/alt/sats/hdop, UTC time</pre></details>

Source: [`src/features/radio_lora.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/radio_lora.cpp) · `feat_lora_meshtastic()`

### Analyzer

**Key** `a` · *Radio › LoRa/Mesh*

LoRa band spectrum + waterfall + scope.

Three visualization modes for LoRa bands: bar spectrum with gradient RSSI + peak hold + dBm grid, waterfall spectrogram heatmap, and live oscilloscope waveform. Covers 430-440, 860-870, 900-930 MHz.

**Hotkeys:** `+` `-` `=` `R` — what each does is in the description above; `?` on the item shows the same help on-device.

**Related:** [Scan](menu-radio#scan) · [Beacon](menu-radio#beacon) · [Mesh LF](menu-radio#mesh-lf) · [Mesh Chat](menu-radio#mesh-chat) · [Mesh Nodes](menu-radio#mesh-nodes) · [Mesh Page](menu-radio#mesh-page) · [Mesh Pos](menu-radio#mesh-pos)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/lora_spectrum.cpp"><code>src/features/lora_spectrum.cpp</code></a>.</p><pre class="hdr">lora_spectrum.cpp — LoRa band activity monitor.

SX1262 gives you wideband RSSI at the currently tuned frequency, not
a per-bin spectrum. Trying to sweep by retuning every pixel column
took ~210 × (standby + setFrequency + startReceive + RSSI) per frame
and hung on BUSY timeouts — freezing the feature on a blank screen.

Redesigned:
  - Tune once at band center, stay in RX
  - Sample ambient RSSI continuously, plot as a time-series
  - Listen for actual LoRa packets (sync = preset sync) and surface
    them as a detected-packet overlay with RSSI / SNR / size / hex
  - Three view modes share the same data pipeline:
      bars     — live RSSI bars with peak hold, time on X
      waterfall — scrolling RSSI heatmap, time on X
      scope    — RSSI waveform at a single frequency, adjustable</pre></details>

Source: [`src/features/lora_spectrum.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/lora_spectrum.cpp) · `feat_lora_spectrum()`

### Mesh Chat

**Key** `c` · *Radio › LoRa/Mesh*

Meshtastic text chat — send + receive.

Live feed of received Meshtastic text messages on the default LongFast channel, with a text input to broadcast back. POSEIDON participates as a real mesh node with a MAC-derived node ID.

**Hotkeys:** `?` `R` `T` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-radio#scan) · [Beacon](menu-radio#beacon) · [Mesh LF](menu-radio#mesh-lf) · [Analyzer](menu-radio#analyzer-1) · [Mesh Nodes](menu-radio#mesh-nodes) · [Mesh Page](menu-radio#mesh-page) · [Mesh Pos](menu-radio#mesh-pos)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/mesh_chat.cpp"><code>src/features/mesh_chat.cpp</code></a>.</p><pre class="hdr">mesh_chat — live Meshtastic text chat.

Top half: scrolling log of received text messages (from, time, text).
Bottom half: input line. ENTER broadcasts. Backtick exits.</pre></details>

Source: [`src/features/mesh_chat.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/mesh_chat.cpp) · `feat_mesh_chat()`

### Mesh Nodes

**Key** `n` · *Radio › LoRa/Mesh*

Live roster of seen Meshtastic nodes.

Scrollable list of all detected mesh nodes with short name, node ID, SNR/RSSI, hops, last-seen, and GPS pin indicator. ENTER on a node opens the direct-message page screen.

**Hotkeys:** `I` — what each does is in the description above; `?` on the item shows the same help on-device.

**Related:** [Scan](menu-radio#scan) · [Beacon](menu-radio#beacon) · [Mesh LF](menu-radio#mesh-lf) · [Analyzer](menu-radio#analyzer-1) · [Mesh Chat](menu-radio#mesh-chat) · [Mesh Page](menu-radio#mesh-page) · [Mesh Pos](menu-radio#mesh-pos)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/mesh_nodes.cpp"><code>src/features/mesh_nodes.cpp</code></a>.</p><pre class="hdr">mesh_nodes — live Meshtastic roster.

Scrollable list of seen nodes: short name / node id / SNR / RSSI / hops /
last-seen / GPS pin indicator. ENTER on a node opens the page feature
targeting that node.</pre></details>

Source: [`src/features/mesh_nodes.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/mesh_nodes.cpp) · `feat_mesh_nodes()`

### Mesh Page

**Key** `p` · *Radio › LoRa/Mesh*

Send a direct message to a specific node.

Type a hex node ID (!xxxxxxxx) and a text message, send as a unicast Meshtastic packet. Or pick a node from the roster first.

**Related:** [Scan](menu-radio#scan) · [Beacon](menu-radio#beacon) · [Mesh LF](menu-radio#mesh-lf) · [Analyzer](menu-radio#analyzer-1) · [Mesh Chat](menu-radio#mesh-chat) · [Mesh Nodes](menu-radio#mesh-nodes) · [Mesh Pos](menu-radio#mesh-pos)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/mesh_page.cpp"><code>src/features/mesh_page.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">mesh_page — send a direct (unicast) Meshtastic text message to a
specific node. Two entry paths:
  1. feat_mesh_page()         — pick node from roster, then type
  2. feat_mesh_page_to(node)  — roster already picked us a node, skip
                                 straight to the type screen</pre></details>

Source: [`src/features/mesh_page.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/mesh_page.cpp) · `feat_mesh_page()`

### Mesh Pos

**Key** `g` · *Radio › LoRa/Mesh*

Toggle our own position broadcasts.

When enabled, POSEIDON broadcasts NodeInfo every 30min and Position every 15min (if GPS has a fix). We'll show up as a pin on other Meshtastic apps within range.

**Hotkeys:** `B` `T` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-radio#scan) · [Beacon](menu-radio#beacon) · [Mesh LF](menu-radio#mesh-lf) · [Analyzer](menu-radio#analyzer-1) · [Mesh Chat](menu-radio#mesh-chat) · [Mesh Nodes](menu-radio#mesh-nodes) · [Mesh Page](menu-radio#mesh-page)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/mesh_position.cpp"><code>src/features/mesh_position.cpp</code></a>.</p><pre class="hdr">mesh_position — toggle background broadcast of POSEIDON's own position
as a Meshtastic Position packet. When enabled, POSEIDON shows up as
a pin in other Meshtastic apps if GPS has a fix.</pre></details>

Source: [`src/features/mesh_position.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/mesh_position.cpp) · `feat_mesh_position()`

Keep reading
