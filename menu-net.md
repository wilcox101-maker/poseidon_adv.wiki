# Network — full usage

Every Network menu item, each with complete usage instructions drawn from the firmware itself. Back to the [menu reference index](menu).

## 00 · About — Network: how to use each item

LAN discovery and the attack suite, run over a Wi-Fi STA connection. The broader SaltyJack toolkit has its own page.

Every tool below carries its full description from the firmware’s own help, the hotkeys it reads, its implementation notes, related items and its source file. Generated from [`src/menu.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/menu.cpp), so it matches the build. **21 items.**

**Authorized use only**

Use Poseidon only on equipment you own, or where you have written permission to test. Transmit rules differ by country (FCC, Ofcom, ETSI and others): check what is legal where you are before you transmit. Captured data can hold personal information, so handle it lawfully. If you are unsure whether a use is allowed, treat it as not allowed. Full text: [Legal](https://wilcox101-maker.github.io/poseidon_adv/legal.html) · [Safety and legal use](safety).

## 01 · Network — 15 items

Breadcrumb: **Network**. Mnemonic keys are on the left of each card.

### Port scan

**Key** `p` · *Network*

TCP portscan a host.

Connects to a range of TCP ports on a host IP/name. Requires you be joined to a WiFi network first (use Network -> Connect).

**Related:** [Ping Sweep](menu-net#ping-sweep) · [Ping](menu-net#ping) · [DNS](menu-net#dns) · [Connect](menu-net#connect) · [Responder](menu-net#responder) · [LAN Recon](menu-net#lan-recon) · [UPnP scan](menu-net#upnp-scan) · [CCTV Toolkit](menu-net#cctv-toolkit) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_tools.cpp"><code>src/features/net_tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">net_tools — basic network utilities run from STA mode.

Port scan: iterate a target host's TCP ports, log which connect.
Ping: ICMP echo to a host, round-trip time.
DNS: lookup a hostname's A records.

All require you to be associated to a WiFi AP first — via a saved
network (feat_wifi_connect) or by adding one in settings.</pre></details>

Source: [`src/features/net_tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_tools.cpp) · `feat_net_portscan()`

### Ping Sweep

**Key** `w` · *Network*

Live /24 subnet active host grid.

Fast ICMP sweep of the active /24 subnet. Displays a live 16x16 visual grid of active and responding hosts on the LAN.

