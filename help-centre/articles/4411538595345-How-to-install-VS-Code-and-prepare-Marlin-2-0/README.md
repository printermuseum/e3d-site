<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20241209044758/https://e3d-online.zendesk.com/hc/en-us/articles/4411538595345-How-to-install-VS-Code-and-prepare-Marlin-2-0 from 2024-12-09. Text and pictures belong to E3D-Online Ltd.

# How to install VS Code and prepare Marlin 2.0 – E3D Help Centre

# [Preparation](#h_01FFQ6Q1H0ZTT5HDZES5H8ARCJ)

This is a generic guide for getting started with Marlin 2.0 Firmware. 

Visual Studio Code is used to compile Marlin 2.0 Firmware with the help of the PlatformIO extension. This guide will take you through the process of installing these and finding a Marlin configuration that best fits your printer.

You can load higher resolution versions of images by clicking on them

[![VS_Code_Download.png](../../pictures-and-files/4406826162577-VS_Code_Download.png)](../../pictures-and-files/4406826162577-VS_Code_Download.png)

1. Download and install Visual studio code:

```
 https://code.visualstudio.com/ 
```

[![Status_Bar3.png](../../pictures-and-files/4406896507665-Status_Bar3.png)](../../pictures-and-files/4406896507665-Status_Bar3.png)

[![Show_Status_Bar.png](../../pictures-and-files/4406884056849-Show_Status_Bar.png)](../../pictures-and-files/4406884056849-Show_Status_Bar.png)

2. Once installed, check to see if the icons on the left-hand side are visible. If they are not you will need to toggle the visibility by selecting:

```
 View -> Appearance -> Show Status Bar
```

[![extensions.png](../../pictures-and-files/4406884176017-extensions.png)](../../pictures-and-files/4406884176017-extensions.png)

3. Select the extension's icon, this should open up a list of potential extensions.

[![platformio.png](../../pictures-and-files/4406915068305-platformio.png)](../../pictures-and-files/4406915068305-platformio.png)

4. Type PlatformIO into the search bar that pops up, then select install.

# [Source Firmware](#h_01FFQ6QCJGQVVH2HFR30K980N2)

5. Go to the Marlin downloads page.

```
https://marlinfw.org/meta/download/
```

[![Download_Marlin3.png](../../pictures-and-files/4406915286545-Download_Marlin3.png)](../../pictures-and-files/4406915286545-Download_Marlin3.png)

6. Download the latest release of Marlin 2.0 firmware.

This guide demonstrates the latest (stable) build. You may consider using the nightly bugfix for the most up to date version of marlin, there is also a bugfix variant of the configurations files. The process should be the same, the file name, however, being slightly different.

[![Download_Marlin4.png](../../pictures-and-files/4406922909073-Download_Marlin4.png)](../../pictures-and-files/4406922909073-Download_Marlin4.png)

7.  Before closing the window under configurations click View/ Download.

This should take you to their GitHub page containing printer-specific configuration options.

[![Screenshot_2021-09-09_0932551.png](../../pictures-and-files/4406915486865-Screenshot_2021-09-09_0932551.png)](../../pictures-and-files/4406915486865-Screenshot_2021-09-09_0932551.png)

8. This will take you to the GitHub page, Select:

```
Code -> Download Zip
```

[![Screenshot_2021-09-09_1004451.png](../../pictures-and-files/4406915928849-Screenshot_2021-09-09_1004451.png)](../../pictures-and-files/4406915928849-Screenshot_2021-09-09_1004451.png)

9. At this stage there should now be two new zipped up files in your downloads:

```
Configurations-release-x
```

and:

```
Marlin-2.0.x
```

Extract both of these into a new folder and place it somewhere easy to find. 

![Screenshot_2021-09-09_121307.png](../../pictures-and-files/4406925780753-Screenshot_2021-09-09_121307.png)

![Screenshot_2021-09-09_111438.png](../../pictures-and-files/4406924808849-Screenshot_2021-09-09_111438.png)

![Screenshot_2021-09-09_111503.png](../../pictures-and-files/4406924808593-Screenshot_2021-09-09_111503.png)

![Screenshot_2021-09-09_112144.png](../../pictures-and-files/4406917349905-Screenshot_2021-09-09_112144.png)

10. Open the folder and navigate to examples:

```
Configurations-release-x -> config -> examples
```

