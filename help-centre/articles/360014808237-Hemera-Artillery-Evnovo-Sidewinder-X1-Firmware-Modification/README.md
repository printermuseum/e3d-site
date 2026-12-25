<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20221104173024/https://e3d-online.zendesk.com/hc/en-us/articles/360014808237-Hemera-Artillery-Evnovo-Sidewinder-X1-Firmware-Modification from 2022-11-04. Text and pictures belong to E3D-Online Ltd.

# Hemera Artillery (Evnovo) Sidewinder X1 Firmware Modification – E3D Help Centre

![Go to http://artillery3d.com](../../guide-pictures/oGDIdFb6xaSP6va4.jpg)

1. Go to [http://artillery3d.com](http://artillery3d.com/)

In the support section, locate the "Sidewinder X1 Firmware"

2. Click on "Download Files"

![Once the firmware has downloaded, unzip the files](../../guide-pictures/DjSASfIPAvTlEIUE.jpg)

3. Once the firmware has downloaded, unzip the files

![If you haven’t already, download the latest version of Arduino IDE from: https://www.arduino.cc/en/main/software](../../guide-pictures/bXSQ4UxOt1FXbJXH.jpg)

4. If you haven’t already, download the latest version of Arduino IDE from:

```
 https://www.arduino.cc/en/main/software
```

![Open the Marlin.ino file located in the Marlin directory of the Sidewinder X1 firmware folder which you download by double-clicking on it](../../guide-pictures/1jGIHIq2C4EsQIn6.jpg)

![This will launch Arduino IDE with the Sidewinder firmware pre-loaded](../../guide-pictures/jCRnJGLBI3yFVFWZ.jpg)

![Once loaded, select the &quot;Configuration.h&quot; tab](../../guide-pictures/hFnnkxWCHaPa5oyj.jpg)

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

![Scroll down until you find the Thermal settings section](../../guide-pictures/fyXJ3SEGOdiRtKU1.jpg)

![You should see a line that reads #define TEMP_SENSOR_0 1](../../guide-pictures/EdVOQQVvZWUiVRYC.jpg)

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

![Scroll down a bit further and you will find the minimum and maximum temperate settings](../../guide-pictures/AWIbmHOqty1IfaJV.jpg)

![You should find a line that read &quot;#define HEATER_0_MAXTEMP 275&quot;](../../guide-pictures/WXWUpRCMKWGZjF6D.jpg)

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

![Whenever modifying any firmware, always make sure that Thermal Runaway is enabled](../../guide-pictures/4GHlSULSXaTUpdAG.jpg)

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

![Scroll down to the line that reads &quot;#define DEFAULT_AXIS_STEPS_PER_UNIT   { 80.121, 80.121, 399.778, 445 }&quot;](../../guide-pictures/Dd11bxA2HFMN6bSF.jpg)

![Change the last 3 digits to 409 in order to set the correct steps for the Hermes extruder](../../guide-pictures/gNE64s6jUDQeTP4o.jpg)

12. Scroll down to the line that reads:

```
#define DEFAULT_AXIS_STEPS_PER_UNIT { 80.121, 80.121, 399.778, 445 }
```

13. Change the last 3 digits to 409 in order to set the correct steps for the Hermes extruder

The line should now read:

```
#define DEFAULT_AXIS_STEPS_PER_UNIT { 80.121, 80.121, 399.778, 409 }
```

![Since the Hemera is geared, it translates into the final gear rotating the opposite direction from the stock extruder, so the direction needs to be inverted](../../guide-pictures/M3MCSLYKThutWEFr.jpg)

![Locate the line that reads &quot;#define INVERT_E0_DIR false&quot;](../../guide-pictures/YEhCYDtHnpRVWiJp.jpg)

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

![Once you have downloaded Repetier Host open it up and click printer settings](../../guide-pictures/lXYEynlSkZqODFCK.jpg)

18. Once you have downloaded Repetier Host open it up and click printer settings.

19. Make sure the COM port you have the printer plugged into is selected.

Make sure the Baudrate is **115200.**

![Select connect](../../guide-pictures/ZhENBxslt3ZTu4YI.jpg)

![Select manual control](../../guide-pictures/iFJY4yDeSBqWtPX1.jpg)

20. Select connect

21. Select manual control.

This will then allow the entry of Gcode.

![Enter &quot;M303 C5 [E0] S200&quot; into the terminal](../../guide-pictures/RdqJBNt4rYgC3a1G.jpg)

22. In the terminal type:

```
M303 C5 [E0] S200
```

23. Hit enter

![After it has run through the 5 cycles that were set it will show the Kp, Ki, and Kd values in the dialog box.](../../guide-pictures/wuk3uR6gGugOsbKN.jpg)

24. After it has run through the 5 cycles that were set it will show the Kp, Ki, and Kd values in the dialogue box.

25. Make a note of these.

![Open the Arduino IDE again and find the PID settings in configuration.h](../../guide-pictures/LpdNlTyTEIshnEEn.jpg)

![Replace the old values with the ones you just gained from the PID tune.](../../guide-pictures/IwclPitXPloUBmCE.jpg)

26. Open the Arduino IDE again and find the PID settings in

```
 configuration.h
```

Replace the old values with the ones you just gained from the PID tune.

The values entered here will not necessarily be the same as yours.

![To upload the firmware, select the correct board as shown](../../guide-pictures/rvXf6B2FcOB6CQjK.jpg)

![Select the Correct COM port, this may be a different COM port number](../../guide-pictures/ORArXlmDKJYHItXJ.jpg)

![Click on upload](../../guide-pictures/qFEhBKVP6SVUNuK2.jpg)

27. To upload the firmware, select the correct board as shown.

28. Select the correct COM port, this may be a different COM port number.

29. Click on upload.
