<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20250917053907/https://e3d-online.zendesk.com/hc/en-us/articles/4411862831761-Revo-Micro-Ender-3-CR10-upgrade-guide from 2025-09-17. Text and pictures belong to E3D-Online Ltd.

# Revo Micro Ender 3/CR10 upgrade guide – E3D Help Centre

This guide predates Revo CR. You should now consider using Revo CR instead of Revo Micro as it is a drop-in replacement! [You can find the Revo CR guide here](../4420811690013-Revo-CR-for-Creality-printers-upgrade-guide/README.md).
![01_MAIN_ASM_Ender_3_Pro.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413958531089/01_MAIN_ASM_Ender_3_Pro.svg)

Before upgrading, please read the following [safety cautions.](../4555566458269-Revo-Upgrade-Safety-Caution/README.md)

# [Preparation](#h_01FPJKMDH89X7AT2CV05E70229)

This is a complete upgrade guide suitable for many of the Ender 3 and CR10 machines.
This guide will show the installation on a standard Ender 3 Pro (with no mods) although the process will be very similar/identical for any of the machines listed below.

You should read through the whole guide before attempting the upgrade to ensure you understand exactly what is required to successfully complete it.

This guide is suitable for the following machines as they all use the same mounting plate:

* Ender 3
* Ender 3s
* Ender 3 Pro
* CR10
* CR10S
* CR10 S4
* CR10 S5
* CR10 Mini

