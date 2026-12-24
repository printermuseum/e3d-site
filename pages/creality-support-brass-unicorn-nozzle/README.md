<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://e3d-online.com/pages/creality-support-brass-unicorn-nozzle from 2026-12-24. Text and pictures belong to E3D-Online Ltd.

# Creality Support: High Flow Brass Unicorn Nozzle
 – E3D

![E3D](../../cdn/shop/files/E3D_logo_white_75ec2dec-f977-4e6e-8ced-21002beffd71.png)

Help Centre

## Table of Contents

* [Summary](#summary)
* [Volumes & Dimensions](#volumes-dimensions)
* [Cleaning Guidelines](#cleaning-guidelines)
* [Nozzle Identification](#nozzle-identification)
* [Nozzle Changing Guide](#nozzle-changing-guide)
* [Maximum Volumetric Flow Rates](#maximum-volumetric-flow-rates)
* [Slicing Guide](#slicing-guide)

## Summary

* Compatible with: K1C, K1 MAX, Ender 3 V3, Ender 3 V3 Plus, Ender 3 V3 KE, Ender 3 V3 SE.
* Filament diameter: 1.75mm
* Maximum printing temperature: 300°C

## Volumes & Dimensions

![CC-CR-01-NOZZLE-HF-OBX-AS-01.svg__PID:366ade90-4a52-40d8-b4c4-65798e0dcc17](../../pictures/CC-CR-01-NOZZLE-HF-OBX-AS-01_5673de8d-15c2-4e5d-98b1-62f123b8d822.svg)

## Cleaning Guidelines

### Recommended cleaning methods

* Nylon cleaning filament (internal cleaning method)
* Warm pull (internal cleaning method)
* Cold pull (internal cleaning method)
* Brass brush (external cleaning method)

### Non-recommended cleaning methods

* Needle (internal cleaning)
* Steel wire brushes (external cleaning methods)
* Blow torch (internal/ external cleaning method)

## Nozzle Identification

![CC-CR-01-NOZZLE-HF-AS (0.4)-01.svg__PID:08e37c74-c6f2-46ab-828b-469088e01a99](../../pictures/CC-CR-01-NOZZLE-HF-AS_0.4_-01.svg)

| Diameter (mm) | Dots | Abrasion resistant? | Max temperature °C |
| --- | --- | --- | --- |
| 0.4 | 3 | No | 300 |
| 0.6 | 4 | No | 300 |

## Nozzle Changing Guide

[Video](https://www.youtube.com/embed/VKNi32DyCr8)

During this upgrade, you will need:

* Spanner
* Tubular box spanner

* Home the toolhead by moving it to the home position using your printer's control interface.
* Move the bed down 30mm to provide easy access to the toolhead.
* Heat the nozzle to the filament's printing temperature, then use the retraction button to unload the filament.
* Set the HotEnd temperature to 0°C and wait until it has fully cooled.
* Unscrew the screws on each side holding the fan cover in place. Carefully detach the heatsink fan connector and set the fan cover aside in a safe place.
* Take off the nozzle sock for access to the nozzle.
* Set the nozzle temperature to 240°C.
* Hold the heater block steady using a spanner, then use a tubular box spanner to unscrew and remove the nozzle carefully (be cautious, as the nozzle is very hot).
* Insert the new nozzle, hold the heater block with the spanner, and tighten the nozzle using the tubular box spanner.
* Feed the filament back into the extruder, and extrude the filament using its printing temperature. Make sure to check that it extrudes smoothly through the new nozzle.
* Set the nozzle temperature to 0°C and increase the side fan speed to 100% to speed up cooling.
* Turn off the printer once the nozzle is cooled and reinstall the nozzle sock.
* Attach the fan's connector, place the cover back on, and tighten the screws on each side.
* Power on the printer.
* Ensure that input shaping and auto-levelling are activated, and run a self-check (Self-check takes around 11 min).

## Maximum Volumetric Flow Rates

### Stock Creality Unicorn Nozzle

| Nozzle Diameter | Filament and Temperature | Volumetric Flow Rate (mm³/s) |
| --- | --- | --- |
| 0.4 | PLA 220 | 21 |
| 0.4 | PETG 240 | 24 |
| 0.4 | ASA 260 | 27 |
| 0.4 | PLA+ 220 | 27 |
| 0.6 | PLA 220 | 23 |
| 0.6 | PETG 240 | 32 |
| 0.6 | ASA 260 | 28 |
| 0.6 | PLA+ 220 | 30 |

### E3D Creality High Flow Brass Unicorn Nozzle

| Nozzle Diameter | Filament and Temperature | Volumetric Flow Rate (mm³/s) |
| --- | --- | --- |
| 0.4 | PLA 220 | 22 |
| 0.4 | PETG 240 | 36 |
| 0.4 | ASA 260 | 39 |
| 0.4 | PLA+ 220 | 41 |
| 0.6 | PLA 220 | 42 |
| 0.6 | PETG 240 | 46 |
| 0.6 | ASA 260 | 41 |
| 0.6 | PLA+ 220 | 52 |

## Slicing Guide

Feel free to use any slicer you prefer, but ensure it has advanced features that allow you to fine-tune the print settings. This way, you can benefit from the full potential of our High Flow technology. In this guide, we'll be using Orca Slicer (V2.1.0), though we also use SuperSlicer in-house for volumetric flow tests and various other printing projects.

While the Creality High Flow Brass Unicorn Nozzles deliver a smoother and more reliable extrusion experience without any adjustments, there are some slicing considerations to keep in mind to fully leverage the increased volumetric flow rate capacity and optimise your printing.

The easiest change to make is simply overwrite the maximum volumetric speed limit of the filament profile on your slicer. Your slicer will take care of the rest, and you should be able to see a decrease in the overall printing time. The following steps will walk you through how you can increase the maximum volumetric flow rate in Orca Slicer (V2.1.0):

1. Select your filament or the closest generic filament profile.

2. Go to filament settings.

![C1.png__PID:8cad3322-9a46-4ec8-adea-8ffe5b2c2217](../../pictures/C1.png)

3. Enable advanced settings.

![C2.png__PID:7a1c92eb-23fc-4fc8-95c9-b0a45a78dc8d](../../pictures/C2.png)

4. Overwrite the **"Max volumetric speed"** value based on our recommended maximum volumetric flow rates in the previous tab.

![C3.png__PID:b0a45a78-dc8d-4f62-9fd9-ca691ff721cd](../../pictures/C3.png)

However, you should bear in mind that when we talk about an increase in the volumetric flow speed, we're referring to the rate at which your HotEnd melts plastic, and not the print time. Here are some factors that can significantly impact the print time:

* The **printing speed** refers to the speed at which the toolhead moves along the X and Y axes. The Creality K1C printer can reach a maximum speed of 600mm/s. While increasing the print speed can reduce print time, it may affect the quality of some features.
* The **acceleration** of the printer plays a major role in determining the total print time, especially for smaller models. Take the Creality K1C printer, for example—its maximum acceleration is 20,000 mm/s². However, the slicer usually sets lower acceleration values by default to reduce machine noise.
* The slicer reduces the print speed for certain features, such as the roof and boot of an E3DBuggy, to allow for adequate cooling during printing.

You can use the following in-house tested print profiles as a starting point on the Creality K1C printer, but you may need to fine-tune the previously mentioned settings depending on your specific model, filament type, and the print quality you're aiming for:

* [PLA 0.40](../../pictures/0400-PLA-HF-Brass-E3DBuggy.3mf)
* [PLA 0.60](../../pictures/0600-PLA-HF-Brass-E3DBuggy.3mf)
* [PETG 0.40](../../pictures/0400-PETG-HF-Brass-E3DBuggy.3mf)
* [PETG 0.60](../../pictures/0600-PETG-HF-Brass-E3DBuggy.3mf)
* [ASA 0.40](../../pictures/0400-ASA-HF-Brass-E3DBuggy.3mf)
* [ASA 0.60](../../pictures/0600-ASA-HF-Brass-E3DBuggy.3mf)
* [PLA+ 0.40](../../pictures/0400-PLA_-HF-Brass-E3DBuggy.3mf)
* [PLA+ 0.60](../../pictures/0600-PLA_-HF-Brass-E3DBuggy.3mf)
