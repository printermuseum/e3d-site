<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20260108005500/https://e3d-online.zendesk.com/hc/en-us/articles/4404469429521-Hemera-CR10-Series-Ender-3-Series-Upgrade-Guide-Edition-2 from 2026-01-08. Text and pictures belong to E3D-Online Ltd.

# Hemera CR10 Series & Ender 3 Series Upgrade Guide (Edition 2) – E3D Help Centre

![Overview-01.svg](../../pictures-and-files/4404468748945-Overview-01.svg)

# [Safety Caution](#h_01F26A99YX2ATCB6TR7VFJPXMR)

* Be aware of your electronics. Don't work on your printer while it is plugged in or turned on.
* Be aware when you heat your new HotEnd not to burn yourself on the heater block nozzle or heater cartridge.
* The standard Hemera can print up to 285°C, do not exceed these temperatures unless you have replaced the relevant components. Please see the [V6 Max Temperature Rating Guide](../360016227698-V6-Maximum-Temp-Upgrade-Path/README.md) for more information.
* The firmware modification is not optional. It is a mandatory step. For more information, please see [V6 Firmware Guides](../../sections/360004772137-V6-Firmware-Guides/README.md).
* Make sure you have ordered and received the correct voltage heater and fan to match your printer's power supply. All of our current heater cartridges should have the voltage and wattage laser engraved on the cartridge.
* Connecting 12v parts to a 24v power supply can result in overheating, component damage, or fire. If you are unsure double check the rating on your power supply.
* Your HotEnd and your printer are your responsibility. We cannot be held responsible for damages caused by the use, misuse or abuse of our products.

# [Printed Parts](#h_01EZYW0YVHY8PBYF2Z6PKXV47A)

