<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20201204013533/https://wiki.e3d-online.com/BigBox_Firmware_Flashing_Guide from 2020-12-04. Text and pictures belong to E3D-Online Ltd.

# BigBox Firmware Flashing Guide - E3D-Online

# BigBox Firmware Flashing Guide

From E3D-Online

This Wiki is not looked after anymore :( Please navigate to
[e3d-online.dozuki.com](../../e3d-online.dozuki.com/README.md)
for up to date and improved documentation

NEVER try to flash the firmware while the printer is printing!

Also disconnect any other processes accessing the printer like OctoPrint or any other host applications!

Do NOT cut the power while flashing this can damage your RUMBA board!

## Contents

* [1 Flashing a new firmware](#Flashing_a_new_firmware)
  + [1.1 Determining your BigBox version](#Determining_your_BigBox_version)
  + [1.2 Connecting to the BigBox](#Connecting_to_the_BigBox)
    - [1.2.1 Without OctoPrint/OctoPi upgrade](#Without_OctoPrint.2FOctoPi_upgrade)
    - [1.2.2 With OctoPrint/OctoPi upgrade](#With_OctoPrint.2FOctoPi_upgrade)
  + [1.3 Flashing on Windows](#Flashing_on_Windows)
    - [1.3.1 Driver Installation](#Driver_Installation)
    - [1.3.2 Flashing a new firmware](#Flashing_a_new_firmware_2)
  + [1.4 Flashing on OS X (Mac)](#Flashing_on_OS_X_.28Mac.29)
  + [1.5 Flashing on Linux](#Flashing_on_Linux)
  + [1.6 Flashing on an RaspberryPi/OctoPi](#Flashing_on_an_RaspberryPi.2FOctoPi)
  + [1.7 Flashing with "Firmware Updater" (OctoPrint plugin)](#Flashing_with_.22Firmware_Updater.22_.28OctoPrint_plugin.29)
    - [1.7.1 Installing and setting up "Firmware Updater"](#Installing_and_setting_up_.22Firmware_Updater.22)
    - [1.7.2 Flashing a new firmware](#Flashing_a_new_firmware_3)
  + [1.8 Flashing with "BigBox Firmware" (Octoprint plugin)](#Flashing_with_.22BigBox_Firmware.22_.28Octoprint_plugin.29)
    - [1.8.1 Installing and setting up "BigBox Firmware"](#Installing_and_setting_up_.22BigBox_Firmware.22)
    - [1.8.2 Flashing a new firmware](#Flashing_a_new_firmware_4)
* [2 Building from source and flashing](#Building_from_source_and_flashing)
  + [2.1 Arduino IDE Setup](#Arduino_IDE_Setup)
  + [2.2 Install additional libaries](#Install_additional_libaries)
  + [2.3 Get the source code](#Get_the_source_code)
  + [2.4 Setting up the Arduino project](#Setting_up_the_Arduino_project)
* [3 After flashing a new firmware](#After_flashing_a_new_firmware)
  + [3.1 Troubleshooting](#Troubleshooting)

# Flashing a new firmware

Firmwares for the BigBox come as hex files.

The official source for firmware images is the release page of the official source repository: [BigBox Firmware Releases](https://github.com/BigBox3D/Marlin/releases).

Flashing a new firmware may reset your stored settings and it is recommended to reset the settings too. So if you changed specific values like E steps, other steps settings, or other settings which can be stored be sure to note them down **before** you flash a new firmware.

## Determining your BigBox version

To determine which version of the BigBox go to [BigBox Version Overview](../BigBox_Version_Overview/index.html "BigBox Version Overview").

## Connecting to the BigBox

You don't have to change anything on the RUMBA board in order to flash a new firmware!

The box should be switched on!

### Without OctoPrint/OctoPi upgrade

To connect to your BigBox use the USB port on the backside of the box. For this you need an USB cable with a Type B plug on one end.

[![USB Connection.JPG](https://wiki.e3d-online.com/images/thumb/e/e4/USB_Connection.JPG/300px-USB_Connection.JPG)](https://wiki.e3d-online.com/File:USB_Connection.JPG)

### With OctoPrint/OctoPi upgrade

If you have the upgrade there is no USB port on the backside of your box but only a network port which cannot be used to flash a new firmware.

If you don't want to flash from your OctoPi as described in [#Flashing with OctoPrint plugin](#Flashing_with_OctoPrint_plugin) then you have to open the electronics cover on the bottom inside the box. On the front left side of the RUMBA is the USB port where the RaspberryPI is connected to.

To connect to your RUMBA temporarily for flashing you have to unplug the RPi from the RUMBA, the blue cable in the picture. Then you can connect your PC to that port. For this you need an USB cable with a Mini-B plug on one end.

[![Blue usb mini.jpg](https://wiki.e3d-online.com/images/thumb/b/b8/Blue_usb_mini.jpg/300px-Blue_usb_mini.jpg)](../File_Blue_usb_mini.jpg/README.md)

## Flashing on Windows

### Driver Installation

The Windows driver for the RUMBA board can be downloaded from the RepRap wiki:

:   <http://reprap.org/wiki/RUMBA#RUMBA_USB_Driver_for_Windows>

[![](https://wiki.e3d-online.com/images/thumb/4/4e/Windows_RUMBA_Drivers_extracted.png/300px-Windows_RUMBA_Drivers_extracted.png)](https://wiki.e3d-online.com/File:Windows_RUMBA_Drivers_extracted.png)

Windows RUMBA Drivers extracted

Download the ZIP file, extract the installer and run it. Follow the installer steps until completion accepting any default options.

[![](https://wiki.e3d-online.com/images/thumb/6/60/Windows_RUMBA_Drivers_installation_1.png/300px-Windows_RUMBA_Drivers_installation_1.png)](https://wiki.e3d-online.com/File:Windows_RUMBA_Drivers_installation_1.png)

Windows RUMBA Drivers installation 1

[![](https://wiki.e3d-online.com/images/thumb/c/ca/Windows_RUMBA_Drivers_installation_2.png/300px-Windows_RUMBA_Drivers_installation_2.png)](https://wiki.e3d-online.com/File:Windows_RUMBA_Drivers_installation_2.png)

Windows RUMBA Drivers installation 2

### Flashing a new firmware

[![](https://wiki.e3d-online.com/images/thumb/1/1b/Windows_Device_Manager_connected_RUMBA.png/300px-Windows_Device_Manager_connected_RUMBA.png)](https://wiki.e3d-online.com/File:Windows_Device_Manager_connected_RUMBA.png)

Windows Device Manager connected RUMBA

After you installed the driver and connect the RUMBA over USB it should be listed in the device manager.

Take note of the COM port.

[![](https://wiki.e3d-online.com/images/f/f5/Windows_XLoader.png)](https://wiki.e3d-online.com/File:Windows_XLoader.png)

Windows XLoader

Get [XLoader](http://russemotto.com/xloader/XLoader.zip), unzip then start it.

[![](https://wiki.e3d-online.com/images/7/71/Windows_XLoader_setup.png)](https://wiki.e3d-online.com/File:Windows_XLoader_setup.png)

Windows XLoader setup

Point it to the desired hex file you want to flash, select the appropriate device for the RUMBA (Mega(ATMEGA2560)), the COM port you noted in the device manager and the correct BAUD rate (115200).

[![](https://wiki.e3d-online.com/images/1/13/Windows_XLoader_uploading.png)](https://wiki.e3d-online.com/File:Windows_XLoader_uploading.png)

Windows XLoader uploading

Click "Upload" and if everything goes right your new firmware will be flashed to the RUMBA.

[![](https://wiki.e3d-online.com/images/2/20/Windows_XLoader_finished.png)](https://wiki.e3d-online.com/File:Windows_XLoader_finished.png)

Windows XLoader finished

After writing and if all went well the screen will look like this.

After process is complete the RUMBA automatically resets and starts up.

To complete the process go to [#After flashing a new firmware](#After_flashing_a_new_firmware) and follow the steps there!

## Flashing on OS X (Mac)

Get [HexUploader](http://paulkaplan.me/HexUploader/) and start it.

[![](https://wiki.e3d-online.com/images/thumb/9/90/HexUploader_setup.png/300px-HexUploader_setup.png)](https://wiki.e3d-online.com/File:HexUploader_setup.png)

HexUploader setup

Select the appropriate device for the RUMBA (Mega - ATMega 2560), the "Serial Port" (usbmodem1421 in my case) and the correct "Baud Rate" (115200)

[![](https://wiki.e3d-online.com/images/thumb/8/82/HexUploader_file_selection.png/300px-HexUploader_file_selection.png)](https://wiki.e3d-online.com/File:HexUploader_file_selection.png)

HexUploader file selection

Click "Upload a Hex File" and select the desired hex file you want to flash and click "Open".

[![](https://wiki.e3d-online.com/images/thumb/9/97/HexUploader_writing.png/300px-HexUploader_writing.png)](https://wiki.e3d-online.com/File:HexUploader_writing.png)

HexUploader writing

HexUploader writes the the file to the RUMBA board.

[![](https://wiki.e3d-online.com/images/thumb/4/49/HexUploader_finished.png/300px-HexUploader_finished.png)](https://wiki.e3d-online.com/File:HexUploader_finished.png)

HexUploader finished

After writing it will verify the upload and if all went well the screen will look like this.

After process is complete the RUMBA automatically resets and starts up.

To complete the process go to [#After flashing a new firmware](#After_flashing_a_new_firmware) and follow the steps there!

## Flashing on Linux

To flash from Linux you can use the console and "avrdude". avrdude is available in most of the big distributions' package repositories like Ubuntu, Debian, RedHat.

For a Debian based distribution and using apt as package manager **sudo apt-get install avrdude** should do it.

To flash a hex file with avrdude you can use the following:

```
/usr/bin/avrdude -C/etc/avrdude.conf -v \
-patmega2560 -cwiring -P/dev/ttyACM0 \
-Uflash:w:[insert path to hex file]:i
```

After process is complete the RUMBA automatically resets and starts up.

To complete the process go to [#After flashing a new firmware](#After_flashing_a_new_firmware) and follow the steps there!

## Flashing on an RaspberryPi/OctoPi

Flashing on an RPi depends on the used distribution, if you use OctoPi then this is Debian based and you can refer to [#Flashing on Linux](#Flashing_on_Linux).

## Flashing with "Firmware Updater" (OctoPrint plugin)

### Installing and setting up "Firmware Updater"

Refer to [#Flashing on Linux](#Flashing_on_Linux) to install "avrdude" on your OctoPi. This is a prerequisite to use this Octoprint plugin.

Unfortunately the plugin is not listed in the OctoPrint plugin repository but this is not a real problem.

[![](https://wiki.e3d-online.com/images/thumb/4/42/OctoPrint_Plugin_Manager_dialog.png/300px-OctoPrint_Plugin_Manager_dialog.png)](https://wiki.e3d-online.com/File:OctoPrint_Plugin_Manager_dialog.png)

OctoPrint Plugin Manager dialog

Open OctoPrint settings dialog and go to "Plugin Manager" section.

[![](https://wiki.e3d-online.com/images/thumb/e/e2/OctoPrint_install_FirmwareUpdater_plugin.png/300px-OctoPrint_install_FirmwareUpdater_plugin.png)](https://wiki.e3d-online.com/File:OctoPrint_install_FirmwareUpdater_plugin.png)

OctoPrint install FirmwareUpdater plugin

Insert the URL for the "Firmware Updater" plugin into the "...from URL" input box and click "Install". The process will tell you what to do.

At the time of writing this is <https://github.com/OctoPrint/OctoPrint-FirmwareUpdater/archive/master.zip>

The repository URL on Github is <https://github.com/OctoPrint/OctoPrint-FirmwareUpdater>

[![](https://wiki.e3d-online.com/images/thumb/f/f1/OctoPrint_FirmwareUpdater.png/300px-OctoPrint_FirmwareUpdater.png)](https://wiki.e3d-online.com/File:OctoPrint_FirmwareUpdater.png)

OctoPrint FirmwareUpdater

After a successful installation and a restart of OctoPrint you can select the plugin from the settings menu.

[![](https://wiki.e3d-online.com/images/thumb/a/a1/OctoPrint_FirmwareUpdater_configuration.png/300px-OctoPrint_FirmwareUpdater_configuration.png)](https://wiki.e3d-online.com/File:OctoPrint_FirmwareUpdater_configuration.png)

OctoPrint FirmwareUpdater configuration

It is recommended to tell the plugin where "avrdude" is installed. On a normal OctoPi installation "avrdude" will be at "/usr/bin/avrdude".

Open the configuration for the plugin by clicking the wrench in the upper right corner and enter that path in the input field.

### Flashing a new firmware

Do NOT use the "Check for updates" or check the option "Check for firmware updates after connecting to printer" because this won't work for the BigBox or Marlin at the time of writing!

[![](https://wiki.e3d-online.com/images/thumb/f/f1/OctoPrint_FirmwareUpdater.png/300px-OctoPrint_FirmwareUpdater.png)](https://wiki.e3d-online.com/File:OctoPrint_FirmwareUpdater.png)

OctoPrint FirmwareUpdater

To flash a firmware file with the plugin disconnect OctoPrint from the printer, and open the plugin via the settings dialog.

[![](https://wiki.e3d-online.com/images/thumb/4/45/OctoPrint_FirmwareUpdater_flash_firmware.png/300px-OctoPrint_FirmwareUpdater_flash_firmware.png)](https://wiki.e3d-online.com/File:OctoPrint_FirmwareUpdater_flash_firmware.png)

OctoPrint FirmwareUpdater flash firmware

Point the plugin to a file on local drive with the "Brose" button or copy and paste a link to a hex file in the "...from URL" input field.

Select the serial port your printer is connected to, normally there should be only one.

If you are using the "Autoselect" plugin which can automatically select the port you may have "AUTO" in the list too. This does not work for the firmware update! You have to explicitly select the correct port for the firmware update to work!

Hit the corresponding button for the input field you used and the firmware will be flashed.

After process is complete the RUMBA automatically resets and starts up.

To complete the process go to [#After flashing a new firmware](#After_flashing_a_new_firmware) and follow the steps there!

## Flashing with "BigBox Firmware" (Octoprint plugin)

Thanks to a member of the community (tohara) there is another Octoprint plugin available. While created especially for the BigBox this plugin should also work with other electronics using Marlin firmware.

### Installing and setting up "BigBox Firmware"

Unfortunately the plugin is not listed in the OctoPrint plugin repository but this is not a real problem.

[![](https://wiki.e3d-online.com/images/thumb/4/42/OctoPrint_Plugin_Manager_dialog.png/300px-OctoPrint_Plugin_Manager_dialog.png)](https://wiki.e3d-online.com/File:OctoPrint_Plugin_Manager_dialog.png)

OctoPrint Plugin Manager dialog

Open OctoPrint settings dialog and go to "Plugin Manager" section.

[![](https://wiki.e3d-online.com/images/thumb/c/c8/OctoPrint_install_BigBox_Firmware_plugin.png/300px-OctoPrint_install_BigBox_Firmware_plugin.png)](https://wiki.e3d-online.com/File:OctoPrint_install_BigBox_Firmware_plugin.png)

OctoPrint install BigBox Firmware plugin

Insert the URL for the "BigBox Firmware" plugin into the "...from URL" input box and click "Install". The process will tell you what to do.

At the time of writing this is <https://github.com/tohara/OctoPrint-BigBoxFirmware/archive/master.zip>

The repository URL on Github is <https://github.com/tohara/OctoPrint-BigBoxFirmware>

[![](https://wiki.e3d-online.com/images/thumb/7/7f/OctoPrint_BigBox_Firmware.png/300px-OctoPrint_BigBox_Firmware.png)](https://wiki.e3d-online.com/File:OctoPrint_BigBox_Firmware.png)

OctoPrint BigBox Firmware

After a successful installation and a restart of OctoPrint you can select the plugin from the settings menu.

### Flashing a new firmware

This plugin is Git and profile based. That means you created profiles with settings for the firmware based on a Git repository with a Marlin firmware source in it.

The plugin has several default profiles you can take as a base to create your own special profile with setting for your box or with features you want to use.

Please refer to the Git repository of the plugin for its usage.

If you have a profile ready you simply click the "Flash firmware button" of the profile. Then the firmware is setup with the settings of the profile, compiled and flashed right away to your box.

At the time of writing the plugin works with the original Marlin firmware repository on Github, [tohara](https://github.com/tohara) has also a Marlin repository up with different Marlin releases and so does [Alex9779](https://github.com/Alex9779).

# Building from source and flashing

## Arduino IDE Setup

To connect the RUMBA board from your Windows PC you have to follow the directions in [#Driver Installation](#Driver_Installation) to install the drivers for the RUMBA board to be recognized by Windows.

The installer can be downloaded from the Arduino website:

:   <https://www.arduino.cc/en/Main/Software>

At the time of writing the current version is 1.6.9. Marlin requires at least 1.6.0 since RC6, it will produce warnings and fail to compile if you use lower versions. When installing choose the default component installation and installation location.

Arduino IDE is now installed, however, before we can build a new firmware there are some extra libraries required. These come bundled with the source code so will be setup in the next step.

## Install additional libaries

To be able to compile Marlin for the RUMBA board and the BigBox you have to install two additional libraries.

Fortunately the Arduino IDE includes a library manager for some versions now.

[![](https://wiki.e3d-online.com/images/thumb/4/47/Arduino_include_library.png/300px-Arduino_include_library.png)](https://wiki.e3d-online.com/File:Arduino_include_library.png)

Arduino include library

Go to the menu "Sketch" -> "Include library" -> "Manage Libraries..." to open the library manager.

Add the following libraries to your installation:

* LiquidCrystal\_I2C
* U8glib

## Get the source code

The official source code repository for the BigBox is located on Github [BigBox3D Github repository](https://github.com/BigBox3D/).

**REMEMBER:** the code is for the **current** version of the BigBox, if you have changed something, built differently or have an older version, like the Kickstarter BigBox you have to do changes in the source to make it work for your BigBox!

There is also an unofficial repository with a lot of branches for most of the available factory BigBoxes with additional features enabled also hosted on Github: <https://github.com/Alex9779/Marlin>

Either clone one of the repositories locally, fork it and clone your fork locally or download the source as a ZIP file and unpack.

## Setting up the Arduino project

The source code for the firmware is stored in the Marlin folder. Navigate to the Marlin folder and double-click Marlin.ino. This should open Arduino IDE.

Select the following options from the menu to make sure the correct board and processor options are set:

:   **Tools > Board > "Arduino/Genuino Mega or Mega 2560"**

:   **Tools > Processor > "ATmega2560 (Mega 2560)"**

# After flashing a new firmware

It is recommended to reset the EEPROM of the RUMBA board after you flashed a new version. There have been reports of strange behaviours and a reset solved these issues.

**ATTENTION:** resetting the EEPROM will read the default values from the firmware. Bed leveling, motor steps, offsets and other settings are back to the firmware defaults!

If you have special values set, note them down and set them again after resetting.

To reset the EEPROM use the LCD.

1. Push the knob to get to leave the info screen and open the menus.
2. Scroll to the "Control" menu entry and push the knob.
3. Scroll to the "Load failsafe defaults" menu entry and push the knob.
4. Scroll to the "Save settings" menu entry and push the knob.

## Troubleshooting

If your RUMBA board does not appear in the Windows device manager for example even you have installed the drivers or if uploading a new firmware fails with strange errors it may be due to a damaged USB2Serial firmware.

Try the steps described [here](http://reprap.org/wiki/RUMBA#USB_connection_.28Writing_in_progress.29) to flash a ware to the programmer.

Retrieved from ‘<https://wiki.e3d-online.com/index.php?title=BigBox_Firmware_Flashing_Guide&oldid=6828>’
