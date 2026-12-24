<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://e3d-online.com/blogs/news/how-to-prepare-prusa-slicer-for-revo-high-flow from 2026-12-24. Text and pictures belong to E3D-Online Ltd.

# How to prepare Prusa slicer for Revo High Flow – E3D

![How to prepare Prusa slicer for Revo High Flow](../../../cdn/shop/articles/Blog_Header_Images_10.png)

Share

Link

This guide intends to show you how to unlock the high-flow capabilities of Prusa slicer. It's a tutorial for realising the optimal high-flow print settings. When experimenting with Revo High Flow, you must carefully balance factors such as acceleration limits, cooling performance, material properties, frame rigidity, and resonance compensation techniques to enable reliable printed parts at higher speeds.

In this guide, we are looking at Prusa slicer. However, the principles covered here will likely be similar to your slicer of choice. We aim to document other popular slicers in due course.

![](https://web.archive.org/web/20240418210823im_/https://cdn.shopify.com/s/files/1/0259/1948/8059/files/Prusaslicer_overview_image.jpg?v=1684142681)

Revo High flow increases the volumetric flow rate that you can print with. The only caveat is that Prusa slicer is set up for standard flow nozzles. What this means is that even if you attempt to bump up the speeds manually, you will still be limited by the following:

* The maximum volumetric flow rate of the filament profiles.
* The auto cooling feature.

## 1. The Volumetric flow rate limit of the filament profile

Prusa slicer filament profiles are prebuilt with various settings that make life a lot easier when you want just to hit print. For the most part, you have likely only selected a filament profile on the right, and all of the filament settings are handled for you. This is hugely helpful when you have a filament spool from a manufacturer listed in the dropdown menu, and in most cases, you can get away with using a generic profile for filaments that aren’t explicitly listed. However, when it comes to using non-stock components on your printer, such as Revo High Flow, a little more customisation is required to get the most out of your new setup.

![](https://web.archive.org/web/20240418210823im_/https://cdn.shopify.com/s/files/1/0259/1948/8059/files/Select_the_filament_preset_closest_to_the_material_you_wish_to_use.jpg?v=1684144296)

When it comes to customising filament properties, you will need to open up the ‘Filament Settings’ tab – this will allow you to customise the filament settings on the base filament you have selected on the right-hand side of the screen

![](https://web.archive.org/web/20240418210823im_/https://cdn.shopify.com/s/files/1/0259/1948/8059/files/Filament_settings_highlight.jpg?v=1684144296)

Filament settings have options for filament density, extrusion multiplier, and print temperatures. You need to select the advanced option for the volumetric flow rate modifier.

![](https://web.archive.org/web/20240418210823im_/https://cdn.shopify.com/s/files/1/0259/1948/8059/files/filament_advanced_settings_highlighted.jpg?v=1684144296)

Under print speed overrides, enter the new volumetric flow rate for the material and nozzle you want to print with. For example, with PLA using the 0.4 High Flow nozzle, you can increase this value to 18mm³/s. Please refer to[this document](https://web.archive.org/web/20240418210823/https://e3d-online.com/blogs/help-centre/revo-nozzle-maximum-flow-rates) for more information about maximum volumetric flow rates with Revo High Flow.

### 2. Auto cooling feature

If you now go ahead and bump up your print speed using our handy [volumetric flow rate calculator](https://web.archive.org/web/20240418210823/https://e3d-online.zendesk.com/hc/en-us/articles/4418401655569), you will probably notice that no matter how much you try to increase the print speed settings, the slicer preview doesn’t show any increase in speeds. This is due to the auto cooling feature applying some speed restrictions based on the minimum layer time.

To remove this bottleneck select the ‘Cooling’ section of ‘Filament settings’ and untick ‘Enable auto cooling’

![](https://web.archive.org/web/20240418210823im_/https://cdn.shopify.com/s/files/1/0259/1948/8059/files/disable_autocooling.jpg?v=1684155316)

Now that the restrictions have been lifted, you can experiment with increased print speeds. Adjusting print speeds and accelerations is slightly out of scope for this document as the values you can use realistically will vary depending on your printer. However, if you are looking for these settings, they can be found under the ‘Print settings’, then ‘Speed’.

![](https://web.archive.org/web/20240418210823im_/https://cdn.shopify.com/s/files/1/0259/1948/8059/files/print_speeds.jpg?v=1684156856)

[Buy Revo High Flow today!](https://web.archive.org/web/20240418210823/https://e3d-online.com/products/revo-high-flow-hotside)

[Back to blog](../index.html)
