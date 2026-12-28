# Schrader AG6SP4 TPMS sensor

GM 13598773 (Schrader AG6SP4-F, FCC ID MRXAG6SP4), 433.92 MHz, decodes as `Schrader-EG53MA4`.

It sends the same data as the EG53MA4 with a shorter sync, 113 bits instead of 120, for example
`{113}000000004c9000314c1a1c0053e28`.

See merbanan/rtl_433#3708 for the discussion and the complete recordings.
