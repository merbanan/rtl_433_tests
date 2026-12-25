# Kingspan/Watchman Plus (Niveau) oil tank monitor

See https://github.com/merbanan/rtl_433/issues/2133, https://github.com/merbanan/rtl_433/issues/3604
and https://groups.google.com/g/rtl_433/c/VJSPl7h0848
Manual: https://www.commercialfuelsolutions.co.uk/downloads/manuals/oil_watchman.pdf

An older (~2004) probe sensor, not the ultrasonic Watchman Sonic. The display shows
0 to 9 or F (full). The protocol is described in `src/devices/watchman_plus.c`.

- `01/`: a recording, the ID matches the serial number 007353167 of the sensor
- `codes_test.txt`: messages of 4 sensors. The serial numbers 05073745, 05404105 and 05757061
  match the decoded ID.

Other recordings in these threads are cut off before the end of the message, use
`-w` and not `-S` for recordings, a message is 2.4 seconds long.
