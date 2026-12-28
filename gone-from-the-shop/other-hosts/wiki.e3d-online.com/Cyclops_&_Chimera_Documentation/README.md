<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20220401090642/https://wiki.e3d-online.com/Cyclops_%26_Chimera_Documentation from 2022-04-01. Text and pictures belong to E3D-Online Ltd.

# Cyclops & Chimera Documentation - E3D-Online

# Cyclops & Chimera Documentation

From E3D-Online

This Wiki is not looked after anymore :( Please navigate to
[e3d-online.dozuki.com](../../e3d-online.dozuki.com/README.md)
for up to date and improved documentation

This page will guide you through what constitutes the Cyclops, Chimera, and Legends Pack kits. As well as how to assemble these kits and guidelines for the use of them. It is imperative that this documentation is read in full as the steps do need to be followed in a very particular order, and there are certain actions that must be avoided in order to prevent failures or even damaging your parts.

## Contents

* [1 What’s In the Box](#What.E2.80.99s_In_the_Box)
* [2 Assembly Instructions](#Assembly_Instructions)
  + [2.1 Generic Assembly Guidelines](#Generic_Assembly_Guidelines)
  + [2.2 Printer Specific Guidelines](#Printer_Specific_Guidelines)
* [3 Mounting Considerations](#Mounting_Considerations)
* [4 Software and Printing Guidelines.](#Software_and_Printing_Guidelines.)
  + [4.1 Chimera](#Chimera)
  + [4.2 Cyclops](#Cyclops)
  + [4.3 Engineering Drawings](#Engineering_Drawings)

# What’s In the Box

Depending on what you have ordered, your shipment will contain a selection of the following bags:

|  | Cyclops Cold Side | Cyclops Hot Side | Chimera Hot Side |
| Cyclops | YES | YES | NO |
| Chimera | YES | NO | YES |
| Legends Pack | YES | YES | YES |

# Assembly Instructions

### Generic Assembly Guidelines

See [Cyclops & Chimera Assembly](../Cyclops_%26_Chimera_Assembly/index.html "Cyclops & Chimera Assembly") for the assembly instructions. Please follow them to the letter!

### Printer Specific Guidelines

There is £25 store credit available for any guide produced which conforms to E3D's [Acceptable Guide Standard](https://wiki.e3d-online.com/Acceptable_Guide_Standard "Acceptable Guide Standard").

* [Cyclops/Chimera on IndieLC](https://wiki.e3d-online.com/Cyclops/Chimera_on_IndieLC "Cyclops/Chimera on IndieLC")
* [Cyclops/Chimera on Kossel pro/Kossel mini](https://wiki.e3d-online.com/Cyclops/Chimera_on_Kossel_pro/Kossel_mini "Cyclops/Chimera on Kossel pro/Kossel mini")
* [Cyclops/Chimera on Makibox](https://wiki.e3d-online.com/index.php?title=Cyclops/Chimera_on_Makibox&action=edit&redlink=1 "Cyclops/Chimera on Makibox (page does not exist)")
* [Cyclops/Chimera on Mendel 90](https://wiki.e3d-online.com/Cyclops/Chimera_on_Mendel_90 "Cyclops/Chimera on Mendel 90")
* [Cyclops/Chimera on Prusa i3](https://wiki.e3d-online.com/Cyclops/Chimera_on_Prusa_i3 "Cyclops/Chimera on Prusa i3")
* [Cyclops/Chimera on Rigidbot](https://wiki.e3d-online.com/Cyclops/Chimera_on_Rigidbot "Cyclops/Chimera on Rigidbot")
* [Cyclops/Chimera on RoBo3D](../Cyclops/Chimera_on_RoBo3D/index.html "Cyclops/Chimera on RoBo3D")
* [Cyclops/Chimera on Rostock Max](https://wiki.e3d-online.com/index.php?title=Cyclops/Chimera_on_Rostock_Max&action=edit&redlink=1 "Cyclops/Chimera on Rostock Max (page does not exist)")
* [Cyclops/Chimera on Solidoodle](https://wiki.e3d-online.com/index.php?title=Cyclops/Chimera_on_Solidoodle&action=edit&redlink=1 "Cyclops/Chimera on Solidoodle (page does not exist)")
* [Cyclops/Chimera on Ultimaker 1](https://wiki.e3d-online.com/index.php?title=Cyclops/Chimera_on_Ultimaker_1&action=edit&redlink=1 "Cyclops/Chimera on Ultimaker 1 (page does not exist)")
* [Cyclops/Chimera on Ultimaker 2](../Cyclops/Chimera_on_Ultimaker_2/index.html "Cyclops/Chimera on Ultimaker 2")
* [Cyclops/Chimera on Velleman k8200](https://wiki.e3d-online.com/Cyclops/Chimera_on_Velleman_k8200 "Cyclops/Chimera on Velleman k8200")
* ....

# Mounting Considerations

The heatsink has 3 mounting holes on the back face, opposite the fan, and also 3 mounting holes available on the top face. These are provided to allow easy design of mounting systems for most printers. You should only need to use one set of the three holes.
It is important to respect the airflow from the fan and over the heatsink. The air must be able to enter the fan from the front face, and crucially it must be able to exit from the side of the heatsink without being impeded. If the airflow over the fins is restricted then the hotend will overheat, and will fail to function.

The heatbreaks slide into the heatsink and are adjustable to an extent, by loosening the grub screws that clamp the heatbreaks inside the heatsink the heatbreaks will be able to slide in and out of the heatsink. In Chimera this is useful as the nozzles can each be individually levelled with respect to the axes. However it is important not to set the heatbreaks so that they are too far out of the heatsink. Any more than 1mm of the smooth portion of the heatsink protruding from the heatsink can cause issues.
If using the 3x mounting screws on the back face of the heatsink do remember to provide access for an allen key to be able to undo the heatbreak securing grub-screws.

# Software and Printing Guidelines.

Our preferred software stack is to use Repetier-Firmware on the printer, Cura to produce GCode, with Repetier-Host to arrange and pre-process multi-material 3D models. As ever, there are a plethora of other software options that you may wish to experiment with, however we have found the above combination to be the easiest to get great results from.

Repetier firmware is easily configured with a graphical interface through the web config tool here: [[1]](http://www.repetier.com/firmware/v092/) which supports the configuration of single nozzle, dual extruder systems.

RepRapFirmware also supports both dual nozzle and single nozzle dual extruder systems. It is easily configured using the config tool at <https://configurator.reprapfirmware.org>.

Marlin does not easily or safely support single nozzle, multiple extruder systems as of February 2015.

## Chimera

Chimera can be broadly treated as a pair of standard hotends, and does not require any particular special treatment. It is important to ensure that your bed, axes, and nozzles are all tram and correctly aligned to ensure that nozzles do not collide with prints. Large amounts of retraction on tool change can cause issues with restarting extrusion; if a large retraction value (5mm+) is used soft filament is pulled into cold zones where it can freeze into place.

## Cyclops

Cyclops requires some care and precautions with regards to slicing settings and setup. The main point to understand is that if a filament is not present in both heatbreaks and fully towards the bottom of the heatbreaks into the heated zone then there nothing stopping liquid plastic from back-flowing up the empty heatbreak and making a horrible mess of the cold side of the hotend. Always ensure filament is present in both heatbreaks before attempting to extrude in order to prevent back-flow.

Cyclops requires somewhat more extrusion force than a standard hotend will normally, and geared extruders are our recommendation. Particularly <http://www.thingiverse.com/thing:60531> which is what we use internally for bowden extrusion.

When inserting filament for the first time it is a good idea to insert the filament into the hotend as far as they will go when cold, and then heat up the hotend to printing temperature.

When configuring your slicer for dual extrusion pay attention to the length of retraction used on tool change. Slicers often assume that you are using a fairly conventional hotend and attempt to fully retract the filament out of the hot zone of the hotend with a long retraction when switching hotends. This can cause the filament to be retracted too far out of the idle heatbreak and allow back-flow.

In general we have found that a 1mm standard retraction works well for most situations. Retraction on tool change works well when set to a value of around 1.5-2mm. Any longer than this and back-flow may occurr.

Cura has a useful dual extrusion feature called “Wipe and Prime Tower”. This feature creates a sacrificial tower-object which when the printer has to change extruders the printer will use to purge out the old colour before continuing with the next part of the print. Cyclops works well with values of around 25-35 mm^3 depending on the type of filament being used and the strength of the colours, if you see slow transitions a purge volume of 50 mm^3 may help. In general we find ABS produces much crisper switches than PLA with lower purge volumes, and also seems to produce slightly better quality prints.

## Engineering Drawings

[![](https://wiki.e3d-online.com/images/thumb/3/35/CYCLOPS-ASSEMBLED.jpg/410px-CYCLOPS-ASSEMBLED.jpg)](https://wiki.e3d-online.com/File:CYCLOPS-ASSEMBLED.jpg)

Cyclops Assembled

[![](https://wiki.e3d-online.com/images/thumb/3/39/CHIMERA-ASSEMBLED.jpg/410px-CHIMERA-ASSEMBLED.jpg)](https://wiki.e3d-online.com/File:CHIMERA-ASSEMBLED.jpg)

Chimera Assembled

[![](https://wiki.e3d-online.com/images/thumb/7/73/CY-SINK.jpg/410px-CY-SINK.jpg)](https://wiki.e3d-online.com/File:CY-SINK.jpg)

Cyclops & Chimera Heatsink

[![](https://wiki.e3d-online.com/images/thumb/0/01/CY-BREAK-175.jpg/410px-CY-BREAK-175.jpg)](https://wiki.e3d-online.com/File:CY-BREAK-175.jpg)

Cyclops & Chimera Heatbreak

[![](https://wiki.e3d-online.com/images/thumb/9/92/CY-MIX-175.jpg/410px-CY-MIX-175.jpg)](https://wiki.e3d-online.com/File:CY-MIX-175.jpg)

Cyclops Mix Block

[![](https://wiki.e3d-online.com/images/thumb/f/f4/CY-NOZZLE-ALL.jpg/410px-CY-NOZZLE-ALL.jpg)](https://wiki.e3d-online.com/File:CY-NOZZLE-ALL.jpg)

Cyclops Nozzles

Retrieved from ‘<https://wiki.e3d-online.com/index.php?title=Cyclops_%26_Chimera_Documentation&oldid=7218>’
