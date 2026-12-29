# Wireless M-Bus Mode N, 169 MHz

Recordings by mattiad83 in
https://github.com/wmbusmeters/wmbusmeters/issues/447

| Channel | Frequency | Bit rate |
|---------|-----------|----------|
| a | 169.40625 MHz | 4.8 kbps |
| c | 169.43125 MHz | 2.4 kbps |
| d | 169.44375 MHz | 2.4 kbps |
| e | 169.45625 MHz | 4.8 kbps |

- FSK with a deviation of about 2.1 kHz, NRZ, not whitened
- Preamble `5555`, sync word `f672` (format B), then the length and the frame
- All frames here are format B, there is no recording of format A (sync word `f68d`) yet

## Samples

- `01`: recordings of channel c
- `codes_2400`: frames at 2.4 kbps, use `-R 107`
- `codes_4800`: frames at 4.8 kbps, use `-R 435`

The codes are all frames with a valid CRC in the recordings, also the ones that
rtl_433 can't demodulate yet.
