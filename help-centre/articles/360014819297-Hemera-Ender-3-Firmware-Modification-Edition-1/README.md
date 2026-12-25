<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20251010224243/https://e3d-online.zendesk.com/hc/en-us/articles/360014819297-Hemera-Ender-3-Firmware-Modification-Edition-1 from 2025-10-10. Text and pictures belong to E3D-Online Ltd.

# Hemera Ender 3 Firmware Modification (Edition 1) – E3D Help Centre

**Burning the Bootloader**

1.  As you may or may not be aware the stock Ender 3 mainboard doesn't include a boot loader.

A bootloader allows you to connect your printer to the computer and upload new firmware.

The first thing that needs to be done is to upload a bootloader to allow you to connect to the Ender 3 via USB connection.

![Gather:](../../guide-pictures/IXYpfHWwjmvXYgnA.jpg)

2. Gather:

x1 Arduino Uno

x1 USB printer cable.

x5 Female to female DUPONT jumper wires.

x1 Female to male DUPONT jumper wire.

![Insert the printer cable end into the Arduino and the USB end into the computer.](../../guide-pictures/itrKUtYxD2TleRoE.jpg)

![Insert the printer cable end into the Arduino and the USB end into the computer.](../../guide-pictures/ZiRTVMRrbvKbICh5.jpg)

3. Insert the printer cable end into the Arduino and the USB end into the computer.

![Open a blank Arduino IDE page.](../../guide-pictures/YmbZGYNUmXGGGQIG.jpg)

![Select file - Examples - Arduino ISP - Arduino ISP](../../guide-pictures/gvdxQuo4IyEMckKb.jpg)

4. Open a blank Arduino IDE page.

```
Select file - Examples - Arduino ISP - Arduino ISP
```

![Select Tools - Boards - Arduino Uno](../../guide-pictures/S5ZqZTfVIaFBUfxx.jpg)

![Select Tools - Port - then select the COM port the arduino uno is connected to (the COM number may be a different for you)](../../guide-pictures/ukwDJCDHMyYTTB1y.jpg)

![Select Programmer - Arduino as ISP](../../guide-pictures/1DHrADL1U62Soolq.jpg)

5. Select Tools - Boards - Arduino Uno

6. Select Tools - Port - then select the COM port the arduino uno is connected to (the COM number may        be a different for you)

7. Select Programmer - Arduino as ISP

8. Press upload to set the Arduino up as a programmer.

![Connect the Arduino Uno to the Ender 3 main board using the jumper wires.](../../guide-pictures/K2E6OOJXNBH3SBQR.jpg)

9.  Connect the Arduino Uno to the Ender 3 main board using the jumper wires.

Please note the light blue pin (bottom left when looking at the diagram) connects to the number 10 pin on the Arduino.

10. Match the orientation of the two ISP pins , ie make sure you are referencing ISCP/ISP mark on the              boards to make sure you are connecting in the right order.

11. Use the female to female jumpers for the RED, BLUE, GREEN, YELLOW, and PURPLE pins.

12. Use the male to female jumper for the LIGHT BLUE pins.

13. The colours of the wires **do not** matter they are just here to highlight the importance of matching the        pins.

![You will need to install a custom board called a Sanguino board in order for the IDE to send the bootloader and firmware to the board.](../../guide-pictures/S3VAUMTHUcwLanjM.jpg)

14. You will need to install a custom board called a Sanguino board in order for the IDE to send the                 bootloader and firmware to the board.

```
Select File - Preferences
```

15. Paste "[https://raw.githubusercontent.com/Lauszu...](https://raw.githubusercontent.com/Lauszus/Sanguino/master/package_lauszus_sanguino_index.json%22 "https://raw.githubusercontent.com/Lauszus/Sanguino/master/package_lauszus_sanguino_index.json&quot;") into the Additional Boards Manager Urls box.

![Select Tools - Boards - Boards Manager](../../guide-pictures/K2nCxQkfRyACMCJY.jpg)

![Type &quot;San&quot; into the search box and you should see Sanguino by Kristian Sloth Lauszus](../../guide-pictures/2tcY4NPHASAGkrmD.jpg)

![Select install.](../../guide-pictures/X15HAFG1i23eg2Kg.jpg)

16. Select Tools - Boards - Boards Manager

 Type "San" into the search box and you should see Sanguino by Kristian Sloth Lauszus

17. Select install.

You should now see Sanguino under Tools - Boards.

18. Select Tools - Boards Sanguino

Tools - Processor - AT mega 1284 or AT mega 1284P (16 MHz)

Tools - Programmer - Arduino as ISP.

![Select Tools - Burn bootloader.](../../guide-pictures/YThRyHXukvSeuTKQ.jpg)

19. Select Tools - Burn bootloader.

Your Ender 3 board should now have a bootloader.

From now on you should be able to connect the Ender 3 to the computer via the mini USB cable.

**Firmware Upload**

