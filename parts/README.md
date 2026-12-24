# Parts for the new board

Written 2026-12-16. Use it to check your own stock before ordering. Nothing has been ordered or put in a basket.

- [princeton-mouser-order.csv](princeton-mouser-order.csv): 27 lines, £59.73 including spares. Stock and prices were checked on 2026-12-15.
- [princeton-farnell-order.csv](princeton-farnell-order.csv): UK-stock alternative to the Mouser order, 21 lines, £46.67 ex VAT including spares. It leaves out the parts already in stock (ticked below). Stock and prices were checked on 2026-12-16, counting Farnell's UK warehouse only. C6 isn't in it either, because Farnell doesn't hold it in the UK. Use this or the Mouser file, not both.
- [princeton-modulus-order.csv](princeton-modulus-order.csv): 10 lines, about £16.18 at the "from" prices on the Modulus website.

Together they cover all 91 fitted parts on the board, once each. Off-board parts are listed at the end but aren't in either order. "Need" is the number the board takes. The Mouser file orders a few more of the cheap parts.

For assembly, use the [build checklist](BUILD-CHECKLIST.md) ([printable PDF](BUILD-CHECKLIST.pdf)), which lists the parts from shortest to tallest.

## Stock check: resistors

| Have | Need | Part | Refs | Order |
|---|---|---|---|---|
|  | 6 | 100k 1W 1% low-noise metal film | R7 R8 R13 R16 R20 R39 | 71-CMF60100K00FKEB |
|  | 5 | 1M 2W 1% metal film | R6 R21 R23 R24 R31 | 594-5083NW1M000F |
|  | 5 | 1.5k 2W 1% metal film | R4 R5 R11 R14 R18 | 594-PR02000201501FR5 |
|  | 4 | 220k 2W 1% metal film | R12 R29 R33 R34 | 603-FMP200FTF52-220K |
|  | 2 | 56k 2W 1% metal film | R27 R30 | 594-PR02000205602FA1 |
|  | 1 | 10k 2W 1% metal film | R35 | 594-PR02000201002FA1 |
|  | 1 | 82k 2W 1% metal film | R37 | 594-PR02000208202FA1 |
|  | 1 | 1k 2W 1% metal film | R26 | 594-PR02000201001FR5 |
|  | 1 | 2.7k 2W 1% metal film | R22 | 594-PR02000202701FA1 |
|  | 1 | 47R 2W 1% metal film | R19 | 594-PR02000204709FR5 |
|  | 1 | 470k 2W 1% metal film | R17 | 594-PR02000204703FA1 |
|  | 1 | 6.8k 2W 1% metal film | R10 | 594-PR02000206801FR5 |
|  | 1 | 3.3M 0.6W 1% low-noise metal film | R15 | 594-MBB02070C3304FCT |
|  | 1 | 1R 1% 0.6W metal film | R48 | 594-MRS25000C1008FCT |
|  | 4 | 10k 3W metal film | R9 R28 R40 R41 | 594-5093NW10K00J |
|  | 1 | 1k 1% 3W metal film | R42 | 594-PR03000201001FAC |
|  | 1 | 220k 3W metal film | R46 | 594-5093NW220K0J |

Using what you have:

- **Size.** Every resistor goes in a 15.24 mm pitch outline for a body up to about 12 x 4.5 mm, except R9, R28, R40, R41, R42 and R46. Those six are 20.32 mm pitch, for a body up to about 17 x 6 mm. Holes are 1.2 mm.
- **Rating.** At least 1 W and 350 V is a sensible rule for the small ones, and 3 W for the six large ones. R15 and R48 are fine at 0.6 W.
- **Tolerance.** 5% works nearly everywhere. Use a closely matched pair for R27 and R30 (phase inverter), and 1% for R48, because the bias current is read across it.
- **Noise.** Metal film matters most at R7, the first-stage plate resistor. Avoid carbon composition there.

## Stock check: signal capacitors

