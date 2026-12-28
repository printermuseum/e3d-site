<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20201113120717/https://e3d-online.dozuki.com/Guide/VREF+adjustment+TMC/97 from 2020-11-13. Text and pictures belong to E3D-Online Ltd.

# VREF adjustment TMC - E3D-Online

# VREF adjustment TMC

* Favorites: 0

![VREF adjustment TMC](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/guide/NoImage_592x444.jpg)

Difficulty

Moderate

Steps

2

Time Required

[Suggest a time](https://e3d-online.dozuki.com/Guide/intro/meta/97)??

Sections

1

* [VREF adjustment TMC](#s829)
  2 steps

Flags

0

* [BackCalibration Guides](../../../c/Calibration_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/97)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/97/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/97)
* Embed This Guide

## Introduction

When changing the extruder motor to a compact but powerful motor (recommended for the Titan and Titan Aero) or Slimline motor (still useable but may require slower printing speeds) you will most likely require a slight adjustment to the stepper driver to ensure that you are not over or under powering the motor. Not over or underpowering is important in order to provide the ideal amount of torque for the extruder to run without skipping steps or overheating and damaging the motor.

For the Compact but powerful motor, the Maximum rated current that you should set the stepper driver to output is 1.68A.

For the Slimline motor, the maximum rated current that you should set the stepper driver to output is 1.4A.

- ## [**Step 1** What value should I use?](#s829)

  * Unlike the A4988 or the DRV 8825 stepper drivers the best way to set the TMC drivers is through trial and error.
  * Do not set the drivers to the maximum rated current of the stepper driver right away.
  * To start with set the VREF to 0.7v, if you find that there is not enough torque available increase the VREF in 0.1A steps until everything works.
  * Do not exceed 1.1v, this is the maximum rated VREF for the TMC drivers, setting values above this will risk over heating both the stepper driver and stepper motor and will result in loss of torque/ permanent damage.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/97/829)
- ## [**Step 2** Additional Information](#s830)

  * For additional information regarding the TMC drivers please see:
  * [https://learn.watterott.com/silentstepst...](https://learn.watterott.com/silentstepstick/faq/ "https://learn.watterott.com/silentstepstick/faq/")

  [Edit](https://e3d-online.dozuki.com/Guide/edit/97/830)

Almost done!

Finish Line

[Cancel: I did not complete this guide.](#)

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
