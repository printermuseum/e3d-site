<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210617060753/https://e3d-online.dozuki.com/Guide/Chimera+RepRap+Firmware+Configuration/34 from 2021-06-17. Text and pictures belong to E3D-Online Ltd.

# Chimera RepRap Firmware Configuration - E3D-Online

# Chimera RepRap Firmware Configuration

* Favorites: 0

![Chimera RepRap Firmware Configuration](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/1weICpRwiopFXRlO.medium)

Difficulty

Easy

Steps

5

Time Required

00:15:00

Sections

1

* [Chimera RepRap Firmware Configuration](#s293)
  5 steps

Flags

0

* [BackChimera Firmware Guides](../../../c/Chimera_Firmware_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/34)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/34/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/34)
* Embed This Guide

- ## [**Step 1** Download RepRap Firmware](#s293)

  * First things first: you're going to need a copy of RepRap Firmware.
  * Either download a fresh version from GitHub, or edit your existing one.
  * You can edit your existing firmware either through the online [configuration tool](https://configurator.reprapfirmware.org/), or through G-Code.
  * If you download a fresh version of firmware you'll have to configure more settings than the ones mentioned in this guide so that it will work well with your printer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/34/293)
- ## [**Step 2** Define Tools](#s297)

  ![Manual Editing:](../../../../../../help-centre/guide-pictures/vshH6MpiPRrYQW5H.jpg) ![Use M563](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![Online Editing:](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](../../../../../../help-centre/guide-pictures/vshH6MpiPRrYQW5H.jpg)

  ![](../../../../../../help-centre/guide-pictures/qvgtlLRLyjvhbbip.jpg)

  ![](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/LUHOEtHnIW5GuKjH.medium)

  * Manual Editing:
  * Use [M563](http://reprap.org/wiki/G-code#M563:_Define_or_remove_a_tool)
  * Online Editing:
  * Go to the `Motors` tab and set the number of extruder drives to `2`.
  * Go to the `Heaters Tab` and set the number of `nozzle heaters` to 2.
  * Go to the `Tools` tab and assign your tools so that each tool has one extruder (motor) and one heater.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/34/297)
- ## [**Step 3** Thermistor Settings](#s294)

  ![Manual Editing:](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![For firmware versions 1.16 and earlier, send the folowing G-Code commands to your printer: M305 P1 B4388 and M305 P2 B4388](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![For firmware versions 1.17 and later, send the following command instead: M305 P1 B4725 C7.060000e-8 and M305 P2 B4725 C7.060000e-8](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Manual Editing:
  * For firmware versions 1.16 and earlier, send the folowing G-Code commands to your printer: `M305 P1 B4388` and `M305 P2 B4388`
  * For firmware versions 1.17 and later, send the following command instead: `M305 P1 B4725 C7.060000e-8` and `M305 P2 B4725 C7.060000e-8`
  * Online Tool:
  * Click on the Calculate Thermistor Coefficients button in the Heaters tab, and select `Semitec 104-GT2 (used by E3D)` from the drop-down menu. `Do this for both HotEnds (E0 and E1)`

  [Edit](https://e3d-online.dozuki.com/Guide/edit/34/294)
- ## [**Step 4** Update Safety Settings](#s295)

  ![Manual editing:](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Manual editing:
  * Update your maximum temperature by sending the following G-Code command to your printer: `M143 S285`
  * While the V6's metal componants can handle very high temperatures, the included thermistor cartridge will strugle with temperatures over 285°C (if you want to go higher, get a PT100).
  * Online Editing:
  * Update your maximum temperature by going to the heaters tab and changing the option to `285`.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/34/295)
- ## [**Step 5** Upload Firmware](#s296)

  * Simply restart your printer for your new values to come into effect.
  * If you're unsure of how to update your printer's firmware, check with its manufacturer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/34/296)

Almost done!

Head back to the [V6 Assembly page](https://e3d-online.dozuki.com/Guide/Chimera+Hot+Side/11#s151) to finish the last few steps before you start printing.

Conclusion

Head back to the [V6 Assembly page](https://e3d-online.dozuki.com/Guide/Chimera+Hot+Side/11#s151) to finish the last few steps before you start printing.

[Cancel: I did not complete this guide.](#)

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
