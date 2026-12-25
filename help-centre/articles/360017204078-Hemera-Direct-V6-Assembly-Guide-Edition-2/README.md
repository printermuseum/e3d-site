<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20251010223242/https://e3d-online.zendesk.com/hc/en-us/articles/360017204078-Hemera-Direct-V6-Assembly-Guide-Edition-2 from 2025-10-10. Text and pictures belong to E3D-Online Ltd.

# Hemera Direct V6 Assembly Guide (Edition 2) – E3D Help Centre

# [Safety Caution](#h_01F2KF0JGQ8NEV9A4JXZBC0DXN)

* Be aware of your electronics. Don't work on your printer while it is plugged in or turned on.
* Be aware when you heat up your new hotend not to burn yourself on the heater block nozzle or heater cartridge.
* The standard Hemera is capable of printing up to 300°C, do not exceed these temperatures unless you have replaced the relevant components. Please see [Hemera Max Temperature Rating Guide](../360018487837-Hemera-Maximum-Temperature-Upgrade-Path/README.md) for more information.
* The firmware modification is not optional it is a mandatory step, Please see [Hemera Firmware Guides](../../sections/360004784218-Hemera-Firmware-Guide/README.md)
* Make sure you have ordered and received the correct voltage heater and fan to match the power supply of your printer. All of our current heater cartridges should have the voltage and wattage laser engraved on the cartridge.
* Connecting 12v parts to a 24v power supply can result in overheating, component damage, or fire. If you are unsure double check the rating on your power supply.
* Your HotEnd and your printer are your responsibility. We cannot be held responsible for damages caused by the use, misuse or abuse of our products.

# [Kit Includes](#h_01F2KF1BD7SE9EQWXJ1P7W4M11)

![Whats_in_the_box.svg](../../pictures-and-files/360016209417-Whats_in_the_box.svg)

