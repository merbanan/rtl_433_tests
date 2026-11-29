# SIT Proflame2 remote signals

Both samples were recorded at 315 MHz with a sample rate of 250 kS/s.
Each CU8 recording has a matching JSON reference from replay with the
[rtl_433 decoder at commit 53096f9a](https://github.com/merbanan/rtl_433/commit/53096f9a9c877001c8536da05af2564887117d3b).
These samples accompany [rtl_433 PR #3743](https://github.com/merbanan/rtl_433/pull/3743).

| Sample | Transmitter | Notes |
| --- | --- | --- |
| `7-word-mendota-0.584.040_315M_250k` | Original SIT Proflame2 remote, model `0.584.040` | |
| `10-word-yardstick_315M_250k` | YardStick One transmitting an extended Proflame2 frame over the air | YardStick transmission validated against physical SIT Proflame2-compatible fireplaces |
