<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20191023103641/https://e3d-online.com/blog/2016/11/02/scaffold-support/ from 2019-10-23. Text and pictures belong to E3D-Online Ltd.

# Scaffold: A Soluble Support for Total Geometric Freedom | E3Donline | E3D Online

[![Scaffold: A Soluble Support for Total Geometric Freedom](https://e3d-online.com/wp/wp-content/uploads/2017/05/Scaffolda-1024x683.jpg)](index.html "Scaffold: A Soluble Support for Total Geometric Freedom")

https://www.youtube.com/watch?v=3VWd0IN7s9Q&w=854&h=480

**We all know about the age-old overhang problem: The inability to print features that overhang beyond a certain angle.**

Same-material breakaway supports are far from a perfect solution - even with some really great algorithms out there you’re still never going to be able to extract support out of an awkward internal cavity, or deep screw hole. Fragile models break during removal, and the surface finish left behind is poor.

But we’re also restricted in other ways, such as parts that don’t have a large area contact with the bed to hold them down while printing. We also cannot print objects within objects or printed in place mechanisms (some incredibly cunning designs notwithstanding). We created HotEnds - like Chimera - which we thought would really stimulate the use of separate material support. But for quite some time the software and the materials were unable to realise the dream of proper support material for open 3D printing.

![](https://e3d-online.com/wp/wp-content/uploads/2017/05/Scaffold1.jpg)

For years now people have been saying “just use PVA!” or to use HIPS and dissolve it in limonene. But PVA isn’t really up to the task of being a great support material - it really struggles with adhering to build materials. Exceptionally high viscosity results in low flow and the need for high pressures (particularly troublesome with bowden systems). Standard PVA also has another hidden nasty: when heated in the nozzle for an extended period of time the polymer chains begin crosslink and form a new, non-liquid material, with a consistency that resembles sand. Sand cannot be extruded. This kills the nozzle.

HIPS works decently as a support material exclusively for ABS, [and exclusively in breakaway situations](https://youtu.be/WbggvdXT7D4). There’s also a lot of misinformation about the use of Limonene as a solvent for HIPS out there, so let's clear some things up. Limonene does not exclusively dissolve HIPS and leave the ABS unscathed, it has a significant negative effect on the properties of ABS, making it weaker.

The next and most important thing is safety. We hear a lot of voices saying “oh it’s natural and comes from oranges! Totally harmless!” Sure, limonene isn’t very toxic, and a splash or two of it on your hands is unlikely to damage you. However once you dissolve a polymer in this solvent all bets are off. If you get limonene with HIPS dissolved in it on your skin the limonene soaks in and leaches the polymer into your skin. I have personally made this mistake and the tip of my index finger is now permanently damaged with what I can only describe as a polymer tattoo, with significantly diminished sensation and hardened skin, even two years later. It’s also a flammable solvent that produces flammable vapour.

**We had grown complacent, and resigned ourselves to acceptance of not being able to achieve the true and total geometric freedom that 3D printing has the potential to offer.**

This does not need to be the case. Scaffold is a leap forward in soluble and breakaway support material. We really think Scaffold opens up great new capabilities in what is possible on open platform 3D printers.

### **The Story of Scaffold**

Scaffold was born due to a need for awesome support material that works. We set about evaluating all the materials we could get our hands on (some materials that were meant for use as support and some other weird combinations too!): PVA/PVOH, BVOH, and even some other more exotic resins. 

We knew we wanted a support material that could dissolve, and with PVA being the safest option we started with what we saw as the most critical problem - getting it to stick to the build material. Viscosity and cross-linking were problems, but ones that could be worked around. If the material won’t stick then it’s a deal breaker.

Enter our star intern, Max. [Max sat for a very long time, running test print after test print on many many resins](https://youtu.be/keee3ZBQuac) and blends for weeks. Eventually, by using a blend of PVA/PVOH resins we were able to get a material that sticks really well to a range of materials.

![](https://e3d-online.com/wp/wp-content/uploads/2017/05/Scaffold4.jpg)

During the beta period we started working on Edge, and found ways that we could get Edge to stick very effectively to Scaffold. We capitalised on this, and made the two materials such that they would work exceptionally well together as a support and build material combination.

Feedback from beta showed good results, but the already known issues (cross-linking, viscosity) were rearing their head. Finally we hit on an effective way to boost flow without compromising adhesion or solubility. An unexpected bonus here was that it also interrupted the cross-linking process, slowing it down considerably, and once cross-linked the material is less like sand and more of a paste like substance. This means that in most cases you can just purge out the substance and save the nozzle. With this final addition we were happy to remove the Beta caveat and promote Scaffold to a ready to market soluble support material.

### **PVA problems we've completely solved**

* Poor adhesion to materials
  + Scaffold adheres well to Edge, PLA, nylon, PET, and co-polyesters
* Poor melt flow of material through the nozzle
  + Melt flow vastly improved compared to conventional PVA

### **PVA problems we've drastically improved (but still to be aware of)**

* Cross-linking blocking nozzles
  + Resistance to cross-linking considerably increased
  + If cross-linked the material forms a not fully solid (more paste-like) material that can usually still be purged
  + Very long dwelling in a hot nozzle should still be avoided (it would be great if slicers could help in this regard by cooling down inactive nozzles)
* Moisture absorption
  + Less susceptible to moisture absorption, comparable to Nylon
  + Supplied in a nice resealable bag with desiccant for storage and use
  + In-bag-spool holder [available from Thingiverse](https://www.thingiverse.com/thing:1810823) means that material can be kept dry even during use
  + If in doubt, dry it out on a heated bed at 45C

### **What you can do with Scaffold**

The use of Scaffold has transformed the way we design and print parts here at E3D. Having a reliable and easy means of supporting complex overhangs has enabled us to print things that we previously considered out of reach.

![](https://e3d-online.com/wp/wp-content/uploads/2017/05/Scaffold3.gif)

For us, the largest use-case has been in mechanical parts with overhanging internal features. Greg has been working on some exceptionally [challenging parts for a gearbox housing,](http://www.instructables.com/id/3D-Printed-In-Dash-GPS-Navigation-Raspberry-Pi-3/) which utilises geometry that would have previously been completely unfeasible.

Moving beyond simple mechanical parts with tricky geometry we now have vastly expanded abilities to create printed-in-place mechanisms with moving parts.

Beyond the purely functional applications Scaffold provides fantastic new opportunities in design freedom. Some amazing sculpting work has been done to create supportless models, but now that we can abandon the shackles of overhangs you can be as creative as you wish without worrying about the previous constraints.

### **How to get the best out of Scaffold**

Unfortunately you can’t just pop Scaffold into your machine, enable supports, and instantly get perfect results. Printing optimally with soluble and breakaway support requires specific strategies to get the best results. Perhaps the most important of these is having solid interface layers of support material, where the final top layers of support are printed solid, not sparse. These interface layers are now available in many of the popular slicing packages out there, Slic3r, MatterControl, and Simplify3D. Simplify3D has the additional advantage of being able to manually place and remove supports which can be extremely useful. The latest Cura release for the Ultimaker 3 has very good support material generation strategies too (N.B We’ve tested Scaffold with Edge on an Ultimaker 3, which works fantastically).

The correct strategy for soluble support is quite different to same-material breakaway support. The best way of thinking about this is that you are basically creating a “mould” into which you are printing the build material. The surface finish and shape of that “mould” is what will define the shape and surface of the supported build material. The better you can get that supporting structure to form the shape you want of the underside of the model, the better results you get.

Different materials behave quite differently with Scaffold, and selecting an appropriate build material to go alongside is essential. We obviously recommend Edge as a go-to material as it’s been carefully matched to adhere in the goldilocks zone of effective sticking, while still breaking away easily and cleanly. PLA, other PETs, and co-polyesters - like Colorfabb XT - work decently as well but are not quite as perfectly tuned as Edge, with adhesion being lower, but are still effective enough for use in most cases.

Nylon of almost all varieties sticks like hell to Scaffold. Really really sticks. You aren’t going to be breaking it away easily and cleanly like you would with Edge. This does have its upsides though - it really holds the warp-prone nylon in place, and makes rafts a very effective bed surface for printing nylon. Even though you can’t break it away you can of course still remove it with water.

| Material | Soluble | Breakaway | Notes |
| --- | --- | --- | --- |
| Edge | Yes | Yes | Optimised pairing |
| PLA | Yes | Yes | Very usable, good for large parts |
| Nylon | Yes | No | Extremely strong adhesion prevents breakaway but resists warp |
| TPU Flexibles | Yes | Yes | Flexibility provides very satisfying peel-away |
| PET/Co-polyester | Yes | Yes | Usable, but with reduced adhesion |
| ABS | No | No | Does not adhere |

We’ve made some headway in making Scaffold more resistant to moisture but it’s a water soluble support material, so you can’t have your cake and eat it too! To mitigate this we provide Scaffold in a nice resealable bag with desiccant as you would expect. To make things even easier, we’ve designed [an in-bag spool holder](https://www.thingiverse.com/thing:1810823) that can be printed and only needs some minimal hardware that you probably already have on hand.

This means that you only ever need to open the bag once, to get the material onto the holder and fed through the outlet, keeping exposure to atmospheric moisture to a bare minimum.

If you’re using a ram-purge oozeless extrusion technique we find that Lite6 can achieve slightly easier stop-start printing, as the longer PTFE lining into the melt zone allows for more aggressive retraction and less material dwelling in the hot zone. Rafts also always come off really easily, and Scaffold always sticks to the bed exceptionally which helps reduce the need for super accurate bed levelling and improves overall print reliability.

### **Printing Scaffold**

* Print Temperature - 215°C
* Bed Temperature - From 20°C to 55C ideally, but will cope with bed temperatures as high as 110°C
* Print Speed - ~50mm/s
* Support Infill - ~15%
* Support Angle - 45° & -45° (create a crosshatch pattern)
* Dense Solid Layers - 3
* Dense Solid Infill - 90%
* Upper & Lower Separation Layers - 0
* Support Angle - 46° and up
* Support Pillar Resolution - 1mm
* Raft - Yes

### **Removing Scaffold**

1. Remove the print from the Bed
2. Break away as much as is possible
3. Leave submerged in water to soak for ~60 minutes
4. Flush out the part and clean off as much as you can
5. Soak for a further 2 hours or overnight
6. Clean off the remaining Scaffold with scourer pads or scrubbing brushes (for easily accessible areas) bottle brushes (for small openings)
7. Dry the part - take note that there may be some water incursion into the model from soaking that can leak out over time

***Scaffold opens up new possibilities in design freedom. Large overhangs, protruding features and complex models are now all possible thanks to Scaffold. We're incredibly proud of it and hope that you enjoy creating with it as much as we do. Try Scaffold for yourself as part of our [spoolWorks](../../../../../../SpoolWorks/README.md) range, available directly from [E3D-Online](../../../../../../SpoolWorks/E3D-300-SCAFFOLD-GREY/README.md)***

![](https://e3d-online.com/wp/wp-content/uploads/2017/05/Scaffold7.jpg)

Models: ['Fennec Fox'](https://www.thingiverse.com/thing:20748) by Physics\_Dude | ['Knotted Orbit'](https://www.thingiverse.com/thing:512210) by emmett | ['Right Leg Long Bones'](https://www.thingiverse.com/thing:157696) by Mooselake |['Customizable balls in cage'](https://www.thingiverse.com/thing:649898) by rpural | ['Spiral Chess Set'](https://www.thingiverse.com/thing:470700) by BigBadBison

**Categories:** [New Products](https://e3d-online.com/blog/category/new-products/)

**Tags:** [multi-extrusion](https://e3d-online.com/blog/tag/multi-extrusion/), [support](../../../../tag/support/README.md), [breakaway](https://e3d-online.com/blog/tag/breakaway/), [dual extrusion](https://e3d-online.com/blog/tag/dual-extrusion/), [e3d](https://e3d-online.com/blog/tag/e3d/), [e3d-online](https://e3d-online.com/blog/tag/e3d-online/), [filament](https://e3d-online.com/blog/tag/filament/), [edge](https://e3d-online.com/blog/tag/edge/), [plastic](https://e3d-online.com/blog/tag/plastic/), [petg](https://e3d-online.com/blog/tag/petg/), [scaffold](https://e3d-online.com/blog/tag/scaffold/), [pva](https://e3d-online.com/blog/tag/pva/), [soluble](https://e3d-online.com/blog/tag/soluble/), [dissolve](https://e3d-online.com/blog/tag/dissolve/) & [ultimaker 3](https://e3d-online.com/blog/tag/ultimaker-3/)

**Posted On:** November 2, 2016

**Posted By:** [Sanjay Mortimer](https://e3d-online.com/blog/author/sanjay/)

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
