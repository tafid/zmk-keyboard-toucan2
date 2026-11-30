# ZMK config for beekeeb Toucan2 — `alt-base` branch

A fork of [beekeeb/zmk-keyboard-toucan2](https://github.com/beekeeb/zmk-keyboard-toucan2) with a custom layout: habits carried over from a Dilemma (QMK/Vial), plus techniques from [urob/zmk-config](https://github.com/urob/zmk-config) and [Pascal Getreuer's symbol layer](https://getreuer.info/posts/keyboards/symbol-layer/index.html).

![keymap](keymap-drawer/toucan.svg)

The diagram is redrawn automatically on every push (see [Build](#build)).

## Layers

| # | Layer | Activation | Contents |
|---|-------|------------|----------|
| 0 | BASE | always on | QWERTY, home row mods, outer columns `` ` `` Shift Ctrl / `[` `'` `]` |
| 1 | NAV | hold Space | shifted digits `! @ # $ % ^ & * ( )` on the top row (digits are on NUM), Super+6…1 (Hyprland workspaces, 6 on the outer key, 1 next to the inner column) on the left bottom row, Studio unlock top-left, arrows, Home/PgDn/PgUp/End, PrtSc, ScrLk, Ins, Pause; plain GUI/Alt/Shift/Ctrl on the left home row (instant, for Ctrl/Shift+arrows) |
| 2 | NUM | hold Bspc, Numword | numpad on the right half; Bspc on the `[` key |
| 3 | ADJ | Space + Bspc together (tri-layer NAV + NUM) | F1–F12, volume |
| 4 | MOU | touching the trackpad | mouse clicks on the thumbs |
| 5 | SYM | hold Del | Getreuer's symbol layer (most symbols are also on combos) |
| 6–7 | extra_2/3 | — | reserved for ZMK Studio |

Thumbs: `Esc  Space/NAV  Tab/GUI | Enter  Bspc/NUM  Del/SYM`. Tab, Esc, Space, Enter, Bspc and Del live on the thumbs only.

## What's used and why

### Home row mods — "timeless" (urob)
GUI/Alt/Shift/Ctrl on `A S D F`, mirrored on `J K L ;`. Whether a key is a letter or a modifier is decided by the next key press rather than by a timer:
- `require-prior-idle-ms = 150` — a key pressed right after another key is always a letter (no misfires during fast typing);
- `flavor = "balanced"` — if another key is pressed and released while the HRM is held, it's a modifier, no need to wait for the timer;
- positional hold-tap + `hold-trigger-on-release` — the modifier only triggers when the next key is on the other hand or a thumb; several mods on one hand still combine;
- `tapping-term-ms = 280` — fallback timer: for mod + letter on the same hand, hold the mod for ~0.3 s.

A "classic" fallback (`&mt`, `tap-preferred`, 220 ms) is built from the same commit — see [Build](#build).

### Getreuer's symbol layer (SYM)
Symbols are grouped (comparisons `! < > =`, arithmetic `- + / *`, brackets), and common pairs are finger rolls: `!=`, `<=`, `+=`, `/*`, `->`, `=>`, `()`. Differences from the original: `→` is replaced with `\`; the right edge has `Ctrl+Bspc` (delete word) and `?`.

### Combos
| Keys | Result | Layers |
|------|--------|--------|
| E + R | `-` | BASE |
| U + I | `_` | BASE |
| C + V | Leader | BASE |
| . + / | Numword | BASE |
| Q + W | Smart-mouse | BASE |

Symbol combos from [urob/zmk-config](https://github.com/urob/zmk-config) (`config/combos.dtsi`), mapped to QWERTY positions.
Vertical (same finger, 30 ms, only after 50 ms idle; BASE only — urob also has them on NAV/NUM because he has no symbol layer):

| Left | | Right | |
|------|---|-------|---|
| W+S | `@` | Y+H | `^` |
| E+D | `#` | U+J | `+` |
| R+F | `$` | I+K | `*` |
| T+G | `%` | O+L | `&` |
| S+X | `` ` `` | H+N | `_` |
| D+C | `\` | J+M | `-` |
| F+V | `=` | K+, | `/` |
| G+B | `~` | L+. | `\|` |

Horizontal (18 ms, only after 150 ms idle): J+K `(` and K+L `)` on BASE (with Shift: `<` `>`; held, they act as the two home-row mods), M+, `[` and ,+. `]` on BASE; on NAV the same pairs give `<` `>` `{` `}`.

### Leader key — [urob/zmk-leader-key](https://github.com/urob/zmk-leader-key) module
C+V, then a letter sequence:

| Sequence | Action |
|----------|--------|
| `B A` / `B S` / `B D` / `B F` / `B G` | Bluetooth profile 0–4 |
| `C L E A R` | clear the current BT profile |
| `U S B` / `B L E` | select output |
| `B O O T` | bootloader of the half where the leader was pressed: ADJ (Space + Bspc) + the outer top corner of that half (left corner → left, right corner → right); C+V is the left half |
| `R E S E T` | reset |
| `S T U D` | unlock ZMK Studio |
| `C A P S` | Caps Word |

### Numword — [urob/zmk-auto-layer](https://github.com/urob/zmk-auto-layer) module
.+/ activates the number layer, which turns itself off on the first non-number key (space, Enter, a left-hand letter). Bspc, `.`, `,`, `-`, `+`, `*`, `/` and `=` keep it on.

### Key repeat and other tweaks
- Tap, then immediately hold a thumb key (≤175 ms) to repeat it: Bspc, Space, Del (Esc repeats on a plain hold) (`quick-tap-ms`).
- Two-finger scrolling is inverted (`trackpad_listener` override in the keymap).
- Two broken upstream bindings in ADJ (`&mo TAB`, `&bt LSHFT`) were removed.

## Build

GitHub Actions ([.github/workflows/build.yml](.github/workflows/build.yml)) on every push:
- **build** — firmware: `toucan_left_timeless.uf2`, `toucan_left_classic.uf2`, `toucan_right`, `settings_reset`. The HRM variant is selected with the `-DDTS_EXTRA_CPPFLAGS=-DHRM_TIMELESS` flag in [build.yaml](build.yaml).
- **draw** — [keymap-drawer](https://github.com/caksoylar/keymap-drawer) renders `keymap-drawer/toucan.svg`, commits it to the branch (as a bot) and uploads a `drawings` artifact. Labels: [keymap_drawer.config.yaml](keymap_drawer.config.yaml); geometry: [config/toucan.json](config/toucan.json).

Run `git pull` before making changes (the bot adds a commit with the diagram).

## Flashing
- The layout lives on the **left** half (central) — after keymap changes, flashing the left half is enough.
- Flash the right half (peripheral) only when the ZMK version or the trackpad/right-half hardware settings change.
- Enter the bootloader: double-tap RST or leader `B O O T`, then copy the `.uf2` to the `XIAO-BOOT` drive.
- **Bluetooth "connected" but not typing (reconnects every few seconds):** the pairing keys on the host and the keyboard no longer match (`bluetoothctl info` shows `Paired: no`, `Connected: yes`). Clear both sides: `bluetoothctl remove <addr>` → unplug USB (or leader `B L E`) → leader `B A`, then leader `C L E A R` → `bluetoothctl` `scan on`, `pair`, `trust`, `connect`. While USB is plugged in, ZMK sends keys over USB, not BT. Flashing firmware keeps pairings; only `settings_reset` clears them. There are no BT keys on NAV (accidental profile switches while typing) — use the leader.
- **If a new layer doesn't work after flashing:** ZMK Studio stores the layer order in the keyboard's memory, and it takes precedence over the firmware. Go to https://zmk.studio (Chrome, USB) → unlock → **Restore Stock Settings**. Bluetooth pairings are kept.
- Changes saved in ZMK Studio override the keymap — the source of truth for the layout is [config/toucan.keymap](config/toucan.keymap).

## Files
- **Keymap**: [config/toucan.keymap](config/toucan.keymap)
- **Modules**: [config/west.yml](config/west.yml) (ZMK `v0.3`, `zmk-leader-key v0.3`, `zmk-auto-layer v0.3`)
- **General configs**: [boards/shields/toucan/toucan_left.conf](boards/shields/toucan/toucan_left.conf) and [boards/shields/toucan/toucan_right.conf](boards/shields/toucan/toucan_right.conf)
- **Swipe shortcuts**: the `swipe_button_mapper` node in [boards/shields/toucan/toucan.dtsi](boards/shields/toucan/toucan.dtsi)
- **Trackpad settings**: the `tps43_trackpad` node in [boards/shields/toucan/toucan_right.overlay](boards/shields/toucan/toucan_right.overlay)

---

# Upstream: ZMK config for beekeeb Toucan2 Keyboard

[The beekeeb Toucan2 Keyboard](https://beekeeb.com/introducing-toucan2/) is a wireless split 42-key column‑stagger keyboard that a display and a trackpad, with an aggressive stagger on the pinky columns.

# License

The code in this repo is available under the MIT license.

The included shield nice_view_gem is modified from https://github.com/M165437/nice-view-gem licensed under the MIT License.

The linked trackpad module is based on https://github.com/geeksville/zmk_driver_azoteq

ZMK code snippets are taken from the ZMK documentation under the MIT license.

The embedded font QuinqueFive is designed by GGBotNet, licensed under under the SIL Open Font License, Version 1.1.
