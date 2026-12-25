<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20220519092116/https://e3d-online.zendesk.com/hc/en-us/articles/360005447597-V6-Troubleshooting-Consistent-Jamming from 2022-05-19. Text and pictures belong to E3D-Online Ltd.

# V6 Troubleshooting Consistent Jamming – E3D Help Centre

There are a couple of reasons the V6 might Jam.

 

Retraction Length

The first thing to check is the retraction length. If the retraction length is set to more than 2mm then the molten filament can be pulled into the heat break where it will then cool potentially prohibiting new filament from being pushed into the nozzle.

We recommend starting with a retraction distance of 0.5mm if you experience stringing or oozing you can incrementally increase this value up to 2mm. If you are still experiencing stinging/ oozing at 2mm then you should reduce the printing temperature.

 

Filament residue

Another reason you may have jams is residue in the nozzle causing a partial or full blockage. The best way to deal with this is to do a cold pull (atomic method), Thomas Sanladerer has a good video that talks about how to unclog your nozzle that can be found [here](https://www.youtube.com/watch?v=g8uvh6kvr54).

\*If you are using the Nozzle X please find cleaning methods - [https://e3d-online.zendesk.com/hc/en-us/articles/360016177978-Nozzle-X-Cleaning-Guidelines](../360016177978-Nozzle-X-Cleaning-Guidelines/README.md) 

Filament residue can be caused by a number of reasons, the filament being cooked in the hot end (ie sat at high temperature without being extruded for long periods of time), 

 

Printing too cold

It may be that you are trying to print too cold for your filament, sometimes you will have to print slightly higher with our all-metal V6 than the HotEnd you previously used. try printing at the higher end of the recommended printing temperature for your chosen filament.

 

Extruder torque too low.

If you aren't using the Hemera Extruder or Titan extruder or a geared extruder the torque output might not be high enough to overcome the back pressure of the hotend. The first thing you can do is make sure you have a suitable VREF on your stepper driver. If this isn't solving the issue it is probably the case that you either need to accept a slower print speed or invest in a better extruder, ideally a [Hemera Extruder](https://e3d-online.com/products/e3d-hemera-bowden-kit-1-75mm) or [titan extruder](https://e3d-online.com/titan-extruder) with a compact but powerful motor.
