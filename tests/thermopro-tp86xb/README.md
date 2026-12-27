# ThermoPro TempSpike XR TP862b / TP863b Wireless Dual-Probe Meat Thermometer.

[TP862b product page](https://temppro.com/products/tp862b-tempspike-xr-wireless-meat-thermometer)
[TP863b product page](https://temppro.com/products/tempspikexr-tp863b-2000ft-wireless-meat-thermometer)

Both thermometers share the same probes, and a base station (albeit with a different FCC ID). The only difference is that TP863b comes with a separate booster unit which amplifies and re-transmits the probe signals.

## Samples

The samples are in `01`, from two probes and a booster at 915 MHz. The expected output is in the `.json` files.

- g001_915M_1000k.cu8: probe 138 (black), not docked, sent by the probe and by the booster
- g002_915M_1000k.cu8: probe 138 (black), docked, the message is sent four times
