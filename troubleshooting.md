# Troubleshooting and FAQ

Most problems are a cable, a port or a version mismatch. Find your symptom below.

## 01 · Flashing — Getting firmware onto a board

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| No serial port appears | Charge-only cable, or missing USB-serial driver | Try another USB-C cable; install the CH340 / CP210x / CH343 driver for your board, then unplug and replug. |
| Flash button missing or greyed out | Browser without Web Serial, or not on HTTPS | Use Chrome or Edge on a desktop, from the live site (not a local file). |
| Won’t connect, or flashing stops part-way | Board not in download mode, or the port is busy | Hold BOOT while plugging in (or hold BOOT, tap RESET, release BOOT), then flash again. BOOT is GPIO0 on the Cardputer, GPIO28 on the C5. Close any serial monitor holding the port. |
| Launcher reports a size error | A factory image was handed to a launcher slot | Install the app-only BIN (firmware.bin / poseidon-launcher.bin), never a factory image. |
| Launcher disappeared after flashing | A factory image overwrote the launcher | Re-flash the launcher, then install Poseidon as an app-only BIN. |
| C5 flash hangs on “waiting for device” | Flashing over the native USB-JTAG port | Use the CH343 UART port; if still stuck, enter the bootloader by hand (hold BOOT, tap RESET, release BOOT). |

## 02 · Boot and display — After it’s flashed

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Boots to a black screen or locks up | Bad flash or wrong image | Re-flash from download mode. No ESP32 can be permanently bricked from software — the ROM bootloader is always there. |
| PSRAM init failed in the log | A profile enabled PSRAM | Expected: the Cardputer ADV has no PSRAM and Poseidon needs none. Use a standard Poseidon profile. |
| Screen looks rotated or mirrored | Display rotation setting | Set rotation under System → Display; the Cardputer-Adv rotation fix is in the current build. |

## 03 · Nodes — When a node won’t show up

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Node never appears under Nodes | Version mismatch, or still booting | Flash hub and nodes from the same build (v5). Give it a few seconds after the node boots. |
| Node drops in and out | Weak link or out-of-memory on the node | Watch both sides in the link monitor; it flags announcement gaps and NO\_MEM. Move the boards closer. |
| GODZILLA builds but acts odd | 1.85B / AMOLED-2.06 are not bench-verified | Expect rough edges on those two boards; report findings via Testers. The ES3C28P is the verified board. |
| 5 GHz scan returns nothing | No TRIDENT node present or linked | Confirm the C5 is listed under Nodes first; 5 GHz lives only on the C5. |

## 04 · Building — From source

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| C5 build reports a 1 MB app partition | A stale generated c5\_node/sdkconfig overrides the defaults | Delete c5\_node/sdkconfig and rebuild. idf.py fullclean does not remove it; a fresh checkout / CI is always correct. |
| Raw management frames don’t transmit | libnet80211 not patched after a toolchain change | Re-apply tools/patch\_libnet80211.sh and re-verify after any toolchain bump. |
| Native tests fail to find a board | They don’t need one | pio test -e native-test runs on the PC; no board should be attached. |

## 05 · FAQ — Common questions

### Do I need the nodes?

No. The Cardputer runs on its own. TRIDENT adds 5 GHz Wi-Fi and 802.15.4; GODZILLA adds a second, passive pair of ears with its own screen.

### Is GODZILLA a direction finder?

No — one omnidirectional antenna. Hunt shows signal strength and trend as you move, not bearing.

### Does GODZILLA transmit?

Only its own ESP-NOW announcements and detection reports to the hub. Its scanning is passive.

### How is this different from upstream?

The fork adds the TRIDENT and GODZILLA nodes, the v5 ESP-NOW protocol, the Hydra pin map and several fixes. The live list of fork-only commits is [`docs/fork-status.md`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/docs/fork-status.md).

### Which features are actually proven?

See [Bench status](status). Anything not marked bench has only been built and unit-tested.

### Is it legal to use?

It depends on what you do and where. Receiving and analysing your own and nearby signals is generally fine; transmitting or testing anything you don’t own needs permission and must follow local radio law. Read [Safety and legal use](safety).

### Where do I report a bug?

Open an issue on [GitHub](https://github.com/wilcox101-maker/poseidon_adv/issues) with your board, the build, what you did and the serial log.

Keep reading
