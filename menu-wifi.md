# WiFi — full usage

Every WiFi menu item, each with complete usage instructions drawn from the firmware itself. Back to the [menu reference index](menu).

## 00 · About — WiFi: how to use each item

The 2.4 GHz Wi-Fi suite on the hub's own radio. Each tool below has its full usage, straight from the firmware.

Every tool below carries its full description from the firmware’s own help, the hotkeys it reads, its implementation notes, related items and its source file. Generated from [`src/menu.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/menu.cpp), so it matches the build. **21 items.**

**Authorized use only**

Use Poseidon only on equipment you own, or where you have written permission to test. Transmit rules differ by country (FCC, Ofcom, ETSI and others): check what is legal where you are before you transmit. Captured data can hold personal information, so handle it lawfully. If you are unsure whether a use is allowed, treat it as not allowed. Full text: [Legal](https://wilcox101-maker.github.io/poseidon_adv/legal.html) · [Safety and legal use](safety).

## 01 · WiFi — 21 items

Breadcrumb: **WiFi**. Mnemonic keys are on the left of each card.

### Scan

**Key** `s` · *WiFi*

Scan + list nearby APs.

Actively scans 2.4 GHz for nearby WiFi APs. Shows SSID, BSSID, channel, RSSI, and auth type. Press ENTER on an AP to open details where hotkeys D/X/C/P jump straight into attacks against that AP.

**Hotkeys:** `?` `C` `D` `L` `M` `O` `P` `R` `S` `X` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Clients](menu-wifi#clients) · [AP Clients](menu-wifi#ap-clients) · [Deauth](menu-wifi#deauth) · [Deauth all](menu-wifi#deauth-all) · [Deauth det.](menu-wifi#deauth-det) · [AP Clone](menu-wifi#ap-clone) · [Portal](menu-wifi#portal) · [Evil Twin](menu-wifi#evil-twin) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_scan.cpp"><code>src/features/wifi_scan.cpp</code></a>.</p><pre class="hdr">wifi_scan — reference feature. Shows the POSEIDON pattern:

  1. Enter feature: radio_switch(RADIO_WIFI), start async scan task.
  2. While running: UI shows live status, keyboard is responsive.
  3. Results list: letter hotkeys for actions (D=deauth, C=clone,
     I=info, P=portal, O=open-only filter, / = typed filter).
  4. ESC: drop out, caller decides radio teardown.

This is the template. Every feature should follow this shape —
never block the UI, always let the keyboard drive actions.</pre></details>

Source: [`src/features/wifi_scan.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_scan.cpp) · `feat_wifi_scan()`

### Clients

**Key** `l` · *WiFi*

Hunt ALL clients (all channels).

Channel-hops 1-13 in promisc mode, catalogs every STA-BSSID pair. Hotkeys per selected client: D=unicast deauth, X=broadcast deauth the whole AP, L=lock channel, H=resume hop.

**Hotkeys:** `D` `H` `L` `X` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-wifi#scan) · [AP Clients](menu-wifi#ap-clients) · [Deauth](menu-wifi#deauth) · [Deauth all](menu-wifi#deauth-all) · [Deauth det.](menu-wifi#deauth-det) · [AP Clone](menu-wifi#ap-clone) · [Portal](menu-wifi#portal) · [Evil Twin](menu-wifi#evil-twin) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_clients_all.cpp"><code>src/features/wifi_clients_all.cpp</code></a>.</p><pre class="hdr">wifi_clients_all — global client hunter.

Channel-hops 1-13 in promiscuous mode, sniffing every data frame.
Builds a table of (STA, BSSID) pairs with last-seen + RSSI + channel.
No pre-selection of an AP required.

Hotkeys on selected client:
  D = deauth that one client only (unicast)
  X = broadcast deauth the whole AP this client is on
  L = lock to this client's channel (stop hopping)
  H = unlock / resume hopping</pre></details>

Source: [`src/features/wifi_clients_all.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_clients_all.cpp) · `feat_wifi_clients_all()`

### AP Clients

**Key** `o` · *WiFi*

List STAs on last-scanned AP only.

Channel-locks to one selected AP and lists only the clients associated with it. Faster than the global hunt when you already know your target.

**Hotkeys:** `D` `H` `S` — what each does is in the description above; `?` on the item shows the same help on-device.

**Related:** [Scan](menu-wifi#scan) · [Clients](menu-wifi#clients) · [Deauth](menu-wifi#deauth) · [Deauth all](menu-wifi#deauth-all) · [Deauth det.](menu-wifi#deauth-det) · [AP Clone](menu-wifi#ap-clone) · [Portal](menu-wifi#portal) · [Evil Twin](menu-wifi#evil-twin) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_clients.cpp"><code>src/features/wifi_clients.cpp</code></a>.</p><pre class="hdr">wifi_clients — list STA clients connected to a target AP.

Locks channel to the target AP, listens for data frames going to or
from that BSSID, extracts the STA MAC(s). Shows a live table of
seen clients with last-seen timestamp and RSSI.

Press D on a highlighted client to deauth just that one (unicast
deauth to the client MAC spoofed-from the AP).</pre></details>

Source: [`src/features/wifi_clients.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_clients.cpp) · `feat_wifi_clients()`

