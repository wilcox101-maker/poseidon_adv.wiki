# System — full usage

Every System menu item, each with complete usage instructions drawn from the firmware itself. Back to the [menu reference index](menu).

## 00 · About — System: how to use each item

Files, clock, display, themes, screensavers and settings — all persisted to NVS.

Every tool below carries its full description from the firmware’s own help, the hotkeys it reads, its implementation notes, related items and its source file. Generated from [`src/menu.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/menu.cpp), so it matches the build. **12 items.**

**Authorized use only**

Use Poseidon only on equipment you own, or where you have written permission to test. Transmit rules differ by country (FCC, Ofcom, ETSI and others): check what is legal where you are before you transmit. Captured data can hold personal information, so handle it lawfully. If you are unsure whether a use is allowed, treat it as not allowed. Full text: [Legal](https://wilcox101-maker.github.io/poseidon_adv/legal.html) · [Safety and legal use](safety).

## 01 · System — 12 items

Breadcrumb: **System**. Mnemonic keys are on the left of each card.

### Files

**Key** `f` · *System*

SD card browser.

Simple SD card tree view. ENTER opens a directory, D deletes the selected file, ` goes up one level.

**Related:** [Clock](menu-system#clock) · [Settings](menu-system#settings) · [Heap](menu-system#heap) · [Theme](menu-system#theme) · [Display](menu-system#display) · [Ambient](menu-system#ambient) · [Layout](menu-system#layout) · [Screensaver](menu-system#screensaver) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/system_tools.cpp"><code>src/features/system_tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">system_tools — saved WiFi connect, file browser, clock, settings.</pre></details>

Source: [`src/features/system_tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/system_tools.cpp) · `feat_file_browser()`

### Clock

**Key** `c` · *System*

Uptime / GPS clock.

Big uptime display. Will show GPS time when the LoRa-GNSS HAT is attached and has a fix.

**Related:** [Files](menu-system#files) · [Settings](menu-system#settings) · [Heap](menu-system#heap) · [Theme](menu-system#theme) · [Display](menu-system#display) · [Ambient](menu-system#ambient) · [Layout](menu-system#layout) · [Screensaver](menu-system#screensaver) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/system_tools.cpp"><code>src/features/system_tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">system_tools — saved WiFi connect, file browser, clock, settings.</pre></details>

Source: [`src/features/system_tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/system_tools.cpp) · `feat_clock()`

### Settings

**Key** `s` · *System*

Config + preferences.

Saved WiFi management, clear creds log, format prefs, reboot.

**Related:** [Files](menu-system#files) · [Clock](menu-system#clock) · [Heap](menu-system#heap) · [Theme](menu-system#theme) · [Display](menu-system#display) · [Ambient](menu-system#ambient) · [Layout](menu-system#layout) · [Screensaver](menu-system#screensaver) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/system_tools.cpp"><code>src/features/system_tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">system_tools — saved WiFi connect, file browser, clock, settings.</pre></details>

Source: [`src/features/system_tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/system_tools.cpp) · `feat_settings()`

### Heap

**Key** `h` · *System*

Live internal-heap census.

Internal-heap free, largest contiguous block, and lifetime low-water mark. R reclaims recoverable caches (frees the ARGUS sprite etc.). The same numbers the portal and rf\_preflight log to serial.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Files](menu-system#files) · [Clock](menu-system#clock) · [Settings](menu-system#settings) · [Theme](menu-system#theme) · [Display](menu-system#display) · [Ambient](menu-system#ambient) · [Layout](menu-system#layout) · [Screensaver](menu-system#screensaver) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/system_tools.cpp"><code>src/features/system_tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">system_tools — saved WiFi connect, file browser, clock, settings.</pre></details>

Source: [`src/features/system_tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/system_tools.cpp) · `feat_heap_census()`

### Theme

**Key** `t` · *System*

11 palettes / live preview.

POSEIDON Deepwater is navy, ice-white and cyan. Ten alternate palettes include MATRIX, E-INK and SYNTHWAVE. Browse to preview, ENTER to save, Back to restore the original. Theme IDs and saved choices are preserved.

**Related:** [Files](menu-system#files) · [Clock](menu-system#clock) · [Settings](menu-system#settings) · [Heap](menu-system#heap) · [Display](menu-system#display) · [Ambient](menu-system#ambient) · [Layout](menu-system#layout) · [Screensaver](menu-system#screensaver) …

Source: [`src/features/theme_picker.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/theme_picker.cpp) · `feat_theme_picker()`

### Display

**Key** `d` · *System*

Motion / large text / ambient.

M toggles reduced motion, B enlarges menu labels, scan results, help and notifications, A toggles ambient decoration. Reduced motion pauses ambient and decorative effects. It does not stop live measurements. Ctrl+/ pages long shortcut footers.

**Hotkeys:** `A` `B` `M` — what each does is in the description above; `?` on the item shows the same help on-device.

**Related:** [Files](menu-system#files) · [Clock](menu-system#clock) · [Settings](menu-system#settings) · [Heap](menu-system#heap) · [Theme](menu-system#theme) · [Ambient](menu-system#ambient) · [Layout](menu-system#layout) · [Screensaver](menu-system#screensaver) …

Source: [`src/ui_components.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/ui_components.cpp) · `feat_ui_preferences()`

### Ambient

**Key** `b` · *System*

Live ambient motion preview.

Live preview of the active theme's ambient: POSEIDON paints TRON grid + cyan/magenta motes + magenta L-path packet, MATRIX runs souped-up phosphor rain, E-INK is intentionally clean. [A] toggles the NVS-backed enable flag globally if you ever want it off.

**Related:** [Files](menu-system#files) · [Clock](menu-system#clock) · [Settings](menu-system#settings) · [Heap](menu-system#heap) · [Theme](menu-system#theme) · [Display](menu-system#display) · [Layout](menu-system#layout) · [Screensaver](menu-system#screensaver) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/system_tools.cpp"><code>src/features/system_tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">system_tools — saved WiFi connect, file browser, clock, settings.</pre></details>

Source: [`src/features/system_tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/system_tools.cpp) · `feat_ambient_preview()`

### Layout

**Key** `l` · *System*

Terminal / Carousel toggle.

TERMINAL is a compact six-row list with a selected-item description. CAROUSEL shows one large domain icon, label, description and hotkey. Both retain instant letter shortcuts, ENTER, Back and scrollable help. The layout choice persists to NVS.

**Related:** [Files](menu-system#files) · [Clock](menu-system#clock) · [Settings](menu-system#settings) · [Heap](menu-system#heap) · [Theme](menu-system#theme) · [Display](menu-system#display) · [Ambient](menu-system#ambient) · [Screensaver](menu-system#screensaver) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/system_tools.cpp"><code>src/features/system_tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">system_tools — saved WiFi connect, file browser, clock, settings.</pre></details>

Source: [`src/features/system_tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/system_tools.cpp) · `feat_menu_style_toggle()`

### Screensaver

**Key** `v` · *System*

Toggle 2-min idle takeover.

Flip the screensaver on/off. After 2 minutes of no input, takes over the screen with a painter from the pool. Any key wakes it.

**Related:** [Files](menu-system#files) · [Clock](menu-system#clock) · [Settings](menu-system#settings) · [Heap](menu-system#heap) · [Theme](menu-system#theme) · [Display](menu-system#display) · [Ambient](menu-system#ambient) · [Layout](menu-system#layout) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/system_tools.cpp"><code>src/features/system_tools.cpp</code></a>. <span class="dim">(this source file backs several tools)</span></p><pre class="hdr">system_tools — saved WiFi connect, file browser, clock, settings.</pre></details>

Source: [`src/features/system_tools.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/system_tools.cpp) · `feat_screensaver_toggle()`

### Saver Pick

**Key** `p` · *System*

Choose specific screensaver / shuffle.

Pool of 10 theme-tinting screensavers: WARDRIVE cinema, MATRIX rain, BREATHING wordmark, DEEP SCAN sonar, PORT SCAN visualizer, HEX CASCADE with decoded reveals, TERMINAL CRACK fake hashcat, NEURAL ARC pulsing mesh, GLITCH BSOD chromatic flashes, TIDE WAVES drift. SHUFFLE = random rotation excluding the last-shown one. P key in the picker previews the currently-highlighted painter; ENTER commits to NVS.

**Hotkeys:** `P` — what each does is in the description above; `?` on the item shows the same help on-device.

**Related:** [Files](menu-system#files) · [Clock](menu-system#clock) · [Settings](menu-system#settings) · [Heap](menu-system#heap) · [Theme](menu-system#theme) · [Display](menu-system#display) · [Ambient](menu-system#ambient) · [Layout](menu-system#layout) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/screensaver_picker.cpp"><code>src/features/screensaver_picker.cpp</code></a>.</p><pre class="hdr">screensaver_picker.cpp — pick a specific screensaver or shuffle mode.

Lists "SHUFFLE" (random rotation, exclude-last) plus every painter in
the pool. ENTER commits to NVS, P previews the selected painter (no
commit), ESC backs out without saving.</pre></details>

Source: [`src/features/screensaver_picker.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/screensaver_picker.cpp) · `feat_screensaver_picker()`

### Sound

**Key** `n` · *System*

Speaker volume + mute + SFX test.

Adjust SFX volume 0-10, toggle global mute. Every menu click, deauth, handshake capture, and splash boot sequence has a tone. Settings persist to NVS.

**Hotkeys:** `+` `-` `=` `_` `M` `P` `T` — what each does is in the description above; `?` on the item shows the same help on-device.

**Authorized use:** transmits or targets a device — own equipment or written permission only. [Safety and legal use](safety).

**Related:** [Files](menu-system#files) · [Clock](menu-system#clock) · [Settings](menu-system#settings) · [Heap](menu-system#heap) · [Theme](menu-system#theme) · [Display](menu-system#display) · [Ambient](menu-system#ambient) · [Layout](menu-system#layout) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/sfx_settings.cpp"><code>src/features/sfx_settings.cpp</code></a>.</p><pre class="hdr">sfx_settings — volume + mute UI.

Under System → Sound. `+`/`-` adjusts volume, `m` toggles mute.
Both persist to NVS immediately.</pre></details>

Source: [`src/features/sfx_settings.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/sfx_settings.cpp) · `feat_sfx_settings()`

### About

**Key** `a` · *System*

Build info.

Version, tagline, repo URL.

**Related:** [Files](menu-system#files) · [Clock](menu-system#clock) · [Settings](menu-system#settings) · [Heap](menu-system#heap) · [Theme](menu-system#theme) · [Display](menu-system#display) · [Ambient](menu-system#ambient) · [Layout](menu-system#layout) …

<details><summary>implementation notes</summary><p class="dim">From the handler header in <a href="https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/stubs.cpp"><code>src/features/stubs.cpp</code></a>.</p><pre class="hdr">stubs.cpp — only the About screen now. Everything else is implemented.</pre></details>

Source: [`src/features/stubs.cpp`](https://github.com/wilcox101-maker/poseidon_adv/blob/master/src/features/stubs.cpp) · `feat_about()`

Keep reading
