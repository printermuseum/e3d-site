<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20251010214429/https://e3d-online.zendesk.com/hc/en-us/articles/360014734918-Hemera-Direct-Marlin-1-Guide from 2025-10-10. Text and pictures belong to E3D-Online Ltd.

# Hemera (Direct) Marlin 1 Guide – E3D Help Centre

1. Download the Marlin firmware Source files for your specific printer.

![Look for the Marlin.ino file inside the folder.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/DTPbQlDdYhWPtEi3.medium)

2. Unzip the folder and open the Marlin.ino file

Check to make sure you have selected the correct board. If you are unsure which to select you may need to contact your printer manufacturer.

![Select the configuration.h tab.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/FrhbIqPyI22P5ETn.medium)

4. Select the tab 

```
configuration.h
```

![Scroll down until you find the Thermal settings.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/i62EIcsXjvfXfYHb.medium)

![You should see #define TEMP_SENSOR_0 X](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/JbcIxNGenJuZjJs4.medium)

5. Scroll down until you find the Thermal settings.

You should see

```
 #define TEMP_SENSOR_0 X
```

This needs to be changed to

```
 #define TEMP_SENSOR_0 5
```

This means you are changing the temperature sensor type to a 100K thermistor - ATC Semitec 104GT-2 (Used in ParCan & J-Head) (4.7k pullup).

In this case X refers to whatever parameter you may have set.

If you skip this step the temperature will not be read correctly.

![Scroll down a bit further and you will find. the minimum and maximum temperate settings.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/UZTwPx4GY5tapcxh.medium)

6. Scroll down a bit further and you will find. the minimum and maximum temperate settings.

Marlin has a -15°C restriction on the maximum temperature able to be set on the LCD, so in order to hot tighten at 285°C you will need to set the max temperature in the firmware to 300°C.

Never exceed 285°C when using the thermistor with Hemera.

![Make sure thermal runaway protection is enabled.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/chFuQkeBiDxcsHXV.medium)

7. Make sure thermal runaway protection is enabled.

If you see

```
//
```

in front of the

```
#define
```

remove them to enable.

![Scroll down to the movement settings.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/BUZeQiMooSEmDaeL.medium)

![You will need to change the esteps per mm value from X to 409.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/vXQZ1Zmo5nRbxQrT.medium)

8. Scroll down to the movement settings.

You will need to change the last figure in the

```
#define DEFAULT_AXIS_STEPS_PER_UNIT
```

to **409**

You can further calibrate the esteps per mm later if need be. This figure is based on a typical  **x16** microstepping value.

9. You can now select upload to load the modified firmware.

10. In order to make sure the temperature reading is as stable as possible it is important to PID tune the setup.

The easiest way to do this is to use Repetier Host.

Repetier Host can be downloaded here: <https://www.repetier.com/>

Only run a PID tune after you have uploaded the new thermal settings to your printer.

![Once you have downloaded Repetier Host open it up and click printer settings](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/2hASqYUBAy6GW2LC.medium)

11. Once you have downloaded Repetier Host open it up and click printer settings

Make sure the COM port you have the printer plugged into is selected.

Make sure the Baudrate is **115200**

![Select connect.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/4ZFVOnM4DQGDQUeK.medium)

![Select manual control.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/dc5yI2aDHMonOCfk.medium)

12. Select connect.

13. Select manual control.

This will then allow the entry of Gcode.

![M303 C5 [E0] S200](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/WyAmWUMEwxbtrWMH.medium)

14. Enter the following into the terminal:

```
M303 C5 [E0] S200
```

Then press enter.

![After it has run through the 5 cycles that were set it will show the Kp,Ki, and Kd values in the dialog box.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/WHFWTm1XRlUsDgd1.medium)

15. After it has run through the 5 cycles that were set it will show the **Kp, Ki**, and **Kd** values in the dialogue box.

16. Make a note of these values.

![Open the Arduino IDE again and find the PID settings in configuration.h](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/LAZvXGnkDmSFCnXe.medium)

![Replace the old values with the ones you just gained from the PID tune.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/cSMTyAHhoLTBkRl5.medium)

17. Open the Arduino IDE again and find the PID settings in

```
configuration.h
```

18. Replace the old values with the ones you just gained from the PID tune.

The values entered here will not necessarily be the same as yours.

Select upload to load the new settings.

![If you get an error saying can't connect to board you will need to disconnect your printer from repetier host and then try again.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/1HmtJmmFabQrwbqn.medium)

19. If you get an error saying can't connect to board you will need to disconnect your printer from                    repetier host and then try again.