**Related:** [Port scan](menu-net#port-scan) · [Ping](menu-net#ping) · [DNS](menu-net#dns) · [Connect](menu-net#connect) · [Responder](menu-net#responder) · [LAN Recon](menu-net#lan-recon) · [UPnP scan](menu-net#upnp-scan) · [CCTV Toolkit](menu-net#cctv-toolkit) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_tools.cpp"><code>src/features/net_tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">net_tools — basic network utilities run from STA mode.

Port scan: iterate a target host's TCP ports, log which connect.
Ping: ICMP echo to a host, round-trip time.
DNS: lookup a hostname's A records.

All require you to be associated to a WiFi AP first — via a saved
network (feat_wifi_connect) or by adding one in settings.</pre></details>

Source: [`src/features/net_tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_tools.cpp) · `feat_net_pingsweep()`

### Ping

**Key** `i` · *Network*

ICMP echo loop.

Live ping. Shows round-trip time and sequence. Runs until you ESC. Requires STA connection first.

**Related:** [Port scan](menu-net#port-scan) · [Ping Sweep](menu-net#ping-sweep) · [DNS](menu-net#dns) · [Connect](menu-net#connect) · [Responder](menu-net#responder) · [LAN Recon](menu-net#lan-recon) · [UPnP scan](menu-net#upnp-scan) · [CCTV Toolkit](menu-net#cctv-toolkit) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_tools.cpp"><code>src/features/net_tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">net_tools — basic network utilities run from STA mode.

Port scan: iterate a target host's TCP ports, log which connect.
Ping: ICMP echo to a host, round-trip time.
DNS: lookup a hostname's A records.

All require you to be associated to a WiFi AP first — via a saved
network (feat_wifi_connect) or by adding one in settings.</pre></details>

Source: [`src/features/net_tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_tools.cpp) · `feat_net_ping()`

### DNS

**Key** `d` · *Network*

Lookup a hostname.

Resolve a hostname to its A record. Requires STA connection.

**Related:** [Port scan](menu-net#port-scan) · [Ping Sweep](menu-net#ping-sweep) · [Ping](menu-net#ping) · [Connect](menu-net#connect) · [Responder](menu-net#responder) · [LAN Recon](menu-net#lan-recon) · [UPnP scan](menu-net#upnp-scan) · [CCTV Toolkit](menu-net#cctv-toolkit) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_tools.cpp"><code>src/features/net_tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">net_tools — basic network utilities run from STA mode.

Port scan: iterate a target host's TCP ports, log which connect.
Ping: ICMP echo to a host, round-trip time.
DNS: lookup a hostname's A records.

All require you to be associated to a WiFi AP first — via a saved
network (feat_wifi_connect) or by adding one in settings.</pre></details>

Source: [`src/features/net_tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_tools.cpp) · `feat_net_dns()`

### Connect

**Key** `c` · *Network*

Join saved WiFi network.

Same as WiFi > Connect — saves credentials, joins a network as STA.

**Related:** [Port scan](menu-net#port-scan) · [Ping Sweep](menu-net#ping-sweep) · [Ping](menu-net#ping) · [DNS](menu-net#dns) · [Responder](menu-net#responder) · [LAN Recon](menu-net#lan-recon) · [UPnP scan](menu-net#upnp-scan) · [CCTV Toolkit](menu-net#cctv-toolkit) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/system_tools.cpp"><code>src/features/system_tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">system_tools — saved WiFi connect, file browser, clock, settings.</pre></details>

Source: [`src/features/system_tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/system_tools.cpp) · `feat_wifi_connect()`

### Responder

**Key** `r` · *Network*

Poison LLMNR/NBT-NS/mDNS.

Classic pentest credential-capture trick. When DNS fails on a LAN, Windows/macOS/Linux fall back to LLMNR, NBT-NS, and mDNS — we answer every query with our IP. Targets that trust the reply send us an NTLM auth challenge logged to /poseidon/credentials/ntlm.log for hashcat mode 5600.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Port scan](menu-net#port-scan) · [Ping Sweep](menu-net#ping-sweep) · [Ping](menu-net#ping) · [DNS](menu-net#dns) · [Connect](menu-net#connect) · [LAN Recon](menu-net#lan-recon) · [UPnP scan](menu-net#upnp-scan) · [CCTV Toolkit](menu-net#cctv-toolkit) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_responder.cpp"><code>src/features/net_responder.cpp</code></a>.</p><pre class="hdr">net_responder — LLMNR + NBT-NS + mDNS poisoner.

Once joined to a WiFi network, listens for name-resolution queries
that Windows / macOS / Linux fall back to when DNS fails:
  - LLMNR (UDP 5355, multicast 224.0.0.252 + IPv6 ff02::1:3)
  - NBT-NS (UDP 137, broadcast)
  - mDNS  (UDP 5353, multicast 224.0.0.251) — .local resolver

For every query we answer with our own IP. Targets that trust the
reply will attempt to authenticate against us. A bundled TCP 445
stub accepts the connect + NEGOTIATE / SESSION_SETUP so the OS
completes an NTLMv2 exchange — we log the challenge + response
into /poseidon/credentials/ntlm.log for hashcat mode 5600.</pre></details>

Source: [`src/features/net_responder.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_responder.cpp) · `feat_net_responder()`

### LAN Recon

**Key** `a` · *Network*

Auto sweep + portscan + banners.

RaspyJack-style drop-box auto recon. Once you're joined to a WiFi network, this chains: ARP sweep of the /24 to find live hosts → TCP portscan of 16 common ports per host → banner grab on HTTP/SSH/Telnet → OUI vendor lookup on every MAC → full CSV export to /poseidon/captures/wifi/lan-<ts>.csv. Result list is scrollable; ENTER shows its full port map + banner.

**Related:** [Port scan](menu-net#port-scan) · [Ping Sweep](menu-net#ping-sweep) · [Ping](menu-net#ping) · [DNS](menu-net#dns) · [Connect](menu-net#connect) · [Responder](menu-net#responder) · [UPnP scan](menu-net#upnp-scan) · [CCTV Toolkit](menu-net#cctv-toolkit) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_lanrecon.cpp"><code>src/features/net_lanrecon.cpp</code></a>.</p><pre class="hdr">net_lanrecon — RaspyJack-style automated LAN reconnaissance.

Once POSEIDON is on a WiFi network, this feature chains:
  1. ARP sweep of the local /24 to find live hosts
  2. TCP port scan of top services per discovered host
  3. Banner grab / HTTP title extraction where possible
  4. OUI vendor lookup on MAC addresses (ble_db OUI table)
  5. Default-credential probe on HTTP basic-auth + common login pages
  6. Full CSV export to /poseidon/captures/wifi/ for reporting

Drop box mode: the whole chain runs autonomously once you launch it.
Status screen shows live progress. Results list is scrollable after.</pre></details>

Source: [`src/features/net_lanrecon.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_lanrecon.cpp) · `feat_net_lanrecon()`

### UPnP scan

**Key** `u` · *Network*

Discover LAN UPnP devices.

Sends SSDP M-SEARCH to 239.255.255.250:1900 and collects responses. Fetches each device's XML description to pull friendlyName + modelName. Great for mapping internal IoT: routers, printers, smart TVs, cameras, NAS, Sonos, Chromecasts. Saves under /poseidon/captures/wifi/.

**Hotkeys:**  `S` — what each does is in the description above; `?` on the item shows the same help on-device.

**Related:** [Port scan](menu-net#port-scan) · [Ping Sweep](menu-net#ping-sweep) · [Ping](menu-net#ping) · [DNS](menu-net#dns) · [Connect](menu-net#connect) · [Responder](menu-net#responder) · [LAN Recon](menu-net#lan-recon) · [CCTV Toolkit](menu-net#cctv-toolkit) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_ssdp.cpp"><code>src/features/net_ssdp.cpp</code></a>.</p><pre class="hdr">net_ssdp — UPnP / SSDP discovery scanner.

Sends M-SEARCH to the SSDP multicast group (239.255.255.250:1900)
and collects responses from UPnP devices on the LAN. Pulls the
LOCATION URL from each, fetches the XML description, extracts
friendlyName + modelName + serialNumber. Logs to SD.

Great for mapping internal IoT — routers, printers, IP cams, NAS,
smart TVs, Sonos, Chromecasts, and most smart plugs expose SSDP.</pre></details>

Source: [`src/features/net_ssdp.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_ssdp.cpp) · `feat_net_ssdp()`

### CCTV Toolkit

**Key** `v` · *Network*

ONVIF + IP camera ports/brand/RTSP.

Credit: @7h30th3r0n3's Evil-M5Project. Scans targets for open camera ports (80 / 554 / 8080-83 / 8443 / 8554), HTTP-fingerprints the brand (Hikvision, Dahua, Axis, Vivotek, Panasonic, CPPlus), sprays a 10-entry default-cred list on 401 responses (admin/admin, admin/12345, admin/888888, root/root, etc.), and walks RTSP OPTIONS + DESCRIBE against common vendor stream paths (/Streaming/Channels/1, /cam/realmonitor, /live, etc.). Three modes: LAN /24 sweep, single IP, or read targets from /poseidon/cctv-targets.txt. Hits go under /poseidon/captures/surveillance/ with ports mask / brand / cred / stream URL.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Port scan](menu-net#port-scan) · [Ping Sweep](menu-net#ping-sweep) · [Ping](menu-net#ping) · [DNS](menu-net#dns) · [Connect](menu-net#connect) · [Responder](menu-net#responder) · [LAN Recon](menu-net#lan-recon) · [UPnP scan](menu-net#upnp-scan) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_cctv.cpp"><code>src/features/net_cctv.cpp</code></a>.</p><pre class="hdr">net_cctv — CCTV / IP-camera reconnaissance toolkit.

Credit: architecture + probe set ported from @7h30th3r0n3's
Evil-M5Project (Evil-Cardputer-v1-5-2.ino `scanCCTVCameras()` block)
and RaspyJack (`payloads/reconnaissance/cctv_scanner.py`). Their SD
layout (`/evil/CCTV/`) is preserved under `/poseidon/captures/surveillance/` so
downstream tooling can still consume the output.

What it does on each target IP:
  1. Fast port probe (80, 443, 554, 8080-8083, 8443, 8554).
  2. HTTP banner grab on any open HTTP port → brand fingerprint
     (Hikvision, Dahua, Axis, Vivotek, Panasonic, CPPlus, generic).
  3. If HTTP auth is required (401), spray a 10-entry default-cred
     list (admin/admin, admin/12345, admin/888888, root/root, etc.).
     First 2xx wins and gets logged.
  4. If RTSP (554/8554) is open, `OPTIONS * RTSP/1.0` presence
     probe, then `DESCRIBE` against a shortlist of vendor-common
     stream paths (/Streaming/Channels/1, /cam/realmonitor, /live
     etc). First 200 = confirmed stream URL.
  5. Write hit to `/poseidon/captures/surveillance/cctv-&lt;ts&gt;.csv` and stream a scrolling
     hit list on-screen. ESC bails out at any time.

Three entry modes mirror Evil-M5:
  - LAN sweep: walks the current STA subnet (/24 around our IP).
  - Single IP:   user types one IP.
  - From file:   reads `/poseidon/cctv-targets.txt`, one IP per line.

Discovery begins with a bounded ONVIF WS-Discovery probe on UDP 3702.
ProbeMatches seed the candidate list and preserve their device-service
XAddr, then the TCP sweep fills in ports, vendor evidence and RTSP paths.

Deliberately NOT included:
  - Hikvision CVE-2017-7921 / CVE-2021-36260 payloads.
  - Dahua CVE-2021-33044/45.
  - On-device MJPEG viewer (display-heavy; separate feature).

Output columns (CSV): ip,open_ports,brand,creds,endpoint</pre></details>

Source: [`src/features/net_cctv.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_cctv.cpp) · `feat_cctv_scan()`

### Attacks

**Key** `x`

UART / TCP / honeypot / printer / SSDP. See [Attacks](menu-net).

### DHCP Starve

**Key** `h` · *Network*

Exhaust DHCP pool via random MACs.

Floods DHCP DISCOVER from spoofed random MACs using known OUIs. Tracks OFFER/ACK/NAK counts and pool exhaustion percentage. NAK threshold indicates successful starvation. Requires STA connection.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Port scan](menu-net#port-scan) · [Ping Sweep](menu-net#ping-sweep) · [Ping](menu-net#ping) · [DNS](menu-net#dns) · [Connect](menu-net#connect) · [Responder](menu-net#responder) · [LAN Recon](menu-net#lan-recon) · [UPnP scan](menu-net#upnp-scan) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_dhcp.cpp"><code>src/features/net_dhcp.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">net_dhcp — DHCP starvation, rogue DHCP server, and network hijack.

Ported from Evil-M5Project (Evil-Cardputer v1.5.2) into POSEIDON
style: each feat_xxx() owns its own loop, uses input_poll()/ui_text().

1) DHCP Starvation  — flood DISCOVER from random MACs, exhaust pool.
2) Rogue DHCP (STA) — answer DISCOVER/REQUEST with attacker-controlled
                       gateway &amp; DNS.
3) Rogue DHCP (AP)  — same but via SoftAP interface.
4) Network Hijack   — chain: starvation → rogue DHCP → captive portal.</pre></details>

