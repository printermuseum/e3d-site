<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20201111223543/https://e3d-online.dozuki.com/Wiki/Temperature_Sensor_Documentation from 2020-11-11. Text and pictures belong to E3D-Online Ltd.

# Temperature Sensor Documentation - E3D-Online

All current HotEnds (except Cyclops) are compatible with the cartridge-style temperature sensors we sell on our store. All kits come with the standard thermistor cartridge. The 3mm diameter x 10mm length cartridge is fitted with a Molex Microfit 3.0 latched connector. There is an accompanying 1000mm cable with matching Molex connector supplied with each hotend.

![Block Image](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/PMikZKEccheqsWP2.standard)

If in doubt opt for the thermistor sensor type. These are supported by almost every 3D printer electronics and firmware and are easy to use. Our thermistor cartridges are based around the Semitec 104GT2 thermistor which is capable of sensing up to 300C - plenty hot for almost every printing material on the market.

Thermistors can be directly connected to most electronics to the thermistor input. Our hotends are supplied with a cable that connects to the thermistor-cartridge’s Molex connector. Thermistors do not have a polarity so it doesn’t matter which way around you connect the wires to your electronics.

Details on how to configure your firmware to use this thermistor can be found within the [V6 Firmware Guides](https://e3d-online.dozuki.com/Topic/V6_Firmware_Guides).

![Block Image](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/SMrt4IqHU2oeJtUB.standard)

If you have a desire for high-performance temperature sensing you may wish to use the <http://e3d-online.com/PT100> cartridge. PT100 sensors are more accurate than thermistors and capable of sensing much higher temperatures - higher than the melting point of the aluminium block provided as standard. Higher temperature heater blocks are available on request.

PT100 sensors are not supported by most electronics by default and require a separate [http://e3d-online.com/PT100-Amplifier-Bo...](http://e3d-online.com/PT100-Amplifier-Board "http://e3d-online.com/PT100-Amplifier-Board") to convert the signal from the PT100 sensor into an electrical signal your controller board can understand. Please refer to the [E3D PT100 Amplifier Documentation](../E3D_PT100_Amplifier_Documentation/README.md).

Boards that do support PT100 sensors without an amplifier board include:

* Ultimaker 2 electronics
* Duet Wifi and Duet Ethernet, with PT100 daughter board [https://duet3d.com/wiki/Connecting\_PT100...](https://duet3d.com/wiki/Connecting_PT100_temperature_sensors "https://duet3d.com/wiki/Connecting_PT100_temperature_sensors")
* Duet 0.6 and 0.8.5, with third-party digital PT100 interface board [https://duet3d.com/wiki/Connecting\_PT100...](https://duet3d.com/wiki/Connecting_PT100_temperature_sensors "https://duet3d.com/wiki/Connecting_PT100_temperature_sensors")

![Block Image](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/UXcTvMEoTKLvKagg.standard)

Thermocouples are for specific applications, electronics or setups that need a thermocouple. In general if you are looking for a higher performance sensor the PT100 is a better option. [http://e3d-online.com/Type-K-thermocoupl...](http://e3d-online.com/Type-K-thermocouple-cartridge "http://e3d-online.com/Type-K-thermocouple-cartridge") are capable of reaching very high temperatures, more than hot enough to process any plastic.

Thermocouples are not supported by most electronics by default and require a separate [http://e3d-online.com/External-Thermocou...](../../../../External-Thermocouple-Board-v1.0/index.html "http://e3d-online.com/External-Thermocouple-Board-v1.0") to convert the signal from the thermocouple into an electrical signal your controller board can understand. Please refer to the Thermocouple Documentation: [http://reprap.org/wiki/ExtThermoCouple\_1...](http://reprap.org/wiki/ExtThermoCouple_1.0 "http://reprap.org/wiki/ExtThermoCouple_1.0")

Duet series electronics does not support analog thermocouple amplifiers, but supports digital thermocouple interface boards instead. See [https://duet3d.com/wiki/Connecting\_therm...](https://duet3d.com/wiki/Connecting_thermocouples "https://duet3d.com/wiki/Connecting_thermocouples").

![Block Image](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/VdUY3X1LAGHaaYPf.standard)

The two sensors are extremely visually similar, however the PT100 sensor has longer lead wires between the cartridge and the connector.

In future batches PT100 sensor cartridges will be manufactured using red insulation on the lead wires, with thermistors continuing to be made with blue insulation.

![Block Image](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/LBPaAZq1Ut6qYRCe.standard)

Thermocouples are easily identified by their white with black stripe glass fibre braided lead wire and do not have a molex connector, but are instead supplied with a 1m long continuous lead, and fork terminals.
