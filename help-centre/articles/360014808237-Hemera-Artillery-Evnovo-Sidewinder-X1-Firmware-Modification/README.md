<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20221104173024/https://e3d-online.zendesk.com/hc/en-us/articles/360014808237-Hemera-Artillery-Evnovo-Sidewinder-X1-Firmware-Modification from 2022-11-04. Text and pictures belong to E3D-Online Ltd.

# Hemera Artillery (Evnovo) Sidewinder X1 Firmware Modification – E3D Help Centre

![Go to http://artillery3d.com](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/oGDIdFb6xaSP6va4.medium)

1. Go to [http://artillery3d.com](http://artillery3d.com/)

In the support section, locate the "Sidewinder X1 Firmware"

2. Click on "Download Files"

![Once the firmware has downloaded, unzip the files](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/DjSASfIPAvTlEIUE.medium)

3. Once the firmware has downloaded, unzip the files

![If you haven’t already, download the latest version of Arduino IDE from: https://www.arduino.cc/en/main/software](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/bXSQ4UxOt1FXbJXH.medium)

4. If you haven’t already, download the latest version of Arduino IDE from:

```
 https://www.arduino.cc/en/main/software
```

![Open the Marlin.ino file located in the Marlin directory of the Sidewinder X1 firmware folder which you download by double-clicking on it](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/1jGIHIq2C4EsQIn6.medium)

![This will launch Arduino IDE with the Sidewinder firmware pre-loaded](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/jCRnJGLBI3yFVFWZ.medium)

![Once loaded, select the &quot;Configuration.h&quot; tab](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/hFnnkxWCHaPa5oyj.medium)

5. Open the:

```
Marlin.ino
```

file located in the Marlin directory of the Sidewinder X1 firmware folder which you download by double-clicking on it

6. This will launch Arduino IDE with the Sidewinder firmware pre-loaded

7. Once loaded, select the tab:

```
"Configuration.h"
```

![Scroll down until you find the Thermal settings section](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/fyXJ3SEGOdiRtKU1.medium)

![You should see a line that reads #define TEMP_SENSOR_0 1](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/EdVOQQVvZWUiVRYC.medium)

8. Scroll down until you find the Thermal settings section

You should see a line that reads:

```
 #define TEMP_SENSOR_0 1
```

Change the last number of that line to 5 instead of 1.

once changed It should read:

```
 #define TEMP_SENSOR_0 5
```

This means you are changing the temperature sensor type to a 100K thermistor - **ATC Semitec 104GT-2 (Used in ParCan & J-Head) (4.7k pullup)**. If you skip this step the temperature will not be read correctly

![Scroll down a bit further and you will find the minimum and maximum temperate settings](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/AWIbmHOqty1IfaJV.medium)

![You should find a line that read &quot;#define HEATER_0_MAXTEMP 275&quot;](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/WXWUpRCMKWGZjF6D.medium)

9. Scroll down a bit further and you will find the minimum and maximum temperate settings

You should find a line that reads:

```
#define HEATER_0_MAXTEMP 275
```

Change the last 3 digits to 300:

```
#define HEATER_0_MAXTEMP 300
```

Marlin has a **-15°** restriction on the maximum temperature able to be set on the LCD, so in order to hot tighten at **285°C**, you will need to set the max temperature to **300°C**. Never exceed **285°C** when using the thermistor with Hemera.

![Whenever modifying any firmware, always make sure that Thermal Runaway is enabled](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/4GHlSULSXaTUpdAG.medium)

10. Whenever modifying any firmware, always make sure that Thermal Runaway is enabled

11. Scroll down until you find the line that reads:

```
#define THERMAL_PROTECTION_HOTENDS
```

If that line and the one underneath it have:

```
//
```

at the beginning of the string, remove them to enable Thermal Runaway protection.

![Scroll down to the line that reads &quot;#define DEFAULT_AXIS_STEPS_PER_UNIT   { 80.121, 80.121, 399.778, 445 }&quot;](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/Dd11bxA2HFMN6bSF.medium)

![Change the last 3 digits to 409 in order to set the correct steps for the Hermes extruder](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/gNE64s6jUDQeTP4o.medium)

12. Scroll down to the line that reads:

```
#define DEFAULT_AXIS_STEPS_PER_UNIT { 80.121, 80.121, 399.778, 445 }
```

13. Change the last 3 digits to 409 in order to set the correct steps for the Hermes extruder

The line should now read:

```
#define DEFAULT_AXIS_STEPS_PER_UNIT { 80.121, 80.121, 399.778, 409 }
```

![Since the Hemera is geared, it translates into the final gear rotating the opposite direction from the stock extruder, so the direction needs to be inverted](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/M3MCSLYKThutWEFr.medium)

![Locate the line that reads &quot;#define INVERT_E0_DIR false&quot;](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/YEhCYDtHnpRVWiJp.medium)

14. Since the Hemera is geared, it translates into the final gear rotating the opposite direction from the            stock extruder, so the direction needs to be inverted

15. Locate the line that reads:

```
#define INVERT_E0_DIR false
```

16. Change the word "false" to "true" using only lowercase letters

The line should now read:

```
#define INVERT_E0_DIR true
```

17. In order to make sure the temperature reading is as stable as possible it is important to PID tune the         setup.

The easiest way to do this is to use Repetier Host.

Repetier Host can be downloaded here:

```
 https://www.repetier.com/
```

Only run a PID tune after you have uploaded the new thermal settings to the Sidewinder X1.

![Once you have downloaded Repetier Host open it up and click printer settings](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/lXYEynlSkZqODFCK.medium)

18. Once you have downloaded Repetier Host open it up and click printer settings.

19. Make sure the COM port you have the printer plugged into is selected.

Make sure the Baudrate is **115200.**

![Select connect](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/ZhENBxslt3ZTu4YI.medium)

![Select manual control](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/iFJY4yDeSBqWtPX1.medium)

20. Select connect

21. Select manual control.

This will then allow the entry of Gcode.

![Enter &quot;M303 C5 [E0] S200&quot; into the terminal](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/RdqJBNt4rYgC3a1G.medium)

22. In the terminal type:

```
M303 C5 [E0] S200
```

23. Hit enter

![After it has run through the 5 cycles that were set it will show the Kp, Ki, and Kd values in the dialog box.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/wuk3uR6gGugOsbKN.medium)

24. After it has run through the 5 cycles that were set it will show the Kp, Ki, and Kd values in the dialogue box.

25. Make a note of these.

![Open the Arduino IDE again and find the PID settings in configuration.h](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/LpdNlTyTEIshnEEn.medium)

![Replace the old values with the ones you just gained from the PID tune.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/IwclPitXPloUBmCE.medium)

26. Open the Arduino IDE again and find the PID settings in

```
 configuration.h
```

Replace the old values with the ones you just gained from the PID tune.

The values entered here will not necessarily be the same as yours.

![To upload the firmware, select the correct board as shown](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/rvXf6B2FcOB6CQjK.medium)

![Select the Correct COM port, this may be a different COM port number](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/ORArXlmDKJYHItXJ.medium)

![Click on upload](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/qFEhBKVP6SVUNuK2.medium)

27. To upload the firmware, select the correct board as shown.

28. Select the correct COM port, this may be a different COM port number.

29. Click on upload.
