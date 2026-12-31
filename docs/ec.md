# EC / fan control

The embedded controller (EC) drives the fan and exposes temperature/charge.
Two layers: a **kernel hwmon driver** (`asus_zenbook_a14_ec`) and a **HID
hotkey driver** (`hid_asus_ec`).

## Findings

- EC is at I2C **`0x5b`** on adapter 4 (Geni-I2C). There is **no `0x76`** chip
  on the UX3407RA (that's the QA/X1P variant — a separate fan chip).
- Fan PWM is at EC register `(0x01, 0x0a)`, mode at `(0x01, 0x02)`, tach at
  `(0x01, 0x07)`, temp at `(0x01, 0x08)`.
- PWM is linear: `pwm_value = 4 × set_speed` (80→0x50, 120→0x78, 160→0xa0,
  200→0xc8, 240→0xf0). Below 80 the fan doesn't actually slow (EC floors it).
- Fan tach ≈ 1408 RPM at pwm 81 (auto).

## Kernel driver (`asus_zenbook_a14_ec`)

Exposes hwmon: `fan1_input` (RPM), `pwm1`, `pwm1_enable`, `temp1_input`.

```sh
# build + load
make && make load          # insmod asus_zenbook_a14_ec.ko
# verify
sensors | grep -A2 asus_zenbook
#   fan: 1408 RPM   ec: +41.0°C
```

Suspend/resume hook: `fan_set_suspend` (defined; had an unused-function warning
during bring-up).

## HID hotkeys (`hid_asus_ec`)

The EC keyboard is `hid-over-i2c 0B05:4543` (feature reports 0x06 / 0x5a). The
keyboard backlight feature-report probing (byte sweeps) did **not** find a
working command to control the backlight — flagged to Alex Vinarskis for a
possible known method.

## Collaboration

- **serdeliuk** is writing the upstream `asus-hamoa-ec` driver (split in two).
- Our temp/fan/power-profile work to be folded in, credited
  `Co-developed-by: Sombre-Osmoze` + `Signed-off-by`.
- Protocol credit: **icecream95** (Alyssa Rosenzweig) — `x1e-ec-tool` + udev-hid-bpf.

## Battery read

Battery charge is readable from the EC at `ec_battery`; KDE reads the same value
via `qcom-battmgr-bat`. The EC's `energy_now`/`energy_full` disagree slightly
with the `qcom-battmgr` numbers (EC reports 75 % vs 100 % at one point) — the
`qcom-battmgr` `power_supply` class is the authoritative one for KDE.
