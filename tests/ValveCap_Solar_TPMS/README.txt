Generic solar TPMS with external valve-cap sensors (unbranded kit: solar/USB LCD monitor + 4 caps).
433.92 MHz OOK Manchester, half-bit ~110 us, scrambled 64-bit frame sent twice ~2 ms apart.
Decoder: tpms_valvecap_solar (disabled by default, see "protocol").

Recorded on a 2018 Citroen Jumper with an RTL-SDR at 1024 kS/s, autumn 2026, about 10 C.
Ground truth from the kit's own monitor (it rounds to 0.1 bar):

gfile001  front left    4.15 bar (monitor 4.2)
gfile002  rear right    4.45 bar (monitor 4.5)
gfile003  front right   4.10 bar (monitor 4.2)
gfile004  rear left     4.55 bar (monitor 4.6)
gfile005  rear right    pressure-change event (flags 0x68) after refitting the cap
gfile006  front right   cap removed (flags 0x78, no pressure)
