<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20170728002212/http://e3d-online.com/blog/is-carbon-killing-your-nozzle from 2017-07-28. Text and pictures belong to E3D-Online Ltd.

# Is carbon killing your nozzle? A technical analysis and solution from E3D.

# Is carbon killing your nozzle? A technical analysis and solution from E3D.

**Posted On:** 2015-09-09 20:18:43 ; **Read:** 25723 time(s)

For those that don’t want to read the whole essay below: In summary - Yes, carbon filled filaments will cause rapid and significant damage to standard nozzles. Don’t fear however! We’ve developed a new, incredibly wear-resistant nozzle that basically eliminates wear, and they’re available in a range of popular sizes for both E3D-v6 and Volcano nozzles. [Get them here.](../../../index.php/README.md)

If you’re interested in the gory technical details and want to see some really cool microscope analysis of nozzle wear then read on!

[![](https://lh3.googleusercontent.com/gSPzX2GE1zwJS3C-Rdz2-yH6VDEY8Y-73quHlfEeLn0SHO4c4ZrjgoL0_pMlx9XVq_0SqTNJnRJmFUp3ZhqFknsHfXoPvnyaLVxicWp99eCRxQzSStTJWPGW50O5m9QfMDXMIXOt)](../../../index.php/README.md)

New filaments, with weird and wonderful fillers, appear all the time. We wanted to investigate what impact these materials have on our hotends.

More and more companies are now selling materials with short chopped carbon fibre or glass mixed with a resin. Materials like ColorFabb XT-CF20 and Proto-Pasta Carbon Fibre PLA, along with many others, are making a splash on the market due to their large boosts in stiffness. Many other filled materials exist (ColorFabb BronzeFill, ProtoPasta Stainless Steel PLA): all these metal-filled materials will cause nozzle wear too.

Almost all filament manufacturers give a vague warning about carbon fiber or other filled filaments causing “additional wear” on the nozzle of your printer. What does this mean? Is printing carbon going to destroy your printer? How quickly? What can be done? We decided to do some in-depth testing to see if there was an issue and, if so, try and come up with a solution.

# **The problem.**

To get a handle on wear rates we ran some controlled tests with our standard nozzles.

We took a brand new brass 0.40mm nozzle, fitted it to our machine, and printed 250g of ColorFabb XT-CF20. We then took that nozzle and cut it in half, and inspected it under the microscope.

What we saw was pretty surprising:

![](https://lh6.googleusercontent.com/KoddqdSHKqnxFTGrxHqqagrjarK8E4Jg1-vHeCgW62jVG8mT4AoK5EIyx4jTmsgz3EYsdh5ctHBAgbbwjDDL5EvUNmmWTPgvxmNpxEbXvacjalmKp66HWQnJg_V5lyCftOoxXQwC)

**The nozzle on the left printed carbon, the nozzle on the right is new and un-used.**

![](https://lh3.googleusercontent.com/ppAQ0rXLdvx_THxRcWxZeFhoE61dy2A6pTWGTiaCSG_m3-IjykTtmOphccBEGzXdg7rzsB0S9kfa1HE_ckojimgZ44lpmZ54rPy-5pJR23U4w_1qchHgm89fUELUXYM-HhZpcspD)

The tip of the nozzle has worn significantly, being worn down making the nozzle shorter in overall length. The tip of the nozzle has also been rounded over into a dome shape due to abrasion. Most surprising was the level of wear on the inside of the nozzle orifice which has been significantly opened up in diameter and has worn in an ugly uneven fashion.

![](https://lh6.googleusercontent.com/ZGToM7AXn3fhbgDcQIS6J4lgAnzyfm4lla8oQzu3QKTl__acBwuy_-ZnjfEPrb_IdWnGRdEX0JCk23pV9LQhvkbT958yf5f_AFSWi0V9n6bTAzhdTJMxS56tTKrAWvbiKbLcriZv)

The wear on the inside of the nozzle orifice causes the nozzle to taper out in diameter. Furthermore, for some inexplicable reason the wear is greatest in the middle, causing an ovoid type wear cavity in the nozzle orifice.

As a control we took the nozzle that was previously on the machine, which had printed many many kilos of standard materials with no abrasive fillers over the course of a few months, and cross sectioned it for the microscope too.

![](https://lh3.googleusercontent.com/zo-s9S5J1JOavf82g02SW4fuG3S1LDAFTaVO8njYf8FNnmRtLYZvnjpj0sOOoKSFg3M_PSNK9vnfJo6meQG-jggOLrteGnt3zKQykgF6g9Doej3ZupAr2Mnmi5eSFF19sN05WtNS)

![](https://lh6.googleusercontent.com/M8_841I-2mFrD96a79sqKlYa8tUZbrM6jzzh9M-jU7Xq_er8x1Voq8kIJBAbizzI432YLJ8iO2M5fNgyquai-7l1hy8B8cEwCGxYAv4ka4VE-hMYwuTDhM9Mzezj2E3qGOD47abX)

There was no observable wear at all on the nozzle that had printed only standard materials.

Just to be sure, we sacrificed another nozzle at the altar of carbon and ran the same test again; 250g XT-CF20, standard brass 0.40mm nozzle.

![](https://lh5.googleusercontent.com/jUsIVwXBBikj0MkQRtU_0Eue7oHE8j7BuWouR83kluHT-izBgHplRarNmi3NUNwA2C0V-Q12R5uyE9UR1tsi01Y-xIn36xTnvGEr8P0Zllu_7KAPZZ8peUWs766efYLTUBi6HUlp)

For this nozzle we took some particularly nasty solvents and cleaned away any residue of the carbon filled resin. You can clearly see that the wear caused is not a nice even polishing, but a really nasty gouging, resulting in deep sharp ridges and grooves inside the orifice. The wear pattern was pretty much identical to the prior test, confirming our results.

![](https://lh6.googleusercontent.com/f9VciFFbiVfQobJP-BzjRQQJQJbh2qOln2hlqfEtgWzXbokVY4OTXoV7mfBwOuT3x3NKqu6445t5Bizbh733ULNjORR0ii4K6i8IYDrDDz4gSdIK6CyiJ_37R0HhkhX86BDzkLRg)

Clearly, after only 250g of carbon fibre the nozzle has been significantly degraded: I would consider this nozzle wrecked. Although it will still print this is going to result in unpredictable erratic printing results. 250g is really not a lot of material, around 1/3rd of a spool, and although nozzles are cheap (£4.50) compared to the material itself (£38), having to install a new nozzle 3 times over for a single spool isn’t a proper solution.

So if we want to print carbon we really need something more wear resistant, a lot more wear resistant. We introduced stainless steel nozzles some time ago, before the introduction of carbon filled materials. However these weren’t designed for wear resistance, they were for applications such as food and medical where the use of brass, which has a minute lead content, is unacceptable. Stainless does fare better than brass, wearing at around 30% the rate of brass nozzles, but eventually after a single spool of material you end up with a nozzle that has sustained the same damage levels.

# The Solution.

We took our standard nozzle design, and applied some material science. By changing from brass to a carefully selected steel, and then post-processing that steel nozzle with a combination of thermal and chemical treatments we can create an extremely hard and wear resistant nozzle.

![](https://lh5.googleusercontent.com/E3kjNHsAtNqCi267sE7RT93isPZUvf3U3eDI7dLZexB50Nbq476uBk-R29mrSGt1lUdtna1MUUclyekBpH5Hjz6a_0si04szegaXnfB9ZyNt8YGgmn6SqPbPjYZQZ7_hrFtyqrS8)

The results are striking, and pretty self explanatory. Even more so because the hardened steel nozzle to the right has printed 2.5kg of various carbon filled materials, and glass filled materials too. Ten times the amount of material (250g) that the brass nozzle on the left has printed.

The nozzle was so hard it was extremely difficult to cut in half for a cross section view under the microscope! We had to resort to abrasive grinding to take off one side of the nozzle to see inside.

![](https://lh3.googleusercontent.com/SYL89aAK_x2wpvkjsguop7PaRHP6gG_SmI8TkLDCr-DUZQe36YkzI6fn_7TfWpDLQHFXlCsll8xijdVHf2N6rHSm5f6QiMenTVAgX257yCE3n3ZjEeduuzQeB9Dr0QAsPOKICaXK)

Looking at the two head on now, you can see how the hardened nozzle has completely retained it’s original shape with zero observable wear. (The slight radiusing around the circumference of the tip flat is intentional and created when the nozzle is machined) The brass nozzle orifice is larger, and no longer round or even. The length of the nozzle has been worn down, and the definition of the tip flat has been completely erased, worn into a rough dome on the end of the nozzle.

![](https://lh5.googleusercontent.com/Pyfd3xM0bK2-r58pcsZu6YVvs9nDhHvdSMFHQ0VmO9fHOk9WNxeewS18A3ztEznW7Y24CX_NAVWGOJ9EfcCbMfELCHtgrh9OTSY_Gj8Y8k886XhmoiSqTV258h5seqKJpfCnQEi3)

In all our observation and testing, despite really trying to cause wear with **every weird and nasty filament** in our filament arsenal (which is extensive), the nozzle appears to be experiencing **zero observable wear.**

We’re introducing these nozzles as a new product immediately. We’re producing them in a **range of popular sizes** for both standard **E3D-v6 HotEnds**, as well as **E3D-Volcano** nozzles. Production is a complex process, involving machining and extensive post-processing. This means we have somewhat **limited stock at present,** but we’re refining our process and increasing capacity.

Because of the thermal and chemical treatment applied to the nozzle they do have a bit of a dark, sometimes uneven looking coloration and surface finish, and there can be a small amount of residue on the nozzles despite our final cleaning process. The coloration variance is normal and doesn’t affect function, any residue left on the nozzle will quickly be flushed in the first few millimetres of extrusion, especially if you flush it out with an abrasive filled material!

Paying a little extra for a hardened, wear-resistant nozzle makes both practical and economic sense. By the time you’ve printed a single spool of abrasive filament you’re saving money. It also saves a lot of time as you won’t be constantly replacing worn out nozzles. Furthermore you’ll be future-proofed for upcoming materials, we think these nozzles should be able to handle just about anything the material manufacturers think of next.

​

[Our Hardened Steel Nozzles are immediately available in limited quantities, and can be purchased through our store.](../../../index.php/README.md)

[![](https://lh6.googleusercontent.com/XP-KaX1RgnK8jtqryYpMhNiFNrG1xXwPFV32Fq7HRLOrpV9F39uWa0obUHQOobG_K9AeXc_DfDrPM_JDG7r5QgrW9RP4bHhOqfTN8wWc3Ft5CdrfVXBLpYzgMHUpvRQEoLUThJI8)](../../../index.php/README.md)

[![Is carbon killing your nozzle? A technical analysis and solution from E3D.](http://e3d-online.com/image/cache/data/nozzles/BrassHardComparisonWeb-100x100.jpg "Is carbon killing your nozzle? A technical analysis and solution from E3D.")](http://e3d-online.com/image/cache/data/nozzles/BrassHardComparisonWeb-1000x1000.jpg "Is carbon killing your nozzle? A technical analysis and solution from E3D.")

## Related Products

[![v6 Extra Nozzle - Hardened Steel - 3mm x 0.40mm](http://e3d-online.com/image/cache/data/nozzles/two-wear-resistant-nozzles-web-250x250.png)](http://e3d-online.com/V6-nozzle-hardened-steel-3mmx0.4mm)

[v6 Extra Nozzle - Hardened Steel - 3mm x 0.40mm](http://e3d-online.com/V6-nozzle-hardened-steel-3mmx0.4mm)

£15.00

Add to Cart

[![v6 Extra Nozzle - Hardened Steel - 1.75mm x 0.40mm](http://e3d-online.com/image/cache/data/nozzles/two-wear-resistant-nozzles-web-250x250.png)](http://e3d-online.com/V6-Nozzle-Hardened-Steel-1.75mmx0.4mm)

[v6 Extra Nozzle - Hardened Steel - 1.75mm x 0.40mm](http://e3d-online.com/V6-Nozzle-Hardened-Steel-1.75mmx0.4mm)

£15.00

Add to Cart

[![v6 Extra Nozzle - Hardened Steel - 1.75mm x 0.25mm](http://e3d-online.com/image/cache/data/nozzles/two-wear-resistant-nozzles-web-250x250.png)](../../V6-nozzle-hardened-steel-1.75mmx0.25mm/README.md)

[v6 Extra Nozzle - Hardened Steel - 1.75mm x 0.25mm](../../V6-nozzle-hardened-steel-1.75mmx0.25mm/README.md)

£17.50

Add to Cart

[![v6 Extra Nozzle - Hardened Steel - 3mm x 0.25mm](http://e3d-online.com/image/cache/data/nozzles/two-wear-resistant-nozzles-web-250x250.png)](http://e3d-online.com/V6-nozzle-hardened-steel-3mmx0.25mm)

[v6 Extra Nozzle - Hardened Steel - 3mm x 0.25mm](http://e3d-online.com/V6-nozzle-hardened-steel-3mmx0.25mm)

£17.50

Add to Cart

[![v6 Extra Nozzle - Hardened Steel - 1.75mm x 0.80mm](http://e3d-online.com/image/cache/data/nozzles/two-wear-resistant-nozzles-web-250x250.png)](../../V6-Nozzle-Hardened-Steel-1.75mmx0.8mm/README.md)

[v6 Extra Nozzle - Hardened Steel - 1.75mm x 0.80mm](../../V6-Nozzle-Hardened-Steel-1.75mmx0.8mm/README.md)

£15.00

Add to Cart

[![v6 Extra Nozzle - Hardened Steel - 3mm x 0.80mm](http://e3d-online.com/image/cache/data/nozzles/two-wear-resistant-nozzles-web-250x250.png)](http://e3d-online.com/V6-Nozzle-Hardened-Steel-3mmx0.8mm)

[v6 Extra Nozzle - Hardened Steel - 3mm x 0.80mm](http://e3d-online.com/V6-Nozzle-Hardened-Steel-3mmx0.8mm)

£15.00

Add to Cart

[![Volcano Extra Nozzle - Hardened Steel - 1.75mm x 0.80mm](http://e3d-online.com/image/cache/data/nozzles/volcano-hardened-250x250.png)](../../Volcano-Nozzle-Hardened-Steel-1.75mmx0.8mm/README.md)

[Volcano Extra Nozzle - Hardened Steel - 1.75mm x 0.80mm](../../Volcano-Nozzle-Hardened-Steel-1.75mmx0.8mm/README.md)

£15.00

Add to Cart

[![Volcano Extra Nozzle - Hardened Steel - 3mm x 0.80mm](http://e3d-online.com/image/cache/data/nozzles/volcano-hardened-250x250.png)](http://e3d-online.com/Volcano-Nozzle-Hardened-Steel-3mmx0.8mm)

[Volcano Extra Nozzle - Hardened Steel - 3mm x 0.80mm](http://e3d-online.com/Volcano-Nozzle-Hardened-Steel-3mmx0.8mm)

£15.00

Add to Cart

[![Volcano Extra Nozzle - Hardened Steel - 1.75mm x 1.00mm](http://e3d-online.com/image/cache/data/nozzles/volcano-hardened-250x250.png)](../../Volcano-Nozzle-Hardened-Steel-1.75mmx1.00mm/README.md)

[Volcano Extra Nozzle - Hardened Steel - 1.75mm x 1.00mm](../../Volcano-Nozzle-Hardened-Steel-1.75mmx1.00mm/README.md)

£15.00

Add to Cart

[![Volcano Extra Nozzle - Hardened Steel - 3mm x 1.00mm](http://e3d-online.com/image/cache/data/nozzles/volcano-hardened-250x250.png)](http://e3d-online.com/Volcano-Nozzle-Hardened-Steel-3mmx1.00mm)

[Volcano Extra Nozzle - Hardened Steel - 3mm x 1.00mm](http://e3d-online.com/Volcano-Nozzle-Hardened-Steel-3mmx1.00mm)

£15.00

Add to Cart

**Sticky** | 2016-02-08 19:03:58

Grazi for mankig it nice and EZ.

**Mike Hutchings** | 2016-01-02 19:04:27

As I intend to use my BigBox for printing carbon filled filament, I was wondering what the performance is like when printing with the smaller diameter steel nozzle? As the filler is a non-fusible material I assume that this will impact on small diameter nozzles.Mike

**Pat Ellison** | 2015-12-29 21:01:10

I really enjoyed this article. Many people are not thinking of items such as these. Thanks for doing all that E3D does It's grand to know there is a place to get quality parts and that my printer is using these quality items.

**Eden** | 2015-09-29 10:39:16

Thanks for the investigation, amazing to see how much damage those filaments can do! Just wondering, on the stainless steel nozzels you give a warning that printing speeds will be reduced. Is the same true for these hardened steel nozzels?I mainly use PLA but have a roll of bronzefill that I've not used yet. Will this nozzel give any disadvantage to using with regular PLA?Thanks!

**Eden** | 2015-09-28 10:31:46

Thanks for doing this test! I was amazed at how drastic the results were!Just wondering, for the Stainless Steel nozzles you give a warning that the printing speeds are slightly lower, does the same rule apply for these? I currently only print with normal PLA or colourfabb XT but is there any disadvantage to changing to the carbon nozzle in case i get some abrasive material in the future?

**Michael L Overstreet** | 2015-09-13 21:32:50

It also looks like the nozzles are designed differently too?

Showing 1 to 6 of 6 (1 Pages)
