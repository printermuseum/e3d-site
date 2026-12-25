<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20221127162855/https://e3d-online.zendesk.com/hc/en-us/articles/360015872977-Titan-Aqua-Marlin-Guide from 2022-11-27. Text and pictures belong to E3D-Online Ltd.

# Titan Aqua Marlin Guide – E3D Help Centre

1. First things first: you're going to need a copy of Marlin.

If you are upgrading an existing 3D printer to use a Titan, you should try to get a copy of your current firmware from your printer's manufacturer.

If you're building a new printer, or simply want to upgrade to the latest version of Marlin, download it at:

```
http://marlinfw.org/meta/download/
```

If you download a fresh version of Marlin you'll have to configure more settings than the ones mentioned in this guide so that it will work well with your printer.

![Almost all printers use Arduino IDE to upload fresh firmware, so download it at https://www.arduino.cc/en/Main/Software](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/ghVRYfdpxmocLtPZ.medium)

Almost all printers use Arduino IDE to upload fresh firmware, so download it at <https://www.arduino.cc/en/Main/Software>

2. Unzip Marlin from the zip file you downloaded and put the resulting folder anywhere on your computer for safekeeping.

Inside this folder, navigate to the Marlin sub-folder, and open the file:

```
Marlin.ino 
```

This should open every file in Marlin.

Find the file :

```
Configuration.h
```

![If your old extruder was ungeared, you'll notice that your new Titan extrudes backwards!](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/3dLffpOwxSKFHQFm.medium)

If your old extruder was ungeared, you'll notice that your new Titan extrudes backwards!

3. Flip the following line in the file:

```
Configuration.h 
```

file from:

```
true to false
```

or vice versa: 

```
INVERT_E0_DIR
```

![The next thing we'll have to update is your printer's E-steps-per-mm.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/AVNXVpiwHNXwqpvG.medium)

4. The next thing we'll have to update is your printer's E-steps-per-mm.

Your slicer will generate G-Code for your printer, which will tell it to extrude a certain length (in millimetres) of filament. Your printer takes those lengths of filament and calculates how much it should rotate your Titan's stepper motor to push out the expected amount filament. This number is used to make that conversion.

5. Start with a ball-park estimate of your E-steps-per-mm, and then fine-tune it.

If you're using the standard Titan motor, start with:

```
837 Steps-per-mm
```

To set your new E-steps-per-mm you need to edit your firmware and EEPROM. EEPROM are special settings that can be changed without re-uploading new firmware to your printer. Steps-per-mm settings for each axis are included in the EEPROM. If you update your firmware, your EEPROM will overwrite any changes your firmware might have tried to make.

Not all printers have EEPROM settings, so if you can't update them, just update your firmware instead.

![If you have an LCD Screen:](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/6vDoSVIkBRMUqNCr.medium)

6.1 If you have an LCD Screen:

```
Navigate to Control → Motion → Steps/mm → Esteps/m
```

and enter your new E-steps-per-mm value.

Select:

```
Store Settings 
```

in the: 

```
Control
```

menu to save your settings.

6.2 Over USB Connection

Use a printer control software to connect to your printer. Send the command:

```
M92 E<your number here>
```

to your printer.

Then, send:

```
M500 
```

to store your settings

6.3 If you don't have EEPROM, or want your firmware to be consistent with your EEPROM:

Update the following line with your new value in the E-steps spot: 

```
#define DEFAULT_AXIS_STEPS_PER_UNIT {<X-axis> <Y-steps> <Z-steps> <E-steps>}
```

Upload your firmware as normal.

![To get a more exact value for your E-steps-per-mm, measure the exact amount of filament that is pushed out of your extruder.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/F5rTEVcf3IgDqGHV.medium)

![Load filament into your extruder, just until it is gripped by the drive shaft (you can't pull it out without moving the large gear turning)](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/cpEYV1xf5Mmern1b.medium)

![Mark your filament at the top of the idler arm or PTFE tubing  with a pen or permanent marker .](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/hIERPrIiWpLb5EGH.medium)

7. To get a more exact value for your E-steps-per-mm, measure the exact amount of filament that is pushed out of your extruder.

Load filament into your extruder, just until it is gripped by the drive shaft (you can't pull it out without moving the large gear turning)

Mark your filament at the top of the idler arm or PTFE tubing with a pen or permanent marker.

Tell your printer to extrude 100mm of filament. Use your printer's LCD screen, or send it: 

```
G92 E0, then G1 E100 
```

via your printer control software.

8. You may need to heat your HotEnd before your printer allows you to extrude filament. You can use [M302](http://reprap.org/wiki/G-code#M302:_Allow_cold_extrudes) command to get around that.

9. Mark your filament again at the top of your idler arm or PTFE tubing

10. Eject your filament.

![With a ruler or calipers, measure the distance between the two marks on your filament.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/XvIyAxALoAy4U6xW.medium)

![If the distance wasn't exactly 100mm, use a proportion to calculate a more precise E-steps-per-mm value.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/uOWpYYxKE4n1gVNb.medium)

![Enter that new value into your firmware or EEPROM as you did before.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/vwZaGwnNllOv3hMY.medium)

11. With a ruler or callipers, measure the distance between the two marks on your filament.

If the distance wasn't exactly 100mm, use a proportion to calculate a more precise E-steps-per-mm value.

Enter that new value into your firmware or EEPROM as you did before.

![In the configuration.h file, find the Thermal Settings section. Below the comments you'll find the settings for the types of thermistors your printer uses. (Typically there will be one per hotend and one more if you have a heated bed.)](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/WGBLHrygR2IxLgQs.medium)

![If you're installing your V6 as your only hotend, change the first highlighted line to: #define TEMP_SENSOR_0 5](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/aedWE5Ei4GcdbaBW.medium)

12. In the file:

```
configuration.h 
```

find the Thermal Settings section.

Below the comments, you'll find the settings for the types of thermistors your printer uses. (Typically there will be one per hotend and one more if you have a heated bed.)

If you're installing your V6 as your only hotend, change the first highlighted line to: 

```
#define TEMP_SENSOR_0 5
```

If you're replacing an existing hotend or have multiple hotends, adjust whichever line corresponds to the tool number that you're changing (they start counting from 0)

![While the metal of your new V6 hotend can withstand very high temperatures, your thermistor can only go up to around 285°C for extended periods.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/AJmGRr1ZZVtFqNCf.medium)

While the metal of your new V6 hotend can withstand very high temperatures, your thermistor can only go up to around 285°C for extended periods.

13. Set that as your maximum temperature by changing the first highlighted line to: 

```
#define HEATER_0_MAXTEMP 285 
```

(or adjust the line corresponding to the hotend you're changing.)

The Max settable temperature on the LCD is 15 less than the max temperature, you will need to set the max temperature to 300°C in the firmware in order to hot tighten at 285°C.

Remember to change the max temperature back to 285°C after you have hot tightened.

![For safety it is strongly recommended to make sure that your printer detects if the thermistor stops sending correct temperatures for any reason.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/eVskHXoNAOyqWFAr.medium)

For safety, it is strongly recommended to make sure that your printer detects if the thermistor stops sending correct temperatures for any reason.

14. Set the first highlighted line to: 

```
#define HEATER_0_MINTEMP 5
```

 (or adjust the line corresponding to the hotend you're changing.)

In newer versions of Marlin, there are other features such as Thermal Runaway Protection that might be useful as well, though they are typically on by default.

15. Upload the new firmware to your electronics as you normally would. Typically this means plugging in your printer to your computer, selecting the correct COM port and board type, and pressing the upload button.

If you're unsure of how to update your printer's firmware, check with its manufacturer.