### Deauth

**Key** `d` · *WiFi*

Jam target AP (typed or picked).

Sends 802.11 deauthentication frames spoofing the target AP. Disconnects clients repeatedly. Can type a BSSID manually or hand off from Scan.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-wifi#scan) · [Clients](menu-wifi#clients) · [AP Clients](menu-wifi#ap-clients) · [Deauth all](menu-wifi#deauth-all) · [Deauth det.](menu-wifi#deauth-det) · [AP Clone](menu-wifi#ap-clone) · [Portal](menu-wifi#portal) · [Evil Twin](menu-wifi#evil-twin) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_deauth.cpp"><code>src/features/wifi_deauth.cpp</code></a>.</p><pre class="hdr">wifi_deauth — targeted deauth against a specific BSSID.

Two paths in:
  1. Fresh entry: user types the BSSID (AA:BB:CC:DD:EE:FF) and channel
  2. From WiFi scan: g_last_selected_ap is pre-filled, user just hits ENTER

Attack pipeline (per iteration):
  - channel-lock to the target
  - passively snoop data frames to harvest STA MACs talking to the BSSID
  - fire a broadcast deauth+disassoc pair (kicks everyone)
  - fire unicast deauth+disassoc pairs to each harvested STA
  - repeat

This mirrors aircrack-ng `--deauth 64`: alternating broadcast / unicast
improves kick rate. Sequence numbers increment per frame so modern
client drivers don't silently rate-limit us as duplicate mgmt traffic.

ESC stops the attack. SPACE pauses and can resume.

NOTE: Protected Management Frames (802.11w / WPA3 / WPA2-Enterprise)
cryptographically sign deauth/disassoc. This attack cannot kick PMF
clients — we warn the user at start and let them proceed for logging
purposes if they want to verify PMF is actually enabled.</pre></details>

Source: [`src/features/wifi_deauth.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_deauth.cpp) · `feat_wifi_deauth()`

### Deauth all

**Key** `x` · *WiFi*

Broadcast deauth all clients of AP.

Broadcast deauth addressed to FF:FF:FF:FF:FF:FF — kicks every client of the target AP simultaneously. Combine with Handshake capture for fast 4-way grabs on reconnect.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-wifi#scan) · [Clients](menu-wifi#clients) · [AP Clients](menu-wifi#ap-clients) · [Deauth](menu-wifi#deauth) · [Deauth det.](menu-wifi#deauth-det) · [AP Clone](menu-wifi#ap-clone) · [Portal](menu-wifi#portal) · [Evil Twin](menu-wifi#evil-twin) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_deauth_extras.cpp"><code>src/features/wifi_deauth_extras.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">wifi_deauth_extras — broadcast deauth (kick ALL clients on an AP at
once) and passive deauth detector.</pre></details>

Source: [`src/features/wifi_deauth_extras.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_deauth_extras.cpp) · `feat_wifi_deauth_broadcast()`

### Deauth det.

**Key** `e` · *WiFi*

Passive deauth frame detector.

Sniffs the air for deauth/disassoc frames. Shows live rate + last source BSSID. Catches other attackers near you.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-wifi#scan) · [Clients](menu-wifi#clients) · [AP Clients](menu-wifi#ap-clients) · [Deauth](menu-wifi#deauth) · [Deauth all](menu-wifi#deauth-all) · [AP Clone](menu-wifi#ap-clone) · [Portal](menu-wifi#portal) · [Evil Twin](menu-wifi#evil-twin) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_deauth_extras.cpp"><code>src/features/wifi_deauth_extras.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">wifi_deauth_extras — broadcast deauth (kick ALL clients on an AP at
once) and passive deauth detector.</pre></details>

