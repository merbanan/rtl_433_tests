# ERT SCM message with a long last pulse

One message from a water meter (ERT type 13), recorded with an RTL-SDR at 2400 kS/s.

The CRC ends in a 0 bit, so the message ends on a pulse. That pulse is about 65 us long instead of 30 us,
which adds a 97th bit: `{97}015302b486e49dd99fa9715e8`

rtl_433 dropped these messages before merbanan/rtl_433#3905.
