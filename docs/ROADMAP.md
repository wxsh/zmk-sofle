# Roadmap: ZMK features not yet ported

These are things the ZMK config (branch `Dongle`) had that the RMK port doesn't have yet. Rough order
is by impact. "ZMK reference" points at files on the `Dongle` branch.

## Hardware support

### Dongle screen brightness keys
- The screen is ported (`dongle/src/screen.rs`): fixed 80% brightness, off after 300s without a key
  press.
- ZMK also configured brightness keycodes (115/114, 5% steps, 10–80%), but no key in the keymap sent
  them. Porting them would need a keymap key (e.g. a `user!` key) that `ScreenController` reacts to.
- The shield's APDS9960 ambient light sensor was disabled in ZMK and isn't used.

ZMK reference: `config/eyelash_sofle.conf` (`CONFIG_DONGLE_SCREEN_*`), and the shield in
`janpfischer/zmk-dongle-screen` 0.1.0 (`boards/shields/dongle_screen/`).

### RGB underglow (won't port)
- 7 WS2812 LEDs, data on P1.12 through SPI3 (GRB order), powered through EXT_POWER (P0.13).
- It was never in use, so P0.13 (EXT_POWER) stays held low on purpose, which keeps the LEDs unpowered.

ZMK reference: `boards/arm/eyelash_sofle/eyelash_sofle.dtsi` (`led_strip`), `config/eyelash_sofle.conf`.

### Backlight (won't port)
- PWM backlight on P1.13 (PWM0, 1ms period). ZMK turned it on at boot at 100% and never idled it off.
- It was never in use, so P1.13 stays held low on purpose (also saves battery on the halves).

### Battery level smoothing
- The halves report battery from a single VDDH reading every 30s with no averaging, mapped linearly from
  3.6–4.2V to 0–100% (rmk's `BatteryProcessor`, about 6mV per percent). Ordinary ADC noise and radio-load
  dips of ~25mV make the dongle's display jump between values (e.g. 73% and 77%).
- Fix: average several readings on the halves (or the dongle) before reporting, and/or only report changes
  larger than a few percent. Cosmetic: the swing is far above brown-out voltage.
- Plan: [battery-smoothing.md](battery-smoothing.md) (smooth the raw ADC readings on the halves).

## Keymap behaviour

### `hold-while-undecided` on thumb hold-taps (won't port)
- ZMK activated the layer immediately while the hold-tap was undecided. RMK has no equivalent.
- With hold-preferred (`MorseMode::HoldOnOtherPress`), any other key press or encoder turn resolves the
  thumb as hold first, and RMK then looks the new key up on the new layer, so nothing types differently.
- The only difference is in the first 150ms of a thumb held on its own: the screen's layer box changes
  when the tapping term ends instead of at once. Porting it would mean patching both `rmk-types` (a profile
  flag) and `rmk`'s morse handling, and it would flash the layer box on every Delete/Backspace tap.
- The rest of `my_mt` is ported: hold-preferred, 150ms tapping term, 150ms quick-tap.

### Soft off
ZMK's `&soft_off` on ADJUST has no RMK equivalent; the key is currently `XXXXXXX`.

### Clear all BT bonds
- ZMK's `BT_CLR_ALL` has no RMK equivalent. That slot is now `CLR_PEER` (forget both halves).
- To clear a profile, hold its `BT0`–`BT4` key for 5s.

### Bootloader/reset on the halves
- ZMK runs `&bootloader`/`&sys_reset` on the half where the key is pressed.
- In RMK these actions only reach the central, which is now the dongle. Both halves need the reset
  button.

### Mouse key and scroll tuning
ZMK's settings:
- Move: 1200 px/s, scaled 2x, linear acceleration over 500ms, 16ms trigger period.
- Scroll: value 25, scaled 2x.
- The encoder scrolled with a 100ms tap.

The RMK values in `dongle/src/main.rs` are approximations and need tuning on hardware.

## Tooling

### Settings reset firmware
ZMK built `settings_reset` UF2s for each board to clear bonds/settings. The RMK port has no
equivalent build.