Source: [`src/features/net_dhcp.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_dhcp.cpp) · `feat_dhcp_starve()`

### Rogue DHCP STA

**Key** `g` · *Network*

Hijack gateway+DNS via STA.

After starvation, answers DISCOVER/REQUEST with attacker-controlled gateway and DNS pointing to our IP. Injects WPAD URL for proxy autoconfig. STA mode — requires existing WiFi connection.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Port scan](menu-net#port-scan) · [Ping Sweep](menu-net#ping-sweep) · [Ping](menu-net#ping) · [DNS](menu-net#dns) · [Connect](menu-net#connect) · [Responder](menu-net#responder) · [LAN Recon](menu-net#lan-recon) · [UPnP scan](menu-net#upnp-scan) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_dhcp.cpp"><code>src/features/net_dhcp.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">net_dhcp — DHCP starvation, rogue DHCP server, and network hijack.

Ported from Evil-M5Project (Evil-Cardputer v1.5.2) into POSEIDON
style: each feat_xxx() owns its own loop, uses input_poll()/ui_text().

1) DHCP Starvation  — flood DISCOVER from random MACs, exhaust pool.
2) Rogue DHCP (STA) — answer DISCOVER/REQUEST with attacker-controlled
                       gateway &amp; DNS.
3) Rogue DHCP (AP)  — same but via SoftAP interface.
4) Network Hijack   — chain: starvation → rogue DHCP → captive portal.</pre></details>

Source: [`src/features/net_dhcp.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_dhcp.cpp) · `feat_dhcp_rogue_sta()`