[Hemera\_Creality\_Adaptor\_Mount](https://cdn.shopify.com/s/files/1/0259/1948/8059/files/E3D-HEMERA-MOUNT-ADAPTOR.stl?v=1628609712)

[Hemera\_Fan\_Duct](https://cdn.shopify.com/s/files/1/0259/1948/8059/files/5015_Hemera_Shroud.stl?v=1627376516)

The fan duct is a remix of the Permanoob version that can be found [here](https://www.thingiverse.com/thing:4031637).

Print recommendations:

Layer height: 0.2

Infill: 25% 

Material: PLA/PETG/ABS/ASA

# [Additional Parts](#h_01EZYW0CKK2RPAXNEY7A4WNQ23)

# [Disassembly](#h_01EZYW1AA1HR0XR35THR00RQA5)

1. Turn off the power and unplug the kettle/ IEC lead.

Do not attempt disassembly when the hot end is still hot.

Do not attempt disassembly when the printer is connected to a power source.

![Bowden_tube_removal-01.svg](../../pictures-and-files/4404623551121-Bowden_tube_removal-01.svg)

2. Remove the Bowden (PTFE) tube from both the extruder and hotend.

![Remove_part_cooling_fan-01.svg](../../pictures-and-files/4404614392337-Remove_part_cooling_fan-01.svg)

3. Unscrew the X4 M2 x 8mm screws that fasten the Part cooling fan onto the hotend carriage.

Leave the part cooling fan loose for now. There are several options available later regarding wiring.

![Remove_hotend_cover-01.svg](../../pictures-and-files/4404623330961-Remove_hotend_cover-01.svg)

4. Unscrew the x2 M3 x 5 screws that fasten the hotend cover in place using a 2mm hex key.

Again due to the attached hotend fan you will need to leave this part loose for the time being, this will be addressed later on.

![remove_heasink_screws-01.svg](../../pictures-and-files/4404657360657-remove_heasink_screws-01.svg)

5. Unscrew the x2 M3 x 16 screws that fasten the heatsink to the x carriage using a 2mm hex key.

Leave the HotEnd loose at this point, the wiring options will be addressed later on.

# [Wiring](#h_01FBKGY5CGSCE2VF1E4XXBX38J)

When it comes to the wiring there are a number of possible choices. Internally at E3D we often choose to have a break in the wiring loom to make changing HotEnds, Extruders or switching out components as easy as possible. Dupont and Molex Connectors work well for this application. However, ultimately this is down to your level of confidence.

Double-check to make sure the power lead is disconnected from mains and the printer is turned off before making ANY modifications to the electronics.

**Recommended methods:**

6.1. Complete wiring replacement - This involves removing the old temperature sensor, heater cartridge extruder motor cable, part cooling fan and heatsink fan and disconnecting the pre-existing wires from the board, replacing them all with the supplied E3D parts. The board connections may not be perfectly matched and a dab of hot glue may be required to ensure a solid connection.

6.2. Patchwork replacement - This involves cutting the pre-existing wiring loom and soldering the E3D components onto the loom, this maintains the existing wiring loom and connections to the board (as long as you match the components and wires.)

6.3. Quick disconnect - This involves cutting the pre-existing wiring loom, but instead of soldering on the E3D components, using connectors to allow for future modifications. This is great if you plan to switch up your configuration often but does make the finished result slightly more messy than the previous two.

# [Assembly](#h_01FBKH0EVW4PCF2XKQHGEGC8JD)

7. Print out the x2 printed parts: 

[Hemera\_Creality\_Updated\_Mount](https://cdn.shopify.com/s/files/1/0259/1948/8059/files/E3D-HEMERA-MOUNT-ADAPTOR.stl?v=1628609712)

[Hemera\_Fan\_Duct](https://cdn.shopify.com/s/files/1/0259/1948/8059/files/5015_Hemera_Shroud.stl?v=1627376516)

The fan duct is a remix of the Permanoob version that can be found [here](https://www.thingiverse.com/thing:4031637).

8.1 Gather a fully assembled Hemera (if you have not already done so follow [this guide](../360017204078-Hemera-Direct-V6-Assembly-Guide-Edition-2/README.md)

8.2 Optionally gather a [Bl touch](https://www.antclabs.com/bltouch-v3)

9.1 Check you are prepped for assembly and that the carriage is correctly tensioned (if it is slightly loose adjust the eccentric nut on the bottom wheel)

If you have been using the printer for a while check the general health of the wheels, if they appear to have a lot of wear you may want to consider replacing them before continuing the build.

![Loose_wires-01.svg](../../pictures-and-files/4404659213329-Loose_wires-01.svg)

9.2 Regardless of the wiring method chosen you may find it easier to leave the wiring loom loose at this point. It is also possible to complete the assembly whilst the electric components are attached to the Hemera however for the sake of clarity in the guide it will be assumed you attach the electronics later on.

![Undo_top_x_mount_bolts-01.svg](../../pictures-and-files/4404665229585-Undo_top_x_mount_bolts-01.svg)

10. Undo the top x2 wheel assemblies using an 8mm spanner and a 3mm hex key.

![Undo_bottom_mount_bolt-01.svg](../../pictures-and-files/4404673588881-Undo_bottom_mount_bolt-01.svg)

11. Undo the bottom wheel assembly using an 8mm spanner and a 3mm hex key.

![Fasten_E3D_bracket_top_two_wheels-01.svg](../../pictures-and-files/4404664102673-Fasten_E3D_bracket_top_two_wheels-01.svg)

12. Place the printed bracket on top of the x carriage and fasten it in place using the same x2 top wheel assemblies with an 8mm spanner and 3mm hex key.

![Fasten_E3D_bracket_bottom_wheel-01.svg](../../pictures-and-files/4404674065041-Fasten_E3D_bracket_bottom_wheel-01.svg)

13. Fasten the bottom wheel assembly through the bottom hole in the mounting bracket using an M3 hex key and an 8mm socket wrench.

Use a spanner on the eccentric nut to increase the tension if the assembly is loose at this point. It can also be adjusted at any point in time in the future.

![Mount_Hemera-01.svg](../../pictures-and-files/4404719949201-Mount_Hemera-01.svg)

14. Fasten Hemera to the mount using x3 M3 x 8mm with a 2.5mm hex key.

The spacing thickness of the mounting bracket aims to be 5mm if your part comes out dramatically thinner you may run into issues with the screws bottoming out. If you suspect this starting to happen remove the screws and look for signs of scraping inside the slot. Do not attempt to overtighten as this will lead to the t slots cracking.

![Fasten_fan_duct-01.svg](../../pictures-and-files/4404727483665-Fasten_fan_duct-01.svg)

15. Fasten the part cooling fan duct to the front face of Hemera with x2 M3 x 8 screws using a 2.5mm hex key.

![Fasten_Part_coolign_fan-01.svg](../../pictures-and-files/4404722583569-Fasten_Part_coolign_fan-01.svg)

16. Fasten the part cooling fan to the duct with x1 M3 x 20mm screw using a 2.5mm hex key.

17. at this point you are mostly done, you just need to connect up the electric components if they are not already prepped. If you are unsure where these need to be connected please refer back to the [Hemera Assembly instructions.](../360017204078-Hemera-Direct-V6-Assembly-Guide-Edition-2/README.md)

18. Before you attempt to Heatup or print with your setup make sure you have made the necessary modifications to the firmware:
