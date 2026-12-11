# Tools and Hunt — full usage

Every Tools and Hunt menu item, each with complete usage instructions drawn from the firmware itself. Back to the [menu reference index](menu).

## 00 · About — Tools and Hunt: how to use each item

Everyday utilities, Lab mode's guided exercises, and the hot/cold proximity Hunt.

Every tool below carries its full description from the firmware’s own help, the hotkeys it reads, its implementation notes, related items and its source file. Generated from [`src/menu.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/menu.cpp), so it matches the build. **13 items.**

**Authorized use only**

Use Poseidon only on equipment you own, or where you have written permission to test. Transmit rules differ by country (FCC, Ofcom, ETSI and others): check what is legal where you are before you transmit. Captured data can hold personal information, so handle it lawfully. If you are unsure whether a use is allowed, treat it as not allowed. Full text: [Legal](https://wilcox101-maker.github.io/poseidon_adv/legal.html) · [Safety and legal use](safety).

## 01 · Tools — 9 items

Breadcrumb: **Tools**. Mnemonic keys are on the left of each card.

### Hunt

**Key** `h`

Unified hot/cold proximity hunter. See [Hunt](menu-tools).

### Flashlight

**Key** `l` · *Tools*

Full-screen white torch.

Fills the screen with white. Simple panic light.

**Related:** [Stopwatch](menu-tools#stopwatch) · [Dice/8ball](menu-tools#dice8ball) · [Morse](menu-tools#morse) · [MAC rand](menu-tools#mac-rand) · [Calc](menu-tools#calc) · [Screen test](menu-tools#screen-test) · [SD format](menu-tools#sd-format) · [Lab mode](menu-tools#lab-mode)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/tools.cpp"><code>src/features/tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">tools — handy utilities in the Flipper tradition.

  SD format   : wipe + re-FAT the microSD card
  Flashlight  : full-screen white panic torch
  Screen test : RGB bars + color grid
  Stopwatch   : count up with start/stop/lap
  Dice        : 4d6 roller, coin flip, magic 8-ball
  Morse       : type text -&gt; blink + beep in morse, or listen through
                the mic and live-decode incoming morse to text
  MAC rand    : randomize the WiFi MAC (survives one session)
  Calc        : tiny RPN calculator</pre></details>

Source: [`src/features/tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/tools.cpp) · `feat_tool_flashlight()`

### Stopwatch

**Key** `s` · *Tools*

Timer with laps.

Classic stopwatch. SPACE starts/stops, L records a lap (up to 4), R resets.

