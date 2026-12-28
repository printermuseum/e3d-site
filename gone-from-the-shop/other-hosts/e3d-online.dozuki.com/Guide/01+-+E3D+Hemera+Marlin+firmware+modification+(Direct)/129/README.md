<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210302232226/https://e3d-online.dozuki.com/Guide/01+-+E3D+Hemera+Marlin+firmware+modification+(Direct)/129 from 2021-03-02. Text and pictures belong to E3D-Online Ltd.

# 01 - E3D Hemera Marlin firmware modification (Direct) - E3D-Online

# 01 - E3D Hemera Marlin firmware modification (Direct)

* Favorites: 1
* Completions: 9

![01 - E3D Hemera Marlin firmware modification (Direct)](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/guide/NoImage_592x444.jpg)

Difficulty

Moderate

Steps

16

Time Required

[Suggest a time](https://e3d-online.dozuki.com/Guide/intro/meta/129)??

Sections

1

* [01 - E3D Hemera Marlin firmware modification (Direct)](#s1485)
  16 steps

Flags

0

* [Back03 - Hemera Firmware Modifications](../../../c/Hemera_Firmware_Modifications/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/129)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/129/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/129)
* Embed This Guide

- ## [**Step 1** 01 - E3D Hemera Marlin firmware modification (Direct)](#s1485)

  * Download the Marlin firmware Source files for your specific printer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/129/1485)
- ## [**Step 2** Marlin.ino](#s1486)

  ![Look for the Marlin.ino file inside the folder.](../../../../../../help-centre/guide-pictures/DTPbQlDdYhWPtEi3.jpg)

  * Look for the Marlin.ino file inside the folder.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/129/1486)
- ## [**Step 3** Check](#s1487)

  * Check to make sure you have selected the correct board.
  * You made need to contact your printer manufacturer if you are unsure.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/129/1487)
- ## [**Step 4** Configuration.h](#s1488)

  ![Select the configuration.h tab.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Select the configuration.h tab.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/129/1488)
- ## [**Step 5** Thermal settings](#s1489)

  ![Scroll down until you find the Thermal settings.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![You should see #define TEMP_SENSOR_0 X](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Scroll down until you find the Thermal settings.
  * You should see #define TEMP\_SENSOR\_0 X
  * This needs to be changed to #define TEMP\_SENSOR\_0 5
  * This means you are changing the temperautrte sensor type to a 100K thermistor - ATC Semitec 104GT-2 (Used in ParCan & J-Head) (4.7k pullup).
  * If you skip this step the temperature will not be read correctly.
  * In this case X refers to whatever parameter you may have set.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/129/1489)
- ## [**Step 6**](#s1490)

  ![Scroll down a bit further and you will find. the minimum and maximum temperate settings.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Scroll down a bit further and you will find. the minimum and maximum temperate settings.
  * Marlin has a -15° restriction on the maximum temperature able to be set on the LCD, so in order to hot tighten at 285°C you will need to set the max temperature to 300°C.
  * Never exceed 285°C when using the thermistor with Hemera

  [Edit](https://e3d-online.dozuki.com/Guide/edit/129/1490)
- ## [**Step 7**](#s1491)

  ![Make sure thermal runaway protection is enabled.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Make sure thermal runaway protection is enabled.
  * If you see // in front of the #define remove them to enable.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/129/1491)
- ## [**Step 8**](#s1492)

  ![Scroll down to the movement settings.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![You will need to change the esteps per mm value from X to 409.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Scroll down to the movement settings.
  * You will need to change the esteps per mm value from X to 409.
  * You can further calibrate the esteps per mm later if need be.
  * This figure is based on a x16 microstepping value.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/129/1492)
- ## [**Step 9**](#s1493)

  * You can now select upload to load the modified firmware.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/129/1493)
- ## [**Step 10** PID](#s1494)

  * In order to make sure the temperature reading is as stable as possible it is important to PID tune the setup.
  * The easiest way to do this is to use Repetier Host.
  * Repetier Host can be downloaded here: <https://www.repetier.com/>
  * Only run a PID tune after you have uploaded the new thermal settings to your printer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/129/1494)
- ## [**Step 11**](#s1495)

  ![Once you have downloaded Repetier Host open it up and click printer settings](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Once you have downloaded Repetier Host open it up and click printer settings
  * Make sure the COM port you have the printer plugged into is selected.
  * Make sure the Baudrate is 115200

  [Edit](https://e3d-online.dozuki.com/Guide/edit/129/1495)
- ## [**Step 12**](#s1496)

  ![Select connect.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Select manual control.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Select connect.
  * Select manual control.
  * This will then allow the entry of Gcode.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/129/1496)
- ## [**Step 13**](#s1497)

  ![M303 C5 [E0] S200](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * M303 C5 [E0] S200
  * Enter the above code into the terminal.
  * Press enter.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/129/1497)
- ## [**Step 14**](#s1498)

  ![After it has run through the 5 cycles that were set it will show the Kp,Ki, and Kd values in the dialog box.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * After it has run through the 5 cycles that were set it will show the Kp,Ki, and Kd values in the dialog box.
  * Make a note of these values.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/129/1498)
- ## [**Step 15**](#s1499)

  ![Open the Arduino IDE again and find the PID settings in configuration.h](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Replace the old values with the ones you just gained from the PID tune.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Open the Arduino IDE again and find the PID settings in configuration.h
  * Replace the old values with the ones you just gained from the PID tune.
  * The values entered here will not necessarily be the same as yours.
  * Select upload to load the new settings.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/129/1499)
- ## [**Step 16**](#s1500)

  ![If you get an error saying can't connect to board you will need to disconnect your printer from repetier host and then try again.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * If you get an error saying can't connect to board you will need to disconnect your printer from repetier host and then try again.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/129/1500)

Almost done!

Finish Line

[Cancel: I did not complete this guide.](#)

9 other people completed this guide.

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
