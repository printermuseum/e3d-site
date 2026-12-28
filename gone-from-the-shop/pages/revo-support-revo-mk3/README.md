<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20250425211748/https://e3d-online.com/pages/revo-support-revo-mk3 from 2025-04-25. Text and pictures belong to E3D-Online Ltd.

# Revo Support: Revo MK3 – E3D

Revo Six Upgrade Guide

## Table of Contents

* [Summary](#summary)
* [Volumes & Dimensions](#volumes-dimensions)
* [Upgrade Guide](#upgrade-guide)

## [Summary](#summary)

* Mass: ~53g
* Fan Voltage: 12V or 24V
* Filament Diameter: 1.75mm
* Drop-in upgrade for Prusa MK2 and MK3 Variants

## [Volumes & Dimensions](#volumes-dimensions)

![](../../../pictures/select_the_revo_fimrware.jpg)

* Unzip the file you need to select 1 of the 4 options here. They are labelled to make your life easier:
  + MK3 40W version,
    MK3S/MK3S+ 40W version
  + MK3 60W version
    MK3S/MK3S+ 60W version
* If you purchased the Revo Prusa MK3 kit then you will have the standard 40W version. The 60W version is the Revo High Flow Hotside. You'll need to check which MK3 variant you have on the back of your printer.

![](../../../pictures/MicrosoftTeams-image_2_1.jpg)

![](../../../pictures/choose_the_correct_revo_version_for_your_setup_1.jpg)

* Insert a USB type B cable into your Printer and connect via USB to your computer.

![](../../../pictures/Inset_USB_type_B_cable_1.svg)

* Open PrusaSlicer and select Configuration > Flash Printer Firmware.

![](../../../pictures/configuration_flash_firmware_8f5de73b-f36f-4487-a7ba-8e69eb638ed7.jpg)

* Select the correct firmware version for your printer and make sure you can see the printer show up in the serial port - then hit flash.
* If all has gone well you should now see **Prusa i3 MK3-R** or **MK3S-R** or **Prusa MK3-RHF60** or **PRUSAMK3S-RHF60**
* Follow the on screen wizard to run the thermal model calibration and PID calibration
* If you plan to print mostly PLA, PID tuning at 200°C should give you good results. However, if you plan to print at a wide range of temperatures, say between 200 and 280 degrees, you might want to PID tune at 240°C to limit potential inaccuracy.

### [Final Steps](#final-steps)

* Recalibrate the Z-axis to ensure proper first-layer adhesion.
* Go to Calibration > First layer calibration.
* Click 'Start from Zero' and adjust the Z value.
* Once completed, load filament and begin printing!

Congratulations! You have successfully upgraded your Prusa to Revo!

/s/files/1/0259/1948/8059/files/Dimensions\_1\_2de3a656-f7db-415f-b9ef-696f4d0affd4.svg?v=1740587504" onclick="window.open(this.src, '\_blank')">

![](../../../pictures/Mounting_Guidance_1_1.svg)

## [Upgrade Guide](#upgrade-guide)

[Video](https://www.youtube.com/embed/htcarBS84CM)

* Please move your extruder to roughly the centre of your bed and around 100mm above the build plate before starting this upgrade, this will give you easier access to the extruder.

![](../../../pictures/Unplugv2_2a73302f-b1d7-469d-ac54-3f669afe7cbc.svg)

* You should also ensure there is no filament loaded and that the printer is unplugged from the power source.
* You should also place a cloth or piece of fabric over your heatbed to give it some protection in case you drop something onto it.

You will need:

* 2.5mm Allen Key
* Flush Cutters/Cutting Pliers
* A handful of cable ties
* Razorblade or carpet knife
* Small flathead screwdriver
* Fine tipped Pen
* Prusa MK3/MK3S/MK3S+
* **24V Revo Six or Revo Six MK3 Edition**
* *Double-check your printer before buying 12V or 24V. All MK3 Prusa Printers are 24V as standard.*
* *Check out our Blog if you are unsure on whether you need a 12 or 24V Revo Six:* [12V vs 24V Blog](../../../blogs/news/12v-vs-24v/README.md)

### [Start](#start)

* Remove the two M3 x 20mm screws holding the part cooling fan in place.
* You may find you have the early MK3 style upright fan on your extruder. You should still be able to follow this guide in the same way, although some illustrations may vary from what you have in front of you.

![](../../../pictures/Screw_out_blower_fan_bolts_v2_fad512ae-acd0-4ee2-8320-d580156f092e.svg)

* Tuck the fan between the belt and the rod on the X-axis. Make sure you do not stress the fan wires, they are very fragile.
* Leaving the fan dangling can damage the wires.

![](../../../pictures/tuck_fan_16323797-b571-4517-8778-2ae4d0eb23e3.svg)

* Next, remove the two screws on the right side of the heatsink fan. The top M3 x 14mm and the lower M3 x 20mm. The lower M3 x 20mm screw also holds the fan shroud in place so be sure to remove this too.

![](../../../pictures/Heatsink_fan_1.svg)

* Remove two M3 x 40mm screws from the front of the extruder body. The one alongside the fan arm can be a little awkward to reach. Carefully remove the front face of the extruder.

![](../../../pictures/unscrew_housing_1.svg)

* You should now have the Sink, Heatbreak, Heaterblock, and Nozzle exposed. We still need access to the groove mount to remove it though. Turn your Prusa around, so that you can access the back of the extruder.
* Remove the two screws closest to the top of the extruder and carefully take off the cover. (M3 x 40mm)
* Make sure you support the motor as you remove the screws at the back, to avoid straining the wires and/or dropping it.

![](../../../pictures/Motor_out_1.svg)

* Pull the Motor just far enough out so that you can dislodge your V6.
* If you pull the motor out further, make sure you do not leave it hanging by the wires. This can damage the wires.

![](../../../pictures/V6_Out_1.svg)

* If the wires are too tight to remove it, you may have to take out your thermistor and/or heater cartridge from the heaterblock first.
* At this point it also helps to cut the cable ties holding the thermistor and heater on the back of the extruder. This will give you more room to install your Revo Six.![](../../../pictures/zip_ties_2.svg)
* Try not to cut the wires as you may want to reuse your old Heater/Thermistor at some point.
* Start by removing the fan and shroud from your Revo Six, you won't be needing it on your Prusa.

![](../../../pictures/Fan_off_revo_1.svg)

* Your Revo Six is sent fully assembled. If it has partially disassembled in transit, or if you have taken it apart yourself, check out [**this guide**](../../../help-centre/articles/4408428411153-Revo-Six-Assembly-Guide/README.md) for how to assemble it.
* Remove the collect clip from the V6, press down on the collet and slide the PTFE tube out.

![](../../../pictures/V6-175-AS_1_44e022ed-6398-4751-852a-6ca7bfd79d0d.svg)

![](../../../pictures/tube_out_1.svg)

* Now take out the collet clip from the Revo Six and slide in the PTFE tube you just took from the old V6.
* Make sure it goes in the same orientation as the V6 and press it all the way in.

![](../../../pictures/Revo_tube_insert_1.svg)

* If the PTFE tube is looking bent, melted, burnt, or damaged in any way, it is a good idea to use a fresh piece.
* Next you will need to trim down the excess PTFE tube. If you want a more detailed step-by-step, please see [this guide](https://help.prusa3d.com/en/guide/how-to-trim-ptfe-tube-original-prusa-printers_22424/) from Prusa.
* The tube must be trimmed so that it matches the stick out of your V6.
* Measure 10mm from the top of the Revo Six (the aluminium not the collet) and mark it on the tube using a fine-tipped pen.
* Your PTFE stick out may be different if you are using an early MK3, MK2.5 or MK2 Prusa so please double-check before cutting!

![](../../../pictures/Pen_marking_tube_1.svg)

* Pull out the tube (take out the collet clip first) and trim it to size. Try to cut into the tube as straight as possible.
* Make sure the tip of the tube is circular and not squashed. Rework it back into shape if needed.

![](../../../pictures/hole_shape_1.png)

* Finally, create a new conical entrance on the trimmed end of the tube, it is easiest to do this with a 3.5mm - 4mm drill bit but it can also be done with a knife.

![](../../../pictures/tube_ends_2.svg)

* Make sure there are no PTFE shavings left behind inside the tube, as this could lead to a blockage.
* Put the tube back all the way back into the Revo Six for the final time, making sure the collet clip is in place.

![](../../../pictures/Revo_tube_insert_finished_1.svg)

* Place your Revo Six into the groove mount, in place of your V6.

![](../../../pictures/Revo_insert_1.svg)

* Check that the PTFE tube is not touching the extruder gears. If it is, remove and trim down slightly.
* You will have to create the conical entrance again if you trim it down.

![](../../../pictures/gears_and_tube_1.svg)

* Make sure the wires are coming out the back of the extruder, leave them like this for now, you will secure them later.

![](../../../pictures/route_cables_out_the_back_1.svg)

* Carefully reposition the motor piece of the assembly and slide two M3 x 40mm screws through the back of the extruder. Tighten these fully.

![](../../../pictures/Motor_back_in_1.svg)

* Don't panic if you don't know which screw is which, simply measure the length from the underside of the cap to the tip and refer to the dimensions listed in the steps.
* A M3 x 40mm would be measured from the base of the cap to the end like this:

![](../../../pictures/Screw_Length_diagram_1.svg)

* Use the remaining M3 x 40mm screws to reattach the front of the extruder which covers the HotEnd.

![](../../../pictures/front_face_back_on_1.svg)

* Re-secure the fan shroud and heatsink fan next, the top screw should be the M3 x 14 and the bottom an M3 x 20.

![](../../../pictures/Heatsink_fan_and_shroud_in_1.svg)

* You should have two M3 x 20mm screws left. Use these to reattach the part cooling fan.

![](../../../pictures/Screw_in_blower_fan_bolts_v2_1.svg)

### [Wiring](#wiring)

* With assembly finished, you must now rewire the heater and thermistor.
* If you have an original heater and thermistor, you will need to open up the mainboard case to replace them.
* First, unscrew the M3 x 40mm bolt from the side of the case to open up the housing door.

![](../../../pictures/Door_open_16b666eb-8555-4026-ac6e-4ea238e3d132.svg)

* Also unscrew the two M3 x 10mm bolts clamping the wiring sleeve in place at the top of the case.

![](../../../pictures/Cable_clamp_882b9d14-4ef5-44dc-9dfb-6efb9c0fe87f.svg)

* Look inside the case and identify where the thermistor and heater wires are plugged in. They may be obscured by wiring and it is likely you will need to cut some cable ties to release them.
* Cut and remove these cable ties but be extremely careful not to cut any wires.

![](../../../pictures/HeaterThermistor_Labels_1.svg)

Diagrams show the expected configuration for the stock Einsy Rambo board that Prusa MK3 printers use.

* If you have not done so already, carefully remove just the V6 thermistor and heater wires from the sleeve. Try to leave the rest of the wires inside the loom as you do this. You shouldn't need to cut any more cable ties at the extruder end of the loom.
* Unplug the heater wire at the board, the ends of the wire are held in place but you can carefully pull off the whole terminal.

![](../../../pictures/Heater_taken_out-01_1.svg)

* The thermistor wire should also be unplugged from the board.
* You will need to press on the small tab on the side as you pull to release it.

![](../../../pictures/thermistor_location_1.svg)

* If your view is obscured by the screen's ribbon cables, you can unplug these to give you more room to work in. Do not mix the ribbon cables up though, they need to be the correct way around.

![](../../../pictures/screen_cables_1.svg)

* Locate your Thermistor and Heater extension cables and plug them into the Revo Six heater and thermistor using the diagram. Red striped white cable is the Heater. Blue cable is the Thermistor.

![](../../../pictures/3D_Connectors_illustration-01-01-01_3.svg)

The colour of the HeaterCore thermistor wire has recently changed from white to blue. If your HeaterCore has a white thermistor cable. Please refer to the diagram below.

![](../../../pictures/HotEnd_Wiring_1.svg)

* Feed the new extension cables into the wire sleeve and then re-clamp the sleeve in place using the two M3 x 20mm screws.
* This is sometimes a little fiddly, try to pull the sleeve tight around the cables so that it will fit between the clamps.

![](../../../pictures/Clamp_back_on_1.svg)

* Unscrew the V6 heater connections from the terminal using a small flathead screwdriver and replace them with the Revo Six heater extension cable (black with red ferrules). Then plug the terminal back into the board.
* Heaters also do not have polarity so it doesn't matter which way around the cables go into the terminal.

![](../../../pictures/Heater_taken_out-01-01-01_1.svg)

* Plug your thermistor extension cable (white with light blue streaks) into the board from where you have just removed the original.
* The thermistor extension cable doesn't have the same locking tab as the original cable. Thermistors do not have a polarity though, so you can plug it in either way around.

![](../../../pictures/Thermistor_in-01_1.svg)

* You should tidy up the excess cable using cable ties. It is important that you don't leave the cables tangled/messy as this can lead to loose connections and even a fire hazard.
* Also use cable ties to secure the loose thermistor and heater cables to the back of the extruder, remembering to trim off the excess cable tie.

![](../../../pictures/zip_ties_3.svg)

* Close the housing door and secure it with the M3 x 40mm screw.

![](../../../pictures/close_housing_1.svg)

### [Firmware Update](#firmware-update)

* Now you have all the hardware side of the upgrade completed, congratulations!
* Before you start printing, ensure you are using the most up-to-date firmware available.
* Since firmware 3.11, a new thermal model has been implemented to increase accuracy.
* The standard Prusa V6 firmware is incompatible with the Revo upgrade. Download the correct firmware from: [Prusa Firmware Releases](https://github.com/prusa3d/Prusa-Firmware/releases)

![](https://cdn.shopify.com)
