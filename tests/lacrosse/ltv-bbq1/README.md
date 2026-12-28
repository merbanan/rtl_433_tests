# La Crosse Technology LTV-BBQ1 dual-probe thermometer

[Product page](https://www.lacrossetechnology.com/products/ltv-bbq1)

These five recordings come from a single 915 MHz transmitter. Its label ID
58070B matches the first three bytes of each frame. A and B refer to sockets.
Temperatures are decoded values. A dash indicates an unplugged probe (0xAAA).

| Clip | Frame including CRC | A (°C) | B (°C) |
| --- | --- | ---: | ---: |
| g001 | `58070b0e08c017d9` | 140 | 23 |
| g007 | `58070b0609701712` | 151 | 23 |
| g014 | `58070b060b2aaa64` | 178 | - |
| g024 | `58070b0a0c1aaa27` | 193 | - |
| g025 | `58070b0caaa0d8c2` | - | 216 |

During the g007 capture session the display was reported as 297 °F and
73 °F. The display reading was not synchronized to this particular frame.
For g014 and g024, B was unplugged while A warmed. For g025 the hot
probe was moved to B and A was left open.

## Additional battery observations

Separate bench captures (hex only) show byte 3, counting from zero,
bit 7 set for low battery. The display warning appeared at about 2.57 V
on this unit during a descending supply test.

| Supply (V) | Frame including CRC | battery_ok |
| ---: | --- | ---: |
| 3.00 | `58070b0a01901477` | 1 |
| 2.90 | `58070b0801602069` | 1 |
| 2.80 | `58070b0a01d01c47` | 1 |
| 2.70 | `58070b0c01c01f73` | 1 |
| 2.60 | `58070b0e02101a8f` | 1 |
| 2.50 | `58070b8001c01f90` | 0 |
| 2.40 | `58070b8202201bef` | 0 |
| 2.30 | `58070b8401f020c7` | 0 |
| 2.20 | `58070b8602201c76` | 0 |
| 2.10 | `58070b8801d0235a` | 0 |
| 2.00 | `58070b8a02501e3d` | 0 |
| 1.83 | `58070b82017015dd` | 0 |

The radio flag changed between the 2.60 V and 2.50 V samples. These are observations from one unit across bench tests. They do not establish a minimum operating voltage.

## Recording and replay

HackRF One at 915 MHz and 8 MS/s. Each processed clip is 48 ms long.
Interpret the original bytes as signed 8-bit interleaved IQ despite the URH filename. Subtract clip mean, resample by 1/32 with scipy.signal.resample_poly, scale by 170 and quantize to unsigned 8-bit around 128. Recenter by +3 kHz, use a 65-tap Hamming FIR bandpass at 20–48 kHz on both sides of DC, and normalize the 95th percentile magnitude to 75 counts before CU8 export. No decoded symbols were used to regenerate IQ. Replay with -Y classic -Y level=-14. The timing and level reflect the test recordings.

With the BBQ1 decoder enabled, run this from the sample directory.
Use the protocol number listed for LTV-BBQ1 by your build (435 here).
The six hexadecimal digits select the transmitter because some weather
sensors use the same framing and CRC.

```sh
rtl_433 -c 0 -R 435:id=58070B -Y classic -Y level=-14 -F json -r g001_915M_250k.cu8
```

Expect model `LaCrosse-BBQ1`, decimal ID 5768971, both probes connected,
`battery_ok` equal to 1, and temperatures of 140 °C and 23 °C.

## Device photos

![Front of the LTV-BBQ1 showing probe B at 73 °F above probe A at 244 °F](front.jpg)

The display shows B above A. With the display facing you, socket A is on the left and socket B is on the right. The photo was taken separately from the recordings.

![Rear label showing model LTV-BBQ1, frequency 915 MHz and transmitter ID 58070B](back.jpg)

The six visible digits on the label match the transmitter ID in the recordings. The barcode and suffix are covered.
