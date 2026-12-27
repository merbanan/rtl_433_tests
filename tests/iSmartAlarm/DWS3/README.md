# iSmartAlarm contact sensor DWS3 (U.S.)

- Power: 1 x 3V CR2032 battery
- Frequency: 908 MHz (U.S.)
- Serial number of the tested sensor: 0003CFE8

Each event sends three messages with different transaction IDs. `codes_test.txt` has the messages of all recordings.

The recordings have no expected output yet, they need the channel filter of https://github.com/merbanan/rtl_433/pull/3897 because of the small deviation.
