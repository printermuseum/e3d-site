<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20220124070441/https://wiki.e3d-online.com/LulzBot_TAZ_5_Upgrade_V6-Titan_Assembly_Guide from 2022-01-24. Text and pictures belong to E3D-Online Ltd.

# LulzBot TAZ 5 Upgrade V6-Titan Assembly Guide - E3D-Online

# LulzBot TAZ 5 Upgrade V6-Titan Assembly Guide

From E3D-Online

This Wiki is not looked after anymore :( Please navigate to
[e3d-online.dozuki.com](../../e3d-online.dozuki.com/README.md)
for up to date and improved documentation

[![](https://wiki.e3d-online.com/images/thumb/f/f9/Complete_Assembly.jpg/200px-Complete_Assembly.jpg)](https://wiki.e3d-online.com/File:Complete_Assembly.jpg)

LulzBot TAZ 5 E3D Upgrade Kit Assembly.

This page provides a comprehensive guide to upgrade the LulzBot TAZ 5 to use the E3D V6 hotend and the E3D Titan extruder. This guide also covers the modifications required to convert your Taz 5 to run the E3D Volcano hotend. Installation instructions can be found on the main [LulzBot TAZ5 - Titan & V6](https://wiki.e3d-online.com/LulzBot_TAZ5_-_Titan_%26_V6 "LulzBot TAZ5 - Titan & V6") page.

Printed part files can be found on [Thingiverse](http://www.thingiverse.com/thing:2147519).

## Contents

* [1 Requirements](#Requirements)
  + [1.1 Components](#Components)
  + [1.2 Printed Parts](#Printed_Parts)
    - [1.2.1 Universal](#Universal)
    - [1.2.2 V6](#V6)
    - [1.2.3 Volcano](#Volcano)
  + [1.3 Tools](#Tools)
* [2 Assembly](#Assembly)
  + [2.1 HotEnd](#HotEnd)
    - [2.1.1 V6](#V6_2)
    - [2.1.2 Volcano](#Volcano_2)
  + [2.2 Filament Cooling Fan](#Filament_Cooling_Fan)
  + [2.3 Titan Extruder](#Titan_Extruder)
  + [2.4 Wiring](#Wiring)

# Requirements

This section list all required parts and tools to upgrade your Lulzbot Taz 5 to use the E3D V6 nozzle and the E3D Titan extruder.

## Components

* [Titan Extruder Kit](http://e3d-online.com/Titan-Extruder)
* Titan Thumb Wheel (included in the current Titan Extruder kits)
* Stepper Motor (Can be included in the Titan Extruder Kit)
* [V6 HotEnd Kit - 24V](../../../E3D-v6/Full-Kit/v6-Direct-full-kit-3mm-Direct/README.md)
* [40x40x10mm 24V Fan](../../../40-40-10-24v-DC-Fan/README.md)
* [TAZ 5 Connector Housing](http://uk.rs-online.com/web/p/pcb-connector-housings/8215714/)
* [12x Crimp Pins](http://uk.rs-online.com/web/p/pcb-connector-contacts/6794760/)
* 2x M3x16mm Bolts
* 2x M3x12mm Bolts
* 4x M3 Nuts
* 100mm of 20mm Heat Shrink Tubing
* 2.5mm Cable Tie

## Printed Parts

Printed part files can be found on [Thingiverse](http://www.thingiverse.com/thing:2147519).

### Universal

* Printed TAZ 5 Adaptor plate
* Printed TAZ 5 Thumb Wheel Ring

### V6

* Printed V6 TAZ 5 Filament Cooling Nozzle

### Volcano

* Printed Volcano TAZ 5 Filament Cooling Nozzle
* Printed Volcano TAZ 5 Z-Axis Extender

## Tools

* Allen Keys
* Pliers
* 7mm Hex Wrench
* Medium Sized Philips Head Screwdriver
* Crimping Tool
* Wire Strippers
* Heat Source for Heat-shrink Tubing (Lighter, Heatgun, Soldering Iron etc.)

# Assembly

## HotEnd

### V6

[![V6 Extruder Finished Wiring.](https://wiki.e3d-online.com/images/thumb/8/84/V6_Wiring.jpg/300px-V6_Wiring.jpg)](https://wiki.e3d-online.com/File:V6_Wiring.jpg "V6 Extruder Finished Wiring.")

The first step is to assemble the V6 HotEnd. Please refer to the [V6 Assembly Page](../wiki/E3D-v6_Assembly/README.md) for the full instructions.

* Note that we want the 'direct' rather than 'Bowden' configuration in the V6 assembly instructions. Alternatively, you can purchase an already [assembled and hot-tightened hotend.](../../../E3D-v6/Full-Kit/V6-hotend-Fully-Assembled-1.75mm-and-3mm/README.md). Make sure to select the 24V Direct version.
* You must decide here whether to configure the HotEnd for 1.75mm or 3mm filament. 3mm is the standard for the original LulzBot TAZ 5 head so you may wish to stick with this, however 1.75mm filament is becoming increasingly popular.
* Ensure the wires exit in the direction shown when complete.
* If installing a custom heating element, only use elements of 35W power or less due to the gauge of the LulzBot's internal wiring.

### Volcano

The assembly process for volcano is very similar and follows the same guide as for the V6, see the [E3D Volcano Documentation](../wiki/E3D-v6_%28Volcano%29_Documentation/README.md) for any differences. The wires should exit in a similar manner to the V6.

## Filament Cooling Fan

Use the two M3x16mm bolts and M3 nuts to attach the filament cooling fan and nozzle to the mounting point pictured. This is easiest done before mounting the stepper motor.

[![Location of Filament Cooling Fan Mounting Points.](https://wiki.e3d-online.com/images/thumb/b/b4/Fan_Mounting_Holes.jpg/300px-Fan_Mounting_Holes.jpg)](https://wiki.e3d-online.com/File:Fan_Mounting_Holes.jpg "Location of Filament Cooling Fan Mounting Points.")

1. Position the nozzle with the most curved side facing down as shown.

   [![Correct Nozzle Orientation.](https://wiki.e3d-online.com/images/thumb/1/1f/Nozzle_Direction.jpg/300px-Nozzle_Direction.jpg)](https://wiki.e3d-online.com/File:Nozzle_Direction.jpg "Correct Nozzle Orientation.")
2. Position the fan with the label on the inside facing towards the nozzle and the wires in the closest position to the adaptor base.

   [![Fan Mounting Direction](https://wiki.e3d-online.com/images/thumb/7/77/Fan_Direction.jpg/300px-Fan_Direction.jpg)](https://wiki.e3d-online.com/File:Fan_Direction.jpg "Fan Mounting Direction")
3. Place the two nuts into their seats located in the adaptor mounting point.

   [![Seated Nuts](https://wiki.e3d-online.com/images/thumb/f/f2/Seated_Nuts.jpg/300px-Seated_Nuts.jpg)](https://wiki.e3d-online.com/File:Seated_Nuts.jpg "Seated Nuts")
4. Run the bolts through the appropriate two holes in the nozzle then through the fan holes. Align the bolts through the adaptor mounting holes and tighten into the seated nuts.

   [![Nozzle Mounted](https://wiki.e3d-online.com/images/thumb/b/b6/Nozzle_Mounted.jpg/300px-Nozzle_Mounted.jpg)](https://wiki.e3d-online.com/File:Nozzle_Mounted.jpg "Nozzle Mounted")
5. Repeat this process for the two M3x12mm bolts and M3 nuts in the remaining nozzle and fan holes, this time the nuts are seated directly in the fan.

## Titan Extruder

[![Finished Assembly.](https://wiki.e3d-online.com/images/thumb/8/8f/Assembly.jpg/300px-Assembly.jpg)](https://wiki.e3d-online.com/File:Assembly.jpg "Finished Assembly.")

Once the V6 HotEnd has been assembled and the filament cooling fan has been installed we can assemble the Titan Extruder. Please refer to the [Titan Assembly Page](../wiki/Titan_Assembly/README.md) for full instructions though **read this section first** as there are some differences.

* The adaptor plate is mounted between the stepper motor and Titan Extruder, this is referred to as a 'spacer' in the titan documentation.
* The motor wires should ideally face upwards towards the top of the adaptor plate, if this is not possible then they can face outwards.
* Mount the stepper motor gear before assembling, leave a gap of approximately 0.5mm between the gear and motor face and ensure that the grub screw side of the gear is closest to the motor. Exact alignment instructions will be given in the Titan documentation.
* The idler tension screw is replaced by the supplied idler tension thumb screw. This is mounted with the knurled end extending from the back of the Titan Extruder. the second ring is mounted in the slot where the screw head would usually sit and the spring over the threaded section. The printed thumb wheel extension should be press fit onto the knurled outer ring.
* The heater block should be rotated such that it is a far from the cooling nozzle as possible, with the shortest face facing towards the nozzle and the wires exiting from the rear.
* The heatsink fan should be mounted opposite to the cooling nozzle.

## Wiring

Begin by running all wires through the heat shrink tubing. Cut the wires to length, strip the ends and crimp a crimp pin onto the end of each. The wiring loom should look as in the figure below when complete.

[![Wiring Sleeve.](https://wiki.e3d-online.com/images/thumb/a/a9/Wiring_Sleeve.jpg/600px-Wiring_Sleeve.jpg)](https://wiki.e3d-online.com/File:Wiring_Sleeve.jpg "Wiring Sleeve.")

The wires must be inserted into the included 16-socket connector housing once the head has been fully assembled. The correct pin placement is shown below as seen from the back of the connector when plugged in.

[![LulzBot TAZ 5 Upgrade Connector Wiring Diagram.](https://wiki.e3d-online.com/images/e/ee/LulzBot-Adaptor-Wiring.png)](https://wiki.e3d-online.com/File:LulzBot-Adaptor-Wiring.png "LulzBot TAZ 5 Upgrade Connector Wiring Diagram.")

The crimped pins must be inserted into the connector housing as pictured. Ensure the latch pins face towards the outside of the housing when inserting. The pins can be pulled through fully with a pair of pliers - be very gentle. Once installed, ensure the pins are secured properly by placing light pressure on them with a hard object.

[![Pin Orientation.](https://wiki.e3d-online.com/images/thumb/f/f1/Pin_Orientation.jpg/900px-Pin_Orientation.jpg)](https://wiki.e3d-online.com/File:Pin_Orientation.jpg "Pin Orientation.")

The wires should be run underneath the motor and secured to the cable tie point shown below. Trim the loose end of the cable tie.

[![Cable Tie Point.](https://wiki.e3d-online.com/images/thumb/0/0b/Cable_Tie_Point.jpg/600px-Cable_Tie_Point.jpg)](https://wiki.e3d-online.com/File:Cable_Tie_Point.jpg "Cable Tie Point.")

Using a heat source, shrink the heat shrink tubing over the wiring to complete the assembly.

**For assembly, please refer to the [V6 and Titan upgrade guide](../wiki/LulzBot_TAZ5_-_Titan_%26_V6/README.md).**

Retrieved from ‘<https://wiki.e3d-online.com/index.php?title=LulzBot_TAZ_5_Upgrade_V6-Titan_Assembly_Guide&oldid=6945>’
