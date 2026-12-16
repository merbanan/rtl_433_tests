# Davis Vantage Pro 1 (VP1) ISS weather station

Original Davis Vantage Pro 1 Integrated Sensor Suite (ISS), OOK, no frequency hopping, 916.45 MHz
(US band; recorded with `-f 916.45M`). Decoder: `davis_vp1.c`, protocol 402.

- Product page (discontinued model, no longer on the manufacturer's site): https://www.universal-radio.com/catalog/wx/0276.html
- Protocol notes and the full reverse-engineering record: https://github.com/merbanan/rtl_433/issues/3744

One 6-byte packet is sent every 2.5 s, each byte as an 8N1 UART frame at 210 us/bit (OOK PCM).
Each captured file below contains exactly one packet, a different message type each:

| File | Sample rate | msg_type | Content |
|---|---|---|---|
| g001_916.45M_1000k | 1000k | 0x15 (21) | rain-tip timer -> rain rate |
| g002_916.45M_2400k | 2400k | 0x1C (28) | unknown (value byte always 8) |
| g003_916.45M_2400k | 2400k | 0x19 (25) | wind gust |
| g004_916.45M_2400k | 2400k | 0x1E (30) | rain click counter |
| g005_916.45M_2400k | 2400k | 0x14 (20) | UV (no sensor fitted, raw 0xFF) |
| g006_916.45M_2400k | 2400k | 0x18 (24) | temperature (69.9 F) |
| g007_916.45M_2400k | 2400k | 0x1A (26) | humidity (51 %) |
| g008_916.45M_2400k | 2400k | 0x16 (22) | solar radiation (0 W/m2, night) |

g007 and g008 are 70 ms cuts around one packet of a longer 2.4 Msps recording.
Wind was calm and the direction constant (355.8 degrees) in all captures, so wind_avg_mi_h is 0 here.

Recorded with an RTL-SDR, e.g. `rtl_sdr -f 916.45M -s 2400000 -g 40 file.cu8`.

The expected `.json` files are the decoder output (`rtl_433 -r file.cu8 -F json`). All values were also
checked against an independent Python implementation of the conversions (about 969k packets recorded
over a month, and the Nov 2026 continuous captures) and against the earlier flex decoder
`n=davis_pro1,m=OOK_PCM,s=210,l=210,r=2000,bits>=60,invert,decode_uart=8n1`.

