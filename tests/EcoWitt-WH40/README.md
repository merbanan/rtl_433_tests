# EcoWitt WH40 rain gauge

I have already tried different things, but couldn´t get any reading after running the driver alone, neither with "-S all" option, where it just writes a file in the form of  "g037_433.92M_250k.cu8" but nothing of value is displayed.
While reading the file with the suggested -a and -A paramters, som info is dislpayed but surely only for experts and not for me as newbie.

Manufacturer page: http://www.ecowitt.com/wifi_weather/82.html
Manual of Product: http://www.ecowitt.com/manual/  # Search for WH40 product to download pdf

I ordered producto from China @433Mhz as I have my whole product running at this frequency.

## 868 MHz sample

`g012_868M_1000k.cu8` is a WH40 at 868 MHz, id 50858, recorded by JonFear
(`weather.output.zip` in https://github.com/merbanan/rtl_433/issues/1965).
The rain value is not zero and the battery is at 1.3 V. The data after the
message is short, so this also tests that the rest of `data` is zero.