### Rogue DHCP AP

**Key** `j` · *Network*

Hijack gateway+DNS via AP.

Same as Rogue DHCP STA but creates a SoftAP and stops the built-in ESP DHCP server, then serves our own. Hands out attacker-controlled gateway and DNS to anyone who connects.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Port scan](menu-net#port-scan) · [Ping Sweep](menu-net#ping-sweep) · [Ping](menu-net#ping) · [DNS](menu-net#dns) · [Connect](menu-net#connect) · [Responder](menu-net#responder) · [LAN Recon](menu-net#lan-recon) · [UPnP scan](menu-net#upnp-scan) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_dhcp.cpp"><code>src/features/net_dhcp.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">net_dhcp — DHCP starvation, rogue DHCP server, and network hijack.

Ported from Evil-M5Project (Evil-Cardputer v1.5.2) into POSEIDON
style: each feat_xxx() owns its own loop, uses input_poll()/ui_text().

1) DHCP Starvation  — flood DISCOVER from random MACs, exhaust pool.
2) Rogue DHCP (STA) — answer DISCOVER/REQUEST with attacker-controlled
                       gateway &amp; DNS.
3) Rogue DHCP (AP)  — same but via SoftAP interface.
4) Network Hijack   — chain: starvation → rogue DHCP → captive portal.</pre></details>

