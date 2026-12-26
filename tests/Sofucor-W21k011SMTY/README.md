# Sofucor W21k011SMTY

20" outdoor fan with light, the recordings are from its remote control.
From https://github.com/merbanan/rtl_433/pull/3895, which has recordings of all buttons.
Decoded by `conf/Sofucor-W21k011SMTY.conf` in rtl_433.

433.92 MHz, OOK PPM in the NEC format, each button press sends the message 4 times:

- 9 ms pulse and 4.5 ms gap as header
- 16 bit address `b62d`, probably the ID of the remote
- 8 bit button code
- 8 bit inverted button code

| Recording | Buttons |
| --- | --- |
| g037 | ALL-OFF |
| g040 | FAN-1, FAN-2 |
| g048 | 8-HR |
| g051 | BRIGHTNESS |

`codes_test.txt` has one message for each of the 16 buttons.
