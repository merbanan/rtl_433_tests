# Stiebel Eltron FFB, samples with a made-up ID

The file names give the temperature that was sent.

**These samples come from a self-built replica (ESP32-S3 with CC1101), not from an
original remote.** The protocol has no rolling code, so a recording of an original
remote contains the ID with which anyone nearby could change the water temperature
of that heater. The ID `123456` in these samples is made up and not registered with
any heater we know of.

The replica controls a real heater when it uses a registered ID. Its pulse timing
follows recordings of an original remote, from which the decoder also reads all 21
settings from 30.0 to 40.0 C.
