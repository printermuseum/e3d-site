<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20191023095543/https://e3d-online.com/blog/2014/02/14/kraken_support/ from 2019-10-23. Text and pictures belong to E3D-Online Ltd.

# Printing the unprintable using breakaway support on the Kraken | E3Donline | E3D Online

[![Printing the unprintable using breakaway support on the Kraken]()](index.html "Printing the unprintable using breakaway support on the Kraken")

Now we have finished doing all the pre-launch testing of [The Kraken](../../../../../../The-Kraken/README.md) which involved printing rather dull and un-interesting objects to test performance we have finally got round to having some fun! I wanted to share our experiences in the hope that some of our techniques may be of use.

Over the last few days we have been working to print conventionally unprintable objects. In the process we used three combinations of materials:

1. PLA using \_XT as support
2. \_XT using PLA as support
3. ABS using HIPS as support

We sliced with:

1. Slic3r
2. Cura

First, lets talk about the printer setup.

The printer that we have been running the beast on is a self-sourced Mendel90 with a Rumba board. We are looking forward to trying out the Duet and Azteeg X3 PRO soon but were keen to keep the number of variables to a minimum. (At least to start with!)

[caption id="attachment\_66" align="alignleft" width="300"]![Kraken on a Mendel Printer](https://e3d-online.com/wp/wp-content/uploads/2017/04/KrakenMendel90-300x237.jpg) Kraken on a Mendel Printer[/caption]

**Firmware**

We were running the latest version of Marlin pulled straight from GitHub, configuration was really easy and took us less than an hour. Just work through Configuration.h and set the parameters - nothing scary.

**The Kraken:**

The Kraken was configured as sold using the four 0.4mm nozzles. Others sizes are [available](../../../../../../Extra-Nozzles/README.md).

The leveling technique we used was as follows:

1. Raise all but one of the heat-breaks up into The Kraken to keep them out of the way for now.
2. Level your bed. It is very important that your bed is very level in X and Y. This is more important than usual because there are 3 other nozzles that risk interfering with your print. Note also that adjusting the lead-screws to improve alignment in X later is not an option because that rotates the entire X-Axis and thus Kraken bringing the nozzles out of line.
3. Once happy that your datum-nozzle is level, bring it into contact with the bed and lower the other nozzles to also touch the bed. Leave any nozzles that you are not using up and out of the way.

**Cooling:**
We did not use a radiator in the cooling system, and the total volume of water was under 1L. You can see in the photo above that the reservoir is just a tupperware with some holes cut in the lid. High tech stuff.

**Bowden:**
We used 3 of our all-time favorite extruders - [RichRap's Geared Bowden Extruder.](../../../../../../RichRap-Extruder/README.md)

We initially used fairly long (800mm) lengths of [bowden](../../../../../../Bowden/README.md) tubing but experienced quite a bit of oozing from the nozzles, so early on this was cut down to ~400mm and the extruders mounted to the top of the machine. In general, keeping your bowden tubes as short as reasonably possible allows you to have more control over your extrusion. We were a bit worried by some people buying up to 8m of tubing with their Kraken!

**Carriage:**
At the beginning we were so keen to get The Kraken up and running we designed an adaptor for the existing Mendel90 carriage. This was so unbelievably ugly I am not prepared to embarrass E3D by sharing it. The moment Tony Lock released his Kraken carriage [in this fantastic post](http://blog.think3dprint3d.com/2014/01/4-extruder-printing-duet-kraken.html) about The Kraken we had it printing. If you have a Mendel90, we recommend you doing the same (thanks Tony!).

**Software:**
Our go-to slicer is normally Slic3r (Version 1.0.0R1) because of its configurability and maturity so it is what we started out using. Because path-planning is so important with multi-extruder printing we switched to Cura (14.01) very early on. As it turns out it is much more sensible about a lot of things, most notably;

1. If it finished a layer printing the support, it would start with support on the next layer which halves the number of material changes.
2. The prime/wipe pillar (added in Cura 13.12) is great - we actually upped the 15mm2 default area to 30mm2 - not because it wasn't enough to purge and prime the nozzle, but because it was just more stable on the bed. With that said, the prints look rather entertaining when it falls over. For the most part the ooze shield does a good job of wiping your precisely extruded plastic spaghetti off the nozzle and the print stands a good chance of surviving.
3. Slic3r seemed to generate some spurious support in places for no obvious reason which slowed down the print a lot because it had to switch materials each layer. To be fair, this was in part due to an inactive-nozzle-cooldown of -5ºC.

[caption id="attachment\_67" align="alignleft" width="300"]![Filament spaghetti](https://e3d-online.com/wp/wp-content/uploads/2017/04/RepRapSpaghetti-300x199.jpg) Filament spaghetti[/caption]

Some shortfalls of using Cura over Slic3r:

1. The ooze shield is a bit ambitious in the overhang angles that it tries to achieve and often collapses and/or delaminates (as seen in the above image). In slicer the ooze shield is vertical all the way up - this makes it easier to print but it is now further away from your object. Ideally we would have a Cura-like shield with a configurable maximum-angle.
2. The overhang angle threshold is not definable in the UI but is instead hard-coded into the python backend to be 60º. This is probably fine on an Ultimaker printing PLA with a fan and no heated bed, however in our case we fired this right down to 10º which enclosed small underhung parts and stopped them becoming dislodged. Note: This was only a successful strategy because our material combinations detached from each other so well.
3. Slic3rs interface layers provided a much nicer finish on the underside of parts for less support material used - printing model material over a sparse support structure in Cura resulted in a less-than-perfect surface finish. Good results can be achieved by bumping up the infill density as we did (to 30%) but this uses more material and takes more time than is strictly necessary.

Things are changing very fast with the slicers at the moment and I am sure that things will continue to improve rapidly.

Right, enough about the setup and on to the printing. Our test print for this whole saga has been the [human femur](http://www.thingiverse.com/thing:5820) by [BME\_Sundevil](http://www.thingiverse.com/BME_Sundevil) from thingiverse.

**Printing PLA using \_XT as support**

[PLA](../../../../../../E3D-Everyday-PLA-175/README.md) and [ColorFabb \_XT](../../../../../../ColorFabb_XT_175/README.md) are a promising combination for printing using support material for a number of reasons;

1. They print at similar temperatures both at the extruder and on the bed
2. They both stick well to blue-tape (we added some hairspray to make them really stick)
3. They hold together very firmly when printing, but miraculously detach from one and other very easily once cooled. It takes a little bit of force but you get a satisfying pop when they detach (voila!).

https://youtu.be/xCYlDuz0n3E

The main drawback was that the \_XT oozed whilst the nozzle wasn't printing, despite having a 15mm inactive extruder retraction enabled. It wasn't really a problem because the ooze shield and prime pillar did their job. We would like to do more testing with this combo but initial results are very promising.

**Printing ABS using HIPS as support**

For aesthetics we used our own [E3D Everyday](../../../../../../E3D-Everyday-Filament/README.md) ABS and HIPS filaments which are colour matched by our manufacturer. What this means is that any traces of the support material left behind are invisible. We don't have colour matched HIPS in stock at the moment, but we do sell [Natural HIPS](../../../../../../HIPS-natural-1.75mm-500g/README.md) for anyone that wants to give this a go.

As with the \_XT and PLA combinations a key point here is the similarity in printing parameters. i.e. both stick onto an ABS-Juice coated glass bed running at 125ºC and print within 10ºC of each other.

Importantly ABS and HIPS detach really nicely and this combination got us our best prints.

Our best prints were achieved with the following Cura parameters:

1. Density of support material at 30%.
2. Overhang threshold at 10% (set in cura/util/sliceEngine.py).
3. Prime pillar enabled (30mm2).
4. Ooze shield enabled.
5. Inactive Extruder Retraction to 15mm.
6. XY Spacing 0mm.
7. Z Spacing 0mm.
8. Temps were 235ºC for the ABS and 230ºC for the HIPS on a bed set to 120ºC.
9. Speeds were 50mm/s for printing, 150mm/s for travel.

https://youtu.be/WbggvdXT7D4

**Categories:** [Research & Development](https://e3d-online.com/blog/category/research-development/)

**Tags:** [HIPS](https://e3d-online.com/blog/tag/hips/), [slic3r](https://e3d-online.com/blog/tag/slic3r/), [kraken](https://e3d-online.com/blog/tag/kraken/), [multi-extrusion](https://e3d-online.com/blog/tag/multi-extrusion/), [support](../../../../tag/support/README.md), [breakaway](https://e3d-online.com/blog/tag/breakaway/), [colorfabb](https://e3d-online.com/blog/tag/colorfabb/), [xt](https://e3d-online.com/blog/tag/xt/), [blog](https://e3d-online.com/blog/tag/blog/) & [mendel90](https://e3d-online.com/blog/tag/mendel90/)

**Posted On:** February 14, 2014

**Posted By:** [Joshua Rowley](https://e3d-online.com/blog/author/josh/)

**Search**

**Recent Posts**

* [3D Meetup Sweden in a Nutshell](https://e3d-online.com/blog/2019/05/07/3dmeetupsweden/ "3D Meetup Sweden in a Nutshell")
* [ToolChanger: The update you've all been waiting for...](../../../../../../blog/2019/04/18/toolchanger-the-update-youve-all-been-waiting-for/index.html "ToolChanger: The update you've all been waiting for...")
* [Experiencing Midwest RepRap Festival (MRRF) for the first time.](../../../../../../blog/2019/04/05/experiencing-midwest-reprap-festival-mrrf-for-the-first-time/index.html "Experiencing Midwest RepRap Festival (MRRF) for the first time.")
* [Finish your print quicker than ever before, the SuperVolcano has erupted...](https://e3d-online.com/blog/2019/02/28/supervolcano/ "Finish your print quicker than ever before, the SuperVolcano has erupted...")
* [ToolChanger stl Design Competition](https://e3d-online.com/blog/2019/02/25/tool-changer-stl-design-competition/ "ToolChanger stl Design Competition")
* [Appearances can be deceiving.](https://e3d-online.com/blog/2019/02/12/appearances-can-be-deceiving/ "Appearances can be deceiving.")
* [The E3D ToolChanger - Pricing Breakdown](../../../../../../blog/2019/02/05/the-e3d-toolchanger-pricing-breakdown/index.html "The E3D ToolChanger - Pricing Breakdown")
* [60 Second Tips: Bowden v Direct Drive](https://e3d-online.com/blog/2019/01/30/60-second-tips-bowden-v-direct-drive/ "60 Second Tips: Bowden v Direct Drive")
* [The E3D ToolChanger - Beta 30 is taking shape!](../../../../../../blog/2019/01/23/the-e3d-toolchanger-beta-30-is-taking-shape/index.html "The E3D ToolChanger - Beta 30 is taking shape!")
* [60 Second Tips: Storing your filament](https://e3d-online.com/blog/2019/01/21/60-second-tips-storing-your-filament/ "60 Second Tips: Storing your filament")

**Categories**

* [60 Second Tips](https://e3d-online.com/blog/category/60-second-tips/ "60 Second Tips")  (1)
* [Announcements](https://e3d-online.com/blog/category/announcements/ "Announcements")  (7)
* [Contests](https://e3d-online.com/blog/category/contests/ "Contests")  (3)
* [New Products](https://e3d-online.com/blog/category/new-products/ "New Products")  (24)
* [News and Info](https://e3d-online.com/blog/category/news-and-info/ "News and Info")  (10)
* [Research & Development](https://e3d-online.com/blog/category/research-development/ "Research & Development")  (16)
* [Uncategorized](https://e3d-online.com/blog/category/uncategorized/ "Uncategorized")  (3)

**Recent Comments**

* Georgia Willans on [The E3D ToolChanger - Beta 30 is taking shape!](../../../../../../blog/2019/01/23/the-e3d-toolchanger-beta-30-is-taking-shape/index.html#comment-37264 "Georgia Willans")
* Danilo on [Water is Cool.](https://e3d-online.com/blog/2017/12/20/cool-water/#comment-36397 "Danilo")
* Lifeng on [The E3D ToolChanger - Beta 30 is taking shape!](../../../../../../blog/2019/01/23/the-e3d-toolchanger-beta-30-is-taking-shape/index.html#comment-36084 "Lifeng")
* Georgia Willans on [ToolChanger: The update you've all been waiting for...](../../../../../../blog/2019/04/18/toolchanger-the-update-youve-all-been-waiting-for/index.html#comment-35963 "Georgia Willans")
* sebastien chedal-bornu on [ToolChanger: The update you've all been waiting for...](../../../../../../blog/2019/04/18/toolchanger-the-update-youve-all-been-waiting-for/index.html#comment-34524 "sebastien chedal-bornu")

**Meta**

* [WordPress.org](http://wordpress.org/ "Powered by WordPress, state-of-the-art semantic personal publishing platform.")
* [Magento](http://www.magentocommerce.com/ "Magento eCommerce")
* [Magento WordPress Integration](https://fishpig.co.uk/magento/wordpress-integration/ "Magento WordPress Integration")
* [Magento Extensions](https://fishpig.co.uk/magento/extensions/ "Magento Extensions")

**Tag Cloud**

* [0.15](https://e3d-online.com/blog/tag/0-15/)
* [1.75mm](https://e3d-online.com/blog/tag/1-75mm/)
* [1/75mm](https://e3d-online.com/blog/tag/175mm/)
* [2GT](https://e3d-online.com/blog/tag/2gt/)
* [3D Meetup](https://e3d-online.com/blog/tag/3d-meetup/)
* [3d print](https://e3d-online.com/blog/tag/3d-print/)
* [3d printer](https://e3d-online.com/blog/tag/3d-printer/)
* [3d printing](https://e3d-online.com/blog/tag/3d-printing/)
* [3DMakerNoob](https://e3d-online.com/blog/tag/3dmakernoob/)
* [3DMN](https://e3d-online.com/blog/tag/3dmn/)
* [3dp](https://e3d-online.com/blog/tag/3dp/)
* [3dprinter](https://e3d-online.com/blog/tag/3dprinter/)
* [3DPrinting](https://e3d-online.com/blog/tag/3dprinting/)
* [3mm](https://e3d-online.com/blog/tag/3mm/)
* [60 Second Tips](https://e3d-online.com/blog/tag/60-second-tips/)
* [abrasive materials](https://e3d-online.com/blog/tag/abrasive-materials/)
* [ABS](https://e3d-online.com/blog/tag/abs/)
* [aero](https://e3d-online.com/blog/tag/aero/)
* [air](https://e3d-online.com/blog/tag/air/)
* [aleph objects](https://e3d-online.com/blog/tag/aleph-objects/)
* [all metal](https://e3d-online.com/blog/tag/all-metal/)
* [alloy](https://e3d-online.com/blog/tag/alloy/)
* [announcement](https://e3d-online.com/blog/tag/announcement/)
* [april 1st](https://e3d-online.com/blog/tag/april-1st/)
* [april fools](https://e3d-online.com/blog/tag/april-fools/)
* [aqua](https://e3d-online.com/blog/tag/aqua/)
* [ASA](https://e3d-online.com/blog/tag/asa/)
* [BCN3D](https://e3d-online.com/blog/tag/bcn3d/)
* [BCN3D HotEnd](https://e3d-online.com/blog/tag/bcn3d-hotend/)
* [bearing](https://e3d-online.com/blog/tag/bearing/)
* [bearinggate](https://e3d-online.com/blog/tag/bearinggate/)
* [bearings](https://e3d-online.com/blog/tag/bearings/)
* [beginners](https://e3d-online.com/blog/tag/beginners/)
* [Belts](https://e3d-online.com/blog/tag/belts/)
* [Beta](https://e3d-online.com/blog/tag/beta/)
* [beta test](https://e3d-online.com/blog/tag/beta-test/)
* [Beta Testers](https://e3d-online.com/blog/tag/beta-testers/)
* [beta testing](https://e3d-online.com/blog/tag/beta-testing/)
* [Beta30](https://e3d-online.com/blog/tag/beta30/)
* [big layers](https://e3d-online.com/blog/tag/big-layers/)
* [bigbox](https://e3d-online.com/blog/tag/bigbox/)
* [bl touch](https://e3d-online.com/blog/tag/bl-touch/)
* [blocks](https://e3d-online.com/blog/tag/blocks/)
* [blog](https://e3d-online.com/blog/tag/blog/)
* [blue socks](https://e3d-online.com/blog/tag/blue-socks/)
* [bowden](https://e3d-online.com/blog/tag/bowden/)
* [bowyer](https://e3d-online.com/blog/tag/bowyer/)
* [brass](https://e3d-online.com/blog/tag/brass/)
* [breakaway](https://e3d-online.com/blog/tag/breakaway/)
* [british tea](https://e3d-online.com/blog/tag/british-tea/)
* [bushings](https://e3d-online.com/blog/tag/bushings/)
* [capricorn](https://e3d-online.com/blog/tag/capricorn/)
* [carbon](https://e3d-online.com/blog/tag/carbon/)
* [carbon fiber](https://e3d-online.com/blog/tag/carbon-fiber/)
* [carbon fibre](https://e3d-online.com/blog/tag/carbon-fibre/)
* [CarbonFibre](https://e3d-online.com/blog/tag/carbonfibre/)
* [cheap](https://e3d-online.com/blog/tag/cheap/)
* [chimera](https://e3d-online.com/blog/tag/chimera/)
* [clean nozzles](https://e3d-online.com/blog/tag/clean-nozzles/)
* [clean prints](https://e3d-online.com/blog/tag/clean-prints/)
* [clips](https://e3d-online.com/blog/tag/clips/)
* [collet](https://e3d-online.com/blog/tag/collet/)
* [collet clips](https://e3d-online.com/blog/tag/collet-clips/)
* [colorfabb](https://e3d-online.com/blog/tag/colorfabb/)
* [colours](https://e3d-online.com/blog/tag/colours/)
* [competition](https://e3d-online.com/blog/tag/competition/)
* [composite](https://e3d-online.com/blog/tag/composite/)
* [constraint](https://e3d-online.com/blog/tag/constraint/)
* [contest](https://e3d-online.com/blog/tag/contest/)
* [copper](https://e3d-online.com/blog/tag/copper/)
* [copper alloy](https://e3d-online.com/blog/tag/copper-alloy/)
* [custom](https://e3d-online.com/blog/tag/custom/)
* [cyclops](https://e3d-online.com/blog/tag/cyclops/)
* [dagoma](https://e3d-online.com/blog/tag/dagoma/)
* [degradation](https://e3d-online.com/blog/tag/degradation/)
* [desiccant](https://e3d-online.com/blog/tag/desiccant/)
* [design](https://e3d-online.com/blog/tag/design/)
* [details](https://e3d-online.com/blog/tag/details/)
* [development](https://e3d-online.com/blog/tag/development/)
* [direct drive](https://e3d-online.com/blog/tag/direct-drive/)
* [dissolve](https://e3d-online.com/blog/tag/dissolve/)
* [dragon](https://e3d-online.com/blog/tag/dragon/)
* [dragon-off](https://e3d-online.com/blog/tag/dragon-off/)
* [dragonoff](https://e3d-online.com/blog/tag/dragonoff/)
* [dual](https://e3d-online.com/blog/tag/dual/)
* [dual extrusion](https://e3d-online.com/blog/tag/dual-extrusion/)
* [duet](https://e3d-online.com/blog/tag/duet/)
* [duet 3d](https://e3d-online.com/blog/tag/duet-3d/)
* [e3d](https://e3d-online.com/blog/tag/e3d/)
* [e3d-online](https://e3d-online.com/blog/tag/e3d-online/)
* [e3d-v6](https://e3d-online.com/blog/tag/e3d-v6/)
* [e3donline](https://e3d-online.com/blog/tag/e3donline/)
* [edge](https://e3d-online.com/blog/tag/edge/)
* [education](https://e3d-online.com/blog/tag/education/)
* [enclosure](https://e3d-online.com/blog/tag/enclosure/)
* [engineering](https://e3d-online.com/blog/tag/engineering/)
* [Exhibition](https://e3d-online.com/blog/tag/exhibition/)
* [experiment](https://e3d-online.com/blog/tag/experiment/)
* [experimental](https://e3d-online.com/blog/tag/experimental/)
* [extruder](https://e3d-online.com/blog/tag/extruder/)
* [extrusion](https://e3d-online.com/blog/tag/extrusion/)
* [failure](https://e3d-online.com/blog/tag/failure/)
* [filament](https://e3d-online.com/blog/tag/filament/)
* [filament storage](https://e3d-online.com/blog/tag/filament-storage/)
* [filastruder](https://e3d-online.com/blog/tag/filastruder/)
* [FinalDesign](https://e3d-online.com/blog/tag/finaldesign/)
* [fine](https://e3d-online.com/blog/tag/fine/)
* [fix](https://e3d-online.com/blog/tag/fix/)
* [flexibles](https://e3d-online.com/blog/tag/flexibles/)
* [Flowalistik](https://e3d-online.com/blog/tag/flowalistik/)
* [friction](https://e3d-online.com/blog/tag/friction/)
* [Gates](https://e3d-online.com/blog/tag/gates/)
* [gearing](https://e3d-online.com/blog/tag/gearing/)
* [gifs](https://e3d-online.com/blog/tag/gifs/)
* [gnu](https://e3d-online.com/blog/tag/gnu/)
* [gpl](https://e3d-online.com/blog/tag/gpl/)
* [groovemount](https://e3d-online.com/blog/tag/groovemount/)
* [GT2](https://e3d-online.com/blog/tag/gt2/)
* [guide](../../../../tag/guide/README.md)
* [Hangprinter](https://e3d-online.com/blog/tag/hangprinter/)
* [hard wearing](https://e3d-online.com/blog/tag/hard-wearing/)
* [hardened hobbs](https://e3d-online.com/blog/tag/hardened-hobbs/)
* [hardened steel](https://e3d-online.com/blog/tag/hardened-steel/)
* [Heated Beds](https://e3d-online.com/blog/tag/heated-beds/)
* [Heater Cartridges](https://e3d-online.com/blog/tag/heater-cartridges/)
* [heatsink](https://e3d-online.com/blog/tag/heatsink/)
* [high resolution](https://e3d-online.com/blog/tag/high-resolution/)
* [High Temp](https://e3d-online.com/blog/tag/high-temp/)
* [high-temperature](https://e3d-online.com/blog/tag/high-temperature/)
* [HIPS](https://e3d-online.com/blog/tag/hips/)
* [hiwin](https://e3d-online.com/blog/tag/hiwin/)
* [hobbs](https://e3d-online.com/blog/tag/hobbs/)
* [hot end](https://e3d-online.com/blog/tag/hot-end/)
* [hotend](https://e3d-online.com/blog/tag/hotend/)
* [how to guides](../../../../tag/how-to-guides/README.md)
* [Idlers](https://e3d-online.com/blog/tag/idlers/)
* [igus](https://e3d-online.com/blog/tag/igus/)
* [improvement](https://e3d-online.com/blog/tag/improvement/)
* [insulation](https://e3d-online.com/blog/tag/insulation/)
* [joke](https://e3d-online.com/blog/tag/joke/)
* [kit](https://e3d-online.com/blog/tag/kit/)
* [kraken](https://e3d-online.com/blog/tag/kraken/)
* [lay up](https://e3d-online.com/blog/tag/lay-up/)
* [legends](https://e3d-online.com/blog/tag/legends/)
* [licence](https://e3d-online.com/blog/tag/licence/)
* [licencing](https://e3d-online.com/blog/tag/licencing/)
* [lids](https://e3d-online.com/blog/tag/lids/)
* [lidsink](https://e3d-online.com/blog/tag/lidsink/)
* [lifetimeguarantee](https://e3d-online.com/blog/tag/lifetimeguarantee/)
* [lite 6](https://e3d-online.com/blog/tag/lite-6/)
* [lite6](https://e3d-online.com/blog/tag/lite6/)
* [lulzbot](https://e3d-online.com/blog/tag/lulzbot/)
* [MachinedAluminum](https://e3d-online.com/blog/tag/machinedaluminum/)
* [material X](https://e3d-online.com/blog/tag/material-x/)
* [Matx](https://e3d-online.com/blog/tag/matx/)
* [mendel90](https://e3d-online.com/blog/tag/mendel90/)
* [mirrored](https://e3d-online.com/blog/tag/mirrored/)
* [molding](https://e3d-online.com/blog/tag/molding/)
* [molds](https://e3d-online.com/blog/tag/molds/)
* [molecules](https://e3d-online.com/blog/tag/molecules/)
* [MoonsMotors](https://e3d-online.com/blog/tag/moonsmotors/)
* [motion](https://e3d-online.com/blog/tag/motion/)
* [motion system](https://e3d-online.com/blog/tag/motion-system/)
* [MotionSystem](https://e3d-online.com/blog/tag/motionsystem/)
* [moulding](https://e3d-online.com/blog/tag/moulding/)
* [moulds](https://e3d-online.com/blog/tag/moulds/)
* [mouling](https://e3d-online.com/blog/tag/mouling/)
* [multi](https://e3d-online.com/blog/tag/multi/)
* [multi-extrusion](https://e3d-online.com/blog/tag/multi-extrusion/)
* [Multi-Material](https://e3d-online.com/blog/tag/multi-material/)
* [multi-matierial](https://e3d-online.com/blog/tag/multi-matierial/)
* [multicolor](https://e3d-online.com/blog/tag/multicolor/)
* [multicolour](https://e3d-online.com/blog/tag/multicolour/)
* [new](https://e3d-online.com/blog/tag/new/)
* [new product](https://e3d-online.com/blog/tag/new-product/)
* [new products](https://e3d-online.com/blog/tag/new-products/)
* [nickel](https://e3d-online.com/blog/tag/nickel/)
* [non-stick](https://e3d-online.com/blog/tag/non-stick/)
* [Nozzle X](https://e3d-online.com/blog/tag/nozzle-x/)
* [nozzles](https://e3d-online.com/blog/tag/nozzles/)
* [NozzleX](https://e3d-online.com/blog/tag/nozzlex/)
* [octoprint](https://e3d-online.com/blog/tag/octoprint/)
* [open source](https://e3d-online.com/blog/tag/open-source/)
* [oshw](https://e3d-online.com/blog/tag/oshw/)
* [patents](https://e3d-online.com/blog/tag/patents/)
* [petg](https://e3d-online.com/blog/tag/petg/)
* [physics](https://e3d-online.com/blog/tag/physics/)
* [plastic](https://e3d-online.com/blog/tag/plastic/)
* [plus](https://e3d-online.com/blog/tag/plus/)
* [polymer](https://e3d-online.com/blog/tag/polymer/)
* [prank](https://e3d-online.com/blog/tag/prank/)
* [print big](https://e3d-online.com/blog/tag/print-big/)
* [print fast](https://e3d-online.com/blog/tag/print-fast/)
* [printsmall](https://e3d-online.com/blog/tag/printsmall/)
* [product release](https://e3d-online.com/blog/tag/product-release/)
* [Production](https://e3d-online.com/blog/tag/production/)
* [prusa](https://e3d-online.com/blog/tag/prusa/)
* [ptfe](https://e3d-online.com/blog/tag/ptfe/)
* [pulleys](https://e3d-online.com/blog/tag/pulleys/)
* [pva](https://e3d-online.com/blog/tag/pva/)
* [queue](https://e3d-online.com/blog/tag/queue/)
* [R&D](https://e3d-online.com/blog/tag/rd/)
* [reprap](https://e3d-online.com/blog/tag/reprap/)
* [research](https://e3d-online.com/blog/tag/research/)
* [resistance](https://e3d-online.com/blog/tag/resistance/)
* [resistant](https://e3d-online.com/blog/tag/resistant/)
* [retirement](https://e3d-online.com/blog/tag/retirement/)
* [richard](https://e3d-online.com/blog/tag/richard/)
* [richrap](https://e3d-online.com/blog/tag/richrap/)
* [RIP](https://e3d-online.com/blog/tag/rip/)
* [roary](https://e3d-online.com/blog/tag/roary/)
* [runners up](https://e3d-online.com/blog/tag/runners-up/)
* [Sam](https://e3d-online.com/blog/tag/sam/)
* [Sanjay](https://e3d-online.com/blog/tag/sanjay/)
* [scaffold](https://e3d-online.com/blog/tag/scaffold/)
* [scaffp;d](https://e3d-online.com/blog/tag/scaffpd/)
* [Servo](https://e3d-online.com/blog/tag/servo/)
* [setups](https://e3d-online.com/blog/tag/setups/)
* [shiny](https://e3d-online.com/blog/tag/shiny/)
* [silicone](https://e3d-online.com/blog/tag/silicone/)
* [silicone socks](https://e3d-online.com/blog/tag/silicone-socks/)
* [slic3r](https://e3d-online.com/blog/tag/slic3r/)
* [small](https://e3d-online.com/blog/tag/small/)
* [Snap](https://e3d-online.com/blog/tag/snap/)
* [socks](https://e3d-online.com/blog/tag/socks/)
* [soluble](https://e3d-online.com/blog/tag/soluble/)
* [solution](https://e3d-online.com/blog/tag/solution/)
* [spoolworks](https://e3d-online.com/blog/tag/spoolworks/)
* [steel](https://e3d-online.com/blog/tag/steel/)
* [StepperMotor](https://e3d-online.com/blog/tag/steppermotor/)
* [stl](https://e3d-online.com/blog/tag/stl/)
* [storing filament](https://e3d-online.com/blog/tag/storing-filament/)
* [stress-test](https://e3d-online.com/blog/tag/stress-test/)
* [styrene](https://e3d-online.com/blog/tag/styrene/)
* [Super Volcano](https://e3d-online.com/blog/tag/super-volcano/)
* [SuperVolcano](https://e3d-online.com/blog/tag/supervolcano/)
* [support](../../../../tag/support/README.md)
* [Sweden](https://e3d-online.com/blog/tag/sweden/)
* [SWRRF](https://e3d-online.com/blog/tag/swrrf/)
* [system](https://e3d-online.com/blog/tag/system/)
* [tct](https://e3d-online.com/blog/tag/tct/)
* [tct show](https://e3d-online.com/blog/tag/tct-show/)
* [tct17](https://e3d-online.com/blog/tag/tct17/)
* [tct2017](https://e3d-online.com/blog/tag/tct2017/)
* [tea](https://e3d-online.com/blog/tag/tea/)
* [tech](https://e3d-online.com/blog/tag/tech/)
* [teeth](https://e3d-online.com/blog/tag/teeth/)
* [thermal](https://e3d-online.com/blog/tag/thermal/)
* [tiny](https://e3d-online.com/blog/tag/tiny/)
* [titan](https://e3d-online.com/blog/tag/titan/)
* [titan aero](https://e3d-online.com/blog/tag/titan-aero/)
* [titan aqua](https://e3d-online.com/blog/tag/titan-aqua/)
* [Tom Sanladerer](https://e3d-online.com/blog/tag/tom-sanladerer/)
* [Toms 3DP](https://e3d-online.com/blog/tag/toms-3dp/)
* [tool-changer](https://e3d-online.com/blog/tag/tool-changer/)
* [toolchanger](https://e3d-online.com/blog/tag/toolchanger/)
* [ToolChanger Comp](https://e3d-online.com/blog/tag/toolchanger-comp/)
* [Torbjorn](https://e3d-online.com/blog/tag/torbjorn/)
* [torture-test](https://e3d-online.com/blog/tag/torture-test/)
* [trade show](https://e3d-online.com/blog/tag/trade-show/)
* [ultimaker](https://e3d-online.com/blog/tag/ultimaker/)
* [ultimaker 3](https://e3d-online.com/blog/tag/ultimaker-3/)
* [update](https://e3d-online.com/blog/tag/update/)
* [upgrade](https://e3d-online.com/blog/tag/upgrade/)
* [v6](https://e3d-online.com/blog/tag/v6/)
* [value](https://e3d-online.com/blog/tag/value/)
* [volcano](https://e3d-online.com/blog/tag/volcano/)
* [water](https://e3d-online.com/blog/tag/water/)
* [water cooled](https://e3d-online.com/blog/tag/water-cooled/)
* [water cooling](https://e3d-online.com/blog/tag/water-cooling/)
* [wearing](https://e3d-online.com/blog/tag/wearing/)
* [WearTesting](https://e3d-online.com/blog/tag/weartesting/)
* [winners](https://e3d-online.com/blog/tag/winners/)
* [x-robots](https://e3d-online.com/blog/tag/x-robots/)
* [xt](https://e3d-online.com/blog/tag/xt/)
* [xt-cf20](https://e3d-online.com/blog/tag/xt-cf20/)

**October 2019**

| M | T | W | T | F | S | S |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- |
| [« May](https://e3d-online.com/blog/2019/05/) | | |  |  | | |
|  | 1 | 2 | 3 | 4 | 5 | 6 |
| 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| 21 | 22 | 23 | 24 | 25 | 26 | 27 |
| 28 | 29 | 30 | 31 |  |  |  |
