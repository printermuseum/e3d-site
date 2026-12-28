<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210617050659/https://e3d-online.dozuki.com/Guide/Titan+Smoothieware+Configuration/37 from 2021-06-17. Text and pictures belong to E3D-Online Ltd.

# Titan Smoothieware Configuration - E3D-Online

# Titan Smoothieware Configuration

* Favorites: 0
* Completions: 2

![Titan Smoothieware Configuration](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/Av1xJgce22S142ml.medium)

Difficulty

Easy

Steps

8

Time Required

00:05:00 - 00:15:00

Sections

1

* [Titan Smoothieware Configuration](#s321)
  8 steps

Flags

0

* [BackTitan Firmware Guides](../../../c/Titan_Firmware_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/37)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/37/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/37)
* Embed This Guide

- ## [**Step 1** Download Smoothieware](#s321)

  * First things first: you're going to need a copy of Smoothieware.
  * If you are upgrading an existing 3D printer to use a Titan, you should try to get a copy of your current firmware from your printer's manufacturer.
  * If you're building a new printer, or simply want to upgrade to the latest version of Marlin, download it at <http://smoothieware.org/getting-smoothie>
  * If you download a fresh version of Smoothieware you'll have to configure more settings than the ones mentioned in this guide so that it will work well with your printer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/37/321)
- ## [**Step 2** Update Smoothieware Configuration](#s322)

  * Unzip Smoothieware from the zip file you downloaded and put the resulting folder anywhere on your computer for safe keeping.
  * You will be working with the config file. This file along with the firmware will eventually need to be stored on the microSD card you insert in to your Smoothieboard.
  * If unfamiliar with how to configure your Smoothieboard, refer to the Smoothieware documentation.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/37/322)
- ## [**Step 3** Extruder Direction](#s324)

  ![If your old extruder was ungeared, you'll notice that your new Titan extrudes backwards!](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * If your old extruder was ungeared, you'll notice that your new Titan extrudes backwards!
  * Add or remove a `!`  from the number after the following line: `extruder.hotend.dir_pin`.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/37/324)
- ## [**Step 4** Extruder Steps-per-mm 1](#s325)

  ![The next thing we'll have to update is your printer's E-steps-per-mm.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * The next thing we'll have to update is your printer's E-steps-per-mm.
  * Your slicer will generate G-Code for your printer, which will tell it to extrude a certain length (in millimeters) of filament. Your printer takes those lengths of filament and calculates how much it should rotate your Titan's stepper motor to push out the expected amount filament. This number is used to make that conversion
  * First, we'll start with a ball-park estimate of your E-steps-per-mm, and then we'll fine-tune it.
  * If you're using the standard Titan Slimline motor, start with `837 Steps-per-mm`

  [Edit](https://e3d-online.dozuki.com/Guide/edit/37/325)
- ## [**Step 5** Update E-Steps](#s327)

  ![Over USB Connection](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Over USB Connection
  * Use a printer control software to connect to your printer. Send the command `M92 E<your number here>`to your printer.
  * Then, send `M500` to store your settings
  * Update your config file manually:
  * Update the following line with your new number: `extruder.hotend.steps_per_mm`. Upload your firmware as normal.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/37/327)
- ## [**Step 6** Extruder Steps-per-mm Tune](#s328)

  ![To get a more exact value for your E-steps-per-mm, measure the exact amount of filament that is pushed out of your extruder.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![Load filament into your extruder, just until it is gripped by the drive shaft (you can't pull it out without moving the large gear turning)](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![Mark your filament at the top of the idler arm or PTFE tubing  with a pen or permanent marker .](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * To get a more exact value for your E-steps-per-mm, measure the exact amount of filament that is pushed out of your extruder.
  * Load filament into your extruder, just until it is gripped by the drive shaft (you can't pull it out without moving the large gear turning)
  * Mark your filament at the top of the idler arm or PTFE tubing with a pen or permanent marker .
  * Tell your printer to extrude 100mm of filament. Use your printer's LCD screen, or send it: `G92 E0`, then `G1 E100`  via your printer control software.
  * You may need to heat your HotEnd before your printer allows you to extrude filament. You can use `M302` command to get around that.
  * Mark your filament again at the top of your idler arm or PTFE tubing
  * Eject your filament.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/37/328)
- ## [**Step 7** Extruder Steps-per-mm Tune 2](#s329)

  ![With a ruler or calipers, measure the distance between the two marks on your filament.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![If the distance wasn't exactly 100mm, use a proportion to calculate a more precise E-steps-per-mm value.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![Enter that new value into your firmware or EEPROM as you did before.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * With a ruler or calipers, measure the distance between the two marks on your filament.
  * If the distance wasn't exactly 100mm, use a proportion to calculate a more precise E-steps-per-mm value.
  * Enter that new value into your firmware or EEPROM as you did before.
  * Repeat iteratively. Average the values you measure to reduce error. Extruding further (such as 150mm) may be helpful for reducing error (presuming you measure your filament while it's totally straight against your calliper/measuring device

  [Edit](https://e3d-online.dozuki.com/Guide/edit/37/329)
- ## [**Step 8** Upload Firmware](#s330)

  * Save the revised [Smoothieware](http://smoothieware.org/3D-printer-guide) config file to your SD card as you normally would. If you're having issues, check with your printer's vendor/manufacturer.
  * If you're unsure of how to update your Smoothieware config, check with your machine's vendor/manufacturer, or refer to the general [Smoothieware documentation](http://smoothieware.org/3D-printer-guide#extruder)

  [Edit](https://e3d-online.dozuki.com/Guide/edit/37/330)

Almost done!

You're all done. Enjoy your new Titan!

Conclusion

You're all done. Enjoy your new Titan!

[Cancel: I did not complete this guide.](#)

2 other people completed this guide.

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
