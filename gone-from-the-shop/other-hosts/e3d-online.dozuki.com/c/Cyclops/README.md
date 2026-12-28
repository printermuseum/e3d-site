<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210617043032/https://e3d-online.dozuki.com/c/Cyclops from 2021-06-17. Text and pictures belong to E3D-Online Ltd.

# Cyclops - E3D-Online

[![Cyclops Nozzles](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/d4xZwVhvFDF6rpCV.standard)

##### Cyclops Nozzles](../Cyclops_Nozzles/README.md)

Cyclops requires some care and precautions with regards to slicing settings and setup. The main point to understand is that if a filament is not present in both heatbreaks and fully towards the bottom of the heatbreaks into the heated zone then there nothing stopping liquid plastic from back-flowing up the empty heatbreak and making a horrible mess of the cold side of the hotend. Always ensure filament is present in both heatbreaks before attempting to extrude in order to prevent back-flow.

Cyclops requires somewhat more extrusion force than a standard hotend will normally, so Titan is really great for Cyclops.

When inserting filament for the first time it is a good idea to insert the filament into the hotend as far as they will go when cold, and then heat up the hotend to printing temperature.

When configuring your slicer for dual extrusion pay attention to the length of retraction used on tool change. Slicers often assume that you are using a fairly conventional hotend and attempt to fully retract the filament out of the hot zone of the hotend with a long retraction when switching hotends. This can cause the filament to be retracted too far out of the idle heatbreak and allow back-flow.

In general we have found that a 1mm standard retraction works well for most situations. Retraction on tool change works well when set to a value of around 1.5-2mm. Any longer than this and back-flow may occur.

Cura has a useful dual extrusion feature called “Wipe and Prime Tower”. This feature creates a sacrificial tower-object which when the printer has to change extruders the printer will use to purge out the old colour before continuing with the next part of the print. Cyclops works well with values of around 25-35 mm^3 depending on the type of filament being used and the strength of the colours, if you see slow transitions a purge volume of 50 mm^3 may help. In general we find ABS produces much crisper switches than PLA with lower purge volumes, and also seems to produce slightly better quality prints.
