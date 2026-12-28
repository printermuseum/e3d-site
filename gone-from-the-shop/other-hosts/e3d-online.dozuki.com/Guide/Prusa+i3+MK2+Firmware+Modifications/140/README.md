<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20200925200230/https://e3d-online.dozuki.com/Guide/Prusa+i3+MK2+Firmware+Modifications/140 from 2020-09-25. Text and pictures belong to E3D-Online Ltd.

# Prusa i3 MK2 Firmware Modifications - E3D-Online

# Prusa i3 MK2 Firmware Modifications

* Favorites: 0

![Prusa i3 MK2 Firmware Modifications](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/fHsbGsRFrCcZrnAv.medium)

Difficulty

Easy

Steps

5

Time Required

[Suggest a time](https://e3d-online.dozuki.com/Guide/intro/meta/140)??

Sections

1

* [Prusa i3 MK2 Firmware Modifications](#s1688)
  5 steps

Flags

0

* [Back03 - Hemera Firmware Modifications](../../../c/Hemera_Firmware_Modifications/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/140)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/140/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/140)
* Embed This Guide

- ## [**Step 1** Prusa i3 MK2 Firmware Modifications](#s1688)

  * Because the Prusa i3 MK2 already uses an E3D HotEnd the firmware change for Hemera consists of simply of changing the extruder steps per mm.
  * Rather than flashing new firmware one of the easiest methods is to simply send an M code command to update the steps per mm.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/140/1688)
- ## [**Step 2**](#s1689)

  ![Download and Install Proterface.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/tAyvWiQWgLciBEqr.medium)

  * Download and Install Proterface.
  * <https://www.pronterface.com/>

  [Edit](https://e3d-online.dozuki.com/Guide/edit/140/1689)
- ## [**Step 3**](#s1690)

  ![Check the baudrate is 115200](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Check the baudrate is 115200
  * Check you have the correct COM port selected. (this will be different from computer to computer)
  * Then click connect

  [Edit](https://e3d-online.dozuki.com/Guide/edit/140/1690)
- ## [**Step 4**](#s1692)

  ![Type in M 503 to view the currently stored settings.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Type in M 503 to view the currently stored settings.
  * From this you should see the Esteps per mm is 161.30, unless you have calibrated the Esteps seperatly.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/140/1692)
- ## [**Step 5**](#s1693)

  ![Send M92 409 to the command line.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Send M92 409 to the command line.
  * This should set the E steps to 409.
  * In order to store that to the EEPROM you need to follow up with a M500 command.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/140/1693)

Almost done!

Finish Line

[Cancel: I did not complete this guide.](#)

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
