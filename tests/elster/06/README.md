# Elster, encrypted mesh messages at 1 MS/s

Recordings by @cmprvan from https://github.com/merbanan/rtl_433/issues/3616,
made while looking for a Mueller Hot Rod water meter.

All messages are mesh messages from the same meter, sent to `dst` 0. The byte
0x56 for encrypted messages is at offset 22 of `data_raw`. `g005` has two of them with the same encrypted
data, sent about 40 ms apart. In the other sample directories the sample rate
is 2.048 MS/s.

See `../README.md`.
