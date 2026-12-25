<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20250709052725/https://e3d-online.zendesk.com/hc/en-us/articles/4410028113169-Revo-Six-Prusa-MK3-MK3S-MK3S-upgrade-guide from 2025-07-09. Text and pictures belong to E3D-Online Ltd.

# Revo Six Prusa (MK3, MK3S, MK3S+) upgrade guide – E3D Help Centre

# [Introduction](#h_01FY4PXZA3HPWYGZM5787B9E8D)

Before upgrading your Prusa i3 with Revo Six please read the following [safety cautions.](../4555566458269-Revo-Upgrade-Safety-Caution/README.md)

This is a complete upgrade guide suitable for an original Prusa MK3, MK3S, and MK3S+. You will also need [Revo Six](../../../products/revo-six/README.md) or [Revo Six MK3 Edition](https://e3d-online.com/products/revo-six-prusa-edition).

You should read through the whole guide before attempting the upgrade to ensure you understand exactly what is required to complete it successfully.

Please note, your printer may vary from the one illustrated in this guide, depending on the model and your own upgrade choices.

**If you have an MK2/2.5 you can still follow this guide but you may want to refer to the Prusa documentation for extruder disassembly as some aspects will vary.**

# [Preparation](#h_01FPJKKGF5HFRS4XX3BM0PTDNN)

Please move your extruder to roughly the centre of your bed and around 100mm above the build plate before starting this upgrade, this will give you easier access to the extruder.

![Unplugv2.svg](../../pictures-and-files/4412295266577.svg)

You should also ensure there is no filament loaded and that the printer is unplugged from the power source.

You should also place a cloth or piece of fabric over your heatbed to give it some protection in case you drop something onto it.

**You will need:**

* 2.5mm Allen Key
* Flush Cutters/Cutting Pliers
* A handful of cable ties
* Razorblade or carpet knife
* Small flathead screwdriver
* Fine tipped Pen
* Prusa MK3/MK3S/MK3S+
* **24V Revo Six or Revo Six MK3 Edition***Double-check your printer before buying 12V or 24V. All MK3 Prusa Printers are 24V as standard.* *Check out our Blog if you are unsure on whether you need a 12 or 24V Revo Six:
  [https://e3d-online.com/blogs/news/12v-vs-24v](../../../blogs/news/12v-vs-24v/README.md)*

# [Assembly](#h_01FNRB3KNGWTFTBTPKPGMGYQC0)

1. Remove the two M3 x 20mm screws holding the part cooling fan in place.

You may find you have the early MK3 style upright fan on your extruder. You should still be able to follow this guide in the same way, although some illustrations may vary from what you have in front of you.

![Screw_out_blower_fan_bolts_v2.svg](../../pictures-and-files/4412236830993.svg)

2. Tuck the fan between the belt and the rod on the X-axis. Make sure you do not stress the fan wires, they are very fragile.

Leaving the fan dangling can damage the wires.

![tuck_fan.svg](../../pictures-and-files/4410767547665.svg)

3. Next, remove the two screws on the right side of the heatsink fan. The top M3 x 14mm and the lower M3 x 20mm. The lower M3 x 20mm screw also holds the fan shroud in place so be sure to remove this too.

![Heatsink_fan.svg](../../pictures-and-files/4411059231121.svg)

4. Remove two M3 x 40mm screws from the front of the extruder body. The one alongside the fan arm can be a little awkward to reach. Carefully remove the front face of the extruder.

![unscrew_housing.svg](../../pictures-and-files/4412316220689.svg)

You should now have the Sink, Heatbreak, Heaterblock, and Nozzle exposed. We still need access to the groove mount to remove it though. Turn your Prusa around, so that you can access the back of the extruder.

5. Remove the two screws closest to the top of the extruder and carefully take off the cover. (M3 x 40mm)

Make sure you support the motor as you remove the screws at the back, to avoid straining the wires and/or dropping it

![Motor_out.svg](../../pictures-and-files/4412302054545.svg)

6. Pull the Motor just far enough out so that you can dislodge your V6.

If you pull the motor out further, make sure you do not leave it hanging by the wires. This can damage the wires.

![V6_Out.svg](../../pictures-and-files/4410967137809.svg)

If the wires are too tight to remove it, you may have to take out your thermistor and/or heater cartridge from the heaterblock first.

7. At this point it also helps to cut the cable ties holding the thermistor and heater on the back of the extruder. This will give you more room to install your Revo Six.

![zip_ties.svg](../../pictures-and-files/4411058586513.svg)

Try not to cut the wires as you may want to reuse your old Heater/Thermistor at some point.

8. Start by removing the fan and shroud from your Revo Six, you won't be needing it on your Prusa.

![Fan_off_revo.svg](../../pictures-and-files/4410973669009.svg)

Your Revo Six is sent fully assembled. If it has partially disassembled in transit, or if you have taken it apart yourself, check out [**this guide**](../4408428411153-Revo-Six-Assembly-Guide/README.md) for how to assemble it.

9. Remove the collect clip from the V6, press down on the collet and slide the PTFE tube out.

![V6-175-AS.svg](../../pictures-and-files/4410991535377.svg)![tube_out.svg](../../pictures-and-files/4410991560465.svg)

10. Now take out the collet clip from the Revo Six and slide in the PTFE tube you just took from the old V6. Make sure it goes in the same orientation as the V6 and press it all the way in. 

![Revo_tube_insert.svg](../../pictures-and-files/4410991576081.svg)

If the PTFE tube is looking bent, melted, burnt, or damaged in any way, it is a good idea to use a fresh piece.

11. Next you will need to trim down the excess PTFE tube. If you want a more detailed step-by-step, please see [this guide](https://help.prusa3d.com/en/guide/how-to-trim-ptfe-tube-original-prusa-printers_22424/) from Prusa.

The tube must be trimmed so that it matches the stick out of your V6.

Measure 10mm from the top of the Revo Six (the aluminium not the collet) and mark it on the tube using a fine-tipped pen. 
Your PTFE stick out may be different if you are using an early MK3, MK2.5 or MK2 Prusa so please double-check before cutting!

![Pen_marking_tube.svg](../../pictures-and-files/4411058650129.svg)

12. Pull out the tube (take out the collet clip first) and trim it to size. Try to cut into the tube as straight as possible.

Make sure the tip of the tube is circular and not squashed. Rework it back into shape if needed.![hole_shape.png](../../pictures-and-files/4411068389137.png)

13. Finally, create a new conical entrance on the trimmed end of the tube, it is easiest to do this with a 3.5mm - 4mm drill bit but it can also be done with a knife.

![tube_ends.svg](../../pictures-and-files/4410979818129.svg)

Make sure there are no PTFE shavings left behind inside the tube, as this could lead to a blockage.

14. Put the tube back all the way back into the Revo Six for the final time, making sure the collet clip is in place.

![Revo_tube_insert_finished.svg](../../pictures-and-files/4411047010705.svg)

15. Place your Revo Six into the groove mount, in place of your V6. ![Revo_insert.svg](../../pictures-and-files/4411060882577.svg)

16. Check that the PTFE tube is not touching the extruder gears. If it is, remove and trim down slightly.
You will have to create the conical entrance again if you trim it down.

![gears_and_tube.svg](../../pictures-and-files/4411076654097.svg)

17. Make sure the wires are coming out the back of the extruder, leave them like this for now, you will secure them later.

![route_cables_out_the_back.svg](../../pictures-and-files/4411048705425.svg)

18. Carefully reposition the motor piece of the assembly and slide two M3 x 40mm screws through the back of the extruder. Tighten these fully.

![Motor_back_in.svg](../../pictures-and-files/4412311807249.svg)

Don't panic if you don't know which screw is which, simply measure the length from the underside of the cap to the tip and refer to the dimensions listed in the steps.

A M3 x 40mm would be measured from the base of the cap to the end like this:![Screw_Length_diagram.svg](../../pictures-and-files/4411040432657.svg)

19. Use the remaining M3 x 40mm screws to reattach the front of the extruder which covers the HotEnd.

![front_face_back_on.svg](../../pictures-and-files/4412312033681.svg)

20. Re-secure the fan shroud and heatsink fan next, the top screw should be the M3 x 14 and the bottom an M3 x 20.

![Heatsink_fan_and_shroud_in.svg](../../pictures-and-files/4411067994513.svg)

21. You should have two M3 x 20mm screws left. Use these to reattach the part cooling fan.

![Screw_in_blower_fan_bolts_v2.svg](../../pictures-and-files/4412212610449.svg)

# [Wiring](#h_01FNRB4E6TAG5N0F84T266CAVE)

With assembly finished, you must now rewire the heater and thermistor.

If you have an original heater and thermistor, you will need to open up the mainboard case to replace them.

22. First, unscrew the M3 x 40mm bolt from the side of the case, you shouldn't need to unscrew it far and it will allow you to open up the housing door.

![Door_open.svg](../../pictures-and-files/4411140586257.svg)

23. Also unscrew the two M3 x 10mm bolts clamping the wiring sleeve in place at the top of the case.

![Cable_clamp.svg](../../pictures-and-files/4411268142993.svg)

24. Look inside the case and identify where the thermistor and heater wires are plugged in. They may be obscured by wiring and it is likely you will need to cut some cable ties to release them.

Cut and remove these cable ties but be extremely careful not to cut any wires.

![HeaterThermistor_Labels.svg](../../pictures-and-files/4411153432721.svg)

Diagrams show the expected configuration for the stock Einsy Rambo board that Prusa MK3 printers use. 

25. If you have not done so already, carefully remove just the V6 thermistor and heater wires from the sleeve. Try to leave the rest of the wires inside the loom as you do this. You shouldn't need to cut any more cable ties at the extruder end of the loom.

26. Unplug the heater wire at the board, the ends of the wire are held in place but you can carefully pull off the whole terminal.

![Heater_taken_out-01.svg](../../pictures-and-files/4411160594321.svg)

27. The thermistor wire should also be unplugged from the board.
You will need to press on the small tab on the side as you pull to release it.

![thermistor_location.svg](../../pictures-and-files/4411267879185.svg)

If your view is obscured by the screen's ribbon cables, you can unplug these to give you more room to work in. Do not mix the ribbon cables up though, they need to be the correct way around. ![screen_cables.svg](../../pictures-and-files/4411160758161.svg)

28. Locate your Thermistor and Heater extension cables and plug them into the Revo Six heater and thermistor using the diagram. Red striped white cable is the Heater. Blue cable is the Thermistor.

![3D_Connectors_illustration-01-01-01.svg](https://e3d-online.zendesk.com/hc/article_attachments/5960347998109)The colour of the HeaterCore thermistor wire has recently changed from white to blue. If your HeaterCore has a white thermistor cable. Please refer to the diagram below.

![HotEnd_Wiring.svg](../../pictures-and-files/4411258298769.svg)

29. Feed the new extension cables into the wire sleeve and then re-clamp the sleeve in place using the two M3 x 20mm screws.

This is sometimes a little fiddly, try to pull the sleeve tight around the cables so that it will fit between the clamps.

![Clamp_back_on.svg](../../pictures-and-files/4411258122385.svg)

30. Unscrew the V6 heater connections from the terminal using a small flathead screwdriver and replace them with the Revo Six heater extension cable (black with red ferrules). Then plug the terminal back into the board.

Heaters also do not have polarity so it doesn't matter which way around the cables go into the terminal.

![Heater_taken_out-01-01-01.svg](../../pictures-and-files/4411257490577.svg)

31. Plug your thermistor extension cable (white with light blue streaks) into the board from where you have just removed the original.

The thermistor extension cable doesn't have the same locking tab as the original cable. Thermistors do not have a polarity though, so you can plug it in either way around. 

![Thermistor_in-01.svg](../../pictures-and-files/4411257706001.svg)

You should tidy up the excess cable using cable ties. It is important that you don't leave the cables tangled/messy as this can lead to loose connections and even a fire hazard. 

32. Also use cable ties to secure the loose thermistor and heater cables to the back of the extruder, remembering to trim off the excess cable tie.

![zip_ties.svg](../../pictures-and-files/4410953931281.svg)

33. Close the housing door and secure it with the M3 x 40mm screw.

![close_housing.svg](../../pictures-and-files/4411275911953.svg)

34. Now you have all the hardware side of upgrade completed, congratulations!. However, before you start attempting to print it's important to make sure you are using the most up to date firmware available. Since 3.11 a new thermal model has been implemented to increase the accuracy of the fault detection. Due to the improved responsiveness of the temperature sensor and the decreased heatup times of the ceramic heater, the standard Prusa V6 firmware is incompatible with the Revo upgrade. Fear not as there is a revo version that can be found in the official prusa GitHub: <https://github.com/prusa3d/Prusa-Firmware/releases>

![select the revo fimrware.jpg](../../pictures-and-files/13129893231133.jpg)

35. Unzip the file you need to select 1 of the 4 options here. They are labelled to make your life easier:

MK3 40W version,
MK3S/MK3S+ 40W version

MK3 60W version 
MK3S/MK3S+ 60W version 

If you purchased the Revo Prusa MK3 kit then you will have the standard 40W version. The 60W version is the Revo High Flow Hotside. You'll need to check which MK3 variant you have on the back of your printer.

![MicrosoftTeams-image (2).jpg](../../pictures-and-files/13132399651485.jpg)

![choose the correct revo version for your setup.jpg](../../pictures-and-files/13129893239965.jpg)
36 Insert a USB type B cable into your Printer and connect via USB to your computer.

![Inset USB type B cable.svg](../../pictures-and-files/13132399652637.svg)
37. Open up prusa slicer and select configuration, then flash Printer firmware.

![configuration flash firmware.jpg](../../pictures-and-files/13132399654557.jpg)
38. Select the correct firmware version for your printer and make sure you can see the printer show up in the serial port - then hit flash.

39. If all has gone well you should now see **Prusa i3 MK3-R** or **MK3S-R** or **Prusa MK3-RHF60** or **PRUSAMK3S-RHF60**

40. Follow the on screen wizard to run the thermal model calibration and PID calibration

If you plan to print mostly PLA, PID tuning at 200°C should give you good results. However, if you plan to print at a wide range of temperatures, say between 200 and 280 degrees, you might want to PID tune at 240°C to limit potential inaccuracy.

Revo Six should be an identical height to the V6 that was previously installed. However, it is a good idea to recalibrate Z because even as little as 0.2mm of variation could cause the nozzle to scrape the bed.

4. Load some filament into the machine as you normally would.

5. Go to Calibration > First layer calibration.

6. Click 'Start from Zero'.

7. Adjust the Z value until you have a perfect first layer.

You have successfully upgraded your Prusa to Revo!