It can also be made to work with an Ender 3 V2 by using an adapted fan shroud. You can find this [here](https://www.prusaprinters.org/prints/129087-ender-3-v2-revo-micro-fan-shroud/files).
There is also a remix for the Ender 2 Pro [here](https://www.prusaprinters.org/prints/136975-creality-ender-2-pro-with-e3d-revo-micro-draft).

**The compatible mounting plate:**

![just_the_plate.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413410134417/just_the_plate.svg)

The upgrade has been carefully designed to reuse the existing fixings on your machine. This means you will not need to buy any additional nuts and bolts to complete it.

If you have a modified Creality machine, you should still be able to follow most of this guide. Some of the earlier disassembly steps will differ though.

If you have a Creality Ender 3 with upgraded cooling/a new fan duct, the way you disassemble the HotEnd assembly will be different from the way shown in this guide. You would still be able to follow the same assembly process once disassembled though!

To start this upgrade, you will need to have 2 parts printed in advance:

**Do not begin disassembling your printer until you have printed these parts or you risk being unable to complete the upgrade.**

**A 3D Printed bracket for mounting your Revo Micro:**

![Just_the_mount.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413416495121/Just_the_mount.svg)

All files are available here:
<https://www.prusaprinters.org/prints/121081-ender-3cr10-revo-micro-upgrade>

*Recommended materials:* *PETG, ABS, ASA, Nylon, PC blends, etc. are all fine. Avoid PLA!*

*40% infill*

*Print with the 'E3D' logo face down on the bed*

*No support material*

*4 Perimeters (Walls)*

*5 Top/Bottom Layers*

**A 3D Printed fan duct for part cooling your Revo Micro:**

**![Just_the_fan_duct.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413402569105/Just_the_fan_duct.svg)**

All files are also available here:
<https://www.prusaprinters.org/prints/121081-ender-3cr10-revo-micro-upgrade>

*Recommended materials:* *ABS, ASA, Nylon, PC Blends. You should NOT use PLA.
Higher Temp resistance than PETG is preferable, but not essential.*

*40% infill*

*No support material: Tree Supports are pre-added to the STL. Simply snap these off once printed!
A clean model is also provided if you want to add your own supports.*

*4 Perimeters (Walls)*

*5 Top/Bottom Layers*

**To undertake this upgrade you will need:**

* 2.0mm and 1.5mm Hex Keys
* Flush Cutters/Cutting Pliers
* A handful of cable ties
* Your 3D Printed Bracket
* Your 3D Printed Fan Shroud
* A compatible Creality Machine
* M2 x 8mm (holding existing blower fan) x1
* M3 x 10mm Pan head (holding existing Heatsink fan) x2
* M3 x 6mm Pan head (holding existing housing) x2
* Revo Micro. Pay attention to your voltage. You need to identify if you have a 12 or 24V machine and buy the corresponding Revo Micro.

**Check out our Blog if you are unsure on whether you need a 12 or 24V Revo Micro:**
[https://e3d-online.com/blogs/news/12v-vs-24v](../../../blogs/news/12v-vs-24v/README.md)

# [General Disassembly Instructions](#h_01FPJKMN6R8THQ9WCN129GBZES)

As mentioned at the start, this guide will show the installation on an Ender 3 Pro. However, you should still be able to follow along if you have one of the compatible machines that were listed at the start, as these all use the same x-axis carriage.

1. Start by cutting any cable ties that you have got securing the wires as they enter your HotEnd.

![Cut_cable_ties.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413038426001/Cut_cable_ties.svg)

2. Remove part cooling fan and duct.

Keep the fixings somewhere safe as you will be reusing some of them for the upgrade.

![Blower_fan_off.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413053860113/Blower_fan_off.svg)

3. If you plan to reuse this part cooling fan, you should remove the fan duct from it now.

![Fan_Duct_out.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413036198417/Fan_Duct_out.svg)

4. Remove the HotEnd cover if you have one on your machine.

The Heatsink fan will still be attached so be careful not to pull on the wires as you remove it.

![Casing_off.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413370606481/Casing_off.svg)

5. Remove PTFE Tube from the top of the Creality HotEnd.
Push down on the collet while you pull up on the tube to release it

![Remove_tube_from_hotend.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413417306385/Remove_tube_from_hotend.svg)

6. Remove the Creality HotEnd. The heater and thermistor should still be connected at this point. Re-wiring will be handled later.

![HotEnd_Creality_removal-01-01.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413055443601/HotEnd_Creality_removal-01-01.svg)

7. You should now have the empty carriage left over. 
It's fine for all the wiring to still be connected at this stage. We will swap this over later once the Revo Micro has been mounted.

![Empty_Carriage-01.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413118237585/Empty_Carriage-01.svg)

For now, just rest the whole wiring loom on your print bed. We will come back to this later.

![Wiring_on_Bed.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413110005905/Wiring_on_Bed.svg)

# [Revo Micro Assembly](#h_01FPJKMXKJ8XR9YBQTQ3ZG7WER)

1. Attach the printed Mount part to the X-carriage. 
Use the two M3 x 6 screws that were previously holding the casing in place.

![Revo_Mount_on.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413288908305/Revo_Mount_on.svg)

2. Attach your chosen fan shroud.
Use two of the M3 x 10 screws that were previously holding the casing in place.

![Fan_Shroud_On.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413275331729/Fan_Shroud_On.svg)

3. Remove the Nozzle from your Revo Micro

![Nozzle_OUT.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413278019601/Nozzle_OUT.svg)

4. Unscrew the M12 Nut from your Revo Micro, we won't be needing it for this install. Hang on to it though in case you decide to update your mount at some point in the future!

![Top_Nut.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413278146961/Top_Nut.svg)

5. Remove the Fan and Shroud from the Revo Micro Sink

![Fan_off.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413299096721/Fan_off.svg)

6. Remove the HeaterCore from the sink, carefully pry it off the spring.

![Heatercore_off-01.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413277942161/Heatercore_off-01.svg)

7. Screw the Revo Micro sink into the mount using your fingers.

You should be able to create a strong enough fixing just by tightening the sink into the printed part. 

![Screw_in_Sink.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413272709777/Screw_in_Sink.svg)

8. Re-attach the HeaterCore

![HeaterCore_back_on.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413284693393/HeaterCore_back_on.svg)

[Video](https://www.youtube.com/embed/jQRYMIz-Fww)

9. Screw the Revo Nozzle into the assembly.

![Nozzle_In.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413283487761/Nozzle_In.svg)

10. Attach the fan shroud to the heatsink ensuring the fan is clipped in.

![fan_on.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413355397009/fan_on.svg)

11. Connect the Bowden tubing to the top of the Revo Micro.

You will need to remove the collet clip, press the tubing in, and then put the clip back.

![tube_in.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413297169809/tube_in.svg)

# [Wiring](#h_01FPJKP34A7E1M3XC44K8WKAR4)

1. Start by unwinding the rest of the wiring sleeve to expose the loose wires for the heater, thermistor, and two fans.

![Wiring_loom_stripped_back-01.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413313930257/Wiring_loom_stripped_back-01.svg)

2. Take the blower fan and slot it into the fan shroud. You will need to slot it in at an angle.

Make sure you run the cable over the X-axis and not under it. 

![Slide_in_Fan_corrected-01.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413390267153/Slide_in_Fan_corrected-01.svg)

The fan shroud is designed to be a tight fit to the Blower fan. If your fan feels loose though, you can use an M2x8 screw to help secure it as shown below.

![Fan_screw.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413390490641/Fan_screw.svg)

3. Connect the Heater and Thermistor extension cables using this diagram.

![HotEnd_Wiring.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413406185489/HotEnd_Wiring.svg)

4. Connect the 5V regulator to the heatsink fan.

Make sure you pay attention to the wire colours. Red to red, black to black. Fans have polarity so it's important not to get this wrong!

The Revo Micro fan is 5V, do not attempt to connect the fan to a 12V or 24V input without the regulator board or it will get damaged.

![Revo_Micro_Fan_Wiring.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413399736977/Revo_Micro_Fan_Wiring.svg)

5. Next you will need to unplug the old heater, thermistor, and heatsink fan wires from your mainboard. Replace them with the new heater, thermistor, and heatsink wires.

It is essential that you plug in the fan the correct way around. It has polarity and may be damaged if plugged in the wrong way around.

Polarity on the heater and thermistor doesn't matter.

The location of the heater, thermistor, and fan will vary depending on your mainboard. If in doubt, you can follow the wires from your old HotEnd to see where they plugin.

6. You should now re-wrap the wires, starting at the exit to your mainboard housing, going all the way back to your HotEnd.

![Wiring_Loom.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413400527249/Wiring_Loom.svg)

7. You can use cable ties to help secure the wires and to keep the bowden tube and wiring loom together.

![Cable_Ties.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413401364753/Cable_Ties.svg)

# [Firmware](#h_01FPJKPCN4GNJKTWBT64BW02MF)

**Thermistor Parameters**

You will need to update your thermistor from the stock Creality thermistor.
Follow the firmware guide that corresponds to your board. They are linked at the end of this guide.

**Maximum Temperature:**

The maximum temperature of your printer is likely to be limited to 240 degrees if you have a stock Creality board. This is because the PTFE tubing in your old HotEnd would begin to degrade above 240 degrees.

If you wish to use your Revo Micro above 240 degrees, you will need to change the maximum temperature to 285 degrees in your firmware.

**Offsets:**

Ideally, we would aim to have the nozzle in exactly the same place before and after the upgrade so that there are no changes to offsets needed in the firmware.
The nozzle is in the same place in X and Z, but has moved by 4.75mm in the Y direction (the direction that the bed moves in) This offset in Y was unavoidable due to the difference in shape between the stock Creality and Revo Micro heatsinks.

You may choose to sacrifice 4.75mm in the Y direction and not bother changing the offsets.
If you do want full use of your build volume in Y though, you will need to account for it in your firmware or slicer.

If you have a stock (unmodified) mainboard and don't wish to upgrade to a newer board, there is a guide for modifying firmware [here](../360014819297-Hemera-Ender-3-Firmware-Modification-Edition-1/README.md).
We also have more specific guides for RepRap and Marlin 2.0 [here](https://e3d-online.zendesk.com/hc/en-us/categories/4406621742993-Revo-Micro) if you have an upgraded mainboard.

**Before attempting your first print, you should [PID Tune](https://e3d-online.zendesk.com/hc/en-us/sections/4408487174673-Revo-Micro-Calibration-Guides) your new HotEnd for best results.**

Please note, when heating up your Revo for the first time, you may notice small amounts of smoke coming from the nozzle. This is just residue burning off and is nothing to worry about.
