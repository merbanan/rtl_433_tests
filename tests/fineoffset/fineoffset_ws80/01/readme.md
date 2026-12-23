# Fine Offset WS80 outdoor sensor (wind, UV, light)

Samples from https://github.com/merbanan/rtl_433/issues/1965, the issue that
led to the WS80 decoder (`src/devices/fineoffset_ws80.c`).

Captures by JonFear, all from the sensor with id 196665:

- `g003_868M_1000k.cu8` - idle reading, no wind.
- `g013_868M_1000k.cu8` - later capture, wind, UV and light all non-zero.
- `g034_868M_1000k.cu8` - light wind.

`codes_test.txt` has two codes from the same issue: the code of `g003`, and a
message from another sensor posted by davidefa together with the values shown in
the WsView app.

The `protocol` file restricts the test to the WS80 decoder, as LaCrosse-TX22UIT
gives a false positive on the second code.
