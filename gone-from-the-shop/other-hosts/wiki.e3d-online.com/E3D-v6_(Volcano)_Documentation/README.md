<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20210415233425/https://wiki.e3d-online.com/E3D-v6_(Volcano)_Documentation from 2021-04-15. Text and pictures belong to E3D-Online Ltd.

# E3D-v6 (Volcano) Documentation - E3D-Online

# E3D-v6 (Volcano) Documentation

From E3D-Online

This Wiki is not looked after anymore :( Please navigate to
[e3d-online.dozuki.com](../../e3d-online.dozuki.com/README.md)
for up to date and improved documentation

## Contents

* [1 Assembly Guidelines](#Assembly_Guidelines)
  + [1.1 Generic Assembly Guidelines](#Generic_Assembly_Guidelines)
* [2 Printing Guidelines](#Printing_Guidelines)
* [3 Nozzle Identification](#Nozzle_Identification)
* [4 Engineering Drawings](#Engineering_Drawings)
  + [4.1 Volcano Assembly](#Volcano_Assembly)
  + [4.2 Volcano Block](#Volcano_Block)
  + [4.3 Volcano Nozzle](#Volcano_Nozzle)

## Assembly Guidelines

### Generic Assembly Guidelines

[![](https://wiki.e3d-online.com/images/thumb/0/0e/E3D-v6_%28Volcano%29_-_VolcanoHotside.jpg/300px-E3D-v6_%28Volcano%29_-_VolcanoHotside.jpg)](https://wiki.e3d-online.com/File:E3D-v6_(Volcano)_-_VolcanoHotside.jpg)

It should look like this when screwed together, with the slight cut-out at the top.

See [E3D-v6\_Assembly#HotSide](../E3D-v6_Assembly/index.html#HotSide "E3D-v6 Assembly") for the assembly instructions. Volcano uses the same thermistor, Heater Cartridge, fixings methods and procedures as E3D-v6 hotends. As such assembly of Volcano is essentially identical to that of the standard E3D-v6 block, the only notable difference is that there are two heater clamping screws, and the heater wires should exit through the top of the block. Please follow the instructions to the letter!

Note that (in my experience) the heater cartridge length varies a little so if you have spares you may want to experiment to see which fits the best.

## Printing Guidelines

**Do not forget that Volcano is 8.5mm longer than v6** This means that you will need to adjust your Z limit switch, or your software Z offset numbers to accommodate this. Not doing so is likely to result in a fairly unpleasant Z-crash of the nozzle into the bed.

Volcano is designed to melt filament at a much higher rate than the standard E3D-v6 setup. This allows the use of larger diameter nozzles and higher layer heights.

Broadly speaking, printing with Volcano is pretty easy. You just need to ensure that you've setup your slicer to use the correct nozzle diameter, and set a larger layer height.

We would recommend starting out with the default 0.80mm nozzle, with 0.60mm layer heights. This makes for objects that are extremely strong, print quickly, and still look great. We have found that Slic3r <http://slic3r.org/> seems to cope better with the creation of these large extrusion widths than other slicers.

## Nozzle Identification

| # of Marks | Nozzle Size |
| --- | --- |
| 4 | 0.40mm |
| 0 | 0.60mm |
| 1 | 0.80mm |
| 2 | 1.00mm |
| 3 | 1.20mm |

## Engineering Drawings

### Volcano Assembly

[File:Volcano Assembly.pdf](https://wiki.e3d-online.com/File:Volcano_Assembly.pdf "File:Volcano Assembly.pdf")

### Volcano Block

[File:Volcano Block.pdf](https://wiki.e3d-online.com/File:Volcano_Block.pdf "File:Volcano Block.pdf")

### Volcano Nozzle

[File:Volcano Nozzle.pdf](https://wiki.e3d-online.com/File:Volcano_Nozzle.pdf "File:Volcano Nozzle.pdf")

Retrieved from ‘<https://wiki.e3d-online.com/index.php?title=E3D-v6_(Volcano)_Documentation&oldid=7215>’