Source: [`src/features/wifi_deauth_extras.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_deauth_extras.cpp) · `feat_wifi_deauth_detect()`

### AP Clone

**Key** `c` · *WiFi*

Mirror scanned AP, lure clients.

Spins up a SoftAP using the last-scanned target's SSID. Devices that saved the real network may auto-roam to us. Pair with Portal for creds.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-wifi#scan) · [Clients](menu-wifi#clients) · [AP Clients](menu-wifi#ap-clients) · [Deauth](menu-wifi#deauth) · [Deauth all](menu-wifi#deauth-all) · [Deauth det.](menu-wifi#deauth-det) · [Portal](menu-wifi#portal) · [Evil Twin](menu-wifi#evil-twin) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_portal.cpp"><code>src/features/wifi_portal.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">wifi_portal — evil captive portal with 4 phishing templates.

Components:
  1. SoftAP with the chosen SSID (open network — no password).
  2. DNS server binds to port 53, answers every query with our AP IP
     so the victim's phone auto-opens the portal.
  3. HTTP server on port 80 serves the portal HTML and captures form
     POSTs (/login) into /poseidon/credentials/creds.log on SD card.

Templates: Google, Facebook, Microsoft, Free WiFi. User picks one.

AP Clone mode: same infra but the SoftAP's SSID is the most recently
selected real AP from wifi_scan (via g_last_selected_ap). Victim
devices that saved the real AP will auto-roam.</pre></details>

Source: [`src/features/wifi_portal.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_portal.cpp) · `feat_wifi_apclone()`

### Portal

**Key** `p` · *WiFi*

Evil captive portal (19 templates).

Captive portal with DNS hijack. 19 templates: Google, Facebook, Microsoft, Free WiFi, Apple ID, Office 365, LinkedIn, Amazon, Netflix, Instagram, Hotel WiFi, Starbucks, Airport WiFi, Router Admin, Router Firmware, Starlink, Tesla WiFi, Zoom, Company SSO. Logs creds to /poseidon/credentials/creds.log on SD. NOTE: brings up the AP via raw IDF (Bruce libs crash WiFi.softAP), which releases the BTDM heap one-way -- BLE features will be dead until reboot.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-wifi#scan) · [Clients](menu-wifi#clients) · [AP Clients](menu-wifi#ap-clients) · [Deauth](menu-wifi#deauth) · [Deauth all](menu-wifi#deauth-all) · [Deauth det.](menu-wifi#deauth-det) · [AP Clone](menu-wifi#ap-clone) · [Evil Twin](menu-wifi#evil-twin) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_portal.cpp"><code>src/features/wifi_portal.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">wifi_portal — evil captive portal with 4 phishing templates.

Components:
  1. SoftAP with the chosen SSID (open network — no password).
  2. DNS server binds to port 53, answers every query with our AP IP
     so the victim's phone auto-opens the portal.
  3. HTTP server on port 80 serves the portal HTML and captures form
     POSTs (/login) into /poseidon/credentials/creds.log on SD card.

Templates: Google, Facebook, Microsoft, Free WiFi. User picks one.

AP Clone mode: same infra but the SoftAP's SSID is the most recently
selected real AP from wifi_scan (via g_last_selected_ap). Victim
devices that saved the real AP will auto-roam.</pre></details>

