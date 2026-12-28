<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20201215013842/https://e3d-online.dozuki.com/Guide/12+-+Multi-Material+Calibration./114 from 2020-12-15. Text and pictures belong to E3D-Online Ltd.

# 12 - Multi-Material Calibration. - E3D-Online

# 12 - Multi-Material Calibration.

* Favorites: 0
* Completions: 6

![12 - Multi-Material Calibration.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/NxDHAMhSnFhBgDrw.medium)

Difficulty

Moderate

Steps

9

Time Required

00:30:00

Sections

1

* [12 - Multi-Material Calibration.](#s1307)
  9 steps

Flags

0

* [BackToolChanger and Motion System Assembly Guides](../../../c/ToolChanger_and_Motion_System_Assembly_Guides/README.md)
* [Full Screen](https://e3d-online.dozuki.com/Guide/embed/114)
* Options

* [Download PDF](https://e3d-online.dozuki.com/GuidePDF/link/114/en)
* [Edit](https://e3d-online.dozuki.com/Guide/edit/114)
* Embed This Guide

- ## [**Step 1** Load Up.](#s1307)

  ![Install filament into each of the four tools.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/nXAgZZtTmGVNqLYC.medium)

  * Install filament into each of the four tools.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/114/1307)
- ## [**Step 2** Offsets.](#s1308)

  ![The config.g file has approximate numbers for the tool offsets, set by a G10 command towards the end of the file.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/PoQTf1syaU1Wm1lH.medium)

  * The config.g file has approximate numbers for the tool offsets, set by a G10 command towards the end of the file.
  * This guide will fine tune those offsets so you can print multi materials.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/114/1308)
- ## [**Step 3** T0](#s1309)

  ![Set the Active temperatures for the Tools and Bed for the material(s) you are using. In this case I am using PLA.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Set the Active temperatures for the Tools and Bed for the material(s) you are using. In this case I am using PLA.
  * Remember to Home the machine and Mesh Compensate the bed.
  * When ready run **ToolChanger - Calibration.gcode**.
  * We are using T0 as the datum for calibrating the tools. T0 will not have any alterations to its G10 offsets.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/114/1309)
- ## [**Step 4** T1, T2 & T3.](#s1310)

  ![Each tool will print matching X &amp; Y Vernier scales.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![The major divisions are 100 microns and the minor are 50 microns.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![If the scale for the X-Axis is shifted left, then you add the adjustment to the current offset.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Each tool will print matching X & Y Vernier scales.
  * The major divisions are 100 microns and the minor are 50 microns.
  * If the scale for the X-Axis is shifted left, then you add the adjustment to the current offset.
  * If the scale for the Y-Axis is shifted towards the front of the machine then the adjustment is added to the current offset.
  * There are + & - symbols to help make the process easier to understand.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/114/1310)
- ## [**Step 5** Numbers.](#s1311)

  ![Make a note of the offsets for each tool.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Make the adjustments in config.g.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Make a note of the offsets for each tool.
  * Make the adjustments in config.g.
  * Save the file.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/114/1311)
- ## [**Step 6** Z-Axis.](#s1312)

  ![Carefully list up a pair of verniers.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Using calipers measure the T0 print.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Measure the T&lt;1,2,3&gt; print.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Carefully list up a pair of verniers.
  * Using calipers measure the T0 print.
  * Measure the T<1,2,3> print.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/114/1312)
- ## [**Step 7** Z-Axis.](#s1313)

  ![Make a note of the difference for each tool.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Adjust the number in config.g](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Make a note of the difference for each tool.
  * Adjust the number in config.g
  * Note that the values must be reversed. For example T1 adjustment is -0.12. The value must be added (changes for - to +) to the current offset.
  * Save the config.g file and reboot the machine.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/114/1313)
- ## [**Step 8** Print.](#s1314)

  ![Home the machine after the reboot.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * Home the machine after the reboot.
  * Reprint the calibration file and check that the adjustments have worked.

  [Edit](https://e3d-online.dozuki.com/Guide/edit/114/1314)
- ## [**Step 9** Print!](#s1315)

  ![When you are happy with the calibration go ahead and run a multi material print.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![The included kraken.gcode file should run just great.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif) ![Download the Kraken.](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  ![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)

  * When you are happy with the calibration go ahead and run a multi material print.
  * The included kraken.gcode file should run just great.
  * Download the [Kraken](https://www.thingiverse.com/thing:223015).
  * Download slicer profiles from [GitHub](https://github.com/e3donline/Slicer-Profiles).

  [Edit](https://e3d-online.dozuki.com/Guide/edit/114/1315)

Almost done!

Finish Line

[Cancel: I did not complete this guide.](#)

6 other people completed this guide.

### Embed this guide

Choose a size and copy the code below to embed this guide as a small widget on your site / forum.

### Preview
