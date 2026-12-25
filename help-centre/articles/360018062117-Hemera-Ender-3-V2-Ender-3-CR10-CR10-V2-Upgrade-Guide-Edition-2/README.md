<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20260108005506/https://e3d-online.zendesk.com/hc/en-us/articles/360018062117-Hemera-Ender-3-V2-Ender-3-CR10-CR10-V2-Upgrade-Guide-Edition-2 from 2026-01-08. Text and pictures belong to E3D-Online Ltd.

# Hemera Ender-3 V2 (Ender 3, CR10, CR10 V2) Upgrade Guide (Edition 2) – E3D Help Centre

# [Please note](#h_01F26A99YX2ATCB6TR7VFJPXMR)

This mount adaptor will result in -25mm from the X and Y build volume for the full range of motion check out this [CR10 mount](../360017637478-Hemera-Creality-CR10-Upgrade-Guide-Edition-1/README.md).

# [Safety Caution](#h_01F26A99YX2ATCB6TR7VFJPXMR)

* Be aware of your electronics. Don't work on your printer while it is plugged in or turned on.
* Be aware when you heat up your new HotEnd not to burn yourself on the heater block nozzle or heater cartridge.
* The standard Hemera is capable of printing up to 285°C, do not exceed these temperatures unless you have replaced the relevant components. Please see the [Hemera Max Temperature Rating Guide](../4415892254481-Hemera-Maximum-Temperature-Rating/README.md) for more information.
* The firmware modification is not optional it is a mandatory step, For more information please see: [Hemera Firmware Guides](../../sections/360004784218-Hemera-Firmware-Guide/README.md)
* Make sure you have ordered and received the correct voltage heater and fan to match the power supply of your printer. All of our current heater cartridges should have the voltage and wattage laser engraved on the cartridge.
* Connecting 12v parts to a 24v power supply can result in overheating, component damage, or fire. If you are unsure double check the rating on your power supply.
* Your HotEnd and your printer are your responsibility. We cannot be held responsible for damages caused by the use, misuse or abuse of our products.

# [Printed Parts](#h_01EZYW0YVHY8PBYF2Z6PKXV47A)

