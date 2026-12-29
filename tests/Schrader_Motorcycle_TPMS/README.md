# Schrader Motorcycle TPMS sensor

Schrader RDC3 (PN 3142M / 29074, FCC ID MRXRDC3), 433.92 MHz, decodes as `Schrader-Motorcycle`.

Codes from https://github.com/merbanan/rtl_433/issues/3512, there are recordings in the issue too.
The ID 5276367 is printed on the packaging of the sensor.

The first 6 bits after the preamble are not constant, three of the codes have `111011` and one has `111101`.