Source: [`src/features/wifi_portal.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_portal.cpp) · `feat_wifi_portal()`

### Evil Twin

**Key** `i` · *WiFi*

Clone AP + portal + auto-deauth chain.

One-button chained attack against the last-scanned AP. Time-slices the radio: 5s DEAUTH burst (raw STA mode, broadcast deauth at the target BSSID on its channel) then 25s PORTAL (raw AP mode beaconing the target SSID + DNS hijack + Free WiFi captive page) repeating until ESC. Kicked clients re-associate to the rogue, hit the portal, leak creds to /poseidon/credentials/creds.log. Concurrent APSTA is fragile on Bruce libs -- time-slicing is the only stable path. PMF/WPA3 targets won't be kicked (deauth dropped) but the portal still works for any client that joins. 5G targets unsupported (S3 is 2.4 GHz only). Releases BTDM heap one-way -- BLE features dead until reboot.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-wifi#scan) · [Clients](menu-wifi#clients) · [AP Clients](menu-wifi#ap-clients) · [Deauth](menu-wifi#deauth) · [Deauth all](menu-wifi#deauth-all) · [Deauth det.](menu-wifi#deauth-det) · [AP Clone](menu-wifi#ap-clone) · [Portal](menu-wifi#portal) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/evil_twin.cpp"><code>src/features/evil_twin.cpp</code></a>.</p><pre class="hdr">evil_twin — chained AP-clone + Evil Portal + periodic deauth.

One-button workflow:
  1. Operator picks a target AP in WiFi -&gt; Scan.
  2. This feature time-slices the radio between two phases:
       PHASE A (5 s): raw-IDF STA mode + promiscuous, broadcast
                      deauth at target BSSID every 2 s so clients
                      fall off the real AP and re-associate.
       PHASE B (25 s): raw-IDF AP mode beaconing the target's SSID
                       on the target's channel, DNS hijack + HTTP
                       captive portal serving HTML_FREEWIFI,
                       catches creds to /poseidon/credentials/creds.log.
  3. Cycle repeats until ESC.

Why time-slice instead of APSTA: Bruce-pinned libs crash
ieee80211_hostap_attach on softAP under heap pressure and starve the
AP TX pool when raw deauth shares the same WiFi state machine. Two
separate clean cycles is the only stable path. Same recipe both
wifi_portal.cpp and wifi_beacon_spam.cpp rely on, alternated.

Critical quirks (Bruce libs):
  - WiFi.softAP() crashes; we use raw esp_wifi_* with reduced bufs.
  - esp_wifi_set_channel() MUST be called AFTER esp_wifi_start();
    the channel field in wifi_config_t is ignored by the AP path.
  - esp_bt_controller_mem_release(BTDM) is one-way until reboot —
    after running this, BLE features are dead. Same trade as Portal.
  - Sanity-check linker override (wifi_sanity_override.cpp) lets raw
    deauth/disassoc TX on WIFI_IF_STA via wifi_deauth_pair().</pre></details>

Source: [`src/features/evil_twin.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/evil_twin.cpp) · `feat_evil_twin()`

### AP Signal Test

**Key** `t` · *WiFi*

Diagnostic: is the AP actually broadcasting?.

Permanent diagnostic for the SoftAP path. Brings up SSID 'POSEIDON-SIGTEST' (open, no password) on channel 1/6/11 (;/. cycles) using the raw-IDF recipe (Bruce libs crash WiFi.softAP). Live readout: BSSID, channel, uptime, connected STAs, TX power. If the SSID does NOT appear when you scan from your phone or run `netsh wlan show networks mode=bssid` from Windows, the AP path itself is broken -- not the higher-level feature. ESC tears down cleanly. NOTE: like Portal, this releases the BTDM heap one-way; BLE features dead until reboot.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-wifi#scan) · [Clients](menu-wifi#clients) · [AP Clients](menu-wifi#ap-clients) · [Deauth](menu-wifi#deauth) · [Deauth all](menu-wifi#deauth-all) · [Deauth det.](menu-wifi#deauth-det) · [AP Clone](menu-wifi#ap-clone) · [Portal](menu-wifi#portal) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ap_signal_test.cpp"><code>src/features/ap_signal_test.cpp</code></a>.</p><pre class="hdr">ap_signal_test — diagnostic: is the AP path actually broadcasting?

Brings up a known-good SSID ("POSEIDON-SIGTEST", open) on a pickable
channel (1/6/11) using the SAME raw-IDF recipe as wifi_portal — the
only path that survives Bruce libs (Arduino's WiFi.softAP crashes in
ieee80211_hostap_attach +0x2c).

Verify from any phone or `netsh wlan show networks mode=bssid`.
If the SSID doesn't appear, the AP stack is the problem, not the
higher-level feature that called it.

Display shows live: SSID, BSSID, channel, uptime, connected STAs,
TX power. ;/. cycles channel (full teardown + re-up). ESC exits
with full esp_wifi_stop + esp_wifi_deinit teardown.</pre></details>

