<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20220401065103/https://wiki.e3d-online.com/Temperature_Sensor_Documentation from 2022-04-01. Text and pictures belong to E3D-Online Ltd.

# Temperature Sensor Documentation - E3D-Online

# Temperature Sensor Documentation

From E3D-Online

This Wiki is not looked after anymore :( Please navigate to
[e3d-online.dozuki.com](../../e3d-online.dozuki.com/README.md)
for up to date and improved documentation

[![](https://wiki.e3d-online.com/images/thumb/e/e8/Cartridge_Block_Drawing.png/300px-Cartridge_Block_Drawing.png)](../File_Cartridge_Block_Drawing.png/README.md)

Drawing of the new heater block type.

[![](https://wiki.e3d-online.com/images/thumb/4/41/Cartridge_E3D-v6_Assembly.png/300px-Cartridge_E3D-v6_Assembly.png)](https://wiki.e3d-online.com/File:Cartridge_E3D-v6_Assembly.png)

Drawing of E3D-v6 assembled using the new block type.

Before the move to cartridge based thermistors E3D-v6 Hotends made use of a screw and clamping washer to grip the thermistor in place. This works well once assembled, but can be fiddly to assemble and maintain.

From mid-June 2016 E3D Hotends will transition to using a standard cartridge-type format for temperature sensors. These will be available as Thermistor, PT100 or Thermocouple sensors.

Cartridge-sensors are to be used with an updated design of heater-block, into which the sensor cartridge is secured using a grub screw. The new cartridge-sensor heater-blocks are marginally larger than the previous clamping washer heater-blocks.

Cartridge-sensors are much faster to assemble, easier to maintain, and quicker to change to different sensor types. The new sensor format is also more robust and tolerant to abuse.

All E3D-v6 hotends will be supplied with the new style thermistor-cartridge, and the new heater-block into which these fit. PT100 and Thermocouple cartridges are also available as optional upgrades.

The 3mm diameter x 10mm length cartridge is fitted with a Molex Microfit 3.0 latched connector. There is an accompanying 1000mm cable with matching Molex connector supplied with each hotend.

## Contents

* [1 What are all these sensor types? Which one should I get?!](#What_are_all_these_sensor_types.3F_Which_one_should_I_get.3F.21)
  + [1.1 Thermistor](#Thermistor)
  + [1.2 PT100](#PT100)
  + [1.3 Thermocouple](#Thermocouple)
* [2 How to differentiate between Thermistor cartridges and PT100 cartridges?](#How_to_differentiate_between_Thermistor_cartridges_and_PT100_cartridges.3F)

# What are all these sensor types? Which one should I get?!

[![](https://wiki.e3d-online.com/images/thumb/4/48/Cartridge_Cable_and_Connectors.png/300px-Cartridge_Cable_and_Connectors.png)](https://wiki.e3d-online.com/File:Cartridge_Cable_and_Connectors.png)

Cartridge Cabling and Connectors.

[![](https://wiki.e3d-online.com/images/thumb/e/ec/Cartridge_Sensor_Lineup.png/300px-Cartridge_Sensor_Lineup.png)](https://wiki.e3d-online.com/File:Cartridge_Sensor_Lineup.png)

The three available cartridge sensors, Thermistor, PT100 and Thermocouple.

## Thermistor

If in doubt opt for the thermistor sensor type. These are supported by almost every 3D printer electronics and firmware and are easy to use. Our thermistor cartridges are based around the Semitec 104GT2 thermistor which is capable of sensing up to 300C - plenty hot for almost every printing material on the market.

Thermistors can be directly connected to most electronics to the thermistor input. Our hotends are supplied with a cable that connects to the thermistor-cartridge’s Molex connector. Thermistors do not have a polarity so it doesn’t matter which way around you connect the wires to your electronics.

Details on how to configure your firmware to use this thermistor can be found within the v6 documentation. [http://wiki.e3d-online.com/wiki/E3D-v6\_Assembly#Configure\_Firmware\_.28Easy.21.29](../wiki/E3D-v6_Assembly/README.md#Configure_Firmware_.28Easy.21.29)

## PT100

If you have a desire for high performance temperature sensing you may wish to use the [PT100 Sensor](http://e3d-online.com/PT100) cartridge. PT100 sensors are more accurate than thermistors and capable of sensing much higher temperatures - higher than the melting point of the aluminium block provided as standard. Higher temperature heater blocks are available on request.

PT100 sensors are not supported by most electronics by default and require a separate [PT100 Amplifier Board](http://e3d-online.com/PT100-Amplifier-Board) to convert the signal from the PT100 sensor into an electrical signal your controller board can understand. Please refer to the [E3D PT100 Amplifier Documentation](../E3D_PT100_Amplifier_Documentation/index.html "E3D PT100 Amplifier Documentation").

Boards that do support PT100 sensors without an amplifier board include:

* Ultimaker 2 electronics
* Duet Wifi and Duet Ethernet, with PT100 daughter board [[[1]](https://duet3d.com/wiki/Connecting_PT100_temperature_sensors)]
* Duet 0.6 and 0.8.5, with third-party digital PT100 interface board [[[2]](https://duet3d.com/wiki/Connecting_PT100_temperature_sensors)]

## Thermocouple

Thermocouples are for specific applications, electronics or setups that need a thermocouple. In general if you are looking for a higher performance sensor the PT100 is a better option. [Thermocouple Cartridges](http://e3d-online.com/Type-K-thermocouple-cartridge) are capable of reaching very high temperatures, more than hot enough to process any plastic.

Thermocouples are not supported by most electronics by default and require a separate [Thermocouple Amplifier Board](../../../External-Thermocouple-Board-v1.0/README.md) to convert the signal from the thermocouple into an electrical signal your controller board can understand. Please refer to the Thermocouple Documentation: <http://reprap.org/wiki/ExtThermoCouple_1.0>

Duet series electronics does not support analog thermocouple amplifiers, but supports digital thermocouple interface boards instead. See [[[3]](https://duet3d.com/wiki/Connecting_thermocouples)].

# How to differentiate between Thermistor cartridges and PT100 cartridges?

[![](https://wiki.e3d-online.com/images/thumb/0/06/PT100_vs_Thermistor.png/300px-PT100_vs_Thermistor.png)](https://wiki.e3d-online.com/File:PT100_vs_Thermistor.png)

PT100 sensors have double the length of flying lead compared to thermistors.

The two sensors are extremely visually similar, however the PT100 sensor has longer lead wires between the cartridge and the connector.

In future batches PT100 sensor cartridges will be manufactured using red insulation on the lead wires, with thermistors continuing to be made with blue insulation.

[![](https://wiki.e3d-online.com/images/thumb/0/0d/Thermocouple_Cartridge.gif/300px-Thermocouple_Cartridge.gif)](https://wiki.e3d-online.com/File:Thermocouple_Cartridge.gif)

Thermocouples are visually distinct.

Thermocouples are easily identified by their white with black stripe glass fibre braided lead wire and do not have a molex connector, but are instead supplied with a 1m long continuous lead, and fork terminals.

Retrieved from ‘<https://wiki.e3d-online.com/index.php?title=Temperature_Sensor_Documentation&oldid=7048>’
