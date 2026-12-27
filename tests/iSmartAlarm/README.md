# iSmartAlarm sensors

The sensors use 908 MHz in North America, FSK with 9600 baud and a deviation of only 5 kHz.
Decoded by protocol 434, "iSmartAlarm sensors", in rtl_433.

The protocol is TI SimpliciTI with encryption, https://blog.seekintoo.com/diy-smart-home-security-meh/ has the details.
The messages have the serial number of the sensor and a transaction ID, the state is encrypted.