Source: [`src/features/ap_signal_test.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ap_signal_test.cpp) · `feat_ap_signal_test()`

### Karma

**Key** `k` · *WiFi*

Auto-respond to probe requests.

Sniffs probe requests, then spins up a SoftAP named with whatever SSID the target was asking for. Phones may auto-connect to saved networks.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-wifi#scan) · [Clients](menu-wifi#clients) · [AP Clients](menu-wifi#ap-clients) · [Deauth](menu-wifi#deauth) · [Deauth all](menu-wifi#deauth-all) · [Deauth det.](menu-wifi#deauth-det) · [AP Clone](menu-wifi#ap-clone) · [Portal](menu-wifi#portal) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_probe.cpp"><code>src/features/wifi_probe.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">wifi_probe + wifi_karma

Probe Sniff (feat_wifi_probe): listens in promiscuous mode for probe
request frames (subtype 0x4). Every probe reveals a client MAC + an
SSID the device has saved. Useful recon — tells you which networks
a target has connected to in the past. No TX.

Karma Attack (feat_wifi_karma): real Karma — replies to every
DIRECTED probe request with a unicast probe-response claiming to be
that SSID, OPEN auth. Clients that have the SSID saved as OPEN will
happily associate. The respond-in-the-callback model is what makes
this work: the client is actively listening on the channel for ~30 ms
after firing a probe, so a probe-response within that window lands
directly instead of needing the client to re-scan.

Background beacon spam: every 100 ms the main loop also broadcasts
a beacon for each harvested SSID, so lazy clients (those that scan
passively rather than probe-actively) still see "their" network and
associate. Uses Bruce-style 109 B beacon with RSN-less variant for
OPEN auth.

Raw TX path matches wifi_deauth_frame.h:
  - WIFI_IF_STA + promiscuous (linker override allows mgmt subtypes)
  - 2 ms vTaskDelay between successive esp_wifi_80211_tx calls
  - lean IDF init w/ shrunk buffers + esp_bt_controller_mem_release

Per session-memory, this means BLE is dead after entering Karma
until reboot. Acceptable for a Wi-Fi-only attack feature.</pre></details>

Source: [`src/features/wifi_probe.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_probe.cpp) · `feat_wifi_karma()`

### Beacon spam

**Key** `b` · *WiFi*

Broadcast fake SSIDs.

Pumps out fake beacon frames so clients see a ton of SSIDs that don't exist. Built-in meme list + rickroll + custom typed entries.

**Hotkeys:** `C` `M` `R` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-wifi#scan) · [Clients](menu-wifi#clients) · [AP Clients](menu-wifi#ap-clients) · [Deauth](menu-wifi#deauth) · [Deauth all](menu-wifi#deauth-all) · [Deauth det.](menu-wifi#deauth-det) · [AP Clone](menu-wifi#ap-clone) · [Portal](menu-wifi#portal) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_beacon_spam.cpp"><code>src/features/wifi_beacon_spam.cpp</code></a>.</p><pre class="hdr">wifi_beacon_spam — broadcast fake AP beacons.

Built-in lists (meme, rickroll, FBI) + typed custom entries. User
picks a list or types their own SSIDs via the line editor.

Each SSID gets a rotating fake BSSID and a beacon at the WiFi beacon
interval. 10 Hz cycle through the list so scanners pick all of them up.</pre></details>

Source: [`src/features/wifi_beacon_spam.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_beacon_spam.cpp) · `feat_wifi_beacon_spam()`

### Probe sniff

**Key** `r` · *WiFi*

Log probe requests + clients.

Passive: logs which SSIDs each nearby device is probing for. Great for profiling — you learn the networks a target has saved.

**Related:** [Scan](menu-wifi#scan) · [Clients](menu-wifi#clients) · [AP Clients](menu-wifi#ap-clients) · [Deauth](menu-wifi#deauth) · [Deauth all](menu-wifi#deauth-all) · [Deauth det.](menu-wifi#deauth-det) · [AP Clone](menu-wifi#ap-clone) · [Portal](menu-wifi#portal) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_probe.cpp"><code>src/features/wifi_probe.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">wifi_probe + wifi_karma

Probe Sniff (feat_wifi_probe): listens in promiscuous mode for probe
request frames (subtype 0x4). Every probe reveals a client MAC + an
SSID the device has saved. Useful recon — tells you which networks
a target has connected to in the past. No TX.

Karma Attack (feat_wifi_karma): real Karma — replies to every
DIRECTED probe request with a unicast probe-response claiming to be
that SSID, OPEN auth. Clients that have the SSID saved as OPEN will
happily associate. The respond-in-the-callback model is what makes
this work: the client is actively listening on the channel for ~30 ms
after firing a probe, so a probe-response within that window lands
directly instead of needing the client to re-scan.

Background beacon spam: every 100 ms the main loop also broadcasts
a beacon for each harvested SSID, so lazy clients (those that scan
passively rather than probe-actively) still see "their" network and
associate. Uses Bruce-style 109 B beacon with RSN-less variant for
OPEN auth.

Raw TX path matches wifi_deauth_frame.h:
  - WIFI_IF_STA + promiscuous (linker override allows mgmt subtypes)
  - 2 ms vTaskDelay between successive esp_wifi_80211_tx calls
  - lean IDF init w/ shrunk buffers + esp_bt_controller_mem_release

Per session-memory, this means BLE is dead after entering Karma
until reboot. Acceptable for a Wi-Fi-only attack feature.</pre></details>

Source: [`src/features/wifi_probe.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_probe.cpp) · `feat_wifi_probe()`

### PMKID cap

**Key** `m` · *WiFi*

