Eberle Instat 868r1 floor heating thermostat remote

See https://github.com/merbanan/rtl_433/issues/1951 for the original request, and
https://github.com/dottoreD/rtl_433_tests (tests/Eberle/Instat 868r1/) for the real
captures and reverse-engineering notes this decoder is based on: readme.md (device
overview, real capture example), protocol.txt (draft nibble layout, checksum unsolved
at the time), on_off.txt (36 real "on"/"off" captures for one sender), learn.txt /
learn_Bitstream.txt (927 real "learn" events, each with a known random ID, plus their
raw bitstreams).

868 MHz 2-FSK, 360 us bit width, 3 identical repeats per message. 82 raw bits per
repeat: a 30 bit fixed preamble, then 52 bits of differential Manchester coded data.

The data is a start bit and 6 nibbles, inverted and LSB first: 12 bit ID (least
significant nibble first), 4 bit action, 4 bit counter and 4 bit checksum. The sum of
all 6 nibbles is always 0xf (mod 16). The counter is increased for each message and is
always 1 for Learn. The nibbles in protocol.txt, on_off.txt and learn.txt use an older
decoding with other values.

- codes_test.txt/json - 959 real examples from dottoreD's data (36 On/Off captures for
  one sender from on_off.txt and 927 Learn events with different IDs from
  learn.txt/learn_Bitstream.txt, without 4 duplicates), then a reset sequence from
  https://github.com/merbanan/rtl_433/pull/3629
