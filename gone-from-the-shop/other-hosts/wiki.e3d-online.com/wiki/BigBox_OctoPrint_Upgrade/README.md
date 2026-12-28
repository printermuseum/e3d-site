<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20161208213520/http://wiki.e3d-online.com:80/wiki/BigBox_OctoPrint_Upgrade from 2016-12-08. Text and pictures belong to E3D-Online Ltd.

# BigBox OctoPrint Upgrade - E3D-Online

# BigBox OctoPrint Upgrade

From E3D-Online

## Contents

* [1 Prepping the SD Card](#Prepping_the_SD_Card)
* [2 Terminal Configuration](#Terminal_Configuration)
* [3 Login Options & Update](#Login_Options_.26_Update)
* [4 Settings](#Settings)
* [5 Plugins](#Plugins)
* [6 Printing](#Printing)
* [7 Where Next?](#Where_Next.3F)

## Prepping the SD Card

[![](http://wiki.e3d-online.com:80/images/thumb/4/48/Oictoprint_website.jpg/300px-Oictoprint_website.jpg)](http://wiki.e3d-online.com:80/wiki/File:Oictoprint_website.jpg)

OctoPrint Website.

Visit **[octoprint.org](http://octoprint.org/)**

Click the **Download** link.

[![](http://wiki.e3d-online.com:80/images/thumb/2/23/Oictoprint_download.jpg/300px-Oictoprint_download.jpg)](http://wiki.e3d-online.com:80/wiki/File:Oictoprint_download.jpg)

Download.

OctoPrint is packaged into a downloadable .img distribution which has been designed specifically for the Raspberry Pi. This packaged is known as **OctoPi**.

You will need to download the latest version of the distribution and write it to your SD Card.

To begin click **Download OctoPi.**

(Marlin is mentioned later on... this is the firmware written to the memory (EPROM) on the Rumba)

<http://reprap.org/wiki/Marlin>

[![](http://wiki.e3d-online.com:80/images/thumb/8/89/Octoprint_write.jpg/300px-Octoprint_write.jpg)](http://wiki.e3d-online.com:80/wiki/File:Octoprint_write.jpg)

Write to SD.

You'll need to unpack the .img file into a folder, we recommend **[7zip](http://www.7-zip.org/)** to unpack the archive. Be warned it expands to over 3gb.

Once you have extracted the file following the instructions on the Raspberry Pi website for writting .img files to SD Cards | **[installing images](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)**.

[![](http://wiki.e3d-online.com:80/images/thumb/1/1b/Octoprint_writing.jpg/300px-Octoprint_writing.jpg)](http://wiki.e3d-online.com:80/wiki/File:Octoprint_writing.jpg)

Writting.

Writing the image to the SD Card.

[![](http://wiki.e3d-online.com:80/images/thumb/e/ee/Putty_download.jpg/300px-Putty_download.jpg)](http://wiki.e3d-online.com:80/wiki/File:Putty_download.jpg)

PuTTY.

While you wait for the card to finish you can download an [SSH](https://en.wikipedia.org/wiki/Secure_Shell) terminal program.

We use **PuTTY** | [Download](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html).

[![](http://wiki.e3d-online.com:80/images/thumb/2/2e/Insert_sd.jpg/300px-Insert_sd.jpg)](http://wiki.e3d-online.com:80/wiki/File:Insert_sd.jpg)

Insert.

Insert the card into the slot with the contacts facing up.

[![](http://wiki.e3d-online.com:80/images/thumb/b/bd/Push_sd.jpg/300px-Push_sd.jpg)](http://wiki.e3d-online.com:80/wiki/File:Push_sd.jpg)

Push.

Look through the slot to see where the card fits, and so you don't insert it above or below the contacts.

Push the SD Card into the slot.

The slot is spring loaded so you should feel the card click into place.

[![](http://wiki.e3d-online.com:80/images/thumb/b/b7/Insert_network.jpg/300px-Insert_network.jpg)](http://wiki.e3d-online.com:80/wiki/File:Insert_network.jpg)

Network.

Make sure you have a network cable plugged in at the back, also check the other end of the cable is plugged into a router or similar.

Turn on the power.

## Terminal Configuration

[![](http://wiki.e3d-online.com:80/images/thumb/9/94/Putty_open.jpg/300px-Putty_open.jpg)](http://wiki.e3d-online.com:80/wiki/File:Putty_open.jpg)

PuTTY.

Load up PuTTY.

You'll need to discover the IP of your BigBox. The easiest way is to check via your router.

Enter the IP into the *Host Name* box and click **Open**.

[![](http://wiki.e3d-online.com:80/images/thumb/b/b5/Putty_alert.jpg/300px-Putty_alert.jpg)](http://wiki.e3d-online.com:80/wiki/File:Putty_alert.jpg)

Alert!

Read the alert and click **Yes** when you are ready continue.

[![](http://wiki.e3d-online.com:80/images/thumb/a/a3/Putty_login.jpg/300px-Putty_login.jpg)](http://wiki.e3d-online.com:80/wiki/File:Putty_login.jpg)

Login.

Login to your BigBox.

:   Username | **pi**
:   Password | **raspberry**

**Note**: Nothing will appear on the screen when you type in the password. This is normal for [Linux](http://www.linuxfoundation.org/) based systems.

[![](http://wiki.e3d-online.com:80/images/thumb/e/e9/Putty_config.jpg/300px-Putty_config.jpg)](http://wiki.e3d-online.com:80/wiki/File:Putty_config.jpg)

raspi-config.

At the command prompt type **sudo raspi-config**.

[![](http://wiki.e3d-online.com:80/images/thumb/c/c5/Putty_raspi_config.jpg/300px-Putty_raspi_config.jpg)](http://wiki.e3d-online.com:80/wiki/File:Putty_raspi_config.jpg)

Configuration.

You will now be presented with the *Raspberry Pi Software Configuration Tool*.

Make sure **Expand Filesystem** is highlighted, then hit enter.

[![](http://wiki.e3d-online.com:80/images/thumb/8/88/Putty_expand.jpg/300px-Putty_expand.jpg)](http://wiki.e3d-online.com:80/wiki/File:Putty_expand.jpg)

Expanded.

The SD will be expanded.

Hit Enter to return.

[![](http://wiki.e3d-online.com:80/images/thumb/1/15/Putty_advanced.jpg/300px-Putty_advanced.jpg)](http://wiki.e3d-online.com:80/wiki/File:Putty_advanced.jpg)

Options.

This is all you need to do.

However if you would like to make other changes, such as altering the hostname, which can be done via the **Advanced Options** menu selection, please feel free to do so.

After you have made the changes highlight **Finish** and press enter.

The next screen will ask you if you would like to reboot, Do not reboot.

[![](http://wiki.e3d-online.com:80/images/thumb/5/50/Putty_reboot.jpg/300px-Putty_reboot.jpg)](http://wiki.e3d-online.com:80/wiki/File:Putty_reboot.jpg)

Do Not Reboot.

Do not press enter to reboot.

## Login Options & Update

[![](http://wiki.e3d-online.com:80/images/thumb/7/7c/Browser.jpg/300px-Browser.jpg)](http://wiki.e3d-online.com:80/wiki/File:Browser.jpg)

PuTTY.

Point your favourite browser towards your BigBox Printer by entering the IP into the address bar.

Upon a successful connection you will be invited to **Configure Access Control**.

The choice is entirely yours as to whether you use the login function.

[![](http://wiki.e3d-online.com:80/images/thumb/a/ac/Reboot.jpg/300px-Reboot.jpg)](http://wiki.e3d-online.com:80/wiki/File:Reboot.jpg)

PuTTY.

Swap back to PuTTY and hit enter to reboot.

[![](http://wiki.e3d-online.com:80/images/thumb/f/f2/Bigbox_reboot.jpg/300px-Bigbox_reboot.jpg)](http://wiki.e3d-online.com:80/wiki/File:Bigbox_reboot.jpg)

reboot.

The server will go offline.

You can close PuTTY as it is no longer required.

(If you want to setup the camera you will have to login again after completing the steps below)

[![](http://wiki.e3d-online.com:80/images/thumb/3/30/Bigbox_update.jpg/300px-Bigbox_update.jpg)](http://wiki.e3d-online.com:80/wiki/File:Bigbox_update.jpg)

Update.

After a few minutes OctoPrint will come back to life. If not, push the refresh button or **F5**.

If you are presented with an *Update Available* pop-up, click **Update Now**.

You may only get the update AFTER you login (if you setup access control)

**Note**: The system will restart during the update process. If this does not happen a window will pop up asking you to manually restart. This can be done via the **System** drop-down menu.

[![](http://wiki.e3d-online.com:80/images/thumb/8/80/Bigbox_reload.jpg/300px-Bigbox_reload.jpg)](http://wiki.e3d-online.com:80/wiki/File:Bigbox_reload.jpg)

Reload.

After the update has completed you will be prompted to *Please Reload*, click **Reload Now** to do so.

You may get a system restart FAILED if so wait and you will shortly get the Reload Now button

## Settings

[![](http://wiki.e3d-online.com:80/images/thumb/3/3a/Logged_in.jpg/300px-Logged_in.jpg)](http://wiki.e3d-online.com:80/wiki/File:Logged_in.jpg)

Logged In.

If you have made an account login to your BigBox.

[![](http://wiki.e3d-online.com:80/images/thumb/a/a7/Serial_connection.jpg/300px-Serial_connection.jpg)](http://wiki.e3d-online.com:80/wiki/File:Serial_connection.jpg)

Logged In.

Click **Settings**.

In *Serial Connection* using the drop-down menu change,

:   Serial Port **/dev/ttyACM0**
:   Baudrate **230400**
:   Tick | **Auto-connect to printer on server start**

[![](http://wiki.e3d-online.com:80/images/thumb/1/18/Printer_profile.jpg/300px-Printer_profile.jpg)](http://wiki.e3d-online.com:80/wiki/File:Printer_profile.jpg)

Printer Profiles.

Click *Printer Profile* and click the **edit profile** icon for the default profile.

Change the following fields;

:   Name: **BigBox**
:   Model: **Pro** *Dual for Dual*
:   Colour: **Your Choice**
:   Volume

    :   X: **300** *260 for Dual*
    :   Z: **280**
:   Tick: **Heated Bed**
:   Axis

    :   X: **3000**
    :   Y: **3000**
:   Number of Extruders: **1** *2 for Dual*

[![](http://wiki.e3d-online.com:80/images/thumb/1/18/Printer_profile.jpg/300px-Printer_profile.jpg)](http://wiki.e3d-online.com:80/wiki/File:Printer_profile.jpg)

Printer Temperatures.

Click *Temperatures*.

You can add filaments and change settings as you wish.

[![](http://wiki.e3d-online.com:80/images/thumb/7/75/Printer_scripts.jpg/300px-Printer_scripts.jpg)](http://wiki.e3d-online.com:80/wiki/File:Printer_scripts.jpg)

Printer GCODE Scripts.

Click *GCODE Scripts*.

Leave *Before print job starts* and *After print job completes* blank as this is done in the slicer profiles, available from the [BigBox Software](../BigBox_Software/index.html "BigBox Software") section.

To *After print job is cancelled* add;

(note that these commands below in bold go right at the start)

:   **;dock**
:   **T0**
:   **G1 X70 Y200 F3000**
:   **G1 X70 Y240 F3000**

To *After print job is paused* add

:   **M117 Printing Paused.**

To *Before print job is resumed* add

:   **M117 Printing Resumed.**

To *After connection to printer is established* add

:   **M117 OctoPrint Connected.**

[![](http://wiki.e3d-online.com:80/images/thumb/1/1b/Printer_appearance.jpg/300px-Printer_appearance.jpg)](http://wiki.e3d-online.com:80/wiki/File:Printer_appearance.jpg)

Printer Appearance.

Click *Appearance*.

:   Title: **BigBox Pro** or **BigBox Dual**
:   Colour: **As you wish**

Click the big blue **Save** button.

[![](http://wiki.e3d-online.com:80/images/thumb/1/1f/Printer_connect.jpg/300px-Printer_connect.jpg)](http://wiki.e3d-online.com:80/wiki/File:Printer_connect.jpg)

Connect.

Into the Connect window and from the dropdown menu set the Serial Port to **/dev/ttyACM0**, set the Baudrate to **23400** and tick **Save connection settings**. Then click the **Connect** button.

[![](http://wiki.e3d-online.com:80/images/thumb/2/2f/Printer_online.jpg/300px-Printer_online.jpg)](http://wiki.e3d-online.com:80/wiki/File:Printer_online.jpg)

Online.

It will take a few seconds to connect. Once it does you'll get temperature information and the contents of the SD Card will display on the screen.

[![](http://wiki.e3d-online.com:80/images/thumb/b/bd/Printer_control.jpg/300px-Printer_control.jpg)](http://wiki.e3d-online.com:80/wiki/File:Printer_control.jpg)

Control.

Click the **Control** tab and you'll be able to see the video stream.

## Plugins

[![](http://wiki.e3d-online.com:80/images/thumb/4/4f/Plugins.jpg/300px-Plugins.jpg)](http://wiki.e3d-online.com:80/wiki/File:Plugins.jpg)

Plugins.

Click **Settings**, **Plugin Manager** then the big grey **Get More** button.

[![](http://wiki.e3d-online.com:80/images/thumb/d/d0/Plugins_by_date.jpg/300px-Plugins_by_date.jpg)](http://wiki.e3d-online.com:80/wiki/File:Plugins_by_date.jpg)

Plugins By Date.

A new browser window will open listing the latest plugins. Scroll to the bottom and click **More...**

[![](http://wiki.e3d-online.com:80/images/thumb/d/dd/Plugins_eeprom.jpg/300px-Plugins_eeprom.jpg)](http://wiki.e3d-online.com:80/wiki/File:Plugins_eeprom.jpg)

EEPROM.

Click the link for the **EEPROM Marlin Editor**

Highlight the text in the Installation window.

[![](http://wiki.e3d-online.com:80/images/thumb/5/50/Plugins_paste.jpg/300px-Plugins_paste.jpg)](http://wiki.e3d-online.com:80/wiki/File:Plugins_paste.jpg)

Paste.

Paste the link into the **... from URL** box and click the big blue **Install** button.

[![](http://wiki.e3d-online.com:80/images/thumb/9/9d/Plugins_installing.jpg/300px-Plugins_installing.jpg)](http://wiki.e3d-online.com:80/wiki/File:Plugins_installing.jpg)

Installed.

Click **Close** after the intallation has completed.

[![](http://wiki.e3d-online.com:80/images/thumb/f/f2/Plugins_done.jpg/300px-Plugins_done.jpg)](http://wiki.e3d-online.com:80/wiki/File:Plugins_done.jpg)

Finished installing.

There are quite a few available plugins.

We like to install a few in addition to the EEPROM Editor;

:   **[Autoselect](http://plugins.octoprint.org/plugins/autoselect/)**
:   **[DisplayZ](http://plugins.octoprint.org/plugins/displayz/)**
:   **[Printer Statistics](http://plugins.octoprint.org/plugins/stats/)** *This plugin is configured in OctoPrint's Settings*

## Printing

[![](http://wiki.e3d-online.com:80/images/thumb/c/c4/Printing_timelapse.jpg/300px-Printing_timelapse.jpg)](http://wiki.e3d-online.com:80/wiki/File:Printing_timelapse.jpg)

Timelapse.

You can skip this step if you'd like to leave out recording the print.

Open the **Timelapse** tab on OctoPrint.

Set the *Timelapse Mode* to **On Z Change**. *FPS* to **60** and the *Timelapse post roll* to **1**.

[![](http://wiki.e3d-online.com:80/images/thumb/1/14/Printing_terminal.jpg/300px-Printing_terminal.jpg)](http://wiki.e3d-online.com:80/wiki/File:Printing_terminal.jpg)

Terminal.

Open the **Terminal** tab on OctoPrint.

Into the command box type **G28 *to home the printer and then type*** *G29'* to level the bed.

[![](http://wiki.e3d-online.com:80/images/thumb/5/51/Printing_temperature.jpg/300px-Printing_temperature.jpg)](http://wiki.e3d-online.com:80/wiki/File:Printing_temperature.jpg)

Temperature.

Open the **Temperature** tab on OctoPrint.

Set the nozzle temperature to **210°C** and the bed temperature to **50°C**.

[![](http://wiki.e3d-online.com:80/images/thumb/5/5f/Printing_print.jpg/300px-Printing_print.jpg)](http://wiki.e3d-online.com:80/wiki/File:Printing_print.jpg)

Print.

Load the **3dbenc~1.gco** file into OctoPrint by clicking on the folder icon in the files list. Then click the big blue **Print** button.

Swap to the **Control** tab to see the printer do it's magic.

## Where Next?

:   Back to [Your First Print](../Your_First_Print/index.html "Your First Print")
:   Continue to the [[]]
:   Home to the [BigBox Build Manual Main Index](../BigBox_Build_Manual/index.html "BigBox Build Manual")

Retrieved from ‘<http://wiki.e3d-online.com/index.php?title=BigBox_OctoPrint_Upgrade&oldid=5783>’
