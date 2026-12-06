# Davis Vantage Pro2 ISS, US 915 MHz, transmitter ID 1

Recorded with an SDRplay RSPdx-R2 via SoapySDR, 915.15 MHz center, 2 MS/s,
covering the hop channels at about 914.4, 914.9, 915.4 and 915.9 MHz.
The decoded values were checked against the station console.
This ISS has no UV or solar radiation sensor fitted (those packets read 0x3ff, "no sensor").

| File | Type | Raw (after bit reversal) | Value |
|---|---|---|---|
| temperature_915.15M_2000k.cs16 | 0x8 | 8001512b3b0d | 69.1 F |
| humidity_915.15M_2000k.cs16 | 0xa | a0015acc3b06 | 97.2 % |
| wind_gust_915.15M_2000k.cs16 | 0x9 | 900253038166 | gust 3 mph |
| rain_915.15M_2000k.cs16 | 0xe | e00277160305 | 22 bucket tips (rolling counter) |
| solar_cell_915.15M_2000k.cs16 | 0x7 | 700158c60304 | 2.64 V |
| supercap_915.15M_2000k.cs16 | 0x2 | 20026bd5030d | 2.84 V |

Other packets seen from this ISS (no samples included):

    500163ff7302  type 0x5 rain rate, 0xff = no rain
    40025bffc105  type 0x4 UV, no sensor
    600264ffc10c  type 0x6 solar radiation, no sensor

The `.json` files are the output of the proposed decoder (model `Davis-VantagePro2`).
