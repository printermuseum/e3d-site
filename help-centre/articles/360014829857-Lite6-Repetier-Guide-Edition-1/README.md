<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20251210032757/https://e3d-online.zendesk.com/hc/en-us/articles/360014829857-Lite6-Repetier-Guide-Edition-1 from 2025-12-10. Text and pictures belong to E3D-Online Ltd.

# Lite6 Repetier Guide (Edition 1) – E3D Help Centre

1.  First things first: you're going to need a copy of Repetier.

If you are upgrading an existing 3D printer to use a V6 HotEnd, you should try to get a copy of your current firmware from your printer's manufacturer.

If you're building a new printer, or simply want to upgrade to the latest version of Repetier, download it at <https://www.repetier.com/download-now/>

If you download a fresh version of Repetier you'll have to configure more settings than the ones mentioned in this guide so that it will work well with your printer.

![Almost all printers use Arduino IDE to upload fresh firmware, so download it at https://www.arduino.cc/en/Main/Software](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/5AApeLPIctOXEXnk.medium)

2.  Almost all printers use Arduino IDE to upload fresh firmware, so download it at:

```
https://www.arduino.cc/en/Main/Software
```

3.  Unzip Marlin from the zip file you downloaded and put the resulting folder anywhere on your                    computer for safekeeping.

4.  Inside this folder, navigate to the Marlin sub-folder and open the file:

```
 Marlin.ino
```

This should open every file in Marlin.

5.  Find the file:

```
Configuration.h 
```

Rather than manually editing the configuration file, you can also upload it to the [online configurator](https://www.repetier.com/firmware/v092/).

![Manual Editing:](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/JE3SEuhJ26c4o2JF.medium)

![In the configuration.h file, find the highlighted line and update it to: #define EXT0_TEMPSENSOR_TYPE 8.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/1wHJbQyIcXXQK2ZC.medium)

6. Manual Editing:

In the file:

```
configuration.h 
```

find the highlighted line and update it to:

```
#define EXT0_TEMPSENSOR_TYPE 8.
```

If you are installing multiple hotends, or installing this Lite6 as a second hotend, adjust the setting for the proper extruder instead (EXT1, EXT2, etc).

7. Online Tool:

Navigate to the Tools tab, and scroll down to the Extruder Section.

Select: 

```
ATC Semitec 104-GT2 
```

from the list of temperature sensors.

![Manual editing:](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/24nZXfRBCGfG5HUC.medium)

![Change: #define MIN_DEFECT_TEMPERATURE 5 To detect a detached thermistor](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/mmNFZfPsxJdmhY3e.medium)

8.  Manual editing:

Change: 

```
#define MIN_DEFECT_TEMPERATURE 5 
```

To detect a detached thermistor

Change: 

```
#define MAXTEMP 245 
```

To prevents your hotend from overheating.

Change: 

```
#define MAX_DEFECT_TEMPERATURE 250 
```

To shut off your printer if overheated.

9. Online Editing:

Change: 

```
Maximum extruder temperature 245 
```

to prevent your HotEnd from overheating.

Change: 

```
Minimum defect temperature 5
```

To detect if the thermistor is detached.

Change: 

```
Maximum defect temperature 250 
```

To shut off your printer if overheated.

10.  Upload the new firmware to your electronics as you normally would. Typically this means plugging in        your printer to your computer, selecting the correct COM port and board type, and pressing the                upload button.

11.  If you're unsure of how to update your printer's firmware, check with its manufacturer.
