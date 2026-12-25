<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20251010214534/https://e3d-online.zendesk.com/hc/en-us/articles/360015971538-V6-Marlin-Guide from 2025-10-10. Text and pictures belong to E3D-Online Ltd.

# V6 Marlin Guide – E3D Help Centre

[![First things first: you're going to need a copy of Marlin.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/g1Ow5jxEBPWUWBKL.medium)](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/g1Ow5jxEBPWUWBKL.medium)

1. First things first: you're going to need a copy of Marlin.

If you are upgrading an existing 3D printer to use a V6 HotEnd, you should try to get a copy of your current firmware from your printer's manufacturer.

If you're building a new printer, or simply want to upgrade to the latest version of Marlin, download it at <http://marlinfw.org/meta/download/>

If you download a fresh version of Marlin you'll have to configure more settings than the ones mentioned in this guide so that it will work well with your printer.

![You'll need Arduino IDE to make changes to the firmware, and you can also upload the firmware from it https://www.arduino.cc/en/Main/Software](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/ghVRYfdpxmocLtPZ.medium)

You'll need Arduino IDE to make changes to the firmware, and you can also upload the firmware from:

<https://www.arduino.cc/en/Main/Software>

![Unzip Marlin from the zip file you downloaded and put the resulting folder anywhere on your computer for safe keeping.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/UWKdIsePDoRKCDHB.medium)

[![Inside this folder, navigate to the Marlin sub-folder, and open the Marlin.ino file. This should open every file in Marlin.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/CTnw6Fw1gxjH6xxi.medium)](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/CTnw6Fw1gxjH6xxi.medium)

2. Unzip Marlin from the zip file you downloaded and put the resulting folder anywhere on your computer for safekeeping.

Inside this folder, navigate to the Marlin sub-folder, and open the file:

```
Marlin.ino 
```

This should open every file in Marlin.

Find the file:

```
Configuration.h
```

 from the tabs on the top of the screen

![In the configuration.h file, find the Thermal Settings section. Below the comments you'll find the settings for the types of thermistors your printer uses. (Typically there will be one per hotend and one more if you have a heated bed.)](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/bnZUjGyhnipQM1Wt.medium)

![If you're installing your V6 as your only hotend, change the first highlighted line to: #define TEMP_SENSOR_0 5](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/oh3kSuRBiV2NZTND.medium)

3. In the file

```
configuration.h
```

find the Thermal Settings section. Below the comments, you'll find the settings for the types of thermistors your printer uses. (Typically there will be one per hotend and one more if you have a heated bed.)

If you're installing your V6 as your only hotend, change the first highlighted line to: 

```
#define TEMP_SENSOR_0 5
```

If you're replacing an existing hotend or have multiple hotends, adjust whichever line corresponds to the tool number that you're changing (they start counting from 0)

![While the metal of your new V6 hotend can withstand very high temperatures, your thermistor can only go up to around 285°C for extended periods.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/HGhRwHnriiDyRCwC.medium)

While the metal of your new V6 hotend can withstand very high temperatures, your thermistor can only go up to around 285°C for extended periods.

4. Set that as your maximum temperature by changing the first highlighted line to: 

```
#define HEATER_0_MAXTEMP 285
```

(or adjust the line corresponding to the hotend you're changing.)

The Max settable temperature on the LCD is 15 less than the max temperature, you will need to set the max temperature to 300°C in the firmware in order to hot tighten at 285°C.

Remember to change the max temperature back to 285°C after you have hot tightened.

![For safety it is strongly recommended to make sure that your printer detects if the thermistor stops sending correct temperatures for any reason.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/ZjHXTuHjVAoPhgZa.medium)

For safety, it is strongly recommended to make sure that your printer detects if the thermistor stops sending correct temperatures for any reason.

5. Set the first highlighted line to: 

```
#define HEATER_0_MINTEMP 5
```

 (or adjust the line corresponding to the hotend you're changing.)

In newer versions of Marlin there are other features such as Thermal Runaway Protection that might be useful as well, though they are typically on by default.

6, Upload the new firmware to your electronics as you normally would. Typically this means plugging in your printer to your computer, selecting the correct COM port and board type, and pressing the upload button.

If you're unsure of how to update your printer's firmware, check with its manufacturer.