[Ender\_3\_V2\_Part\_A](https://cdn.shopify.com/s/files/1/0259/1948/8059/files/Ender_3_V2_Part_A.stl?v=1614874293)

[Ender\_3\_V2\_Part\_B](https://cdn.shopify.com/s/files/1/0259/1948/8059/files/Ender_3_V2_Part_B.stl?v=1614874293)

[Ender\_3\_V2\_Duct](https://cdn.shopify.com/s/files/1/0259/1948/8059/files/Ender_3_V2_Duct.stl?v=1614874294)

The fan duct is a remix of the Permanoob version that can be found [here](https://www.thingiverse.com/thing:4031637).

#

# [Additional Parts](#h_01EZYW0CKK2RPAXNEY7A4WNQ23)

[M3 fixings kit](https://www.amazon.co.uk/Socket-Head-Screws-Stainless-Steel/dp/B07PBTB156/ref=sr_1_6?dchild=1&keywords=m3+socket+head+screws&qid=1614869449&sr=8-6)

x5 M3x5 socket head screws

x6 M3x6 socket head screws

x6 M3 square nuts

x2 M2.5x10 screw (supplied with bl touch)

x2 M2.5 hex nuts

x3 M3x8 screws

x2 M3x5 screws

x1 M3x18 screw

x1 [50 x 50 x 15 blower fan](https://www.amazon.co.uk/WINSINN-50x15mm-Brushless-Extruder-Makerbot/dp/B07DB7DLMM/ref=sr_1_3?crid=2OPQUBVN6S8NT&keywords=50mm+blower+fan+24V&qid=1640957273&sprefix=50mm+blower+fan+24v%2Caps%2C61&sr=8-3)

[Bl touch](https://www.amazon.co.uk/Official-Antclabs-Bltouch-only-technologyoutlet/dp/B07V6YZGGZ/ref=sr_1_3_sspa?dchild=1&keywords=bl+touch&qid=1614869517&sr=8-3-spons&psc=1&smid=A3TYGP0Q1RNZSI&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUFBTTNISlNSTkNDREUmZW5jcnlwdGVkSWQ9QTEwMjM0MjVGSldJUEVQMEYyUlUmZW5jcnlwdGVkQWRJZD1BMDIxMTY0MUw0QVFZWTE4TDhSUSZ3aWRnZXROYW1lPXNwX2F0ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU=)

#

# [Disassembly](#h_01EZYW1AA1HR0XR35THR00RQA5)

1. Turn off the power and unplug the kettle lead.

Do not attempt disassembly when the hotend is still hot.

Do not attempt disassembly when the printer is connected to a power source.

![remove_case_screws_w_tool_tip.svg](../../pictures-and-files/360017549178-remove_case_screws_w_tool_tip.svg)

2. Remove the x2 M3 dome head screws that fasten the plastic cover to the hotend mount. These are accessed from the back of the mount.

![Remove_Cover.svg](../../pictures-and-files/360017470737-Remove_Cover.svg)

3. Remove the cover from the mount. It is expected that there will be some resistance, there are some plastic clips that require a little force to overcome.

The part cooling and heatsink fan should also pull away at this stage. Let it rest at this point as there are a couple of options regarding the wiring loom later on. 

![remove_PTFE.svg](../../pictures-and-files/360017474317-remove_PTFE.svg)

4. Remove the PTFE from both the hotend and extruder.

![remove_heatsink_w_tool_tip.svg](../../pictures-and-files/360017549118-remove_heatsink_w_tool_tip.svg)

5. Remove the x2 M3 x 10 dome head screws that fasten the heatsink to the mounting bracket.

Similarly to the two fans leave these hanging.

# [Wiring](#h_01EZYZS3372G97ZAKA450420R5)

![4.2.7_pinout.png](../../pictures-and-files/360017588138-4.2.7_pinout.png)

|  |  |
| --- | --- |
| A. Extruder motor cable | E. Z endstop |
| B. Heater cartridge | F. Temperature sensor (hotend) |
| C. Part cooling fan | G. Bl touch pins |
| D. Heatsink cooling fan |  |

When it comes to the wiring there are a number of possible choices. Internally at E3D we often choose to have a break in the wiring loom to make changing HotEnds, Extruders or switching out components as easy as possible. Dupont and Molex Connectors work well for this application. However, ultimately this is down to your level of confidence.

Double-check to make sure the power lead is disconnected from mains and the printer is turned off before making ANY modifications to the electronics.

**Recommended methods:**

6.1. Complete wiring replacement - This involves removing the old temperature sensor, heater cartridge extruder motor cable, part cooling fan and heatsink fan and disconnecting the pre-existing wires from the board, replacing them all with the supplied E3D parts. The board connections may not be perfectly matched and a dab of hot glue may be required to ensure a solid connection.

6.2. Patchwork replacement - This involves cutting the pre-existing wiring loom and soldering the E3D components onto the loom, this maintains the existing wiring loom and connections to the board (as long as you match the components and wires.)

6.3. Quick disconnect - This involves cutting the pre-existing wiring loom, but instead of soldering on the E3D components, using connectors to allow for future modifications. This is great if you plan to switch up your configuration often but does make the finished result slightly more messy than the previous two.

# [Assembly](#h_01EZYZRNRY0JYSA2RGVV5BPW42)

7. Print out the x3 printed parts: 

Ender\_3\_V2\_Part\_A

Ender\_3\_V2\_Part\_B

Ender\_3\_V2\_Duct

(see above)

8.1 Gather a fully assembled Hemera (if you have not already done so follow [this guide](../360017204078-Hemera-Direct-V6-Assembly-Guide-Edition-2/README.md)

8.2 Optionally gather a [Bl touch](https://www.antclabs.com/bltouch-v3)

![Prepped_for_assembly.svg](../../pictures-and-files/360017595718-Prepped_for_assembly.svg)

9. Check you are prepped for assembly and that the carriage is correctly tensioned (if it is slightly loose adjust the eccentric nut on the bottom wheel)

If you have been using the printer for a while check the general health of the wheels, if they appear to have a lot of wear you may want to consider replacing them before continuing the build.

![back_view_loose_wire_loom.svg](../../pictures-and-files/360017596638-back_view_loose_wire_loom.svg)

9.2 Regardless of the wiring method chosen you may find it easier to leave the wiring loom loose at this point. It is also possible to complete the assembly whilst the electric components are attached to the Hemera however for the sake of clarity in the guide it will be assumed you attach the electronics later on.

![fasten_part_A.svg](../../pictures-and-files/360017601618-fasten_part_A.svg)

![fasten_part_a_part_2.svg](../../pictures-and-files/360017601678-fasten_part_a_part_2.svg)

10. Fasten Ender\_3\_V2\_Part\_A to the mounting bracket using x3 M3 x 5mm screws. The third screw that goes through the clearance hole in the mount requires an M3 nut to provide some additional rigidity.

The above images show the same step from different perspectives.

![Insert_Square_nuts.svg](../../pictures-and-files/360017537137-Insert_Square_nuts.svg)

11. Insert x3 M3 Square nuts into the slots in Ender\_3\_V2\_Part\_A

![fasten_hemera_part_b_tt.svg](../../pictures-and-files/360017640618-fasten_hemera_part_b_tt.svg)

12. Fasten Ender\_3\_V2\_Part\_B to the square nuts in the Hemera motor t slots.

The mount has been designed to use the supplied M3 x 8 screws if you use longer screws you will risk breaking the t slots.

![fasten_bl_touch.svg](../../pictures-and-files/360017582717-fasten_bl_touch.svg)

13. If you plan on using a bl touch this is the point to fasten it to the bracket using x2 M2.5 dome head screws and x2 M2.5 hex nuts.

![fasten_mount_halves.svg](../../pictures-and-files/360017596017-fasten_mount_halves.svg)

14. Fasten the two mount halves together using x3 M3 x 8 screws.

![fasten_duct.svg](../../pictures-and-files/360017667758-fasten_duct.svg)

15. Fasten the Duct to the front t slots of the Hemera using x2 M3 x 5mm screws.

![fasten_blower_fan.svg](../../pictures-and-files/360017614577-fasten_blower_fan.svg)

16. Fasten the 50 x 50 x 15 blower fan to the duct using 1x M3 x 18 screw

17. at this point you are mostly done, you just need to connect up the electric components if they are not already prepped. If you are unsure where these need to be connected please refer back to the [Hemera Assembly instructions.](../360017204078-Hemera-Direct-V6-Assembly-Guide-Edition-2/README.md)

Before you attempt to Heatup or print with your setup make sure you have made the necessary modifications to the firmware:

[Hemera Ender-3 V2](../360015891198-Hemera-Creality-Ender-3-V2-Firmware-Edition-2/README.md)
[Hemera Ender-3 V2 with BL touch](../360017968457-Hemera-Creality-Ender-3-V2-Firmware-Bl-touch/README.md)
