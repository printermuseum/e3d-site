<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210617061243/https://e3d-online.dozuki.com/Guide/Chimera+Smoothieware+Configuration/33 from 2021-06-17. Text and pictures belong to E3D-Online Ltd.

# Chimera Smoothieware Configuration - E3D-Online

# Chimera Smoothieware Configuration

* Favorites: 0
* Completions: 1

![Chimera Smoothieware Configuration](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/5fV6kNGlIJ1MUcvJ.medium)

Difficulty

Moderate

Steps

5

Time Required

[Suggest a time](https://e3d-online.dozuki.com/Guide/intro/meta/33)??

Sections

1

* [Chimera Smoothieware Configuration](#s288)
  5 steps

Flags

0

* [BackChimera Firmware Guides](../../../c/Chimera_Firmware_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/33)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/33/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/33)
* Embed This Guide

- ## [**Step 1** Download Smoothieware](#s288)

  * First things first: you're going to need a copy of Smoothieware.
  * You can get your existing configuration file off the SD card in your printer.
  * If you're building a new printer, or simply want to upgrade to the latest version of Smoothieware, download it at <http://smoothieware.org/getting-smoothie>
  * If you download a fresh version of Smoothieware you'll have to configure more settings than the ones mentioned in this guide so that it will work well with your printer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/33/288)
- ## [**Step 2** Open Smoothieware in a text editor](#s289)

  * Unzip Smoothieware from the zip file you downloaded and put the resulting folder anywhere on your computer for safe keeping.
  * You're looking for the config file. If you have a copy of Smoothieware already, you can find your current configuration file on your firmware SD card.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/33/289)
- ## [**Step 3** Enable Dual Extruders](#s292)

  ![Scroll to the Extruder Module and make sure that both the primary and second extruders are enabled (set to true).](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Scroll to the `Extruder Module` and make sure that both the primary and second extruders are enabled (set to `true`).

  [Edit](https://e3d-online.dozuki.com/Guide/edit/33/292)
- ## [**Step 4** Thermistor Settings](#s290)

  ![Scroll to the Temperature control configuration and make sure that both the first and second hotends are enabled (set to true).](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Scroll to the `Temperature control configuration` and make sure that both the first and second hotends are enabled (set to `true`).
  * Set the following lines: `#temperature_control.hotend.thermistor Semitec` and `#temperature_control.hotend2.thermistor Semitec`

  [Edit](https://e3d-online.dozuki.com/Guide/edit/33/290)
- ## [**Step 5** Upload Firmware](#s291)

  * Save the firmware to your SD card as you normally would. If you're having issues, check with your printer's manufacturer.
  * If you're unsure of how to update your printer's firmware, check with its manufacturer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/33/291)

Almost done!

Head back to the [Chimera page](https://e3d-online.dozuki.com/Guide/Chimera+Hot+Side/11#s152) to finish the last few steps before you start printing.

Conclusion

Head back to the [Chimera page](https://e3d-online.dozuki.com/Guide/Chimera+Hot+Side/11#s152) to finish the last few steps before you start printing.

[Cancel: I did not complete this guide.](#)

One other person completed this guide.

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
