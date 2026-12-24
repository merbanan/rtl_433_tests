# Davis Vantage Pro 1 (VP1) ISS

The original Davis Vantage Pro wireless Integrated Sensor Suite (ISS), Davis model 6150.
It is the pre-hopping model: OOK, one fixed frequency, 6-byte packets.
Not to be confused with the Vantage Pro2, which uses FSK and frequency hopping.

Decoder: `davis_vp1.c`, protocol 410, model `Davis-VantagePro1`.

Product information: Davis no longer documents the original Vantage Pro on its website,
which now only covers the Vantage Pro2. A retailer's page for the discontinued model is still online:
https://www.universal-radio.com/catalog/wx/0276.html

Reverse engineering and discussion: https://github.com/merbanan/rtl_433/issues/3744

Photos of the unit the samples were recorded from: `front.jpg`, `inside.jpg` (rain collector
opened, tipping bucket visible) and `side.jpg`.

Sets:
- `01`: one packet per message type (temperature, humidity, wind gust, rain count,
  rain rate, solar, UV, unknown 0x1C), recorded with an RTL-SDR at 916.45 MHz.

- `02`: 40 selected codes and, for reference, all different packets from a one day log.
