<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20201204024242/https://wiki.e3d-online.com/BigBox_Software from 2020-12-04. Text and pictures belong to E3D-Online Ltd.

# BigBox Software - E3D-Online

# BigBox Software

From E3D-Online

This Wiki is not looked after anymore :( Please navigate to
[e3d-online.dozuki.com](../../e3d-online.dozuki.com/README.md)
for up to date and improved documentation

## Contents

* [1 Marlin](#Marlin)
* [2 BigBox Slicer Profiles](#BigBox_Slicer_Profiles)
  + [2.1 Simplify3D](#Simplify3D)
  + [2.2 Slic3r](#Slic3r)
* [3 OctoPrint](#OctoPrint)
* [4 Where next?](#Where_next.3F)

## Marlin

Marlin is a firmware for RepRap 3D printers, the software that resides on the controller board and controls the input/output, voltage states, and movement of the 3D printer.

The firmware is available for download and is pre-configured for your BigBox including things like PID settings. We will periodically update this software as the need arises so consider subscribing to the repositories.

:   **[github.com/BigBox3D](https://github.com/BigBox3D)**

The source is configured for the current production state of the BigBox, you may have to alter it if you have a different setup. Have look at the branches for the four support setups.

For instructions on flashing the firmware read the [BigBox Firmware Flashing Guide](../BigBox_Firmware_Flashing_Guide/index.html "BigBox Firmware Flashing Guide").

We have precompiled version-specific firmware builds and uploaded them to GitHub [BigBox Marlin Firmware Releases](https://github.com/BigBox3D/Marlin/releases).

## BigBox Slicer Profiles

### [Simplify3D](https://www.simplify3d.com/)

Simplify3D profiles are available in our [Settings repository for Simplify3D](https://github.com/BigBox3D/Simplify3D) on GitHub.

### [Slic3r](http://slic3r.org/)

We have an alpha release of the BigBox Slic3r profile. It will work with all versions (Lite / Pro / Dual) but do note it is only for a single extruder.

[BigBox\_Slic3r\_config\_bundle.ini](https://dl.dropboxusercontent.com/u/54348751/BigBox_Slic3r_config_bundle.ini)

## OctoPrint

[OctoPrint](http://octoprint.org/) is a so called host software for 3D printers that controls your 3D printer and sends it the actual commands to do its job.

OctoPrint differs from existing host solutions in that its major focus is to provide a web interface that allows controlling the printer remotely from anywhere on the network or even the internet while offering the same responsiveness and feedback options available on native host applications like the ones listed above. In order to achieve this, OctoPrint makes heavy use of current web technologies and frameworks, such as AJAX and HTML5 web sockets.

OctoPrint was developed to be run on small embedded devices such as the popular [Raspberry Pi](https://www.raspberrypi.org/). It allows you to turn your existing 3D printer into a WiFi enabled one and untether it from your laptop or work station.

Please refer to the [BigBox OctoPrint Upgrade](../BigBox_OctoPrint_Upgrade/index.html "BigBox OctoPrint Upgrade") for instructions.

## Where next?

:   Home to the [BigBox Build Manual Main Index](../BigBox_Build_Manual/index.html "BigBox Build Manual")

Retrieved from ‘<https://wiki.e3d-online.com/index.php?title=BigBox_Software&oldid=6557>’
