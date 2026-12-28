<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210412024102/https://e3d-online.dozuki.com/Guide/Hemera+Ender+3+firmware+modifications/115 from 2021-04-12. Text and pictures belong to E3D-Online Ltd.

# Hemera Ender 3 firmware modifications - E3D-Online

# Hemera Ender 3 firmware modifications

* Favorites: 0
* Completions: 3

![Hemera Ender 3 firmware modifications](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/wOwR6CYVlf5fBqHi.medium)

Difficulty

Moderate

Steps

29

Time Required

[Suggest a time](https://e3d-online.dozuki.com/Guide/intro/meta/115)??

Sections

1

* [Hemera Ender 3 firmware modifications](#s1296)
  29 steps

Flags

0

* [Back03 - Hemera Firmware Modifications](../../../c/Hemera_Firmware_Modifications/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/115)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/115/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/115)
* Embed This Guide

### Tools

* [Arduino IDE](https://www.arduino.cc/)
* [Computer](https://e3d-online.dozuki.com/Item/Computer)
* [Arduino Uno](https://e3d-online.dozuki.com/Item/Arduino_Uno)

### Parts

No parts specified.

- ## [**Step 1** Hemera Ender 3 firmware modifications](#s1296)

  * As you may or may not be aware the stock ender 3 main board doesn't include a boot loader.
  * A bootloader allows you to connect your printer to the computer and upload new firmware.
  * The first thing that needs to be done is upload a bootloader to allow you to connect to the Ender 3 via USB connection.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1296)
- ## [**Step 2** Gather Parts.](#s1297)

  ![Gather:](../../../../../../help-centre/guide-pictures/IXYpfHWwjmvXYgnA.jpg)

  * Gather:
  * x1 Arduino Uno
  * x1 USB printer cable.
  * x5 Female to female DUPONT jumper wires.
  * x1 Female to male DUPONT jumper wire.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1297)
- ## [**Step 3** Connect the Arduino to the computer.](#s1323)

  ![Insert the printer cable end into the Arduino and the USB end into the computer.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![Insert the printer cable end into the Arduino and the USB end into the computer.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Insert the printer cable end into the Arduino and the USB end into the computer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1323)
- ## [**Step 4**](#s1298)

  ![Open a blank Arduino IDE page.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![Select file - Examples - Arduino ISP - Arduino ISP](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Open a blank Arduino IDE page.
  * Select file - Examples - Arduino ISP - Arduino ISP

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1298)
- ## [**Step 5**](#s1299)

  ![Select Tools - Boards - Arduino Uno](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![Select Tools - Port - then select the COM port the arduino uno is connected to (the COM number may be a different for you)](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![Select Programmer - Arduino as ISP](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Select Tools - Boards - Arduino Uno
  * Select Tools - Port - then select the COM port the arduino uno is connected to (the COM number may be a different for you)
  * Select Programmer - Arduino as ISP

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1299)
- ## [**Step 6**](#s1301)

  * Press upload to set the Arduino up as a programmer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1301)
- ## [**Step 7** Jumper wires.](#s1321)

  ![Connect the Arduino Uno to the Ender 3 main board using the jumper wires.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Connect the Arduino Uno to the Ender 3 main board using the jumper wires.
  * Please note the light blue pin (bottom left when looking at the diagram) connects to the number 10 pin on the Arduino.
  * Match the orientation of the two ISP pins , ie make sure you are referencing ISCP/ISP mark on the boards to make sure you are connecting in the right order.
  * Use the female to female jumpers for the RED, BLUE, GREEN, YELLOW, and PURPLE pins.
  * Use the male to female jumper for the LIGHT BLUE pins.
  * The colours of the wires do not matter they are just here to highlight the importance of matching the pins.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1321)
- ## [**Step 8**](#s1325)

  ![You will need to install a custom board called a Sanguino board in order for the IDE to send the bootloader and firmware to the board.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * You will need to install a custom board called a Sanguino board in order for the IDE to send the bootloader and firmware to the board.
  * Select File - Preferences
  * Paste "[https://raw.githubusercontent.com/Lauszu...](https://raw.githubusercontent.com/Lauszus/Sanguino/master/package_lauszus_sanguino_index.json%22 "https://raw.githubusercontent.com/Lauszus/Sanguino/master/package_lauszus_sanguino_index.json&quot;") into the Additional Boards Manager Urls box.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1325)
- ## [**Step 9**](#s1326)

  ![Select Tools - Boards - Boards Manager](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![Type &quot;San&quot; into the search box and you should see Sanguino by Kristian Sloth Lauszus](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![Select install.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Select Tools - Boards - Boards Manager
  * Type "San" into the search box and you should see Sanguino by Kristian Sloth Lauszus
  * Select install.
  * You should now see Sanguino under Tools - Boards.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1326)
- ## [**Step 10**](#s1322)

  * Select Tools - Boards Sanguino
  * Tools - Processor - AT mega 1284 or AT mega 1284P (16 MHz)
  * Tools - Programmer - Arduino as ISP.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1322)
- ## [**Step 11**](#s1324)

  ![Select Tools - Burn bootloader.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Select Tools - Burn bootloader.
  * Your Ender 3 board should now have a bootloader.
  * From now on you should be able to connect the Ender 3 to the computer via the mini USB cable.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1324)
- ## [**Step 12** Prepare](#s1193)

  * Download the Ender 3 Marlin firmware Source files. [https://creality.com/download/source-cod...](https://creality.com/download/source-code_c0001 "https://creality.com/download/source-code_c0001")

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1193)
- ## [**Step 13**](#s1327)

  ![The file you open is the Marlin.ino file](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * The file you open is the Marlin.ino file

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1327)
- ## [**Step 14** Install u8glib](#s1300)

  ![You may find you don't have the u8glib library installed. Download the .zip file from: https://bintray.com/olikraus/u8glib/Ardu...](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![Paste the .zip file into the arduino - library folder.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * You may find you don't have the u8glib library installed. Download the .zip file from: [https://bintray.com/olikraus/u8glib/Ardu...](https://bintray.com/olikraus/u8glib/Arduino "https://bintray.com/olikraus/u8glib/Arduino")
  * Paste the .zip file into the arduino - library folder.
  * If you don't get an error message when verifying the stock ender 3 marlin firmware you can skip this step.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1300)
- ## [**Step 15**](#s1295)

  ![Select Tools - Boards - Sanguino.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![Select Tools - Processor - ATmega 1284 or AT1284P (16 MHz)](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Select Tools - Boards - Sanguino.
  * Select Tools - Processor - ATmega 1284 or AT1284P (16 MHz)
  * Select Tools - Programmer - AVRISP mkII
  * The COM port should be the com port the board is connected to.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1295)
- ## [**Step 16** Actual modifications.](#s1302)

  ![select the configuration.h tab.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * select the configuration.h tab.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1302)
- ## [**Step 17**](#s1303)

  ![Scroll down until you find the Thermal settings.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![You should see #define TEMP_SENSOR_0 1](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Scroll down until you find the Thermal settings.
  * You should see #define TEMP\_SENSOR\_0 1
  * This needs to be changed to #define TEMP\_SENSOR\_0 5
  * This means you are changing the temperautrte sensor type to a 100K thermistor - ATC Semitec 104GT-2 (Used in ParCan & J-Head) (4.7k pullup)
  * If you skip this step the temperature will not be read correctly.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1303)
- ## [**Step 18**](#s1304)

  ![Scroll down a bit further and you will find. The minimum and maximum temperate settings.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Scroll down a bit further and you will find. The minimum and maximum temperate settings.
  * Marlin has a -15° restriction on the maximum temperature able to be set on the LCD, so in order to hot tighten at 285°C you will need to set the max temperature to 300°C
  * Never exceed 285°C when using the thermistor with Hemera

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1304)
- ## [**Step 19**](#s1305)

  ![Make sure thermal runaway protection is enabled.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Make sure thermal runaway protection is enabled.
  * If you see // in front of the #define remove them to enable.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1305)
- ## [**Step 20**](#s1306)

  ![scroll down to the movement settings.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![you will need to change the esteps per mm value from 'x' to 409](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * scroll down to the movement settings.
  * you will need to change the esteps per mm value from 'x' to 409
  * You can further calibrate the esteps per mm later if need be.
  * 'x' refers to the number that your printer currently uses.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1306)
- ## [**Step 21**](#s1780)

  ![In order for the 0,0,0 position to be in the bottom left hand corner of the bed you need to enter a Y min offset so that after it homes to the limit switch it moves to the corner of the bed before starting a print.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * In order for the 0,0,0 position to be in the bottom left hand corner of the bed you need to enter a Y min offset so that after it homes to the limit switch it moves to the corner of the bed before starting a print.
  * In my case the nozzle was 23 mm away from the corner when it homed so I added -23.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1780)
- ## [**Step 22**](#s1328)

  * You can now select upload to load the modified firmware.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1328)
- ## [**Step 23** PID](#s1332)

  * In order to make sure the temperature reading is as stable as possible it is important to PID tune the setup.
  * The easiest way to do this is to use Repetier Host.
  * Repetier Host can be downloaded here: <https://www.repetier.com/>
  * Only run a PID tune after you have uploaded the new thermal settings to the Ender 3.
  * Make sure you PID tune at the same temperature you will be printing at.
  * Make sure you have the part cooling fan turned on and at the same speed you will be using when printing.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1332)
- ## [**Step 24**](#s1333)

  ![Once you have downloaded Repetier Host open it up and click printer settings](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Once you have downloaded Repetier Host open it up and click printer settings
  * Make sure the COM port you have the printer plugged into is selected.
  * Make sure the Baudrate is 115200

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1333)
- ## [**Step 25**](#s1334)

  ![Select connect](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![Select manual control.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Select connect
  * Select manual control.
  * This will then allow the entry of Gcode

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1334)
- ## [**Step 26**](#s1335)

  ![M303 C5 [E0] S200](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * M303 C5 [E0] S200
  * Enter the above code into the terminal
  * hit enter.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1335)
- ## [**Step 27**](#s1336)

  ![After it has run through the 5 cycles that were set it will show the Kp,Ki, and Kd values in the dialog box.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * After it has run through the 5 cycles that were set it will show the Kp,Ki, and Kd values in the dialog box.
  * Make a note of these values.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1336)
- ## [**Step 28**](#s1337)

  ![open the Arduino IDE again and find the PID settings in configuration.h](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![Replace the old values with the ones you just gained from the PID tune.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * open the Arduino IDE again and find the PID settings in configuration.h
  * Replace the old values with the ones you just gained from the PID tune.
  * The values entered here will not necessarily be the same as yours.
  * Select upload to load the new settings.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1337)
- ## [**Step 29**](#s1338)

  ![If you get an error saying can't connect to board you will need to disconnect the Ender 3 from repetier host and then try again.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * If you get an error saying can't connect to board you will need to disconnect the Ender 3 from repetier host and then try again.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/115/1338)

Almost done!

Finish Line

[Cancel: I did not complete this guide.](#)

3 other people completed this guide.

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
