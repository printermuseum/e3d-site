<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210117051402/https://e3d-online.dozuki.com/Guide/Calibrating+Printing+temperature/91 from 2021-01-17. Text and pictures belong to E3D-Online Ltd.

# Calibrating Printing temperature - E3D-Online

# Calibrating Printing temperature

* Favorites: 0

![Calibrating Printing temperature](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/nuxUequPo2bKbwtC.medium)

Difficulty

Moderate

Steps

11

Time Required

[Suggest a time](https://e3d-online.dozuki.com/Guide/intro/meta/91)??

Sections

1

* [Calibrating Printing temperature](#s799)
  11 steps

Flags

0

* [BackCalibration Guides](../../../c/Calibration_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/91)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/91/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/91)
* Embed This Guide

## Introduction

Your filament will come with a suggested temperature range for printing. For example, Spoolworks EDGE (PETG) has a suggested temperature range of 230-250°C. 20°C is a large difference in temperature when it comes to 3d printing and whilst you will get away with just picking the middle value of 240°C calibrating the print temperature will help improve the surface finish quality and the interlayer adhesion.

You will also find that the print speed has an impact on the print temperature required, for faster print speeds you will have to increase the temperature and for lower print speeds you will need to lower the

One of the easiest ways to calibrate your printing temperature is to use a temperature calibration tower, there are many of these available on Thingiverse all with different features, but the main aspect you are looking for is the chunks, and ideally, try not to choose a model with temperature embossed for PLA when you will be calibrating PETG, as this will just cause confusion. We have a simple temperature calibration tower that we recommend that can be found here: [https://www.thingiverse.com/thing:335811...](https://www.thingiverse.com/thing:3358113 "https://www.thingiverse.com/thing:3358113")

- ## [**Step 1** Calibrating Printing temperature](#s799)

  ![Upload the model to your slicer, for this example Cura is being used.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/nuxUequPo2bKbwtC.medium) ![Click on custom mode to open up the additional options.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/nuxUequPo2bKbwtC.medium)

  ![](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/CsnwnRcPORx2DvIC.medium)

  * Upload the model to your slicer, for this example Cura is being used.
  * Click on custom mode to open up the additional options.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/91/799)
- ## [**Step 2** Select material.](#s800)

  ![Select the material you will be using as a base to work from.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/5U3lH2VqpZmFLSF5.medium)

  * Select the material you will be using as a base to work from.
  * For this example CPE is selected because it's the closest profile to EDGE (PETG)

  [Edit](https://e3d-online.dozuki.com/Guide/edit/91/800)
- ## [**Step 3** Select Layer height.](#s801)

  ![0.2 is a good choice for a quick calibration model.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * 0.2 is a good choice for a quick calibration model.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/91/801)
- ## [**Step 4**](#s802)

  ![Set the infill density to 0% this will help reduce the amount of material used for the test.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Set the infill density to 0% this will help reduce the amount of material used for the test.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/91/802)
- ## [**Step 5**](#s803)

  ![There is no need for any top layers, this will increase the print time and won't provide any additional information.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * There is no need for any top layers, this will increase the print time and won't provide any additional information.
  * In order to help keep the print on the bed it's a good idea to use 2 base layers. as well as a brim.
  * This tower is tall and thin so it risks getting pulled off the print bed.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/91/803)
- ## [**Step 6** Inspect the layer heights](#s805)

  ![We will be triggering the change in temperature using the layer heights, to view this you need to 'prepare' the model](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![With a 0.2mm layer height we would be looking for the print temperature to be lowest at layer 0, In this example we are looking at a spool of EDGE, so will start at 220°C](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * We will be triggering the change in temperature using the layer heights, to view this you need to 'prepare' the model
  * With a 0.2mm layer height we would be looking for the print temperature to be lowest at layer 0, In this example we are looking at a spool of EDGE, so will start at 220°C
  * We can then see the second chunk begins at layer 48, so this is where the first trigger will be. The third chunk will begin at layer 98, the rest of the layers follow this same pattern.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/91/805)
- ## [**Step 7** Custom gcode](#s804)

  ![In order to change the temperature at the different chunks you will need to enter some custom Gcode, luckily cura makes this realy simple.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Click Extensions &gt; Post Processing &gt; Modify Gcode](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * In order to change the temperature at the different chunks you will need to enter some custom Gcode, luckily cura makes this realy simple.
  * Click Extensions > Post Processing > Modify Gcode
  * This should open up a window called post processing scripts.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/91/804)
- ## [**Step 8**](#s806)

  ![Change the trigger parameter to layer height and enter 48.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Change the trigger parameter to layer height and enter 48.
  * Set the behaviour to keep value.
  * Number of layers to 1, this means it will change the temperature over 1 layer, this should give a crisper visual gradient between temperatures.
  * Select change extruder 1 temp to 225°C (or 5°C above the previous temperature.)
  * If you find the print isn't sticking down to the bed you might want the first chunk to be printed at the middle value of the recommended print temperature, and start the test from the second chunk.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/91/806)
- ## [**Step 9**](#s807)

  ![Do this for the rest of the chunks.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Do this for the rest of the chunks.
  * Cura will remember these post processing scripts, so after calibrating the temperature remember to delete these otherwise it will continue to change temperature at these layer heights for all of your prints.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/91/807)
- ## [**Step 10**](#s808)

  ![it's a good idea to write down the temperatures on the back side for future reference.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![It also allows you to compare the effects of print speed and temperature.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![It also allows you to compare the effects of print speed and temperature.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * it's a good idea to write down the temperatures on the back side for future reference.
  * It also allows you to compare the effects of print speed and temperature.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/91/808)
- ## [**Step 11**](#s809)

  ![So how do you judge the best temperature?](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![You are looking for a balance of the best visually smooth a neat surface finish and a good inter layer adhesion.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * **So how do you judge the best temperature?**
  * You are looking for a balance of the best visually smooth a neat surface finish and a good inter layer adhesion.
  * Obviously if you are more concerned about the look of the print choose the best looking temperature, and if you are looking for the best inter-layer adhesion pick the strongest part.
  * it isn't the most accurate way of determining inter layer adhesion but because of the induced weakness of the cut away on the front the weaker inter layer adhesion will pull apart more easily than the chunks with stronger inter layer adhesion.
  * The roughness of the higher print temperatures is most likely caused by slight over extrusion, you will be able to improve the surface finish by calibrating the flow rate.
  * You may notice a difference in the best chunk based on changing the print speed. This is a good means of testing the ideal temperature for the print speed you will be using.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/91/809)

Almost done!

Finish Line

[Cancel: I did not complete this guide.](#)

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
