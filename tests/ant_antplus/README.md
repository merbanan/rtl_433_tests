# ANT and ANT+ devices

ANT+ packets from two different devices, decoded by protocol 216 in rtl_433 (disabled by default).

Unlike most devices in this repository, ANT and ANT+ use the ISM band between 2.4 GHz and 2.5 GHz, ANT+ is always at 2.457 GHz.
This needs a PlutoSDR, another device that can tune above 2.4 GHz, or an RTL-SDR with a downconverter.

The signal has short bursts of GFSK with 1 Mbps. The sample rate should be 4 MS/s or higher, 2 MS/s works but is unreliable.
Use `-Y minmax`, the default detector misses most of these recordings.

- `01`: device type 11, bicycle power
- `02`: device type 120, heart rate monitor
