# Watts Clever EW4500 (Hideki WAC22) Optical Energy Meter Reader

![Watts Clever EW4500 Display Unit, Power Transmitter, and Optical LED Sensor](ew4500_front.jpg)

433.92 MHz (measured ~433.85 MHz) optical pulse reader for electricity meters
with flashing LED pulse outputs. Direct protocol sibling of the Norgo NGE101
(`norgo.c`), adding a 16-bit BCD transmitter ID and a nibble-stream whitening
layer keyed by the XOR checksum byte.

## Signal Summary

- **Modulation:** Inverted OOK Differential Manchester Coding (`OOK_PULSE_DMC`),
  `short_width = 488 us`, `long_width = 976 us`, `reset_limit = 2500 us`
  (32.768 kHz crystal).
- **Framing:** 8-bit sync byte `0xFA` (after `bitbuffer_invert()`) followed by
  a 56-bit (7-byte) or 72-bit (9-byte) payload protected by CRC-8
  (`poly = 0x07`, `init = 0x00`).
- **Cadence:** Alternating 2-frame bursts every `31 - 2 * channel` seconds
  (29 s on CH 1, 21 s on CH 5):
  - **Burst A:** 72-bit cumulative `impulses` + `battery_ok` frame followed
    ~178 ms later by a 56-bit instantaneous `gap` frame.
  - **Burst B:** Two identical 56-bit `gap` frames ~163 ms apart (deduplicated
    to a single output record by the decoder).

## Samples

- `burst_a_433.92M_1000k.cu8` — Burst A capture (`id = 1063`, `channel = 1`,
  `impulses = 52602468`, `battery_ok = 1`, `gap = 0`, 1000k sample rate).
- `burst_b_433.92M_1000k.cu8` — Burst B capture (`id = 1063`, `channel = 1`,
  `gap = 0`, verifying deduplication of the repeated 56-bit frame).
- `low_battery_1kw_433.92M_250k.cu8` — Burst A capture at 2.40 V low battery
  and ~1.000 kW load (`id = 5999`, `channel = 1`, `impulses = 52647761`,
  `battery_ok = 0`, `gap = 3687`, 250k sample rate).
- `ch3_3600w_433.92M_250k.cu8` — Burst A capture on channel 3 at 3.00 V and
  3.600 kW load (`id = 5999`, `channel = 3`, `impulses = 52647826`,
  `battery_ok = 1`, `gap = 1024`, 250k sample rate).

These `.ook` files are made from received codes, with each frame as its own package like on air:

- `g005` — ID 1063, two equal `gap` frames per burst at 14 power steps from
  0 W (`gap = 0`) to 69.55 kW (`gap = 53`).
- `g006`, `g007` — IDs 7844 and 5784 at 0 W.
- `g008` — no output: a frame sent after a reset, with a valid CRC-8, and two frames with a wrong CRC-8.
- `g009` — ID 1063, channels 1 to 5, `impulses` and `gap` frame per burst.
  Channels 2 and 5 give no output, as more than one ID fits a single burst. The
  decoder needs the next burst then.
- `g010` — ID 7844 at 2.43 V (`battery_ok = 0`) and 3.00 V (`battery_ok = 1`).
- `g011` — IDs 1096, 5784 and 9367.

## Converting `gap` and `impulses` to kW and kWh

Because meter pulse constants (`imp_per_kwh`) vary by electricity meter
(commonly `1000`, `800`, `1600`, or `3200 imp/kWh`), the decoder reports the
native `gap` (in `1/1024 s` ticks) and `impulses` counts:

- `power_kW = 3686400.0 / (imp_per_kwh * gap)` (`0` when `gap == 0`)
- `energy_kWh = impulses / imp_per_kwh`

For a `1000 imp/kWh` meter:
- `power_kW = 3686.4 / gap` (e.g. `gap = 1024` -> `3.600 kW`, `gap = 2048` -> `1.800 kW`)
- `energy_kWh = impulses / 1000.0` (e.g. `impulses = 52602468` -> `52602.468 kWh`)
