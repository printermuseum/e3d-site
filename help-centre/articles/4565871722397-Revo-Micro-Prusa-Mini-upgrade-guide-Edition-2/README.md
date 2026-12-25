<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20250709063749/https://e3d-online.zendesk.com/hc/en-us/articles/4565871722397-Revo-Micro-Prusa-Mini-upgrade-guide-Edition-2 from 2025-07-09. Text and pictures belong to E3D-Online Ltd.

# Revo Micro Prusa Mini upgrade guide (Edition 2) – E3D Help Centre

# [Introduction](#h_01FY753MTQVR9BXGDSAZ1KY45E)

Before upgrading your Prusa Mini with the Revo Micro please read the following [safety cautions](../4555566458269-Revo-Upgrade-Safety-Caution/README.md)

![Front_Cover_new.svg](../../pictures-and-files/4566298438173-Front_Cover_new.svg)

This is a complete upgrade guide suitable for an original Prusa MINI+ and [Revo Micro](../../../products/revo-micro/README.md) or [Revo Prusa Mini Edition](https://e3d-online.com/products/revo-prusa-mini-kit?_pos=1&_sid=e984be53f&_ss=r). Please note, your printer may vary from the one illustrated in this guide, depending on the model and your own upgrade choices.

You should read through the whole guide before attempting the upgrade to ensure you understand exactly what is required to successfully complete it. The upgrade should take approximately 1 hour.

The upgrade has been carefully designed to reuse the existing fixings on your Mini. This means you will not need to buy any additional nuts and bolts to complete it.
No Firmware changes are required for this upgrade.

# [Preparation](#h_01FY74VXQHGV4JZ9W18X75K68Y)

To begin, you need to make sure you have this part printed in advance:

![Printed_part.svg](../../pictures-and-files/4575834891933-Printed_part.svg)

Do not begin disassembling your printer until you have printed this part or you risk being unable to complete the upgrade!

In order to make the upgrade as straightforward as possible, the part is attached by threading directly into the plastic. This is sufficiently strong and it means you will not need any additional fixings. This version is shown in the illustrations and is the default option. Alternatively, if you want a stronger connection, we have also provided a second STL with slots for M3 square nuts. 

**Models available here:**
<https://www.prusaprinters.org/prints/151007-prusa-mini-upgrade-v2-e3d-revo-micro>

Make sure you check the tolerances of the printed part before beginning the upgrade. The M3 screws should easily thread into the plastic and (if you are using them) the square nuts should slide into place. It's also very important that the Revo micro can be screwed into the plastic thread.

**Suggested print settings:**

**![Screenshot_2022-03-16_150448.png](../../pictures-and-files/4576017947805-Screenshot_2022-03-16_150448.png)**

*Recommended materials:**PETG, ABS, ASA, Nylon, PC blends, etc. should all be fine. Avoid PLA!*

*Print with the E3D logo facing up as shown*

*Supports will be required. Presliced Gcode and a support enforcer STL are provided.*

*0.4mm nozzle or smaller, 0.2mm layer height or lower*

*40% infill*

*3 perimeters (walls)*

*5 top/bottom layers*

You may also need to print:

![Printed_part_arm.svg](../../pictures-and-files/4575721501853-Printed_part_arm.svg)

You will need to reuse the cable management arm on your existing Prusa Mini. If you need a replacement or want to reprint it in another colour scheme, you can find the original STL here: 
<https://www.prusaprinters.org/prints/57214-mini-printable-parts/files>

If you have an early release of the Mini, you may find that yours doesn't use the cable management arm or potentially has the older version of the Minda holder. MINI+ superseded the MINI, but the printed parts are reverse-compatible. Just download and print them from the link above. The files are named fan-spacer-clip and minda-holder.

**To undertake this upgrade you will need:**

* 2.5mm hex key
* Flush cutters/cutting pliers
* Adjustable wrench/large pliers
* Utility knife/tube cutter
* Small flathead screwdriver
* A handful of cable ties
* Your 3D printed bracket
* Your existing Prusa Mini
* Revo Micro 24V variation (Please double check your own voltage, all original Prusa Mini's are 24V).
* (Optional) 2 x M3 square nuts

Check out our blog if you are unsure on whether you need a 12 or 24V Revo Micro: 
[https://e3d-online.com/blogs/news/12v-vs-24v](../../../blogs/news/12v-vs-24v/README.md)

Before starting disassembly, you should make sure your Mini is on the latest firmware from Prusa.
Please see: <https://help.prusa3d.com/en/downloads/>

# [Disassembly instructions](#h_01FRJ9221AAT3KC946CHDMNEHP)

Move your extruder to roughly the centre of your bed and around 100mm above the build plate before starting the upgrade, this will give you easier access to the extruder.

![Whole_Machine_Unplugged_v2.svg](../../pictures-and-files/4576103254045-Whole_Machine_Unplugged_v2.svg)

You should also ensure there is no filament loaded and that the printer is unplugged from the power source before starting.

You should also place a cloth or piece of fabric over your heat bed to give it some protection in case you drop something onto it.

1. Use the 2.5mm hex key to remove the screw holding the part cooling fan in place and then carefully twist the fan upwards as you remove it. This will help ensure you do not strain the wires.

It is a good idea to keep your screws in a small container while you are working on the printer so that you don't lose them!
![Fan_movement-01-01-01.svg](../../pictures-and-files/4576125748381-Fan_movement-01-01-01.svg)

2. Loosen the upper fitting and remove the Bowden tube from the HotEnd. You can use a wrench to get a better grip on the fitting.

![fixed_brass_olive.svg](../../pictures-and-files/4576239066269-fixed_brass_olive.svg)

3. Remove the screw that holds the cable management arm in place. Remove the arm and set it aside, you will need it later.

![Cable_management_removed.svg](../../pictures-and-files/4576097128733-Cable_management_removed.svg)

4. Remove the screw that connects the pinda arm to the heatsink.

![Heatsink_screw_1_v2.svg](../../pictures-and-files/4576322723869-Heatsink_screw_1_v2.svg)

5. Remove the screw that sits underneath the fan.

![Fan_movement-01-01-01__1_.svg](../../pictures-and-files/4576308224029-Fan_movement-01-01-01__1_.svg)

6. Remove the screw above the fan which holds the heatsink.

The whole HotEnd assembly will now be loose, so be careful.

![Heatsink_screw_1.svg](../../pictures-and-files/4576308503965-Heatsink_screw_1.svg)

7. Now with the HotEnd assembly loose, you can remove the final fan screw. You can leave the fan where it is, as we will be reusing it in the next few steps.

![Final_screw_out.svg](../../pictures-and-files/4584301212701-Final_screw_out.svg)

8. Start taking the heater and thermistor out of the cable sleeve and place the Prusa HotEnd on the heatbed for now, we will handle the wiring later.
You should also cut the cable ties holding the sleeve to the x-axis now.

![Hotend_on_bed_2v.svg](../../pictures-and-files/4583902868253-Hotend_on_bed_2v.svg)

# [Assembly instructions](#h_01FRNNCBWB0CYY7V8044W34TN2)

9. If you haven't done so already, thread the screws into the printed part and then back out. At least once for each hole on the part. This will physically create the threads and make the part easier to attach to the carriage. If you are using the square nut version of the STL, you should slot these in now.

It should be easy to screw them in and out, if you're finding it difficult, the hole is probably too small and your printer may be over extruding.

Be very careful not to over thread the fan mounting holes as you risk cracking the printed part.

![Thread_the_part.svg](../../pictures-and-files/4583364257437-Thread_the_part.svg)

10. Remove the Revo Micro fan and then thread the Revo Micro into the printed part. You can remove the nozzle and unclip the HeaterCore before you do this if you find it easier.

You should be able to thread it sufficiently tight with just your fingers. Just make sure it feels secure and not loose/wobbly. A good check is to see whether you can unscrew the nozzle without the heatsink moving.

![Thread_in_the_sink.svg](../../pictures-and-files/4583781783325-Thread_in_the_sink.svg)

11. Position the mount and make sure the HeaterCore wires are orientated through the gap under the fan, like so:

![Cable_routing.svg](../../pictures-and-files/4584796915869-Cable_routing.svg)

12. Once in position, secure the mount to the carriage.

![Install_new_mount.svg](../../pictures-and-files/4584568480029-Install_new_mount.svg)

13. With the Revo Micro secured, now we must reattach the Bowden tube. You can cut the existing tube as shown here, but you may wish to use a fresh piece of PTFE tubing if you have some spare.  
If using a fresh piece you will need to add a brass olive from your Prusa Mini spares bag to one end of the tube. The tube should be around 300mm in length.

Cut the tube just above the brass olive:

![Trim_bowden_tube.svg](../../pictures-and-files/4584853250333-Trim_bowden_tube.svg)

Try to cut into the tube as straight as possible and make sure the tip of the tube is circular and not squashed. Rework it back into shape if needed. You can use a scrap of filament to make sure it isn't squashed. The filament should pass through easily.

![hole_shape.png](../../pictures-and-files/4584855074205-hole_shape.png)

14. Remove the collet clip and feed the Bowden tube into the top of your Revo Micro. Replace the collet clip once the tube is in place.

![Collet.svg](../../pictures-and-files/4584951371293-Collet.svg)

# [Wiring](#h_01FYBXTT5SJXE18ENPRR08R3EY)

15. Now you just need to swap over the heater and thermistor wires.
Start by plugging in your extension cables as follows:

![3D_Connectors_illustration-01-01-01.svg](../../pictures-and-files/5959755069085-3D_Connectors_illustration-01-01-01.svg)
The colour of the HeaterCore thermistor wire has recently changed from white to blue. If your HeaterCore has a white thermistor cable. Please refer to the diagram below.

![HotEnd_Wiring.svg](../../pictures-and-files/4584986697117-HotEnd_Wiring.svg)

16. Remove the screw holding the mainboard housing together and remove the top covers.

![Case.svg](../../pictures-and-files/4584969098141-Case.svg)

17. Remove the old heater and thermistor wires from the sleeve all the way down to the board.
Then route the new extension cables through the sleeve all the way down to the board.

![REWIRING.svg](../../pictures-and-files/4585627596189-REWIRING.svg)

18. Next you need to swap over the heater and thermistor.
At this point, you should still have the old heater and thermistor plugged into the board.

The illustration below shows the location of the terminals but if in doubt please refer to Prusa's documentation.

![Highlighted_ports.svg](../../pictures-and-files/4585015143453-Highlighted_ports.svg)

**Unplug the HotEnd Heater first. The whole terminal should pull away.**
Unscrew the Heater connections from the terminal using a small flathead screwdriver and replace them with the Revo Heater extension cable (black with red ferrules). Then plug the terminal back into the board.

Don't worry about mixing up the heater wires, heaters don't have a polarity.

**Then, unplug the thermistor.** You will need to press on the small tab on the side as you pull to release it.  Replace it with the Revo thermistor. 

If using the standard extension cables, the thermistor cable doesn't have the same orientation tab as the original cable. Thermistors do not have a polarity though, so you can plug it in either way around. 

19. Tidy up any excess cable using cable ties and close the housing.

![Case_closed.svg](../../pictures-and-files/4585017249693-Case_closed.svg)

 20. Slide the cable management arm into position over the wiring loom and secure it using an M3x20mm screw. 

Make sure the wiring isn't obstructing the carriage when at max position on the X-axis (180mm).

![Attach_arm.svg](../../pictures-and-files/4585232114461-Attach_arm.svg)

21. Move the Toolhead to the end of the X-axis and make sure there is sufficient length in your wiring loom and bowden tube.

![End_of_arm-01-01.svg](../../pictures-and-files/4585352196253-End_of_arm-01-01.svg)

22. When you have sufficient slack, reattach the wiring loom to the gantry with some cable ties.

![resecure_the_loom2.svg](../../pictures-and-files/4585056913437-resecure_the_loom2.svg)

23. Reposition the fan and secure it with the remaining M3 x 20 screw.

![Fan_movement_end-01.svg](../../pictures-and-files/4585263445277-Fan_movement_end-01.svg)

# [Final Calibration](#h_01FYBY54N72CHK58RT0Y8XXD8W)

24. Plug in and turn on your Prusa Mini. Click on 'Calibration', then go to 'Self test'. 
Please note, when heating up your Revo for the first time, you may notice small amounts of smoke coming from the nozzle. This is just residue burning off and is nothing to worry about.

Wait for the test to finish.

25. If the test is successful, head over to 'Calibration' and click on 'First Layer Calibration'. 
Run through the calibration.

When prompted, make sure you select 'NO' and use the default value (0mm). Your old offset could cause the nozzle to collide with the bed.

You may need to adjust the physical height of the Pinda Probe if you find that the nozzle is still too high when at -2mm on 'adjusted z height'.

If you are struggling to get a consistent first layer. You should rerun your mesh bed levelling in the calibration menu. 

**PID tuning the Mini**

Prusa recommends not to PID tune the Mini [(Source here)](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v4.3.3?fbclid=IwAR0uwd7zfaTo_9jvcuxsJ4-OOIQG44mSbKMbJflCFvCbtFQBcwGW4nsv2-c) and the auto PID tune command that is present on the MK3 is not available. Without custom firmware, you are also unable to save to EEPROM.
If you feel the need to PID tune your Mini you can use [pronterface](../4408957427729-Revo-HotEnd-PID-Tuning-Marlin-Firmware/README.md) and then add your generated PID values to the start G-code of your slicer.

That's it! Your Prusa Mini is now upgraded to Revo.
With the upgrade complete, why not print a fancy holder for your new Revo Nozzles?

<https://www.printables.com/model/159519-prusa-mini-bracket-revo-connect>

![thumbnail_IMG_5379.png](../../pictures-and-files/4767083796637-thumbnail_IMG_5379.png)
