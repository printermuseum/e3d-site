<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210406202953/https://e3d-online.dozuki.com/Guide/V6+Marlin+Configuration/5 from 2021-04-06. Text and pictures belong to E3D-Online Ltd.

# V6 Marlin Configuration - E3D-Online

# V6 Marlin Configuration

* Favorites: 0
* Completions: 12

![V6 Marlin Configuration](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/UpLZXVn3sLqhNiwI.medium)

Difficulty

Moderate

Steps

7

Time Required

[Suggest a time](https://e3d-online.dozuki.com/Guide/intro/meta/5)??

Sections

1

* [V6 Marlin Configuration](#s54)
  7 steps

Flags

0

* [BackV6 Firmware Guides](../../../c/V6_Firmware_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/5)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/5/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/5)
* Embed This Guide

- ## [**Step 1** Download Marlin](#s54)

  ![First things first: you're going to need a copy of Marlin.](../../../../../../help-centre/guide-pictures/g1Ow5jxEBPWUWBKL.jpg)

  * First things first: you're going to need a copy of Marlin.
  * If you are upgrading an existing 3D printer to use a V6 HotEnd, you should try to get a copy of your current firmware from your printer's manufacturer.
  * If you're building a new printer, or simply want to upgrade to the latest version of Marlin, download it at <http://marlinfw.org/meta/download/>
  * If you download a fresh version of Marlin you'll have to configure more settings than the ones mentioned in this guide so that it will work well with your printer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/5/54)
- ## [**Step 2** Download Arduino IDE](#s55)

  ![You'll need Arduino IDE to make changes to the firmware, and you can also upload the firmware from it https://www.arduino.cc/en/Main/Software](../../../../../../help-centre/guide-pictures/ghVRYfdpxmocLtPZ.jpg)

  * You'll need Arduino IDE to make changes to the firmware, and you can also upload the firmware from it <https://www.arduino.cc/en/Main/Software>

  [Edit](https://e3d-online.dozuki.com/Guide/edit/5/55)
- ## [**Step 3** Open Marlin in Arduino](#s56)

  ![Unzip Marlin from the zip file you downloaded and put the resulting folder anywhere on your computer for safe keeping.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Inside this folder, navigate to the Marlin sub-folder, and open the Marlin.ino file. This should open every file in Marlin.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Unzip Marlin from the zip file you downloaded and put the resulting folder anywhere on your computer for safe keeping.
  * Inside this folder, navigate to the Marlin sub-folder, and open the `Marlin.ino` file. This should open every file in Marlin.
  * Find the `Configuration.h` file from the tabs on the top of the screen

  [Edit](https://e3d-online.dozuki.com/Guide/edit/5/56)
- ## [**Step 4** Thermistor Settings](#s57)

  ![In the configuration.h file, find the Thermal Settings section. Below the comments you'll find the settings for the types of thermistors your printer uses. (Typically there will be one per hotend and one more if you have a heated bed.)](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![If you're installing your V6 as your only hotend, change the first highlighted line to: #define TEMP_SENSOR_0 5](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * In the `configuration.h` file, find the Thermal Settings section. Below the comments you'll find the settings for the types of thermistors your printer uses. (Typically there will be one per hotend and one more if you have a heated bed.)
  * If you're installing your V6 as your only hotend, change the first highlighted line to: `#define TEMP_SENSOR_0 5`
  * If you're replacing an existing hotend or have multiple hotends, adjust whichever line corresponds to the tool number that you're changing (they start counting from 0)

  [Edit](https://e3d-online.dozuki.com/Guide/edit/5/57)
- ## [**Step 5** Set Maximum Temperature](#s58)

  ![While the metal of your new V6 hotend can withstand very high temperatures, your thermistor can only go up to around 285°C for extended periods.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * While the metal of your new V6 hotend can withstand very high temperatures, your thermistor can only go up to around 285°C for extended periods.
  * Set that as your maximum temperature by changing the first highlighted line to: `#define HEATER_0_MAXTEMP 285` (or adjust the line corresponding to the hotend you're changing.)
  * The Max settable temperature on the LCD is 15 less than the max temperature, you will need to set the max temperature to 300°C in the firmware in order to hot tighten at 285°C.
  * Remember to change the max temperature back to 285°C after you have hot tightened.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/5/58)
- ## [**Step 6** Set Minimum Temperature](#s59)

  ![For safety it is strongly recommended to make sure that your printer detects if the thermistor stops sending correct temperatures for any reason.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * For safety it is strongly recommended to make sure that your printer detects if the thermistor stops sending correct temperatures for any reason.
  * Set the first highlighted line to: **#define HEATER\_0\_MINTEMP 5** (or adjust the line corresponding to the hotend you're changing.)
  * In newer versions of Marlin there are other features such as Thermal Runaway Protection that might be useful as well, though they are typically on by default.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/5/59)
- ## [**Step 7** Upload Firmware](#s60)

  * Upload the new firmware to your electronics as you normally would. Typically this means plugging in your printer to your computer, selecting the correct COM port and board type, and pressing the upload button.
  * If you're unsure of how to update your printer's firmware, check with its manufacturer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/5/60)

Almost done!

Head back to the [V6 Assembly page](https://e3d-online.dozuki.com/Guide/V6+Assembly/6#s86) to finish the last few steps before you start printing.

Conclusion

Head back to the [V6 Assembly page](https://e3d-online.dozuki.com/Guide/V6+Assembly/6#s86) to finish the last few steps before you start printing.

[Cancel: I did not complete this guide.](#)

12 other people completed this guide.

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
