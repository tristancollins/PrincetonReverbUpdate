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

## Proposed, not done

| Tag | Proposal |
|---|---|
| R2 | The mixer grid (FromReverb: V3A grid with 3.3M and 470k, the highest-impedance audio node) runs 46 mm from R15 to W20 pin 2. If there's room, move R15 and C10 towards W20 so the extra length is on the ToReverb side instead. Nothing aggressive is right next to it now; the nearest is the NFB pad at about 3 mm. |
| R3 | C4 (bass, 100n, large axial) sits in the reverb (GNDD) section, so the tone-stack nodes run 65 mm and 41 mm on B.Cu and cross the GNDD/Chassis split twice. A smaller 100n/400 V box cap near W7 or C5 would keep the stack over the Chassis pour. |
| R5 | The 6V6 grid pair (C20-P1 and C21-P1) runs 34 mm side by side, 1.8 mm apart, on B.Cu. These carry the biggest AC swing on the board. Spread them if there's room. |

## Clearance rules

Based on IPC-2221B table 6-1, B2 (external, uncoated, below 3050 m): 0.6 mm for 31–150 V, 1.25 mm for 151–300 V, and 2.5 mm for 301–500 V. No credit is taken for solder mask.

| Class | Clearance | Nets |
|---|---|---|
| HV | 2.5 mm (was 2.0) | A, A′, B, C (350–450 V) |
| B+300 (new) | 1.25 mm | D, E, the valve plates (C3-P1, C4-P1, C8-P1, C11-P1, C14-P2, C21-P2) and the LFO plate (C17-P1, C19-P1) |
| Default | 0.4 mm (unchanged); zones are 0.5 mm | everything else |

`PrincetonReverbUpdate.kicad_dru` relaxes spacing between nets that sit close in voltage: HV to HV 0.6 mm, HV to B+300 1.25 mm, B+300 to B+300 0.6 mm. Net-(R37-Pad1) (the AC bias feed, about 70 V peak) came out of HV. The empty-pattern HV netclass entry was removed.

## Checks

- **DRC with schematic parity** is the same as the baseline: 18 hole_clearance (the JP4/5/6 bridged jumpers), 1 H1 keepout, 24 lib_footprint_mismatch, 0 clearance, 0 unconnected, 0 parity.
- **Zones were refilled.** Before this, the committed fill was stale and caused 4 false clearance errors at R39. Each pour lost 4% of its area or less, with no new islands.
- **Gerbers were not replotted.** They still date from 14 Dec and don't include the local changes or this branch. Replot once R2, R3 and R5 are decided.
- **The schematic is unchanged.**
