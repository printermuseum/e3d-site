<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://e3d-online.com/pages/revo-support-roto-mk3 from 2026-12-24. Text and pictures belong to E3D-Online Ltd.

# Revo Support: Roto MK3
 – E3D

![E3D](../../cdn/shop/files/E3D_logo_white_75ec2dec-f977-4e6e-8ced-21002beffd71.png)

Help Centre

## Table of Contents

* [Summary](#summary)
* [Performance Characteristics](#performance-characteristics)
* [Service Temperatures](#service-temperatures)
* [Fan Specification](#fan-specification)
* [Motor Specification & Diagrams](#motor-specification-diagrams)
* [Heatsink Thermistor](#heatsink-thermistor)
* [Filament Sensor](#filament-sensor)
* [Filament Sensor Wiring](#filament-sensor-wiring)
* [Maintenance](#maintenance)
* [Materials](#materials)
* [Volumes & Dimensions](#volumes-dimensions)
* [Assembly Guide](#assembly-guide)
* [Upgrade Guide](#upgrade-guide)
* [Firmware/Printer Config](#firmware-printer-config)
* [Reference CAD](#reference-cad)
* [Compliance](#compliance)

## [Summary](#summary)

* Drive type: Dual drive
* Mass: 140g (157g including Revo hotside and nozzle)
* Nominal steps per mm (16x microstepping): 2682
* Rotation distance (including the gear ratio): 26.8937
* Extrusion force: 70N+
* Gear ratio: 11.262:1
* Minimum recommended current: 0.45A Peak (0.318A RMS)
* Maximum current: 0.6A Peak (0.424A RMS)
* Temperature sensor type: Thermistor, Semitec 104NT-4-R025H42G
* Motor voltage: 24V
* Fan voltage: 5V (12V/24V regulator boards available)
* Filament Diameter: 1.75mm

## [Performance Characteristics](#performance-characteristics)

* Maximum ambient printing temperature (PLA): 40°C

## [Service Temperatures](#service-temperatures)

Note, these are maximum service temperatures of the components used and not a guaranteed operating temperature of the system

* Fan: 70°C (ambient temperature)
* Motor: 80°C (surface temperature)
* Gearbox: 85°C (surface temperature)
* Idler: 85°C (ambient temperature)

## [Fan Specification](#fan-specification)

### 2 wire fan

[![](../../pictures/E_fan_cable_2_wires_FV.png)](../../pictures/E_fan_cable_2_wires_FV.png)

* Wire Length: 130mm
* Rated Voltage: 5 VDC
* Rated Current: 0.14 A + 10% Max
* Noise Level: 33.6 dB (A)
* Weight: 7g
* Black Wire: Ground
* Red Wire: Positive

### 3 wire fan

[![](../../pictures/E_fan_cable_3_wires_FV.png)](../../pictures/E_fan_cable_3_wires_FV.png)

* Wire Length: 130mm
* Rated Voltage: 5 VDC
* Rated Current: 0.14 A + 10% Max
* Noise Level: 33.6 dB (A)
* Weight: 7g
* Black Wire: Ground
* Red Wire: Positive

## [Motor Specification & Diagrams](#motor-specification-diagrams)

[![](../../pictures/Motor_specs_V3_2.png)](../../pictures/Motor_specs_V3_2.png)

* Motor mass: 50 g
* Motor wire length: 40mm
* Phase number: 2 phases
* Rated voltage: 4.5 VDC
* Minimum recommended motor current: 0.45A Peak (0.318A RMS). Do not exceed 0.6A Peak (0.424A RMS).
* Resistance (20 °C): 7.5±10% Ω / Phase
* Holding torque: 75 mNm
* Detent torque: 5 mNm
* Rotate direction: ABCDA CW
* Step angle: 0.9°
* Rotor inertia: 7 gcm²

## [Heatsink Thermistor](#heatsink-thermistor)

[![](../../pictures/E-SEMITEC-MOLEX-ROTO_datasheet_1-01.png)](../../pictures/E-SEMITEC-MOLEX-ROTO_datasheet_1-01.png)

* Cartridge length: 10mm
* Cartridge diameter: 3mm
* Thermistor wire length: 70mm
* Temperature sensor type: Thermistor, Semitec 104NT-4-R025H42G

## [Filament Sensor](#filament-sensor)

[![](../../pictures/Action_button-01.png)](../../pictures/Action_button-01.png)

* Weight ≈ 14.4g
* Connector: JST SH SM04B-SRSS-TB(LF)(SN)
* Filament runout sensor
* Programmable action button
* Bi-color LED to show status:
  + Red - no filament detected
  + No Light - filament present
  + Blue - action button is pressed

## [Filament Sensor Wiring](#filament-sensor-wiring)

[![](../../pictures/Filament_sensor_wiring.webp)](../../pictures/Filament_sensor_wiring.webp)

* Green wire - Action Button
* Blue Wire - Filament Sensor
* Red - VCC (3.3V-5V)
* Black - GND

## [Maintenance](#maintenance)

* Do not remove the grease from the drive gears.
* Use a brush or compressed air to dislodge filament debris from hobb teeth.

## [Materials](#materials)

* Heatsink: Aluminium
* Gearbox: Steel, POM
* Idler: POM
* Bushings: Oilite
* Fixings: Steel

## [Volumes & Dimensions](#volumes-dimensions)

### Roto

[![](../../pictures/Roto_Dim._4597be30-801d-420f-8b0b-63149c77e7c3.svg)](../../pictures/Roto_Dim._4597be30-801d-420f-8b0b-63149c77e7c3.svg)

### Roto Sensored

[![](../../pictures/Roto_Smart_Dim._08e34d88-a55d-4fc2-b2bf-f77c88f6ce01.svg)](../../pictures/Roto_Smart_Dim._08e34d88-a55d-4fc2-b2bf-f77c88f6ce01.svg)

### Roto Bowden

[![](../../pictures/Roto_Bowden_Dim._af180054-60da-420d-8258-1af330b3028d.svg)](../../pictures/Roto_Bowden_Dim._af180054-60da-420d-8258-1af330b3028d.svg)

## [Assembly Guide](#assembly-guide)

Your upgrade kit will have the following components:

* 1 x Roto extruder assembly
* 1 x Roto fixings kit
* 1 x 3 or 2-wire 5V fan.
* 1 x filament sensor (Optional)
* 1 x Heatsink thermistor (Optional)
* 1 x Bowdapter (Optional)
* 1 x Extension cable kit

During this upgrade, you will need:

* 1 x 2.0mm hex key
* 1 x 1.5mm hex key

* Identify the M3x30 screw holding the heatsink, and unscrew it using a 2.0mm hex key.

[![](../../pictures/heatsink_screw_77ced0d1-28f8-47ba-9d72-624c16216bd5.svg)](../../pictures/heatsink_screw_77ced0d1-28f8-47ba-9d72-624c16216bd5.svg)

* Keep the screw for later usage.
* Carefully detach the Roto heatsink from the gearbox.

[![](../../pictures/detach_heatsink_1cedaa5b-4aff-4cb7-b840-f39c445a1048.svg)](../../pictures/detach_heatsink_1cedaa5b-4aff-4cb7-b840-f39c445a1048.svg)

* Place the filament sensor in its allocated place on the heatsink. (*skip if using standard or Bowden variants*)

[![](../../pictures/Place_sensor_4_2fc5a152-a17c-47b1-bb83-9d0bedb7e1f1.svg)](../../pictures/Place_sensor_4_2fc5a152-a17c-47b1-bb83-9d0bedb7e1f1.svg)

* Be mindful of the orientation!
* Identify the heatsink thermistor, and insert it all the way in its allocated place. (*skip if using standard or Bowden variants*)

[![](../../pictures/insert_heatsink_thermistor_ff4dc4e0-2f3f-4d05-8a27-5a734beff52f.svg)](../../pictures/insert_heatsink_thermistor_ff4dc4e0-2f3f-4d05-8a27-5a734beff52f.svg)

* Secure the heatsink's thermistor by tightening the M3x3 grub screw

[![](../../pictures/grub_screw_d2806ac4-11a3-43e7-9b1e-0ba82c419dfd.svg)](../../pictures/grub_screw_d2806ac4-11a3-43e7-9b1e-0ba82c419dfd.svg)

* Reattach the heatsink. Make sure that the heatsink is flush with the gearbox and there is no gap between them.

[![](../../pictures/place_sink_back_7aa3e348-f104-425f-9463-e04a2160373f.svg)](../../pictures/place_sink_back_7aa3e348-f104-425f-9463-e04a2160373f.svg)

* If the gap between the heatsink and the gearbox still exists, make sure that the gears are well alligned!
* Secure the heatsink by tightening the M3x30 screw using a 2.0mm hex key.

[![](../../pictures/tighten_heatsink_214dffcf-de50-47a9-9a55-89fe1be179e1.svg)](../../pictures/tighten_heatsink_214dffcf-de50-47a9-9a55-89fe1be179e1.svg)

* The thermistor cables should go through the gap located at the bottom of the heatsink.
* Zip-tie the heatsink's thermistor to the heatercore's cables to provide strain relief for the thermistor.
* Make sure that the Revo spring is attached to the top of the heatercore.

[![](../../pictures/insert_spring_core_fa905813-2efa-4781-b378-98257d971827.svg)](../../pictures/insert_spring_core_fa905813-2efa-4781-b378-98257d971827.svg)

* *This step is valid for both Roto and Roto Sensored.*
* Attach the hotside to the heatsink.

[![](../../pictures/attach_hotside._fb275fe8-f8f7-4cef-8508-587922a6b7e4.svg)](../../pictures/attach_hotside._fb275fe8-f8f7-4cef-8508-587922a6b7e4.svg)

* Screw the nozzle through the hotside and into the heatsink using only your fingers.

[![](../../pictures/screw_nozzle_0c2feef0-bf29-4c17-9e30-85531c2ad300.svg)](../../pictures/screw_nozzle_0c2feef0-bf29-4c17-9e30-85531c2ad300.svg)

* Place the 2/3-wire fan on the heatsink as shown below, and tighten it using M3x35 screws.

[![](../../pictures/Fan_mount_32ac147a-d29b-49a6-8d93-014b670dbbde.svg)](../../pictures/Fan_mount_32ac147a-d29b-49a6-8d93-014b670dbbde.svg)

* 3-wire fan goes with the Sensored Roto, and the 2-wire fan goes with the standard Roto.
  + This step is valid for both 2 and 3-wire fans.
  + Be mindful of the fan's orientation, the sticker should be placed towards the heatsink!
  + Mount the fan at a preferred angle, ensuring that its cables are positioned nearest to the wiring loom.
* Screw in the bowdaptor at the bottom of the heatsink (*bowden variant only*)

[![](https://cdn.shopify.com/s/files/1/0259/1948/8059/files/place_bowdapter_6c6b1cc3-fcef-47e3-9fcc-bde0bd30b4ac.svg?v=1741101548)](https://cdn.shopify.com/s/files/1/0259/1948/8059/files/place_bowdapter_6c6b1cc3-fcef-47e3-9fcc-bde0bd30b4ac.svg?v=1741101548)

## [Upgrade Guide](#upgrade-guide)

[Video](https://www.youtube.com/embed/_VfmMN_hClE)

## [Firmware/Printer Config](#firmware-printer-config)

### Basic option (Roto standard) SD Card Upload

* [Revo Roto Prusa EPROM commands](../../pictures/Revo-Roto-Firmware.gcode "revo roto firmware")
* If you are pairing the Revo Roto with a Prusa MK3/S/S+, make sure to install the latest E3D Revo firmware alongside the Revo Roto firmware

### Advanced option (Roto sensored) Full firmware flash

#### Prusa MK3

* [40W Version](../../pictures/MK3-E3DREVO_FW_3.14.0-ROTO-BETA1_MULTILANG.hex "40W firmware")
* [60W Version](../../pictures/MK3-E3DREVO_HF_60W_FW_3.14.0-ROTO-BETA1_MULTILANG.hex "60W firmware")

#### Prusa MK3S

* [40W Version](../../pictures/MK3S_MK3S_-E3DREVO_FW_3.14.0-ROTO-BETA1_MULTILANG.hex "40W version mk3s")
* [6](https://e3d-online.com/pages/cdn.shopify.com/s/files/1/0259/1948/8059/files/MK3S_MK3S_-E3DREVO_HF_60W_FW_3.14.0-ROTO-BETA1_MULTILANG_1.hex?v=1718723128)[0](https://e3d-online.com/pages/cdn.shopify.com/s/files/1/0259/1948/8059/files/MK3S_MK3S_-E3DREVO_HF_60W_FW_3.14.0-ROTO-BETA1_MULTILANG_1.hex?v=1718723128 "60W version mk3s")[W Version](../../pictures/MK3S_MK3S_-E3DREVO_HF_60W_FW_3.14.0-ROTO-BETA1_MULTILANG_1.hex)

The experimental menu is not activated by default on Prusa printers. To activate it, make sure to follow the official Prusa guide below: 

* [Experimental menu activation](https://e3d-online.com/pages/help.prusa3d.com/article/experimental-menu-mini-mini_264396)

Then, navigate to LCD menu -> Settings -> HW Setup -> Experimental, and make sure to turn off: 
**- ALTFAN det.**
**- E-cool mode**

## [Reference CAD](#reference-cad)

* [Roto Reference](https://www.printables.com/model/655950-e3d-roto-reference-cad)
* [Roto Part Cooling Duct](https://www.printables.com/model/661438-e3d-revo-roto-part-cooling-fan)
* [Roto Bowden Washers](https://www.printables.com/model/703284-roto-bowden-washers)

## [Compliance](#compliance)

Roto complies with the following standards:

* CE Marking
* RoHS Compliant
* REACH Compliant
