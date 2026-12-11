# Top-level tools — full usage

The tools that sit directly on the main menu rather than inside a category. Back to the [menu reference index](menu).

## 00 · About — Tools on the main menu

These have their own main-menu entry. Each card carries its firmware help and source.

**Authorized use only**

Use Poseidon only on equipment you own, or where you have written permission to test. Transmit rules differ by country (FCC, Ofcom, ETSI and others): check what is legal where you are before you transmit. Captured data can hold personal information, so handle it lawfully. If you are unsure whether a use is allowed, treat it as not allowed. Full text: [Legal](https://wilcox101-maker.github.io/poseidon_adv/legal.html) · [Safety and legal use](safety).

## 01 · The tools — 6 entry points

### Argus

**Key** `t` · *Main menu*

A virtual pet that autonomously collects Wi-Fi handshakes on networks you are allowed to test. It roams, reacts to the RF around it and logs what it captures.

**Hotkeys:** `?` `M`

**Authorized use:** acts on a connected or targeted device — own equipment only. [Safety and legal use](safety).

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/triton.cpp"><code>src/features/triton.cpp</code></a>.</p><pre class="hdr">triton — autonomous handshake hunter with personality.

Poseidon's son runs the capture task in the background and shows a
little ASCII face with a mood that reflects how well he's hunting.

Under the hood:
  - Background FreeRTOS task: channel-hop promisc, EAPOL parse,
    hashcat 22000 writer (same logic as wifi_pmkid). Hunt mode
    is ALWAYS on — broadcast-deauths every seen BSSID every 3s.
  - Mood state machine drives the face + one-line thought bubble.

Moods:
  SLEEPY   — just started, no captures yet
  HUNTING  — actively stalking, no catches yet but &gt;30s in
  HUNGRY   — a while with no new catches
  STOKED   — just grabbed one, celebratory face for 5s
  HUNGRY2  — 5 min dry spell, starting to give up
  FERAL    — 10+ captures stacked, unhinged energy</pre></details>

Source: [`src/features/triton.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/triton.cpp) · `feat_triton()`

### BadUSB

**Key** `u` · *Main menu*

A USB-HID payload runner plus a live keyboard mode: the Cardputer enumerates as a standard USB keyboard on the host and types a payload. For your own machines.

**Authorized use:** acts on a connected or targeted device — own equipment only. [Safety and legal use](safety).

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/badusb.cpp"><code>src/features/badusb.cpp</code></a>.</p><pre class="hdr">badusb — USB HID keyboard payload runner.

Uses the ESP32-S3's native USB in HID mode. On the host computer the
Cardputer appears as a standard USB keyboard. We run DuckyScript-lite
payloads either from the built-in library or from SD (/poseidon/ducky/, *.txt).

Supported DuckyScript commands:
  REM &lt;comment&gt;
  DELAY &lt;ms&gt;
  STRING &lt;text&gt;       — type the rest of the line verbatim
  ENTER / TAB / ESC / SPACE / BKSP
  GUI [key]           — Windows/Cmd (+ optional letter)
  CTRL / ALT / SHIFT [key]
  COMBO CTRL ALT T    — chord any modifiers + final key</pre></details>

Source: [`src/features/badusb.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/badusb.cpp) · `feat_badusb()`

### MIMIR

**Key** `x` · *Main menu*

Control a MIMIR drop-box over USB-C.

**Hotkeys:** `A` `B` `D` `E` `F` `H` `I` `L` `P` `Q` `S` `T` `X`

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/mimir.cpp"><code>src/features/mimir.cpp</code></a>.</p><pre class="hdr">mimir.cpp — MIMIR pentest drop-box control client.

Talks to a Banana Pi BPI-M4 Zero running the MIMIR daemon over
USB-C to USB-C. Protocol is newline-delimited JSON over USB-CDC.
All parsing is hand-rolled — no ArduinoJson, no heap alloc.

Screens:
  MS_MAIN     — landing page + connection status + stats
  MS_TARGETS  — scrollable AP list from MIMIR scan results
  MS_ATTACK   — selected target + attack hotkeys
  MS_LIVE     — running attack status + animated TX bars
  MS_STATUS   — diagnostic view with auto-refresh</pre></details>

Source: [`src/features/mimir.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/mimir.cpp) · `feat_mimir()`

### PC Bridge

**Key** `p` · *Main menu*

Mirror the TRIDENT screen and drive it from the Cardputer keyboard.

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/trident.cpp"><code>src/features/trident.cpp</code></a>.</p><pre class="hdr">trident.cpp — PC Bridge for TRIDENT desktop app.

Streams the Cardputer's framebuffer over USB-CDC and accepts
remote keypresses from the PC. Protocol: JSON-lines + binary
RGB565 frames. Same CDC exclusivity pattern as MIMIR.</pre></details>

Source: [`src/features/trident.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/trident.cpp) · `feat_trident()`

### Mass Storage

**Key** `d` · *Main menu*

Expose the microSD card as a USB mass-storage drive to a host computer.

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/mass_storage.cpp"><code>src/features/mass_storage.cpp</code></a>.</p><pre class="hdr">mass_storage — "Mass Storage": expose the microSD to a USB host as a
removable drive (USB MSC). Turns the Cardputer into a card reader.

Implementation note: arduino-esp32's SD library is NOT the IDF sdmmc
driver — it's a self-contained SPI SD implementation (sd_diskio.cpp)
with its own bus locking. Trying to claim the card via the IDF
sdspi/sdmmc path while Arduino SD owns the bus deadlocks. So the MSC
read/write callbacks call Arduino's OWN raw sector helpers
(sd_read_raw / sd_write_raw) — no teardown, no second driver. Host and
firmware share one driver; Arduino's AcquireSPI lock serialises them.

On ARDUINO_USB_MODE=1 the device boots on the hardware USB-Serial/JTAG
PHY. USB.begin() switches the single USB PHY over to USB-OTG (TinyUSB)
so the MSC interface enumerates — same call BadUSB makes for HID. Side
effect: the USB-CDC serial console drops until a reboot.

On exit we re-mount the card (SD.end + sd_mount) to discard any FATFS
cache the host invalidated with its own writes.</pre></details>

Source: [`src/features/mass_storage.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/mass_storage.cpp) · `feat_mass_storage()`

### KERBEROS

**Key** `k` · *Main menu*

A FIDO2 security key (U2F + CTAP2): the Cardputer enumerates as a USB security key you can register at a site.

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/kerberos.cpp"><code>src/features/kerberos.cpp</code></a>.</p><pre class="hdr">kerberos — FIDO U2F security key feature (Phase 1).

Enter this mode, plug into a PC, and the Cardputer enumerates as a USB
security key. Register it at a site's security-key settings; the screen
shows a sign-in prompt and ENTER approves (user presence). Phase 1 speaks
U2F/CTAP1, which browsers accept as a second-factor security key.

Storage is plain NVS for Phase 1: a random 32-byte device key wraps stateless
credential handles, and one global signature counter. Phase 4 replaces the
NVS key with an eFuse+PIN derived key.</pre></details>

Source: [`src/features/kerberos.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/kerberos.cpp) · `feat_kerberos()`

## 02 · BadUSB modes — Variants of the HID runner

BadUSB has per-OS payload sets and a live mode, all backed by [`src/features/badusb.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/badusb.cpp):

| Mode | Entry point |
| --- | --- |
| Live | `feat_badusb_live()` |
| Win | `feat_badusb_win()` |
| Mac | `feat_badusb_mac()` |
| Linux | `feat_badusb_linux()` |
| Android | `feat_badusb_android()` |
| Chrome | `feat_badusb_chrome()` |
| Pranks | `feat_badusb_pranks()` |

Live mode turns the Cardputer keyboard into the host’s keyboard directly; the OS modes run a saved payload script (166 payloads on SD). Your own machines only.

## 03 · SaltyJack — The LAN toolkit

SaltyJack (`j`) is Poseidon’s LAN attack suite, with its own renderer and a dedicated page: [Networking](https://wilcox101-maker.github.io/poseidon_adv/saltyjack-networking.html). Its items (DHCP starve, rogue STA/AP, Responder, WPAD, NTLM, net hijack, autodiscover) run over a Wi-Fi STA connection and are authorized-use-only LAN tools. Many of these tools transmit or probe. Use them only on your own equipment or where you have written permission — see [Safety and legal use](safety). Passive items (scan, sniff, detect) only listen.

Keep reading
