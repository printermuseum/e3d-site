<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20250917050011/https://e3d-online.zendesk.com/hc/en-us/articles/4798448268701-Hemera-XS-motor-swap-guide from 2025-09-17. Text and pictures belong to E3D-Online Ltd.

# Hemera XS motor swap guide – E3D Help Centre

![Front_Page.svg](https://e3d-online.zendesk.com/hc/article_attachments/4907542971933/Front_Page.svg)

You can get yourself a Hemera XS Motor [here](../../../products/hemera-xs-motor/README.md).

This guide covers everything you need to know about upgrading your Hemera to Hemera XS.

Before upgrading, please read the following [safety cautions.](../4555566458269-Revo-Upgrade-Safety-Caution/README.md)

**You will need:**

* 2.5mm hex key
* Phillips head screwdriver
* Hemera XS Motor
* Hemera

Make sure you have removed the filament from the printer and that it is unplugged from the power source.

As the mounting points for Hemera are on the Motor. By upgrading to Hemera XS, the mounting hole pattern has now changed and as a result, you will most likely need a new mounting solution.
Make sure to print this BEFORE taking apart your machine!

#

# [Disassembly](#h_01FQ1CTNSGBSGMP3KRDZH6CT1X)

1. Carefully detach the motor cable. You should be able to leave your HotEnd wiring connected. 

2. Remove your existing Hemera from its mount and take off any part cooling fan shrouds/probe holders etc.

The square nuts may fall out of the mounting slots when loose so watch out for those. 

3. Unscrew the heatsink fan
Keep the fan and the screws on hand, you will be reusing them.

![Fan_removed.svg](https://e3d-online.zendesk.com/hc/article_attachments/4929834516765/Fan_removed.svg)
4. Remove the two M3 x 20 screws that hold the heatsink. 
![Heatsink_screws.svg](https://e3d-online.zendesk.com/hc/article_attachments/4929969757085/Heatsink_screws.svg)
5. Release the tension on the idler, this will make it easier to remove the heatsink.
![Release_tension_on_the_idler.svg](https://e3d-online.zendesk.com/hc/article_attachments/4934444098077/Release_tension_on_the_idler.svg)

6. Remove the heatsink. If you are struggling to get it loose, pressing on the idler as you remove it can be helpful. Then set the Motor aside. 
The square nuts may fall out when removing the motor.

![Heatsink_off.svg](https://e3d-online.zendesk.com/hc/article_attachments/4930234343837/Heatsink_off.svg)

7. If your bearing has been left behind in the old motor, remove it and place it on the gear shaft. Then attach the new motor to the sink, releasing the tension from the idler arm as you do. Also, remember to add square nuts if you are using them.

Pay close attention to the orientation of the sink. The bearing on the motor face and the axel of the drive gear must line up.

![New_motor_on.svg](https://e3d-online.zendesk.com/hc/article_attachments/4930821134109/New_motor_on.svg)

8. Use the two M3 x 20 screws to secure the new heatsink

![Heatsink_Screws_back_in.svg](https://e3d-online.zendesk.com/hc/article_attachments/4931270912797/Heatsink_Screws_back_in.svg)

9. Use the remaining two self-tapping screws to attach the fan to the heatsink. The side of the fan that has the label should be facing the heatsink.

You can rotate the orientation of the fan to position the fan wires in the most convenient location for your wiring.

![Fan_back_on.svg](https://e3d-online.zendesk.com/hc/article_attachments/4931280440221/Fan_back_on.svg)

# [Mounting Hemera XS:](#h_01G111X6BNV8AXJJS2G6700H2G)

As the mounting points for Hemera are on the Motor. By upgrading to Hemera XS, the mounting hole pattern has now changed and as a result, you will most likely need a new mounting solution

You can modify your old mount by adding new holes where necessary and then re-print it. This will keep the nozzle in the same position which means you won't need to touch your firmware or your endstops. You can find Reference CAD for Hemera XS and a datasheet with hole spacing dimensions [here](https://e3d-online.zendesk.com/hc/en-us/categories/4408425288465-Revo-Hemera-XS).

If you choose to download a mount or create a new mount from scratch, be aware that the nozzle position may have changed. As a result, you may have to make changes to your endstops or firmware to maintain full build volume.

10. Mount Hemera XS back onto the printer.

Take care to use the correct length of mounting screws. If they are too long, you risk cracking the square nut housing. If in doubt, you should refer to our [Bracket Design Guide](../360014202318-Hemera-Bracket-Design-Guide/README.md).

11. Plug the Motor cable into the new Motor.

# [A note on Idler tension:](#h_01G15WQW9XRVGF53ZDJ5692DEZ)

Remember to adjust the idler tension so that the white spring block is flush with the front face of the idler.

![Idler_adjustment.svg](https://e3d-online.zendesk.com/hc/article_attachments/4931366811805/Idler_adjustment.svg)![Idler_flush.svg](https://e3d-online.zendesk.com/hc/article_attachments/4931372894749/Idler_flush.svg)
