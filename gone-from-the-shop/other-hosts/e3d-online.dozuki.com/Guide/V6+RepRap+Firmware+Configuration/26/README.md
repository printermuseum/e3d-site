<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210302234717/https://e3d-online.dozuki.com/Guide/V6+RepRap+Firmware+Configuration/26 from 2021-03-02. Text and pictures belong to E3D-Online Ltd.

# V6 RepRap Firmware Configuration - E3D-Online

# V6 RepRap Firmware Configuration

* Favorites: 0
* Completions: 1

![V6 RepRap Firmware Configuration](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/1weICpRwiopFXRlO.medium)

Difficulty

Easy

Steps

5

Time Required

00:15:00

Sections

1

* [V6 RepRap Firmware Configuration](#s246)
  5 steps

Flags

0

* [BackV6 Firmware Guides](../../../c/V6_Firmware_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/26)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/26/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/26)
* Embed This Guide

- ## [**Step 1** Download RepRap Firmware](#s246)

  * First things first: you're going to need a copy of RepRap Firmware.
  * Either download a fresh version from GitHub, or edit your existing one.
  * You can edit your existing firmware either through the online [configuration tool](https://configurator.reprapfirmware.org/), or through G-Code.
  * If you download a fresh version of RepRap Firmware you'll have to configure more settings than the ones mentioned in this guide so that it will work well with your printer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/26/246)
- ## [**Step 2** Thermistor Settings](#s249)

  ![Manual Editing:](../../../../../../help-centre/guide-pictures/I6obaNjMQuUJxIK4.jpg) ![For firmware versions 1.16 and earlier, use the following G-Code command in the config.g file on the SD card: M305 P1 B4388](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](../../../../../../help-centre/guide-pictures/I6obaNjMQuUJxIK4.jpg)

  ![](../../../../../../help-centre/guide-pictures/deDheTHljP4wQoT6.jpg)

  * Manual Editing:
  * For firmware versions 1.16 and earlier, use the following G-Code command in the config.g file on the SD card: `M305 P1 B4388`
  * For firmware versions 1.17 and later but lower than 3.0, use following command instead: `M305 P1 B4725 C7.060000e-8`
  * For firmware versions 3.0 and later, use following command instead: `M308 P1 B4725 C7.060000e-8`
  * Online Tool:
  * Click on the Calculate Thermistor Coefficients button in the Heaters tab, and select `Semitec 104-GT2 (used by E3D)` from the drop-down menu.
  * with the most rewcent versions of the reprap firmware the following parameters shoudl be used:

  [Edit](https://e3d-online.dozuki.com/Guide/edit/26/249)
- ## [**Step 3**](#s841)

  * Update, For the most recent version of the reap rap firmware you should be using the following parameters for the thermistor.
  * T parameter: 100 000
  * B parameter: 4725
  * C parameter: 7.06e-8

  [Edit](https://e3d-online.dozuki.com/Guide/edit/26/841)
- ## [**Step 4** Update Safety Settings](#s250)

  ![Manual editing:](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Manual editing:
  * Update your maximum temperature by sending the following G-Code command to your printer: `M143 S285`
  * While the V6's metal componants can handle very high temperatures, the included thermistor cartridge will strugle with temperatures over 285°C (if you want to go higher, get a PT100).
  * Online Editing:
  * Update your maximum temperature by going to the heaters tab and changing the option to `285`.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/26/250)
- ## [**Step 5** Upload Firmware](#s251)

  * Simply restart your printer for your new values to come into effect.
  * If you're unsure of how to update your printer's firmware, check with its manufacturer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/26/251)

Almost done!

Head back to the [V6 Assembly page](https://e3d-online.dozuki.com/Guide/V6+Assembly/6#s86) to finish the last few steps before you start printing.

Conclusion

Head back to the [V6 Assembly page](https://e3d-online.dozuki.com/Guide/V6+Assembly/6#s86) to finish the last few steps before you start printing.

[Cancel: I did not complete this guide.](#)

One other person completed this guide.

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
