# Heatmiser PRT-W wireless thermostat

For underfloor heating or radiators. Sends on 869.01 MHz to a UH1-W or RC1-W receiver.

- `01`: recordings
- `02`: messages from 4 thermostats, each with the heating off and on

| Message | Receiver | Zone | Heating |
|---|---|---|---|
| `c9 88 21 02 64 83 31 38` | L02 (0x88) | 1 | off |
| `c9 88 31 02 64 82 f4 38` | L02 (0x88) | 1 | on |
| `c9 89 21 02 64 82 cd 38` | L00 (0x89) | 1 | off |
| `c9 89 31 02 64 83 08 38` | L00 (0x89) | 1 | on |
| `c9 89 22 02 64 72 cd 38` | L00 (0x89) | 2 | off |
| `c9 89 32 02 64 73 08 38` | L00 (0x89) | 2 | on |
| `c9 89 23 02 64 23 0d 38` | L00 (0x89) | 3 | off |
| `c9 89 33 02 64 22 c8 38` | L00 (0x89) | 3 | on |

The last two bytes before `38` are the CRC-16/MODBUS of the first 5 bytes, low byte first.

`g002` is named `heaton`, but its message is the one for heating off.
