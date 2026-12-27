# Renault Sandero Stepway remote key fob

2-button remote key fob, 433.92 MHz, FSK with Manchester coding.
Decoded by protocol 433, "Renault remote key fob", in rtl_433.

Each button press sends a wake-up signal of 41 ms, the message three times, and two shorter messages that are not decoded.
The message has the ID, the button, the number of the repeat, a counter, a rolling code of 32 bits, and an XOR checksum. The rolling code is not decrypted.

| Recording | Button | Counter |
| --- | --- | --- |
| renault_lock_01 | Lock | 265 |
| renault_lock_02 | Lock | 266 |
| renault_unlock_01 | Unlock | 267 |
| renault_unlock_02 | Unlock | 268 |
