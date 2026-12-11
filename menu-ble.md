# Bluetooth — full usage

Every Bluetooth menu item, each with complete usage instructions drawn from the firmware itself. Back to the [menu reference index](menu).

## 00 · About — Bluetooth: how to use each item

Bluetooth Low Energy tools on the hub's own radio: scanning, spoofing, spam and HID.

Every tool below carries its full description from the firmware’s own help, the hotkeys it reads, its implementation notes, related items and its source file. Generated from [`src/menu.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/menu.cpp), so it matches the build. **18 items.**

**Authorized use only**

Use Poseidon only on equipment you own, or where you have written permission to test. Transmit rules differ by country (FCC, Ofcom, ETSI and others): check what is legal where you are before you transmit. Captured data can hold personal information, so handle it lawfully. If you are unsure whether a use is allowed, treat it as not allowed. Full text: [Legal](https://wilcox101-maker.github.io/poseidon_adv/legal.html) · [Safety and legal use](safety).

## 01 · Bluetooth — 18 items

Breadcrumb: **Bluetooth**. Mnemonic keys are on the left of each card.

### Scan

**Key** `s` · *Bluetooth*

Discover BLE devices.

Passive NimBLE scan with device identification. ENTER on a device opens details where G/C/H/X/P hotkeys fire GATT/Clone/Bad-KB/Flood/Spam against it. / filters by name. R rescans.

**Hotkeys:** `?` `C` `F` `G` `H` `P` `R` `S` `T` `W` `X` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Spam](menu-ble#spam) · [Bad-KB](menu-ble#bad-kb) · [Tracker](menu-tools#tracker-scan) · [Finder](menu-tools#ble-tracker) · [Drone RID](menu-ble#drone-rid) · [Sniffer](menu-ble#sniffer) · [iBeacon](menu-ble#ibeacon) · [Clone](menu-ble#clone) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_scan.cpp"><code>src/features/ble_scan.cpp</code></a>.</p><pre class="hdr">ble_scan — passive BLE scan with device type detection.

NimBLE-Arduino async scan. Results sorted by RSSI. Types guessed
from advertisement manufacturer data and service UUIDs, same
heuristics as Davey Jones.

Keys in the results list:
  ; / .    scroll cursor
  /        filter by name/type substring
  R        rescan
  ENTER    show details
  FN+`     back</pre></details>

Source: [`src/features/ble_scan.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_scan.cpp) · `feat_ble_scan()`

### Spam

**Key** `p` · *Bluetooth*

Apple/Samsung/etc popups.

Broadcasts fake advertisements that trigger native pairing popups on nearby phones. Pick brand: Apple (AirPods), Samsung (SmartTag), Google (FastPair), Microsoft (Swift Pair), or All to cycle.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-ble#scan) · [Bad-KB](menu-ble#bad-kb) · [Tracker](menu-tools#tracker-scan) · [Finder](menu-tools#ble-tracker) · [Drone RID](menu-ble#drone-rid) · [Sniffer](menu-ble#sniffer) · [iBeacon](menu-ble#ibeacon) · [Clone](menu-ble#clone) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_spam.cpp"><code>src/features/ble_spam.cpp</code></a>.</p><pre class="hdr">ble_spam — continuous BLE advertisement flood.

Four attack variants:
  Apple      — proximity pairing popups (AirPods, Beats, etc.)
  Samsung    — SmartTag finder notifications
  Google     — Fast Pair popups
  Windows    — Swift Pair pairing popups
  All        — cycles through everything

Cycles through ~20 device model IDs per brand at ~100ms intervals.
Uses a random address per broadcast so targets don't dedup us.</pre></details>

Source: [`src/features/ble_spam.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_spam.cpp) · `feat_ble_spam()`

### Bad-KB

**Key** `h` · *Bluetooth*

BLE HID keyboard attack.

Advertises as a BLE HID keyboard with a random disguise name. Pair from your target device (settings -> Bluetooth). Once paired: T=type freeform, R=rickroll, L=lock workstation.

**Hotkeys:**  `-` `0` `=` `[` `\` `]` `L` `R` `T` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-ble#scan) · [Spam](menu-ble#spam) · [Tracker](menu-tools#tracker-scan) · [Finder](menu-tools#ble-tracker) · [Drone RID](menu-ble#drone-rid) · [Sniffer](menu-ble#sniffer) · [iBeacon](menu-ble#ibeacon) · [Clone](menu-ble#clone) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_hid.cpp"><code>src/features/ble_hid.cpp</code></a>.</p><pre class="hdr">ble_hid — BLE HID keyboard (Bad-KB).

Advertises as a BLE HID keyboard with a plausible device name.
Victim pairs, we notify input reports for each keystroke.

Uses NimBLE-Arduino's HIDDevice helper. The descriptor matches a
standard 8-byte keyboard input report.</pre></details>

Source: [`src/features/ble_hid.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_hid.cpp) · `feat_ble_hid()`

