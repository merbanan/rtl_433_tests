# ThermoWorks RFX Meat probe

Wireless meat probe with 4 temperature sensors, https://www.thermoworks.com/rfx-meat/
There is no decoder. The hardware ID of the probe is M100090100.

The probe (strong) and the gateway (weak) talk to each other at 433.92 MHz.
The modulation is FSK with a deviation of 5 kHz and 14.65 kbit/s (68.3 us for each bit).
All packets have the same 68 bits `5aa6959955596a66a` near the start, about 135, 158, 217, or 297 bits follow.

The packets have a constant part for each sender. In g004 the probe sends three packets within 115 ms, they are different in about 20 bits in the middle and about 55 bits at the end.
The temperature can't change that fast, so these bits are probably a nonce and an authentication code. No error correction code was found.

https://github.com/merbanan/rtl_433_tests/pull/481 has five more recordings and a graph of the temperature, most of them have only the end of a packet.