Source: [`src/features/net_dhcp.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_dhcp.cpp) · `feat_dhcp_rogue_ap()`

### Net Hijack

**Key** `k` · *Network*

Starve+Rogue+Portal auto chain.

One-button full MitM chain: DHCP starvation to exhaust the legitimate pool, then rogue DHCP to hand out attacker gateway/DNS, then launches the captive portal for credential capture.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Port scan](menu-net#port-scan) · [Ping Sweep](menu-net#ping-sweep) · [Ping](menu-net#ping) · [DNS](menu-net#dns) · [Connect](menu-net#connect) · [Responder](menu-net#responder) · [LAN Recon](menu-net#lan-recon) · [UPnP scan](menu-net#upnp-scan) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_dhcp.cpp"><code>src/features/net_dhcp.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">net_dhcp — DHCP starvation, rogue DHCP server, and network hijack.

Ported from Evil-M5Project (Evil-Cardputer v1.5.2) into POSEIDON
style: each feat_xxx() owns its own loop, uses input_poll()/ui_text().

1) DHCP Starvation  — flood DISCOVER from random MACs, exhaust pool.
2) Rogue DHCP (STA) — answer DISCOVER/REQUEST with attacker-controlled
                       gateway &amp; DNS.
3) Rogue DHCP (AP)  — same but via SoftAP interface.
4) Network Hijack   — chain: starvation → rogue DHCP → captive portal.</pre></details>

Source: [`src/features/net_dhcp.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_dhcp.cpp) · `feat_net_hijack()`

### WPAD Abuse

**Key** `z` · *Network*

Proxy autoconfig NTLM capture.

Creates a SoftAP with DNS wildcard, serves wpad.dat pointing all traffic through our proxy, then challenges with NTLM 407 to capture NTLMv2 hashes. Saved to /poseidon/credentials/ntlm\_hashes.txt.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Port scan](menu-net#port-scan) · [Ping Sweep](menu-net#ping-sweep) · [Ping](menu-net#ping) · [DNS](menu-net#dns) · [Connect](menu-net#connect) · [Responder](menu-net#responder) · [LAN Recon](menu-net#lan-recon) · [UPnP scan](menu-net#upnp-scan) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_wpad.cpp"><code>src/features/net_wpad.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">net_wpad — WPAD abuse and Exchange Autodiscover credential capture.

Ported from Evil-M5Project (Evil-Cardputer v1.5.2) into POSEIDON
style: each feat_xxx() owns its own loop.

1) WPAD Abuse       — SoftAP + DNS wildcard + wpad.dat proxy autoconfig
                       + NTLM challenge to capture hashes via proxy auth.
2) Autodiscover     — Fake Exchange Autodiscover endpoint, captures
                       Basic Auth (plaintext) or NTLMv2 hashes.</pre></details>

