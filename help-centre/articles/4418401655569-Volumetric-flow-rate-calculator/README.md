<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20230404021632/https://e3d-online.zendesk.com/hc/en-us/articles/4418401655569-Volumetric-flow-rate-calculator- from 2023-04-04. Text and pictures belong to E3D-Online Ltd.

# Volumetric Flow Rate Calculator – E3D Help Centre

# [Definitions](#h_01FTDKRRGBWBRW2S0AHTZ2SFZ0)

Volumetric flow rate (mm³/s) is the throughput of filament out of a HotEnd. The max volumetric flow rate is the limit at which the requested volume of filament is able to be reliably extruded. Beyond this point under extrusion occurs, resulting in compromised/ failed prints.

Volumetric flow rate is filament and temperature-dependent. Generally speaking, the lower the viscosity of the material the higher the possible flow rate. On a related note, most materials used in FDM 3D printing become less viscous the higher the printing temperature you are using.

Just because a hot end is advertised with a specific flow rate, it doesn't mean your setup will be able to fully utilise that figure! - part cooling, motion system rigidity, and electronics will all impact the final result. 

# [1. Calculating the Area](#h_01FTTVFTEEQN6GV5FCSFS63PXM)

When comparing flow rate data from different manufacturers pay attention to how they have calculated their flow rate value. We look at the same calculation that slicers commonly use, however, there is a simpler (less realistic) value that is often used.
Beware of manufacturers who use the following: Volumetric flow rate *(mm³/s)* = speed *(mm/s)* x Extrusion width *(mm)* x Layer height *(mm)*

The most accurate theoretical calculation for volumetric flow rate assumes the cross-section of the track is a stadium. - Below is the calculation we recommend.

![Area_of_a_stadium_3-01.svg](../../pictures-and-files/4419299620753-Area_of_a_stadium_3-01.svg)

```
Area of a stadium = π × r2 + 2 × r × a
```

a = w - h

r= layer height / 2

w= track width

h= layer height

# [Volumetric flow rate calculator](#h_01FTTWBZRE7SAJ7YYQNBW94YGX)

Select your nozzle size and filament type from the drop-down.

* 0.25 PLA
* 0.40 PLA
* 0.60 PLA
* 0.80 PLA
* 0.25 PETG
* 0.40 PETG
* 0.60 PETG
* 0.80 PETG
* 0.25 ASA/ABS
* 0.40 ASA/ABS
* 0.60 ASA/ABS
* 0.80 ASA/ABS

speed

width

height

Volumetric flow rate

0

Percentage

0
