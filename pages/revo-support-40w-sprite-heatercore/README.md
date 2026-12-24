<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://e3d-online.com/pages/revo-support-40w-sprite-heatercore from 2026-12-24. Text and pictures belong to E3D-Online Ltd.

# Revo Support: 40W Sprite HeaterCore
 – E3D

![E3D](../../cdn/shop/files/E3D_logo_white_75ec2dec-f977-4e6e-8ced-21002beffd71.png)

Help Centre

HeaterCore Documentation

## Table of Contents

* [Summary](#summary)
* [Volumes & Dimensions](#volumes-dimensions)
* [Power Vs Temperature](#power-vs-temperature)
* [Firmware Considerations](#firmware-considerations)
* [Connectors](#connectors)
* [Wiring Best Practice](#wiring-best-practice)
* [Materials](#materials)
* [FAQ's](#faqs)

## Summary

* Temperature sensor type: Thermistor, Semitec 104NT-4-R025H42G
* Max Printing Temperature: 300°C
* Wattage: 40W
* Thermistor wire colour: Blue (Early units may have a white thermistor cable)

## Volumes & Dimensions

![HeaterCore dimensions diagram](../../pictures/heatercore-drg-1679070111320.svg)

## Power Vs Temperature

![Power vs Temperature graph](../../pictures/graph-1679392483249.webp)

Initial Resistance of a 40W, 24V heater at 23°C: 14.4Ω

Initial Resistance of a 60W, 24V heater at 23°C: 9.5Ω

Temp Coefficient of a 40W Heater Cartridge: 0.0004 °C^(-1)

Temp Coefficient of a 40W HeaterCore: 0.002078 °C^(-1)

Temp Coefficient of a 60W HeaterCore: 0.002078 °C^(-1)

## Firmware Considerations

### Marlin

**Temperature Sensor:**
*// 5 is 100K thermistor - ATC Semitec 104GT-2 (Used in ParCan & J-Head) (4.7k pullup)*

### Rep Rap

[See Duet3D Documentation](https://docs.duet3d.com/User_manual/Connecting_hardware/Temperature_connecting_thermistors_PT1000 "Duet 3D Documentation")

### Klipper

**Temperature Sensor:**
*"ATC Semitec 104NT-4-R025H42G"*

## Connectors

* Heater: Molex Micro-Fit 3.0, 2 pin horizontal receptacle
* Temperature sensor: Molex Micro-Fit 3.0, 2 pin horizontal receptacle

## Wiring Best Practice

* To avoid putting strain on the HeaterCore cables when the printer is in motion, leave some slack in the wires. Repeated pulling on the HeaterCore cables may result in damage to the HeaterCore.
* Do not have tight bends in the wires immediately before the connectors. Tight bends near the Molex connectors can damage the crimps.

![Bad wiring example](../../pictures/Bend_in_wiring_bad.svg)

Avoid messy or tangled wires with lots of sharp bends.

![Better wiring example](../../pictures/Bend_in_wiring_less_bad.svg)

Avoid sharp bends in close proximity to the connectors.

* Use the stock Molex connectors unless otherwise specified in an official E3D Upgrade Guide. Please note: As using butt splices is specified in the upgrade guide, Revo CR is exempt from this point
* If you experience temperature fluctuations, check your crimps at the connector to ensure they have not opened up. It's a subtle difference, but it can lead to an intermittent connection, so it needs to be correct.

![Good crimps example](../../pictures/Close_crimps.svg)

Good Crimps

![Bad crimps example](../../pictures/Open_Crimps.svg)

Bad Crimps

![Crimp repair tool](../../pictures/MicrosoftTeams-image_100.png)

If they have opened up, you can attempt to close them. A pair of tweezers or a very small flathead screwdriver can work.

* If there are tight bends in your wiring, especially near the connectors, consider using our printable connector clips. These clips help to prevent movement at the joints between the HeaterCore and Extension cables, which can lead to sudden temperature fluctuations. You will need some cable ties to secure them.
* STL files: <https://www.printables.com/model/275040-connector-clips-for-heatercore-wiring>

![Connector clips diagram](../../pictures/connectors_highlights.svg)

## Materials

* HeaterCore: Alumina, Bronze
* Sock: Silicone

## FAQ's

**Where can I find the HeaterCore Serial Number?**

![HeaterCore serial number location](../../pictures/inline-241431145.png)
