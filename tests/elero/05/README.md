# Silent Gliss Control N

SG 11932 and SG 11931 handsets ("SG Control N") with SG 4970 roller blinds, at 433.92 MHz. The packets were received with a CC1101 in packet mode and posted in https://github.com/merbanan/rtl_433/issues/3684. The test inputs reconstruct the whitening, sync word and CRC for packet replay.

The packets use three-byte addresses like the Elero commands in `04/`, but the eight-byte payload is encrypted, so the decoder reports no command or state.
