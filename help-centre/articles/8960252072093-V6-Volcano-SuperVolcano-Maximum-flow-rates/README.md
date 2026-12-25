<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20251203095429/https://e3d-online.zendesk.com/hc/en-us/articles/8960252072093-V6-Volcano-SuperVolcano-Maximum-flow-rates from 2025-12-03. Text and pictures belong to E3D-Online Ltd.

# V6, Volcano, SuperVolcano Maximum flow rates. – E3D Help Centre

The maximum achievable flow rate of a HotEnd is dependent on a number of factors and as a result, cannot be accurately portrayed in one single value. Line width, layer height, print temperature and extrusion force (as well as other factors) can all have an effect on the maximum achievable flow rate.
More on this in the [testing procedure](#h_01GBZ644VKZQVW81CJ5XQ8RVJB) outlined below.

This document provides flow rates per Nozzle size and filament type. These values have been validated by our in-house Engineering team and offer a reasonable estimate of what you can expect to get from your Revo Nozzles. This is a live document and it may be updated to reflect our most up-to-date values.

Your own 3D Printer setup and filament choice will have an effect on the maximum VFR you can achieve so bear this in mind when referring to these values.

# [V6](#h_01GQM72CWDXPQDR3Y092WD4DJW)

|  |  |  |
| --- | --- | --- |
| **Nozzle Type** | **Filament and Temperature (°C)** | **Volumetric Flow Rate *(mm3/s)*** |
| 0.4 Brass | PLA 220 | 13 |
| 0.6 Brass | PLA 220 | 14 |
| 0.8 Brass | PLA 220 | 15 |

# [Volcano](#h_01GQM72MXGABTDB07B9WFHX64J)

|  |  |  |
| --- | --- | --- |
| **Nozzle Type** | **Filament and Temperature (°C)** | **Volumetric Flow Rate *(mm3/s)*** |
| 0.4 Brass | PLA 220 | 20 |
| 0.6 Brass | PLA 220 | 21 |
| 0.8 Brass | PLA 220 | 29 |
| 1.0 Brass | PLA 220 | 35 |
| 1.2 Brass | PLA 220 | 38.5 |

# [SuperVolcano](#h_01GQM72V7PQ3FTA00C75WG45V1)

|  |  |  |
| --- | --- | --- |
| **Nozzle Type** | **Filament and Temperature (°C)** | **Volumetric Flow Rate *(mm3/s)*** |
| 0.8 Brass | PLA 220 | 62 |
| 1.0 Brass | PLA 220 | 87.50 |
| 1.2 Brass | PLA 220 | 87.50 |
| 1.4 Brass | PLA 220 | 92 |

You can use our [Flow Rate Calculator](../4418401655569-Volumetric-flow-rate-calculator/README.md) to help determine what Layer Height, Width and Print Speeds you can use with your nozzles.

# [Testing Procedure](#h_01GBZ644VKZQVW81CJ5XQ8RVJB)

|  |  |
| --- | --- |
| ![P1630015-cropped-_1_.png](../../pictures-and-files/6588682178845-P1630015-cropped-_1_.png) | James - Mechanical Design Engineer |

All flow testing was performed using a layer height of 50% of the nozzle orifice diameter with a line width of 125% of the nozzle orifice diameter.
For a 0.4mm nozzle the layer height would be 0.2mm with a line width of 0.5mm.

The above parameters have been chosen as they are representative of real-world printing. Thin wall objects highlight under extrusion, layer adhesion and internal stresses present in the extrudate very well.

![MicrosoftTeams-image__92_.png](../../pictures-and-files/6587951652893-MicrosoftTeams-image__92_.png)

![MicrosoftTeams-image__93_.png](../../pictures-and-files/6587951659677-MicrosoftTeams-image__93_.png)

*This test object was designed by James and was used for all the flow rate testing outlined in this document. Some inspiration was taken from geometry by Slice Engineering and Bondtech.
You can download the part [here](https://www.printables.com/model/281016-flow-rate-test-geometry).*

**The test object was sliced in Prusaslicer 2.4.2:**

* Single wall vase mode print with one bottom layer to aid with bed adhesion.
* 100% part cooling for all materials to ensure that this is not a limiting factor.
* All prints were performed on the same motion system.
* All prints were performed using a Hemera XS.
* All materials were dried in a vacuum oven for a minimum of 1 hour at 60 degrees Celsius prior to printing.
* Prusament Jet Black material was used for all tests.

**Factors that can affect volumetric flow rate:**

* Extruder force can become a limiting factor, as the flow rate increases the force required to extrude increases. Not all extruders will be able to achieve the same flow as the Hemera XS.
* Layer height. As layer height decreases, the shear load increases. This then increases the back pressure experienced by the extruder.
* Line width. Increasing line width also increases the shear load, however, it was found that prints with a larger line width performed better than prints with the standard line width, provided they were printed at the same volumetric flow rate. This is because under extrusion has a greater effect on prints with thin walls.
* Print Temperature. As temperature increases viscosity decreases. The temperatures have been kept within the normal printing ranges as exceeding the recommended temperatures reduces the polymer's structural properties. Printing outside of the recommended temperatures can also potentially result in the production of toxic fumes.
