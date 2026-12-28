<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210507222112/https://e3d-online.dozuki.com/Guide/Chimera+Repetier+Configuration/32 from 2021-05-07. Text and pictures belong to E3D-Online Ltd.

# Chimera Repetier Configuration - E3D-Online

# Chimera Repetier Configuration

* Favorites: 0

![Chimera Repetier Configuration](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/FdUpOcOHkDOSrPHL.medium)

Difficulty

Moderate

Steps

7

Time Required

[Suggest a time](https://e3d-online.dozuki.com/Guide/intro/meta/32)??

Sections

1

* [Chimera Repetier Configuration](#s281)
  7 steps

Flags

0

* [BackChimera Firmware Guides](../../../c/Chimera_Firmware_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/32)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/32/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/32)
* Embed This Guide

- ## [**Step 1** Download Repetier](#s281)

  * First things first: you're going to need a copy of Repetier.
  * If you are upgrading an existing 3D printer to use a V6 HotEnd, you should try to get a copy of your current firmware from your printer's manufacturer.
  * If you're building a new printer, or simply want to upgrade to the latest version of Repetier, download it at <https://www.repetier.com/download-now/>
  * If you download a fresh version of Repetier you'll have to configure more settings than the ones mentioned in this guide so that it will work well with your printer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/32/281)
- ## [**Step 2** Download Arduino](#s282)

  ![Almost all printers use Arduino IDE to upload fresh firmware, so download it at https://www.arduino.cc/en/Main/Software](../../../../../../help-centre/guide-pictures/5AApeLPIctOXEXnk.jpg)

  * Almost all printers use Arduino IDE to upload fresh firmware, so download it at <https://www.arduino.cc/en/Main/Software>

  [Edit](https://e3d-online.dozuki.com/Guide/edit/32/282)
- ## [**Step 3** Open Repetier in Arduino](#s283)

  * Unzip Repetier from the zip file you downloaded and put the resulting folder anywhere on your computer for safe keeping.
  * Inside this folder, navigate to the Repetiersub-folder, and open the `Repetier.ino` file. This should open every file of your firmware.
  * Find the `Configuration.h` file
  * Rather than manually editing the configuration file, you can also upload it to the [online configurator](https://www.repetier.com/firmware/v092/).

  [Edit](https://e3d-online.dozuki.com/Guide/edit/32/283)
- ## [**Step 4** Set Multiple Extruders](#s287)

  ![Manual Editing:](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![In the Configuration.h file, the third un-commented line defines the number of extruders (HotEnds) your printer has. Update this line to: #define NUM_EXTRUDER 2.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Manual Editing:
  * In the Configuration.h file, the third un-commented line defines the number of extruders (HotEnds) your printer has. Update this line to: `#define NUM_EXTRUDER 2`.
  * Online Editor:
  * In the `Tools Tab` scroll down to the `Extruder Section`. Click `Add Extruder` to add a second HotEnd to your firmware configuration.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/32/287)
- ## [**Step 5** Thermistor Settings](#s284)

  ![Manual Editing:](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![In the configuration.h file, find the highlighted line and update it to: #define EXT0_TEMPSENSOR_TYPE 8.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Manual Editing:
  * In the `configuration.h` file, find the highlighted line and update it to: `#define EXT0_TEMPSENSOR_TYPE 8`.
  * You also need to change the temperature sensor type for the second HotEnd in the Chimera. If your configuration file has the line `#define EXT1_TEMPSENSOR_TYPE`, then change that value to `8` as well. If not, you should upload your `configuration.h` file to the [online configuration tool](https://www.repetier.com/firmware/v092/) and start from the beginning of this guide.
  * Online Tool:
  * In the `Extruder Section`, select `ATC Semitec 104-GT2` from the list of temperature sensors. Do this for both of your extruders.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/32/284)
- ## [**Step 6** Update Safety Settings](#s285)

  ![Manual editing:](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![Change: #define MIN_DEFECT_TEMPERATURE 5 To detect a detached thermistor](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Manual editing:
  * Change: `#define MIN_DEFECT_TEMPERATURE 5` To detect a detached thermistor
  * Change: `#define MAXTEMP 285` To prevents your hotend from overheating.
  * Change: `#define MAX_DEFECT_TEMPERATURE 290` To shut off your printer if overheated.
  * Online Editing:
  * Change: `Maximum extruder temperature 285` to prevent your HotEnd from overheating.
  * Change: `Minimum defect temperature 5` To detect if thermistor is detached.
  * Change: `Maximum defect temperature 290` To shut off your printer if overheated.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/32/285)
- ## [**Step 7** Upload Firmware](#s286)

  * Upload the new firmware to your electronics as you normally would. Typically this means plugging in your printer to your computer, selecting the correct COM port and board type, and pressing the upload button.
  * If you're unsure of how to update your printer's firmware, check with its manufacturer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/32/286)

Almost done!

Head back to the [Chimera Assembly page](https://e3d-online.dozuki.com/Guide/Chimera+Hot+Side/11#s151) to finish the last few steps before you start printing.

Conclusion

Head back to the [Chimera Assembly page](https://e3d-online.dozuki.com/Guide/Chimera+Hot+Side/11#s151) to finish the last few steps before you start printing.

[Cancel: I did not complete this guide.](#)

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
