# Landis+Gyr GPR2 recordings

Each recording has the message twice, 20 ms apart on two frequencies.
The modulation is FSK with a deviation of about 40 kHz and 76.8 kbit/s (13 us for each bit), so there are only 3 samples for each bit at 250k.
A sample rate of 1000k would be much better for new recordings.

After a preamble of about 122 alternating bits there are about 98 bits, all begin with `5a35`:

| Recording | First message | Second message |
| --- | --- | --- |
| g001 | 5a35095a5000192209b0779aa0 | 5a35097a5010192209b1979aa0 |
| g002 | 5a35095a5000192209b0779aa0 | 5a35097a5010192209b1979aa0 |
| g003 | 5a35095a5000192209b0779aa0 | 5a35097a5010192209b1979aa0 |
| g004 | 5a35092a5000192209b71b9aa0 | 5a35094a5010192209b2a79aa0 |
| g005 | 5a35092a5000192209b71b9aa0 | 5a35094a5010192209b2a69aa0 |

The LAN ID and the serial number of the label are not in the message in a simple form, and no CRC was found.
