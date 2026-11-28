# Baldr HCS706 Pool Thermometer

BaldrTherm HCS706 floating pool thermometer — 433.92 MHz OOK, solar
panel + LCD, 3xAAA, normally paired with a HomGar hub. Decoder:
`baldr_hcs706.c` (rtl_433 PR #3802, issue #3333). Same protocol family
as Baldr HCS528ARF, but a 14-byte frame instead of 11.

## Samples

Three captures from one controlled ice-water cooldown session,
2026-11-15 17:35-17:48 PT, all from the same unit (id `0x5600c80c`,
battery_ok=1):

| file | water temp | frame (reflected, 14 bytes) |
|---|---|---|
| `baldr_hcs706_room_temp_74.5F_433.92M_250k.ook` | 74.5 F / 23.6 C | `55 0c c8 00 56 81 00 10 4f 01 0b e9 02 01` |
| `baldr_hcs706_mid_cooldown_57.9F_433.92M_250k.ook` | 57.9 F / 14.4 C | `55 0c c8 00 56 89 00 10 4f 01 0b 43 02 63` |
| `baldr_hcs706_cold_45.7F_433.92M_250k.ook` | 45.7 F / 7.6 C | `55 0c c8 00 56 89 00 10 4f 01 0b c9 01 e8` |

Each `.json` next to a sample is the exact `rtl_433 -F json` output
for that file (verified with a local build of the PR branch — every
sample decodes exactly once). Note the JSON `id` is decimal
(`1442891788` = `0x5600c80c`).

## Capture setup

No RTL-SDR was available, so these are pulse captures, not `.cu8`:
an ESP32 + CC1101 (RadioLib, rtl_433_ESP OOK register recipe) recorded
GDO0 edge timings in microseconds, converted to rtl_433 `.ook` pulse
format (mark/gap pairs, timescale 1 us). Each file is one full
transmission: the same 228-cell Manchester frame repeated 10x.

## Protocol (after Manchester decode, invert, reflect)

- PCM ~305 us, Manchester (GE Thomas: 10->1, 01->0); drop the first
  2 bits, remaining 112 bits = 14 bytes; reflect (bit-reverse) each byte
- Byte 0: sync `0x55`
- Bytes 1-4: device ID, little-endian
- Bytes 5-10: flags/fixed (byte 5 in {0x81, 0x88, 0x89}, byte 8 = 0x4f,
  byte 9 = 0x01, byte 10 = 0x0b); byte 5 bit 0x02 = low-battery flag
- Bytes 11-12: temperature, 12-bit little-endian
  (byte 11 = low 8 bits, low nibble of byte 12 = high 4 bits);
  value = temperature in F x 10
- Byte 13: checksum = sum of bytes 1-12, mod 256

## Validation

Decodes were checked against the vendor (HomGar) cloud readings
during the cooldown: 7 of 7 packets matched exactly, checksum valid
on all of them. The decoder is also running live in OpenMQTTGateway
(rtl_433_ESP) feeding Home Assistant locally, no cloud involved.

## Verify

```
rtl_433 -R 361 -F json -r baldr_hcs706_room_temp_74.5F_433.92M_250k.ook
```

(361 is the decoder number in the PR branch; use the Baldr HCS706
decoder in your build.)
