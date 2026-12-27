# ThermoMaven WTP Meat Thermometer Probe

## Overview

This directory covers the 915/916 MHz sub-1G ThermoMaven probes.
[ThermoMaven Sub-1G Probes](https://www.thermomaven.com/products/g2) are bundled with base
stations; the probes are not sold separately. ThermoMaven markets the bundles under product
names (G1, G2, X2). The vendor manuals designate the probes WTG01 (G1) and WTP02 (G2/X2),
while the probe FCC certifications use the WTP3000/WTP4000 product codes:

| Base station | Base model | Probe model | Probe FCC ID | Variant ID | Frequency |
| --- | --- | --- | --- | --- | --- |
| ThermoMaven G1 | WT10 | WTG01 | 2BEFM-WTP3000 | `0x1d` | 915 MHz |
| ThermoMaven G2 | WT07 | WTP02 | 2BEFM-WTP4000 | `0x22` | 916 MHz |
| ThermoMaven X2 | WT12 | WTP02 | 2BEFM-WTP4000 | `0x22` | 916 MHz |
| TBD | TBD | TBD | 2BEFM-WTP6000 | TBD | 916 MHz |

WTP6000 is a placeholder: its FCC filing covers a 916 MHz probe, but the base
station, manual probe model and variant ID are not yet known.

FCC IDs use the original Typhur Inc. (2BEFM) grants; Shenzhen Auros (2BC6K)
holds separate grants under the same WTP product codes.

The same radio protocol is also used by Typhur Sync Gold probes (variant `0x57`, 915 MHz),
which report temperatures directly rather than as raw NTC ADC codes.

## Product Details

Each probe has 5 internal temperature sensors with a temperature range specification of
0 to 105 degrees C and an accuracy of +/- 0.3 degrees C. Additionally, each probe has
an ambient temperature sensor; the vendor manuals specify a -10 to 400 degree C range
for the G2/X2 and 0 to 500 degree C for the G1, with no associated accuracy specification.
ThermoMaven covers the wider dynamic range of the ambient sensor with two gain stages
covering above and below ~120 degrees C; bit 11 (0x0800) of the battery field indicates
the high-range stage. The following image shows how these sensor values are presented
to the user in the vendor app, which interfaces with the base station that in turn
receives from the sub-1G probes:

![](./wtp.png)

## Analog to Digital Converter (ADC) to Temperature Transfer Functions

[Steinhart-Hart equations](https://en.wikipedia.org/wiki/Steinhart%E2%80%93Hart_equation)
provide a good empirical fit to the temperatures observed in the vendor app, where
each figure below plots observed radio ADC values and app temperature pairs as asterisks
and the Steinhart-Hart interpolated values as a continuous line. This work can be
reproduced by executing the adjacent `wtp.m` script within the
[GNU Octave](https://octave.org/) program. The high-range ambient fit is coarser than
the other channels (RMSE about 4.5 C).

### Internal Temperature Transfer Function

![](./internal.png)

### Ambient Low Range Transfer Function

![](./ambient_low.png)

### Ambient High Range Transfer Function

![](./ambient_high.png)

### Resulting Coefficients

```
MEAT (Ch 1-5)  | D_max = 42784.11 | RMSE = 0.1045 C | A=3.38191203e-03, B=3.15996392e-04, C= 1.28546405e-05, D= 1.88934100e-06
AMB  (Ch 6/Lo) | D_max = 50257.07 | RMSE = 0.1342 C | A=3.29390756e-03, B=3.48641617e-04, C= 7.82776569e-05, D= 1.80483142e-05
AMB  (Ch 6/Hi) | D_max = 38194.51 | RMSE = 4.5116 C | A=2.02454117e-03, B=2.17752569e-04, C=-3.11401505e-06, D=-3.26078685e-06
```

## References
* [FCC filings for Typhur Inc.](https://fccid.io/2BEFM)
* [FCC 2BEFM-WTP3000 (915 MHz)](https://fccid.io/2BEFM-WTP3000)
* [FCC 2BEFM-WTP4000 (916 MHz)](https://fccid.io/2BEFM-WTP4000)
* [FCC 2BEFM-WTP6000 (916 MHz)](https://fccid.io/2BEFM-WTP6000)
* [ThermoMaven G1 manual (probe WTG01)](https://www.thermomaven.com/files/ThermoMaven_G1_User_Manual_B)
* [ThermoMaven G1 label information (base WT10, probe WTG01)](https://fccid.io/document/2359b706550b02209f49f9a7991b3e650169448dadc31c6498297100d8ea6c2c)
* [ThermoMaven G2 manual (base WT07, probe WTP02)](https://www.thermomaven.com/files/ThermoMaven_G2_User_Manual_B)
* [ThermoMaven X2 manual (base WT12, probe WTP02)](https://www.thermomaven.com/files/ThermoMaven_X2_User_Manual_A)
* [Internal Probe Photo](https://fccid.io/2BEFM-WTP4000/Internal-Photos/Internal-Photos-8235048)
* [Texas Instruments (TI) MSPM0C1104S Datasheet](https://www.ti.com/lit/ds/symlink/mspm0c1104.pdf)
* [Huahui Energy HTC4016 2.4V Battery](https://www.huahuibattery.com/htc4016-lto-battery-for-meat-probe-and-stylus.html)
