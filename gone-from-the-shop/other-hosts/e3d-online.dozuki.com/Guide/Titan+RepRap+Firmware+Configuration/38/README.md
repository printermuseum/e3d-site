<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210617044013/https://e3d-online.dozuki.com/Guide/Titan+RepRap+Firmware+Configuration/38 from 2021-06-17. Text and pictures belong to E3D-Online Ltd.

# Titan RepRap Firmware Configuration - E3D-Online

# Titan RepRap Firmware Configuration

* Favorites: 0

![Titan RepRap Firmware Configuration](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/skyZxHiAPBCHfIhR.medium)

Difficulty

Easy

Steps

7

Time Required

00:05:00 - 00:15:00

Sections

1

* [Titan RepRap Firmware Configuration](#s331)
  7 steps

Flags

0

* [BackTitan Firmware Guides](../../../c/Titan_Firmware_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/38)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/38/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/38)
* Embed This Guide

- ## [**Step 1** Editing RepRapFirmware](#s331)

  ![This guide assumes you have a printer already running RepRapFirmware. It will talk through the steps for adjusting the firmware settings for the Titan Extruder.](../../../../../../help-centre/guide-pictures/ZmhYoKitNnAwBEQ6.jpg)

  * This guide assumes you have a printer already running RepRapFirmware. It will talk through the steps for adjusting the firmware settings for the Titan Extruder.
  * If you do not yet have RepRapFirmware installed on your Duet then see the Duet3d wiki: <https://duet3d.com/wiki/Duet_Wiki>
  * You can edit your existing firmware either through the [online configuration tool](https://configurator.reprapfirmware.org/), or through DuetWebControl
  * If you download a fresh version of RepRap Firmware you'll have to configure more settings than the ones mentioned in this guide so that it will work well with your printer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/38/331)
- ## [**Step 2** Extruder Direction](#s333)

  ![Flip the corresponding line in your config.g file from S1 to S0 or vice versa: M569](../../../../../../help-centre/guide-pictures/N24pMP3CCA4bdw5U.jpg)

  * Flip the corresponding line in your `config.g` file from `S1` to `S0` or vice versa: `M569`
  * You can also simply send the `M569` command through your favourite printer control software or through Duet Web Control

  [Edit](https://e3d-online.dozuki.com/Guide/edit/38/333)
- ## [**Step 3** Extruder Steps-per-mm 1](#s334)

  ![The next thing we'll have to update is your printer's E-steps-per-mm.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * The next thing we'll have to update is your printer's E-steps-per-mm.
  * Your slicer will generate G-Code for your printer, which will tell it to extrude a certain length (in millimeters) of filament. Your printer takes those lengths of filament and calculates how much it should rotate your Titan's stepper motor to push out the expected amount filament. This number is used to make that conversion
  * First, we'll start with a ball-park estimate of your E-steps-per-mm, and then we'll fine-tune it.
  * If you're using the standard Titan Slimline motor, start with `837 Steps-per-mm`

  [Edit](https://e3d-online.dozuki.com/Guide/edit/38/334)
- ## [**Step 4** Update E-Steps](#s335)

  ![Over USB Connection or Duet Web Control](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * Over USB Connection or Duet Web Control
  * Use a printer control software to connect to your printer. Send the command `M92 E<your number here>`to your printer.
  * Then, send `M500` to store your settings
  * Update your `config.g` file manually:
  * Update the following line with your new number: `M92`.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/38/335)
- ## [**Step 5** Extruder Steps-per-mm Tune](#s336)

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

  [Edit](https://e3d-online.dozuki.com/Guide/edit/38/336)
- ## [**Step 6** Extruder Steps-per-mm Tune 2](#s337)

  ![With a ruler or calipers, measure the distance between the two marks on your filament.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![If the distance wasn't exactly 100mm, use a proportion to calculate a more precise E-steps-per-mm value.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![Enter that new value into your firmware or EEPROM as you did before.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * With a ruler or calipers, measure the distance between the two marks on your filament.
  * If the distance wasn't exactly 100mm, use a proportion to calculate a more precise E-steps-per-mm value.
  * Enter that new value into your firmware or EEPROM as you did before.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/38/337)
- ## [**Step 7** Upload Firmware](#s338)

  * Once you have established the correct steps per mm then update config.g with the correct number (M92 <correct E steps> )
  * If you're having issues, check with your printer's manufacturer.
  * If you're unsure of how to update RepRapFirmware, see [https://duet3d.com/wiki/Using\_DuetWebCon...](https://duet3d.com/wiki/Using_DuetWebControl#System_Editor "https://duet3d.com/wiki/Using_DuetWebControl#System_Editor")

  [Edit](https://e3d-online.dozuki.com/Guide/edit/38/338)

Almost done!

You're all done. Enjoy your new Titan!

Conclusion

You're all done. Enjoy your new Titan!

[Cancel: I did not complete this guide.](#)

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
