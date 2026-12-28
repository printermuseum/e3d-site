<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210507043458/https://e3d-online.dozuki.com/Guide/Lite6+Marlin+Configuration/27 from 2021-05-07. Text and pictures belong to E3D-Online Ltd.

# Lite6 Marlin Configuration - E3D-Online

# Lite6 Marlin Configuration

* Favorites: 0
* Completions: 3

![Lite6 Marlin Configuration](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/UpLZXVn3sLqhNiwI.medium)

Difficulty

Easy

Steps

7

Time Required

00:10:00

Sections

1

* [Lite6 Marlin Configuration](#s252)
  7 steps

Flags

0

* [BackLite6 Firmware Guides](../../../c/Lite6_Firmware_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/27)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/27/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/27)
* Embed This Guide

- ## [**Step 1** Download Marlin](#s252)

  * First things first: you're going to need a copy of Marlin.
  * If you are upgrading an existing 3D printer to use a V6 HotEnd, you should try to get a copy of your current firmware from your printer's manufacturer.
  * If you're building a new printer, or simply want to upgrade to the latest version of Marlin, download it at <http://marlinfw.org/meta/download/>
  * If you download a fresh version of Marlin you'll have to configure more settings than the ones mentioned in this guide so that it will work well with your printer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/27/252)
- ## [**Step 2** Download Arduino](#s253)

  ![Almost all printers use Arduino IDE to upload fresh firmware, so download it at https://www.arduino.cc/en/Main/Software](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/VSscVTDHPoArnRZ1.medium)

  * Almost all printers use Arduino IDE to upload fresh firmware, so download it at <https://www.arduino.cc/en/Main/Software>

  [Edit](https://e3d-online.dozuki.com/Guide/edit/27/253)
- ## [**Step 3** Open Marlin in Arduino](#s254)

  * Unzip Marlin from the zip file you downloaded and put the resulting folder anywhere on your computer for safe keeping.
  * Inside this folder, navigate to the Marlin sub-folder, and open the `Marlin.ino` file. This should open every file in Marlin.
  * Find the `Configuration.h` file

  [Edit](https://e3d-online.dozuki.com/Guide/edit/27/254)
- ## [**Step 4** Thermistor Settings](#s255)

  ![In the configuration.h file, find the Thermal Settings section. Below the comments you'll find the settings for the types of thermistors your printer uses. (Typically there will be one per hotend and one more if you have a heated bed.)](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![If you're installing your Lite6 as your only HotEnd, change the first highlighted line to: #define TEMP_SENSOR_0 5](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * In the `configuration.h` file, find the Thermal Settings section. Below the comments you'll find the settings for the types of thermistors your printer uses. (Typically there will be one per hotend and one more if you have a heated bed.)
  * If you're installing your Lite6 as your only HotEnd, change the first highlighted line to: `#define TEMP_SENSOR_0 5`
  * If you're replacing an existing HotEnd or have multiple HotEnds, adjust whichever line corresponds to the tool number that you're changing (they start counting from 0)

  [Edit](https://e3d-online.dozuki.com/Guide/edit/27/255)
- ## [**Step 5** Set Maximum Temperature](#s256)

  ![While the metal of your new V6 hotend can withstand very high temperatures, the PTFE lining of your Lite6 can only go up to ~245°C for extended periods.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * While the metal of your new V6 hotend can withstand very high temperatures, the PTFE lining of your Lite6 can only go up to ~245°C for extended periods.
  * Set that as your maximum temperature by changing the first highlighted line to: `#define HEATER_0_MAXTEMP 245` (or adjust the line corresponding to the hotend you're changing.)

  [Edit](https://e3d-online.dozuki.com/Guide/edit/27/256)
- ## [**Step 6** Set Minimum Temperature](#s257)

  ![For safety it is strongly recommended to make sure that your printer detects if the thermistor stops sending correct temperatures for any reason.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * For safety it is strongly recommended to make sure that your printer detects if the thermistor stops sending correct temperatures for any reason.
  * Set the first highlighted line to: `#define HEATER_0_MINTEMP 5` (or adjust the line corresponding to the hotend you're changing.)
  * In newer versions of Marlin there are other features such as Thermal Runaway Protection that might be useful as well, though they are typically on by default.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/27/257)
- ## [**Step 7** Upload Firmware](#s258)

  * Upload the new firmware to your electronics as you normally would. Typically this means plugging in your printer to your computer, selecting the correct COM port and board type, and pressing the upload button.
  * If you're unsure of how to update your printer's firmware, check with its manufacturer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/27/258)

Almost done!

Head back to the [Lite6 Assembly](https://e3d-online.dozuki.com/Guide/Lite6+Assembly/2#s34) page to finish the last few steps before you start printing.

Conclusion

Head back to the [Lite6 Assembly](https://e3d-online.dozuki.com/Guide/Lite6+Assembly/2#s34) page to finish the last few steps before you start printing.

[Cancel: I did not complete this guide.](#)

3 other people completed this guide.

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
