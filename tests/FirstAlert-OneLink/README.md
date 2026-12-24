# First Alert / BRK OneLink Smoke/CO Detector

The SCO500 and SMCO500V use a 913.32 MHz FSK wireless interconnect at about
8840 bit/s. Both IQ samples are button tests recorded at 1 MS/s:

- `hallway-test_913.32M_1000k.cu8`: Hallway (location `0x13`), nine test messages.
- `master-bedroom-test_913.32M_1000k.cu8`: Master Bedroom (`0x16`), one test message.

`codes_test.txt` includes captured rows for button test, smoke, inactive,
low battery and CO. The low-battery row came from a spoken battery warning
in the Basement. On the Office detector, CO bump gas produced `0x40` and
smoke-test aerosol produced `0x80`.

Rows marked synthetic test combined event flags, framing and CRC handling.
