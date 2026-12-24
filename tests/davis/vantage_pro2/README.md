# Davis Instruments Vantage Pro2 / Vantage Vue ISS

Integrated Sensor Suite (ISS) of the Davis Vantage Pro2 (also used by the Vantage Vue).

* US version: 902-928 MHz, frequency hopping over 51 channels; EU version: 868 MHz, 5 channels
* GFSK, 19200 baud, about +-10 kHz deviation
* Preamble 0xaaaa, sync word 0xcb89, then 10 bytes, each byte sent LSB first
* 6 data bytes, CRC-16 (poly 0x1021, init 0x0000), 2 trailer bytes (0xffff)
* Transmit interval (41 + ID) / 16 s, i.e. 2.5625 s for transmitter ID 1.
  The hop sequence repeats every 51 packets, so a receiver on one US channel
  sees one packet every 130.7 s.

Byte 0 holds the sensor type (high nibble), battery low (bit 3) and transmitter ID - 1 (bits 0-2).
Bytes 1 and 2 are always wind speed (mph) and direction. Bytes 3-5 depend on the sensor type.

Flex decoder (no CRC check and no bit reversal):

    rtl_433 -f 915M -X "n=Davis,m=FSK_PCM,s=52,l=52,r=1000,preamble=cb89"
