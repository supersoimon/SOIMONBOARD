---
title: "SoimonBoard"
github: "https://github.com/supersoimon/big-keyboard"
description: "A RP2040-based devboard in a Pico form factor"
created_at: "2026-12-03"
total_time: "19h 30m"
---

# December 3, 2026: Started designing Schematic
<!-- fabricate:entry 4600 -->

Started the schematic design!
This was fairly simple, but very time consuming. Reading the Designing with a RP2040 docs took a while, almost 3 hours before I understood how everything worked. After that, it was pretty smooth sailing, just adding all the components and wiring them together. When designing the schematic, I tried to stick to the RP2040 pinout, so that it can be compatible in those designs.
![](https://fabricate.hackclub-assets.com/abe8fdedc6e9bd3f0f1616f97b4333039923093613057597f903c91e827110ef/image-png/Screenshot%202026-12-03%20192021.png)

**Total time spent: 7h**

# December 3, 2026 (entry 2): Routed PCB
<!-- fabricate:entry 6697 -->

Finished the PCB routing!
It's designed in a Pico form factor with the same pinout as a Pi Pico, and has a 4-hole debug apparatus with SWCLK, SWDIO, 3.3V, and GND. Routing the PCB has several issues, specifically with the via sizing, ground planes, and alignment of my USB-C receptacle, which ate up a lot of time. I had to figure out the via sizing so it didn't incur extra JLCPCB charges, and my USB-C receptacle didn't fit between my mounting holes, so I had to figure out ways to remove holes, and find a smaller receptacle.
![](https://fabricate.hackclub-assets.com/15f12c641db6acc202595e3bc74f5daca951b245a8f2056ac1837027fc12bfa7/image-png/Screenshot%202026-12-03%20192006.png)
![](https://fabricate.hackclub-assets.com/84681b5bd40eac1a9a05cd3a08c8145eab26a4ab6943f7d83e6131840a51915b/image-png/Screenshot%202026-12-03%20192011.png)

**Total time spent: 5h 30m**

# December 5, 2026: Re-Finished PCB Routing, BOM, and CPL
<!-- fabricate:entry 4801 -->

Finished rerouting the PCB, after I realized some of my capacitors and resistors were too small to be a "basic" JLCPCB part (0201). Also finished and checked the BOM, and CPL and viewed it all in JLCPCB Assembly Viewer.

I didn't properly calculate impedance for the USB-C, so my tracks had to be longer than expected, which displaced other components. Thus, I had to delete most of my wires (on the top half of the PCB), make space for the wider wires, and then rewire everything.
![](https://fabricate.hackclub-assets.com/3b38101a928440b4411c4ed896169779845a564e8f3585c05777808b92d82d6e/image-png/image.png)

**Total time spent: 5h**

# December 5, 2026 (entry 2): Finished README.md and Bill of Materials!
<!-- fabricate:entry 4846 -->

Finished writing the README and BOM, all good to go on the github. Also finished uploading the journals to the GitHub :)

The project is now ready for shipping, so I hope it gets approved!


![](https://fabricate.hackclub-assets.com/8e56bd72b2ca5f048cea7848d9bf412da7f183be97cb2a0b14ac355e99abdccf/image-png/Screenshot%202026-12-05%20205527.png)

**Total time spent: 2h**
