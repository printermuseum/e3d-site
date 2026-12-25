<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20251010223533/https://e3d-online.zendesk.com/hc/en-us/articles/4404490769169-Hemera-E-Steps-per-mm-Calibration from 2025-10-10. Text and pictures belong to E3D-Online Ltd.

# Hemera E Steps per mm Calibration – E3D Help Centre

Hemera has a recommended steps per mm value of 397 at a typical micro-stepping value of x16. Before attempting to calibrate your Extruder steps per mm ensure you have already entered this starting value.

To get a more exact value for your E-steps-per-mm, measure the exact amount of filament that is
pushed out of your extruder.

Load filament into your extruder, just until it is gripped by the drive shaft.![Mark_100mm.png](https://e3d-online.zendesk.com/hc/article_attachments/4409351291793/Mark_100mm.png)

![Mark_150mm.png](https://e3d-online.zendesk.com/hc/article_attachments/4409351294993/Mark_150mm.png)

 1. Mark your filament 100mm from a common measuring point, typically the start of the PTFE tube is a good place to measure from.

You will need to heat your HotEnd to the recommended temperature of the filament before you extrude the filament.

2. Mark your filament again at 150mm in case your extruder is over extruding.

![extrude_100mm.png](https://e3d-online.zendesk.com/hc/article_attachments/4409345177233/extrude_100mm.png)
3. Extrude 100mm of filament 
![measure_discrepancy.png](https://e3d-online.zendesk.com/hc/article_attachments/4409345180049/measure_discrepancy.png)
4. Measure the distance between the 100mm mark and the top of the PTFE (or chosen reference point)

New Esteps = Current Esteps x 100 / Actual Distance Extruded.

New Esteps = 397 x 100 / 86
New Esteps = 461.63

# E steps calculator:

E Steps  = current E steps x requested distance extruded (100) / actual distance extruded

Current E steps

Actual distance extruded

New E step value

Enter that new value into your firmware or via LCD as you did before.

Remember to save to EEPROM if setting the new value via the LCD or via command console.
