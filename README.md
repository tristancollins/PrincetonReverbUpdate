# Yet another modded Princeton Reverb

I started off with a Modulus Amplification Princetown Reverb kit. That should have been it. But I wanted to do some of the mods people do, as well as incorporate some of the things Merlin Blencowe suggests in his books.

Initially, I thought I could get away with altering the supplied turret board. Alas, that was just taking up too much thinking time. It was far easier to just draw up a PCB.

![The current PCB, populated](./pcb/PrincetonReverbUpdate-render.png)

![The bare PCB](./pcb/PrincetonReverbUpdate-render-bare.png)

Things I've done:

- moved the reverb to its own node
- moved the LFO to its own spur
- used an LED to bias the LFO
- added a large stopper to the PI grid
- reduced the PI coupling caps going to the 6V6s (I could reduce further, but we'll see)
- adopted a multi-star grounding scheme using ground planes for each node, that daisy chain from the reservoir cap to the input
- a single earth <-> signal ground connection near the input
- tried to make the off-board connections short
- it's all on one board! No need for a bias board.
- off-board wires land on Phoenix MKDS 1,5 screw terminals (5.08 mm pitch), grouped as before, W1–W23. The board grew 3.25 mm on each long edge to make room
- optional dwell control: fit R6 for stock, or omit R6, leave W5B (2-2) unwired and wire a 1M log pot top to W4A (DwellTop), bottom to W4B (DwellGND) and wiper to V2 pin 2

Parts list, order files and wiring notes are in [parts/](./parts/README.md).

## Things that could do with improving

Should anyone want to take this and make it better, I'd add another mounting hole somewhere in the middle. 

## Licence

This project is licensed under **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**.

© 2026 Tristan Collins

### You are free to:
- **Use and study** the design for personal, educational, or research purposes
- **Adapt** — remix, modify, or build upon it
- **Share** — redistribute in any medium or format

### Under these conditions:
- **Attribution** — credit the original, link to the licence, note any changes
- **NonCommercial** — may not be used for commercial purposes without permission
- **ShareAlike** — adaptations must be released under the same licence

### Commercial use
If you want to manufacture or sell PCBs, kits, or assemblies based on this design, you need a commercial licence. Get in touch: **hard.zoo4108@fastmail.com**

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

Full licence text: [LICENSE](./LICENSE)
