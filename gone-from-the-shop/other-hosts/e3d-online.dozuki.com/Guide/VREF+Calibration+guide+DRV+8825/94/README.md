<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210401111855/https://e3d-online.dozuki.com/Guide/VREF+Calibration+guide+DRV+8825/94 from 2021-04-01. Text and pictures belong to E3D-Online Ltd.

# VREF Calibration guide DRV 8825 - E3D-Online

# VREF Calibration guide DRV 8825

* Favorites: 0

![VREF Calibration guide DRV 8825](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/OtRAZQeSgcHFBMQ2.medium)

Difficulty

Moderate

Steps

4

Time Required

[Suggest a time](https://e3d-online.dozuki.com/Guide/intro/meta/94)??

Sections

1

* [VREF Calibration guide DRV 8825](#s817)
  4 steps

Flags

0

* [BackCalibration Guides](../../../c/Calibration_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/94)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/94/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/94)
* Embed This Guide

## Introduction

When changing the extruder motor to a compact but powerful motor (recommended for the Titan and Titan Aero) or Slimline motor (still useable but may require slower printing speeds) you will most likely require a slight adjustment to the stepper driver to ensure that you are not over or under powering the motor. Not over or underpowering is important in order to provide the ideal amount of torque for the extruder to run without skipping steps or overheating and damaging the motor.

For the Compact but powerful motor, the Maximum rated current that you should set the stepper driver to output is 1.68A.

For the Slimline motor, the maximum rated current that you should set the stepper driver to output is 1.4A.

- ## [**Step 1** The Formula](#s817)

  * VREF= Rated motor current / 2
  * VREF = 1.68 / 2
  * VREF = 0.84
  * It is always a good idea to add a 10% safety margin so that you are not running the stepper motor at the maximum rated current.
  * VREF with a 10% safety margin = 0.756v

  [Edit](https://e3d-online.dozuki.com/Guide/edit/94/817)
- ## [**Step 2** Measuring the current VREF](#s818)

  ![To work out what your current VREF is you need to use a multi-meter](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/vPLfOLP5ZsfGlGjI.medium)

  * To work out what your current VREF is you need to use a multi-meter
  * We are dealing with DC voltage so select the 2V DC option.
  * Make sure the printer board is fully powered, ie it must be powered by the power supply not just over USB to get a correct reading.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/94/818)
- ## [**Step 3** Measuring points.](#s819)

  ![Use the Red probe on the Potentiometer.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Use the Red probe on the Potentiometer.
  * Use the Black probe on the Ground Pin.
  * There is also a specific probing hole, however this can sometimes be blocked by the heatsink.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/94/819)
- ## [**Step 4**](#s827)

  ![The stepper driver was initially set to 1.319, this is too high and will over heat the stepper motor leadign to loss of toruq and a decreased lifespan.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![By rotating the potentiometer, in this case clockwise from the potion I was in you can decrease the VREF.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Please note the direction of turn to decrease may be different depending on the manufacturer of the stepper driver so always double check by rotating a small amount initially.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * The stepper driver was initially set to 1.319, this is too high and will over heat the stepper motor leadign to loss of toruq and a decreased lifespan.
  * By rotating the potentiometer, in this case clockwise from the potion I was in you can decrease the VREF.
  * Please note the direction of turn to decrease may be different depending on the manufacturer of the stepper driver so always double check by rotating a small amount initially.
  * It can be difficult to get the value spot on, It's better to set the VREF slightly lower than it is to set it slightly higher.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/94/827)

Almost done!

Finish Line

[Cancel: I did not complete this guide.](#)

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
