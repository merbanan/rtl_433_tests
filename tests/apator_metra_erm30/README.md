# Apator Metra E-RM 30 water meter radio module

## 01

Recordings of 6 meters by carpalex, from https://github.com/merbanan/rtl_433/issues/3012

| File | Meter serial | Meter reading (l) | Module id | Decoded (l) |
|---|---|---|---|---|
| g001 | 79909924 | 55 | 302472913 | 0 |
| g002 | 79909932 | 62 | 302473069 | 0 |
| g003 | 79910115 | 64 | 302472881 | 1 |
| g004 | 80121968 | 2882 | 302475713 | 2845 |
| g005 | 80122051 | 5145 | 302475555 | 5116 |
| g006 | 80124466 | 2550 | 302475397 | 2520 |

The serial of the meter is not transmitted. The volume is counted by the radio
module, so it differs from the reading on the meter by a fixed offset.

## 02

Two messages from modules with a known label, by alex-waage, from
https://github.com/merbanan/rtl_433/issues/3741
The second one has a reverse volume of 1 l.

## 03

172 messages from 26 modules with reverse volumes up to 141 l, by carpalex, from
https://github.com/merbanan/rtl_433/pull/3869
The volumes of a module never decrease. In messages sent shortly after midnight the
date can still be the day before.

## 04

29 messages from module with id 302475713, by carpalex, from
https://github.com/merbanan/rtl_433/pull/3881, capturing the latching of
`prev_period_vol_m3` field, when the billing period resets
