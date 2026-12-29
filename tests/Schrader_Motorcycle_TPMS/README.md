# Schrader Motorcycle TPMS sensor

Schrader RDC3 (PN 3142M / 29074, FCC ID MRXRDC3), 433.92 MHz, decodes as `Schrader-Motorcycle`.

Recordings and codes by @MrPickle007 from https://github.com/merbanan/rtl_433/issues/3512.
The ID 5276367 is printed on the packaging of the sensor.

The first 6 bits after the preamble are not constant, three of the codes have `111011` and one has `111101`.

The sensor sends a burst of 8 messages, 100 to 190 ms apart. The files are the original recordings, only renamed:

- `1.5bar_12C_433.92M_1000k.cu8`: about 1.5 bar and 12 C, decodes as 155.5 kPa and 12 C
- `2bar_12C_433.92M_1000k.cu8`: about 2 bar and 12 C, decodes as 199 kPa and 12 C
