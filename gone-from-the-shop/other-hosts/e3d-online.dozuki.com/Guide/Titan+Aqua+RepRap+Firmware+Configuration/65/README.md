<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20190821083204/https://e3d-online.dozuki.com/Guide/Titan+Aqua+RepRap+Firmware+Configuration/65 from 2019-08-21. Text and pictures belong to E3D-Online Ltd.

# Titan Aqua RepRap Firmware Configuration - E3D-Online

# Titan Aqua RepRap Firmware Configuration

* Favorites: 0

![Titan Aqua RepRap Firmware Configuration](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/skyZxHiAPBCHfIhR.medium)

Difficulty

Easy

Steps

10

Time Required

00:05:00 - 00:15:00

Sections

1

* [Titan Aqua RepRap Firmware Configuration](#s503)
  10 steps

Flags

0

* [BackTitan Aqua Firmware Guides](../../../c/Titan_Aqua_Firmware_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/65)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/65/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/65)
* Embed This Guide

- ## [**Step 1** Download RepRap Firmware](#s503)

  * First things first: you're going to need a copy of RepRap Firmware.
  * Either download a fresh version from GitHub, or edit your existing one.
  * You can edit your existing firmware either through the [online configuration tool](https://configurator.reprapfirmware.org/), or through G-Code.
  * If you download a fresh version of RepRap Firmware you'll have to configure more settings than the ones mentioned in this guide so that it will work well with your printer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/65/503)
- ## [**Step 2** Extruder Direction](#s504)

  ![Flip the corresponding line in your config.g file from S1 to S0 or vice versa: M569](../../../../../../help-centre/guide-pictures/N24pMP3CCA4bdw5U.jpg)

  * Flip the corresponding line in your config.g file from S1 to S0 or vice versa: M569
  * You can also simply send the M569 command through your favourite printer control software.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/65/504)
- ## [**Step 3** Extruder Steps-per-mm 1](#s505)

  ![The next thing we'll have to update is your printer's E-steps-per-mm.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * The next thing we'll have to update is your printer's E-steps-per-mm.
  * Your slicer will generate G-Code for your printer, which will tell it to extrude a certain length (in millimeters) of filament. Your printer takes those lengths of filament and calculates how much it should rotate your Titan's stepper motor to push out the expected amount filament. This number is used to make that conversion
  * First, we'll start with a ball-park estimate of your E-steps-per-mm, and then we'll fine-tune it.
  * If you're using the standard Titan Slimline motor, start with 837 Steps-per-mm

  [Edit](https://e3d-online.dozuki.com/Guide/edit/65/505)
- ## [**Step 4** Update E-Steps](#s506)

  ![Over USB Connection](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Over USB Connection
  * Use a printer control software to connect to your printer. Send the command M92 E<your number here>to your printer.
  * Then, send M500 to store your settings
  * Update your config.g file manually:
  * Update the following line with your new number: M92.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/65/506)
- ## [**Step 5** Extruder Steps-per-mm Tune](#s507)

  ![To get a more exact value for your E-steps-per-mm, measure the exact amount of filament that is pushed out of your extruder.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Load filament into your extruder, just until it is gripped by the drive shaft (you can't pull it out without moving the large gear turning)](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Mark your filament at the top of the idler arm or PTFE tubing  with a pen or permanent marker .](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * To get a more exact value for your E-steps-per-mm, measure the exact amount of filament that is pushed out of your extruder.
  * Load filament into your extruder, just until it is gripped by the drive shaft (you can't pull it out without moving the large gear turning)
  * Mark your filament at the top of the idler arm or PTFE tubing with a pen or permanent marker .
  * Tell your printer to extrude 100mm of filament. Use your printer's LCD screen, or send it: G92 E0, then G1 E100  via your printer control software.
  * You may need to heat your HotEnd before your printer allows you to extrude filament. You can use [M302](http://reprap.org/wiki/G-code#M302:_Allow_cold_extrudes) command to get around that.
  * Mark your filament again at the top of your idler arm or PTFE tubing
  * Eject your filament.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/65/507)
- ## [**Step 6** Extruder Steps-per-mm Tune 2](#s508)

  ![With a ruler or calipers, measure the distance between the two marks on your filament.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![If the distance wasn't exactly 100mm, use a proportion to calculate a more precise E-steps-per-mm value.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Enter that new value into your firmware or EEPROM as you did before.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * With a ruler or calipers, measure the distance between the two marks on your filament.
  * If the distance wasn't exactly 100mm, use a proportion to calculate a more precise E-steps-per-mm value.
  * Enter that new value into your firmware or EEPROM as you did before.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/65/508)
- ## [**Step 7** Thermistor Settings](#s509)

  ![Manual Editing:](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![For firmware versions 1.16 and earlier, send the folowing G-Code command to your printer: M305 P1 B4388](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Manual Editing:
  * For firmware versions 1.16 and earlier, send the folowing G-Code command to your printer: M305 P1 B4388
  * For firmware versions 1.17 and later, send the following command instead: M305 P1 B4725 C7.060000e-8
  * Online Tool:
  * Click on the Calculate Thermistor Coefficients button in the Heaters tab, and select Semitec 104-GT2 (used by E3D) from the drop-down menu.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/65/509)
- ## [**Step 8**](#s843)

  * Update, For the most recent version of the reap rap firmware you should be using the following parameters for the thermistors.
  * T parameter: 100 000
  * B parameter: 4725
  * C parameter: 7.06e-8

  [Edit](https://e3d-online.dozuki.com/Guide/edit/65/843)
- ## [**Step 9** Update Safety Settings](#s510)

  ![Manual editing:](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Manual editing:
  * Update your maximum temperature by sending the following G-Code command to your printer: M143 S285
  * While the Titan Aero's metal componants can handle very high temperatures, the included thermistor cartridge will strugle with temperatures over 285°C (if you want to go higher, get a PT100).
  * Online Editing:
  * Update your maximum temperature by going to the heaters tab and changing the option to 285.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/65/510)
- ## [**Step 10** Upload Firmware](#s511)

  * Save the firmware to your SD card as you normally would. If you're having issues, check with your printer's manufacturer.
  * If you're unsure of how to update your printer's firmware, check with its manufacturer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/65/511)

Almost done!

You're all done. Enjoy your new Titan!

Conclusion

You're all done. Enjoy your new Titan!

[Cancel: I did not complete this guide.](#)

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
