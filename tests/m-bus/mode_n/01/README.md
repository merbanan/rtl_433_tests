# Wireless M-Bus Mode N, channel c, 2.4 kbps

The original recordings are at 169.5 MHz with 1000 kS/s, where the default
demodulator can't decode them. They were converted to 169.47 MHz with 250 kS/s
(shifted, filtered and decimated, then dithered to 8 bit), like a recording with:

    rtl_433 -f 169.47M -s 250k -S all

The originals are `g1414`, `g1734` and `g1907` in `g2919_169.5M_1000k.zip` from
https://github.com/wmbusmeters/wmbusmeters/issues/447