EAPOL M1 -> hashcat 22000.

Captures both PMKIDs (passive) AND full 4-way handshakes (active). Output is hashcat mode-22000 format on SD. H toggles HUNT mode which deauths every seen AP to force reconnections.

**Hotkeys:** `?` `H` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-wifi#scan) · [Clients](menu-wifi#clients) · [AP Clients](menu-wifi#ap-clients) · [Deauth](menu-wifi#deauth) · [Deauth all](menu-wifi#deauth-all) · [Deauth det.](menu-wifi#deauth-det) · [AP Clone](menu-wifi#ap-clone) · [Portal](menu-wifi#portal) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_pmkid.cpp"><code>src/features/wifi_pmkid.cpp</code></a>.</p><pre class="hdr">wifi_pmkid — EAPOL capture → hashcat 22000 format.

Captures both:
  WPA*01*  PMKID (from M1 of the 4-way) — passive, no client needed
  WPA*02*  Full 4-way handshake (M1 ANonce + M2 SNonce + MIC) —
           requires an actual client associating (trigger with deauth)

Strategy:
  - Cache SSIDs from beacons/probe-responses by BSSID.
  - On every EAPOL-Key frame:
      * Check if it has a PMKID KDE — if yes, emit WPA*01*.
      * If it's M1 (from AP, Install=0, ACK=1): remember ANonce per
        (BSSID, STA) pair.
      * If it's M2 (from STA, Install=0, ACK=0, MIC=1): pair with the
        stored ANonce and emit WPA*02* with the captured EAPOL frame.</pre></details>

Source: [`src/features/wifi_pmkid.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_pmkid.cpp) · `feat_wifi_pmkid()`

### Spectrum

**Key** `g` · *WiFi*

2.4 GHz live channel activity bars.

Real-time RF spectrum. Hops channels 1-13, shows peak RSSI per channel as colored bars. Red = strong signal. R resets peaks.

**Hotkeys:** `R` `V` — what each does is in the description above; `?` on the item shows the same help on-device.

**Related:** [Scan](menu-wifi#scan) · [Clients](menu-wifi#clients) · [AP Clients](menu-wifi#ap-clients) · [Deauth](menu-wifi#deauth) · [Deauth all](menu-wifi#deauth-all) · [Deauth det.](menu-wifi#deauth-det) · [AP Clone](menu-wifi#ap-clone) · [Portal](menu-wifi#portal) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_spectrum.cpp"><code>src/features/wifi_spectrum.cpp</code></a>.</p><pre class="hdr">wifi_spectrum — real-time 2.4 GHz channel activity visualizer.

Promiscuous mode on each of the 14 channels in rotation. For every
frame we see, track the best (strongest) RSSI and a packet count.
Render the whole thing as a live bar graph with a pulse animation
on the currently-sampling channel.

2.4 GHz has 14 channels (1-14, though most devices stop at 13).
Dwell ~80ms per channel so a full sweep is ~1.2 s — fast enough to
look live, slow enough to catch intermittent beacons.</pre></details>

Source: [`src/features/wifi_spectrum.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_spectrum.cpp) · `feat_wifi_spectrum()`

### Wardrive

**Key** `w` · *WiFi*

Channel hop + GPS -> WiGLE CSV.

Channel-hopping beacon logger with GPS from the LoRa-GNSS HAT. Output is WiGLE v1.6 CSV — upload to wigle.net for points.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-wifi#scan) · [Clients](menu-wifi#clients) · [AP Clients](menu-wifi#ap-clients) · [Deauth](menu-wifi#deauth) · [Deauth all](menu-wifi#deauth-all) · [Deauth det.](menu-wifi#deauth-det) · [AP Clone](menu-wifi#ap-clone) · [Portal](menu-wifi#portal) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_wardrive.cpp"><code>src/features/wifi_wardrive.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">wifi_wardrive — channel-hopping beacon logger → WiGLE v1.6 CSV.

Requires:
  - GPS fix from the M5Stack LoRa-GNSS HAT (NMEA on UART1)
  - SD card mounted (M5Cardputer.Display.getSDCard() or sd_mount())

Output: /poseidon/captures/wardrive/wigle-YYYYMMDD-HHMMSS.csv with the standard
WiGLE CSV v1.6 header. Rows are deduped by BSSID — stronger RSSI
+ latest GPS fix win.</pre></details>