Source: [`src/features/net_wpad.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_wpad.cpp) · `feat_wpad_abuse()`

### Autodiscover

**Key** `e` · *Network*

Exchange cred capture (Basic+NTLM).

Fake Exchange Autodiscover endpoint. Offers Basic Auth first (plaintext capture on older Outlook) with NTLM fallback (NTLMv2 hash). Returns valid XML so Outlook thinks it succeeded. Creds saved to SD.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Port scan](menu-net#port-scan) · [Ping Sweep](menu-net#ping-sweep) · [Ping](menu-net#ping) · [DNS](menu-net#dns) · [Connect](menu-net#connect) · [Responder](menu-net#responder) · [LAN Recon](menu-net#lan-recon) · [UPnP scan](menu-net#upnp-scan) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_wpad.cpp"><code>src/features/net_wpad.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">net_wpad — WPAD abuse and Exchange Autodiscover credential capture.

Ported from Evil-M5Project (Evil-Cardputer v1.5.2) into POSEIDON
style: each feat_xxx() owns its own loop.

1) WPAD Abuse       — SoftAP + DNS wildcard + wpad.dat proxy autoconfig
                       + NTLM challenge to capture hashes via proxy auth.
2) Autodiscover     — Fake Exchange Autodiscover endpoint, captures
                       Basic Auth (plaintext) or NTLMv2 hashes.</pre></details>

Source: [`src/features/net_wpad.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_wpad.cpp) · `feat_autodiscover()`

## 02 · Network › Attacks — 6 items

Breadcrumb: **Network › Attacks**. Mnemonic keys are on the left of each card.

### UART Shell

**Key** `u` · *Network › Attacks*

Serial bridge to UART1.

Bridges the Cardputer keyboard to UART1 (GPIO1/2 or Grove G1/G2 on ADV). Auto-detect baud or manual selection. Scrolling terminal display.

