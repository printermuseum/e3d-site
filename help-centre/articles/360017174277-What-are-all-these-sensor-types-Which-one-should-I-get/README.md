<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20250920072601/https://e3d-online.zendesk.com/hc/en-us/articles/360017174277-What-are-all-these-sensor-types-Which-one-should-I-get from 2025-09-20. Text and pictures belong to E3D-Online Ltd.

# What are all these sensor types? Which one should I get? – E3D Help Centre

# [Thermistor](#h_01F08VDDTM7SE7EC1R3XNA7V0Q)

![Thermistor Cartridge](https://cdn.shopify.com/s/files/1/0259/1948/8059/products/thermistor-Detail_large.jpg?v=1587633504)

If in doubt opt for the thermistor sensor type. These are supported by almost every 3D printer electronics and firmware and are easy to use. Our thermistor cartridges are based around the Semitec 104NT thermistor which is capable of sensing up to 300C - plenty hot for almost every printing material on the market.

Thermistors can be directly connected to most electronics to the thermistor input. E3D HotEnds are supplied with an extension cable that connects to the thermistor cartridge’s Molex connector.

Thermistors do not have a polarity so it doesn’t matter which way round you connect the wires to your electronics.

Details on how to configure your firmware to use this thermistor can be found within the [V6 Firmware Guides](https://e3d-online.dozuki.com/Topic/V6_Firmware_Guides).

[Datasheet](https://atcsemitec.co.uk/wp-content/uploads/2019/01/Semitec-NT-4-Glass-NTC-Thermistor.pdf)

|  |  |
| --- | --- |
| Wire length | 50mm |
| Wire colour | Blue |
| Cartridge Length | 15mm |
| Cartridge Diameter | 3mm |
| Cartridge material | Stainless steel (current) Brass (past) |
| Connector | Molex Microfit 3.0 |
| Sensor element | Semitec 104NT-4- R025H42G |
| max rating | 300°C |

# [PT100](#h_01F08VDRXX9X1ZPS87402AYY7K)

![PT100.jpg](../../pictures-and-files/360016313238-PT100.jpg)

If you have a desire for high-performance temperature sensing you may wish to use the <http://e3d-online.com/PT100> cartridge. PT100 sensors are more accurate than thermistors and capable of sensing much higher temperatures - higher than the melting point of the aluminium block provided as standard. Higher temperature heater blocks are available on request.

PT100 sensors are not supported by most electronics by default and require a separate [http://e3d-online.com/PT100-Amplifier-Bo...](http://e3d-online.com/PT100-Amplifier-Board "http://e3d-online.com/PT100-Amplifier-Board") to convert the signal from the PT100 sensor into an electrical signal your controller board can understand. Please refer to the [E3D PT100 Amplifier Documentation](../../../gone-from-the-shop/other-hosts/e3d-online.dozuki.com/Wiki/E3D_PT100_Amplifier_Documentation/README.md).

Boards that do support PT100 sensors without an amplifier board include:

- Ultimaker 2 electronics

- Duet Wifi and Duet Ethernet, with PT100 daughter board [https://duet3d.com/wiki/Connecting\_PT100...](https://duet3d.com/wiki/Connecting_PT100_temperature_sensors "https://duet3d.com/wiki/Connecting_PT100_temperature_sensors")

- Duet 0.6 and 0.8.5, with third-party digital PT100 interface board [https://duet3d.com/wiki/Connecting\_PT100...](https://duet3d.com/wiki/Connecting_PT100_temperature_sensors "https://duet3d.com/wiki/Connecting_PT100_temperature_sensors")

Datasheet: <https://www.heraeus.com/media/media/hne/datasheets/m_sensors/en_10/m_222_e.pdf>

|  |  |
| --- | --- |
| Wire length | 100mm |
| Wire colour | Red |
| Cartridge Length | 15mm |
| Cartridge Diameter | 3mm |
| Cartridge material | Stainless steel (current) Brass (past) |
| Connector | Molex Microfit 3.0 |
| Sensor element | Heraeus M222 Class B |
| max rating | 500°C |

![PT1000 Temperature Sensor](https://cdn.shopify.com/s/files/1/0259/1948/8059/products/pt1000-Detail_large.jpg?v=1587637061)

PT1000's are RTD temperature sensors like PT100’s but **do not** require an additional amplifier board, meaning they can be connected to your pre-existing temperature sensing pin using a 4.7k pullup resistance. Due to the different nominal resistance, *readings*for Pt1000 sensors are higher by a factor of 10 compared to Pt100 sensors making them less sensitive to unwanted resistance from the wire and or connector.

Datasheet: <https://www.heraeus.com/media/media/hne/datasheets/m_sensors/en_10/m_222_e.pdf>

|  |  |
| --- | --- |
| Wire length | 100mm |
| Wire colour | Black |
| Cartridge Length | 15mm |
| Cartridge Diameter | 3mm |
| Cartridge material | Stainless steel (current) |
| Connector | Molex Microfit 3.0 |
| Sensor element | Heraeus M222 Class B |
| max rating | 500°C |

![Type K Thermocouple Cartridge](https://cdn.shopify.com/s/files/1/0259/1948/8059/products/type-k-thermocouple-detail_large.jpg?v=1588328714)

Thermocouples are for specific applications, electronics or setups that need a thermocouple. In general if you are looking for a higher performance sensor the PT100 is a better option. [http://e3d-online.com/Type-K-thermocoupl...](http://e3d-online.com/Type-K-thermocouple-cartridge "http://e3d-online.com/Type-K-thermocouple-cartridge") are capable of reaching very high temperatures, more than hot enough to process any plastic.

Thermocouples are not supported by most electronics by default and require a separate [http://e3d-online.com/External-Thermocou...](../../../gone-from-the-shop/External-Thermocouple-Board-v1.0/index.html "http://e3d-online.com/External-Thermocouple-Board-v1.0") to convert the signal from the thermocouple into an electrical signal your controller board can understand. Please refer to the Thermocouple Documentation: [http://reprap.org/wiki/ExtThermoCouple\_1...](http://reprap.org/wiki/ExtThermoCouple_1.0 "http://reprap.org/wiki/ExtThermoCouple_1.0")

The Duet series of electronics do not support analog thermocouple amplifiers, but supports digital thermocouple interface boards instead. See [https://duet3d.com/wiki/Connecting\_therm...](https://duet3d.com/wiki/Connecting_thermocouples "https://duet3d.com/wiki/Connecting_thermocouples").

|  |  |
| --- | --- |
| Wire length | 1000mm |
| Wire colour | White |
| Cartridge Length | 15mm |
| Cartridge Diameter | 3mm |
| Cartridge material | Stainless steel (current) |
| Connector | Fork terminal |
| Sensor element | 0.2mm welded bead |
| max rating | 500°C |
