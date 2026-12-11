# IR — full usage

Every IR menu item, each with complete usage instructions drawn from the firmware itself. Back to the [menu reference index](menu).

## 00 · About — IR: how to use each item

The infrared blaster and learner, plus the one-shot Pranks. Your own equipment only.

Every tool below carries its full description from the firmware’s own help, the hotkeys it reads, its implementation notes, related items and its source file. Generated from [`src/menu.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/menu.cpp), so it matches the build. **15 items.**

**Authorized use only**

Use Poseidon only on equipment you own, or where you have written permission to test. Transmit rules differ by country (FCC, Ofcom, ETSI and others): check what is legal where you are before you transmit. Captured data can hold personal information, so handle it lawfully. If you are unsure whether a use is allowed, treat it as not allowed. Full text: [Legal](https://wilcox101-maker.github.io/poseidon_adv/legal.html) · [Safety and legal use](safety).

## 01 · IR — 5 items

Breadcrumb: **IR**. Mnemonic keys are on the left of each card.

### TV-B-Gone

**Key** `t` · *IR*

Kill nearby TVs.

Cycles power-off IR codes for Sony, Samsung, LG, Panasonic, Philips, Vizio. Point the top edge of the Cardputer at the TV. Runs until ESC.

**Related:** [Remote](menu-ir#remote) · [Clone](menu-ir#clone) · [Learn](menu-ir#learn) · [LED Test](menu-ir#led-test)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_tvbgone.cpp"><code>src/features/ir_tvbgone.cpp</code></a>.</p><pre class="hdr">ir_tvbgone — continuously fire TV power-off codes on the Cardputer's
IR LED (GPIO 44). Uses the ESP32 LEDC peripheral for the 38 kHz
carrier, bit-bangs the mark/space timing.

Code database is a condensed subset of the classic TV-B-Gone set —
NEC, Sony, RC5, RC6 in compressed form. Hits the big brands (Sony,
Samsung, LG, Panasonic, Philips, Toshiba, Sharp, Vizio, RCA).</pre></details>

Source: [`src/features/ir_tvbgone.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_tvbgone.cpp) · `feat_ir_tvbgone()`

### Remote

**Key** `r` · *IR*

Virtual Samsung remote.

