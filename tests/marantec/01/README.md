# Marantec, 868.35 MHz

Flipper Zero transmission with a made-up code, recorded with an RTL-SDR at 868.35 MHz, 1024 kHz.
Nothing was received at 250 kHz.

The signal is clipped (RSSI +1.3 dB): with the Flipper about 3 m away there was no gain setting
between nothing received and a clipped signal.

The Flipper's OOK carrier at 868 MHz moves by about 15 kHz between pulses, so the pulse detector
can take this sample as FSK when FSK decoders are enabled. It decodes with the default decoders,
`protocol` selects only the Marantec decoder to keep the test independent of that.

| File | Key | id | button |
|---|---|---|---|
| `button_1_868.35M_1024k.cu8` | `1305A3C118697` | 5A3C186 | 1 |
