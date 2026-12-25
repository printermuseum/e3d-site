<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20211024194856/https://e3d-online.zendesk.com/hc/en-us/articles/360014665438-Cyclops-RepRap-Firmware-Configuration-Edition-1- from 2021-10-24. Text and pictures belong to E3D-Online Ltd.

# Cyclops RepRap Firmware Configuration (Edition 1) – E3D Help Centre

1. First things first: you're going to need a copy of RepRap Firmware.

Either download a fresh version from GitHub, or edit your existing one.

You can edit your existing firmware either through the online [configuration tool](https://configurator.reprapfirmware.org/), or through G-Code.

If you download a fresh version of firmware you'll have to configure more settings than the ones mentioned in this guide so that it will work well with your printer.

![Manual Editing:](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/vshH6MpiPRrYQW5H.medium)

![Use M563](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/qvgtlLRLyjvhbbip.medium)

![Online Editing:](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/n5vtCZAHhJsX4N5r.medium)

2. Manual Editing:

```
Use M563
```

3. Online Editing:

Go to the:

```
Motors tab
```

and set the number of extruder drives to **2****.**

Go to the:

```
Heaters tab
```

and set the number of: 

```
nozzle heaters
```

 to **1.**

Go to the: 

```
Tools tab
```

and assign your tools so that each tool has one extruder (motor) and shares a heater.

![Manual Editing:](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/I6obaNjMQuUJxIK4.medium)

![For firmware versions 1.16 and earlier, send the folowing G-Code commands to your printer: M305 P1 B4388 and M305 P2 B4388](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/uSZIIdtAa62Ji2ME.medium)

![For firmware versions 1.17 and later, send the following command instead: M305 P1 B4725 C7.060000e-8 and M305 P2 B4725 C7.060000e-8](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/deDheTHljP4wQoT6.medium)

4. Manual Editing:

For firmware versions 1.16 and earlier, send the following G-Code commands to your printer: 

```
M305 P1 B4388 and M305 P2 B4388
```

For firmware versions 1.17 and later, send the following command instead: 

```
M305 P1 B4725 C7.060000e-8 and M305 P2 B4725 C7.060000e-8
```

5. Online Tool:

Click on the Calculate Thermistor Coefficients button in the Heaters tab, and select: 

```
Semitec 104-GT2 (used by E3D) 

from the drop-down menu. Do this for both HotEnds (E0 and E1)
```

![Manual editing:](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/YOCPPgSE6MN6G15T.medium)

6. Manual editing:

Update your maximum temperature by sending the following G-Code command to your printer: 

```
M143 S285
```

While the V6's metal components can handle very high temperatures, the included thermistor cartridge will struggle with temperatures over **285°C** (if you want to go higher, get a PT100).

7. Online Editing:

Update your maximum temperature by going to the heaters tab and changing the option to **285**.

8. Simply restart your printer for your new values to come into effect.

If you're unsure of how to update your printer's firmware, check with its manufacturer.
