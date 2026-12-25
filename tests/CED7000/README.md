# CED7000 Shot timer

The **CED7000 Shot Timer** by [Competitive Edge Dynamics](https://www.cedhk.com) is a shot timer for USPSA / IPSC used in shooting ranges for matches and practice.

It was designed and manufactured by Longmax Industries Ltd.

## Alternatives
CED7000 and CED8000 are two models using the same RF protocol
* EU model works at 434.348Mhz
* US model works at ~314 Mhz

## Documentation
* [Instruction Manual](https://www.cedhk.com/images/CED7000Man08FinalLowRes1.pdf)
* [FCC application for the CED8000](https://fccid.io/SVVCED8000) (identical in RF)

## Data captured
Data captured at room temperature and ambient pressure, triggered using a sharp tap on the device.
Analysis shows that after each shot there is a burst of data for at least 4 values (RFID, Shot, Final, Split)

## Modulation
FSK PCM with a 1263 us bit width, sync word `aa4d5e`, then inverted Manchester coded data. The data is sent 3 times.

```
rtl_433 -R 233
```

## Captures

`01` has recordings of single shots. `02` has demodulated rows of fast shots, where repeats are cut off or
end up in one row, from [rtl_433 #3861](https://github.com/merbanan/rtl_433/pull/3861).

| Name                        	| RFID 	| Shot 	| Final 	| Split 	|
|-----------------------------	|------	|------	|-------	|-------	|
| CED7000-1_434.348M_250k.cu8 	| 0000	| 1    	|   1.92   	|  1.92 	|
| CED7000-2_434.348M_250k.cu8 	| 0000	| 2    	|   5.22	|  3.30 	|
| CED7000-3_434.348M_250k.cu8 	| 0000 	| 3    	|   9.18	|  3.96 	|
| CED7000-4_434.348M_250k.cu8 	| 0000 	| 4    	|  12.55	|  3.37 	|
| CED7000-5_434.348M_250k.cu8 	| 0000 	| 5    	|  15.19	|  2.64 	|
| CED7000-6_434.348M_250k.cu8 	| 0000 	| 6    	|  18.32	|  3.13 	|
| CED7000-7_434.348M_250k.cu8 	| 0000 	| 7    	|  21.45	|  3.13 	|
| CED7000-8_434.348M_250k.cu8 	| 0000 	| 8    	|  24.62	|  3.17 	|
| CED7000-9_434.348M_250k.cu8 	| 0000 	| 9    	|  27.75	|  3.13 	|
| CED7000-10_434.348M_250k.cu8 	| 0000 	| 10   	|  31.57	|  3.82 	|

## Encoding

Data seems to be encoded as LE decimal representations per seven segment digit with the following lenghts:

| Field 	| Length 	            | Description                            	|
|-------	|---------------------- |---------------------------------------	|
| RFID   	| 4 digits (16 bits)    | The unique RFID used to pair receivers 	|
| Shot  	| 2 digits (8 bits)    	| Counter of shots fired                	|
| Final  	| 5 digits (20 bits)  	| Total time from first to last shot (two decimals assumed)       |
| Split 	| 5 digits (20 bits)	| Time between consecutive shots (two decimals assumed)  |
| Checksum 	| 4 digits (16 bits)	| XOR of the digits above, see below |
| End   	| 1 digit (4 bits)	| Always `f` |

Every checksum digit is the XOR of some of the 16 digits before it, counted from 0 in the order they are sent:

| Checksum digit | XOR of digits |
|---|---|
| 1 | 6, 8, 10, 13, 15 |
| 2 | 7, 9, 14 |
| 3 | 0, 2, 4, 11 |
| 4 | 1, 3, 5, 12 |