Virtual Samsung TV remote. P=power, M=mute, +/-=volume, ;/.=channel, 1-9=digits, I=source, H=home, B=back.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [TV-B-Gone](menu-ir#tv-b-gone) · [Clone](menu-ir#clone) · [Learn](menu-ir#learn) · [LED Test](menu-ir#led-test)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_remote.cpp"><code>src/features/ir_remote.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">ir_remote — virtual Samsung TV remote mapped to Cardputer keys.

Key mapping:
  P   power       M   mute         +/-  volume up/down
  ; . channel up/down     1-9 digit
  I   input/source    H   home      B    back</pre></details>

Source: [`src/features/ir_remote.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_remote.cpp) · `feat_ir_remote()`

### Clone

**Key** `c` · *IR*

Multi-profile IR remote (Samsung/LG/Sony).

Pre-installed Samsung TV / LG TV / Sony TV remote profiles. Pick a profile, hit the labeled keys to fire IR codes via the hat's TX emitter. See Learn for capture-from-real-remote.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [TV-B-Gone](menu-ir#tv-b-gone) · [Remote](menu-ir#remote) · [Learn](menu-ir#learn) · [LED Test](menu-ir#led-test)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp"><code>src/features/ir_clone.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">ir_clone — multi-profile IR remote tool.

v1 ships with three built-in TV profiles (Samsung / LG / Sony) so
you can drive a TV out of the box without capturing anything. Each
profile is a labeled list of buttons; selecting a profile opens a
grid where individual buttons fire IR codes via the Cardputer-Adv's
onboard IR TX LED on GPIO 44.

v2 will add capture (IR RX on GPIO 1 via Adafruit-IRremote) and
Flipper-Zero-compatible `.ir` file storage at /poseidon/ir/ (*.ir),
letting you clone any remote into a new profile and share files
with the community.

Protocols supported now:
  - NEC (38 kHz, Samsung + LG variant address/cmd layouts)
  - SIRC 12-bit (40 kHz, Sony)</pre></details>

Source: [`src/features/ir_clone.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp) · `feat_ir_clone()`

### Learn

**Key** `l` · *IR*

Learn + replay a real remote.

Point a real IR remote at the hat's receiver (G5), press SPACE to capture the raw signal, then R to replay it out the hat's emitter (G6). S saves to /poseidon/ir. Raw timing capture, any protocol.

**Hotkeys:** `R` `S` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [TV-B-Gone](menu-ir#tv-b-gone) · [Remote](menu-ir#remote) · [Clone](menu-ir#clone) · [LED Test](menu-ir#led-test)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_learn.cpp"><code>src/features/ir_learn.cpp</code></a>.</p><pre class="hdr">ir_learn — capture a raw IR frame from a real remote on the hat's receiver
(IR_RX_PIN) using the ESP32-S3 RMT RX peripheral, then replay it out the
hat's emitter (IR_TX_PIN) via a software 38 kHz bit-bang. Raw timings only
(no protocol decode). Optional save to /poseidon/ir/ (*.ir).

RMT RX config mirrors cc1101_rmt.cpp (1 µs ticks, 64-symbol block, no DMA).
A 64-symbol block holds up to 128 edges — enough for typical consumer
remotes; longer frames (e.g. A/C units) truncate, flagged to the user.</pre></details>

Source: [`src/features/ir_learn.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_learn.cpp) · `feat_ir_learn()`

### Pranks

**Key** `p`

10 one-shot IR pranks (power/vol/mute/cable/AC). See [Pranks](menu-ir).

### LED Test

**Key** `x` · *IR*

Verify IR LED pin + polarity.

Hardware diagnostic — drives candidate pins / polarities for 4 sec each. Point a phone camera at the IR LED and report which step lights it up purple/white. Tells us if GPIO 44 is right, if the LED is active-LOW, or if it's on a different pin entirely.

**Related:** [TV-B-Gone](menu-ir#tv-b-gone) · [Remote](menu-ir#remote) · [Clone](menu-ir#clone) · [Learn](menu-ir#learn)

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_remote.cpp"><code>src/features/ir_remote.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">ir_remote — virtual Samsung TV remote mapped to Cardputer keys.

Key mapping:
  P   power       M   mute         +/-  volume up/down
  ; . channel up/down     1-9 digit
  I   input/source    H   home      B    back</pre></details>

Source: [`src/features/ir_remote.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_remote.cpp) · `feat_ir_test()`

## 02 · IR › Pranks — 10 items

Breadcrumb: **IR › Pranks**. Mnemonic keys are on the left of each card.

### Power Bomb

**Key** `b` · *IR › Pranks*

All 27 brands' power codes in a burst.

Fires every brand's power-off code back-to-back (~6-8 sec). Combined with TV-B-Gone covers ~95% of TVs / projectors / soundbars in a typical room. Most displays in line of sight blink off within 5 sec.

**Related:** [Ch Scramble](menu-ir#ch-scramble) · [Volume Bomb](menu-ir#volume-bomb) · [Source Roulette](menu-ir#source-roulette) · [Mute Torture](menu-ir#mute-torture) · [Permanent Off](menu-ir#permanent-off) · [Cable Flakes](menu-ir#cable-flakes) · [Caption Chaos](menu-ir#caption-chaos) · [Sleep 180](menu-ir#sleep-180) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp"><code>src/features/ir_clone.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">ir_clone — multi-profile IR remote tool.

v1 ships with three built-in TV profiles (Samsung / LG / Sony) so
you can drive a TV out of the box without capturing anything. Each
profile is a labeled list of buttons; selecting a profile opens a
grid where individual buttons fire IR codes via the Cardputer-Adv's
onboard IR TX LED on GPIO 44.

v2 will add capture (IR RX on GPIO 1 via Adafruit-IRremote) and
Flipper-Zero-compatible `.ir` file storage at /poseidon/ir/ (*.ir),
letting you clone any remote into a new profile and share files
with the community.

Protocols supported now:
  - NEC (38 kHz, Samsung + LG variant address/cmd layouts)
  - SIRC 12-bit (40 kHz, Sony)</pre></details>

Source: [`src/features/ir_clone.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp) · `feat_ir_prank_power_bomb()`

### Ch Scramble

**Key** `c` · *IR › Pranks*

Spam Ch+ on Samsung+LG.

Hammers Ch+ rapidly for ~5 sec, alternating Samsung and LG. ~50 channel changes before the user can navigate back. On QAM-only cable boxes you'll hit dozens of channels.

**Related:** [Power Bomb](menu-ir#power-bomb) · [Volume Bomb](menu-ir#volume-bomb) · [Source Roulette](menu-ir#source-roulette) · [Mute Torture](menu-ir#mute-torture) · [Permanent Off](menu-ir#permanent-off) · [Cable Flakes](menu-ir#cable-flakes) · [Caption Chaos](menu-ir#caption-chaos) · [Sleep 180](menu-ir#sleep-180) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp"><code>src/features/ir_clone.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">ir_clone — multi-profile IR remote tool.

v1 ships with three built-in TV profiles (Samsung / LG / Sony) so
you can drive a TV out of the box without capturing anything. Each
profile is a labeled list of buttons; selecting a profile opens a
grid where individual buttons fire IR codes via the Cardputer-Adv's
onboard IR TX LED on GPIO 44.

v2 will add capture (IR RX on GPIO 1 via Adafruit-IRremote) and
Flipper-Zero-compatible `.ir` file storage at /poseidon/ir/ (*.ir),
letting you clone any remote into a new profile and share files
with the community.

Protocols supported now:
  - NEC (38 kHz, Samsung + LG variant address/cmd layouts)
  - SIRC 12-bit (40 kHz, Sony)</pre></details>

Source: [`src/features/ir_clone.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp) · `feat_ir_prank_channel_scramble()`

### Volume Bomb

**Key** `v` · *IR › Pranks*

Vol+ x30 on Samsung+LG.

Slams Samsung and LG Vol+ thirty times in under 3 sec. TVs cap at ~100; receivers and soundbars go to max. Pairs nicely with a loud commercial. Use responsibly.

**Related:** [Power Bomb](menu-ir#power-bomb) · [Ch Scramble](menu-ir#ch-scramble) · [Source Roulette](menu-ir#source-roulette) · [Mute Torture](menu-ir#mute-torture) · [Permanent Off](menu-ir#permanent-off) · [Cable Flakes](menu-ir#cable-flakes) · [Caption Chaos](menu-ir#caption-chaos) · [Sleep 180](menu-ir#sleep-180) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp"><code>src/features/ir_clone.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">ir_clone — multi-profile IR remote tool.

v1 ships with three built-in TV profiles (Samsung / LG / Sony) so
you can drive a TV out of the box without capturing anything. Each
profile is a labeled list of buttons; selecting a profile opens a
grid where individual buttons fire IR codes via the Cardputer-Adv's
onboard IR TX LED on GPIO 44.

v2 will add capture (IR RX on GPIO 1 via Adafruit-IRremote) and
Flipper-Zero-compatible `.ir` file storage at /poseidon/ir/ (*.ir),
letting you clone any remote into a new profile and share files
with the community.

Protocols supported now:
  - NEC (38 kHz, Samsung + LG variant address/cmd layouts)
  - SIRC 12-bit (40 kHz, Sony)</pre></details>

Source: [`src/features/ir_clone.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp) · `feat_ir_prank_volume_bomb()`

### Source Roulette

**Key** `r` · *IR › Pranks*

Cycle TV inputs 12x.

Presses Source 12 times with variable delays mimicking a confused human. Cycles HDMI1/2/3, USB, AV, ATV, DTV. User sees 'No Signal' + black screens, takes 30+ sec to get back to HDMI1.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Power Bomb](menu-ir#power-bomb) · [Ch Scramble](menu-ir#ch-scramble) · [Volume Bomb](menu-ir#volume-bomb) · [Mute Torture](menu-ir#mute-torture) · [Permanent Off](menu-ir#permanent-off) · [Cable Flakes](menu-ir#cable-flakes) · [Caption Chaos](menu-ir#caption-chaos) · [Sleep 180](menu-ir#sleep-180) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp"><code>src/features/ir_clone.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">ir_clone — multi-profile IR remote tool.

v1 ships with three built-in TV profiles (Samsung / LG / Sony) so
you can drive a TV out of the box without capturing anything. Each
profile is a labeled list of buttons; selecting a profile opens a
grid where individual buttons fire IR codes via the Cardputer-Adv's
onboard IR TX LED on GPIO 44.

v2 will add capture (IR RX on GPIO 1 via Adafruit-IRremote) and
Flipper-Zero-compatible `.ir` file storage at /poseidon/ir/ (*.ir),
letting you clone any remote into a new profile and share files
with the community.

Protocols supported now:
  - NEC (38 kHz, Samsung + LG variant address/cmd layouts)
  - SIRC 12-bit (40 kHz, Sony)</pre></details>

Source: [`src/features/ir_clone.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp) · `feat_ir_prank_source_roulette()`

### Mute Torture

**Key** `m` · *IR › Pranks*

Toggle mute every 800ms for 30s.

Toggles mute every 800ms for 30 sec on Samsung + LG. Audio stutters on a frustratingly predictable cadence. User usually gives up after 5-10 mutes.

**Related:** [Power Bomb](menu-ir#power-bomb) · [Ch Scramble](menu-ir#ch-scramble) · [Volume Bomb](menu-ir#volume-bomb) · [Source Roulette](menu-ir#source-roulette) · [Permanent Off](menu-ir#permanent-off) · [Cable Flakes](menu-ir#cable-flakes) · [Caption Chaos](menu-ir#caption-chaos) · [Sleep 180](menu-ir#sleep-180) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp"><code>src/features/ir_clone.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">ir_clone — multi-profile IR remote tool.

v1 ships with three built-in TV profiles (Samsung / LG / Sony) so
you can drive a TV out of the box without capturing anything. Each
profile is a labeled list of buttons; selecting a profile opens a
grid where individual buttons fire IR codes via the Cardputer-Adv's
onboard IR TX LED on GPIO 44.

v2 will add capture (IR RX on GPIO 1 via Adafruit-IRremote) and
Flipper-Zero-compatible `.ir` file storage at /poseidon/ir/ (*.ir),
letting you clone any remote into a new profile and share files
with the community.

Protocols supported now:
  - NEC (38 kHz, Samsung + LG variant address/cmd layouts)
  - SIRC 12-bit (40 kHz, Sony)</pre></details>

Source: [`src/features/ir_clone.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp) · `feat_ir_prank_mute_torture()`

### Permanent Off

**Key** `p` · *IR › Pranks*

Power-bomb every 3s for 5 min.

Fires the full power-bomb (all 27 brands) every 3 sec for 5 min. Whoever's TV is in the room cannot stay on for more than ~3s. Classic 'the cable is out' simulation.

**Related:** [Power Bomb](menu-ir#power-bomb) · [Ch Scramble](menu-ir#ch-scramble) · [Volume Bomb](menu-ir#volume-bomb) · [Source Roulette](menu-ir#source-roulette) · [Mute Torture](menu-ir#mute-torture) · [Cable Flakes](menu-ir#cable-flakes) · [Caption Chaos](menu-ir#caption-chaos) · [Sleep 180](menu-ir#sleep-180) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp"><code>src/features/ir_clone.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">ir_clone — multi-profile IR remote tool.

v1 ships with three built-in TV profiles (Samsung / LG / Sony) so
you can drive a TV out of the box without capturing anything. Each
profile is a labeled list of buttons; selecting a profile opens a
grid where individual buttons fire IR codes via the Cardputer-Adv's
onboard IR TX LED on GPIO 44.

v2 will add capture (IR RX on GPIO 1 via Adafruit-IRremote) and
Flipper-Zero-compatible `.ir` file storage at /poseidon/ir/ (*.ir),
letting you clone any remote into a new profile and share files
with the community.

Protocols supported now:
  - NEC (38 kHz, Samsung + LG variant address/cmd layouts)
  - SIRC 12-bit (40 kHz, Sony)</pre></details>

Source: [`src/features/ir_clone.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp) · `feat_ir_prank_permanent_power()`

### Cable Flakes

**Key** `o` · *IR › Pranks*

3 input-loss cycles, 45s apart.

Three input-loss simulations spaced ~45 sec apart. Switches AWAY from the cable box twice, then cycles back through 5 inputs. Looks like the cable box keeps losing signal every minute.

**Related:** [Power Bomb](menu-ir#power-bomb) · [Ch Scramble](menu-ir#ch-scramble) · [Volume Bomb](menu-ir#volume-bomb) · [Source Roulette](menu-ir#source-roulette) · [Mute Torture](menu-ir#mute-torture) · [Permanent Off](menu-ir#permanent-off) · [Caption Chaos](menu-ir#caption-chaos) · [Sleep 180](menu-ir#sleep-180) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp"><code>src/features/ir_clone.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">ir_clone — multi-profile IR remote tool.

v1 ships with three built-in TV profiles (Samsung / LG / Sony) so
you can drive a TV out of the box without capturing anything. Each
profile is a labeled list of buttons; selecting a profile opens a
grid where individual buttons fire IR codes via the Cardputer-Adv's
onboard IR TX LED on GPIO 44.

v2 will add capture (IR RX on GPIO 1 via Adafruit-IRremote) and
Flipper-Zero-compatible `.ir` file storage at /poseidon/ir/ (*.ir),
letting you clone any remote into a new profile and share files
with the community.

Protocols supported now:
  - NEC (38 kHz, Samsung + LG variant address/cmd layouts)
  - SIRC 12-bit (40 kHz, Sony)</pre></details>

Source: [`src/features/ir_clone.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp) · `feat_ir_prank_cable_is_out()`

### Caption Chaos

**Key** `a` · *IR › Pranks*

Toggle CC every 600ms.

Toggles closed-captioning rapidly (Samsung 0x39, LG 0x39). CC text appears/disappears every 600ms. On some Samsung models language swaps between English/Spanish/Off mid-prank.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Power Bomb](menu-ir#power-bomb) · [Ch Scramble](menu-ir#ch-scramble) · [Volume Bomb](menu-ir#volume-bomb) · [Source Roulette](menu-ir#source-roulette) · [Mute Torture](menu-ir#mute-torture) · [Permanent Off](menu-ir#permanent-off) · [Cable Flakes](menu-ir#cable-flakes) · [Sleep 180](menu-ir#sleep-180) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp"><code>src/features/ir_clone.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">ir_clone — multi-profile IR remote tool.

v1 ships with three built-in TV profiles (Samsung / LG / Sony) so
you can drive a TV out of the box without capturing anything. Each
profile is a labeled list of buttons; selecting a profile opens a
grid where individual buttons fire IR codes via the Cardputer-Adv's
onboard IR TX LED on GPIO 44.

v2 will add capture (IR RX on GPIO 1 via Adafruit-IRremote) and
Flipper-Zero-compatible `.ir` file storage at /poseidon/ir/ (*.ir),
letting you clone any remote into a new profile and share files
with the community.

Protocols supported now:
  - NEC (38 kHz, Samsung + LG variant address/cmd layouts)
  - SIRC 12-bit (40 kHz, Sony)</pre></details>

Source: [`src/features/ir_clone.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp) · `feat_ir_prank_caption_chaos()`

### Sleep 180

**Key** `s` · *IR › Pranks*

Set Samsung sleep timer to 180 min.

Cycles Samsung sleep-timer 5x rapidly to land on 180-min auto-off. TV powers off 3h later with no apparent trigger. Repeat for several nights before the target figures it out.

**Related:** [Power Bomb](menu-ir#power-bomb) · [Ch Scramble](menu-ir#ch-scramble) · [Volume Bomb](menu-ir#volume-bomb) · [Source Roulette](menu-ir#source-roulette) · [Mute Torture](menu-ir#mute-torture) · [Permanent Off](menu-ir#permanent-off) · [Cable Flakes](menu-ir#cable-flakes) · [Caption Chaos](menu-ir#caption-chaos) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp"><code>src/features/ir_clone.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">ir_clone — multi-profile IR remote tool.

v1 ships with three built-in TV profiles (Samsung / LG / Sony) so
you can drive a TV out of the box without capturing anything. Each
profile is a labeled list of buttons; selecting a profile opens a
grid where individual buttons fire IR codes via the Cardputer-Adv's
onboard IR TX LED on GPIO 44.

v2 will add capture (IR RX on GPIO 1 via Adafruit-IRremote) and
Flipper-Zero-compatible `.ir` file storage at /poseidon/ir/ (*.ir),
letting you clone any remote into a new profile and share files
with the community.

Protocols supported now:
  - NEC (38 kHz, Samsung + LG variant address/cmd layouts)
  - SIRC 12-bit (40 kHz, Sony)</pre></details>

Source: [`src/features/ir_clone.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp) · `feat_ir_prank_sleep_timer()`

### AC Chaos

**Key** `k` · *IR › Pranks*

Daikin/Mitsubishi/LG AC power toggle.

Captured-state replays for Daikin / Mitsubishi / LG AC units. ~50% hit rate per brand (depends on the AC's stored state matching the capture); usually one lands. Office HVAC roulette.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Power Bomb](menu-ir#power-bomb) · [Ch Scramble](menu-ir#ch-scramble) · [Volume Bomb](menu-ir#volume-bomb) · [Source Roulette](menu-ir#source-roulette) · [Mute Torture](menu-ir#mute-torture) · [Permanent Off](menu-ir#permanent-off) · [Cable Flakes](menu-ir#cable-flakes) · [Caption Chaos](menu-ir#caption-chaos) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp"><code>src/features/ir_clone.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">ir_clone — multi-profile IR remote tool.

v1 ships with three built-in TV profiles (Samsung / LG / Sony) so
you can drive a TV out of the box without capturing anything. Each
profile is a labeled list of buttons; selecting a profile opens a
grid where individual buttons fire IR codes via the Cardputer-Adv's
onboard IR TX LED on GPIO 44.

v2 will add capture (IR RX on GPIO 1 via Adafruit-IRremote) and
Flipper-Zero-compatible `.ir` file storage at /poseidon/ir/ (*.ir),
letting you clone any remote into a new profile and share files
with the community.

Protocols supported now:
  - NEC (38 kHz, Samsung + LG variant address/cmd layouts)
  - SIRC 12-bit (40 kHz, Sony)</pre></details>

Source: [`src/features/ir_clone.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/ir_clone.cpp) · `feat_ir_prank_ac_chaos()`

Keep reading