**Related:** [Flashlight](menu-tools#flashlight) · [Dice/8ball](menu-tools#dice8ball) · [Morse](menu-tools#morse) · [MAC rand](menu-tools#mac-rand) · [Calc](menu-tools#calc) · [Screen test](menu-tools#screen-test) · [SD format](menu-tools#sd-format) · [Lab mode](menu-tools#lab-mode)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/tools.cpp"><code>src/features/tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">tools — handy utilities in the Flipper tradition.

  SD format   : wipe + re-FAT the microSD card
  Flashlight  : full-screen white panic torch
  Screen test : RGB bars + color grid
  Stopwatch   : count up with start/stop/lap
  Dice        : 4d6 roller, coin flip, magic 8-ball
  Morse       : type text -&gt; blink + beep in morse, or listen through
                the mic and live-decode incoming morse to text
  MAC rand    : randomize the WiFi MAC (survives one session)
  Calc        : tiny RPN calculator</pre></details>

Source: [`src/features/tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/tools.cpp) · `feat_tool_stopwatch()`

### Dice/8ball

**Key** `d` · *Tools*

Dice, coin flip, magic 8-ball.

Randomizers. M cycles mode: 2d6 dice sum, heads/tails coin, or magic 8-ball answer. SPACE rolls.

**Related:** [Flashlight](menu-tools#flashlight) · [Stopwatch](menu-tools#stopwatch) · [Morse](menu-tools#morse) · [MAC rand](menu-tools#mac-rand) · [Calc](menu-tools#calc) · [Screen test](menu-tools#screen-test) · [SD format](menu-tools#sd-format) · [Lab mode](menu-tools#lab-mode)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/tools.cpp"><code>src/features/tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">tools — handy utilities in the Flipper tradition.

  SD format   : wipe + re-FAT the microSD card
  Flashlight  : full-screen white panic torch
  Screen test : RGB bars + color grid
  Stopwatch   : count up with start/stop/lap
  Dice        : 4d6 roller, coin flip, magic 8-ball
  Morse       : type text -&gt; blink + beep in morse, or listen through
                the mic and live-decode incoming morse to text
  MAC rand    : randomize the WiFi MAC (survives one session)
  Calc        : tiny RPN calculator</pre></details>

Source: [`src/features/tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/tools.cpp) · `feat_tool_chance()`

### Morse

**Key** `m` · *Tools*

Send or listen + decode morse.

S: type a string and it blinks the screen cyan + beeps the speaker in Morse code. L: listens through the mic and live-decodes incoming morse tone timing back into text; unit speed auto-tracks the sender.

**Related:** [Flashlight](menu-tools#flashlight) · [Stopwatch](menu-tools#stopwatch) · [Dice/8ball](menu-tools#dice8ball) · [MAC rand](menu-tools#mac-rand) · [Calc](menu-tools#calc) · [Screen test](menu-tools#screen-test) · [SD format](menu-tools#sd-format) · [Lab mode](menu-tools#lab-mode)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/tools.cpp"><code>src/features/tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">tools — handy utilities in the Flipper tradition.

  SD format   : wipe + re-FAT the microSD card
  Flashlight  : full-screen white panic torch
  Screen test : RGB bars + color grid
  Stopwatch   : count up with start/stop/lap
  Dice        : 4d6 roller, coin flip, magic 8-ball
  Morse       : type text -&gt; blink + beep in morse, or listen through
                the mic and live-decode incoming morse to text
  MAC rand    : randomize the WiFi MAC (survives one session)
  Calc        : tiny RPN calculator</pre></details>

Source: [`src/features/tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/tools.cpp) · `feat_tool_morse()`

### MAC rand

**Key** `r` · *Tools*

Randomize WiFi MAC.

Generates a random locally-administered MAC and applies it to the WiFi station interface. Resets on reboot.

**Related:** [Flashlight](menu-tools#flashlight) · [Stopwatch](menu-tools#stopwatch) · [Dice/8ball](menu-tools#dice8ball) · [Morse](menu-tools#morse) · [Calc](menu-tools#calc) · [Screen test](menu-tools#screen-test) · [SD format](menu-tools#sd-format) · [Lab mode](menu-tools#lab-mode)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/tools.cpp"><code>src/features/tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">tools — handy utilities in the Flipper tradition.

  SD format   : wipe + re-FAT the microSD card
  Flashlight  : full-screen white panic torch
  Screen test : RGB bars + color grid
  Stopwatch   : count up with start/stop/lap
  Dice        : 4d6 roller, coin flip, magic 8-ball
  Morse       : type text -&gt; blink + beep in morse, or listen through
                the mic and live-decode incoming morse to text
  MAC rand    : randomize the WiFi MAC (survives one session)
  Calc        : tiny RPN calculator</pre></details>

Source: [`src/features/tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/tools.cpp) · `feat_tool_mac_rand()`

### Calc

**Key** `c` · *Tools*

Simple calculator.

Left-to-right +-\*/ evaluator on a typed expression. No operator precedence — parenthesize mentally. Supports decimals.

**Related:** [Flashlight](menu-tools#flashlight) · [Stopwatch](menu-tools#stopwatch) · [Dice/8ball](menu-tools#dice8ball) · [Morse](menu-tools#morse) · [MAC rand](menu-tools#mac-rand) · [Screen test](menu-tools#screen-test) · [SD format](menu-tools#sd-format) · [Lab mode](menu-tools#lab-mode)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/tools.cpp"><code>src/features/tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">tools — handy utilities in the Flipper tradition.

  SD format   : wipe + re-FAT the microSD card
  Flashlight  : full-screen white panic torch
  Screen test : RGB bars + color grid
  Stopwatch   : count up with start/stop/lap
  Dice        : 4d6 roller, coin flip, magic 8-ball
  Morse       : type text -&gt; blink + beep in morse, or listen through
                the mic and live-decode incoming morse to text
  MAC rand    : randomize the WiFi MAC (survives one session)
  Calc        : tiny RPN calculator</pre></details>

Source: [`src/features/tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/tools.cpp) · `feat_tool_calc()`

### Screen test

**Key** `t` · *Tools*

RGB cycle + gradient.

Cycles through solid R/G/B/W/K/cyan/amber plus a gradient bar. Any key advances, ESC exits.

**Related:** [Flashlight](menu-tools#flashlight) · [Stopwatch](menu-tools#stopwatch) · [Dice/8ball](menu-tools#dice8ball) · [Morse](menu-tools#morse) · [MAC rand](menu-tools#mac-rand) · [Calc](menu-tools#calc) · [SD format](menu-tools#sd-format) · [Lab mode](menu-tools#lab-mode)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/tools.cpp"><code>src/features/tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">tools — handy utilities in the Flipper tradition.

  SD format   : wipe + re-FAT the microSD card
  Flashlight  : full-screen white panic torch
  Screen test : RGB bars + color grid
  Stopwatch   : count up with start/stop/lap
  Dice        : 4d6 roller, coin flip, magic 8-ball
  Morse       : type text -&gt; blink + beep in morse, or listen through
                the mic and live-decode incoming morse to text
  MAC rand    : randomize the WiFi MAC (survives one session)
  Calc        : tiny RPN calculator</pre></details>

Source: [`src/features/tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/tools.cpp) · `feat_tool_screen_test()`

### SD format

**Key** `f` · *Tools*

WIPE microSD card.

Deep-deletes every file and directory on the SD card. Requires typing YES to confirm. Cannot be undone.

**Related:** [Flashlight](menu-tools#flashlight) · [Stopwatch](menu-tools#stopwatch) · [Dice/8ball](menu-tools#dice8ball) · [Morse](menu-tools#morse) · [MAC rand](menu-tools#mac-rand) · [Calc](menu-tools#calc) · [Screen test](menu-tools#screen-test) · [Lab mode](menu-tools#lab-mode)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/tools.cpp"><code>src/features/tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">tools — handy utilities in the Flipper tradition.

  SD format   : wipe + re-FAT the microSD card
  Flashlight  : full-screen white panic torch
  Screen test : RGB bars + color grid
  Stopwatch   : count up with start/stop/lap
  Dice        : 4d6 roller, coin flip, magic 8-ball
  Morse       : type text -&gt; blink + beep in morse, or listen through
                the mic and live-decode incoming morse to text
  MAC rand    : randomize the WiFi MAC (survives one session)
  Calc        : tiny RPN calculator</pre></details>

Source: [`src/features/tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/tools.cpp) · `feat_tool_sd_format()`

### Lab mode

**Key** `a` · *Tools*

Guided educational exercises.

Step-by-step lab walkthroughs (WPA handshake, PMKID). Shows a lesson objective list with progress; steps auto-check as the matching capture events happen, or toggle them by hand to explore. Learning aid only — runs no attacks itself. (Placeholder lessons for now.)

**Hotkeys:** `N` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Flashlight](menu-tools#flashlight) · [Stopwatch](menu-tools#stopwatch) · [Dice/8ball](menu-tools#dice8ball) · [Morse](menu-tools#morse) · [MAC rand](menu-tools#mac-rand) · [Calc](menu-tools#calc) · [Screen test](menu-tools#screen-test) · [SD format](menu-tools#sd-format)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/lab_mode.cpp"><code>src/features/lab_mode.cpp</code></a>.</p><pre class="hdr">lab_mode — guided educational exercises screen (PUIE #6).

A read-mostly "lesson" panel: objective list with check-offs, a progress
bar, and lesson navigation. Steps auto-check when the firmware reports a
matching event via labmode_notify() (the PSPE event-seam); the user can
also toggle them by hand to explore.

Content is PLACEHOLDER (see labmode.cpp) pending the real curriculum.

Invariants: drawn only from this loopTask body (I1); no per-frame heap
(I2); plain function, reached through menu_execute_action (I4/I6).</pre></details>

Source: [`src/features/lab_mode.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/lab_mode.cpp) · `feat_lab_mode()`

## 02 · Tools › Hunt — 4 items

Breadcrumb: **Tools › Hunt**. Mnemonic keys are on the left of each card.

### BLE tracker

**Key** `b` · *Tools › Hunt*

Geiger-style BLE tracker hunt.

Pick a tracker from the list, then HUNT mode turns the screen into a big proximity meter. Beep rate speeds up as you get closer, like a metal detector. Ideal for locating a surveillance tracker on you.

**Related:** [Tracker scan](menu-tools#tracker-scan) · [Sub-GHz finder](menu-tools#sub-ghz-finder) · [2.4 GHz finder](menu-tools#24-ghz-finder)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_finder.cpp"><code>src/features/ble_finder.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">ble_finder — Geiger-counter physical tracker locator.

Lists recently-seen trackers. Pick one, then the whole screen turns
into a big live RSSI meter for THAT MAC. Beep rate and display
urgency scale with signal strength — walk around, get warmer/colder
until you find where it's stashed.

Use case: phone/security tool flagged a rogue AirTag traveling with
you. Pick it from the list, sweep the car/bag until you find it.</pre></details>

Source: [`src/features/ble_finder.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_finder.cpp) · `feat_ble_finder()`

### Tracker scan

**Key** `t` · *Tools › Hunt*

Detect AirTag/SmartTag/Tile.

Passive scan for Apple Find My, Samsung SmartTag, and Tile. Shows distance class + signal bar + MAC. Feeds the BLE tracker hunt.

**Related:** [BLE tracker](menu-tools#ble-tracker) · [Sub-GHz finder](menu-tools#sub-ghz-finder) · [2.4 GHz finder](menu-tools#24-ghz-finder)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_extras.cpp"><code>src/features/ble_extras.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">ble_extras — tracker detector, sniffer (CSV log), iBeacon broadcaster.</pre></details>

Source: [`src/features/ble_extras.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ble_extras.cpp) · `feat_ble_tracker()`

### Sub-GHz finder

**Key** `g` · *Tools › Hunt*

CC1101 hot/cold locator.

Walk around — big thermometer bar goes from blue (cold/far) to red (hot/close). Beep rate increases near the source. Find sub-GHz key fobs, garage remotes, hidden transmitters.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [BLE tracker](menu-tools#ble-tracker) · [Tracker scan](menu-tools#tracker-scan) · [2.4 GHz finder](menu-tools#24-ghz-finder)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/rf_finder.cpp"><code>src/features/rf_finder.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">rf_finder.cpp — hot/cold RF signal locator.

Two modes:
  nRF24: track a specific channel or discovered device address
  CC1101: track a sub-GHz frequency via RSSI

Display: large thermometer bar (blue→cyan→green→yellow→red),
numeric dBm/strength, direction arrows, and audio beep whose
rate increases as signal gets stronger.</pre></details>

Source: [`src/features/rf_finder.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/rf_finder.cpp) · `feat_subghz_finder()`

### 2.4 GHz finder

**Key** `n` · *Tools › Hunt*

nRF24 hot/cold locator.

Same proximity UI on 2.4 GHz. Hunt wireless HID devices, rogue dongles, ISM-band sources.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [BLE tracker](menu-tools#ble-tracker) · [Tracker scan](menu-tools#tracker-scan) · [Sub-GHz finder](menu-tools#sub-ghz-finder)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/rf_finder.cpp"><code>src/features/rf_finder.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">rf_finder.cpp — hot/cold RF signal locator.

Two modes:
  nRF24: track a specific channel or discovered device address
  CC1101: track a sub-GHz frequency via RSSI

Display: large thermometer bar (blue→cyan→green→yellow→red),
numeric dBm/strength, direction arrows, and audio beep whose
rate increases as signal gets stronger.</pre></details>

Source: [`src/features/rf_finder.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/rf_finder.cpp) · `feat_nrf24_finder()`

Keep reading