### Tracker

**Key** `t` · *Bluetooth*

Detect AirTag/SmartTag/Tile.

Scans for Apple Find My, Samsung SmartTag, and Tile trackers. Shows distance class (CLOSE/NEAR/FAR), signal bar, MAC. New detection triggers a red border flash + two-tone chirp.

**Related:** [Scan](menu-ble#scan) · [Spam](menu-ble#spam) · [Bad-KB](menu-ble#bad-kb) · [Finder](menu-tools#ble-tracker) · [Drone RID](menu-ble#drone-rid) · [Sniffer](menu-ble#sniffer) · [iBeacon](menu-ble#ibeacon) · [Clone](menu-ble#clone) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_extras.cpp"><code>src/features/ble_extras.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">ble_extras — tracker detector, sniffer (CSV log), iBeacon broadcaster.</pre></details>

Source: [`src/features/ble_extras.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_extras.cpp) · `feat_ble_tracker()`

### Finder

**Key** `f` · *Bluetooth*

Hunt a rogue tracker (geiger).

Pick a tracker from the list, then HUNT mode turns the screen into a big proximity meter. Beep rate speeds up as you get closer, like a metal detector. Use to physically locate a tracker following you.

**Related:** [Scan](menu-ble#scan) · [Spam](menu-ble#spam) · [Bad-KB](menu-ble#bad-kb) · [Tracker](menu-tools#tracker-scan) · [Drone RID](menu-ble#drone-rid) · [Sniffer](menu-ble#sniffer) · [iBeacon](menu-ble#ibeacon) · [Clone](menu-ble#clone) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_finder.cpp"><code>src/features/ble_finder.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">ble_finder — Geiger-counter physical tracker locator.

Lists recently-seen trackers. Pick one, then the whole screen turns
into a big live RSSI meter for THAT MAC. Beep rate and display
urgency scale with signal strength — walk around, get warmer/colder
until you find where it's stashed.

Use case: phone/security tool flagged a rogue AirTag traveling with
you. Pick it from the list, sweep the car/bag until you find it.</pre></details>

Source: [`src/features/ble_finder.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_finder.cpp) · `feat_ble_finder()`

### Drone RID

**Key** `d` · *Bluetooth*

Detect FAA Remote ID broadcasts.

Passive ASTM F3411-22a Drone Remote ID listener (BT Service UUID 0xFFFA). Decodes UAS ID + drone lat/lon/alt + operator location for any Part-89-compliant drone in range. Live target list + JSONL log with GPS-tagged observations. Source: GhostBLE (SmonSE).

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-ble#scan) · [Spam](menu-ble#spam) · [Bad-KB](menu-ble#bad-kb) · [Tracker](menu-tools#tracker-scan) · [Finder](menu-tools#ble-tracker) · [Sniffer](menu-ble#sniffer) · [iBeacon](menu-ble#ibeacon) · [Clone](menu-ble#clone) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/drone_remoteid.cpp"><code>src/features/drone_remoteid.cpp</code></a>.</p><pre class="hdr">drone_remoteid — passive ASTM F3411-22a Drone Remote ID detector.

Most US drones over 250 g must broadcast Remote ID per FAA Part 89.
The standard mandates a Bluetooth 4 Legacy Advertisement on the
advertising channels (37/38/39) with Service Data UUID 0xFFFA
containing one of six ASTM message types:

  0x0  Basic ID         UAS ID + UA type
  0x1  Location/Vector  lat/lon/alt + speed + heading
  0x2  Authentication
  0x3  Self-ID          operator note (e.g. flight purpose)
  0x4  System           operator location + classification
  0x5  Operator ID      operator identifier

This scanner passively listens for those frames, decodes the
Basic ID + Location, and shows live target list with operator
location when available. SD log to /poseidon/captures/ble/drone-&lt;ts&gt;.jsonl
with timestamps + observed RSSI.

Source: ASTM F3411-22a spec + GhostBLE decoder pattern (SmonSE).</pre></details>

Source: [`src/features/drone_remoteid.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/drone_remoteid.cpp) · `feat_drone_remoteid()`

### Sniffer

**Key** `n` · *Bluetooth*

Log all BLE adv -> SD CSV.

Dumps every BLE advertisement to /poseidon/captures/ble/ with timestamp, MAC, RSSI, name, and raw adv hex. Useful for passive reconnaissance or offline analysis.

**Related:** [Scan](menu-ble#scan) · [Spam](menu-ble#spam) · [Bad-KB](menu-ble#bad-kb) · [Tracker](menu-tools#tracker-scan) · [Finder](menu-tools#ble-tracker) · [Drone RID](menu-ble#drone-rid) · [iBeacon](menu-ble#ibeacon) · [Clone](menu-ble#clone) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_extras.cpp"><code>src/features/ble_extras.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">ble_extras — tracker detector, sniffer (CSV log), iBeacon broadcaster.</pre></details>

Source: [`src/features/ble_extras.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_extras.cpp) · `feat_ble_sniff()`

### iBeacon

**Key** `b` · *Bluetooth*

Broadcast an iBeacon.

Broadcasts a standard iBeacon advertisement with a fixed UUID + major + minor. Apps like Locate Beacon on iOS will pick it up.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-ble#scan) · [Spam](menu-ble#spam) · [Bad-KB](menu-ble#bad-kb) · [Tracker](menu-tools#tracker-scan) · [Finder](menu-tools#ble-tracker) · [Drone RID](menu-ble#drone-rid) · [Sniffer](menu-ble#sniffer) · [Clone](menu-ble#clone) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_extras.cpp"><code>src/features/ble_extras.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">ble_extras — tracker detector, sniffer (CSV log), iBeacon broadcaster.</pre></details>

Source: [`src/features/ble_extras.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_extras.cpp) · `feat_ble_beacon()`

### Clone

**Key** `c` · *Bluetooth*

Rebroadcast last scanned MAC.

Takes the last-scanned device (from Scan) and rebroadcasts its MAC + name as a CONNECTABLE advertisement with a minimal GATT server. Phones can enumerate our shell — good for honeypots.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-ble#scan) · [Spam](menu-ble#spam) · [Bad-KB](menu-ble#bad-kb) · [Tracker](menu-tools#tracker-scan) · [Finder](menu-tools#ble-tracker) · [Drone RID](menu-ble#drone-rid) · [Sniffer](menu-ble#sniffer) · [iBeacon](menu-ble#ibeacon) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_clone.cpp"><code>src/features/ble_clone.cpp</code></a>.</p><pre class="hdr">ble_clone — rebroadcast a scanned device's identity.

Sets the adapter's random MAC to the target's MAC, advertises with
the target's name + a generic flags byte. Target devices elsewhere
in range may see two "instances" of the same MAC, causing dedup
collisions and pairing prompts on subscribers.

Requires g_ble_target_valid (set by ENTER on a scan result).</pre></details>

Source: [`src/features/ble_clone.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_clone.cpp) · `feat_ble_clone()`

### GATT

**Key** `g` · *Bluetooth*

Connect + enumerate + r/w.

Pocket nRF-Connect. Connects to the last-scanned device, walks its services and characteristics, lets you READ values or WRITE hex bytes. Essential for probing smart locks, IoT devices, and auth bypass testing.

**Hotkeys:** `?` `N` `R` `S` `W` — what each does is in the description above; `?` on the item shows the same help on-device.

**Related:** [Scan](menu-ble#scan) · [Spam](menu-ble#spam) · [Bad-KB](menu-ble#bad-kb) · [Tracker](menu-tools#tracker-scan) · [Finder](menu-tools#ble-tracker) · [Drone RID](menu-ble#drone-rid) · [Sniffer](menu-ble#sniffer) · [iBeacon](menu-ble#ibeacon) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_gatt.cpp"><code>src/features/ble_gatt.cpp</code></a>.</p><pre class="hdr">ble_gatt — connect to a scanned BLE device, enumerate services +
characteristics, read/write values. Pocket nRF-Connect for the
Cardputer.

Flow:
  1. Target comes from g_ble_target (set by scan's ENTER key).
  2. Connect, discover services, drill into characteristics.
  3. Browse a tree with UUIDs + properties (R/W/N).
  4. ENTER on a characteristic reads it; W writes a typed hex string.

Useful for: grabbing device names / serial numbers, probing writable
characteristics on smart locks / IoT devices, dumping manufacturer
data, testing auth bypass.</pre></details>

Source: [`src/features/ble_gatt.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_gatt.cpp) · `feat_ble_gatt()`

### Flood

**Key** `x` · *Bluetooth*

DoS connection storm → target.

Hammers the target's BLE connection queue with rapid connect attempts from random MACs. Effective against embedded peripherals (smart locks, fitness trackers, speakers) that hold only a few connections. Does NOT pop notifications on phones — use Spam or SourApple for that.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-ble#scan) · [Spam](menu-ble#spam) · [Bad-KB](menu-ble#bad-kb) · [Tracker](menu-tools#tracker-scan) · [Finder](menu-tools#ble-tracker) · [Drone RID](menu-ble#drone-rid) · [Sniffer](menu-ble#sniffer) · [iBeacon](menu-ble#ibeacon) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_flood.cpp"><code>src/features/ble_flood.cpp</code></a>.</p><pre class="hdr">ble_flood — rapid connection flood against a target MAC.

Uses g_ble_target. Spawns a task that cycles:
  random MAC -&gt; gap_connect(target) -&gt; cancel on success -&gt; repeat.

Defeats many BLE devices that can only hold a small number of
connections (smart locks, peripherals) — they get stuck processing
our bogus attempts and drop legitimate clients.</pre></details>

Source: [`src/features/ble_flood.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_flood.cpp) · `feat_ble_flood()`

### Karma

**Key** `k` · *Bluetooth*

Rotate identity, lure pairings.

Cycles through 16 popular device names every 2s, each advertised as a connectable SoftAP with a fresh random MAC. Phones scanning for a known device may auto-pair with us.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-ble#scan) · [Spam](menu-ble#spam) · [Bad-KB](menu-ble#bad-kb) · [Tracker](menu-tools#tracker-scan) · [Finder](menu-tools#ble-tracker) · [Drone RID](menu-ble#drone-rid) · [Sniffer](menu-ble#sniffer) · [iBeacon](menu-ble#ibeacon) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_karma.cpp"><code>src/features/ble_karma.cpp</code></a>.</p><pre class="hdr">ble_karma — BLE equivalent of WiFi Karma.

Passively scans for ACTIVE scan requests from phones/devices. When
we see one, the device is asking "anyone here?" — we respond by
cycling our SoftAP-style BLE advertisement through the names of
devices the target has shown interest in.

Implementation is simpler than WiFi karma because BLE probes
(scan requests) don't carry a specific SSID — they're per-address.
What we CAN do:
  1. Listen for incoming scan requests via active scan callback
  2. Cycle through a rotating list of popular device names
     (AirPods, Galaxy Buds, Samsung TV, etc.) at ~2s each
  3. Any device that's actively scanning for one of these will
     get a matching response within one cycle.

Rogue-AP style attack on unpaired nearby devices that might
auto-pair with known names.</pre></details>

Source: [`src/features/ble_karma.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_karma.cpp) · `feat_ble_karma()`

### SourApple

**Key** `a` · *Bluetooth*

Multi-vendor BLE spam: iOS/Android/Win/Pixel.

Rotating BLE advertisement spam across seven packet types: Apple AirPods/Beats ProximityPair popup (iOS 18), Apple Nearby Action modal (iOS 17/18), Apple AirTag detected notification, Samsung Galaxy Buds EasySetup, Samsung Galaxy Watch EasySetup, Microsoft Swift Pair (Win 10/11), Google Fast Pair (Pixel Buds / Sony / Bose / JBL — pops 'Pair NAME?' on EVERY Android with Play Services). Mix randomizes per packet so every nearby phone/laptop gets hit from multiple angles. Live per-mode counters on screen. Original iOS 17.0-17.1 crash variant patched in 17.2 — current build pops modals instead. Credits: ECTO-1A, RapierXbox, ckcr4lyf, Spooks4576, simondankelmann, Flipper ble-spam.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-ble#scan) · [Spam](menu-ble#spam) · [Bad-KB](menu-ble#bad-kb) · [Tracker](menu-tools#tracker-scan) · [Finder](menu-tools#ble-tracker) · [Drone RID](menu-ble#drone-rid) · [Sniffer](menu-ble#sniffer) · [iBeacon](menu-ble#ibeacon) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_sourapple.cpp"><code>src/features/ble_sourapple.cpp</code></a>.</p><pre class="hdr">ble_sourapple — BLE advertisement spam across Apple / Samsung / Microsoft.

Rotating multi-vendor BLE advertisement attack. Each tick picks one of:

  APPLE-POPUP    Apple ProximityPair "new AirPods" pop-up.
                 STILL WORKS iOS 18. Headline variant.
                 src: ckcr4lyf/EvilAppleJuice-ESP32 devices.hpp

  APPLE-ACTION   Apple Nearby Action modal (Setup / Transfer / AppleTV).
                 Pops on iOS 17/18 (no crash since 17.2 patch).
                 src: simondankelmann/Bluetooth-LE-Spam

  APPLE-AIRTAG   "AirTag detected nearby" notification.
                 Cosmetic; iOS 17 still pops.

  SAMSUNG-BUDS   Samsung EasySetup Buds pairing prompt.
                 Works Android 13/14/15 — no patch reported.
                 src: Spooks4576 / Marauder samsung-ble-spam wiki

  SAMSUNG-WATCH  Samsung EasySetup Galaxy Watch pairing prompt.
                 Same status as Buds.

  MS-SWIFTPAIR   Microsoft Swift Pair "new device available" toast.
                 Works Win 10 1803+ / Win 11.
                 src: Spooks4576 / Marauder swiftpair-spam wiki

Defensive context: every templated packet here ships in Bruce,
Marauder, Flipper third-party apps, the simondankelmann Android app,
CapibaraZero, and so on. The Apple-crash subtype (0xC1 flags) is
patched in iOS 17.2+ and gone entirely on iOS 18; the remaining
popup-spam vectors are by-design UX features, not zero-days.

Audit reference: see the 2026-05 Sour Apple deep-dive report —
status table per OS version + cited sources per packet template.</pre></details>

Source: [`src/features/ble_sourapple.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_sourapple.cpp) · `feat_ble_sourapple()`

### Find My

**Key** `y` · *Bluetooth*

Fake AirTag broadcaster.

Broadcasts fake Apple Find My / AirTag advertisements with random rotating keys. Passing iPhones with Find My enabled relay your 'tags' to iCloud's location service. Modes: 1 tag, flock of 8, flock of 32.

**Hotkeys:** `1` `2` `3` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-ble#scan) · [Spam](menu-ble#spam) · [Bad-KB](menu-ble#bad-kb) · [Tracker](menu-tools#tracker-scan) · [Finder](menu-tools#ble-tracker) · [Drone RID](menu-ble#drone-rid) · [Sniffer](menu-ble#sniffer) · [iBeacon](menu-ble#ibeacon) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_findmy.cpp"><code>src/features/ble_findmy.cpp</code></a>.</p><pre class="hdr">ble_findmy — Apple Find My / AirTag broadcast emulator.

Broadcasts Apple offline-finding advertisements with rotating
random public keys. Any passing iPhone with Find My enabled will
relay our "tag"'s last known location to iCloud.

Two modes:
  SINGLE: one persistent fake tag, one MAC
  FLOCK:  cycles through N distinct tag identities every few
          seconds — flood Find My with decoys

Advertisement structure (per Apple's offline-finding spec):
  [0x1E, 0xFF, 0x4C, 0x00, 0x12, 0x19, status, key[22], hint, 0x00]
  Total = 30 bytes manufacturer-specific.

The "public key" is just 22 random bytes — real AirTags use a
rotating Curve25519 key, but iPhones don't validate; they relay
the raw key blindly. Good enough for emulation.</pre></details>

Source: [`src/features/ble_findmy.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_findmy.cpp) · `feat_ble_findmy()`

### Salty Deep

**Key** `v` · *Bluetooth*

Wireless toy scanner + controller.

Scans for Lovense / WeVibe / Satisfyer / Svakom / Kiiroo / Lelo / Magic Motion devices. Connect to a Lovense and control vibration intensity 0-20 via the keyboard. Number keys 1-9 jump to a level; ; and . nudge up/down; SPACE or 0 stops.

**Hotkeys:** `0` — what each does is in the description above; `?` on the item shows the same help on-device.

**Related:** [Scan](menu-ble#scan) · [Spam](menu-ble#spam) · [Bad-KB](menu-ble#bad-kb) · [Tracker](menu-tools#tracker-scan) · [Finder](menu-tools#ble-tracker) · [Drone RID](menu-ble#drone-rid) · [Sniffer](menu-ble#sniffer) · [iBeacon](menu-ble#ibeacon) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_toys.cpp"><code>src/features/ble_toys.cpp</code></a>.</p><pre class="hdr">ble_toys — "The Salty Deep": wireless sex toy scanner + controller.

Scans for known toy brands (Lovense, WeVibe, Satisfyer, Svakom,
Kiiroo, We-Connect, Magic Motion). Connect to one, then Up/Down
arrows or number keys control intensity via the brand's protocol.

Lovense protocol: write ASCII commands to a specific characteristic
  "Vibrate:&lt;0..20&gt;;" — vibrate at level 0 (off) through 20 (max)
  "Battery;"         — returns "s&lt;percent&gt;;"
  "DeviceType;"      — returns model info
Characteristic UUID: 53300001-0023-4bd4-bbd5-a6920e4c5653 (TX)
Service UUID:        53300001-0023-4bd4-bbd5-a6920e4c5653

Other brands use proprietary binary — not implemented fully; we
identify and display them so the user knows to use Buttplug.io
instead for those.</pre></details>

Source: [`src/features/ble_toys.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_toys.cpp) · `feat_ble_toys()`

### WhisperPair

**Key** `w` · *Bluetooth*

CVE-2025-36911 Fast Pair probe.

Scans for Google Fast Pair accessories (AirPods rivals from Sony, JBL, Jabra, Pixel Buds, Nothing, OnePlus). Classifies each as pairable or in-use, then writes a bogus Key-Based Pairing blob to the FE2C service. Response = VULNERABLE. Silent drop = PATCHED. Verdicts logged to /poseidon/captures/ble/whisperpair.csv. Probe only — the ESP32-S3 has no BR/EDR radio so we never complete the bond. Credit: COSIC KU Leuven.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-ble#scan) · [Spam](menu-ble#spam) · [Bad-KB](menu-ble#bad-kb) · [Tracker](menu-tools#tracker-scan) · [Finder](menu-tools#ble-tracker) · [Drone RID](menu-ble#drone-rid) · [Sniffer](menu-ble#sniffer) · [iBeacon](menu-ble#ibeacon) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_whisperpair.cpp"><code>src/features/ble_whisperpair.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">ble_whisperpair — CVE-2025-36911 detector.

Passive-first scanner for Google Fast Pair accessories that identifies
devices vulnerable to the WhisperPair attack, where a Fast Pair provider
honors Key-Based Pairing (KBP) requests outside of pairing mode.

Protocol primer
---------------
  Service UUID:   0xFE2C  (Google Fast Pair)
  Advertisement:
    - 3 bytes  service data           → DISCOVERABLE (in pairing mode)
                                        [24-bit big-endian model ID]
    - 4+ bytes service data, 1st=0x00 → NON-DISCOVERABLE (in use)
                                        [version || LT || account filter || salt]
  KBP char:       FE2C1234-8366-4814-8EB0-01DE32100BEA  (Write + Notify)

Spec, FastPair Provider requirements, §Key-based Pairing:
  "If the device is not in pairing mode, ignore the write and exit."

Vulnerable firmware lacks that guard — it will still decrypt (or at
least respond with an error notify) to a KBP write on the GATT surface
even though advertising has left pairing mode. A compliant accessory
silently drops the write and disconnects.

What this module does
---------------------
  1. BLE scan for service-data UUID 0xFE2C, classify each hit.
  2. Optionally let user pick a non-discoverable (interesting) target.
  3. Connect, discover FE2C service, locate KBP characteristic.
  4. Subscribe for notify, then write a deliberately bogus 80-byte blob
     (16B ciphertext placeholder || 64B random "ephemeral pubkey").
     We do NOT carry out real ECDH — we rely on DIY_WhisperPair's
     observation that vulnerable firmware still responds (even with a
     malformed-response notify) rather than silent drop.
  5. 3-second notify window → VULNERABLE if any notify received,
     LIKELY PATCHED if silent drop.
  6. Log the verdict + model ID + BLE addr to SD as CSV.

We do NOT complete the attack. The ESP32-S3 has no Classic BT radio;
the BR/EDR bond + A2DP/HFP hijack stages need external hardware
(original ESP32, Pi, laptop). This module is a CVE demonstration +
"is my gear vulnerable?" check — nothing more.

Credits
-------
  CVE-2025-36911 disclosed by COSIC @ KU Leuven (Preneel, Singelée,
  Antonijević, Duttagupta, Wyns), Jan 2026. PoC references:
  aalex954/whisperpair-poc-tool, SpectrixDev/DIY_WhisperPair. Model-ID
  mirror: DiamondRoPlayz/FastPair-Models.</pre></details>

Source: [`src/features/ble_whisperpair.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_whisperpair.cpp) · `feat_ble_whisperpair()`

### BlueDucky

**Key** `q` · *Bluetooth*

BLE HID inject (CVE-2023-45866, Android).

BLE HID keystroke injection against unpatched Android (CVE-2023-45866, fixed in Dec 2023 security patch). Advertises as a BLE keyboard with a phone-friendly disguise; on a vulnerable target, the BLE HID stack accepts input reports WITHOUT confirming the pair dialog. Pick a DuckyScript payload from BADUSB / ANDROID (or the prank slice), wait for the target to attach (~30s window), and the script executes into whatever app has focus. Typing capped at ~45 keys/sec so Android's input queue doesn't drop keys. Screen must be ON and Bluetooth ON on the target; range is normal BLE (~5-10m). Credit: BlueDucky (pentestfunctions), Marc Newlin / SkySafe (CVE disclosure). Personal-use only.

**Hotkeys:**  `!` `"` `#` `$` `%` `&` `(` `)` `*` `+` `-` `0` `:` `<` `=` `>` `?` `@` `[` `\` `]` `^` `_` `{` `|` `}` `~` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-ble#scan) · [Spam](menu-ble#spam) · [Bad-KB](menu-ble#bad-kb) · [Tracker](menu-tools#tracker-scan) · [Finder](menu-tools#ble-tracker) · [Drone RID](menu-ble#drone-rid) · [Sniffer](menu-ble#sniffer) · [iBeacon](menu-ble#ibeacon) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_blueducky.cpp"><code>src/features/ble_blueducky.cpp</code></a>.</p><pre class="hdr">ble_blueducky — BLE HID keystroke injection (BlueDucky-style).

Advertises as a BLE HID keyboard with a phone-friendly name. On
unpatched Android (CVE-2023-45866, fixed Dec 2023 patch level), the
BLE HID stack accepts input reports without requiring pairing — the
target auto-binds the moment we advertise + reply to its connect.

Once "connected", the chosen DuckyScript-lite payload is driven into
the target as a stream of BLE HID input reports. Typing cadence is
capped around 30-50 keys/sec so the Android input queue doesn't drop
keys.

Payload source: BADUSB_ANDROID_PAYLOADS in badusb_extras.h (Android-
targeted DuckyScripts) plus the prank library.

Credits / prior art:
  - BlueDucky (pentestfunctions): the original PoC.
  - Marc Newlin (SkySafe): CVE-2023-45866 discovery.
  - NimBLE-Arduino HID demos.

Personal-use disclaimer: do not point this at devices you don't own.</pre></details>

Source: [`src/features/ble_blueducky.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_blueducky.cpp) · `feat_ble_blueducky()`

### HID Sniff

**Key** `l` · *Bluetooth*

Keylog a paired BLE keyboard.

Connects to the last scanned BLE keyboard, reads its HID report map, subscribes to input reports, and decodes keystrokes live on screen plus an SD log. Active capture: it pairs as a host, so it works on keyboards in pairing mode or unbonded, not ones already bonded to another host. Scan and select the keyboard first. Credit: ChimeraBLE.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Scan](menu-ble#scan) · [Spam](menu-ble#spam) · [Bad-KB](menu-ble#bad-kb) · [Tracker](menu-tools#tracker-scan) · [Finder](menu-tools#ble-tracker) · [Drone RID](menu-ble#drone-rid) · [Sniffer](menu-ble#sniffer) · [iBeacon](menu-ble#ibeacon) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_hidsniff.cpp"><code>src/features/ble_hidsniff.cpp</code></a>.</p><pre class="hdr">ble_hidsniff — BLE HID sniffer / keylogger  (Chimera BLE Phase 1).

Connects to a scanned BLE keyboard as a central, reads its HID Report
Map (0x2A4B) from the HID service (0x1812), parses it into a keyboard
input layout, subscribes to the Report (0x2A4D) notifications, and
decodes each input report live into human-readable keystrokes on screen
and to an SD log.

HONEST SCOPE — this is an ACTIVE capture, not passive interception.
BLE HID characteristics are encryption-required, so we connect AND
pair/bond as a host. It captures keyboards that are (a) in pairing mode,
(b) unbonded / connectable, or (c) routed through the Phase 2 MITM. You
cannot passively decrypt a keyboard already bonded to another host on a
single radio (no LTK).

Target comes from g_ble_target (set by Scan's ENTER), same handoff as
ble_gatt. `=disconnect + exit.</pre></details>

Source: [`src/features/ble_hidsniff.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_hidsniff.cpp) · `feat_ble_hidsniff()`

Keep reading
