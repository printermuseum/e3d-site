<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20170705182225/https://wiki.e3d-online.com/wiki/Titan_Prusai3 from 2017-07-05. Text and pictures belong to E3D-Online Ltd.

# Titan Prusai3 - E3D-Online

# Titan Prusai3

From E3D-Online

A guide to upgrading your Prusa i3 3D printer to use the E3D-Extruder and a V6 HotEnd.

This guide was originally written by Steve Wood of Gyrobot, many thanks for his contribution.

## Contents

* [1 Introduction](#Introduction)
* [2 Compatibility](#Compatibility)
* [3 You Will Need (Links & Downloads)](#You_Will_Need_.28Links_.26_Downloads.29)
* [4 Required Tools](#Required_Tools)
* [5 Leftovers](#Leftovers)
* [6 Disassembly](#Disassembly)
* [7 Assembly](#Assembly)
  + [7.1 E3D-v6 Assembly](#E3D-v6_Assembly)
  + [7.2 E3D Titan Assembly](#E3D_Titan_Assembly)
  + [7.3 Assembling X-Carriage onto Printer](#Assembling_X-Carriage_onto_Printer)
* [8 Electronics](#Electronics)
* [9 Firmware](#Firmware)
  + [9.1 For the HotEnd](#For_the_HotEnd)
  + [9.2 For the Extruder.](#For_the_Extruder.)
* [10 Optional Part Cooling Fan Upgrade](#Optional_Part_Cooling_Fan_Upgrade)
  + [10.1 Fan Electronics](#Fan_Electronics)
* [11 Gallery of Finished Conversion.](#Gallery_of_Finished_Conversion.)

# Introduction

[![](https://wiki.e3d-online.com/images/thumb/b/b5/Wades-E3D_Comparison.jpg/300px-Wades-E3D_Comparison.jpg)](https://wiki.e3d-online.com/wiki/File:Wades-E3D_Comparison.jpg)

Greg's Wade on the left, E3D on the right.

There are many incarnations of the Prusa i3, the one used in this example is but one of them, accordingly there may additional or redundant steps in this guide. Please familiarise yourself with the steps in the guide and establish if it is relevant and possible on your printer before choosing to continue.

The Titan, V6 combo gives you a compact extrusion system with a 3:1 reduction giving you the correct balance of power and speed. The assembly can be easily fitted to your Prusa i3 with minimum effort and skill required. Here is a quick side by side comparison showing the size difference between the common Greg's Wade extruder and the E3D geared extruder:

# Compatibility

As briefly mentioned earlier, the plethora of Prusa i3's available makes assuring compatibility hard.

This guide assumes the following:

* 8mm Rods using LM8UU Bearings (or similar).
* 45mm Rod Spacing, ~15mm Belt Spacing.
* One bearing on the top rod, two on the bottom, or the other way around.

# You Will Need (Links & Downloads)

* 1 x Prusa i3
* 1 x NEMA17 Motor (Shaft - 5mm D x 19mm Long (MIN))
* 1 x [E3D Prusa i3 Upgrade Kit](http://e3d-online.com/Prusa-i3-Upgrade-Kit)
  + 1 x [E3D Titan Extruder](http://e3d-online.com/Titan-Extruder)
  + 1 x [E3D-v6 HotEnd (1.75mm Direct 12v)](../../../../E3D-v6/README.md)
  + 1 x [Printed X Carriage](http://www.thingiverse.com/thing:1310161)
  + 6 x 2.5mm Cable Ties
* 1 x E3D Prusa i3 Cooling Fan Upgrade (Optional)
  + 1 x 50mm 12V Radial Fan
  + 1 x [Printed Fan Mount](http://www.thingiverse.com/thing:1310161)
  + 2 x M3 x 40 Machine Screws

# Required Tools

* [![](https://wiki.e3d-online.com/images/thumb/f/f8/Craft_knife.jpg/120px-Craft_knife.jpg)](https://wiki.e3d-online.com/wiki/File:Craft_knife.jpg)

  Craft knife or scalpel.
* [![](https://wiki.e3d-online.com/images/thumb/d/d6/Wire_Cutters.jpeg/120px-Wire_Cutters.jpeg)](https://wiki.e3d-online.com/wiki/File:Wire_Cutters.jpeg)

  Wire cutters for cutting cable ties. Could use craft knife etc.

# Leftovers

You may find that you can reuse some of your old fixings, this depends on your current printer setup.

This is what we had left over:

[![](https://wiki.e3d-online.com/images/thumb/9/95/Left_Over_Parts.jpg/300px-Left_Over_Parts.jpg)](https://wiki.e3d-online.com/wiki/File:Left_Over_Parts.jpg)

Some bits left over from upgrade.

* 1 x Printed 'X' rail carriage.
* 1 x Printed Extruder assembly.
* 1 x Printed Motor gear.
* A handful of plastic cable ties.
* Motor screws.
* Extruder mount nuts and screws.
* Empty cup of tea.

# Disassembly

We are going to remove the old carriage and HotEnd. If you already have an E3D-v6 and/or compatible motor installed, of course don't go and disconnect them.

[![](https://wiki.e3d-online.com/images/thumb/a/a7/Cut_Cable_Ties.jpeg/300px-Cut_Cable_Ties.jpeg)](https://wiki.e3d-online.com/wiki/File:Cut_Cable_Ties.jpeg)

Cut the cable ties.

* Cut the cable ties holding the LM8UU linear bearings in the X carriage.
* Cut the cable ties holding the two ends of the belts in place.

[![](https://wiki.e3d-online.com/images/thumb/4/44/Carriage_Removed.jpeg/300px-Carriage_Removed.jpeg)](https://wiki.e3d-online.com/wiki/File:Carriage_Removed.jpeg)

Carriage Removed.

* Remove extruder and carriage assembly.
* Keep the old assembly away from bed to work without risk of bed damage.

* Remove motor screws (x3) using 2mm hex wrench.
* Remove gear from motor using appropriate sized hex wernch.
* (Optional) To remove an E3D hotend from a Wade Extruder:
  + Unscrew and fully retract the two screws that keep the extruder attached to the X Carriage.
  + Pull with a twisting motion the hot end from the extruder taking care to only grab via the heatsink.
  + If you intend on replacing the current hot end with a new one then remove the hot end cables from the wiring loom, back to the electronics board and disconnect.

[![](https://wiki.e3d-online.com/images/thumb/0/07/Extruder_before_dismantling.jpeg/300px-Extruder_before_dismantling.jpeg)](https://wiki.e3d-online.com/wiki/File:Extruder_before_dismantling.jpeg)

Extruder before dismantling (Wades).

[![](https://wiki.e3d-online.com/images/thumb/1/18/Extruder_after_dismantling.jpeg/300px-Extruder_after_dismantling.jpeg)](https://wiki.e3d-online.com/wiki/File:Extruder_after_dismantling.jpeg)

Extruder after dismantling (Was a Wades).

# Assembly

## E3D-v6 Assembly

If you do not already have an assembled E3D-v6 - follow the [E3D-v6 Assembly](../E3D-v6_Assembly/README.md) instructions.

## E3D Titan Assembly

To assemble the extruder we are going to follow the standard assembly instructions. Before following moving onto the instructions, please note the following:

* Instead of using the bracket shown in the documentation, use the printed bracket specifically for the i3.
* The spacing of the i3 bracket is the nominal 2mm required for Titan, so you can use the standard, shorter fixings.

[E3D Titan Assembly](http://wiki.e3d-online.com/wiki/Titan-Assembly)

Now that you are done with the extruder assembly, you should have a single assembly with the new X Carriage clamped between the extruder and the motor face.

* [![](https://wiki.e3d-online.com/images/thumb/7/7c/Assembly_Onto_Carriage1.jpeg/300px-Assembly_Onto_Carriage1.jpeg)](../File_Assembly_Onto_Carriage1.jpeg/README.md)

  X-Carriage parts.
* [![](https://wiki.e3d-online.com/images/thumb/f/f2/Assembly_Onto_Carriage2.jpeg/300px-Assembly_Onto_Carriage2.jpeg)](https://wiki.e3d-online.com/wiki/File:Assembly_Onto_Carriage2.jpeg)

  X-Carriage Assembled.
* [![](https://wiki.e3d-online.com/images/thumb/6/6d/Assembly_Onto_Carriage3.jpeg/300px-Assembly_Onto_Carriage3.jpeg)](https://wiki.e3d-online.com/wiki/File:Assembly_Onto_Carriage3.jpeg)

  X-Carriage Assembled.

## Assembling X-Carriage onto Printer

[![](https://wiki.e3d-online.com/images/thumb/1/1d/Carriage_Onto_Rails1.jpeg/300px-Carriage_Onto_Rails1.jpeg)](https://wiki.e3d-online.com/wiki/File:Carriage_Onto_Rails1.jpeg)

Rear of X-Carriage assembled onto rail, with belt teardrop fixations.

* The whole X-Carriage can now be offered up to the parallel rails.
  + Locate the LM8UU bearings into the bearing slots on the rear of the carriage.
* Thread the 2.5mm cable ties though the small slot, they should re-appear on the opposite side of the bearings.
  + Secure the cable ties tight to hold the X-Carriage in place.
* Release the X-Belt tension pulley then loop the belts around the teardrop anchors and back on themselves so that the belt teeth lock against each other.
  + Slide the belt loops all the way into their respective slots on the back of the X-Carriage.
  + Try to get this as tight as you can, then use the X-Belt tension pulley to achieve final tension required. You may want to refer to the documentation that came with your machine for this step.

[![](https://wiki.e3d-online.com/images/thumb/9/99/Carriage_Onto_Rails2.jpeg/300px-Carriage_Onto_Rails2.jpeg)](https://wiki.e3d-online.com/wiki/File:Carriage_Onto_Rails2.jpeg)

Front of X-Carriage assembled onto rail.

# Electronics

If you already had an E3D HotEnd fitted and are choosing to use this same one with the new extruder then you will already have this wired in back to your electronics board. All that remains is that you suitably tidy up the cables around the newly fitted X-Carriage.

If you are fitting a new E3D HotEnd then follow the relevant instructions in the [E3D-v6 Assembly Documentation](../E3D-v6_Assembly/README.md).

The thermistor will plug directly into the headers where you removed your previous sensor from. Please note that unless you were using a Semitec Thermistor previously, you may need to update your firmware to use the correct thermistor tables.

**Not using a thermistor?**

[![](https://wiki.e3d-online.com/images/thumb/4/46/PT100_loom.jpeg/300px-PT100_loom.jpeg)](https://wiki.e3d-online.com/wiki/File:PT100_loom.jpeg)

The PT100 amplifier board and thermocouple sensor lead.

E3D also offer PT100 and Thermocouple sensors - unless you have one of the more advanced electronics board that has inputs for those sensors, you will need an amplifier to use these.

For our printer, we used an E3D-v6 with a PT100 sensor to allow the HotEnd to reach 400°C. This required the additional PT100 Amplifier board to convert the sensors signal into an analogue output which can be read by the RAMPS.

Please note that the PT100 board does not plug into the same place as the thermistor. Instead it plugs into 3 pins, a +5V, a negative and a signal pin. The signal pin will have to be assigned in the firmware to read from the PT100 board. The most common electronics used on the Prusa i3 is the [RAMPS 1.4 board](http://reprap.org/wiki/RAMPS_1.4) and E3D have already produced good documentation on how to connect the PT100 board to RAMPS 1.4 [here](../E3D_PT100_Amplifier_Documentation/README.md).

# Firmware

There are only two simple changes that may need to be made to the firmware. Once you have made these changes, upload the new version and you are ready to go.

## For the HotEnd

Again, refer to the [E3D-v6 Assembly Documentation](../E3D-v6_Assembly/README.md) for more information on firmware modifications required.

If you choose a PT100 or thermocouple, your HotEnd will be able to reach higher temperatures than with the standard thermistor. Accordingly, your new maximum temperature is 400°C, limited by the Aluminium heater block.

```
#define HEATER_0_MAXTEMP 400
```

## For the Extruder.

The only thing you will need to update is your steps per mm. For a standard 200 step motor with 16x micro-stepping you will need:

```
#define DEFAULT_AXIS_STEPS_PER_UNIT   {___,___,___,456} ;
```

For a more in-depth explanation, see the Titan documentation.

# Optional Part Cooling Fan Upgrade

If you would like to add a part cooling fan to the X-Carriage then this is a simple retrofit add-on. The fan holder is attached after the X-Carriage is already fitted to the printer.

* Insert the radial fan onto the printed holder.
* Attach the two 40mm long screws through the fan and the holder and into to the two holes in the X-Carriage.

* [![](https://wiki.e3d-online.com/images/thumb/e/e3/Fan_in_Holder.jpeg/300px-Fan_in_Holder.jpeg)](https://wiki.e3d-online.com/wiki/File:Fan_in_Holder.jpeg)

  Insert the fan into the holder.
* [![](https://wiki.e3d-online.com/images/thumb/e/e1/Fan_Holder_Carriage.jpeg/300px-Fan_Holder_Carriage.jpeg)](https://wiki.e3d-online.com/wiki/File:Fan_Holder_Carriage.jpeg)

  Screw the fan and holder onto the rear of the X-Carriage.
* [![](https://wiki.e3d-online.com/images/thumb/b/be/X-Carriage_Assy.jpeg/300px-X-Carriage_Assy.jpeg)](https://wiki.e3d-online.com/wiki/File:X-Carriage_Assy.jpeg)

  A slightly bird like part cooling fan.
* [![](https://wiki.e3d-online.com/images/thumb/e/e2/X-Carriage_Assy2.jpeg/300px-X-Carriage_Assy2.jpeg)](https://wiki.e3d-online.com/wiki/File:X-Carriage_Assy2.jpeg)

  A slightly boat like part cooling fan.

## Fan Electronics

On RAMPS 1.4 you need to tell the Firmware that you are running an Extruder, Cooling Fan and Heated bed combination (EFB). This will then assign Pin 9 to control the fan speed.

With older Marlin firmware with a numerical designation, you will need to edit this line to be 33 (Extruder, Fan, Bed):

```
#define MOTHERBOARD 33
```

For the latest Marlin firmware the parameter is :

```
#define MOTHERBOARD BOARD_RAMPS_14_EFB
```

The part fan now needs to be wired into the +/- of pin 9 on the RAMPS 1.4 board:

- [![](https://wiki.e3d-online.com/images/thumb/a/af/Pins9.jpeg/300px-Pins9.jpeg)](https://wiki.e3d-online.com/wiki/File:Pins9.jpeg)

  The part fan cabling needs routing back through the loom to +/- of D9.

# Gallery of Finished Conversion.

* [![Gallery1.jpeg](https://wiki.e3d-online.com/images/thumb/1/12/Gallery1.jpeg/120px-Gallery1.jpeg)](https://wiki.e3d-online.com/wiki/File:Gallery1.jpeg)
* [![Gallery2.jpeg](https://wiki.e3d-online.com/images/thumb/5/51/Gallery2.jpeg/120px-Gallery2.jpeg)](https://wiki.e3d-online.com/wiki/File:Gallery2.jpeg)
* [![Gallery6.jpeg](https://wiki.e3d-online.com/images/thumb/c/ca/Gallery6.jpeg/120px-Gallery6.jpeg)](https://wiki.e3d-online.com/wiki/File:Gallery6.jpeg)
* [![Gallery3.jpeg](https://wiki.e3d-online.com/images/thumb/3/3b/Gallery3.jpeg/120px-Gallery3.jpeg)](https://wiki.e3d-online.com/wiki/File:Gallery3.jpeg)
* [![Gallery4.jpeg](https://wiki.e3d-online.com/images/thumb/6/6d/Gallery4.jpeg/120px-Gallery4.jpeg)](https://wiki.e3d-online.com/wiki/File:Gallery4.jpeg)
* [![Gallery5.jpeg](https://wiki.e3d-online.com/images/thumb/5/55/Gallery5.jpeg/120px-Gallery5.jpeg)](https://wiki.e3d-online.com/wiki/File:Gallery5.jpeg)
* [![Gallery7.jpeg](https://wiki.e3d-online.com/images/thumb/6/6b/Gallery7.jpeg/120px-Gallery7.jpeg)](../File_Gallery7.jpeg/README.md)
* [![Gallery8.jpeg](https://wiki.e3d-online.com/images/thumb/2/2c/Gallery8.jpeg/120px-Gallery8.jpeg)](https://wiki.e3d-online.com/wiki/File:Gallery8.jpeg)

Retrieved from ‘<https://wiki.e3d-online.com/index.php?title=Titan_Prusai3&oldid=6938>’
