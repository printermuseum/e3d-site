<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20251010211154/https://e3d-online.zendesk.com/hc/en-us/articles/360014865438-Hemera-Marlin-PID-Guide from 2025-10-10. Text and pictures belong to E3D-Online Ltd.

# Hemera Marlin PID Guide – E3D Help Centre

1. In order to make sure the temperature reading is as stable as possible it is important to PID tune your setup.

2. The easiest way to do this is to use Repetier Host.

Repetier Host can be downloaded here: <https://www.repetier.com/>

Only run a PID tune after you have uploaded the new thermal settings to the Ender 3.

![Once you have downloaded Repetier Host open it up and click printer settings.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/xvILFNoGNfbTJrVh.medium)

3. Once you have downloaded Repetier Host open it up and click printer settings.

Make sure the COM port you have the printer plugged into is selected.

Make sure the Baudrate is **115200**

![Select connect.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/a2s2gBl4Bab2kTIC.medium)

![Select manual control.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/Nt3QCZudSZkAKRoo.medium)

4. Select connect.

5. Select manual control.

This will then allow the entry of Gcode.

![M303 C5 [E0] S200](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/ejwGYUtsj1K5xUIW.medium)

6. Enter the following command into the terminal:

```
M303 C5 [E0] S200
```

Then press enter.

![After it has run through the 5 cycles that were set it will show the Kp,Ki, and Kd values in the dialog box.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/FKw5XCJeF1XKfxPS.medium)

7. After it has run through the set 5 cycles Kp, Ki, and Kd values will be displayed in the dialogue box.

8. Make a note of these values.

![Open the Arduino IDE and find the PID settings in configuration.h](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/D1Dlf3hf2K3TllAy.medium)

![Replace the old values with the ones you just gained from the PID tune.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/X6dVX5aiUiQeEeXH.medium)

9. Open the Arduino IDE and find the PID settings in:

```
 configuration.h
```

10. Replace the old values with the ones you just gained from the PID tune.

The values entered here will not necessarily be the same as yours.

11. Select upload to upload the new settings.

![If you get an error saying can't connect to board you will need to disconnect the Ender 3 from repetier host and then try again.](https://d17kynu4zpq5hy.cloudfront.net/igi/e3d-online/bUYWNAcPpAa3RwOF.medium)

12. If you get an error saying can't connect to board you will need to disconnect the Ender 3 from                   repetier host and then try again.
