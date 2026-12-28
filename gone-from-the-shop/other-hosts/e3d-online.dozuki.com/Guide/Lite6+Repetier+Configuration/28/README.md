<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210123203837/https://e3d-online.dozuki.com/Guide/Lite6+Repetier+Configuration/28 from 2021-01-23. Text and pictures belong to E3D-Online Ltd.

# Lite6 Repetier Configuration - E3D-Online

# Lite6 Repetier Configuration

* Favorites: 0

![Lite6 Repetier Configuration](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/j2rpKOdXRechYkWI.medium)

Difficulty

Moderate

Steps

6

Time Required

[Suggest a time](https://e3d-online.dozuki.com/Guide/intro/meta/28)??

Sections

1

* [Lite6 Repetier Configuration](#s259)
  6 steps

Flags

0

* [BackLite6 Firmware Guides](../../../c/Lite6_Firmware_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/28)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/28/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/28)
* Embed This Guide

- ## [**Step 1** Download Repetier](#s259)

  * First things first: you're going to need a copy of Repetier.
  * If you are upgrading an existing 3D printer to use a V6 HotEnd, you should try to get a copy of your current firmware from your printer's manufacturer.
  * If you're building a new printer, or simply want to upgrade to the latest version of Repetier, download it at <https://www.repetier.com/download-now/>
  * If you download a fresh version of Repetier you'll have to configure more settings than the ones mentioned in this guide so that it will work well with your printer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/28/259)
- ## [**Step 2** Download Arduino](#s260)

  ![Almost all printers use Arduino IDE to upload fresh firmware, so download it at https://www.arduino.cc/en/Main/Software](../../../../../../help-centre/guide-pictures/5AApeLPIctOXEXnk.jpg)

  * Almost all printers use Arduino IDE to upload fresh firmware, so download it at <https://www.arduino.cc/en/Main/Software>

  [Edit](https://e3d-online.dozuki.com/Guide/edit/28/260)
- ## [**Step 3** Open Repetier in Arduino](#s261)

  * Unzip Marlin from the zip file you downloaded and put the resulting folder anywhere on your computer for safe keeping.
  * Inside this folder, navigate to the Marlin sub-folder, and open the Marlin.ino file. This should open every file in Marlin.
  * Find the **Configuration.h** file
  * Rather than manually editing the configuration file, you can also upload it to the [online configurator](https://www.repetier.com/firmware/v092/).

  [Edit](https://e3d-online.dozuki.com/Guide/edit/28/261)
- ## [**Step 4** Thermistor Settings](#s262)

  ![Manual Editing:](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![In the configuration.h file, find the highlighted line and update it to: #define EXT0_TEMPSENSOR_TYPE 8.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Manual Editing:
  * In the configuration.h file, find the highlighted line and update it to: #define EXT0\_TEMPSENSOR\_TYPE 8.
  * If you are installing multiple hotends, or installing this Lite6 as a second hotend, adjust the setting for the proper extruder instead (EXT1, EXT2, etc).
  * Online Tool:
  * Navigate to the Tools tab, and scroll down to the Extruder Section.
  * Select ATC Semitec 104-GT2 from the list of temperature sensors.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/28/262)
- ## [**Step 5** Update Safety Settings](#s263)

  ![Manual editing:](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Change: #define MIN_DEFECT_TEMPERATURE 5 To detect a detached thermistor](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Manual editing:
  * Change: #define MIN\_DEFECT\_TEMPERATURE 5 To detect a detached thermistor
  * Change: #define MAXTEMP 245 To prevents your hotend from overheating.
  * Change: #define MAX\_DEFECT\_TEMPERATURE 250 To shut off your printer if overheated.
  * Online Editing:
  * Change: Maximum extruder temperature 245 to prevent your HotEnd from overheating.
  * Change: Minimum defect temperature 5 To detect if thermistor is detached.
  * Change: Maximum defect temperature 250 To shut off your printer if overheated.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/28/263)
- ## [**Step 6** Upload Firmware](#s264)

  * Upload the new firmware to your electronics as you normally would. Typically this means plugging in your printer to your computer, selecting the correct COM port and board type, and pressing the upload button.
  * If you're unsure of how to update your printer's firmware, check with its manufacturer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/28/264)

Almost done!

Head back to the [Lite6 Assembly](https://e3d-online.dozuki.com/Guide/Lite6+Assembly/2#s34) page to finish the last few steps before you start printing.

Conclusion

Head back to the [Lite6 Assembly](https://e3d-online.dozuki.com/Guide/Lite6+Assembly/2#s34) page to finish the last few steps before you start printing.

[Cancel: I did not complete this guide.](#)

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
