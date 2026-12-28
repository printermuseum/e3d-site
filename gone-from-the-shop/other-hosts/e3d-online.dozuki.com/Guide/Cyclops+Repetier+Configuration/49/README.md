<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20191015123548/https://e3d-online.dozuki.com/Guide/Cyclops+Repetier+Configuration/49 from 2019-10-15. Text and pictures belong to E3D-Online Ltd.

# Cyclops Repetier Configuration - E3D-Online

# Cyclops Repetier Configuration

* Favorites: 0

![Cyclops Repetier Configuration](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/FdUpOcOHkDOSrPHL.medium)

Difficulty

Very easy

Steps

7

Time Required

[Suggest a time](https://e3d-online.dozuki.com/Guide/intro/meta/49)??

Sections

1

* [Cyclops Repetier Configuration](#s441)
  7 steps

Flags

0

* [BackCyclops Firmware Guides](../../../c/Cyclops_Firmware_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/49)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/49/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/49)
* Embed This Guide

- ## [**Step 1** Download Repetier](#s441)

  * First things first: you're going to need a copy of Repetier.
  * If you are upgrading an existing 3D printer to use a Cyclops HotEnd, you should try to get a copy of your current firmware from your printer's manufacturer.
  * If you're building a new printer, or simply want to upgrade to the latest version of Repetier, download it at <https://www.repetier.com/download-now/>
  * If you download a fresh version of Repetier you'll have to configure more settings than the ones mentioned in this guide so that it will work well with your printer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/49/441)
- ## [**Step 2** Download Arduino](#s442)

  ![Almost all printers use Arduino IDE to upload fresh firmware, so download it at https://www.arduino.cc/en/Main/Software](../../../../../../help-centre/guide-pictures/5AApeLPIctOXEXnk.jpg)

  * Almost all printers use Arduino IDE to upload fresh firmware, so download it at <https://www.arduino.cc/en/Main/Software>

  [Edit](https://e3d-online.dozuki.com/Guide/edit/49/442)
- ## [**Step 3** Open Repetier in Arduino](#s443)

  * Unzip Repetier from the zip file you downloaded and put the resulting folder anywhere on your computer for safe keeping.
  * Inside this folder, navigate to the Repetiersub-folder, and open the Repetier.ino file. This should open every file of your firmware.
  * Find the Configuration.h file
  * Rather than manually editing the configuration file, you can also upload it to the [online configurator](https://www.repetier.com/firmware/v092/).

  [Edit](https://e3d-online.dozuki.com/Guide/edit/49/443)
- ## [**Step 4** Set Multiple Extruders](#s444)

  ![Manual Editing:](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![In the Configuration.h file, the third un-commented line defines the number of extruders (HotEnds) your printer has. Update this line to: #define NUM_EXTRUDER 2.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Manual Editing:
  * In the Configuration.h file, the third un-commented line defines the number of extruders (HotEnds) your printer has. Update this line to: #define NUM\_EXTRUDER 2.
  * Also in the Configuration.h file, find the line #define MIXING\_EXTRUDER  and set it to 1.
  * Online Editor:
  * In the Tools tab scroll down to the Extruder section. Click Add Extruder to add a second HotEnd to your firmware configuration.
  * Also in the Tools  tab, above the Extruder section enable Mixing Extruder.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/49/444)
- ## [**Step 5** Thermistor Settings](#s445)

  ![Manual Editing:](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![In the configuration.h file, find the highlighted line and update it to: #define EXT0_TEMPSENSOR_TYPE 8.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Manual Editing:
  * In the configuration.h file, find the highlighted line and update it to: #define EXT0\_TEMPSENSOR\_TYPE 8.
  * You also need to change the temperature sensor type for the second HotEnd in the Cyclops. If your configuration file has the line #define EXT1\_TEMPSENSOR\_TYPE, then change that value to 8 as well. If not, you should upload your configuration.h file to the [online configuration tool](https://www.repetier.com/firmware/v092/) and start from the beginning of this guide.
  * Online Tool:
  * In the Extruder Section, select ATC Semitec 104-GT2 from the list of temperature sensors. Do this for both of your extruders.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/49/445)
- ## [**Step 6** Update Safety Settings](#s446)

  ![Manual editing:](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Change: #define MIN_DEFECT_TEMPERATURE 5 To detect a detached thermistor](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Manual editing:
  * Change: #define MIN\_DEFECT\_TEMPERATURE 5 To detect a detached thermistor
  * Change: #define MAXTEMP 285 To prevents your hotend from overheating.
  * Change: #define MAX\_DEFECT\_TEMPERATURE 290 To shut off your printer if overheated.
  * Online Editing:
  * Change: Maximum extruder temperature 285 to prevent your HotEnd from overheating.
  * Change: Minimum defect temperature 5 To detect if thermistor is detached.
  * Change: Maximum defect temperature 290 To shut off your printer if overheated.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/49/446)
- ## [**Step 7** Upload Firmware](#s447)

  * Upload the new firmware to your electronics as you normally would. Typically this means plugging in your printer to your computer, selecting the correct COM port and board type, and pressing the upload button.
  * If you're unsure of how to update your printer's firmware, check with its manufacturer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/49/447)

Almost done!

Head back to the [Cyclops Assembly Page](https://e3d-online.dozuki.com/Guide/Cyclops+Assembly/12#s173) to finish the last few steps before you start printing.

Conclusion

Head back to the [Cyclops Assembly Page](https://e3d-online.dozuki.com/Guide/Cyclops+Assembly/12#s173) to finish the last few steps before you start printing.

[Cancel: I did not complete this guide.](#)

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
