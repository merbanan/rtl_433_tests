# Salus thermostats, 868.286 MHz

- `01`: RT505TX
- `02`: RT300RF

Both are decoded by `conf/SalusRT300RF.conf` in rtl_433.

The message is `aaaaaa 2dd4 II CC SS`: ID, command (1: on, 2: off) and the sum of both.
The RT300RF adds the byte `5a`. The RT505TX also sends longer messages, which are not decoded.

The file names of `g012`, `g019`, `g025` and `g045` in `02` have on and off swapped.
The same codes are used in https://github.com/klattimer/salus-rt500rf
