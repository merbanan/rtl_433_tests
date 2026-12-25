# Motorcycle TPMS (Model: M3-B-WI)

## Recorded signals

rtl_433 wasn't able to record these unknown signals; Therefore, I used Universal Radio Hacker.

433.92MHz, 1MSps, 1MHz.

### File name format

```
(Front/Rear)-PSI-TempCelsius_433.92M_1000k.cs8

F-29-23_433.92M_1000k.cs8
R-10-26_433.92M_1000k.cs8
...
```


## Sensor specification

| | | |
|-|-|-|
| Pressure testing range:    | 0 ~ 8 BAR (0 ~ 116 PSI) |
| Temperature testing range: | -40°C ~ +85°C           |
| Frequency:                 | FSK433.92MHz            |

Text printed on sensors:
* 19L0038844 / F
* 19L0038854 / R


## Related links and pictures

There's no manufacturer given on the packaging but I found very similar (pretty much the same) products on Amazon:
* https://www.amazon.de/dp/B07DR9F2NY/
* https://www.amazon.de/dp/B07HJ184X3/


## Decoding

Decoded by the Careud decoder in rtl_433 as `Careud-M3BWI`. The bytes before the
CRC are XORed with a key, so the two messages of a transmission look different.

- `01`: the recordings, the signal is weak and needs the options in `demod`
- `02`: recordings made with rtl_433, posted in https://github.com/merbanan/rtl_433_tests/pull/330
