<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20251010213202/https://e3d-online.zendesk.com/hc/en-us/articles/4413910025489-Classic-Hemera-to-Revo-Hemera-Conversion from 2025-10-10. Text and pictures belong to E3D-Online Ltd.

# Classic Hemera to Revo Hemera Conversion – E3D Help Centre

![Hemera_to_Revo_.svg](https://e3d-online.zendesk.com/hc/article_attachments/4413965064721/Hemera_to_Revo_.svg)

You can get yourself an upgrade kit with everything you need to convert your classic Hemera to Revo Hemera here: [https://e3d-online.com/products/revo-hemera-upgrade-kit](../../../products/revo-hemera-upgrade-kit/README.md)

This guide covers everything you need to know about upgrading your Hemera to Revo!

Before upgrading, please read the following [safety cautions.](../4555566458269-Revo-Upgrade-Safety-Caution/README.md)

**You will need:**

* 2.5mm hex key
* Phillips head screwdriver
* Revo Hemera upgrade kit
* Hemera

Make sure you have removed the filament from the printer and that it is unplugged from the power source.

# [Disassembly](#h_01FQ1CTNSGBSGMP3KRDZH6CT1X)

1. Identify where the heater and thermistor plug into your board and remove them from your wiring loom. If it helps, you can leave both fans plugged in as these will not need replacing.

Remember the location of the heater and thermistor or leave them plugged in until you come to make the swap so that you don't forget their location. If in doubt, refer to the board manufacturers documentation.

2. Remove your existing Hemera from its mount and take off any fan shrouds/probe holders etc.

The square nuts may fall out the mounting slots when loose so watch out for those.

3. Unscrew the heatsink fan

Keep the fan and the screws on hand, you will be reusing them.

![Unscrew_fan.svg](https://e3d-online.zendesk.com/hc/article_attachments/4414081259921/Unscrew_fan.svg)

4. Remove the two M3 x 20 screws that hold the heatsink.

![Unscrew_heatsink.svg](https://e3d-online.zendesk.com/hc/article_attachments/4414095629457/Unscrew_heatsink.svg)

5. Remove the heatsink. If you are struggling to get it loose, releasing the tension on the idler as you pull it can be helpful. Then set the Motor aside.

When you remove the heatsink, the idler and gears are likely to come away with the heatsink. Don't worry though, we will reposition them when we add the new sink.

![Sink_off.svg](https://e3d-online.zendesk.com/hc/article_attachments/4414093160721/Sink_off.svg)

6. Press on the idler again and carefully pull the drive gear out

Make sure you don't leave the bearing behind in the old sink. If it does get stuck, wait until you have removed the idler arm and then gently tap on the underside of the heatsink to help dislodge it. 

![Gear_out.svg](https://e3d-online.zendesk.com/hc/article_attachments/4414093444241/Gear_out.svg)

7. Once more, press on the idler arm to release the tension and gently slide it out by applying pressure to the underside.

The spring will probably fall away as you do this, just make sure not to lose it!

![Idler_out.svg](https://e3d-online.zendesk.com/hc/article_attachments/4414093571473/Idler_out.svg)

8. Set the old empty sink aside, you won't be needing it anymore.

![Old_sink_throwaway.svg](https://e3d-online.zendesk.com/hc/article_attachments/4414102619537/Old_sink_throwaway.svg)

# [Assembly](#h_01FQ1CTBBYWV8EAXA5BFVNP3RE)

1. Slide the idler arm into the new sink.

Getting the spring into position can be a little tricky, it is easiest to add it as you put the arm back in, rather than adding the arm and then trying to force it into place. 

![Idler_in.svg](https://e3d-online.zendesk.com/hc/article_attachments/4414113113873/Idler_in.svg)

2. Slot the drive gear into position, make sure to release the tension on the idler arm as you do this. Don't forget to put the bearing into the slot in the sink.

Make sure the gear/bearing goes all the way into the slot and isn't misaligned.

![gear_back_in.svg](https://e3d-online.zendesk.com/hc/article_attachments/4414100671633/gear_back_in.svg)

3. Attach the sink to the motor, releasing the tension from the idler arm as you do.

Pay close attention to the orientation of the sink. The bearing on the motor face and the axel of the drive gear should line up.

![Sink_back_on.svg](https://e3d-online.zendesk.com/hc/article_attachments/4414113847697/Sink_back_on.svg)

4. Use the two M3 x 20 screws to secure the new heatsink

![Secure_new_heatsink.svg](https://e3d-online.zendesk.com/hc/article_attachments/4414114044561/Secure_new_heatsink.svg)

5. Use the remaining two self-tapping screws to attach the fan to the heatsink. The side of the fan that has the label should be facing the heatsink.

You can rotate the orientation of the fan to position the fan wires in the most convenient location for your wiring.

![Fan_on.svg](https://e3d-online.zendesk.com/hc/article_attachments/4414113996689/Fan_on.svg)

6. Mount your Revo Hemera back on the printer.

7. Plug the extension cables into the HeaterCore and plug the extension cables into the mainboard. Add the cables into your wiring loom.

![3D_Connectors_illustration-01-01-01.svg](https://e3d-online.zendesk.com/hc/article_attachments/5960444513437/3D_Connectors_illustration-01-01-01.svg)

The colour of the HeaterCore thermistor wire has recently changed from white to blue. If your HeaterCore has a white thermistor cable. Please refer to the diagram below.

![HotEnd_Wiring.svg](https://e3d-online.zendesk.com/hc/article_attachments/4414004879121/HotEnd_Wiring.svg)

# [Firmware/Hardware changes](#h_01FQ1CTT3Q38BM2TKGXWXTPMB5)

You should already have the correct steps, motor current, motor direction and maximum temperature.

If you don't already have these set, you can find our Revo Hemera specific firmware guides [here](../../sections/4408490690193-Revo-Hemera-Firmware-Guides/README.md). 

The X and Y offsets will also remain the same but you will need to change your Z offset as the Revo is around 2mm longer.

The Z offset of your Nozzle will have changed by around 2mm. It is essential that you take this into account or you risk crashing the nozzle into the bed.

**There are a number of ways you can account for this 2mm difference:**

By adjusting the position of your z end stop or z probe.

By manually lowering your bed around 2mm and re-levelling.

By printing an adjusted mount.

You should PID tune before starting your first print, we have specific guides on how to do this [here.](https://e3d-online.zendesk.com/hc/en-us/sections/4408487148561-Revo-Hemera-Calibration-Guides)
