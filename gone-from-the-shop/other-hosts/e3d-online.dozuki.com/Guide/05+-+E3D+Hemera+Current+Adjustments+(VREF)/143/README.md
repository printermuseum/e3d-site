<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210507214700/https://e3d-online.dozuki.com/Guide/05+-+E3D+Hemera+Current+Adjustments+(VREF)/143 from 2021-05-07. Text and pictures belong to E3D-Online Ltd.

# 05 - E3D Hemera Current Adjustments (VREF) - E3D-Online

# 05 - E3D Hemera Current Adjustments (VREF)

* Favorites: 0
* Completions: 7

![05 - E3D Hemera Current Adjustments (VREF)](https://assets.cdn.ifixit.com/static/images/guide/NoImage_592x444.jpg)

Difficulty

Moderate

Steps

8

Time Required

[Suggest a time](https://e3d-online.dozuki.com/Guide/intro/meta/143)??

Sections

1

* [05 - E3D Hemera Current Adjustments (VREF)](#s1763)
  8 steps

Flags

0

* [Back01 - Hemera Assembly Guides](../../../c/Hemera_Assembly_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/143)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/143/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/143)
* Embed This Guide

- ## [**Step 1** 05 - E3D Hemera Current Adjustments (VREF)](#s1763)

  * The standard Hemera motor has a rated motor current of 1.33A.
  * This value is likely to be different from the motor you may have been previously using with your printer.
  * In order to provide the Hemera motor with the correct amount of current, so as to have it's ideal torque level, and not over heat, it is required to make some adjustments to the VREF on your stepper drivers.
  * This guide will provide the information needed for the 3 most common stepper driver types. A4988, DRV8825 and the TMC drivers.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/143/1763)
- ## [**Step 2** A4988](#s1764)

  * A4988 calculation.
  * VREF = Rated Motor Current x 8 x Rsense
  * VREF = 1.33 x 8 x 0.05
  * VREF = 0.532
  * It is advised to add a 10% safety margin to avoid any over heating, decreasing the lifespan of the driver.
  * 0.532 - 0.0532 = 0.4788
  * In order to make the adjustment easier this figure can be rounded up to 0.5v
  * For the A4988 driver, make sure to check the Rsense value on your mainboard or stepstick module. Rsense is not always 0.05 Ohm. Creality regularly uses a Rsense value of 0.10 Ohm on their mainboards for this driver. Using an incorrect Rsense value results in an incorrect current setting.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/143/1764)
- ## [**Step 3** DRV 8825](#s1765)

  * DRV 8825 calculation
  * VREF = Rated Motor Current / 2
  * VREF = 1.33/2
  * VREF = 0.665
  * It is advised to add a 10% safety margin to avoid any over heating, decreasing the lifespan of the driver.
  * 0.665 - 0.0665 = 0.5985
  * In order to make the adjustment easier this value can be rounded up to 0.6v

  [Edit](https://e3d-online.dozuki.com/Guide/edit/143/1765)
- ## [**Step 4** LV 8729](#s1793)

  * LV 8729 calculation:
  * VREF = Max current / 2
  * VREF = 1.33 / 2
  * VREF = 0.665
  * It is advised to add a 10% safety margin to avoid any over heating, decreasing the lifespan of the driver.
  * 0.665 - 0.0665 = 0.5985
  * In order to make the adjustment easier this value can be rounded up to 0.6

  [Edit](https://e3d-online.dozuki.com/Guide/edit/143/1793)
- ## [**Step 5** Duet](#s1766)

  * Duet settings,
  * In typical use cases the current setting should be 60% - 90% the rated current of the stepper motor.
  * In the case of Hemera that would mean setting the current to between 0.798 A - 1.197 A.
  * for more information please see: [https://duet3d.dozuki.com/Wiki/Setting\_m...](https://duet3d.dozuki.com/Wiki/Setting_motor_currents "https://duet3d.dozuki.com/Wiki/Setting_motor_currents")

  [Edit](https://e3d-online.dozuki.com/Guide/edit/143/1766)
- ## [**Step 6** TMC driver family](#s1794)

  * The TMC driver series uses a root mean square (RMS) value for the calculations.
  * RMS = Max rated current / 1.41
  * RMS = 1.33 / 1.41
  * RMS = 0.94

  [Edit](https://e3d-online.dozuki.com/Guide/edit/143/1794)
- ## [**Step 7** TMC 2100, 2208, 2130, 2209 (Standalone)](#s1791)

  * TMC 2100 calculation:
  * VREF= (RMS current x 2.5) / 1.77
  * VREF = (0.94 x 2.5) / 1.77
  * VREF = 2.35 / 1.77
  * VREF = 1.33
  * It is advised to add a 10% safety margin to avoid any over heating, decreasing the lifespan of the driver.
  * 1.33 - 0.133 = 1.197
  * VREF = 1.197

  [Edit](https://e3d-online.dozuki.com/Guide/edit/143/1791)
- ## [**Step 8** More information](#s1781)

  * For more specific information regarding setting current with TMC drivers please refer to the datasheet for your specific step stick/ driver being used.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/143/1781)

Almost done!

Finish Line

[Cancel: I did not complete this guide.](#)

7 other people completed this guide.

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
