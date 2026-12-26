# Atlantic HP 270 CH

The Atlantic HP 270 CH is a 270 L heat pump water heater, product code 886057. Its battery-powered remote exchanges messages with the heater at 868.26 MHz using 2-FSK and Manchester coding at 9,600 symbols per second.

## Hardware

- [Heater nameplate](heater-model.jpg) showing the model, product code and nominal capacity.
- [Remote circuit board](remote-board.jpg) showing the 44_60_0006 board marking and three AAA battery positions.
- [Radio close-up](remote-cc1101.jpg) showing the CC1101 transceiver at U1 and the 26 MHz crystal at XT1.

## Interpreting recordings

The 24-byte remote request carries the selected mode and target. The 44- or 48-byte heater reply reports five temperatures and equipment status. The target and measured tank temperature can differ. Both directions use the heater ID as the event ID. The decoder checks the XOR checksum before reporting either message.

## Sample recording

[g001_868.26M_250k.cu8](g001_868.26M_250k.cu8) contains both directions of a real exchange. Recorded with an RTL2832U receiver and R820T tuner at 868.26 MHz, 250 kS/s and 40.2 dB gain. This 300 ms excerpt is unmodified unsigned 8-bit interleaved I/Q.

Replay with a build containing the Atlantic decoder. The heater signal is weaker than the remote. The default threshold can miss the reply.

```sh
rtl_433 -c 0 -Y minlevel=-35 -r g001_868.26M_250k.cu8 -F json
```

| Offset | Packet | Expected result |
| --- | --- | --- |
| 50 ms | 24-byte request | Auto, raw setpoint 12, there is no setpoint in C. |
| 139 ms | 48-byte reply | Tank water 44.1 °C, equipment flags 0. |

The five readings in display order are 14.6, 16.8, 44.1, 14.8 and 19.0 °C. Both events have the same heater and remote IDs and pass the XOR checksum.

## Test codes

`codes_test.txt` has synthetic messages with example IDs for the setpoint, the service test and the 44-byte reply, there is no recording of these.
