# Build checklist: shortest to tallest

All 91 fitted parts on the board, in soldering order. Heights are approximate, for parts sitting flat on the board. Check any that look close against your actual parts.

JP4, JP5 and JP6 are already bridged on the PCB, so there is nothing to fit. Off-board parts are listed in the [parts notes](README.md).

## 1. Small resistors, 0.6 W (2.5 mm, 2 parts)

| Value | Qty | Fitted |
|---|---|---|
| 3.3M | 1 | ☐&nbsp;R15 |
| 1R 1% | 1 | ☐&nbsp;R48 |

## 2. UF4007 diodes (2.7 mm, 2 parts)

The banded end goes to the cathode (K, pad 1). D1 and D5 face different ways.

| Value | Qty | Fitted |
|---|---|---|
| UF4007 | 2 | ☐&nbsp;D1 ☐&nbsp;D5 |

## 3. Resistors, 1–2 W (4 mm, 29 parts)

Use the closest-matched pair for R27 and R30. Leave R6 out if you're fitting the dwell control.

| Value | Qty | Fitted |
|---|---|---|
| 47R | 1 | ☐&nbsp;R19 |
| 1k | 1 | ☐&nbsp;R26 |
| 1.5k | 5 | ☐&nbsp;R4 ☐&nbsp;R5 ☐&nbsp;R11 ☐&nbsp;R14 ☐&nbsp;R18 |
| 2.7k | 1 | ☐&nbsp;R22 |
| 6.8k | 1 | ☐&nbsp;R10 |
| 10k | 1 | ☐&nbsp;R35 |
| 56k | 2 | ☐&nbsp;R27 ☐&nbsp;R30 |
| 82k | 1 | ☐&nbsp;R37 |
| 100k | 6 | ☐&nbsp;R7 ☐&nbsp;R8 ☐&nbsp;R13 ☐&nbsp;R16 ☐&nbsp;R20 ☐&nbsp;R39 |
| 220k | 4 | ☐&nbsp;R12 ☐&nbsp;R29 ☐&nbsp;R33 ☐&nbsp;R34 |
| 470k | 1 | ☐&nbsp;R17 |
| 1M | 5 | ☐&nbsp;R6 ☐&nbsp;R21 ☐&nbsp;R23 ☐&nbsp;R24 ☐&nbsp;R31 |

## 4. Resistors, 3 W (5 mm, 6 parts)

If you space these off the board for cooling, fit them after step 7 instead.

| Value | Qty | Fitted |
|---|---|---|
| 1k | 1 | ☐&nbsp;R42 |
| 10k | 4 | ☐&nbsp;R9 ☐&nbsp;R28 ☐&nbsp;R40 ☐&nbsp;R41 |
| 220k | 1 | ☐&nbsp;R46 |

## 5. Test points (5–6 mm, 2 parts)

| Value | Qty | Fitted |
|---|---|---|
| Red | 1 | ☐&nbsp;TP1 |
| Black | 1 | ☐&nbsp;TP2 |

## 6. Axial film capacitors, 22n (6.5 mm, 3 parts)

| Value | Qty | Fitted |
|---|---|---|
| 22n yellow | 3 | ☐&nbsp;C8 ☐&nbsp;C14 ☐&nbsp;C19 |

## 7. Axial film capacitors, 47n (7.5 mm, 3 parts)

| Value | Qty | Fitted |
|---|---|---|
| 47n yellow | 1 | ☐&nbsp;C5 |
| 47n Mallory 150M | 2 | ☐&nbsp;C20 ☐&nbsp;C21 |

## 8. LED (9 mm, 1 part)

The short lead (cathode, flat side) goes to pad 1, which is ground.

| Value | Qty | Fitted |
|---|---|---|
| Red 5 mm | 1 | ☐&nbsp;D2 |

## 9. Trimmer (10 mm, 1 part)

| Value | Qty | Fitted |
|---|---|---|
| 20k 25-turn | 1 | ☐&nbsp;RV7 |

## 10. Axial film capacitors, 100n (10.5 mm, 2 parts)

There is only 0.4 mm between the outlines of C4 and C25. Test-fit both before soldering C4.

| Value | Qty | Fitted |
|---|---|---|
| 100n yellow | 2 | ☐&nbsp;C4 ☐&nbsp;C22 |

## 11. Silver mica capacitors (9–12 mm, 4 parts)

| Value | Qty | Fitted |
|---|---|---|
| 10p | 1 | ☐&nbsp;C10 |
| 100p | 1 | ☐&nbsp;C27 |
| 250p | 1 | ☐&nbsp;C3 |
| 470p | 1 | ☐&nbsp;C6 |

## 12. Radial film capacitors (10–13 mm, 4 parts)

| Value | Qty | Fitted |
|---|---|---|
| 3.3n Orange Drop | 1 | ☐&nbsp;C11 |
| 10n red drop | 1 | ☐&nbsp;C13 |
| 22n red drop | 2 | ☐&nbsp;C15 ☐&nbsp;C17 |

## 13. Electrolytics, 22µ 63V (11–12 mm, 7 parts)

**C24 and C29 have their positive lead to ground**, because the bias supply is negative. The long lead goes to pad 1 (+) on all seven.

| Value | Qty | Fitted |
|---|---|---|
| 22µ 63V, cathode bypass | 5 | ☐&nbsp;C1 ☐&nbsp;C2 ☐&nbsp;C7 ☐&nbsp;C9 ☐&nbsp;C12 |
| 22µ 63V, bias supply | 2 | ☐&nbsp;C24 ☐&nbsp;C29 |

## 14. Terminal blocks (14 mm, 22 parts)

Wire entry faces the board edge. Leave off any block you're replacing with soldered wires; the [parts notes](README.md) suggest W5, W7, W17, W18 and W20.

| Value | Qty | Fitted |
|---|---|---|
| 2-way | 15 | ☐&nbsp;W1 ☐&nbsp;W3 ☐&nbsp;W4 ☐&nbsp;W5 ☐&nbsp;W9 ☐&nbsp;W10 ☐&nbsp;W13 ☐&nbsp;W14 ☐&nbsp;W15 ☐&nbsp;W16 ☐&nbsp;W18 ☐&nbsp;W19 ☐&nbsp;W21 ☐&nbsp;W22 ☐&nbsp;W23 |
| 3-way | 7 | ☐&nbsp;W2 ☐&nbsp;W6 ☐&nbsp;W7 ☐&nbsp;W11 ☐&nbsp;W12 ☐&nbsp;W17 ☐&nbsp;W20 |

## 15. Electrolytics, 22µ 450V (25 mm, 3 parts)

The long lead goes to pad 1 (+).

| Value | Qty | Fitted |
|---|---|---|
| 22µ 450V | 3 | ☐&nbsp;C18 ☐&nbsp;C23 ☐&nbsp;C25 |

## Before power-up

- ☐ All ten electrolytics are the right way round, including C24 and C29 (positive to ground)
- ☐ D1, D5 and D2 are the right way round
- ☐ Every joint is soldered, with no bridges between pads
- ☐ Lead offcuts are cleared from both sides of the board
