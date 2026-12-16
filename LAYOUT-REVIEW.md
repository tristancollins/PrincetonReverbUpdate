# Layout review: noise, crosstalk and HV clearance

Branch `layout-review-noise`, 2026-12-15. It starts from `offboard-terminals-dwell` plus the local layout changes, which are committed as they were (a100a8f). The markers are circles and tags on **User.Comments**. Turn that layer on in pcbnew to see them. It isn't plotted to the gerbers.

## Done on this branch

| Tag | Change | Why |
|---|---|---|
| R1 | **C6 moved** from (258, 115) to (206, 102.5), next to the V2 grid end. The old grid track is now the ToReverb net. | The V2 grid node (1M leak, fed through 470p) ran about 75 mm past the D supply track, R40, and the reverb return tracks (R17 wiper, C11 → pot top). At 120 Hz that node is about 740k. It's now about 20 mm, and the long run is driven from V1B's plate side (about 40k), so hum pickup on it is roughly 25 dB lower. The dwell wiring is unchanged. |
| R4a | A track re-bent near R28 | 2.40 → 2.9 mm from R46 pad 1 (GNDA). 450 V needs 2.5 mm. |
| R4b | B track re-bent near R42 | 2.48 → 2.8 mm from C15 pad 2 (VibPedal) |
| R4c | 6V6B grid track (C21-P1) moved 0.14 mm right | 2.45 → 2.59 mm from R41 pad 1 (C, 350 V) |
| R4d | Tone-stack slope track (C4-P1) moved 0.25 mm down | 1.05 → 1.3 mm from C5 pad 2. It still clears C25 pad 2 (Chassis) by 1.27 mm. |
| — | **Net classes** (see below) and `PrincetonReverbUpdate.kicad_dru` | Clearances now follow the voltages |
| R2 | **V3A row reordered** to R39, R17, R15, C10 (upright), R19, R18, R22, with C12 at about (290, 148). ToReverb reaches R15 and C10 on B.Cu, with one via at (265.5, 114.75). | The mixer grid (FromReverb) goes from 46 mm to 21 mm, all within about 11 mm of W20.2. It no longer runs under the cathode resistors or near the NFB pad. No terminal block moved. |
| R3 | **Tone stack** (C4, C5, R10) moved next to W7, over the Chassis pour (done in KiCad) | The stack no longer sits in the reverb section or crosses the ground split |
| R5 | **6V6 grid pair spread** (done in KiCad). The C21-side track moved 0.6 mm left, to x = 159.75; the C20 side stays at x = 163.0. | The gap between the pair goes from 1.65 to 2.25 mm (edge to edge) over about 29 mm on B.Cu. The C21 side is 2.8 mm from R41 pad 1 (C, 350 V), which needs 2.5 mm, so there's only about 0.3 mm left to go that way. |

Update 2026-12-16: the C21 side has since moved to x = 158.75, so the gap is now 3.25 mm. It's 2.55 mm from R41 pad 1, so it can't go any further left.

The optional follow-ups are in the to-do list at the end.

## Clearance rules

Based on IPC-2221B table 6-1, B2 (external, uncoated, below 3050 m): 0.6 mm for 31–150 V, 1.25 mm for 151–300 V, and 2.5 mm for 301–500 V. No credit is taken for solder mask.

| Class | Clearance | Nets |
|---|---|---|
| HV | 2.5 mm (was 2.0) | A, A′, B, C (350–450 V) |
| B+300 (new) | 1.25 mm | D, E, the valve plates (C3-P1, C4-P1, C8-P1, C11-P1, C14-P2, C21-P2) and the LFO plate (C17-P1, C19-P1) |
| Default | 0.4 mm (unchanged); ground zones are 0.6 mm (were 0.5) | everything else |

`PrincetonReverbUpdate.kicad_dru` relaxes spacing between nets that sit close in voltage: HV to HV 0.6 mm, HV to B+300 1.25 mm, B+300 to B+300 0.6 mm. Net-(R37-Pad1) (the AC bias feed, about 70 V peak) came out of HV. The empty-pattern HV netclass entry was removed.

