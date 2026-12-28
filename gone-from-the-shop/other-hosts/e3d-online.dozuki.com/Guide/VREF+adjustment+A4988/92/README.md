<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210310014027/https://e3d-online.dozuki.com/Guide/VREF+adjustment+A4988/92 from 2021-03-10. Text and pictures belong to E3D-Online Ltd.

# VREF adjustment A4988 - E3D-Online

This guide has more recent changes. Switch to the latest [unverified version](https://e3d-online.dozuki.com/Guide/VREF+adjustment+A4988/92?revisionid=HEAD).

# VREF adjustment A4988

* Favorites: 0
* Completions: 1

![VREF adjustment A4988](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/de5hKAgCsOG5dNsO.medium)

Difficulty

Moderate

Steps

6

Time Required

00:10:00

Sections

1

* [VREF adjustment A4988](#s812)
  6 steps

Flags

0

* [BackCalibration Guides](../../../c/Calibration_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/92)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/92/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/92)
* Embed This Guide

## Introduction

When changing the extruder motor to a compact but powerful motor (recommended for the Titan and Titan Aero) or Slimline motor (still useable but may require slower printing speeds) you will most likely require a slight adjustment to the stepper driver to ensure that you are not over or under powering the motor. Not over or underpowering is important in order to provide the ideal amount of torque for the extruder to run without skipping steps or overheating and damaging the motor.

For the Compact but powerful motor, the Maximum rated current that you should set the stepper driver to output is 1.68A.

For the Slimline motor, the maximum rated current that you should set the stepper driver to output is 1.4A.

- ## [**Step 1** Work out the Rsense](#s812)

  ![In order to get an accurate result from the calculation you need to work out what resistors your A4988 uses. Different manufacturers use different resistors which affects the final settable figure.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/nu3WYtc6kFBVxbDj.medium)

  * In order to get an accurate result from the calculation you need to work out what resistors your A4988 uses. Different manufacturers use different resistors which affects the final settable figure.
  * In terms of Pololu A4988's, boards made before Jan 2017 used an Rsense value of 0.050, boards made after Jan 2017 use a value of 0.068
  * Other reprap boards may use different values so make sure you refer to the data sheet.
  * The A4988 boards that we sell are based on the Pololu board and therefore use a resense value of 0.05.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/92/812)
- ## [**Step 2** The formula](#s813)

  * VREF = Rated motor current x 8 x Rsense
  * VREF = 1.68 x 8 x 0.05
  * VREF = 0.672
  * it's always a good idea to provide a 10% safety margin to make sure your not running components at the maximum rating.
  * VREF with a 10% safety margin = 0.6

  [Edit](https://e3d-online.dozuki.com/Guide/edit/92/813)
- ## [**Step 3** Measuring the current VREF](#s814)

  ![To work out what your current VREF is you need to use a multi-meter](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * To work out what your current VREF is you need to use a multi-meter
  * We are dealing with DC voltage so select the 2V DC option.
  * Make sure the printer board is fully powered, ie it must be powered by the power supply not just over USB to get a correct reading.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/92/814)
- ## [**Step 4**](#s815)

  ![Use the red probe on the potentiometer,](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Use the Black probe on the Ground Pin.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Use the red probe on the potentiometer,
  * Use the Black probe on the Ground Pin.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/92/815)
- ## [**Step 5**](#s820)

  ![In order to rotate the potentiometer you will need a ceramic screw driver to prevent shorting out any of the components whilst performing the adjustment.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * In order to rotate the potentiometer you will need a ceramic screw driver to prevent shorting out any of the components whilst performing the adjustment.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/92/820)
- ## [**Step 6** Fine tuning.](#s816)

  ![From the first reading the VREF was set to 0.845v this is too high and will lead to the motor over heating and may loose torque and begin under extruding.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![By rotating the potentiometer anticlockwise you can decrease the VREF.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * From the first reading the VREF was set to 0.845v this is too high and will lead to the motor over heating and may loose torque and begin under extruding.
  * By rotating the potentiometer anticlockwise you can decrease the VREF.
  * The second image shows the correct 0.6v set, being exactly on the dot isn't vital in this case as we are below the maximum rating of the motor.
  * Depending on the manufacturer of the board the direct of rotation may be different so check before turning it too far.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/92/816)

Almost done!

Finish Line

[Cancel: I did not complete this guide.](#)

One other person completed this guide.

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
