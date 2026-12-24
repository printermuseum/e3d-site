<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://e3d-online.com/pages/e3d-support-pz-probe from 2026-12-24. Text and pictures belong to E3D-Online Ltd.

# PZ Probe Standalone – E3D

![E3D](../../cdn/shop/files/E3D_logo_white_75ec2dec-f977-4e6e-8ced-21002beffd71.png)

Help Centre

## Table of Contents

* [Warning](#warning)
* [Features](#features)
* [Setup Guide](#setup-guide)
* [Troubleshooting](#troubleshooting)

## Warning

* Make sure to read this guide in its entirety before using PZ Probe.
* This product is rated to a maximum of 5V. Exceeding this voltage can lead to serious complications!
* This product is not plug and play.
* Damage to the printing bed is not included under warranty.
* Maximum ambient printing temperature: 75°C
* Check the back of the board for the batch number prior to installation to ensure you are setting up correctly.

## Features

* Impact trigger that simulates a switch and can replace Voron Tap and other Z-Probes.
* LED indicators
* Press button to select configurable presets
* IIR filter to increase noise immunity and noise rejection
* Support both UART and I2C communication protocol
* Voltage range of 3.3V-5V
* Reversed voltage protection
* Safety trigger during communications

The table below displays the minimum force (N) required to trigger the PZ Probe for the highlighted speeds.

| Preset | Threshold (Sensitivity) | Filter (Fc=260, F\_BW=50) | 300 mm/min | 500 mm/min | 700 mm/min | 900 mm/min | 12000 mm/min |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 5 | Off | 0.005 | FT | FT | FT | FT |
| 1 | 10 | Off | 0.005 | 0.005 | 0.015 | 0.020 | 0.130 |
| 2 | 15 | Off | 0.005 | 0.005 | 0.015 | 0.025 | 0.140 |
| 3 | 1 | Off | FT | FT | FT | FT | FT |
| 4 | 5 | On | 0.050 | 0.050 | 0.100 | 0.105 | 0.150 |
| 5 | 10 | On | 0.050 | 0.080 | 0.115 | 0.140 | 0.225 |
| 6 | 15 | On | NT | 0.080 | 0.115 | 0.110 | 0.280 |
| 7 | 1 | On | 0.010 | 0.045 | 0.090 | 0.100 | 0.145 |

FT = False Triggering

NT = Not Triggering

## Setup Guide

### General Notes

After successfully connecting and mounting the PZ Probe, as well as adding the code needed in the configuration, there are some important details about how the PZ Probe works and what impacts the performance:

* The more rigid the motion system that the PZ Probe is installed on, the better it will perform. This means, lower sensitivity and probing speeds can be used. Less rigid systems are more likely to not trigger and therefore usually require higher probing speeds.
* Vibrations from the motor and Z-axis moving is the most common cause for false triggering and so it is important to drop the motor current during probing as much as possible. This will also save damaging your bed if no triggering occurs.
* A useful way to test the PZ Probe while changing settings is to lightly tap the tip of the nozzle with a small metal ruler or pen. A yellow light will appear on the PZ Probe Board if a trigger is outputted. If you don't observe this behaviour, please check the troubleshooting guide.
* It is recommended when probing the bed, to probe when the nozzle temperature 50°C below the target temperature to avoid oozing. Plastic on the nozzle flat will result in poor probing repeatability and potentially result in a No Triggering failure mode.
* Probing speed is very important. Probing too slow will result in a No Triggering failure mode. Probing too quickly will result in inconsistent and inaccurate probing. See the troubleshooting section for more details. Accelerations and Jerk also has an impact on probing.
* The output signal (Trigger) from the PZ Probe board is an active low signal. This means that when idle it is high (5V/3.3V) and then triggered, the output signal does to 0V (GND).

### Connecting PZ Probe to your printer

The Heatsink is mounted as with a normal Voron Heatsink.

The heatsink has a "wire" with a 4 pin connector coming out of the central body, this will be referred as the flat flex.

The flat flex can then be routed through the cable channel and then connected to the PZ Probe Board.

Connect the flat flex to PZ Probe Board as in the image below. Ensure the black stiffener is facing up as in the image.

![Black stiffener connection diagram](../../pictures/Black_stifenner_V2.webp)

The PZ Probe Board can then be connected to the cable with the 7-pin connector as shown in the image below, To see the pinout of this connector, please see the "Pinout" tab later in the guide.

![Extension cable to PZ Board connection](../../pictures/Extension_cable_to_PZ_Board.webp)

The cable has four other connectors each with their own functions:

1. The EndStop connector - if you have an octopus board for example, this can plug straight into the endstop connector on the board.
2. UART connector - if you have a Raspberry Pi, this can be connected directly to the pin header of the Pi. See the tab "Configuration" > "Raspberry Pi with a Python script". This is an optional connector to plug in, and is only needed when configuring the preset settings.
3. UPDI Connector - This can be used to program the microcontroller using a UPDI programmer. In most cases, users will not use this connector.
4. I2C Connector - This can be used to configure the Preset settings with an alternative form of communication. This is the least preferred way of communication (UART is the recommended way).

![Piezo pinout diagram](../../pictures/piezo_pinout_V3_1_-01_bf912de6-f3f8-4411-8fbf-5768c281131f.webp)

### PZ Probe Board Mounting

The PZ Probe Board can be mounted in 2 different ways:

* It can be mounted using the mounting holes by securing it with the M2 machine screws provided, in a convenient location on the printer or setup. Since the area around the mounting holes is clear, they can also be drilled to accommodate M3 screws.

![PZ Probe mounting holes diagram](../../pictures/PIEZO-CONTROLLER-PCBA-Monting_holes_01-01-03-01_380711e7-1bc2-4af5-9238-de1290f430a8.svg)

If you are mounting the PZ Probe Board to Voron, you can mount the board on the X-carriage, using the modified 3D-printed parts:

[Printables: X-Carriage Printed Parts](https://www.printables.com/model/967076-e3d-pz-board-mount-voron-stealthburner "Printables X carriage printed parts")

![Stealthburner PZ Board mounting](../../pictures/Stealthburner_PZ_Board_2.webp)

* Attach double-sided tape (not provided) to the back of the PZ Probe Board, then place it in a convenient location on your printer or setup. You can break off the PCB's part with the M2 mounting holes by breaking the mouse bites - this is particularly useful for placing the PCB in a small area.

![PCB mouse bites diagram](../../pictures/PIEZO-CONTROLLER-PCBA-Mouse_Bites_02-01_e9b50d23-61d8-4823-8534-1c0bada811f5.svg)

### Firmware - Klipper

Before you start using PZ Probe, make sure to do the following changes to avoid any damage to your setup:

1. These settings have been tested on our setup, but they may vary slightly depending on your setup. Please use them as a starting point, and make sure to go through all the steps below. [Klipper Config](https://cdn.shopify.com/s/files/1/0259/1948/8059/files/Klipper_Configuration.cpp?v=1719234805 "Klipper Config")
2. During probing, reduce the current as much as possible without causing a stall. A good starting point is 40%, but lowering it further, if possible, will reduce the risk of damaging your bed. We have set our probing speed to 5 mm/s.
3. In our testing procedures, we used the Roto toolboard (pin: !roto\_tb). Make sure to correctly name it, as well as the other pins, according to your setup.
4. Probe and check. If you experience false or no triggering, follow the steps in the troubleshooting tab.

### Firmware - Duet

In Config.g add the following: [Config.g](https://cdn.shopify.com/s/files/1/0259/1948/8059/files/Config.g.txt?v=1738748857 "Duet config")

This is for Duet 3.6.0 onwards-Note that for G31, X and Y offset may need to be changed for your hotend. Z should be kept at 0.

You can now send commands via the command line as follows:

**To write:** M260.2 P1 S"STATUS\n"

Replace STATUS with any commands from the "Commands" section. \n is required at the end of the command.

**To read:** M261.2 P1 B10

The read command is rather limited as only a set number of bytes (B) can be read at anytime. So the command will need to be repeated several times and the B value may have to be changed to read the whole data packet received. All the values are returned in Hex, so these will need to be converted to ASCII to read the data externally outside of Duet. However, this provides a method of setting and reading the PZ-Probe controller with no additional hardware.

### Piezo Washer Mounting

* 1Nm of torque applied to a screw going through the PZ-Probe Washer to preload the Piezo sensor. Ensure the screw has thread locker once you have it up and running (note that it can cause embrittlement in ABS) – as the screw coming loose over time will result in inconsistent probing. The actual torque value can be different, keeping the torque consistent is key.
* PZ-Probe Washer should be placed between two hard, smooth surfaces, covering all the washer to provide more reliable triggering.
* If the washer is going between two surfaces with a mounting screw – ensure most of the load goes through this screw. Having multiple screws will result in reduced sensitivity. It's vital to have the Piezo element protruding from the mating surface to ensure the actuation is applied to the Piezo element and not the mating surface.
* An Example of using PZ-Probe Washer, between [Revo Roto and the carriage of a Voron Trident:](https://www.printables.com/model/1261764-roto-pz-probe-x-carriage-bracket)
  + There is a brass washer between the Pz-Probe Washer and the Roto. This provides a hard, flat surface against all the Piezo element to ensure as much of the force as possible is transferred across the whole Piezo sensor.
  + It can be beneficial to have a brass washer in between the carriage mount and the PZ-Probe Washer depending on the surface finish of the carriage.
  + The PZ-Probe washer must be protruding from the plastic face of the carriage to ensure that the Roto extruder actuates the Piezo element and not the plastic face of the carriage.

![PZ-Washer on Trident installation](../../pictures/PZ-Washer_on_Trident.webp)

## Troubleshooting

When the triggering of the PZ Board doesn't behave as expected, it is usually down to either false triggering or no triggering.

**False triggering** refers to the PZ Probe Board giving an output suggesting that the bed has been contacted, even though it hasn't.

**No triggering** refers to the PZ Probe Board giving no output despite contacting the bed.

### False Triggering

False triggering can be the result of one or both of the following:

* Sensitivity being set too high
* Too much noise (mechanical or electrical) from the printer

Sources of noise may come from:

* Motor vibrations
* Heatsink and/or part cooling fan(s)
* PWM signal from the heater
* Jerk/Acceleration settings that are too high for the Z-axis

We recommend the following resolutions:

* Reduce motor current during probing. Ideally, the motor current should be as low as possible without stalling the motors.
* Use the built-in filter - this can be particularly useful for noise from the fan or heater. Use "REPORT ADC" command via Arduino terminal to determine the frequency of the unwanted noise. Then, it can be filtered using the filtering settings. Refer to "Preset Settings" tab for more details.
* Decouple the fan wire away from the heater wire.
* Reduce sensitivity by increasing the threshold value - see the SET command in the Commands section for this.

Ensure that there is a short delay (around 200ms) added between X/Y movement and beginning of probing.

### No Triggering

No triggering can occur when plastic buildup on the nozzle tip interferes with probing, causing bed collisions because the PZ Board didn't get triggered.

We recommend the following resolutions:

* Make sure the black stiffener at the end of the flat flex is facing upwards.

![Black stiffener orientation](../../pictures/Black_stifenner_V2_cd8b35ac-69e1-47e6-b075-392fc2e58d50.webp)

* Increase the probing speed - this may be particularly important for less rigid motion systems. Optimum probing speeds are between 3-7mm/s, it can be pushed up to 20mm/s (only if the motor current is set as low as possible to avoid damaging the bed).
* Increase sensitivity by decreasing threshold. Refer to "Preset Settings" under "User Guide" tab for more details about the "threshold" parameter.
* Check extension wire continuity.

Make sure there is no plastic on the nozzle tip, as this can interfere with probing. For reliable probing, [clean the nozzle](../revo-nozzle-datasheet/index.html) before printing and set the nozzle temperature to 50°C below the print temperature.
