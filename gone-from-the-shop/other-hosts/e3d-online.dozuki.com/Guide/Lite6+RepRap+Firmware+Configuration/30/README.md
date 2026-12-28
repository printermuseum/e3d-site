<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210305012610/https://e3d-online.dozuki.com/Guide/Lite6+RepRap+Firmware+Configuration/30 from 2021-03-05. Text and pictures belong to E3D-Online Ltd.

# Lite6 RepRap Firmware Configuration - E3D-Online

# Lite6 RepRap Firmware Configuration

* Favorites: 0

![Lite6 RepRap Firmware Configuration](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/1weICpRwiopFXRlO.medium)

Difficulty

Easy

Steps

4

Time Required

00:15:00

Sections

1

* [Lite6 RepRap Firmware Configuration](#s269)
  4 steps

Flags

0

* [BackLite6 Firmware Guides](../../../c/Lite6_Firmware_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/30)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/30/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/30)
* Embed This Guide

- ## [**Step 1** Download RepRap Firmware](#s269)

  * First things first: you're going to need a copy of RepRap Firmware.
  * Either download a fresh version from GitHub, or edit your existing one.
  * You can edit your existing firmware either through the online [configuration tool](https://configurator.reprapfirmware.org/), or through G-Code.
  * If you download a fresh version of RepRapFirmware you'll have to configure more settings than the ones mentioned in this guide so that it will work well with your printer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/30/269)
- ## [**Step 2** Thermistor Settings](#s270)

  ![Manual Editing:](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/R24vgOpBl1GWOEYk.medium) ![In the web interface, go to the Settings/System Editor page and click on the config.g file to open it](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![For firmware versions 1.16 and earlier, change the M305 P1 line to the following: M305 P1 T100000 B4388](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/R24vgOpBl1GWOEYk.medium)

  ![](../../../../../../help-centre/guide-pictures/I6obaNjMQuUJxIK4.jpg)

  ![](../../../../../../help-centre/guide-pictures/deDheTHljP4wQoT6.jpg)

  * Manual Editing:
  * In the web interface, go to the Settings/System Editor page and click on the **config.g** file to open it
  * For firmware versions 1.16 and earlier, change the M305 P1 line to the following: `M305 P1 T100000 B4388`
  * For firmware versions 1.17 and later, change the M305 P1 line to this instead: `M305 P1 T100000 B4725 C7.06e-8`
  * Online Configuration Tool:
  * Go to <https://configurator.reprapfirmware.org/>
  * If you have previously saved a .json configuration file for your printer, select "Use existing configuration" and browse to your .json file. If not, you will need to enter the parameters for your printer on each screen.
  * On the Heaters page, click on the Calculate Thermistor Coefficients button in the Heaters tab, and select `Semitec 104-GT2 (used by E3D)` from the drop-down menu.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/30/270)
- ## [**Step 3** Update Safety Settings](#s271)

  ![Manual editing:](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Manual editing:
  * Update your maximum temperature by sending the following G-Code command to your printer: **M143 S245**
  * While the V6's metal componants can handle very high temperatures, the PTFE lining of the Lite6 will deform at temperatures over 245°C
  * Online Editing:
  * Update your maximum temperature by going to the heaters tab and changing the option to `245`.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/30/271)
- ## [**Step 4** Upload Firmware](#s272)

  * Simply restart your printer for your new values to come into effect.
  * If you're unsure of how to update your printer's firmware, check with its manufacturer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/30/272)

Almost done!

Head back to the [Lite6 Assembly](https://e3d-online.dozuki.com/Guide/Lite6+Assembly/2#s34) page to finish the last few steps before you start printing.

Conclusion

Head back to the [Lite6 Assembly](https://e3d-online.dozuki.com/Guide/Lite6+Assembly/2#s34) page to finish the last few steps before you start printing.

[Cancel: I did not complete this guide.](#)

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
