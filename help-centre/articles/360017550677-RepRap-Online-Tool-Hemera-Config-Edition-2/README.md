<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20251010205542/https://e3d-online.zendesk.com/hc/en-us/articles/360017550677-RepRap-Online-Tool-Hemera-Config-Edition-2 from 2025-10-10. Text and pictures belong to E3D-Online Ltd.

# RepRap Online Tool: Hemera Config (Edition 2) – E3D Help Centre

For the RepRap online configuration tool [click here](https://configtool.reprapfirmware.org/Start)

This is not an exhaustive guide on how to set up a Duet 3D board, it covers the specific relating to the Hemera HotEnd and Extruder combination. For full details on how to set up your board please visit [Duet3D's documentation page](https://duet3d.dozuki.com/c/Root)

![mceclip0.png](https://e3d-online.zendesk.com/hc/article_attachments/360016717157/mceclip0.png)

1. Unless your printer is one of the preconfigured options you will have to select custom or insert an existing configuration.

![mceclip1.png](https://e3d-online.zendesk.com/hc/article_attachments/360016791618/mceclip1.png)

2. In the first section you set the basic parameter of your machine, including the board you are using, the name you want your printer to be known as, the min and max values of the motion system and where the Axis should home to. 

None of these settings are HotEnd or Extruder specific and will rely on you taking measurements of your specific setup or finding out the dimensions from your printer manufacturer.

![mceclip2.png](https://e3d-online.zendesk.com/hc/article_attachments/360016791878/mceclip2.png)

3. Next are some more specific settings where you add the number of drives (motors) being used for the majority of use cases this will involve only one E0 drive, if however, you are using an Idex or Tool changing system then this would increase as per the number of toolheads being used. Equally depending on the type of motion system you will be using this will also appear different.

Fan mapping is fairly straight forward typically there are two fans used in a setup 1 for cooling the heatsink of the HotEnd and one for cooling the part as it's being printed. However, if you wish to use more fan ie a dual part cooling fan setup or a stepper driver cooling fan you will need to configure the fan pins to the connections being made - for more information visit the [Duet3D documentation.](https://duet3d.dozuki.com/c/Root)

![mceclip3.png](https://e3d-online.zendesk.com/hc/article_attachments/360016717857/mceclip3.png)

4. On the same page you will see the Heaters tab, This is where you select the type of temperature sensor being used for the HotEnd/s and bed. 

As standard, all E3D HotEnds ship with a thermistor so make sure to select thermistor for the e0temp. And if using multiple HotEnds do the same for e1temp etc.

The Z probe options depend on the method of bed levelling being used we recommend visiting the Duet documentation for more information about what you should choose.

For more information regarding the differences between temperature sensors click [here.](../360017174277-What-are-all-these-sensor-types-Which-one-should-I-get/README.md)

![mceclip4.png](https://e3d-online.zendesk.com/hc/article_attachments/360016792538/mceclip4.png)

5. Next is where you configure the motor behavior, typically we don't offer any suggestion for axis settings here and recommend finding out this information directly from your manufacturer or finding out the values used by other members of the community who share the same printer. These values will change depending on the type of motion system being used and the rigidity and quality of parts being used. These change from printer to printer.

Steps per mm on the Extruder motor is what you will need to change for the Hemera you will need to change the value from whatever it currently is to 409 assuming a micro-stepping value of x16. 

With regards to motor current, you want to aim to use the smallest figure that works for your use case. 800mA is a good starting point but if you are noticing a lot of skipped steps and motor stalling you can increase this value to 1000mA. The higher this figure the larger the risk of overheating and damaging the stepper driver. 

Duet boards make use of a more compact soldered stepper driver design which unfortunately means if you blow up a stepper driver you will need to replace the entire board.

![mceclip7.png](https://e3d-online.zendesk.com/hc/article_attachments/360016802358/mceclip7.png)

6. Moving onto the heaters section, set the temperature limit to 285°C and the PWM limit to 100%.

Select the Semitec 104-GT2 (E3D hot ends) which will give you the following 

The **R25** figure should read: **100 000**

The **B** figure should read: **4725**

The **C** figure should read: **7.06e-8**

**![mceclip8.png](https://e3d-online.zendesk.com/hc/article_attachments/360016802678/mceclip8.png)**

7. The fan settings change slightly depending on what they are being used for, part cooling fans need to be turned on and off via g-code commands from the file being printed therefore you should turn off thermostatic control. 

Heatsink cooling fans prevent heat-creep (when plastic melts in the cold side of the HotEnd) and therefore need to be set to come on at a given temperature, generally, 45°C is a good temperature as it stops the noise of the fan when the printer is idle and then turns on when printing occurs to provide the correct level of cooling.

This example shows a typical setup with one heatsink cooling fan and 1 part cooling fan, if you are using multiple fans there will be more options here.

For details on the other settings, you may wish to use visit [Duet3D documentation](https://duet3d.dozuki.com/c/Root)
