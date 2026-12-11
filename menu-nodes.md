# Nodes (TRIDENT) — full usage

Every Nodes (TRIDENT) menu item, each with complete usage instructions drawn from the firmware itself. Back to the [menu reference index](menu).

## 00 · About — Nodes (TRIDENT): how to use each item

Commands the hub sends to a linked TRIDENT C5 node over ESP-NOW, reaching 5 GHz Wi-Fi and 802.15.4.

Every tool below carries its full description from the firmware’s own help, the hotkeys it reads, its implementation notes, related items and its source file. Generated from [`src/menu.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/menu.cpp), so it matches the build. **16 items.**

**Authorized use only**

Use Poseidon only on equipment you own, or where you have written permission to test. Transmit rules differ by country (FCC, Ofcom, ETSI and others): check what is legal where you are before you transmit. Captured data can hold personal information, so handle it lawfully. If you are unsure whether a use is allowed, treat it as not allowed. Full text: [Legal](https://wilcox101-maker.github.io/poseidon_adv/legal.html) · [Safety and legal use](safety).

## 01 · Nodes — 16 items

Breadcrumb: **Nodes**. Mnemonic keys are on the left of each card.

### Status

**Key** `s` · *Nodes*

Show connected C5 nodes.

Live peer table of C5 nodes. Auto-connects via ESP-NOW Yo-Ho-Ho. P pings every peer, S broadcasts STOP to halt any running scan. Status dot in the corner is green when any C5 is online, red when none are.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan 5G+2G](menu-nodes#scan-5g2g) · [Zigbee sniff](menu-nodes#zigbee-sniff) · [Deauth 5G](menu-nodes#deauth-5g) · [PMKID 5G](menu-nodes#pmkid-5g) · [Nuke 5G + HS](menu-nodes#nuke-5g--hs) · [Probe sniff](menu-nodes#probe-sniff) · [Deauth detect](menu-nodes#deauth-detect) · [Client hunt](menu-nodes#client-hunt) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_scan.cpp"><code>src/features/c5_scan.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">c5_scan — drive a C5 node to do a dual-band WiFi scan and display
the results. Also shows the C5 connection status indicator.</pre></details>

Source: [`src/features/c5_scan.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_scan.cpp) · `feat_c5_status()`

### Scan 5G+2G

**Key** `5` · *Nodes*

Remote dual-band WiFi scan.

Sends CMD\_SCAN\_5G to every C5 peer. Each C5 runs a dual-band WiFi scan (2.4 + 5 GHz) and streams results back in batches of 4 APs per ESP-NOW frame. We dedup by BSSID and sort by RSSI. 5G APs tagged with a magenta 5G badge, 2G in cyan. First pocket tool that can see 5 GHz.

