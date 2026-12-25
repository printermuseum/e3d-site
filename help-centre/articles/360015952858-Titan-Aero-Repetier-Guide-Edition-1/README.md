<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20211202093933/https://e3d-online.zendesk.com/hc/en-us/articles/360015952858-Titan-Aero-Repetier-Guide-Edition-1- from 2021-12-02. Text and pictures belong to E3D-Online Ltd.

# Titan Aero Repetier Guide (Edition 1) – E3D Help Centre

1. First things first: you're going to need a copy of Repetier.

If you are upgrading an existing 3D printer to use a Titan, you should try to get a copy of your current firmware from your printer's manufacturer.

If you're building a new printer, or simply want to upgrade to the latest version of Repetier, download it at <https://www.repetier.com/download-now/>

If you download a fresh version of Repetier you'll have to configure more settings than the ones mentioned in this guide so that it will work well with your printer.

![Almost all printers use Arduino IDE to upload fresh firmware, so download it at https://www.arduino.cc/en/Main/Software](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/ghVRYfdpxmocLtPZ.medium)

Almost all printers use Arduino IDE to upload fresh firmware, it can be downloaded at:

```
https://www.arduino.cc/en/Main/Software
```

2. Unzip Repetier from the zip file you downloaded and put the resulting folder anywhere on your computer for safekeeping.

3. Inside this folder, navigate to the Repetier sub-folder, and open the file:

```
 Repetier.ino
```

This should open every file in Marlin.

Find the file:

```
Configuration.h
```

Rather than manually editing the configuration file, you can also upload it to the [online configurator](https://www.repetier.com/firmware/v092/).

![If your old extruder was ungeared, you'll notice that your new Titan extrudes backwards!](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/MQd3cZpLFuat2EMF.medium)

![Flip the folowing line in the Configuration.h file from 0 to 1, or vice versa: EXT0_INVERSE](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/emuZxia5dbVtZVDM.medium)

If your old extruder was ungeared, you'll notice that your new Titan extrudes backwards.

4. Flip the following line in the file:

```
 Configuration.h
```

 file from:

```
0 to 1
```

or vice versa:

```
EXT0_INVERSE
```

If you're using the online configuration tool, navigate to the

```
Tools 
```

tab and toggle the box labelled 

```
Invert Motor Direction.
```

![The next thing we'll have to update is your printer's E-steps-per-mm.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/AVNXVpiwHNXwqpvG.medium)

5. The next thing we'll have to update is your printer's E-steps-per-mm.

Your slicer will generate G-Code for your printer, which will tell it to extrude a certain length (in millimetres) of filament. Your printer takes those lengths of filament and calculates how much it should rotate your Titan's stepper motor to push out the expected amount filament. This number is used to make that conversion

Start with a ball-park estimate of your E-steps-per-mm, and then fine-tune it.

If you're using the standard Titan motor, start with:

```
837 Steps-per-mm
```

To set your new E-steps-per-mm you need to edit your firmware and EEPROM. EEPROM are special settings that can be changed without re-uploading new firmware to your printer. Steps-per-mm settings for each axis are included in the EEPROM. If you update your firmware, your EEPROM will overwrite any changes your firmware might have tried to make.

Not all printers have EEPROM settings, so if you can't update them, just update your firmware instead.

![With Repetier Host:](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/6ggPr4yKOELqOjUb.medium)

![Connect to your printer and go to Config → Firmware EEPROM Configuration  and edit the E-steps setting. Make sure to save afterwards.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/n5ZxebyWXgF1ci4d.medium)

![Over USB Connection without Repetier Host:](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/tb5vImaLHamlDJeq.medium)

6. With Repetier Host:

Connect to your printer and go to:

```
Config → Firmware EEPROM Configuration
```

and edit the E-steps setting. Make sure to save afterwards.

6.1 Over USB Connection without Repetier Host:

Use a printer control software to connect to your printer. Send the command:

```
M92 E<your number here>
```

to your printer. Then, send:

```
M500
```

to store your settings

6.2. In the Online Configuration tool:

In the tab:

```
Tools
```

scroll down to 

```
Extruder 
```

and update the 

```
Resolution 
```

number. If you have EEPROM, go to the:

```
General 
```

tab and switch the

```
EEPROM usage 
```

to a different EEPROM Set to overwrite your printer's settings.

6.3. If you don't have EEPROM, or want your firmware to be consistent with your EEPROM:

Update the following line with your new value: 

```
#define EXT0_STEPS_PER_MM <your number here>
```

Upload your firmware as normal.

![To get a more exact value for your E-steps-per-mm, measure the exact amount of filament that is pushed out of your extruder.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/F5rTEVcf3IgDqGHV.medium)

![Load filament into your extruder, just until it is gripped by the drive shaft (you can't pull it out without moving the large gear turning)](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/cpEYV1xf5Mmern1b.medium)

![Mark your filament at the top of the idler arm or PTFE tubing  with a pen or permanent marker .](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/hIERPrIiWpLb5EGH.medium)

7. To get a more exact value for your E-steps-per-mm, measure the exact amount of filament that is pushed out of your extruder.

8. Load filament into your extruder, just until it is gripped by the drive shaft (you can't pull it out without moving the large gear turning)

9. Mark your filament at the top of the idler arm or PTFE tubing with a pen or permanent marker.

10. Tell your printer to extrude 100mm of filament. Use your printer's LCD screen, or send: 

```
G92 E0, then G1 E100 
```

via your printer control software.

You may need to heat your HotEnd before your printer allows you to extrude filament. You can use [M302](http://reprap.org/wiki/G-code#M302:_Allow_cold_extrudes) command to get around that.

11. Mark your filament again at the top of your idler arm or PTFE tubing

12. Eject your filament.

![With a ruler or calipers, measure the distance between the two marks on your filament.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/XvIyAxALoAy4U6xW.medium)

![If the distance wasn't exactly 100mm, use a proportion to calculate a more precise E-steps-per-mm value.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/uOWpYYxKE4n1gVNb.medium)

![Enter that new value into your firmware or EEPROM as you did before.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/vwZaGwnNllOv3hMY.medium)

13. With a ruler or callipers, measure the distance between the two marks on your filament.

If the distance wasn't exactly 100mm, use a proportion to calculate a more precise E-steps-per-mm value.

14. Enter that new value into your firmware or EEPROM as you did before.

![Manual Editing:](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/kfDIhfhs1RF5uxQf.medium)

![In the configuration.h file, find the highlighted line and update it to: #define EXT0_TEMPSENSOR_TYPE 8.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/tHux4UYriSgcTMAJ.medium)

15.1 Manual Editing:

In the file:

```
configuration.h
```

find the highlighted line and update it to: 

```
#define EXT0_TEMPSENSOR_TYPE 8.
```

15.2 Online Tool:

Navigate to the tab:

```
Tools
```

and scroll down to the

```
 Extruder Section.
```

Select:

```
ATC Semitec 104-GT2 
```

from the list of temperature sensors.

![Manual editing:](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/GTBCuGnc5F3rURLQ.medium)

![Change: #define MIN_DEFECT_TEMPERATURE 5 To detect a detached thermistor](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/ljar26mZeRYgLvGZ.medium)

16.1 Manual editing:

Change: 

```
#define MIN_DEFECT_TEMPERATURE 5 
```

To detect a detached thermistor

Change: 

```
#define MAXTEMP 285 
```

to prevent your hotend from overheating.

Change: 

```
#define MAX_DEFECT_TEMPERATURE 300 
```

To shut off your printer if overheated.

16.2 Online Editing:

Change: 

```
Maximum extruder temperature 285 
```

to prevent your HotEnd from overheating.

Change: 

```
Minimum defect temperature 5 
```

To detect if the thermistor is detached.

Change: 

```
Maximum defect temperature 290 
```

To shut off your printer if overheated.

17. Upload the new firmware to your electronics as you normally would. Typically this means plugging in your printer to your computer, selecting the correct COM port and board type, and pressing the upload button.

If you're unsure of how to update your printer's firmware, check with its manufacturer.
