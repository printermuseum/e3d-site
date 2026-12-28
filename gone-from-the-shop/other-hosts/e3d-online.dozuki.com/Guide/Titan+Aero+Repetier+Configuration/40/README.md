<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210305015017/https://e3d-online.dozuki.com/Guide/Titan+Aero+Repetier+Configuration/40 from 2021-03-05. Text and pictures belong to E3D-Online Ltd.

# Titan Aero Repetier Configuration - E3D-Online

# Titan Aero Repetier Configuration

* Favorites: 0

![Titan Aero Repetier Configuration](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/rfCye6li6wxAJjPY.medium)

Difficulty

Easy

Steps

12

Time Required

00:05:00 - 00:15:00

Sections

1

* [Titan Aero Repetier Configuration](#s352)
  12 steps

Flags

0

* [BackTitan Aero Firmware Guides](../../../c/Titan_Aero_Firmware_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/40)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/40/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/40)
* Embed This Guide

- ## [**Step 1** Download Repetier](#s352)

  * First things first: you're going to need a copy of Repetier.
  * If you are upgrading an existing 3D printer to use a Titan, you should try to get a copy of your current firmware from your printer's manufacturer.
  * If you're building a new printer, or simply want to upgrade to the latest version of Repetier, download it at <https://www.repetier.com/download-now/>
  * If you download a fresh version of Repetier you'll have to configure more settings than the ones mentioned in this guide so that it will work well with your printer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/40/352)
