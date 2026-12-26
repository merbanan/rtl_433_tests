# BMW TPMS sensors from Continental

Decoded by protocol 252, "BMW Gen4-Gen5 TPMS", in rtl_433. The recordings are described in the README of the directory above.
See also https://github.com/merbanan/rtl_433_tests/issues/457

Each sensor sends the message three times, the last byte before the CRC counts from `91` to `93`.
`codes_test.txt` has all 12 messages as codes.

| Recording | ID | Pressure, tool | Pressure, rtl_433 | Temperature, tool | Temperature, rtl_433 |
| --- | --- | --- | --- | --- | --- |
| g001 | 3b86c945 | 5 kPa | 4.9 kPa | 25.0 C | 23 C |
| g002 | 3b86c945 | 5 kPa | 4.9 kPa | 23.9 C | 22 C |
| g003 | 3b86c945 | 10 kPa | 9.8 kPa | 25.6 C | 24 C |
| g004 | 3b8273b0 | 3 kPa | 2.45 kPa | 23.9 C | 22 C |

The tool is an Autel TPMS 501. It shows about 2 C more than rtl_433.
