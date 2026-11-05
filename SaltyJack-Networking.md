# SaltyJack Networking

**Canonical source:** [docs/saltyjack-networking.md](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/saltyjack-networking.md) (and its HTML twin [docs/saltyjack-networking.html](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/saltyjack-networking.html)). Full how-to, pin tables, and troubleshooting live there — edit there.

> **Authorized use only.** Run these tools on networks and hardware you own, or with explicit written permission.

## The four paths, and which SaltyJack uses

| Path | Who's the AP | SaltyJack support |
| --- | --- | --- |
| **Wi-Fi STA** | an authorized AP you join | **Works** — DHCP Starve, Rogue DHCP (STA), Responder, WPAD bind here |
| **SoftAP** | the Cardputer (`POSEIDON-SaltyJack`, 192.168.4.1) | **Works** — Rogue DHCP (AP) only |
| **W5500 RJ45** | the wired segment | **Not implemented** — pinout only, no driver in this tree |
| **ESP32-C5 TRIDENT** | separate board | **Never** — SaltyJack does not route through the C5 (see **[[C5 TRIDENT Node]]**) |

## Quick orientation

- **How-to A (works now):** flash this fork, join the target Wi-Fi, confirm `CONNECTED` with a non-zero IP, then root `j` → Starve → Rogue STA → Responder / WPAD. `NTLMv2 Crack` is the offline follow-up from microSD.
- **"Not connected"** means the S3 STA is down or has no IPv4 — not the Ethernet cable or the C5.
- Seat **one hat at a time**; Hydra and LoRa share SPI with the microSD.

The tagged image is **Deepwater v0.9.1**; the W5500 driver remains future work. See the canonical page for How-to A/B/C in full.