**Related:** [TCP Tunnel](menu-net#tcp-tunnel) · [Honeypot](menu-net#honeypot) · [Dead Drop](menu-net#dead-drop) · [Printer](menu-net#printer) · [SSDP Poison](menu-net#ssdp-poison)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_attacks.cpp"><code>src/features/net_attacks.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">net_attacks — offensive network features ported from Evil-M5Project.

1. UART Shell       — serial bridge to UART1 (auto-detect baud)
2. Reverse TCP      — connect-back TCP client relay
3. Telnet Honeypot  — fake login on port 23, log keystrokes to SD
4. WiFi Dead Drop   — hidden AP + captive portal for anonymous drops
5. Printer Detect   — ARP scan for port 9100, send file to printer
6. SSDP Poisoner    — broadcast fake UPnP NOTIFY ssdp:alive packets</pre></details>

Source: [`src/features/net_attacks.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_attacks.cpp) · `feat_uart_shell()`

### TCP Tunnel

**Key** `t` · *Network › Attacks*

Reverse connect-back TCP client.

Connects a WiFiClient to user-specified host:port and relays keyboard input as commands. Displays response. Simple reverse-shell relay.

**Related:** [UART Shell](menu-net#uart-shell) · [Honeypot](menu-net#honeypot) · [Dead Drop](menu-net#dead-drop) · [Printer](menu-net#printer) · [SSDP Poison](menu-net#ssdp-poison)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_attacks.cpp"><code>src/features/net_attacks.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">net_attacks — offensive network features ported from Evil-M5Project.

1. UART Shell       — serial bridge to UART1 (auto-detect baud)
2. Reverse TCP      — connect-back TCP client relay
3. Telnet Honeypot  — fake login on port 23, log keystrokes to SD
4. WiFi Dead Drop   — hidden AP + captive portal for anonymous drops
5. Printer Detect   — ARP scan for port 9100, send file to printer
6. SSDP Poisoner    — broadcast fake UPnP NOTIFY ssdp:alive packets</pre></details>

Source: [`src/features/net_attacks.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_attacks.cpp) · `feat_tcp_tunnel()`

### Honeypot

**Key** `h` · *Network › Attacks*

Fake telnet server on :23.

Starts a WiFiServer on port 23 with a fake Ubuntu login banner. Logs all usernames, passwords, and commands to /poseidon/captures/wifi/honeypot.log.

**Related:** [UART Shell](menu-net#uart-shell) · [TCP Tunnel](menu-net#tcp-tunnel) · [Dead Drop](menu-net#dead-drop) · [Printer](menu-net#printer) · [SSDP Poison](menu-net#ssdp-poison)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_attacks.cpp"><code>src/features/net_attacks.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">net_attacks — offensive network features ported from Evil-M5Project.

1. UART Shell       — serial bridge to UART1 (auto-detect baud)
2. Reverse TCP      — connect-back TCP client relay
3. Telnet Honeypot  — fake login on port 23, log keystrokes to SD
4. WiFi Dead Drop   — hidden AP + captive portal for anonymous drops
5. Printer Detect   — ARP scan for port 9100, send file to printer
6. SSDP Poisoner    — broadcast fake UPnP NOTIFY ssdp:alive packets</pre></details>

Source: [`src/features/net_attacks.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_attacks.cpp) · `feat_honeypot()`

### Dead Drop

**Key** `d` · *Network › Attacks*

Hidden AP for anonymous file drops.

Creates a hidden AP with captive portal. Connected devices get a web page for uploading files and posting anonymous notes. Stored on SD.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [UART Shell](menu-net#uart-shell) · [TCP Tunnel](menu-net#tcp-tunnel) · [Honeypot](menu-net#honeypot) · [Printer](menu-net#printer) · [SSDP Poison](menu-net#ssdp-poison)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_attacks.cpp"><code>src/features/net_attacks.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">net_attacks — offensive network features ported from Evil-M5Project.

1. UART Shell       — serial bridge to UART1 (auto-detect baud)
2. Reverse TCP      — connect-back TCP client relay
3. Telnet Honeypot  — fake login on port 23, log keystrokes to SD
4. WiFi Dead Drop   — hidden AP + captive portal for anonymous drops
5. Printer Detect   — ARP scan for port 9100, send file to printer
6. SSDP Poisoner    — broadcast fake UPnP NOTIFY ssdp:alive packets</pre></details>

Source: [`src/features/net_attacks.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_attacks.cpp) · `feat_dead_drop()`

### Printer

**Key** `p` · *Network › Attacks*

Scan + print to network printers.

Scans the /24 subnet for hosts with port 9100 (JetDirect) open. Pick a printer, sends /poseidon/print.txt from SD.

**Related:** [UART Shell](menu-net#uart-shell) · [TCP Tunnel](menu-net#tcp-tunnel) · [Honeypot](menu-net#honeypot) · [Dead Drop](menu-net#dead-drop) · [SSDP Poison](menu-net#ssdp-poison)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_attacks.cpp"><code>src/features/net_attacks.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">net_attacks — offensive network features ported from Evil-M5Project.

1. UART Shell       — serial bridge to UART1 (auto-detect baud)
2. Reverse TCP      — connect-back TCP client relay
3. Telnet Honeypot  — fake login on port 23, log keystrokes to SD
4. WiFi Dead Drop   — hidden AP + captive portal for anonymous drops
5. Printer Detect   — ARP scan for port 9100, send file to printer
6. SSDP Poisoner    — broadcast fake UPnP NOTIFY ssdp:alive packets</pre></details>

Source: [`src/features/net_attacks.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_attacks.cpp) · `feat_printer()`

### SSDP Poison

**Key** `s` · *Network › Attacks*

Flood LAN with fake UPnP devices.

Broadcasts fake SSDP NOTIFY ssdp:alive packets and responds to M-SEARCH queries with spoofed device descriptions. Pollutes device lists.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [UART Shell](menu-net#uart-shell) · [TCP Tunnel](menu-net#tcp-tunnel) · [Honeypot](menu-net#honeypot) · [Dead Drop](menu-net#dead-drop) · [Printer](menu-net#printer)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_attacks.cpp"><code>src/features/net_attacks.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">net_attacks — offensive network features ported from Evil-M5Project.

1. UART Shell       — serial bridge to UART1 (auto-detect baud)
2. Reverse TCP      — connect-back TCP client relay
3. Telnet Honeypot  — fake login on port 23, log keystrokes to SD
4. WiFi Dead Drop   — hidden AP + captive portal for anonymous drops
5. Printer Detect   — ARP scan for port 9100, send file to printer
6. SSDP Poisoner    — broadcast fake UPnP NOTIFY ssdp:alive packets</pre></details>

Source: [`src/features/net_attacks.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/net_attacks.cpp) · `feat_ssdp_poison()`

Keep reading
