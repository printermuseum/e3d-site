<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210305000414/https://e3d-online.dozuki.com/Guide/Hemera+Artillery+(Evnovo)+Sidewinder+X1+Firmware+Modification/121 from 2021-03-05. Text and pictures belong to E3D-Online Ltd.

# Hemera Artillery (Evnovo) Sidewinder X1 Firmware Modification - E3D-Online

# Hemera Artillery (Evnovo) Sidewinder X1 Firmware Modification

* Favorites: 0
* Completions: 4

![Hemera Artillery (Evnovo) Sidewinder X1 Firmware Modification](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/CWAGIMBI3J3swsLp.medium)

Difficulty

Moderate

Steps

16

Time Required

00:30:00

Sections

1

* [Hemera Artillery (Evnovo) Sidewinder X1 Firmware Modification](#s1406)
  16 steps

Flags

0

* [Back03 - Hemera Firmware Modifications](../../../c/Hemera_Firmware_Modifications/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/121)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/121/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/121)
* Embed This Guide

- ## [**Step 1** Firmware Download](#s1406)

  ![Go to http://artillery3d.com](../../../../../../help-centre/guide-pictures/oGDIdFb6xaSP6va4.jpg)

  * Go to <http://artillery3d.com>
  * In the support section, locate the "Sidewinder X1 Firmware"
  * Click on "Download Files"

  [Edit](https://e3d-online.dozuki.com/Guide/edit/121/1406)
- ## [**Step 2**](#s1407)

  ![Once the firmware has downloaded, unzip the files](../../../../../../help-centre/guide-pictures/DjSASfIPAvTlEIUE.jpg)

  * Once the firmware has downloaded, unzip the files

  [Edit](https://e3d-online.dozuki.com/Guide/edit/121/1407)
- ## [**Step 3** Arduino IDE](#s1408)

  ![If you haven’t already, download the latest version of Arduino IDE from: https://www.arduino.cc/en/main/software](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * If you haven’t already, download the latest version of Arduino IDE from: <https://www.arduino.cc/en/main/software>

  [Edit](https://e3d-online.dozuki.com/Guide/edit/121/1408)
- ## [**Step 4**](#s1409)

  ![Open the Marlin.ino file located in the Marlin directory of the Sidewinder X1 firmware folder which you download by double-clicking on it](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![This will launch Arduino IDE with the Sidewinder firmware pre-loaded](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Once loaded, select the &quot;Configuration.h&quot; tab](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Open the Marlin.ino file located in the Marlin directory of the Sidewinder X1 firmware folder which you download by double-clicking on it
  * This will launch Arduino IDE with the Sidewinder firmware pre-loaded
  * Once loaded, select the "Configuration.h" tab

  [Edit](https://e3d-online.dozuki.com/Guide/edit/121/1409)
- ## [**Step 5** Temperature Sensor](#s1410)

  ![Scroll down until you find the Thermal settings section](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![You should see a line that reads #define TEMP_SENSOR_0 1](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Scroll down until you find the Thermal settings section
  * You should see a line that reads #define TEMP\_SENSOR\_0 1
  * Change the last number of that line to 5 instead of 1. It should read "#define TEMP\_SENSOR\_0 5"
  * This means you are changing the temperature sensor type to a 100K thermistor - ATC Semitec 104GT-2 (Used in ParCan & J-Head) (4.7k pullup). If you skip this step the temperature will not be read correctly

  [Edit](https://e3d-online.dozuki.com/Guide/edit/121/1410)
- ## [**Step 6** Maximum Temperature](#s1411)

  ![Scroll down a bit further and you will find the minimum and maximum temperate settings](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![You should find a line that read &quot;#define HEATER_0_MAXTEMP 275&quot;](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Scroll down a bit further and you will find the minimum and maximum temperate settings
  * You should find a line that read "#define HEATER\_0\_MAXTEMP 275"
  * Change the last 3 digits to 300 - "#define HEATER\_0\_MAXTEMP 300"
  * Marlin has a -15° restriction on the maximum temperature able to be set on the LCD, so in order to hot tighten at 285°C you will need to set the max temperature to 300°C. Never exceed 285°C when using the thermistor with Hermes

  [Edit](https://e3d-online.dozuki.com/Guide/edit/121/1411)
- ## [**Step 7** Thermal Runaway](#s1412)

  ![Whenever modifying any firmware, always make sure that Thermal Runaway is enabled](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Whenever modifying any firmware, always make sure that Thermal Runaway is enabled
  * Scroll down until you find the line that reads "#define THERMAL\_PROTECTION\_HOTENDS"
  * If that line, and the one underneath it have "//" in the begining of the string, remove them to enable Thermal Runaway protection

  [Edit](https://e3d-online.dozuki.com/Guide/edit/121/1412)
- ## [**Step 8** E-Steps](#s1413)

  ![Scroll down to the line that reads &quot;#define DEFAULT_AXIS_STEPS_PER_UNIT   { 80.121, 80.121, 399.778, 445 }&quot;](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Change the last 3 digits to 409 in order to set the correct steps for the Hermes extruder](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Scroll down to the line that reads "#define DEFAULT\_AXIS\_STEPS\_PER\_UNIT { 80.121, 80.121, 399.778, 445 }"
  * Change the last 3 digits to 409 in order to set the correct steps for the Hermes extruder
  * The line should now read: "#define DEFAULT\_AXIS\_STEPS\_PER\_UNIT { 80.121, 80.121, 399.778, 409 }"

  [Edit](https://e3d-online.dozuki.com/Guide/edit/121/1413)
- ## [**Step 9** Stepper Direction](#s1414)

  ![Since the Hemera is geared, it translates into the final gear rotating the opposite direction from the stock extruder, so the direction needs to be inverted](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Locate the line that reads &quot;#define INVERT_E0_DIR false&quot;](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Since the Hemera is geared, it translates into the final gear rotating the opposite direction from the stock extruder, so the direction needs to be inverted
  * Locate the line that reads "#define INVERT\_E0\_DIR false"
  * Change the word "false" to "true" using only lowercase letters
  * The line should now read "#define INVERT\_E0\_DIR true"

  [Edit](https://e3d-online.dozuki.com/Guide/edit/121/1414)
- ## [**Step 10**](#s1415)

  * In order to make sure the temperature reading is as stable as possible it is important to PID tune the setup.
  * The easiest way to do this is to use Repetier Host.
  * Repetier Host can be downloaded here: <https://www.repetier.com/>
  * Only run a PID tune after you have uploaded the new thermal settings to the Sidewinder X1.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/121/1415)
- ## [**Step 11**](#s1416)

  ![Once you have downloaded Repetier Host open it up and click printer settings](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Once you have downloaded Repetier Host open it up and click printer settings
  * Make sure the COM port you have the printer plugged into is selected.
  * Make sure the Baudrate is 115200

  [Edit](https://e3d-online.dozuki.com/Guide/edit/121/1416)
- ## [**Step 12**](#s1417)

  ![Select connect](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Select manual control](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Select connect
  * Select manual control
  * This will then allow the entry of Gcode

  [Edit](https://e3d-online.dozuki.com/Guide/edit/121/1417)
- ## [**Step 13**](#s1418)

  ![Enter &quot;M303 C5 [E0] S200&quot; into the terminal](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Enter "M303 C5 [E0] S200" into the terminal
  * Hit enter

  [Edit](https://e3d-online.dozuki.com/Guide/edit/121/1418)
- ## [**Step 14**](#s1419)

  ![After it has run through the 5 cycles that were set it will show the Kp, Ki, and Kd values in the dialog box.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * After it has run through the 5 cycles that were set it will show the Kp, Ki, and Kd values in the dialog box.
  * Make a note of these.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/121/1419)
- ## [**Step 15**](#s1420)

  ![Open the Arduino IDE again and find the PID settings in configuration.h](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Replace the old values with the ones you just gained from the PID tune.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Open the Arduino IDE again and find the PID settings in configuration.h
  * Replace the old values with the ones you just gained from the PID tune.
  * The values entered here will not necessarily be the same as yours.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/121/1420)
- ## [**Step 16**](#s1421)

  ![To upload the firmware, select the correct board as shown](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Select the Correct COM port, this may be a different COM port number](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Click on upload](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * To upload the firmware, select the correct board as shown
  * Select the Correct COM port, this may be a different COM port number
  * Click on upload

  [Edit](https://e3d-online.dozuki.com/Guide/edit/121/1421)

Almost done!

Finish Line

[Cancel: I did not complete this guide.](#)

4 other people completed this guide.

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
