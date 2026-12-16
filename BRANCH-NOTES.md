# Branch notes: offboard-terminals-dwell

Started 2026-12-14 on the NUC with Claude. Branched from `main` at `1777277`.

## What was asked

1. Replace the off-board wire pads (Wx) with Phoenix-style screw terminals, keeping the existing groupings, with spacing that leaves room to get wire into each block.
2. Add an optional dwell pot in place of the reverb driver's grid leak resistor (R6). Both options must be possible, with off-board connections for the pot.
3. Keep other layout and schematic changes to a minimum.

Decisions made along the way:
- Grow the board 3.25 mm on each long edge to make room, rather than moving parts.
- Single wires get a 2-way block. Pin 2 was first left unconnected. Later W1, W9 and W18 got a ground there (see below).
- Dwell: terminals only for the pot top (DwellTop) and bottom (GNDC). The wiper goes straight to the grid off-board. No jumper.

## What was done (commit fe1c453)

- **Terminals.** Phoenix MKDS 1,5 blocks, 5.08 mm pitch, footprint `TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-1,5-N-5.08_1x0N_P5.08mm_Horizontal`. The 46 old pads became 23 blocks, renumbered W1–W23: top row left to right, then the bottom row left to right. Wire entries face the board edge.
- **Schematic.** New multi-unit symbols in `libraries/DevicesTC.kicad_sym` (`TerminalBlock_1x02_TC`, `_1x03_TC`, `_1x02_NC_TC`). Each unit draws like the old test-point circle, so every W stays where it was (old W28 is now W5B, for example). A hidden "Function" field on each block lists what every pin is for.
- **Board.** The outline and all four ground zones moved out 3.25 mm top and bottom (now y 94.0 to 155.5, about 61.5 mm tall). Short tracks join each old pad position to its new pin.
- **Dwell.** New block W4 beside W5 (2-2/2-8):
  - W4A DwellTop: the C6/R6 grid node (tied to 2-2 with a 1 mm track).
  - W4B DwellGND: GNDC (via the zone).
  - Stock: fit R6 and wire 2-2 as before.
  - Dwell: omit R6, leave 2-2 unwired, and wire a 1M log pot: top to DwellTop, bottom to DwellGND, wiper to V2 pin 2 through R47. This is also noted on the schematic.
- **Gerbers and drill files** were replotted. The README has two new lines describing the above.

## Grounds on the spare pins (2026-12-14, later)

Three of the five single-wire blocks now have a ground on pin 2. They changed from `TerminalBlock_1x02_NC_TC` (pin 2 hidden as a no-connect) to `TerminalBlock_1x02_TC`, with unit B placed next to unit A and tied to a ground symbol:

| Block | Pin 1 | Pin 2 |
|---|---|---|
| W1 | GNDToCapCan (GNDA) | GNDA |
| W9 | GNDFromInputJack (Chassis) | Chassis |
| W18 | 4-2stop | GNDD |

W8 (FETB+) and W16 (ToRevTX, about 350 V DC) keep pin 2 as NC. A ground screw 5.08 mm from a high-voltage pin was judged not worth it. Each pad 2 sits in a pour of its own net, so the zones connect them and there are no new tracks. The silk "NC" labels now give the ground name, and the Function fields match.

Checks after this change: DRC is the same as before (18 hole_clearance, 1 H1 keepout, 0 unconnected, 0 parity). ERC has no new error types. Gerbers and drill files were replotted.

## Departures from "minimal changes"

- **W10** (ACBiasIn and 6V6Cathode) and **W11** (cap-can A, A', B) share blocks, because there was no room for singles in the bottom-left corner.
- **TP1** moved a few mm right to the old 6V6Cathode spot (85.1, 149.25).
- **Silk.** Short 0.8 mm labels inboard of each block, so some names are abbreviated (InGND, BasTop, VibSig, 4-2stp and so on). The W5 label "2-2 2-8" sits to the side because R4 and R6 are in the way. The three ~450/440 Vdc notes were folded into W11's labels. The R23 reference moved.

## Checks

- **DRC** (with schematic parity) is the same as `main`: 18 hole_clearance and 1 items_not_allowed (H1 keepout), all already there before. 0 unconnected, 0 parity issues.
- **ERC** has the same error types as `main`. The extra footprint_link_issues are only because the KiCad container couldn't see the library tables.
- **Netlist diff:** every old W net lands on its new block pin. Dwell adds W4.1 on the C6/R6 node and W4.2 on GNDC.

## Still to do

- [x] Check the taller board still fits the chassis (Tristan confirmed, 2026-12-15). The blocks also overhang the board edge by about 1.6 mm at the bottom and 1.85 mm at the top.
- [x] Look at the blocks in the KiCad 3D viewer to confirm the wire entries face outwards (Tristan confirmed, 2026-12-15).
- [x] Regenerate the BOM CSV and XLSX files (done on `layout-review-noise`, 1567206). The DIYLC files haven't been touched.
- [ ] Decide which wires to solder from below instead of using screw terminals (see `parts/README.md`).
- [x] Open a PR into `main` (from `layout-review-noise`, 2026-12-16). CI regenerates the schematic PDF and the PCB renders (populated and bare).

## Tooling used (on the NUC)

There's no native KiCad on the NUC. Everything ran in the `docker.io/kicad/kicad:10.0` image under rootless podman (kicad-cli and pcbnew Python). Boards were viewed by exporting SVG and screenshotting it with Playwright's headless Chrome. The edit scripts were one-off and lived in a temporary scratch folder that has since been cleared. If you carry on in KiCad itself, you don't need them.