Here you will find a list of printer manufacturers.

Sort through and find one which corresponds to your setup. If you can't find your exact setup, use the closest one you can find.

Let's say we are using an Ender 3 with an SKR 1.4 Mainboard. For this setup we would navigate to 'Creality' then to 'Ender 3' and then to 'BigTreeTech SKR 1.4'. 

![Screenshot_2021-09-09_114154.png](../../pictures-and-files/4406917781137-Screenshot_2021-09-09_114154.png)

11. You should now be looking at a list of files including a 'Configuration.h' and 'Configuration\_adv.h'. **Copy the contents of this folder.**

There may be other files included such as '\_Bootscreen.h' or '\_Statusscreen.h' included in your chosen folder. Make sure these are also copied over.

![Screenshot_2021-09-09_123226.png](../../pictures-and-files/4406926155665-Screenshot_2021-09-09_123226.png)

![Screenshot_2021-09-09_123113.png](../../pictures-and-files/4406926131217-Screenshot_2021-09-09_123113.png)

12. Navigate back to your original folder (where you moved the extracted folders to) and open:

```
Marlin-2.0.x -> Marlin
```

![Screenshot_2021-09-09_142549.png](../../pictures-and-files/4406930304017-Screenshot_2021-09-09_142549.png)

![Screenshot_2021-09-09_142801.png](../../pictures-and-files/4406928186129-Screenshot_2021-09-09_142801.png)

13. Paste the files you copied into the folder called 'Marlin'.

You should be prompted with 'The destination has 2 files with the same names'. Make sure to click - 'Replace the files in the destination'.

![Screenshot_2021-09-09_1448321.png](../../pictures-and-files/4406930890129-Screenshot_2021-09-09_1448321.png)

14. Return to Visual Studio Code and click the platform io icon on the left toolbar, then select:

```
Open -> Home -> Open Project
```

![Screenshot_2021-09-09_145953.png](../../pictures-and-files/4406930954641-Screenshot_2021-09-09_145953.png)

![1.png](../../pictures-and-files/4406938747025-1.png)

16. Navigate to the location of the two folders you unzipped. Open:

```
Marlin-2.0.x
```

look for the file:

```
platformio.ini
```

you won't be able to select it, but as long as it's in the folder structure select:

```
Open 'Marlin-2.0.x'
```

17. Before making changes to the firmware you will need to make sure PlatformIO is using the correct environment. This will vary depending on your mainboard.

[![Screenshot_2021-09-10_0934511.png](../../pictures-and-files/4406960371985-Screenshot_2021-09-10_0934511.png)](../../pictures-and-files/4406960371985-Screenshot_2021-09-10_0934511.png)

To find out which environment to use, we need to navigate to 'pins.h':

```
Marlin -> src -> pins -> pins.h.
```

[![Screenshot_2021-09-10_0939491.png](../../pictures-and-files/4406960570385-Screenshot_2021-09-10_0939491.png)](../../pictures-and-files/4406960570385-Screenshot_2021-09-10_0939491.png)

Once you have 'pins.h' open, use Ctrl + F on your keyboard to bring up the find bar. Then type the name of your Mainboard into this bar and find the corresponding environment.

[![Screenshot_2021-09-10_0947321.png](../../pictures-and-files/4406966677137-Screenshot_2021-09-10_0947321.png)](../../pictures-and-files/4406966677137-Screenshot_2021-09-10_0947321.png)

If you were using a regular SKR1.4 board, you would need to use LPC1768:

[![Screenshot_2021-09-10_1013121.png](../../pictures-and-files/4406972633873-Screenshot_2021-09-10_1013121.png)](../../pictures-and-files/4406972633873-Screenshot_2021-09-10_1013121.png)

18. Navigate to the 'platformio.ini' tab in the explorer tab on the left of your screen and change the 'default\_envs' to the one which corresponds to your Board.

[![Screenshot_2021-09-10_1044161.png](../../pictures-and-files/4406968153745-Screenshot_2021-09-10_1044161.png)](../../pictures-and-files/4406968153745-Screenshot_2021-09-10_1044161.png)

Make sure to hit File -> Save once you are done.

If you do not save, it will cause compiling errors later on.

At this point, you are ready to make your own changes to configuration.h. We have specific guides in [Zendesk](../../README.md) which will explain which settings to change for your new E3D HotEnd or Extruder.