Source: [`src/features/wifi_wardrive.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_wardrive.cpp) · `feat_wifi_wardrive()`

### Connect

**Key** `n` · *WiFi*

Join saved WiFi network.

Saves an SSID+password to Preferences and connects STA. Required for Network tools (port scan, ping, DNS) to work.

**Related:** [Scan](menu-wifi#scan) · [Clients](menu-wifi#clients) · [AP Clients](menu-wifi#ap-clients) · [Deauth](menu-wifi#deauth) · [Deauth all](menu-wifi#deauth-all) · [Deauth det.](menu-wifi#deauth-det) · [AP Clone](menu-wifi#ap-clone) · [Portal](menu-wifi#portal) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/system_tools.cpp"><code>src/features/system_tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">system_tools — saved WiFi connect, file browser, clock, settings.</pre></details>

Source: [`src/features/system_tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/system_tools.cpp) · `feat_wifi_connect()`

### DefMon

**Key** `y` · *WiFi*

Defensive WiFi+BLE anomaly monitor.

Passive multi-class detector: deauth flood (rate-debounced), broadcast-zero deauth (Spacehuhn/deauther.cc signature), evil twin (dup SSID/diff BSSID), beacon spam, WiFi Karma (probe-resp w/o beacon), BLE spoof (dup name/diff MAC), BLE flood. Time-slices WiFi promisc + NimBLE scan. Alerts → /poseidon/captures/defmon/ with GPS coords. Audio cue on each new class. Live wifi/ble counters track every distinct device seen this session, and every new WiFi AP is GPS-tagged to a WiGLE CSV alongside the anomaly log.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-wifi#scan) · [Clients](menu-wifi#clients) · [AP Clients](menu-wifi#ap-clients) · [Deauth](menu-wifi#deauth) · [Deauth all](menu-wifi#deauth-all) · [Deauth det.](menu-wifi#deauth-det) · [AP Clone](menu-wifi#ap-clone) · [Portal](menu-wifi#portal) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/defensive_monitor.cpp"><code>src/features/defensive_monitor.cpp</code></a>.</p><pre class="hdr">defensive_monitor — passive counter-surveillance / anomaly detector.

Multi-class detector running on the WiFi promisc RX path:
  - DEAUTH FLOOD     — rate of deauth/disassoc (subtype 0xA/0xC) from
                       any single source MAC exceeds threshold
  - EVIL TWIN        — same SSID seen from two different BSSIDs
                       (or strongly varying RSSI from "the same" BSSID
                       rapidly = position spoof candidate)
  - BEACON SPAM      — rate of new (never-before-seen) BSSIDs per
                       second exceeds threshold (Cardputer-Adv et al
                       beacon-spam tools fire &gt;50 fake APs/sec)

Alerts stream to /poseidon/captures/defmon/defmon-&lt;ts&gt;.jsonl with GPS coords and
fire an audio cue. The live screen shows class counters + the most
recent alert.

Why this is its own feature vs extending feat_wifi_deauth_detect:
  - That one is deauth-only with a tighter UX (just deauth rate +
    last source). Defensive Monitor is the broader umbrella.
  - Keeping both lets the user run the focused one when triaging
    a known deauth attack and the broader one when sweeping for
    anomalous activity in general.</pre></details>

Source: [`src/features/defensive_monitor.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/defensive_monitor.cpp) · `feat_defensive_monitor()`

### Cable Guard

**Key** `u` · *WiFi*

Detect malicious USB cable/charger RF implants.

Two-phase RF delta scan. Baseline 2.4 GHz APs with the suspect cable UNPLUGGED, then plug it in and re-scan: any radio that switched on with the cable is flagged + scored against implant signatures (Espressif/ESP OUIs, O.MG/WiFiDuck/EvilCrow SSIDs, hidden-AP-on-plug, spoofed MAC, open auth). Verdict CLEAN/SUSPICIOUS/DANGEROUS. NOTE: catches active implants & DIY ESP injectors; stealth/dormant cables can still hide — no hit is NOT a safety guarantee.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-wifi#scan) · [Clients](menu-wifi#clients) · [AP Clients](menu-wifi#ap-clients) · [Deauth](menu-wifi#deauth) · [Deauth all](menu-wifi#deauth-all) · [Deauth det.](menu-wifi#deauth-det) · [AP Clone](menu-wifi#ap-clone) · [Portal](menu-wifi#portal) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/usb_guard.cpp"><code>src/features/usb_guard.cpp</code></a>.</p><pre class="hdr">usb_guard — "Cable Guard": detect dangerous USB cables / chargers by
their RF implant.

Threat model: malicious cables (O.MG, Hak5, DIY ESP-based keystroke
injectors) and trojaned chargers hide a tiny radio in the connector.
When powered they beacon a WiFi AP (or BLE) to phone home / accept
C2. This feature catches that radio.

Method — delta detection (the strongest general signal):
  1. BASELINE: scan all 2.4 GHz APs in range, record their BSSIDs.
  2. Operator plugs the suspect cable/charger (it powers the implant).
  3. DETECT: re-scan. Any AP that appeared in the gap is a candidate
     — a radio that switched on the instant the cable got power.
  4. SCORE each new AP against implant signatures + anomaly heuristics
     and render a CLEAN / SUSPICIOUS / DANGEROUS verdict.

HONEST LIMITS: modern O.MG cables are deliberately stealthy — many
boot dormant (client mode, no beacon) and only light their AP when
remotely triggered, so a quiet cable is NOT proven safe. This tool
catches active/triggered implants and DIY ESP injectors, which is
most of what's in the wild, but "no detection" != "guaranteed safe".</pre></details>

Source: [`src/features/usb_guard.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/usb_guard.cpp) · `feat_usb_guard()`

