<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210123203355/https://e3d-online.dozuki.com/Guide/Prusa+i3+MK3+Firmware+Modifications/141 from 2021-01-23. Text and pictures belong to E3D-Online Ltd.

# Prusa i3 MK3 Firmware Modifications - E3D-Online

# Prusa i3 MK3 Firmware Modifications

* Favorites: 0
* Completions: 1

![Prusa i3 MK3 Firmware Modifications](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/qbvaFkI4araCSXMX.medium)

Difficulty

Moderate

Steps

20

Time Required

[Suggest a time](https://e3d-online.dozuki.com/Guide/intro/meta/141)??

Sections

1

* [Prusa i3 MK3 Firmware Modifications](#s1719)
  20 steps

Flags

0

* [Back03 - Hemera Firmware Modifications](../../../c/Hemera_Firmware_Modifications/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/141)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/141/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/141)
* Embed This Guide

## Introduction

Please note:

The change in mounting means the calibration wizards will fail, only calibrate the Z height.

- ## [**Step 1** Prusa i3 MK3 Firmware Modifications](#s1719)

  * Because the Prusa i3 MK3 already uses an E3D HotEnd the firmware change for Hemera consists of changing the E steps per mm and entering new nozzle to probe offset values.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/141/1719)
- ## [**Step 2**](#s1720)

  * Download fresh Prusa i3 MK3 firmware:
  * [https://github.com/prusa3d/Prusa-Firmwar...](https://github.com/prusa3d/Prusa-Firmware "https://github.com/prusa3d/Prusa-Firmware")
  * If you haven't already, also install the Arduino IDE.
  * <https://www.arduino.cc/en/Main/Software>

  [Edit](https://e3d-online.dozuki.com/Guide/edit/141/1720)
- ## [**Step 3**](#s1730)

  ![Connect the Prusa to your Computer.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Connect the Prusa to your Computer.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Connect the Prusa to your Computer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/141/1730)
- ## [**Step 4**](#s1738)

  ![Power on.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Power on.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/141/1738)
- ## [**Step 5**](#s1721)

  ![Navigate to the firmware folder.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Navigate to the firmware folder.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/141/1721)
- ## [**Step 6**](#s1722)

  ![Navigate to the variants folder](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Find the file named &quot;1_75_MK3-EINSy10a-E3Dv6full.h&quot;](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Navigate to the variants folder
  * Find the file named "1\_75\_MK3-EINSy10a-E3Dv6full.h"
  * Rename it to "Configuration\_prusa.h"

  [Edit](https://e3d-online.dozuki.com/Guide/edit/141/1722)
- ## [**Step 7**](#s1723)

  ![Copy and paste the file into the previous firmware folder.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Copy and paste the file into the previous firmware folder.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Copy and paste the file into the previous firmware folder.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/141/1723)
- ## [**Step 8**](#s1731)

  ![Double click to open the Firmware.INO file.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Double click to open the Firmware.INO file.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/141/1731)
- ## [**Step 9**](#s1724)

  ![Click file - preferences.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Paste into the Additional Boards Manager URLs field:](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Click file - preferences.
  * Paste into the Additional Boards Manager URLs field:
  * [https://raw.githubusercontent.com/prusa3...](https://raw.githubusercontent.com/prusa3d/Arduino_Boards/master/IDE_Board_Manager/package_prusa3d_index.json "https://raw.githubusercontent.com/prusa3d/Arduino_Boards/master/IDE_Board_Manager/package_prusa3d_index.json")

  [Edit](https://e3d-online.dozuki.com/Guide/edit/141/1724)
- ## [**Step 10**](#s1725)

  ![Select: Tools - Board - Boards Manager.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Scroll to the bottom and install &quot;Prusa Research AVR MK3 RAMBo EINSy by Prusa research.&quot;](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Select: Tools - Board - Boards Manager.
  * Scroll to the bottom and install "Prusa Research AVR MK3 RAMBo EINSy by Prusa research."

  [Edit](https://e3d-online.dozuki.com/Guide/edit/141/1725)
- ## [**Step 11**](#s1728)

  ![Select Tools - Boards: PrusaResearch EINSY RAMBo](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Select Tools - Boards: PrusaResearch EINSY RAMBo

  [Edit](https://e3d-online.dozuki.com/Guide/edit/141/1728)
- ## [**Step 12**](#s1726)

  ![Find the config.h tab](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Make sure #define LANG_MODE is set to 0, otherwise the screen will not display correctly when the firmware is flashed.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Find the config.h tab
  * Make sure #define LANG\_MODE is set to 0, otherwise the screen will not display correctly when the firmware is flashed.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/141/1726)
- ## [**Step 13**](#s1727)

  ![Navigate to the Configuration_prusa.h tab.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Scroll down to line 429.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Change #define X_PROBE_OFFSET_FROM_EXTRUDER 23 to 54](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Navigate to the Configuration\_prusa.h tab.
  * Scroll down to line 429.
  * Change #define X\_PROBE\_OFFSET\_FROM\_EXTRUDER 23 to 54
  * Change Y\_PROBE\_OFFSET\_FROM\_EXTRUDER 5 to 11

  [Edit](https://e3d-online.dozuki.com/Guide/edit/141/1727)
- ## [**Step 14**](#s1729)

  ![Select the COM port that the Prusa is connected to.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Select the COM port that the Prusa is connected to.
  * Don't worry if your port number is different than shown, any peripherals connected will show up as a COM port, double check device manager if you are unsure which to connect to.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/141/1729)
- ## [**Step 15**](#s1732)

  ![Press upload to flash the firmware.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Press upload to flash the firmware.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/141/1732)
- ## [**Step 16**](#s1733)

  ![Download and Install Proterface.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Download and Install Proterface.
  * <https://www.pronterface.com/>

  [Edit](https://e3d-online.dozuki.com/Guide/edit/141/1733)
- ## [**Step 17**](#s1734)

  ![Check the baudrate is 115200](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Check the baudrate is 115200
  * Check you have the correct COM port selected. (this will be different from computer to computer)
  * Then click connect

  [Edit](https://e3d-online.dozuki.com/Guide/edit/141/1734)
- ## [**Step 18**](#s1735)

  ![Type in M 503 to view the currently stored settings.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Type in M 503 to view the currently stored settings.
  * From this you should see the Esteps per mm is 161.30, unless you have calibrated the Esteps seperatly.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/141/1735)
- ## [**Step 19**](#s1736)

  ![Send M92 E786.5 to the command line.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Send M92 E786.5 to the command line.
  * This should set the E steps to 786.5
  * In order to store that to the EEPROM you need to follow up with a M500 command.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/141/1736)
- ## [**Step 20**](#s1737)

  * This e steps value is a starting point, we recommend running an e step calibration in order to fine tune your printers performance.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/141/1737)

Almost done!

Finish Line

[Cancel: I did not complete this guide.](#)

One other person completed this guide.

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