|  |  |  |
| --- | --- | --- |
| [A. 2x Extension cable](https://e3d-online.com/products/fan-thermistor-molex-connector-cable?_pos=1&_sid=aa296039d&_ss=r) | [F. 1x M3 grubscrew](../../../products/e3d-hemera-fixings-kit/README.md) | [K. 1x V6 nozzle](https://e3d-online.com/collections/nozzles/products/v6-nozzles) |
| [B. 1x Thermistor cartridge](../../../products/thermistor-cartridge/README.md) | [G. 1x M3 dome head screw](../../../products/e3d-hemera-fixings-kit/README.md) | [L. 1x Hemera HeatBreak](../../../products/e3d-hemera-heatbreak/README.md) |
| [C. 1x Heater cartridge](https://e3d-online.com/products/standard-heater-cartridge?_pos=2&_sid=6c6c29c9f&_ss=r) | [H. 4x self-tapping screws](../../../products/e3d-hemera-fixings-kit/README.md) | [M. 1x Thermal paste](https://e3d-online.com/products/thermal-compound-paste?_pos=1&_sid=ea6766aeb&_ss=r) |
| [D. 1x 404010 fan](https://e3d-online.com/products/e3d-hemera-fan?_pos=2&_sid=c867418cc&_ss=r) | [I. 4x M3 x 8 mount screw](../../../products/e3d-hemera-fixings-kit/README.md) | [N. 1x V6 HeaterBlock](../../../products/v6-heaterblock-for-sensor-cartridges/README.md) |
| [E. 1x Hemera coldside](https://e3d-online.com/collections/hotends/products/e3d-hemera-direct-kit-1-75mm) | [J. 4 x M3 square nut](../../../products/e3d-hemera-fixings-kit/README.md) | [O. 1x Silicone sock](../../../products/v6-silicone-socks-pack-of-3/README.md) |

# [Assembly](#h_01F2KF2AMX298DAJTGHDC7VYCB)

![nozzle_orientation_v2.svg](../../pictures-and-files/360016091818-nozzle_orientation_v2.svg)

1. Screw the nozzle into the heater block, ensure this is done from the side with 3 holes otherwise the assembly will fail later on.

The above image shows the same step from different perspectives. 

![Insert_heatbreak_bigger.svg](../../pictures-and-files/360016184178-Insert_heatbreak_bigger.svg)

2. Screw the Hemera HeatBreak into the V6 HeaterBlock, aim to have the top of the HeatBreak thread flush with the top of the HeaterBlock.

![check_nozzle_break_positon.png](../../pictures-and-files/360016114557-check_nozzle_break_positon.png)

Before moving onto the next step check that the nozzle and break are in the correct position as per the above images.

If the nozzle is fastened up against the HeaterBlock at this stage you will run a significant risk of not creating a seal during the hot tightening process which will lead to molten plastic leaking from the assembly.

![Insert_thermistor.svg](../../pictures-and-files/360016188078-Insert_thermistor.svg)

3. Slide the thermistor into the HeaterBlock fastening it with an M3 grub screw.

Be careful not to over tighten as you will risk crushing the internal glass bead. 

![Insert_Heater_Cartridge.svg](../../pictures-and-files/360016115277-Insert_Heater_Cartridge.svg)

4. Slide in the HeaterCartridge and fasten with the M3 Dome head screw.

Deformation of the HeaterBlock is to be expected and ensures good surface area contact for efficient thermal transfer.

Before installing the heater cartridge it’s a good idea to double-check you are using the correct heater for the power supply you are using. The cartridge should be engraved with both the voltage and wattage, but it’s still worth double-checking with a multimeter:

**-** A 12V 30W heater cartridge will read between 4.2 - 5.7 Ω.
**-** A 12V 40W heater cartridge will read between 3.1 - 3.8 Ω.

**-** A 24V 30W heater cartridge will read between 16.7 - 22.6 Ω.
**-** A 24V 40W heater cartridge will read between 12.3 - 15.1 Ω.

If your heater cartridge is reading out of specification contact
support@e3d-online.com, **do not** attempt to heat up the heater cartridge if the reading is unexpected.

![apply_paste.svg](../../pictures-and-files/360016149457-apply_paste.svg)

5. Apply thermal paste to the long section of the HeatBreak only.

Do **not** apply the paste to the hot (short) section of the HeatBreak.

If you have run out of thermal paste or are performing maintenance replacement paste can be purchased here. Alternatively, any CPU thermal paste can be used.

![screw_in_hotside_2.svg](../../pictures-and-files/360016223738-screw_in_hotside_2.svg)

6. Screw the V6 HotSide into the Hemera Main assembly, there is no need to over-torque this. Finger tight is sufficient.

![attach_fan.svg](../../pictures-and-files/360016160477-attach_fan.svg)

7. Screw the fan into the heatsink using x2 self-tapping screws.

![connect_extension_wires_thicker.svg](../../pictures-and-files/360016070038-connect_extension_wires_thicker.svg)

8. Connect the extension wires to both the thermistor and fan, this provides additional length making it easier to connect to your mainboard, whilst providing a quick release for maintenance or replacements.

![Insert_PTFE.svg](../../pictures-and-files/360016175717-Insert_PTFE.svg)

9. Insert the collet and PTFE tube into the top of the HeatSink. Unlike some of our other products a retaining clip is not required.

The length of PTFE tube is not important and is down to your personal preference, however, try to leave it long enough to be able to remove it for occasional maintenance.

![Insert_Stepper_option_1.svg](../../pictures-and-files/360016244878-Insert_Stepper_option_1.svg)

![Insert_stepper_alt.svg](../../pictures-and-files/360016176697-Insert_stepper_alt.svg)

10. Insert the step motor cable into the top of the stepper motor.

If you find the stepper motor is making a buzzing sound and not rotating properly the coil pairs are not matched up, the simplest fix for this is to switch the two middle wires around as shown in the second picture.

# [Hot Tightening](#h_01F2KF3CK08PQC1ZXAK63HGVP6)

![Hot_tighten.svg](../../pictures-and-files/360016464738-Hot_tighten.svg)

11. Hot tightening is the last mechanical step and is essential in order to seal the nozzle and heatbreak together ensuring molten plastic doesn't leak out of the HotEnd in use.

Using the printers control software or LCD set the temperature to 300°C and wait for roughly one minute for all the components to equalise in temperature.

Gently tighten the nozzle whilst holding the heater block still with a spanner to tighten the nozzle.

You want to aim for 2Nm of torque on the nozzle.

The Hemera Direct assembly is now complete before use please visit the [firmware guides](../../sections/360004784218-Hemera-Firmware-Guide/README.md) on how to set up your Printer board for use with Hemera.
