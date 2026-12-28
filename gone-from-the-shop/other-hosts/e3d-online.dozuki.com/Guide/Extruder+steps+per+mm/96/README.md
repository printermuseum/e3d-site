<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210527174452/https://e3d-online.dozuki.com/Guide/Extruder+steps+per+mm/96 from 2021-05-27. Text and pictures belong to E3D-Online Ltd.

# Extruder steps per mm - E3D-Online

# Extruder steps per mm

* Favorites: 0
* Completions: 1

![Extruder steps per mm](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/hO2t32ppQrFSiMw5.medium)

Difficulty

Moderate

Steps

4

Time Required

[Suggest a time](https://e3d-online.dozuki.com/Guide/intro/meta/96)??

Sections

1

* [Extruder steps per mm](#s823)
  4 steps

Flags

0

* [BackCalibration Guides](../../../c/Calibration_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/96)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/96/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/96)
* Embed This Guide

- ## [**Step 1** Starting Value](#s823)

  ![For the Titan, Titan Aero and Titan Aqua 837 Steps-per-mm should be the starting value for the extruder calibration. This is based on using a 0.9 degree stepper motor, x 16 micro stepping, and a hobb diameter of 7.3mm.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/hO2t32ppQrFSiMw5.medium)

  * For the Titan, Titan Aero and Titan Aqua 837 Steps-per-mm should be the starting value for the extruder calibration. This is based on using a 0.9 degree stepper motor, x 16 micro stepping, and a hobb diameter of 7.3mm.
  * For more information about calculating the theoretical value for the esteps per mm please read the relevant firmware guide: [Titan Firmware Guides](../../../c/Titan_Firmware_Guides/README.md)

  [Edit](https://e3d-online.dozuki.com/Guide/edit/96/823)
- ## [**Step 2**](#s824)

  ![To get a more exact value for your E-steps-per-mm, measure the exact amount of filament that is pushed out of your extruder.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/kxchETdWIVvODdvm.medium) ![Load filament into your extruder, just until it is gripped by the drive shaft (you can't pull it out without moving the large gear turning)](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![Mark your filament at the top of the idler arm or PTFE tubing with a pen or permanent marker .](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/kxchETdWIVvODdvm.medium)

  ![](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/kARDW6GTMUw2ULaT.medium)

  ![](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/IUJquLnHH24ypQG5.medium)

  * To get a more exact value for your E-steps-per-mm, measure the exact amount of filament that is pushed out of your extruder.
  * Load filament into your extruder, just until it is gripped by the drive shaft (you can't pull it out without moving the large gear turning)
  * Mark your filament at the top of the idler arm or PTFE tubing with a pen or permanent marker .
  * Tell your printer to extrude 100mm of filament. Use your printer's LCD screen, or send it: G92 E0, then G1 E100 via your printer control software.
  * You may need to heat your HotEnd before your printer allows you to extrude filament. You can use M302 command to get around that.
  * Mark your filament again at the top of your idler arm or PTFE tubing
  * Eject your filament.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/96/824)
- ## [**Step 3**](#s825)

  ![With a ruler or calipers, measure the distance between the two marks on your filament.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![If the distance wasn't exactly 100mm, use a proportion to calculate a more precise E-steps-per-mm value.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif) ![New Esteps = Current Esteps x 100 / Actual Distance Extruded.](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  ![](https://assets.cdn.ifixit.com/static/images/modal/spinner.gif)

  * With a ruler or calipers, measure the distance between the two marks on your filament.
  * If the distance wasn't exactly 100mm, use a proportion to calculate a more precise E-steps-per-mm value.
  * New Esteps = Current Esteps x 100 / Actual Distance Extruded.
  * Enter that new value into your firmware or EEPROM as you did before.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/96/825)
- ## [**Step 4**](#s826)

  * Upload the new value to the firmware as you normally would. Typically this means plugging in your printer to your computer, selecting the correct COM port and board type, and pressing the upload button.
  * If you're unsure of how to update your printer's firmware, check with its manufacturer.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/96/826)

Almost done!

Finish Line

[Cancel: I did not complete this guide.](#)

One other person completed this guide.

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