### Surveil

**Key** `v` · *WiFi*

Flock/Raven surveillance detector.

Passive 2.4 GHz channel-hop scan that fingerprints Flock Safety ALPR cameras and ShotSpotter Raven gunshot sensors by OUI + SSID patterns + wildcard-probe behavior. GPS-tagged hits stream to /poseidon/captures/surveillance/ as WiGLE CSV + Plume JSONL. 5s dedup per BSSID. Source signatures: colonelpanichacks/flock-you, zmattmanz/Plume, DeFlockJoplin research.

**Hotkeys:** `"` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-wifi#scan) · [Clients](menu-wifi#clients) · [AP Clients](menu-wifi#ap-clients) · [Deauth](menu-wifi#deauth) · [Deauth all](menu-wifi#deauth-all) · [Deauth det.](menu-wifi#deauth-det) · [AP Clone](menu-wifi#ap-clone) · [Portal](menu-wifi#portal) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/surveillance_hunter.cpp"><code>src/features/surveillance_hunter.cpp</code></a>.</p><pre class="hdr">surveillance_hunter — passive Flock Safety ALPR + ShotSpotter Raven
detector. Channel-hops 2.4 GHz in promiscuous mode, parses every
beacon/probe, scores against sigdb_surveillance.h.

Hits stream to two SD files:
  /poseidon/captures/surveillance/surv-&lt;ts&gt;.csv
  /poseidon/captures/surveillance/surv-&lt;ts&gt;.jsonl

GPS coords come from the existing gps_poll background task — same
source wardrive uses. Status bar shows live hit counts by class.

BLE Raven indicators are classified by the BLE scanner, which preserves
RAVEN-BLE and RAVEN-UUID tags in its saved device CSV. The WiFi hunter
remains focused on Flock indicators because the S3 cannot run WiFi
promiscuous capture and NimBLE scanning concurrently.</pre></details>

Source: [`src/features/surveillance_hunter.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/surveillance_hunter.cpp) · `feat_surveillance_hunter()`

### CIW Zeroclick

**Key** `z` · *WiFi*

SSID injection payload broadcast.

Broadcasts beacon frames with SSID payloads targeting WiFi driver vulnerabilities: command injection, buffer overflow, format strings, Log4Shell JNDI, XSS, CRLF, path traversal, heap spray, ANSI escape, template injection, NoSQL injection. 14 categories, 108 payloads. Rotates SSID on configurable interval. +/- adjust speed.

**Hotkeys:** `+` `-` `=` `_` `V` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-wifi#scan) · [Clients](menu-wifi#clients) · [AP Clients](menu-wifi#ap-clients) · [Deauth](menu-wifi#deauth) · [Deauth all](menu-wifi#deauth-all) · [Deauth det.](menu-wifi#deauth-det) · [AP Clone](menu-wifi#ap-clone) · [Portal](menu-wifi#portal) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_ciw.cpp"><code>src/features/wifi_ciw.cpp</code></a>.</p><pre class="hdr">wifi_ciw — CIW Zeroclick SSID injection testing framework.

Ported from Evil-M5Project (Evil-Cardputer v1.5.2) into POSEIDON style.

Broadcasts beacon frames with SSID payloads targeting driver
vulnerabilities: command injection, buffer overflow, format string,
Log4Shell JNDI, XSS, CRLF, path traversal, heap spray, etc.

14 payload categories, 108 payloads. Rotates SSID on a configurable
interval. Monitors for fast disconnects as potential crash indicators.</pre></details>

Source: [`src/features/wifi_ciw.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/wifi_ciw.cpp) · `feat_wifi_ciw()`

Keep reading
