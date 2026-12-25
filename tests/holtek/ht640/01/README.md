# Holtek HT640 samples

Flipper Zero transmissions (Holtek HT640 protocol) with made-up codes, recorded with an RTL-SDR
at 433.92 MHz, 250 kHz, RSSI about -12 dB, SNR 20-24 dB. Four repeats per file.
`protocol` selects the flex conf (`conf/Holtek-HT640.conf`).

Pins: 0 low, 1 high, Z floating. The button value is a bit mask, AD10 is 0x80 and AD17 is 0x01.

| File | A0-A9 | AD10-AD17 | id | button |
|---|---|---|---|---|
| `ht640_b1_on_433.92M_250k.cu8` | `01Z10Z01Z1` | `ZZZZZZ1Z` | `3b23b` | `02` (AD16) |
| `ht640_b4_on_433.92M_250k.cu8` | `Z1100ZZ01Z` | `1ZZZZZZZ` | `bc28e` | `80` (AD10) |
