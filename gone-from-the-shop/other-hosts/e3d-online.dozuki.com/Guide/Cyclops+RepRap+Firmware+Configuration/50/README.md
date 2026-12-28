<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20191015122732/https://e3d-online.dozuki.com/Guide/Cyclops+RepRap+Firmware+Configuration/50 from 2019-10-15. Text and pictures belong to E3D-Online Ltd.

# Cyclops RepRap Firmware Configuration - E3D-Online

# Cyclops RepRap Firmware Configuration

* Favorites: 0

![Cyclops RepRap Firmware Configuration](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/1weICpRwiopFXRlO.medium)

Difficulty

Easy

Steps

5

Time Required

00:15:00

Sections

1

* [Cyclops RepRap Firmware Configuration](#s448)
  5 steps

Flags

0

* [BackCyclops Firmware Guides](../../../c/Cyclops_Firmware_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/50)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/50/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/50)
* Embed This Guide

- ## [**Step 1** Download RepRap Firmware](#s448)

  * First things first: you're going to need a copy of RepRap Firmware.
  * Either download a fresh version from GitHub, or edit your existing one.
  * You can edit your existing firmware either through the online [configuration tool](https://configurator.reprapfirmware.org/), or through G-Code.
  * If you download a fresh version of firmware you'll have to configure more settings than the ones mentioned in this guide so that it will work well with your printer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/50/448)
- ## [**Step 2** Define Tools](#s449)

  ![Manual Editing:](../../../../../../help-centre/guide-pictures/vshH6MpiPRrYQW5H.jpg) ![Use M563](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Online Editing:](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](../../../../../../help-centre/guide-pictures/vshH6MpiPRrYQW5H.jpg)

  ![](../../../../../../help-centre/guide-pictures/qvgtlLRLyjvhbbip.jpg)

  ![](../../../../../../help-centre/guide-pictures/n5vtCZAHhJsX4N5r.jpg)

  * Manual Editing:
  * Use [M563](http://reprap.org/wiki/G-code#M563:_Define_or_remove_a_tool)
  * Online Editing:
  * Go to the Motors tab and set the number of extruder drives to 2.
  * Go to the Heaters tab and set the number of nozzle heaters to 1.
  * Go to the Tools tab and assign your tools so that each tool has one extruder (motor) and shares a heater.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/50/449)
- ## [**Step 3** Thermistor Settings](#s450)

  ![Manual Editing:](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![For firmware versions 1.16 and earlier, send the folowing G-Code commands to your printer: M305 P1 B4388 and M305 P2 B4388](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![For firmware versions 1.17 and later, send the following command instead: M305 P1 B4725 C7.060000e-8 and M305 P2 B4725 C7.060000e-8](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Manual Editing:
  * For firmware versions 1.16 and earlier, send the folowing G-Code commands to your printer: M305 P1 B4388 and M305 P2 B4388
  * For firmware versions 1.17 and later, send the following command instead: M305 P1 B4725 C7.060000e-8 and M305 P2 B4725 C7.060000e-8
  * Online Tool:
  * Click on the Calculate Thermistor Coefficients button in the Heaters tab, and select Semitec 104-GT2 (used by E3D) from the drop-down menu. Do this for both HotEnds (E0 and E1)

  [Edit](https://e3d-online.dozuki.com/Guide/edit/50/450)
- ## [**Step 4** Update Safety Settings](#s451)

  ![Manual editing:](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Manual editing:
  * Update your maximum temperature by sending the following G-Code command to your printer: M143 S285
  * While the V6's metal componants can handle very high temperatures, the included thermistor cartridge will strugle with temperatures over 285°C (if you want to go higher, get a PT100).
  * Online Editing:
  * Update your maximum temperature by going to the heaters tab and changing the option to 285.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/50/451)
- ## [**Step 5** Upload Firmware](#s452)

  * Simply restart your printer for your new values to come into effect.
  * If you're unsure of how to update your printer's firmware, check with its manufacturer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/50/452)

Almost done!

Head back to the [Cyclops Assembly Page](https://e3d-online.dozuki.com/Guide/Cyclops+Assembly/12#s173) to finish the last few steps before you start printing.

Conclusion

Head back to the [Cyclops Assembly Page](https://e3d-online.dozuki.com/Guide/Cyclops+Assembly/12#s173) to finish the last few steps before you start printing.

[Cancel: I did not complete this guide.](#)

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