| Have | Need | Part | Refs | Order |
|---|---|---|---|---|
|  | 2 | 0.047µF Mallory 150M 630V | C20 C21 | [Modulus](https://www.modulusamplification.com/mallory-150m-capacitors---630v) |
|  | 3 | 0.022µF Yellow polyester 630V | C8 C14 C19 | [Modulus](https://www.modulusamplification.com/yellow-polyester-capacitors---630v-1) |
|  | 1 | 0.047µF Yellow polyester 630V | C5 | [Modulus](https://www.modulusamplification.com/yellow-polyester-capacitors---630v-1) |
|  | 2 | 0.1µF Yellow polyester 630V | C4 C22 | [Modulus](https://www.modulusamplification.com/yellow-polyester-capacitors---630v-1) |
|  | 1 | 0.0033µF Orange Drop 715P 600V | C11 | [Modulus](https://www.modulusamplification.com/orange-drop-capacitors-715p-600v) |
|  | 1 | 0.01µF Red drop polypropylene 630V | C13 | [Modulus](https://www.modulusamplification.com/red-drop-polypropylene-capacitors-630v-1-per-pack) |
|  | 2 | 0.022µF Red drop polypropylene 630V | C15 C17 | [Modulus](https://www.modulusamplification.com/red-drop-polypropylene-capacitors-630v-1-per-pack) |
|  | 1 | 250pF Silver mica 500V | C3 | [Modulus](https://www.modulusamplification.com/silver-mica-capacitors---500v---10pf-to-680pf) |
|  | 1 | 10pF Silver mica 500V | C10 | [Modulus](https://www.modulusamplification.com/silver-mica-capacitors---500v---10pf-to-680pf) |
|  | 1 | 100pF Silver mica 500V | C27 | [Modulus](https://www.modulusamplification.com/silver-mica-capacitors---500v---10pf-to-680pf) |
|  | 1 | 470p 500V silver mica | C6 | 598-CD15FD471JO3F |

- Use 600 V or 630 V film and 500 V mica.
- **C4:** measure the diameter before ordering. It needs to be about 10.5 mm or less, because C25 is only 0.4 mm away from that outline.
- C13, C15 and C17 have 10 mm lead pitch, C11 has 15 mm, and the mica capacitors 7.5 mm.

## Stock check: everything else

| Have | Need | Part | Refs | Order |
|---|---|---|---|---|
|  | 3 | 22u 450V 105C 12000h electrolytic 12.5x25 | C18 C23 C25 | 647-UCY2W220MHD |
|  | 7 | 22u 63V 105C electrolytic | C1 C2 C7 C9 C12 C24 C29 | 232-63YXJ22M5X11 |
| ✓ | 2 | UF4007 | D1 D5 | 512-UF4007 |
| ✓ | 1 | Red 5mm LED | D2 | 604-WP7113ID |
|  | 1 | 20k 25-turn trimmer | RV7 | 652-3296W-1-203LF |
| ✓ | 1 | Test point red | TP1 | 534-5005 |
| ✓ | 1 | Test point black | TP2 | 534-5006 |
| ✓ | 15 | 2-way 5.08mm terminal block | W1 W3 W4 W5 W9 W10 W13 W14 W15 W16 W18 W19 W21 W22 W23 | 651-1715721 |
|  | 7 | 3-way 5.08mm terminal block | W2 W6 W7 W11 W12 W17 W20 | 651-1715734 |

- **C18, C23, C25:** 450 V, 12.5 mm diameter, 5 mm lead pitch. 450 V is acceptable because the rectifier is a slow-warming GZ34.
- **22 µF 63 V:** 5 mm diameter, 2 mm lead pitch. 50 V parts are fine for the cathode bypass positions (C1, C2, C7, C9, C12), but use 63 V for the bias supply (C24, C29). Fifteen are in the order, to do the current amp as well.
- **RV7:** 20k, not 25k. With R37 at 82k, 25k could put about 62 V on C24 at high mains.
- **Terminal blocks:** the number depends on the wiring choice below.

The schematic, board and KiCad BOM say 22u 63V and 20k for RV7 (changed 2026-12-16).

## Off-board parts (not in either order)

R2, R47, R49 10k; R3, R45 1M; R25, R32 100k; R36, R38 470R 3 W; R43 1k 3 W; R44 680R 5 W; C16 100p 2 kV; D3, D4 SF1600 (SF1600-TR, 1 A 1600 V, SOD-57; GZ34 anode protection); CN1 JJ can capacitor; RV1, RV5 250k log; RV2 1M log; RV3 100k log; RV4 250k linear; RV6 3M reverse log; U5, U6 6V6. The optional dwell control needs another 1M log pot.

## PCB price (2026-12-15, three boards, 275 x 61.5 mm)

| Maker | Price |
|---|---|
| Aisler Budget, ENIG finish (recommended) | €63.23 net, about £63 with UK VAT |
| Aisler Budget, HASL finish | €47.87 net. The one via has a 0.15 mm ring, under the 0.2 mm HASL rule |
| OSH Park | $131, about £122 with VAT |

## Screw terminals or soldered wires

**The problem.** The terminal blocks stand 13.8 mm above the board, and the wires enter from the side, above it. Wires soldered from below stay near the chassis.

**Suggestion: mix them. The board doesn't need to change.** The block pads are plated through, with copper on both sides and 1.3 mm holes. Leave a block off, push the stripped wire up from below and solder it on top. 22 AWG fits easily and 20 AWG fits. Try 18 AWG first.

| Wiring | Blocks | Why |
|---|---|---|
| **Solder from below** | W5, W7, W17, W18, W20 | Signal wires to valve grids (2-2, 3-7, 3-2, 4-2) and the treble and bass controls. These pick up hum most easily |
| **Solder if you like** | W6, W22, W23, W4 | Reverb pot, first valve's plates and cathodes, dwell control |
| **Keep the screws** | W1, W2, W3, W9 to W16, W19, W21 | Supplies, grounds, bias, vibrato, 6V6 grids, speaker feedback |

Soldering the first five saves two 2-way and three 3-way blocks, about £5.60.

**For wires that stay on screws,** turn them down over the board edge straight after the block and run them along the chassis. Only the last couple of centimetres is then raised, which matters little on these circuits.

**For soldered wires,** keep the insulation right up to the underside of the board, tie each group to something near the edge for strain relief, and leave enough slack to lift the board.

**Other options considered**

- *Blocks under the board:* the screws would face the chassis, so you couldn't reach them.
- *Blocks turned inwards, with wire holes beside them:* wires come up from below and loop into the block. It needs a new layout and more room, and still leaves a raised loop.
- *All soldered:* the best lead dress, and the board could lose the extra 3.25 mm on each long edge. Servicing is harder.

**Voltage.** Phoenix rates these blocks at 400 V (category III) or 630 V (category II). W11 carries about 440 to 450 V, so it relies on the 630 V figure. It's reasonable here, because the wiring is inside the amp and the three pins on W11 are close in voltage. Soldering W11 as well would avoid the question.

## Still to do

- [ ] Check stock against the tables above and cut the orders down
- [ ] Measure C4's diameter
- [ ] Measure the voltage on C24 in the current amp, and fit 63 V if it's much above 45 V
- [ ] Decide which terminals to solder
- [x] Update the schematic, board and BOM to 63 V and 20k
- [ ] Fill the Mouser basket once Mouser authorises the Cart key, checking stock again first
