<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210507213710/https://e3d-online.dozuki.com/Guide/Chimera+Marlin+Configuration/31 from 2021-05-07. Text and pictures belong to E3D-Online Ltd.

# Chimera Marlin Configuration - E3D-Online

# Chimera Marlin Configuration

* Favorites: 0
* Completions: 2

![Chimera Marlin Configuration](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/UpLZXVn3sLqhNiwI.medium)

Difficulty

Easy

Steps

8

Time Required

00:10:00

Sections

1

* [Chimera Marlin Configuration](#s273)
  8 steps

Flags

0

* [BackChimera Firmware Guides](../../../c/Chimera_Firmware_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/31)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/31/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/31)
* Embed This Guide

- ## [**Step 1** Download Marlin](#s273)

  * First things first: you're going to need a copy of Marlin.
  * If you are upgrading an existing 3D printer to use a V6 HotEnd, you should try to get a copy of your current firmware from your printer's manufacturer.
  * If you're building a new printer, or simply want to upgrade to the latest version of Marlin, download it at <http://marlinfw.org/meta/download/>
  * If you download a fresh version of Marlin you'll have to configure more settings than the ones mentioned in this guide so that it will work well with your printer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/31/273)
- ## [**Step 2** Download Arduino](#s274)

  ![Almost all printers use Arduino IDE to upload fresh firmware, so download it at https://www.arduino.cc/en/Main/Software](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/VSscVTDHPoArnRZ1.medium)

  * Almost all printers use Arduino IDE to upload fresh firmware, so download it at <https://www.arduino.cc/en/Main/Software>

  [Edit](https://e3d-online.dozuki.com/Guide/edit/31/274)
- ## [**Step 3** Open Marlin in Arduino](#s275)

  * Unzip Marlin from the zip file you downloaded and put the resulting folder anywhere on your computer for safe keeping.
  * Inside this folder, navigate to the Marlin sub-folder, and open the `Marlin.ino` file. This should open every file in Marlin.
  * Find the `Configuration.h` file

  [Edit](https://e3d-online.dozuki.com/Guide/edit/31/275)
- ## [**Step 4** Update Number of Extruders](#s280)

  ![In the configuration file, find the extruder section, and set the number of extruders to two, by updating the following line: #define EXTRUDERS 2](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * In the configuration file, find the extruder section, and set the number of extruders to two, by updating the following line: `#define EXTRUDERS 2`

  [Edit](https://e3d-online.dozuki.com/Guide/edit/31/280)
- ## [**Step 5** Thermistor Settings](#s276)

  ![In the configuration.h file, find the Thermal Settings section. Below the comments you'll find the settings for the types of thermistors your printer uses. (Typically there will be one per hotend and one more if you have a heated bed.)](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![If you're installing your Chimeras your only hotend, change the first two highlighted line to: #define TEMP_SENSOR_0 5 and #define TEMP_SENSOR_1 5 respectively.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * In the `configuration.h` file, find the `Thermal Settings` section. Below the comments you'll find the settings for the types of thermistors your printer uses. (Typically there will be one per hotend and one more if you have a heated bed.)
  * If you're installing your Chimeras your only hotend, change the first two highlighted line to: `#define TEMP_SENSOR_0 5` and `#define TEMP_SENSOR_1 5` respectively.
  * If you're replacing an existing hotend or have multiple hotends, adjust whichever line corresponds to the tool number that you're changing (they start counting from `0`)

  [Edit](https://e3d-online.dozuki.com/Guide/edit/31/276)
- ## [**Step 6** Set Maximum Temperature](#s277)

  ![While the metal of your new Chimera HotEnd can withstand very high temperatures, your thermistor can only go up to around 285°C for extended periods.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * While the metal of your new Chimera HotEnd can withstand very high temperatures, your thermistor can only go up to around 285°C for extended periods.
  * Set that as your maximum temperature by changing the first highlighted line to: `#define HEATER_0_MAXTEMP 285` (or adjust the line corresponding to the hotend you're changing.)
  * Repeat for HEATER\_1\_MAXTEMP.
  * The Max settable temperature on the LCD is 15 less than the max temperature, you will need to set the max temperature to 300°C in the firmware in order to hot tighten at 285°C.
  * Remember to change the max temperature back to 285°C after you have hot tightened.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/31/277)
- ## [**Step 7** Set Minimum Temperature](#s278)

  ![For safety it is strongly recommended to make sure that your printer detects if the thermistor stops sending correct temperatures for any reason.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * For safety it is strongly recommended to make sure that your printer detects if the thermistor stops sending correct temperatures for any reason.
  * Set the two highlighted lines to: `#define HEATER_0_MINTEMP 5` and `#define HEATER_1_MINTEMP 5` respectively
  * In newer versions of Marlin there are other features such as Thermal Runaway Protection that might be useful as well, though they are typically on by default.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/31/278)
- ## [**Step 8** Upload Firmware](#s279)

  * Upload the new firmware to your electronics as you normally would. Typically this means plugging in your printer to your computer, selecting the correct COM port and board type, and pressing the upload button.
  * If you're unsure of how to update your printer's firmware, check with its manufacturer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/31/279)

Almost done!

Head back to the [Chimera page](https://e3d-online.dozuki.com/Guide/Chimera+Hot+Side/11#s152) to finish the last few steps before you start printing.

Conclusion

Head back to the [Chimera page](https://e3d-online.dozuki.com/Guide/Chimera+Hot+Side/11#s152) to finish the last few steps before you start printing.

[Cancel: I did not complete this guide.](#)

2 other people completed this guide.

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