**Related:** [Status](menu-nodes#status) · [Zigbee sniff](menu-nodes#zigbee-sniff) · [Deauth 5G](menu-nodes#deauth-5g) · [PMKID 5G](menu-nodes#pmkid-5g) · [Nuke 5G + HS](menu-nodes#nuke-5g--hs) · [Probe sniff](menu-nodes#probe-sniff) · [Deauth detect](menu-nodes#deauth-detect) · [Client hunt](menu-nodes#client-hunt) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_scan.cpp"><code>src/features/c5_scan.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">c5_scan — drive a C5 node to do a dual-band WiFi scan and display
the results. Also shows the C5 connection status indicator.</pre></details>

Source: [`src/features/c5_scan.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_scan.cpp) · `feat_c5_scan_5g()`

### Zigbee sniff

**Key** `z` · *Nodes*

Remote 802.15.4 capture.

Sends CMD\_SCAN\_ZB with 0xFF (channel hop 11-26). C5 puts its 802.15.4 radio in promisc and streams frame summaries (channel, RSSI, type, PAN, addresses) back over ESP-NOW. Catches Zigbee beacons, Thread packets, smart locks/bulbs, anything on 802.15.4 in range.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Status](menu-nodes#status) · [Scan 5G+2G](menu-nodes#scan-5g2g) · [Deauth 5G](menu-nodes#deauth-5g) · [PMKID 5G](menu-nodes#pmkid-5g) · [Nuke 5G + HS](menu-nodes#nuke-5g--hs) · [Probe sniff](menu-nodes#probe-sniff) · [Deauth detect](menu-nodes#deauth-detect) · [Client hunt](menu-nodes#client-hunt) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_scan.cpp"><code>src/features/c5_scan.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">c5_scan — drive a C5 node to do a dual-band WiFi scan and display
the results. Also shows the C5 connection status indicator.</pre></details>

Source: [`src/features/c5_scan.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_scan.cpp) · `feat_c5_scan_zb()`

### Deauth 5G

**Key** `d` · *Nodes*

5 GHz deauth attack via C5.

ESP32-S3 cannot transmit on 5 GHz — but the C5 can. Pick a 5 GHz AP from the dual-band scan, or hit X to broadcast-deauth every AP on its channel. C5 streams live frame counts back so you see attack rate in real time. First pocket tool that can deauth 5 GHz networks.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Status](menu-nodes#status) · [Scan 5G+2G](menu-nodes#scan-5g2g) · [Zigbee sniff](menu-nodes#zigbee-sniff) · [PMKID 5G](menu-nodes#pmkid-5g) · [Nuke 5G + HS](menu-nodes#nuke-5g--hs) · [Probe sniff](menu-nodes#probe-sniff) · [Deauth detect](menu-nodes#deauth-detect) · [Client hunt](menu-nodes#client-hunt) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_scan.cpp"><code>src/features/c5_scan.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">c5_scan — drive a C5 node to do a dual-band WiFi scan and display
the results. Also shows the C5 connection status indicator.</pre></details>

Source: [`src/features/c5_scan.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_scan.cpp) · `feat_c5_deauth_5g()`

### PMKID 5G

**Key** `p` · *Nodes*

5 GHz PMKID capture via C5.

The ESP32-S3 side can't receive on 5 GHz — which means it physically cannot capture handshakes from 5 GHz networks. C5 closes that gap. Pick a 5 GHz target, C5 locks its promisc receiver to the channel + BSSID and watches for EAPOL-Key M1 frames carrying a PMKID KDE. Hits stream back over ESP-NOW and write to /poseidon/captures/wifi/hashcat.22000 in WPA\*01\* format for offline cracking. Pair with Deauth 5G to force clients to reconnect and cough up a fresh M1.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Status](menu-nodes#status) · [Scan 5G+2G](menu-nodes#scan-5g2g) · [Zigbee sniff](menu-nodes#zigbee-sniff) · [Deauth 5G](menu-nodes#deauth-5g) · [Nuke 5G + HS](menu-nodes#nuke-5g--hs) · [Probe sniff](menu-nodes#probe-sniff) · [Deauth detect](menu-nodes#deauth-detect) · [Client hunt](menu-nodes#client-hunt) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_scan.cpp"><code>src/features/c5_scan.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">c5_scan — drive a C5 node to do a dual-band WiFi scan and display
the results. Also shows the C5 connection status indicator.</pre></details>

Source: [`src/features/c5_scan.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_scan.cpp) · `feat_c5_pmkid_5g()`

### Nuke 5G + HS

**Key** `n` · *Nodes*

Deauth-all + handshake capture, 5 GHz.

The 5 GHz equivalent of the WiFi -> Deauth all feature. Scans 5 GHz, then rotates every 6 s through every AP found: C5 fires a 4-second broadcast deauth AND starts a 5-second HS capture listening on the same channel. Clients that get kicked re-auth right into the capture window. Both handshakes (WPA\*02\*) and PMKIDs (WPA\*01\*) that land go straight to /poseidon/captures/wifi/hashcat.22000. Runs until ESC. Glitch splash aesthetic — live target + hit counts on-screen.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Status](menu-nodes#status) · [Scan 5G+2G](menu-nodes#scan-5g2g) · [Zigbee sniff](menu-nodes#zigbee-sniff) · [Deauth 5G](menu-nodes#deauth-5g) · [PMKID 5G](menu-nodes#pmkid-5g) · [Probe sniff](menu-nodes#probe-sniff) · [Deauth detect](menu-nodes#deauth-detect) · [Client hunt](menu-nodes#client-hunt) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_scan.cpp"><code>src/features/c5_scan.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">c5_scan — drive a C5 node to do a dual-band WiFi scan and display
the results. Also shows the C5 connection status indicator.</pre></details>

Source: [`src/features/c5_scan.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_scan.cpp) · `feat_c5_nuke_5g()`

### Probe sniff

**Key** `r` · *Nodes*

Log probe requests (passive).

Sends CMD\_PROBE\_SNIFF (hop 1-13). C5 logs 802.11 probe requests — the SSIDs nearby phones/laptops are actively searching for, plus wildcard (broadcast) probes. Dedup by (source, SSID). Passive: receive-only, no frames transmitted. Walk a device with WiFi on to see it appear.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Status](menu-nodes#status) · [Scan 5G+2G](menu-nodes#scan-5g2g) · [Zigbee sniff](menu-nodes#zigbee-sniff) · [Deauth 5G](menu-nodes#deauth-5g) · [PMKID 5G](menu-nodes#pmkid-5g) · [Nuke 5G + HS](menu-nodes#nuke-5g--hs) · [Deauth detect](menu-nodes#deauth-detect) · [Client hunt](menu-nodes#client-hunt) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_tier1.cpp"><code>src/features/c5_tier1.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">c5_tier1.cpp — S3 menu screens for the Phase 1 Tier 1 C5 passive features:
probe sniff, deauth detect, client hunt, and spectrum (frame-activity)
sweep. The ESP-NOW senders and result collectors already live in c5_cmd;
each screen just fires the sender once and polls the matching collector,
mirroring feat_c5_scan_zb's dashboard loop. ESC stops (sends CMD_STOP).</pre></details>

Source: [`src/features/c5_tier1.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_tier1.cpp) · `feat_c5_probe_sniff()`

### Deauth detect

**Key** `w` · *Nodes*

Spot deauth/disassoc (passive).

Sends CMD\_DEAUTH\_DETECT (hop 1-13). C5 passively watches for deauth (0xC0) and disassoc (0xA0) management frames and reports source, destination and reason code. Spot someone else's deauth attack, or confirm your own Deauth 5G is landing. Receive-only.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Status](menu-nodes#status) · [Scan 5G+2G](menu-nodes#scan-5g2g) · [Zigbee sniff](menu-nodes#zigbee-sniff) · [Deauth 5G](menu-nodes#deauth-5g) · [PMKID 5G](menu-nodes#pmkid-5g) · [Nuke 5G + HS](menu-nodes#nuke-5g--hs) · [Probe sniff](menu-nodes#probe-sniff) · [Client hunt](menu-nodes#client-hunt) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_tier1.cpp"><code>src/features/c5_tier1.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">c5_tier1.cpp — S3 menu screens for the Phase 1 Tier 1 C5 passive features:
probe sniff, deauth detect, client hunt, and spectrum (frame-activity)
sweep. The ESP-NOW senders and result collectors already live in c5_cmd;
each screen just fires the sender once and polls the matching collector,
mirroring feat_c5_scan_zb's dashboard loop. ESC stops (sends CMD_STOP).</pre></details>

Source: [`src/features/c5_tier1.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_tier1.cpp) · `feat_c5_deauth_detect()`

### Client hunt

**Key** `h` · *Nodes*

Find STAs per AP (passive).

Sends CMD\_CLIENTS\_HUNT (5 GHz hop 36-165). C5 watches data frames and reports STA<->BSSID associations — which clients are on which access point. Dedup by (STA, BSSID). Receive-only passive reconnaissance.

**Related:** [Status](menu-nodes#status) · [Scan 5G+2G](menu-nodes#scan-5g2g) · [Zigbee sniff](menu-nodes#zigbee-sniff) · [Deauth 5G](menu-nodes#deauth-5g) · [PMKID 5G](menu-nodes#pmkid-5g) · [Nuke 5G + HS](menu-nodes#nuke-5g--hs) · [Probe sniff](menu-nodes#probe-sniff) · [Deauth detect](menu-nodes#deauth-detect) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_tier1.cpp"><code>src/features/c5_tier1.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">c5_tier1.cpp — S3 menu screens for the Phase 1 Tier 1 C5 passive features:
probe sniff, deauth detect, client hunt, and spectrum (frame-activity)
sweep. The ESP-NOW senders and result collectors already live in c5_cmd;
each screen just fires the sender once and polls the matching collector,
mirroring feat_c5_scan_zb's dashboard loop. ESC stops (sends CMD_STOP).</pre></details>

Source: [`src/features/c5_tier1.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_tier1.cpp) · `feat_c5_clients()`

### Activity sweep

**Key** `a` · *Nodes*

Per-channel peak RSSI.

Sends CMD\_SPECTRUM. C5 sweeps 2.4 GHz 1-13 plus a 5 GHz spread and reports the peak RSSI of received frames per channel as a bar chart. This is a frame-activity heatmap, not a true RF spectrum analyzer (the driver has no energy-detect API). Runs until ESC.

**Related:** [Status](menu-nodes#status) · [Scan 5G+2G](menu-nodes#scan-5g2g) · [Zigbee sniff](menu-nodes#zigbee-sniff) · [Deauth 5G](menu-nodes#deauth-5g) · [PMKID 5G](menu-nodes#pmkid-5g) · [Nuke 5G + HS](menu-nodes#nuke-5g--hs) · [Probe sniff](menu-nodes#probe-sniff) · [Deauth detect](menu-nodes#deauth-detect) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_tier1.cpp"><code>src/features/c5_tier1.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">c5_tier1.cpp — S3 menu screens for the Phase 1 Tier 1 C5 passive features:
probe sniff, deauth detect, client hunt, and spectrum (frame-activity)
sweep. The ESP-NOW senders and result collectors already live in c5_cmd;
each screen just fires the sender once and polls the matching collector,
mirroring feat_c5_scan_zb's dashboard loop. ESC stops (sends CMD_STOP).</pre></details>

Source: [`src/features/c5_tier1.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_tier1.cpp) · `feat_c5_spectrum()`

### Diagnostics

**Key** `g` · *Nodes*

Per-node link + health.

Read-only health view for each C5/TRIDENT node: link RSSI, free heap, last-seen, capability badges (5G / 15.4), ping round-trip, and the latest channel/frame count. All from data already received over ESP-NOW — no node reflash, no protocol change. Press p to ping.

**Related:** [Status](menu-nodes#status) · [Scan 5G+2G](menu-nodes#scan-5g2g) · [Zigbee sniff](menu-nodes#zigbee-sniff) · [Deauth 5G](menu-nodes#deauth-5g) · [PMKID 5G](menu-nodes#pmkid-5g) · [Nuke 5G + HS](menu-nodes#nuke-5g--hs) · [Probe sniff](menu-nodes#probe-sniff) · [Deauth detect](menu-nodes#deauth-detect) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_tier1.cpp"><code>src/features/c5_tier1.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">c5_tier1.cpp — S3 menu screens for the Phase 1 Tier 1 C5 passive features:
probe sniff, deauth detect, client hunt, and spectrum (frame-activity)
sweep. The ESP-NOW senders and result collectors already live in c5_cmd;
each screen just fires the sender once and polls the matching collector,
mirroring feat_c5_scan_zb's dashboard loop. ESC stops (sends CMD_STOP).</pre></details>

Source: [`src/features/c5_tier1.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_tier1.cpp) · `feat_c5_diag()`

### Beacon spam

**Key** `b` · *Nodes*

Fake AP flood (2.4/5 GHz).

Sends CMD\_BEACON\_SPAM. The C5 floods fake OPEN beacons so nearby scanners fill with junk SSIDs — and unlike the S3 it can do this on 5 GHz too. Pick a channel preset and a mode (built-in meme list or a rickroll-themed set), then it runs until ESC. Live frame count streams back over ESP-NOW.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Status](menu-nodes#status) · [Scan 5G+2G](menu-nodes#scan-5g2g) · [Zigbee sniff](menu-nodes#zigbee-sniff) · [Deauth 5G](menu-nodes#deauth-5g) · [PMKID 5G](menu-nodes#pmkid-5g) · [Nuke 5G + HS](menu-nodes#nuke-5g--hs) · [Probe sniff](menu-nodes#probe-sniff) · [Deauth detect](menu-nodes#deauth-detect) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_tier2.cpp"><code>src/features/c5_tier2.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">UI OWNERSHIP: these C5 menu screens are UI code and are owned by the UI
Engineer (see claude/agents/ui-engineer.md). They follow the repo's existing
feat_c5_*() function pattern, NOT the screen-object/widget architecture the
UIE doc drives toward — keep, refactor, or rebuild as UIE sees fit. The
firmware/protocol boundary and the stable command/collector API to build
against are written up in claude/c5-ui-handoff.md. The ESP-NOW senders,
node handlers, and wire protocol are firmware-side and change separately.

c5_tier2.cpp — S3 menu screens for the Phase 1 Tier 2 C5 TX/SoftAP features:
beacon spam, CIW (SSID-injection beacon spam), AP clone, and Karma. The
ESP-NOW senders already live in c5_cmd; each screen gathers the few params
(channel preset, mode/category, or a target AP), fires the sender once, and
then polls the RESP_STATUS stream — c5_status_frames()/c5_status_channel() —
exactly like feat_c5_deauth_5g's live dashboard. ESC stops (sends CMD_STOP).

Channel discipline note (see c5_node/main/softap.h): APCLONE/KARMA host a
real SoftAP, and while it sits on a non-ch1 channel the C5's ESP-NOW link to
us (ch 1) is unreachable, so a mid-run ESC only lands reliably when the AP is
on ch 1. Both screens therefore host on ch 1 by default; the firmware's
5-minute safety cap is the backstop regardless.</pre></details>

Source: [`src/features/c5_tier2.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_tier2.cpp) · `feat_c5_beacon_spam()`

### CIW inject

**Key** `c` · *Nodes*

SSID-injection fuzz beacons.

Sends CMD\_CIW. Beacon spam whose SSIDs are robustness-fuzz canaries (cmd-inject / fmt-string / log4j / xss / path-trav), rotated every ~500 ms, to test how YOUR OWN scanners and loggers handle hostile SSID text. Each is truncated to 32 chars — a display/log test vector, not a working exploit. Runs until ESC.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Status](menu-nodes#status) · [Scan 5G+2G](menu-nodes#scan-5g2g) · [Zigbee sniff](menu-nodes#zigbee-sniff) · [Deauth 5G](menu-nodes#deauth-5g) · [PMKID 5G](menu-nodes#pmkid-5g) · [Nuke 5G + HS](menu-nodes#nuke-5g--hs) · [Probe sniff](menu-nodes#probe-sniff) · [Deauth detect](menu-nodes#deauth-detect) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_tier2.cpp"><code>src/features/c5_tier2.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">UI OWNERSHIP: these C5 menu screens are UI code and are owned by the UI
Engineer (see claude/agents/ui-engineer.md). They follow the repo's existing
feat_c5_*() function pattern, NOT the screen-object/widget architecture the
UIE doc drives toward — keep, refactor, or rebuild as UIE sees fit. The
firmware/protocol boundary and the stable command/collector API to build
against are written up in claude/c5-ui-handoff.md. The ESP-NOW senders,
node handlers, and wire protocol are firmware-side and change separately.

c5_tier2.cpp — S3 menu screens for the Phase 1 Tier 2 C5 TX/SoftAP features:
beacon spam, CIW (SSID-injection beacon spam), AP clone, and Karma. The
ESP-NOW senders already live in c5_cmd; each screen gathers the few params
(channel preset, mode/category, or a target AP), fires the sender once, and
then polls the RESP_STATUS stream — c5_status_frames()/c5_status_channel() —
exactly like feat_c5_deauth_5g's live dashboard. ESC stops (sends CMD_STOP).

Channel discipline note (see c5_node/main/softap.h): APCLONE/KARMA host a
real SoftAP, and while it sits on a non-ch1 channel the C5's ESP-NOW link to
us (ch 1) is unreachable, so a mid-run ESC only lands reliably when the AP is
on ch 1. Both screens therefore host on ch 1 by default; the firmware's
5-minute safety cap is the backstop regardless.</pre></details>

Source: [`src/features/c5_tier2.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_tier2.cpp) · `feat_c5_ciw()`

### AP clone

**Key** `o` · *Nodes*

SoftAP honeypot of a scanned AP.

Sends CMD\_APCLONE. Scan, pick an AP, and the C5 stands up an OPEN SoftAP with that SSID so clients associate to it. Hosts on the AP's channel when it's 2.4 GHz, else ch 1 (5 GHz SoftAP is unreliable and would break the ESP-NOW control link). Runs until ESC or the C5's 5-minute safety cap.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Status](menu-nodes#status) · [Scan 5G+2G](menu-nodes#scan-5g2g) · [Zigbee sniff](menu-nodes#zigbee-sniff) · [Deauth 5G](menu-nodes#deauth-5g) · [PMKID 5G](menu-nodes#pmkid-5g) · [Nuke 5G + HS](menu-nodes#nuke-5g--hs) · [Probe sniff](menu-nodes#probe-sniff) · [Deauth detect](menu-nodes#deauth-detect) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_tier2.cpp"><code>src/features/c5_tier2.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">UI OWNERSHIP: these C5 menu screens are UI code and are owned by the UI
Engineer (see claude/agents/ui-engineer.md). They follow the repo's existing
feat_c5_*() function pattern, NOT the screen-object/widget architecture the
UIE doc drives toward — keep, refactor, or rebuild as UIE sees fit. The
firmware/protocol boundary and the stable command/collector API to build
against are written up in claude/c5-ui-handoff.md. The ESP-NOW senders,
node handlers, and wire protocol are firmware-side and change separately.

c5_tier2.cpp — S3 menu screens for the Phase 1 Tier 2 C5 TX/SoftAP features:
beacon spam, CIW (SSID-injection beacon spam), AP clone, and Karma. The
ESP-NOW senders already live in c5_cmd; each screen gathers the few params
(channel preset, mode/category, or a target AP), fires the sender once, and
then polls the RESP_STATUS stream — c5_status_frames()/c5_status_channel() —
exactly like feat_c5_deauth_5g's live dashboard. ESC stops (sends CMD_STOP).

Channel discipline note (see c5_node/main/softap.h): APCLONE/KARMA host a
real SoftAP, and while it sits on a non-ch1 channel the C5's ESP-NOW link to
us (ch 1) is unreachable, so a mid-run ESC only lands reliably when the AP is
on ch 1. Both screens therefore host on ch 1 by default; the firmware's
5-minute safety cap is the backstop regardless.</pre></details>

Source: [`src/features/c5_tier2.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_tier2.cpp) · `feat_c5_apclone()`

### Karma

**Key** `k` · *Nodes*

Auto-clone a probed SSID.

Sends CMD\_KARMA. The C5 sniffs for a directed probe request (a client actively looking for a named network), then auto-clones that SSID as an OPEN SoftAP on ch 1 so the client auto-joins. = probe sniff + AP clone. Runs until ESC or the 5-minute safety cap.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Status](menu-nodes#status) · [Scan 5G+2G](menu-nodes#scan-5g2g) · [Zigbee sniff](menu-nodes#zigbee-sniff) · [Deauth 5G](menu-nodes#deauth-5g) · [PMKID 5G](menu-nodes#pmkid-5g) · [Nuke 5G + HS](menu-nodes#nuke-5g--hs) · [Probe sniff](menu-nodes#probe-sniff) · [Deauth detect](menu-nodes#deauth-detect) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_tier2.cpp"><code>src/features/c5_tier2.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">UI OWNERSHIP: these C5 menu screens are UI code and are owned by the UI
Engineer (see claude/agents/ui-engineer.md). They follow the repo's existing
feat_c5_*() function pattern, NOT the screen-object/widget architecture the
UIE doc drives toward — keep, refactor, or rebuild as UIE sees fit. The
firmware/protocol boundary and the stable command/collector API to build
against are written up in claude/c5-ui-handoff.md. The ESP-NOW senders,
node handlers, and wire protocol are firmware-side and change separately.

c5_tier2.cpp — S3 menu screens for the Phase 1 Tier 2 C5 TX/SoftAP features:
beacon spam, CIW (SSID-injection beacon spam), AP clone, and Karma. The
ESP-NOW senders already live in c5_cmd; each screen gathers the few params
(channel preset, mode/category, or a target AP), fires the sender once, and
then polls the RESP_STATUS stream — c5_status_frames()/c5_status_channel() —
exactly like feat_c5_deauth_5g's live dashboard. ESC stops (sends CMD_STOP).

Channel discipline note (see c5_node/main/softap.h): APCLONE/KARMA host a
real SoftAP, and while it sits on a non-ch1 channel the C5's ESP-NOW link to
us (ch 1) is unreachable, so a mid-run ESC only lands reliably when the AP is
on ch 1. Both screens therefore host on ch 1 by default; the firmware's
5-minute safety cap is the backstop regardless.</pre></details>

Source: [`src/features/c5_tier2.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_tier2.cpp) · `feat_c5_karma()`

### GODZILLA dets

**Key** `x` · *Nodes*

Detections from GODZILLA nodes.

Passive bench view of what GODZILLA sensor nodes publish over ESP-NOW (Wi-Fi/BLE detections: trackers, Remote ID, Flock, Raven, APs, STAs). Shows accepted vs rejected frames and the newest rows with family, RSSI, node and age. Sends nothing. c clears.

**Hotkeys:** `C` — what each does is in the description above; `?` on the item shows the same help on-device.

**Related:** [Status](menu-nodes#status) · [Scan 5G+2G](menu-nodes#scan-5g2g) · [Zigbee sniff](menu-nodes#zigbee-sniff) · [Deauth 5G](menu-nodes#deauth-5g) · [PMKID 5G](menu-nodes#pmkid-5g) · [Nuke 5G + HS](menu-nodes#nuke-5g--hs) · [Probe sniff](menu-nodes#probe-sniff) · [Deauth detect](menu-nodes#deauth-detect) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_godzilla.cpp"><code>src/features/c5_godzilla.cpp</code></a>.</p><pre class="hdr">c5_godzilla.cpp — GODZILLA detections bench view (C5 menu -&gt; x).

Passive and read-only: sends no command and transmits nothing beyond the
ESP-NOW link c5_begin() already brings up. It shows what GODZILLA nodes
have published (types 60/61, merged by godzilla_det.h via c5_cmd):
  - accepted / rejected detection frames and the row count,
  - the newest rows: family, RSSI, address tail, node id, age.
Keys: c = clear results, ` (ESC) = back.

Meant for the owner's first bench run of the 1.85B node: if "frames" rises the
wire works; if "rej" rises instead, the node is off-contract (see
docs/godzilla-detection-publish-contract.md).</pre></details>

Source: [`src/features/c5_godzilla.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/c5_godzilla.cpp) · `feat_c5_godzilla()`

Keep reading
