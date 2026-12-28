<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20200619184808/https://e3d-online.dozuki.com/Guide/Flow+rate+(Extrusion+multiplier)+calibration+guide./89 from 2020-06-19. Text and pictures belong to E3D-Online Ltd.

# Flow rate (Extrusion multiplier) calibration guide. - E3D-Online

# Flow rate (Extrusion multiplier) calibration guide.

* Favorites: 0
* Completions: 3

![Flow rate (Extrusion multiplier) calibration guide.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/jG5loPYRDlKxJBxI.medium)

Difficulty

Moderate

Steps

10

Time Required

[Suggest a time](https://e3d-online.dozuki.com/Guide/intro/meta/89)??

Sections

1

* [Flow rate (Extrusion multiplier) calibration guide.](#s790)
  10 steps

Flags

0

* [BackCalibration Guides](../../../c/Calibration_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/89)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/89/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/89)
* Embed This Guide

## Introduction

In relation to this guide Flow rate or Extrusion multiplier (from here on out referred to as flow rate) refers to the slicer setting that determines how much plastic is being extruded. By default flow rate is typically set to 1.0 or 100% depending on the slicer in question. By setting the flow rate to 1.2 or 120% you are increasing the flow rate by 20%.

Different types filaments have different densities, and even different colours of the same filament brand can have different extrusion properties which can lead to either under or over extrusion which creates defects in the print quality that you obtain. Calibrating your flow rate will also help improve the accuracy of the printed geometry compared to the original geometry of the CAD model.

Before progressing with this guide it is assumed that you have already calibrated the esteps per mm so that when you extrude 100mm of filament the stepper motor is actually extruding 100mm of the filament. If you have not already done this please read the esteps per mm guide before continuing.

Another factor that you should look into before continuing is the filament diameter. The slicer, unless you are using a filament diameter sensor, assumes that the filament diameter is a constant. In reality, this is not the case filaments have a tolerance meaning that 1 .75mm filament can vary in size depending on the tolerance stated by the manufacturer, with higher quality filaments having smaller tolerances. These changes in size will be a variable that you won't be able to iron out completely, however, the effects can be reduced by taking an average filament diameter of the particular spool that you are working with and using the average figure instead of the 1.75, or 2.85mm that you have set in the slicer.

* Make sure you have the correct nozzle diameter setup in your slicer, and if necessary your firmware.

* Make sure you have the correct filament diameter setup in your slicer and firmware (ideally this would be the average taken by the particular spool, but you can just use 1.75mm or 2.85mm).

* Make sure the Nozzle is clear and not partially blocked, do a couple of cold pulls until the tip of the filament comes out clean.

* Make sure the nozzle you are using hasn't been worn down, ie if it's a brass nozzle make sure it hasn't been used for any abrasive filaments such as wood fill, metal fills, glow in the dark or carbon fibre filled filaments.

* Make sure you use a fixed extrusion temperature if you are not sure what temperature you should be using you should try printing a temperature calibration tower.

- ## [**Step 1** Load the model](#s790)

  ![Load the test model in your slicer of choice](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/v2lPJpKGjaBgZUdq.medium)

  * Load the test model in your slicer of choice
  * For this guide Cura is being used but the same process is transferable to other slicers.
  * The model can be found here: [https://www.thingiverse.com/thing:334229...](https://www.thingiverse.com/thing:3342293 "https://www.thingiverse.com/thing:3342293")

  [Edit](https://e3d-online.dozuki.com/Guide/edit/89/790)
- ## [**Step 2** Wall thickness](#s791)

  ![Slicers typically will use 20% as the value of the extrusion width, this is due to an effect known as die swell. so for example, if you are using a 0.4mm nozzle the wall thickness, track width or extrusion width should be set to 0.48](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/UgduDh1sMFEfEVor.medium)

  * Slicers typically will use 20% as the value of the extrusion width, this is due to an effect known as die swell. so for example, if you are using a 0.4mm nozzle the wall thickness, track width or extrusion width should be set to 0.48
  * it is recommended to calibrate flow using a double wall thickness as this also allows you to judge the adhesion between the walls. so set the wall line count to 2.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/89/791)
- ## [**Step 3** Infill Density](#s792)

  ![in order to actually measure the wall thickness you will need to make sure the model is hollow, set the infill density to 0%.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * in order to actually measure the wall thickness you will need to make sure the model is hollow, set the infill density to 0%.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/89/792)
- ## [**Step 4** Top and Bottom layers](#s793)

  ![you will not be needing the top and bottom layers for this test, so set the Top layers to 0 and the Bottom layers to 0.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * you will not be needing the top and bottom layers for this test, so set the Top layers to 0 and the Bottom layers to 0.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/89/793)
- ## [**Step 5**](#s794)

  ![You can use a Brim to help with bed adhesion as the surface area is fairly small, this also gives you a place to write notes for future reference.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * You can use a Brim to help with bed adhesion as the surface area is fairly small, this also gives you a place to write notes for future reference.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/89/794)
- ## [**Step 6**](#s796)

  ![Double check the print path using the layer view, you will have to select prepare for the path to show up.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Double check the print path using the layer view, you will have to select prepare for the path to show up.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/89/796)
- ## [**Step 7** Initial thickness.](#s795)

  ![Take an average measurement of the wall thickness of all 4 walls using a pair of calipers. Ideally take 2 measurements per wall, ie 8 measurements in total.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Take an average measurement of the wall thickness of all 4 walls using a pair of calipers. Ideally take 2 measurements per wall, ie 8 measurements in total.
  * In this example the wall thickness is 0.72mm
  * New flow rate = (expected wall thickness ÷ actual wall thickness) x current flow rate
  * New flow rate = (0.96 ÷ 0.72) x 100
  * New flow rate = 133 or 1.33
  * you should take the measurements towards the top of the wall to avoid any errors cased by the brim or by the elephant foot effect.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/89/795)
- ## [**Step 8**](#s797)

  ![You may have to repeat this process a couple of times to dial in the measurements.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * You may have to repeat this process a couple of times to dial in the measurements.
  * This time the average wall thickness is 0.92mm
  * New flow rate = (0.96 ÷ 0.92) x 133
  * New flow rate = 139 or 1.39

  [Edit](https://e3d-online.dozuki.com/Guide/edit/89/797)
- ## [**Step 9**](#s798)

  ![The wall thickness now measures an average of 0.96mm.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * The wall thickness now measures an average of 0.96mm.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/89/798)
- ## [**Step 10**](#s1795)

  * For different nozzle sizes I would recommend having a look at these models by petrzmax on thingiverse.com [https://www.thingiverse.com/thing:339799...](https://www.thingiverse.com/thing:3397997/files "https://www.thingiverse.com/thing:3397997/files")

  [Edit](https://e3d-online.dozuki.com/Guide/edit/89/1795)

Almost done!

Finish Line

[Cancel: I did not complete this guide.](#)

3 other people completed this guide.

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