- ## [**Step 2** Download Arduino](#s353)

  ![Almost all printers use Arduino IDE to upload fresh firmware, so download it at https://www.arduino.cc/en/Main/Software](../../../../../../help-centre/guide-pictures/ghVRYfdpxmocLtPZ.jpg)

  * Almost all printers use Arduino IDE to upload fresh firmware, so download it at <https://www.arduino.cc/en/Main/Software>

  [Edit](https://e3d-online.dozuki.com/Guide/edit/40/353)
- ## [**Step 3** Open Repetier in Arduino](#s354)

  * Unzip Repetier from the zip file you downloaded and put the resulting folder anywhere on your computer for safe keeping.
  * Inside this folder, navigate to the Repetier sub-folder, and open the `Repetier.ino` file. This should open every file in Marlin.
  * Find the `Configuration.h` file
  * Rather than manually editing the configuration file, you can also upload it to the [online configurator](https://www.repetier.com/firmware/v092/).

  [Edit](https://e3d-online.dozuki.com/Guide/edit/40/354)
- ## [**Step 4** Extruder Direction](#s355)

  ![If your old extruder was ungeared, you'll notice that your new Titan extrudes backwards!](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Flip the folowing line in the Configuration.h file from 0 to 1, or vice versa: EXT0_INVERSE](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * If your old extruder was ungeared, you'll notice that your new Titan extrudes backwards!
  * Flip the folowing line in the `Configuration.h` file from `0` to `1`, or vice versa: `EXT0_INVERSE`
  * If you're using the online configuration tool, navigate to the `Tools` tab and toggle the box labelled `Invert Motor Direction`.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/40/355)
- ## [**Step 5** Extruder Steps-per-mm 1](#s356)

  ![The next thing we'll have to update is your printer's E-steps-per-mm.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * The next thing we'll have to update is your printer's E-steps-per-mm.
  * Your slicer will generate G-Code for your printer, which will tell it to extrude a certain length (in millimeters) of filament. Your printer takes those lengths of filament and calculates how much it should rotate your Titan's stepper motor to push out the expected amount filament. This number is used to make that conversion
  * First, we'll start with a ball-park estimate of your E-steps-per-mm, and then we'll fine-tune it.
  * If you're using the standard Titan compact but powerful motor, start with `837 Steps-per-mm`

  [Edit](https://e3d-online.dozuki.com/Guide/edit/40/356)
- ## [**Step 6**](#s357)

  * To set your new E-steps-per-mm you need to edit your firmware and EEPROM
  * EEPROM are special settings that can be changed without re-uploading new firmware to your printer. Steps-per-mm settings for each axis are included in the EEPROM. If you update your firmware, your EEPROM will overwrite any changes your firmware might have tried to make.
  * Not all printers have EEPROM settings, so if you can't update them, just update your firmware instead.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/40/357)
- ## [**Step 7** Update E-Steps](#s358)

  ![With Repetier Host:](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Connect to your printer and go to Config → Firmware EEPROM Configuration  and edit the E-steps setting. Make sure to save afterwards.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Over USB Connection without Repetier Host:](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * With Repetier Host:
  * Connect to your printer and go to `Config → Firmware EEPROM Configuration`  and edit the E-steps setting. Make sure to save afterwards.
  * Over USB Connection without Repetier Host:
  * Use a printer control software to connect to your printer. Send the command `M92 E<your number here>`to your printer. Then, send `M500` to store your settings
  * In the Online Configuration tool:
  * In the `Tools` tab, scroll down to `Extruder` and update the `Resolution` number. If you have EEPROM, go to the `General` tab and switch the `EEPROM usage` to a different EEPROM Set to overwrite your printer's settings.
  * If you don't have EEPROM, or want your firmware to be consistant with your EEPROM:
  * Update the following line with your new value: `#define EXT0_STEPS_PER_MM <your number here>`. Upload your firmware as normal.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/40/358)
- ## [**Step 8** Extruder Steps-per-mm Tune](#s359)

  ![To get a more exact value for your E-steps-per-mm, measure the exact amount of filament that is pushed out of your extruder.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Load filament into your extruder, just until it is gripped by the drive shaft (you can't pull it out without moving the large gear turning)](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Mark your filament at the top of the idler arm or PTFE tubing  with a pen or permanent marker .](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * To get a more exact value for your E-steps-per-mm, measure the exact amount of filament that is pushed out of your extruder.
  * Load filament into your extruder, just until it is gripped by the drive shaft (you can't pull it out without moving the large gear turning)
  * Mark your filament at the top of the idler arm or PTFE tubing with a pen or permanent marker .
  * Tell your printer to extrude 100mm of filament. Use your printer's LCD screen, or send it: `G92 E0`, then `G1 E100`  via your printer control software.
  * You may need to heat your HotEnd before your printer allows you to extrude filament. You can use `M302` command to get around that.
  * Mark your filament again at the top of your idler arm or PTFE tubing
  * Eject your filament.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/40/359)
- ## [**Step 9** Extruder Steps-per-mm Tune 2](#s360)

  ![With a ruler or calipers, measure the distance between the two marks on your filament.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![If the distance wasn't exactly 100mm, use a proportion to calculate a more precise E-steps-per-mm value.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Enter that new value into your firmware or EEPROM as you did before.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * With a ruler or calipers, measure the distance between the two marks on your filament.
  * If the distance wasn't exactly 100mm, use a proportion to calculate a more precise E-steps-per-mm value.
  * Enter that new value into your firmware or EEPROM as you did before.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/40/360)
- ## [**Step 10** Thermistor Settings](#s362)

  ![Manual Editing:](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![In the configuration.h file, find the highlighted line and update it to: #define EXT0_TEMPSENSOR_TYPE 8.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Manual Editing:
  * In the `configuration.h` file, find the highlighted line and update it to: `#define EXT0_TEMPSENSOR_TYPE 8`.
  * If you are installing multiple hotends, or installing this Lite6 as a second hotend, adjust the setting for the proper extruder instead (`EXT1`, `EXT2`, etc).
  * Online Tool:
  * Navigate to the Tools tab, and scroll down to the Extruder Section.
  * Select `ATC Semitec 104-GT2` from the list of temperature sensors.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/40/362)
- ## [**Step 11** Update Safety Settings](#s363)

  ![Manual editing:](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Change: #define MIN_DEFECT_TEMPERATURE 5 To detect a detached thermistor](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Manual editing:
  * Change: `#define MIN_DEFECT_TEMPERATURE 5` To detect a detached thermistor
  * Change: `#define MAXTEMP 285` To prevents your hotend from overheating.
  * Change: `#define MAX_DEFECT_TEMPERATURE 290` To shut off your printer if overheated.
  * Online Editing:
  * Change: `Maximum extruder temperature 285` to prevent your HotEnd from overheating.
  * Change: `Minimum defect temperature 5` To detect if thermistor is detached.
  * Change: `Maximum defect temperature 290` To shut off your printer if overheated.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/40/363)
- ## [**Step 12** Upload Firmware](#s361)

  * Upload the new firmware to your electronics as you normally would. Typically this means plugging in your printer to your computer, selecting the correct COM port and board type, and pressing the upload button.
  * If you're unsure of how to update your printer's firmware, check with its manufacturer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/40/361)

Almost done!

You're all done. Enjoy your new Titan!

Conclusion

You're all done. Enjoy your new Titan!

[Cancel: I did not complete this guide.](#)

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
