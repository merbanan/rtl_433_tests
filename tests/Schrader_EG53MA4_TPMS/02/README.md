# GM 13581558 (Schrader EG53MA4), 314.9 MHz

- `learn_0kpa_-20C`, `learn_0kpa_8C`: on a workbench, triggered with a learn tool, no pressure
- `pressure_change_25C`: on a workbench, sent after a pressure change
- `in_car_242kpa_13C`: 240 kPa on the car display, 13 C in the garage
- `in_car_244.75kpa_12C`: 244 kPa on the car display

They show that the temperature is in Celsius with an offset of 60, and that the pressure step is
2.75 kPa. See merbanan/rtl_433#3708 for the discussion and the complete recordings.

![](./13581558.jpg)