20. Download the Ender 3 Marlin firmware Source files. [https://creality.com/download/source-cod...](https://creality.com/download/source-code_c0001 "https://creality.com/download/source-code_c0001")

![The file you open is the Marlin.ino file](../../guide-pictures/iByMlHPt2knHyU31.jpg)

21. The file you open is the Marlin.ino file

![You may find you don't have the u8glib library installed. Download the .zip file from: https://bintray.com/olikraus/u8glib/Ardu...](../../guide-pictures/4E2S3DVegoQst1eK.jpg)

![Paste the .zip file into the arduino - library folder.](../../guide-pictures/y2AELy6KIxFHkqeN.jpg)

22. You may find you don't have the u8glib library installed. Download the .zip file                                              from: [https://bintray.com/olikraus/u8glib/Ardu...](https://bintray.com/olikraus/u8glib/Arduino "https://bintray.com/olikraus/u8glib/Arduino")

23. Paste the .zip file into the arduino - library folder.

If you don't get an error message when verifying the stock ender 3 marlin firmware you can skip this step.

![Select Tools - Boards - Sanguino.](../../guide-pictures/YUK6KNdYu4WvdtGp.jpg)

![Select Tools - Processor - ATmega 1284 or AT1284P (16 MHz)](../../guide-pictures/ACfapRGc4FyqkkOg.jpg)

24. Select Tools - Boards - Sanguino.

25. Select Tools - Processor - ATmega 1284 or AT1284P (16 MHz)

26. Select Tools - Programmer - AVRISP mkII

27. The COM port should be the com port the board is connected to.

![select the configuration.h tab.](../../guide-pictures/1rZXmbGTeeTONU44.jpg)

28. select the tab:

```
configuration.h
```

![Scroll down until you find the Thermal settings.](../../guide-pictures/ZYSB3ZRTj5RQkyhP.jpg)

![You should see #define TEMP_SENSOR_0 1](../../guide-pictures/ELZceFWrYrVMCPsn.jpg)

29. Scroll down until you find the Thermal settings.

You should see:

```
 #define TEMP_SENSOR_0 1
```

This needs to be changed to:

```
 #define TEMP_SENSOR_0 5
```

This means you are changing the temperature sensor type to a 100K thermistor - ATC Semitec 104GT-2 (Used in ParCan & J-Head) (4.7k pullup)

If you skip this step the temperature will not be read correctly.

![Scroll down a bit further and you will find. The minimum and maximum temperate settings.](../../guide-pictures/Bu6OvWkXuxFZRGJh.jpg)

30. Scroll down a bit further and you will find. The minimum and maximum temperate settings.

Marlin has a **-15°** restriction on the maximum temperature able to be set on the LCD, so in order to hot tighten at **285°C** you will need to set the max temperature to **300°C**

Never exceed **285°C** when using the thermistor with Hemera

![Make sure thermal runaway protection is enabled.](../../guide-pictures/x3KbVQvhHsuYOB3k.jpg)

31. Make sure thermal runaway protection is enabled.

If you see

```
//
```

in front of the

```
 #define
```

remove them to enable.

![scroll down to the movement settings.](../../guide-pictures/btJgUiGSYipDGoSF.jpg)

![you will need to change the esteps per mm value from 'x' to 409](../../guide-pictures/lTjCTyTJZSeTZ1ok.jpg)

32. scroll down to the movement settings.

you will need to change the esteps per mm value from 'x' to **409**

You can further calibrate the esteps per mm later if need be.

'x' refers to the number that your printer currently uses.

![In order for the 0,0,0 position to be in the bottom left hand corner of the bed you need to enter a Y min offset so that after it homes to the limit switch it moves to the corner of the bed before starting a print.](../../guide-pictures/Lj6hKqKMSOWcq24r.jpg)

33. In order for the 0,0,0 position to be in the bottom left hand corner of the bed you need to enter a Y          min offset so that after it homes to the limit switch it moves to the corner of the bed before starting a        print.

In my case the nozzle was 23 mm away from the corner when it homed so I added -23.

34. You can now select upload to load the modified firmware.

**PID**

35. In order to make sure the temperature reading is as stable as possible it is important to PID tune the         setup.

The easiest way to do this is to use Repetier Host.

Repetier Host can be downloaded here: <https://www.repetier.com/>

Only run a PID tune after you have uploaded the new thermal settings to the Ender 3.

![Once you have downloaded Repetier Host open it up and click printer settings](../../guide-pictures/vsiuFDDYKhoqfl2g.jpg)

36. Once you have downloaded Repetier Host open it up and click printer settings

Make sure the COM port you have the printer plugged into is selected.

Make sure the Baudrate is **115200**

**![Select connect](../../guide-pictures/Xqcft6iuvMmmHcTC.jpg)**

**![Select manual control.](../../guide-pictures/KmSi6QVXgPfunPx3.jpg)**

37. Select connect

38. Select manual control.

This will then allow the entry of Gcode

![M303 C5 [E0] S200](../../guide-pictures/X5kTblQgeRfVIZQt.jpg)

39. Enter the following code into the terminal:

```
M303 C5 [E0] S200
```

Press enter.

![After it has run through the 5 cycles that were set it will show the Kp,Ki, and Kd values in the dialog box.](../../guide-pictures/l1mEJqeh42Lqfmwj.jpg)

40. After it has run through the 5 cycles that were set it will show the Kp, Ki, and Kd values in the                     dialogue box.

Make a note of these values.

![open the Arduino IDE again and find the PID settings in configuration.h](../../guide-pictures/VEIZBLa5iPVqGLMG.jpg)

![Replace the old values with the ones you just gained from the PID tune.](../../guide-pictures/WLGWVmQVGYVvqaRX.jpg)

41. Open the Arduino IDE again and find the PID settings in

```
 configuration.h
```

Replace the old values with the ones you just gained from the PID tune.

The values entered here will not necessarily be the same as yours.

42. Select upload to load the new settings.
