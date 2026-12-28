<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20260123173924/https://e3d-online.com/pages/bambu-lab-support-high-flow-hta-hotend from 2026-01-23. Text and pictures belong to E3D-Online Ltd.

# Bambu Lab Support: High Flow HTA HotEnd – E3D

# E3D Help Centre

Enter a keyword and press search

## Table of Contents

* [Summary](#summary)
* [Upgrade Guides](#upgrade-guides)
* [Assembly Guide](#assembly-guide)
* [Printing Profiles](#printing-profiles)
* [Volumetric Flow Rates](#volumetric-flow-rates)
* [Cleaning Guidelines](#cleaning-guidelines)
* [Compliance](#compliance)

## Summary

* Maximum printing temperature: 320°C
* Mass: 30.5g (Assembled) 17.84g (metal only)
* Filament diameter: 1.75mm
* Maximum ambient printing temperature: 60°C
* Compatible with: X1E

## Upgrade Guides

* [X1C Upgrade Guide](https://www.youtube.com/watch?v=QcwIUCE7Lp0)
* [P1P/ P1S Upgrade Guide](https://www.youtube.com/watch?v=ctiMIw0LDjQ&list=PLFUVS59deIm28tUJ4mY8t1_dpDJ1DSKtD&index=9)

## Assembly Guide

Your upgrade kit will have the following components:

* 1 x Bambu Lab High Flow ObXidian HotEnd 0.40 mm or 0.60mm
* 1 x Thermal Grease
* 1 x Bambu Lab Sock
* 1 x Bambu Lab Heater Retaining Clip
* 2 x Bambu Lab Bolts

During this upgrade, you will need:

* 1 x 2.0mm hex key

Note: Make sure to apply the thermal paste on the nozzle, especially where the heater and the thermistor cartridge's hole are located.

* Disassemble the stock Bambu Lab hotend by following the official Bambu Lab [guide](https://www.youtube.com/watch?v=l2c1T1IpQfM). Carefully remove the electronics as you will need them for this upgrade.
* Add some thermal paste into the thermistor hole.
* Insert the thermistor cartridge in its allocated hole, and pass the wires through their channel on the heatsink.

[![](../../../pictures/Step_1_b301e9d0-23cc-4930-9771-d85f64c03935_1.svg)](../../../pictures/Step_1_b301e9d0-23cc-4930-9771-d85f64c03935_1.svg)

High Flow ObXidian™ E3D HotEnd has a different location for the thermistor cartridge's hole compared to the stock one due to the High Flow technology. 

[![](../../../pictures/bambu_thermi._hole_1.svg)](../../../pictures/bambu_thermi._hole_1.svg)

*High Flow ObXidian HotEnd for Bambu Lab X1/P1 Series*

[![](../../../pictures/bambu_therm._hole_1.svg)](../../../pictures/bambu_therm._hole_1.svg)

*Stock Bambu Lab HotEnd for X1/P1 Series*

* Apply thermal paste to the side of the heater pad that contacts the block to ensure effective thermal transfer.
* Place the heater on the nozzle, and pass the wires through their channel on the heatsink.

[![](../../../pictures/Step2_1.svg)](../../../pictures/Step2_1.svg)

* Place the Bambu Lab heater retaining clip around the heater and the thermistor wires.
* Be mindful of the retaining clip's orientation so that you don't damage the thermistor wires!

[![](../../../pictures/Step3_1.svg)](../../../pictures/Step3_1.svg)

[![](../../../pictures/clip_2_1.svg)](../../../pictures/clip_2_1.svg)

* Put on the Bambu Lab Sock.

[![](../../../pictures/Step_5_2_1.svg)](../../../pictures/Step_5_2_1.svg)

* Place the fan on the heatsink and tighten both screws using a 2.0mm hex key.
* Be aware of the fan's orientation; the sticker should be inward!

[![](../../../pictures/Redo_1.svg)](../../../pictures/Redo_1.svg)

Install the High Flow ObXidian HotEnd by following the official [Bambu Lab Guide](https://www.youtube.com/watch?v=l2c1T1IpQfM)

## Printing Profiles

[High Flow ObXidian slicer profiles](https://makerworld.com/en/collections/8072791-high-flow-obxidian-profiles "High Flow ObXidian Slicer Profiles on MakerWorld")

## Volumetric Flow Rates

| Nozzle Diameter | Filament and Temperature (°C) | Volumetric Flow Rate (mm³/s) |
| --- | --- | --- |
| 0.40 | PLA 220 | 29 |
|  | PETG 240 | 32 |
|  | ASA 260 | 35 |
|  | PC 275 | 33 |
|  |  |  |
| 0.60 | PLA 220 | 36 |
|  | PETG 240 | 42 |
|  | ASA 260 | 34 |

### Flow Rate Comparison Chart

Filter by Filament Type:

Filter by Nozzle Diameter:

## Slicing Guidelines

Without changing any settings the E3D ObXidian High Flow hotend provides a smoother more reliable extrusion experience, however to make the most out of the increased volumetric flow rate capacity there are some slicing considerations to bear in mind to get the most out of your new setup.

The simplest change to make is simply increase the volumetric flow rate limit of the filament profiles and let Bambu Studio handle the rest. Bambu Studio will calculate the speed of the perimeter and infill moves in order to never print above this set limit so by increasing it to an E3D suggested max limit you will see a decrease in overall print time without any extra printer setting changes.

![](../../../pictures/Annotated_Bambu_Slicer.webp)

1. Select the closest generic filament profile, then select edit.
2. Enable advanced mode.
3. Overwrite the max volumetric speed value based on our recommended max values.

## Cleaning Guidelines

### Recommended cleaning methods

* Nylon cleaning filament (internal cleaning method)
* Warm pull (internal cleaning method)
* Cold pull (internal cleaning method)
* Brass brush (external cleaning method)

### Non-recommended cleaning methods

* Needle (internal cleaning)
* Steel wire brushes (external cleaning methods)
* Blow torch (internal/external cleaning method)

## Compliance

[Bambu Fan compliance](https://cdn.shopify.com/s/files/1/0259/1948/8059/files/FAN-CE.jpg?v=1712924514)
