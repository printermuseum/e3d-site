<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20160527221352/http://wiki.e3d-online.com:80/wiki/E3D-v6_on_RepRap_Fisher from 2016-05-27. Text and pictures belong to E3D-Online Ltd.

# E3D-v6 on RepRap Fisher - E3D-Online

# E3D-v6 on RepRap Fisher

From E3D-Online

## Contents

* [1 Tools Needed](#Tools_Needed)
* [2 Things to Print](#Things_to_Print)
* [3 Things to Buy](#Things_to_Buy)
* [4 Assembly steps](#Assembly_steps)
  + [4.1 Effector Bottom](#Effector_Bottom)
  + [4.2 Fan Cover and Effector Top](#Fan_Cover_and_Effector_Top)
* [5 Config File Changes](#Config_File_Changes)

## Tools Needed

[![](http://wiki.e3d-online.com:80/images/thumb/4/49/ReprapFisherTools.jpg/300px-ReprapFisherTools.jpg)](http://wiki.e3d-online.com:80/wiki/File:ReprapFisherTools.jpg)

Tools needed for the assembly of the effector.

* Kapton tape (optional)
* Threadlock,
* A spanner for tightening the nozzles
* A hex screwdriver or allen key for tightening M3 hex bolts. One with a ball end is particularly useful.
* Some pliers or medical forceps for gripping things
* A scalpel might be needed if you cannot get the heatsink through the hole in the fan shroud.

## Things to Print

* [The effector plate and fan cover](http://www.thingiverse.com/thing:1503175) Downloadable on thingiverse.
* Optional [Fisher nozzle duct](https://github.com/reprappro/Fisher/blob/master/stl/1247-nozzle-duct.STL) from the official RepRap Fisher github repo. You can use your existing fisher one if you wish.

The flat bottom effector plate can either be printed or cut out in MDF. I printed it in Formfutura CarbonFill at 240 Degrees using the original Fisher hotend. If you intend on printing high temperature filaments like polycarbonate, then I would recommend getting it laser cut in MDF.

## Things to Buy

[![](http://wiki.e3d-online.com:80/images/thumb/2/20/ReprapFisherToBuy.jpg/300px-ReprapFisherToBuy.jpg)](http://wiki.e3d-online.com:80/wiki/File:ReprapFisherToBuy.jpg)

Things to buy to build the effector.

* An E3D v6 kit, 24V or 12V, the duet electronics will support both. Either way you will need to replace the standard 19V power supply supplied with the fisher with either a 12V or a 24V one.
* Some zip ties, available from all good hardware stores, or Amazon, eBay etc. I had some left over from my original fisher kit.
* 10x 16mm M3 Socket Cap Hex Bolts - these can be found on eBay or Amazon, [I got one of these sets a while back, as it contains a number of useful sized bolts with nuts.](https://www.amazon.co.uk/AHC-K-10018-Stainless-Washers-1270-Piece/dp/B00WMNMIMG/ref=sr_1_13?ie=UTF8&qid=1463340009&sr=8-13&keywords=m3+hex+socket+cap%7C)
* 3x 6mm M3 Socket Cap Hex Bolts available on eBay or [Amazon](https://www.amazon.co.uk/Bolt-Base-Stainless-Steel-Socket/dp/B00B3RKNQK/ref=sr_1_5?ie=UTF8&qid=1463340263&sr=8-5&keywords=m3+hex+socket+cap+6mm)
* 16x Washers - Amazon or eBay, or part of the set mentioned above
* 3x M3 nuts, non nyloc, Amazon or eBay, or part of the set mentioned above
* 6x M3 Nyloc nuts, Amazon or eBay, or part of the set mentioned above
* 6x M3 threaded 6mm ball joints, [Available from emaker.io shop](https://emaker.io/product/threaded-steel-balls/) [or available on Aliexpress](http://www.aliexpress.com/item/Carbon-steel-balls-with-thread-hole-6-M3-balls-diameter-thread-size-balls-with-holes-balls/32588853190.html?spm=2114.01010208.3.2.ehf9wp&ws_ab_test=searchweb201556_8,searchweb201602_2_10017_10021_507_10022_10032_10020_10009_10008_10018_10019,searchweb201603_2&btsid=5f50ad11-b7ae-44e5-b8d9-9e0684ec9c87)
* 1x hotend connector kit, available from [emaker.io](http://www.emaker.io) but not currently listed on their shop, should be available if you send them an email. The other option is to replace the connectors that connect the fan, thermistor and hotend with [a JST SM 4 way connector](https://www.amazon.co.uk/Terminal-Female-Connector-Cable-200mm/dp/B019JQ3SAY/ref=sr_1_7?ie=UTF8&qid=1463341226&sr=8-7&keywords=jst+sm+4) which is the approach I went for.
* Some heatshrink, available from Amazon or eBay.

## Assembly steps

### Effector Bottom

[![](http://wiki.e3d-online.com:80/images/thumb/3/36/ReprapFisherStep1.jpg/300px-ReprapFisherStep1.jpg)](http://wiki.e3d-online.com:80/wiki/File:ReprapFisherStep1.jpg)

Step 1

The heatsink is attached to the bottom effector plate using the 3x M3 6mm hex bolts, and the 3x non nyloc nuts. There should be a washer on the top between the effector and the bolt, and another washer on the bottom between the effector and the nut. The washers top and bottom overlap the fins on the heatsink, and grip it to the effector plate. It is easiest to slide the washer in, and then push the bolt through. make sure they are they are screwed together nice and tight, and then repeat for the other two bolts.

[![](http://wiki.e3d-online.com:80/images/thumb/6/66/ReprapFisherStep2.jpg/300px-ReprapFisherStep2.jpg)](http://wiki.e3d-online.com:80/wiki/File:ReprapFisherStep2.jpg)

Underside view

View from the underside.

[![](http://wiki.e3d-online.com:80/images/thumb/9/96/ReprapFisherStep3.jpg/300px-ReprapFisherStep3.jpg)](http://wiki.e3d-online.com:80/wiki/File:ReprapFisherStep3.jpg)

Electric wiring

Wire the hotend, thermistor and fan to the connector. If you are using the standard emaker connector, then you can follow the [wiring diagram](https://reprappro.com/documentation/fisher-1/hot-end-assembly/) on the official reprap documentation. If you are using the JST-SM connectors, then I would recommend using a female connector for the fan (red and black wire) and thermistor, (blue and green wires), and using a male connector for the hot end, Red and black to one of the hotend wires, and blue and green to the other. This way it is impossible to accidentally connect the fan to the hotend connector and vice-versa. Make sure the joints are covered with heatshrink.

[![](http://wiki.e3d-online.com:80/images/thumb/2/25/ReprapFisherStep4.jpg/300px-ReprapFisherStep4.jpg)](http://wiki.e3d-online.com:80/wiki/File:ReprapFisherStep4.jpg)

As per standard e3d assembly instructions

The rest of the underside of the hotend is assembled as per the standard E3D v6 instructions, [Hotside](../E3D-v6_Assembly/README.md#HotSide), [Thermistor](../E3D-v6_Assembly/README.md#Thermistor), [Heater Cartridge](../E3D-v6_Assembly/README.md#Heater_Cartridge), [Thermistor Wire](../E3D-v6_Assembly/README.md#Thermistor_Wire) and [Thermal Compound](../E3D-v6_Assembly/README.md#Thermal_Compound). The heatblock should point away from the two holes that are used for the airflow to the nozzle.

### Fan Cover and Effector Top

[![](http://wiki.e3d-online.com:80/images/thumb/9/96/ReprapFisherStep5.jpg/300px-ReprapFisherStep5.jpg)](http://wiki.e3d-online.com:80/wiki/File:ReprapFisherStep5.jpg)

Top fan cover

The connecting rod joints are assembled [as per the official reprap instructions](https://reprappro.com/documentation/fisher-1/effector-assembly/#Connecting_rod_joints). Don't forget to threadlock the balls!

[![](http://wiki.e3d-online.com:80/images/thumb/5/53/ReprapFisherStep6.jpg/300px-ReprapFisherStep6.jpg)](http://wiki.e3d-online.com:80/wiki/File:ReprapFisherStep6.jpg)

Top fan cover 2

Add 3x M3 16mm bolts to the holes that go through the top effector to connect to the bottom effector.

[![](http://wiki.e3d-online.com:80/images/thumb/5/57/ReprapFisherStep7.jpg/300px-ReprapFisherStep7.jpg)](http://wiki.e3d-online.com:80/wiki/File:ReprapFisherStep7.jpg)

Top fan cover 3

The top and bottom effectors can now be screwed together. If you struggle to get the top of the heatsink through the hole in the fan shroud, then a little material can be gently reamaed out with a scalpel. the nozzle duct is screwed on through the top bolt in the picture.

[![](http://wiki.e3d-online.com:80/images/thumb/4/43/ReprapFisherStep8.jpg/300px-ReprapFisherStep8.jpg)](http://wiki.e3d-online.com:80/wiki/File:ReprapFisherStep8.jpg)

Top fan cover 4

The wiring can be tidied using zip ties.

[![](http://wiki.e3d-online.com:80/images/thumb/1/1e/ReprapFisherStep9.jpg/300px-ReprapFisherStep9.jpg)](http://wiki.e3d-online.com:80/wiki/File:ReprapFisherStep9.jpg)

Fan attachment 1

The fan can now be screwed to the effector assembly, I found that the best clearance was given by screwing the bottom ones in from the outside, and the top ones in from the inside.

[![](http://wiki.e3d-online.com:80/images/thumb/1/14/ReprapFisherStep10.jpg/300px-ReprapFisherStep10.jpg)](http://wiki.e3d-online.com:80/wiki/File:ReprapFisherStep10.jpg)

Fan attachment 2

The cable holder from the original effector can also be used here, to provide a little strain relief

[![](http://wiki.e3d-online.com:80/images/thumb/9/97/ReprapFisherStep11.jpg/300px-ReprapFisherStep11.jpg)](http://wiki.e3d-online.com:80/wiki/File:ReprapFisherStep11.jpg)

Fan attachment 3

Finally all that is required is to connect the bowden tube, the arms, and the wire connectors.

## Config File Changes

The first time you try it, I would subtract 5mm from the homed height, by setting replacing the M665 line in config.g with the following:

M665 R81.0 L160.0 B75 H164 ; set delta radius, diagonal rod length, printable radius and homed height

Once this is done, you can work out if you have lost any useable height by using the autohome, and then adjusting the H value in the command above. I didn't lose any height but I am using home made carbon fibre arms, rather than the stock acrylic ones.

The thermistor beta value will also need changing, as the e3d uses a different thermistor to that of the stock fisher. This can be done by adding
B4267 to the M305 parameter in config.g

Retrieved from ‘<http://wiki.e3d-online.com/index.php?title=E3D-v6_on_RepRap_Fisher&oldid=6009>’
