<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20240121085317/https://wiki.e3d-online.com/Titan_Aero from 2024-01-21. Text and pictures belong to E3D-Online Ltd.

# Titan Aero - E3D-Online

# Titan Aero

From E3D-Online

This Wiki is not looked after anymore :( Please navigate to
[e3d-online.dozuki.com](../../e3d-online.dozuki.com/README.md)
for up to date and improved documentation

## Contents

* [1 What's in the Box](#What.27s_in_the_Box)
  + [1.1 Machined Parts](#Machined_Parts)
  + [1.2 Plastic Parts](#Plastic_Parts)
  + [1.3 Fixings](#Fixings)
  + [1.4 Gears](#Gears)
  + [1.5 Electronics](#Electronics)
  + [1.6 Other](#Other)
* [2 Assembly Steps](#Assembly_Steps)
  + [2.1 Hot Side](#Hot_Side)
    - [2.1.1 Mechanical Assembly](#Mechanical_Assembly)
    - [2.1.2 Thermistor Cartridge](#Thermistor_Cartridge)
    - [2.1.3 Heater Cartridge](#Heater_Cartridge)
    - [2.1.4 Thermal Compound](#Thermal_Compound)
  + [2.2 Extruder & Cold Side](#Extruder_.26_Cold_Side)
    - [2.2.1 Extruder Body](#Extruder_Body)
    - [2.2.2 Gears](#Gears_2)
    - [2.2.3 Idler Lever](#Idler_Lever)
    - [2.2.4 Bearing](#Bearing)
    - [2.2.5 Filament Guide](#Filament_Guide)
      * [2.2.5.1 1.75mm](#1.75mm)
      * [2.2.5.2 3mm](#3mm)
    - [2.2.6 Aero Sink](#Aero_Sink)
    - [2.2.7 Fan](#Fan)
    - [2.2.8 Gear Alignment Check](#Gear_Alignment_Check)
    - [2.2.9 PTFE in Idler](#PTFE_in_Idler)
  + [2.3 Firmware](#Firmware)
    - [2.3.1 Extruder](#Extruder)
    - [2.3.2 Hotend](#Hotend)
* [3 Before first use](#Before_first_use)
  + [3.1 PID Tuning](#PID_Tuning)
  + [3.2 Final Hot Tigthening](#Final_Hot_Tigthening)
* [4 Usage](#Usage)
  + [4.1 Loading and Unloading Filament](#Loading_and_Unloading_Filament)
  + [4.2 Adjusting Idler Force](#Adjusting_Idler_Force)
  + [4.3 Extruder Troubleshooting](#Extruder_Troubleshooting)
    - [4.3.1 "Clicking" sound during retractions](#.22Clicking.22_sound_during_retractions)
    - [4.3.2 Filament slipping off hobbed area of Filament Drive Shaft](#Filament_slipping_off_hobbed_area_of_Filament_Drive_Shaft)
    - [4.3.3 Drive gear hard to turn with heatsink screwed down](#Drive_gear_hard_to_turn_with_heatsink_screwed_down)
  + [4.4 Hotend Guidance](#Hotend_Guidance)
* [5 Engineering Drawings](#Engineering_Drawings)
* [6 3D Printer Titan Aero Upgrades](#3D_Printer_Titan_Aero_Upgrades)

# What's in the Box

[![AERO-WHATS-IN-BOX.jpg](https://wiki.e3d-online.com/images/thumb/c/c2/AERO-WHATS-IN-BOX.jpg/800px-AERO-WHATS-IN-BOX.jpg)](https://wiki.e3d-online.com/File:AERO-WHATS-IN-BOX.jpg)

## Machined Parts

* Titan Aero Heatsink (1.75mm or 2.85mm)
* V6 Heatbreak (1.75mm or 2.85mm)
* V6 Heater Block
* V6 0.4mmm Nozzle (1.75mm or 2.85mm)

## Plastic Parts

* Titan Body (prefitted with bearing and threaded insert)
* Idler Lever (prefitted with bearing)
* 1.75mm Filament Guide
* 2.85mm Filament Guide

## Fixings

* Cold Side
  + Mounting Screws for 2mm mounting plate.
    - 3 x M3x30
    - 1 x M3x8
  + Mounting Screws for 7mm mounting plate.
    - 3 x M3x35
    - 1 x M3x12
  + M3x25 (for securing the Aero sink in the bottom right corner)
  + Parts for adjusting idler force.
    - 1 x M4 Thumbscrew
    - 1 x M4x10 Button Head Screw
    - 1 x M4 Nut
    - Idler Spring
  + 4 x Self-tapping Screws
  + Shake-proof Washer
  + Bearing
  + Nylon Spacer
  + Pinion Gear Grub Screw
* Hot side
  + 1 x M3x10 Button Head Screw
  + 1 x M3 Washer
  + 1 x M3x4 Grub Screw
* Hex Wrenches
  + 1.5mm
  + 2mm
  + 2.5mm

## Gears

* Steel Pinion Gear
* Acetal Gear with Filament Drive Shaft

## Electronics

* 40x40x10mm Fan (12V or 24V)
* 30W Heater Cartridge (12V or 24V)
* Thermistor Sensor Cartridge
* 2 x Connector Cables (for fan and thermistor)

## Other

* Sachet of Thermal Paste
* 100mm Length of 4mm OD PTFE

# Assembly Steps

Assembling a Titan Aero has many aspects in common with both a Titan extruder and V6 hotend. This assembly guide comprehensively covers the assembly of a Titan Aero, however if you require any additional information, the assembly guides for Titan and V6 are a good place to start.

## Hot Side

### Mechanical Assembly

[![AeroInsertNozzle.jpg](https://wiki.e3d-online.com/images/thumb/b/b1/AeroInsertNozzle.jpg/400px-AeroInsertNozzle.jpg)](https://wiki.e3d-online.com/File:AeroInsertNozzle.jpg)

Screw the nozzle into the heater block into the end with the holes for securing the heater and sensor cartridges.
Unscrew the nozzle a 1/4 to a 1/2 turn.

[![AeroInsertBreak.jpg](https://wiki.e3d-online.com/images/thumb/3/3a/AeroInsertBreak.jpg/400px-AeroInsertBreak.jpg)](https://wiki.e3d-online.com/File:AeroInsertBreak.jpg)

Screw the heat break into the other side of the heater block so it is butts up against the nozzle.

[![AeroFirstTighten.jpg](https://wiki.e3d-online.com/images/thumb/4/40/AeroFirstTighten.jpg/400px-AeroFirstTighten.jpg)](https://wiki.e3d-online.com/File:AeroFirstTighten.jpg)

Gripping the heater block with a spanner, tighten the nozzle with a second spanner. **Do not over-tighten, we are going to tighten it up later when the heater block is hot.**

### Thermistor Cartridge

[![Sensor-insertion.png](https://wiki.e3d-online.com/images/thumb/e/e4/Sensor-insertion.png/400px-Sensor-insertion.png)](https://wiki.e3d-online.com/File:Sensor-insertion.png)

Simply slide the sensor cartridge into the heater block and use the supplied M3 grub screw to fix the cartridge into place. Tighten the grub screw until it just touches up against the cartridge, then do one more half turn.

It is important not to over-tighten the screw against the relatively soft copper cartridge, doing so can cause a range of annoying problems

* Deformation of the cartridge making it hard to remove at a later date.
* Cracking of the potting ceramic resulting in poorer thermal response or in extreme circumstances, short circuit.

Titan Aero is supplied with a thermistor cartridge, however PT100 and thermocouple cartridges are also available for more accuracy and higher temperature applications, for more information consult the Temperature Sensor Documentation.

[![Sensor insert.png](https://wiki.e3d-online.com/images/thumb/3/3f/Sensor_insert.png/400px-Sensor_insert.png)](https://wiki.e3d-online.com/File:Sensor_insert.png)

### Heater Cartridge

If you have one, grab a multimeter and check the resistance of your heater cartridge against the values below. Expect your value to deviate a little from these, a difference of around plus or minus 5W is fine, however if yours is significantly off or you are concerned you have the wrong cartridge please get in touch.

|  |  |  |
| --- | --- | --- |
| P\V | 12v | 24v |
| 30w (Blue Leads) | 4.8Ω | 19.2Ω |

[![HeaterClamped.png](https://wiki.e3d-online.com/images/thumb/2/26/HeaterClamped.png/400px-HeaterClamped.png)](https://wiki.e3d-online.com/File:HeaterClamped.png)

Insert the Heater Cartridge with the leads exiting the block the same side as the thermistor.​ Centre the cartridge in it's hole in the block.

Tighten the clamping portion of the heater block around the heater cartridge with the M3x10 screw. As in the photo below you should be able to see very slight deformation of the heater block clamp as it wraps around the cartridge for maximum thermal contact.

**Note:** The manufacturing process for heater cartridges often results in a degree of irregularity in both diameter and roundness. This is why we use a clamp, to accomodate this and ensure that in spite of the variation we get maximum thermal contact. If you do struggle to get a firm clamp on the cartridge try rotating it. A washer under the head of the M3 screw will enable you to get a much higher clamping load.

### Thermal Compound

[![AeroAddCompound.jpg](https://wiki.e3d-online.com/images/thumb/e/e4/AeroAddCompound.jpg/400px-AeroAddCompound.jpg)](https://wiki.e3d-online.com/File:AeroAddCompound.jpg)

Use the supplied sachet of thermal compound and apply an even coat of compound to the heatbreak's threads, this will improve thermal performance. The compound should not be used on any of the threads on the hot-side of the heat-break. The small sachet of compound contains more than is needed for one hotend, so don't feel like you need to use all of it. If you do apply too much, some compound may seep out, wipe any excess compound away with a tissue before it has time to dry out.

[![V6 Assembly - TightenAerosink.jpg](https://wiki.e3d-online.com/images/thumb/2/23/V6_Assembly_-_TightenAerosink.jpg/400px-V6_Assembly_-_TightenAerosink.jpg)](https://wiki.e3d-online.com/File:V6_Assembly_-_TightenAerosink.jpg)

Screw the Aero heatsink onto the heat break by gripping the heatsink in one hand and the heater block in the other. It only needs to be tightened up hand-tight. Do not over tighten.​

## Extruder & Cold Side

### Extruder Body

When installing a Titan, be it with and Aero hotend or otherwise a spacer is always required between the motor and the extruder body:

* The spacer must be at least 2mm thick. This ensures that the pinion gear clears the face of the motor.
* The E3D Titan bracket sold in our store is 2mm thick, the model of this part can also be downloaded from [Thingiverse](http://www.thingiverse.com/thing:1477900).
* If your mounting circumstances mean the extruder will be held less than 2mm off the face of the motor, you need to print a [customisable spacer](http://www.thingiverse.com/thing:1472259).
* If your mounting circumstances requires more than 2mm then you will need to use the longer mounting screws.
* If you run into problems with the screws being too long, you will also need a [customisable spacer](http://www.thingiverse.com/thing:1472259)
* Here is a list of through-hole mounting thicknesses and associated screw lengths & spacer thicknesses you will need.
  + 2mm - Short Screws - No Spacer
  + 3mm - Long Screws - 4mm Spacer
  + 4mm - Long Screws - 3mm Spacer
  + 5mm - Long Screws - 2mm Spacer
  + 6mm - Long Screws - 1mm Spacer
  + 7mm - Long Screws - No Spacer

[![TITAN-AFFIX-BODY.jpg](https://wiki.e3d-online.com/images/thumb/5/5f/TITAN-AFFIX-BODY.jpg/400px-TITAN-AFFIX-BODY.jpg)](https://wiki.e3d-online.com/File:TITAN-AFFIX-BODY.jpg)

* Use the M3 x 8 or M3 x 12 screw to hold the extruder body in place.

### Gears

[![TITAN-FLUSH-GEARS.png](https://wiki.e3d-online.com/images/e/eb/TITAN-FLUSH-GEARS.png)](https://wiki.e3d-online.com/File:TITAN-FLUSH-GEARS.png)

[![TITAN-FLUSH-GEARS-PHOTO.jpg](https://wiki.e3d-online.com/images/thumb/1/17/TITAN-FLUSH-GEARS-PHOTO.jpg/400px-TITAN-FLUSH-GEARS-PHOTO.jpg)](https://wiki.e3d-online.com/File:TITAN-FLUSH-GEARS-PHOTO.jpg)

* Screw the M3 grub screw loosely into the steel pinion gear.
* Slide the steel gear onto the motor shaft, oriented such that the grub screw is closest to the motor.
  + To set the height of the steel gear, drop the acetal gear with filament drive shaft into the bearing, then line up the top surfaces (facing away from the motor) of the gears so that they are flush.
  + To ensure that positioning is accurate, squeeze the assembly together to ensure that the everything is sitting where it will be once it’s all tightened up.
* Tighten the grub screw to secure the steel gear in place. If your motor shaft has a flat section do tighten the grub screw down onto the flat for optimal grip.

### Idler Lever

[![AERO-THUMB-OR-PAN.jpg](https://wiki.e3d-online.com/images/9/97/AERO-THUMB-OR-PAN.jpg)](https://wiki.e3d-online.com/File:AERO-THUMB-OR-PAN.jpg)

There are 2 options for adjusting the tension on a Titan. An M4 button head screw (left) or an M4 thumbscrew (right). The thumbscrew allows you to adjust the tension without tools whereas the button head does not, however it is more compact. Otherwise they are functionally the same, so the choice is purely your own preference.

* Screw the M4 nut all the way onto the M4 screw or thumbscrew.
* Locate the spring around the threaded part of the screw.
* Drop this assembly into the nut-channel in the extruder body.
* Warning: Do not compress the spring without the lid on, and always ensure the idler tension is set to minimum before removing the lid. Failure to do so can cause the spring / screw to pop out and fly to the other side of the room. In the best-case this will be a waste your time spent looking for it, worst-case it may hit someone in the face.
* Slide the idler lever onto the motor shaft, ensuring that the spring locates onto the bump on the back of the idler.

* The early version of the 1.75 standard heatsink also requires a nylon spacer between the idler lever and the heatsink. An early version can be identified by the fact the hole for the motor shaft does not go all the way through the heatsink.

### Bearing

[![AERO-BEARING.png](https://wiki.e3d-online.com/images/thumb/b/b8/AERO-BEARING.png/500px-AERO-BEARING.png)](https://wiki.e3d-online.com/File:AERO-BEARING.png)

Insert the 9mm diameter bearing into the the back of the Aero heatsink, this is designed to be a tight fit but you should be able to push it in by hand.

### Filament Guide

There is a slight difference between 1.75mm and 3mm systems for this step.

#### 1.75mm

[![AERO-HEATBREAK-PTFE.png](https://wiki.e3d-online.com/images/thumb/5/58/AERO-HEATBREAK-PTFE.png/400px-AERO-HEATBREAK-PTFE.png)](https://wiki.e3d-online.com/File:AERO-HEATBREAK-PTFE.png)

Cut a 23mm length of PTFE and insert it fully into the top of the heatbreak. To reduce the possibility of jams, ensure that both ends of the PTFE are cut squarely and the ends are not deformed, we recommend using a sharp knife rather than scissors for this.

[![AERO-FILAMENT-GUIDE.png](https://wiki.e3d-online.com/images/thumb/e/e2/AERO-FILAMENT-GUIDE.png/400px-AERO-FILAMENT-GUIDE.png)](https://wiki.e3d-online.com/File:AERO-FILAMENT-GUIDE.png)

Slide the 1.75mm filament guide over the protruding PTFE, ensure that the guide sits flush against the Aero sink.

#### 3mm

The 3mm filament guide does not require any PTFE between it and the heatbreak. Simply hold the filament guide in the same location as the 1.75mm instructions, when the assembly is screwed together it will be constrained in place against the Aero heatsink and the Titan body.

### Aero Sink

[![AERO-CLOSE.png](https://wiki.e3d-online.com/images/thumb/3/38/AERO-CLOSE.png/400px-AERO-CLOSE.png)](https://wiki.e3d-online.com/File:AERO-CLOSE.png)

The 2 halves of the assembly can now be screwed together, using the either the 30mm or 35mm screws as explained in [Extruder Body](index.html#Extruder_Body "Titan Aero").

* Screw in the bottom left, top left and top right positions with your chosen screw length.
* Use the remaining M3x25mm screw to attach the bottom right corner. This screws into the brass insert in the back of the extruder body, so is independent of which ever length screws you are using for the other 3 corners.

### Fan

[![AERO-FAN.png](https://wiki.e3d-online.com/images/thumb/5/5c/AERO-FAN.png/400px-AERO-FAN.png)](https://wiki.e3d-online.com/File:AERO-FAN.png)

Place the fan on top of the heatsink fins and use the 2.9x13mm self tapping screws to secure it in place. Do not over-tighten the screws as this can crack the fan.

Note: For the Titan Aero to dissipate heat efficiently there needs to be adequate airflow over the heatsink, as such when deciding how to mount the extruder it is best to not over enclose it.

### Gear Alignment Check

Now that you have completed the assembly, check that the large Acetal gear moves smoothly and that it fully meshes with the steel gear.

* If the gear is hard to move, loosen off the corresponding M3 screw in the Aero sink until it moves freely.
  + If the gear is still hard to move - check the position of the steel pinion gear, it may be too far forward.
* If the gear exhibits “backlash” (improper meshing), loosen all screws on the lid and rotate the body such that the gears fully mesh. Re-tighten up the screws on the lid.

### PTFE in Idler

[![TITAN-AERO-IDLER.png](https://wiki.e3d-online.com/images/thumb/9/9e/TITAN-AERO-IDLER.png/400px-TITAN-AERO-IDLER.png)](https://wiki.e3d-online.com/File:TITAN-AERO-IDLER.png)

When the extruder is ready to use, ensure that you put a piece of 4mm OD, 2mm ID PTFE tubing into the hole in the top of the idler. This will provide guidance for the filament. Without this, the filament risks coming off the hobbed area of the extruder. This is not required for 3mm filament.

## Firmware

Before running the extruder, updates may need to be made to the firmware for both the extruder and the hotend.

### Extruder

Ensure that the extruder steps per mm value is correct in the firmware so that your printer extrudes the correct ammount of filament.

As Titan uses a known gearing ratio and a consistently machined drive gear, we can offer a fairly accurate steps / mm set-point.

```
Steps per Unit (Extruder) = Motor Steps * Micro-stepping * Gear Ratio / (Hobb Diameter * Pi)
```

* Standard motor steps / rev = 400 for the motor that is supplied as an option with Titan
* Standard micro-stepping = 16x
* Gear Ratio = 3
* Hobb Diameter (Effective) = 7.3

```
400 * 16 * 3 / (7.3 * 3.142) = 837
```

To test your value, mark the filament 120mm from the extruder then extrude 100mm slowly. Measure the new distance to the mark if you do not measure 20mm after extrusion has finished, you may need to tweak this value accordingly.

### Hotend

Ensure that your firmware settings are correct for the hotend's temperature sensor. The [E3D-v6 Firmware Configuration](../E3D-v6_Assembly/index.html#Configure_Firmware_.28Easy.21.29 "E3D-v6 Assembly") section shows how to implement this for the supplied thermistor sensor on a range of common firmwares.

# Before first use

## PID Tuning

PID Tuning ensures that the hotend gets up to temperature correctly, with minimal overshoot and oscillation.

* Connect to the printer
* Run M303 to autotune your PID - check out [Thomas Sanladerer's video guide](https://www.youtube.com/watch?v=APzJfYAgFkQ) for more information. Please note that not all firmwares support autotune, and you may need to tune manually.
* Set the HotEnd temperature to 285ºC. If you did not do a PID tune, then approach this temperature slowly, exceeding 295ºC may permanently damage the thermistor.

## Final Hot Tigthening

As the components of the hotend will expand as they get up to printing temperatures, the hotend must be re-tightened while hot to prevent leaking of plastic.

* Set the hotend to 285ºC
* When the hotend is at temperature, tighten the nozzle whilst holding the heater block with a spanner.
* You want to aim for 3Nm of torque on the hot nozzle, this is about as much pressure as you can apply with one finger on a small spanner.

Your extruder is now ready to use. Happy Printing!

# Usage

## Loading and Unloading Filament

**To load filament**

[![Loosen-Idler.png](https://wiki.e3d-online.com/images/thumb/c/cb/Loosen-Idler.png/200px-Loosen-Idler.png)](https://wiki.e3d-online.com/File:Loosen-Idler.png)

* Slightly reduce the idler force by turning the adjustment wheel clockwise.

[![Insert-Filament.png](https://wiki.e3d-online.com/images/thumb/0/05/Insert-Filament.png/400px-Insert-Filament.png)](https://wiki.e3d-online.com/File:Insert-Filament.png)

* Feed the filament through the top of the idler.

[![Release-Idler.png](https://wiki.e3d-online.com/images/thumb/9/97/Release-Idler.png/400px-Release-Idler.png)](https://wiki.e3d-online.com/File:Release-Idler.png)

* Pull the idler back and continue to feed the filament into the extruder.

[![Rotate-Gear.png](https://wiki.e3d-online.com/images/thumb/e/e5/Rotate-Gear.png/400px-Rotate-Gear.png)](https://wiki.e3d-online.com/File:Rotate-Gear.png)

* Rotate the large gear by hand to feed the filament the remainder of the way into the hotend. You will know you have reached the hotend as the gear will start to put up more resistance.

**To unload filament, simply do the loading procedure in reverse.**

## Adjusting Idler Force

[![Idler-Force.png](https://wiki.e3d-online.com/images/thumb/d/db/Idler-Force.png/800px-Idler-Force.png)](https://wiki.e3d-online.com/File:Idler-Force.png)

The idler force can be adjusted using the thumb wheel on the side of the extruder. The nut and spring that actually apply the force can be viewed through the lid, giving a quick indicator of the force being applied.

The force required will depend on a range of parameters, such as filament material, filament diameter, extrusion rate etc. As a general rule softer filaments (such as flexibles) will need less force than harder ones as the hobb can more easily grip them. The idler force does not need to be perfect in order to print, however to get the best settings for your printer and material combination we advise a little bit of experimentation to find a setting that feels right.

## Extruder Troubleshooting

### "Clicking" sound during retractions

If you can hear the gears clicking against each other during printing (normally on retraction) this is most likely caused by backlash (the gears being able to move very slightly, independently of one and other). You can check for this by trying to move the large gear by hand, it will probably move freely over a very small angle.

[![Titan-poor-mesh.png](https://wiki.e3d-online.com/images/thumb/2/20/Titan-poor-mesh.png/400px-Titan-poor-mesh.png)](https://wiki.e3d-online.com/File:Titan-poor-mesh.png)

Backlash is caused by poor gear alignment, a highly exaggerated example of this is shown in the picture. The fix is simple, loosen the 3 screws that hold the body to the motor and rotate the extruder such that the gears are fully meshed. You know they are fully meshed when the large gear is no longer able to move freely. Re-tighten the screws on the lid and the problem should be fixed.

If you are unable to get the gears to fully mesh by removing the screws on the lid, it may be necessary to loosen the screw behind the groove-mount and adjust the body position.

### Filament slipping off hobbed area of Filament Drive Shaft

* Ensure the PTFE is installed in the idler.
* Ensure that the steel pinion gear is not too far back towards the motor, allowing the idler to slide back and forth along the motor shaft.

### Drive gear hard to turn with heatsink screwed down

Be sure that the steel pinion gear is not above the height of the Acetal gear. If it is, the idler will pinch it when the lid is fitted.

## Hotend Guidance

In general the E3D-v6 hotend is highly tolerant of most printing conditions and is designed to accept the vast majority of filaments on the market. There are however some things to be aware of:

* Filament must be within acceptable diameter tolerance. For 1.75mm this means 1.70mm - 1.80mm and for 3.00mm/2.85mm the filament must be between 2.80mm and 3.05mm
* Excessively long retractions will cause issues by dragging soft filament into cold areas. E3D-v6 hotends need less retraction than most hotends. For direct extrusion systems you should use anywhere from 0.5mm-1.0mm, for bowden systems you might want to go up to 2mm. Retraction beyond 2mm is likely to cause issues.
* The heatsink must be cooled! Heated chambers, fan ducts that restrict flow, and not having the fan running at 100% at all times are common causes of issues. The heatsink should be cool to the touch at all times. If your heatsink is warm to the touch then you have a cooling issue that must be addressed.

# Engineering Drawings

**Heatsink Drawings**

* [File:AERO SINK 175.pdf](../File_AERO_SINK_175.pdf/index.html "File:AERO SINK 175.pdf")
* [File:AERO SINK 285.pdf](../File_AERO_SINK_285.pdf/index.html "File:AERO SINK 285.pdf")

**Assembly Drawings**

* [File:AERO ASSEMBLY 175.pdf](../File_AERO_ASSEMBLY_175.pdf/index.html "File:AERO ASSEMBLY 175.pdf")
* [Model (STL) of 1.75mm AERO Assembly](http://files.e3d-online.com/Titan/ASM_EX_AERO_175.stl)
* [Model (STP) of 1.75mm AERO Assembly](http://files.e3d-online.com/Titan/ASM_EX_AERO_175.stp)
* [File:AERO ASSEMBLY 285.pdf](../File_AERO_ASSEMBLY_285.pdf/index.html "File:AERO ASSEMBLY 285.pdf")
* [Model (STL) of 2.85mm AERO Assembly](../../files.e3d-online.com/Titan/ASM_EX_AERO_285.stl)
* [Model (STP) of 2.85mm AERO Assembly](http://files.e3d-online.com/Titan/ASM_EX_AERO_285.stp)
* [Supplementary Assembly Drawings / Notes](../../files.e3d-online.com/Titan/Titan_Assembly_Supplementary.pdf)
* [Mounting Bracket Engineering Drawing](http://files.e3d-online.com/Titan/titan_mounting_bracket.pdf)

# 3D Printer Titan Aero Upgrades

* [Original Prusa i3 MK2](https://www.thingiverse.com/thing:2192480)
* [Wanhao Duplicator i3 V2.1](https://www.thingiverse.com/thing:2178694)
* [Kodama Trinus](https://www.thingiverse.com/thing:2179027)

Retrieved from ‘<https://wiki.e3d-online.com/index.php?title=Titan_Aero&oldid=7051>’
