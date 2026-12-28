<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20250425205742/https://e3d-online.com/pages/revo-support-prusa-mini from 2025-04-25. Text and pictures belong to E3D-Online Ltd.

# Revo Support: Prusa Mini – E3D

### Table of Contents

* [Summary](#summary)
* [Performance Characteristics](#performance-characteristics)
* [Mounting Guide](#mounting-guide)
* [Cable Orientation](#cable-orientation)
* [Connections](#connections)
* [Materials](#materials)
* [Volumes & Dimensions](#volumes-dimensions)
* [Assembly Guide](#assembly-guide)
* [Upgrade Guide](#upgrade-guide)
* [Final Calibration](#final-calibration)
* [Reference CAD](#reference-cad)
* [Compliance](#compliance)

## [Summary](#summary)

* Max Printing Temperature: 300°C
* Mass: 30g
* Temperature sensor type: thermistor, Semitec 104NT-4-R025H42G
* Motor voltage: 12V or 24V
* Wattage: 40W
* Filament Diameter: 1.75mm

## [Performance Characteristics](#performance-characteristics)

* Maximum ambient printing temperature (PLA): 40°C
* Lowest temperature rated component: Fan 70°C

## [Mounting Guide](#mounting-guide)

* Mounting type: screw thread (M12x1.5). Depth 5mm.
* Minimum plate thickness: 1mm
* Maximum plate thickness: 5mm

[![](../../../pictures/Fan_movement_end-01.svg)](../../../pictures/Fan_movement_end-01.svg)

## [Final Calibration](#final-calibration)

* Plug in and turn on your Prusa Mini. Click on 'Calibration', then go to 'Self test'.
  Please note, when heating up your Revo for the first time, you may notice small amounts of smoke coming from the nozzle. This is just residue burning off and is nothing to worry about.
* Wait for the test to finish.
* If the test is successful, head over to 'Calibration' and click on 'First Layer Calibration'.
  Run through the calibration.
* When prompted, make sure you select 'NO' and use the default value (0mm). Your old offset could cause the nozzle to collide with the bed.
* You may need to adjust the physical height of the Pinda Probe if you find that the nozzle is still too high when at -2mm on 'adjusted z height'.
* If you are struggling to get a consistent first layer. You should rerun your mesh bed levelling in the calibration menu.

## [Reference CAD](#reference-cad)

* [Revo Prusa Mini Reference CAD](https://www.printables.com/model/717580-e3d-revo-micromini-reference-cad)
* [Strain Relief Clips](https://www.printables.com/model/275040-connector-clips-for-heatercore-wiring)

## [Compliance](#compliance)

* [Revo Prusa Mini EC](../../../pictures/Rapid_Change_-_Revo_DoC.pdf)
* [Revo Prusa Mini UKCA](../../../pictures/Rapid_Change_-_Revo_DoC_-_UKCA_signed.pdf)

1948/8059/files/Case\_closed.svg?v=1742396545" target="\_blank">![](../../../pictures/Case_closed.svg)

* Slide the cable management arm into position over the wiring loom and secure it using an M3x20mm screw.
* Make sure the wiring isn't obstructing the carriage when at max position on the X-axis (180mm).

[![](../../../pictures/Attach_arm.svg)](../../../pictures/Attach_arm.svg)

* Move the Toolhead to the end of the X-axis and make sure there is sufficient length in your wiring loom and bowden tube.

[![](../../../pictures/End_of_arm-01-01.svg)](../../../pictures/End_of_arm-01-01.svg)

* When you have sufficient slack, reattach the wiring loom to the gantry with some cable ties.

[![](../../../pictures/resecure_the_loom2.svg)](../../../pictures/resecure_the_loom2.svg)

* Reposition the fan and secure it with the remaining M3 x 20 screw.

[![](../../../pictures/MG_MINI_MICRO_1.png)](../../../pictures/MG_MINI_MICRO_1.png)

[![](../../../pictures/Mounting_guidance_2.png)](../../../pictures/Mounting_guidance_2.png)

[![](../../../pictures/Mounting_guidance_3.png)](../../../pictures/Mounting_guidance_3.png)

## [Cable Orientation](#cable-orientation)

* Turn Revo HeaterCore anti-clockwise to orient cables. Turning clockwise will cause the spring to disengage.

## [Connections](#connections)

* Fan: Molex Micro-Fit 3.0, 2 pin vertical
* Heater: Molex Micro-Fit 3.0, 2 pin horizontal
* Temperature sensor: Molex Micro-Fit 3.0, 2 pin horizontal
* Assembly is supplied with 1m cables to connect to mainboard

## [Materials](#materials)

* Heatsink: Aluminium (black anodised)
* Nut: Nylon
* HeaterCore: Alumina, Bronze
* Fan shroud: Polycarbonate

## [Volumes & Dimensions](#volumes-dimensions)

[![](../../../pictures/dimensions_1_aade5cf1-592d-4da6-a4ff-6d03de124583.svg)](../../../pictures/dimensions_1_aade5cf1-592d-4da6-a4ff-6d03de124583.svg)

## [Assembly Guide](#assembly-guide)

[![](../../../pictures/kit_includes-01.svg)](../../../pictures/kit_includes-01.svg)

|  |  |  |
| --- | --- | --- |
| A. 1x M12 x 1.5mm nut | F. 1x 5v 20x20x10 fan | J. 1x Thermistor extension cable |
| B. 1x Collet | G. 1x Spring | K. 1x Fan extension cable |
| C. 1x Collet clip | H. 1x HeaterCore | L. 1x Heater extension cable |
| D. 1x HeatSink | I. 1x Revo Nozzle | M. 1x 5V regulator board |
| E. 1x Fan Duct |  |  |

[![](../../../pictures/heatercore_with_close_up-01-01.svg)](../../../pictures/heatercore_with_close_up-01-01.svg)

* Attach the spring to the groove on the bottom of the Heatsink.

[![](../../../pictures/heatercore_with_close_up-01.svg)](../../../pictures/heatercore_with_close_up-01.svg)

* Attach the HeaterCore to the HeatSink and spring assembly.
* A slight twisting motion may be required.

[Video](https://www.youtube.com/embed/jQRYMIz-Fww)

[![](../../../pictures/nozzle-01.svg)](../../../pictures/nozzle-01.svg)

* Screw the Nozzle into Heatsink, it should slide freely through the HeaterCore.
* There is no need to use tools, this step should be done using your hands only. Hot-tightening is also not required.
* If you are following this guide to change nozzles after use ensure the assembly has cooled down to below 50°C before attempting this step!

[![](../../../pictures/Fan_Mount-01-01.svg)](../../../pictures/Fan_Mount-01-01.svg)

* Attach fan and fan duct to the HeatSink. No Fixings Required.
* Make sure the fan sticker is facing towards the HeatSink.

[![](../../../pictures/Clip-01-01.svg)](../../../pictures/Clip-01-01.svg)

* Insert collet and collet clip into the top of the HeatSink.

[![](../../../pictures/top_nut.svg)](../../../pictures/top_nut.svg)

* Screw the nut onto the top threaded section of the HeatSink. Typically this is done after mounting. For details regarding the mounting specification please see Revo Micro Datasheet

[![](../../../pictures/Revo_Micro_Fan_Wiring.svg)](../../../pictures/Revo_Micro_Fan_Wiring.svg)

* The fan runs on 5V. To ensure the correct voltage is supplied from your mainboard, you should plug in the regulator board as shown to ensure your outputted voltage is correct.
* Failure to use the regulator board may result in damage to the fan.

[![](../../../pictures/3D_Connectors_illustration-01-01-01_4.svg)](../../../pictures/3D_Connectors_illustration-01-01-01_4.svg)

The colour of the HeaterCore thermistor wire has recently changed from white to blue. If your HeaterCore has a white thermistor cable. Please refer to the diagram below.

[![](../../../pictures/Wiring_Diagram_2.svg)](../../../pictures/Wiring_Diagram_2.svg)

* Attach the Heater and Thermistor extension cables.

## [Upgrade Guide](#upgrade-guide)

[Video](https://www.youtube.com/embed/bNhk2x1rdMg)

* To begin, you need to make sure you have [this part](https://www.prusaprinters.org/prints/151007-prusa-mini-upgrade-v2-e3d-revo-micro) printed in advance:

[![](../../../pictures/Printed_part.svg)](../../../pictures/Printed_part.svg)

* Do not begin disassembling your printer until you have printed this part or you risk being unable to complete the upgrade!
* Move your extruder to roughly the centre of your bed and around 100mm above the build plate before starting the upgrade, this will give you easier access to the extruder.

[![](../../../pictures/Whole_Machine_Unplugged_v2.svg)](../../../pictures/Whole_Machine_Unplugged_v2.svg)

* You should also ensure there is no filament loaded and that the printer is unplugged from the power source before starting.
* You should also place a cloth or piece of fabric over your heat bed to give it some protection in case you drop something onto it.
* Use the 2.5mm hex key to remove the screw holding the part cooling fan in place and then carefully twist the fan upwards as you remove it. This will help ensure you do not strain the wires.
* It is a good idea to keep your screws in a small container while you are working on the printer so that you don't lose them!

[![](../../../pictures/Fan_movement-01-01-01.svg)](../../../pictures/Fan_movement-01-01-01.svg)

* Loosen the upper fitting and remove the Bowden tube from the HotEnd. You can use a wrench to get a better grip on the fitting.

[![](../../../pictures/fixed_brass_olive.svg)](../../../pictures/fixed_brass_olive.svg)

* Remove the screw that holds the cable management arm in place. Remove the arm and set it aside, you will need it later.

[![](../../../pictures/Cable_management_removed.svg)](../../../pictures/Cable_management_removed.svg)

* Remove the screw that connects the pinda arm to the heatsink.

[![](../../../pictures/Heatsink_screw_1_v2.svg)](../../../pictures/Heatsink_screw_1_v2.svg)

* Remove the screw that sits underneath the fan.

[![](../../../pictures/Fan_movement-01-01-01_1.svg)](../../../pictures/Fan_movement-01-01-01_1.svg)

* Remove the screw above the fan which holds the heatsink.
* The whole HotEnd assembly will now be loose, so be careful.

[![](../../../pictures/Heatsink_screw_1.svg)](../../../pictures/Heatsink_screw_1.svg)

* Now with the HotEnd assembly loose, you can remove the final fan screw. You can leave the fan where it is, as we will be reusing it in the next few steps.

[![](../../../pictures/Final_screw_out.svg)](../../../pictures/Final_screw_out.svg)

* Start taking the heater and thermistor out of the cable sleeve and place the Prusa HotEnd on the heatbed for now, we will handle the wiring later.
* You should also cut the cable ties holding the sleeve to the x-axis now.

[![](../../../pictures/Hotend_on_bed_2v.svg)](../../../pictures/Hotend_on_bed_2v.svg)

* If you haven't done so already, thread the screws into the printed part and then back out. At least once for each hole on the part. This will physically create the threads and make the part easier to attach to the carriage. If you are using the square nut version of the STL, you should slot these in now.
* It should be easy to screw them in and out, if you're finding it difficult, the hole is probably too small and your printer may be over extruding.
* Be very careful not to over thread the fan mounting holes as you risk cracking the printed part.

[![](../../../pictures/Thread_the_part.svg)](../../../pictures/Thread_the_part.svg)

* Remove the Revo Micro fan and then thread the Revo Micro into the printed part. You can remove the nozzle and unclip the HeaterCore before you do this if you find it easier.
* You should be able to thread it sufficiently tight with just your fingers. Just make sure it feels secure and not loose/wobbly. A good check is to see whether you can unscrew the nozzle without the heatsink moving.

[![](../../../pictures/Thread_in_the_sink.svg)](../../../pictures/Thread_in_the_sink.svg)

* Position the mount and make sure the HeaterCore wires are orientated through the gap under the fan, like so:

[![](../../../pictures/Cable_routing.svg)](../../../pictures/Cable_routing.svg)

* Once in position, secure the mount to the carriage.

[![](../../../pictures/Install_new_mount.svg)](../../../pictures/Install_new_mount.svg)

* With the Revo Micro secured, now we must reattach the Bowden tube. You can cut the existing tube as shown here, but you may wish to use a fresh piece of PTFE tubing if you have some spare.
* If using a fresh piece you will need to add a brass olive from your Prusa Mini spares bag to one end of the tube. The tube should be around 300mm in length.
* Cut the tube just above the brass olive:

[![](../../../pictures/Trim_bowden_tube.svg)](../../../pictures/Trim_bowden_tube.svg)

* Try to cut into the tube as straight as possible and make sure the tip of the tube is circular and not squashed. Rework it back into shape if needed. You can use a scrap of filament to make sure it isn't squashed. The filament should pass through easily.

[![](../../../pictures/hole_shape_2.png)](../../../pictures/hole_shape_2.png)

* Remove the collet clip and feed the Bowden tube into the top of your Revo Micro. Replace the collet clip once the tube is in place.

[![](../../../pictures/Collet_1.svg)](../../../pictures/Collet_1.svg)

## [Wiring](#wiring)

* Now you just need to swap over the heater and thermistor wires.
* Start by plugging in your extension cables as follows:

[![](../../../pictures/3D_Connectors_illustration-01-01-01_5.svg)](../../../pictures/3D_Connectors_illustration-01-01-01_5.svg)

* The colour of the HeaterCore thermistor wire has recently changed from white to blue. If your HeaterCore has a white thermistor cable. Please refer to the diagram below.

[![](../../../pictures/HotEnd_Wiring_2.svg)](../../../pictures/HotEnd_Wiring_2.svg)

* Remove the screw holding the mainboard housing together and remove the top covers.

[![](../../../pictures/Case.svg)](../../../pictures/Case.svg)

* Remove the old heater and thermistor wires from the sleeve all the way down to the board.
* Then route the new extension cables through the sleeve all the way down to the board.

[![](../../../pictures/REWIRING.svg)](../../../pictures/REWIRING.svg)

* Next you need to swap over the heater and thermistor.
* At this point, you should still have the old heater and thermistor plugged into the board.
* The illustration below shows the location of the terminals but if in doubt please refer to Prusa's documentation.

[![](../../../pictures/Highlighted_ports.svg)](../../../pictures/Highlighted_ports.svg)

* Unplug the HotEnd Heater first. The whole terminal should pull away.
* Unscrew the Heater connections from the terminal using a small flathead screwdriver and replace them with the Revo Heater extension cable (black with red ferrules). Then plug the terminal back into the board.
* Don't worry about mixing up the heater wires, heaters don't have a polarity.
* **Then, unplug the thermistor.** You will need to press on the small tab on the side as you pull to release it. Replace it with the Revo thermistor.
* If using the standard extension cables, the thermistor cable doesn't have the same orientation tab as the original cable. Thermistors do not have a polarity though, so you can plug it in either way around.
* Tidy up any excess cable using cable ties and close the housing.