## Tidy-up (2026-12-15, later)

- **Net classes that survive a schematic sync.** The schematic's net class flags (HV on A, A′, B, C, D, E and the R37 net) rebuild `netclass_assignments` and wiped the hand-added B+300 entries. The plate nets now go into B+300 through `netclass_patterns`, which KiCad doesn't rebuild. D and E stay HV through their flags; that's stricter than needed, but the board passes. A rule in the `.kicad_dru` gives the R37 AC bias feed 0.6 mm.
- **Jumpers JP4, JP5 and JP6.** The stitching via (pad 3) is removed from the board and from `Library.pretty`. It duplicated the copper strips and caused all 18 hole_clearance errors. The net-tie group is now "1, 2".
  - Update 2026-12-16: each jumper now has a plated hole in each pad (0.8 mm, 0.4 mm drill). These tie the top and bottom ground together at the star point without the clearance errors.
- **H1.** The keepout now allows pads, since the mounting hole is itself a pad. Tracks, vias and pour are still banned. Changed on the board and in `Library.pretty`.
- **Grid.** The resistor rows are on the 0.25 mm grid at an even 5.5 mm pitch. That covers the V3A row (R39 to R22), the V1 row (R11, R13, R7, R8), R6/R4, R29/R31, and the R14 to R16 row, plus small y-snaps on the 3 W resistors, R5, R33, C23 and R40. Track ends were dragged with the pads, and every diagonal is back at 45°.

## Checks

On the board as committed in 6584f88 (superseded by the 2026-12-16 checks below):

- **DRC with schematic parity:** 0 errors, 0 unconnected, 0 parity. The 22 lib_footprint_mismatch warnings are the W blocks' custom silk labels. DRC was re-run after R5 with the same result, apart from library warnings because the container can't see the stock footprint libraries.
- **Zones were refilled.** Before the review, the committed fill was stale and caused 4 false clearance errors at R39.
- **Gerbers and drill files** were replotted on 2026-12-15 (6584f88). The B.Cu gerber has the R5 track positions.
- **BOM files** were regenerated on 2026-12-15 (1567206).
- `pre-align-backup.kicad_pcb` is the board from before the grid alignment, kept on purpose in case something turns out to be broken.

## Second pass (2026-12-16)

Run after the morning's layout tweaks: C1, C2, C4, C5, C25, R4, R5, R6, R10, R41 and W6 moved, and C5 has the larger 19 x 7.5 mm outline. Copper spacing was measured against estimated worst-case voltages, along with track-to-track overlap and ground continuity. It's a geometry check, not a circuit simulation.

- **DRC:** 0 errors, 0 unconnected, 0 parity. There are 39 library warnings, because the container can't see the stock libraries.
- **ERC:** the same 11 errors as before the tweaks (10 power_pin_not_driven, 1 pin_to_pin).
- **Crosstalk:** no meaningful change on the sensitive nets.
- **Ground zones:** clearance raised from 0.5 to 0.6 mm, the IPC figure for 31-150 V. This covers the phase inverter, bias, 6V6 grid and vibrato tracks. The ground areas are still in one piece, or as joined as before.
- **Left as they are:** C24 and C29 have 0.4 mm between their own pads, set by the 2 mm lead pitch. W16's spare pin is 2.48 mm from pin 1, but it isn't connected to anything.
- **Gerbers and drill files** were replotted with the 0.6 mm zones.

## To do

- [ ] **Bias track near C22** (optional). It's 1.5 mm from C22 pad 1 (vibrato plate voltage), and 2.5 mm is the cautious figure. On F.Cu, move the long horizontal run up from y = 107 to y = 106, with its left corner at about (118.75, 106). Keep the diagonal at 45 degrees down to W2, and step back to y = 107 just before R34.
- [ ] **C4 and C25.** Measure C4's diameter. The outlines are 0.4 mm apart, which assumes C4 is 10.5 mm or less.
- [ ] **After any board change:** refill zones (B), run DRC and replot the gerbers and drill files.

Parts and wiring decisions are in [parts/README.md](parts/README.md).
