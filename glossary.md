# Glossary

The terms the rest of the wiki, the [Arsenal](https://wilcox101-maker.github.io/poseidon_adv/arsenal.html) and the [Codex](https://wilcox101-maker.github.io/poseidon_adv/codex.html) use, in plain language.

## 01 · Terms — A–Z

| Term | Means |
| --- | --- |
| Access point (AP) | A Wi-Fi base station that clients connect to. |
| BLE | Bluetooth Low Energy: the low-power Bluetooth that trackers, beacons and wearables advertise on. |
| Cardputer ADV | The M5Stack Cardputer-Advance: the ESP32-S3 keyboard handheld that is Poseidon’s hub. |
| Deepwater | The name of Poseidon’s keyboard-first Cardputer interface. |
| EAPOL / handshake | The 4-way key exchange a Wi-Fi client and AP perform; captured for offline analysis of your own network’s security. |
| ESP-NOW | Espressif’s connectionless Wi-Fi messaging used for the hub ↔ node link. v2 allows larger frames. |
| Find My / AirTag / Tile / SmartTag | Bluetooth item-trackers GODZILLA can detect and classify. |
| Flock / Raven | Styles of fixed surveillance camera/sensor GODZILLA flags as surveillance. |
| GODZILLA | Poseidon’s passive detection node: an ESP32-S3 touch board that lists and classifies nearby devices. |
| Hydra RF cap | An add-on hat giving the Cardputer a CC1101 (Sub-GHz) and nRF24 (2.4 GHz) radio, wired like Bruce’s. |
| IMU | Inertial measurement unit (accelerometer/gyro): used on some GODZILLA boards for motion wake and auto-rotate. |
| LVGL | The graphics library GODZILLA’s UI is drawn with (9.2.2). |
| nRF24 / nRF52 | Nordic 2.4 GHz radios: nRF24 on the Hydra hat; nRF52840 as the optional Feather add-on. |
| NVS | Non-volatile storage: the ESP32 flash key-value area where settings persist. |
| PMKID | A value derived from a Wi-Fi AP that can be tested offline against your own network’s passphrase. |
| PSRAM | External RAM that the Cardputer ADV module lacks; Poseidon is built to need none. |
| Remote ID | The FAA-mandated identification drones broadcast; GODZILLA decodes it from Wi-Fi beacons. |
| RSSI | Received signal strength, in dBm: how loud a signal is, used to rank and hunt contacts. |
| SaltyJack | Poseidon’s LAN attack toolkit, named in homage to 7h30th3r0n3’s RaspyJack. |
| Sub-GHz / CC1101 | Sub-gigahertz radio (315/433/868/915 MHz) on the Hydra hat, for the Radio menu. |
| TRIDENT | Poseidon’s active node: an ESP32-C5 reached over ESP-NOW for 5 GHz Wi-Fi and 802.15.4. |
| Wire v5 | The current ESP-NOW protocol version between hub and nodes (variable-length, 1024-byte payload). |
| Zigbee / Thread | 802.15.4 mesh protocols the C5 (or the nRF52 Feather) can sniff. |

For a longer feature-by-feature glossary of the offensive and defensive tools, see the site’s [Codex](https://wilcox101-maker.github.io/poseidon_adv/codex.html).

Keep reading
