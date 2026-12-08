# Results

Simulation results come from the digital twin in `software/`. Bench results come from the prototype in [HARDWARE.md](HARDWARE.md) running the firmware in `firmware/`. The raw logs are in [`data/`](../data/README.md).

## Data

| Item | Count |
|---|---|
| JSON run logs | 165, recorded on 30 September, 1 October and 28 October 2026 |
| from `pc_tester.py` | 8 |
| from the dashboard | 157: 37 quick, 42 full, 45 session, 33 identify |
| bench runs | 127 |
| simulated-board runs | 34 |
| unclassed | 4 |

A dashboard log does not record whether it came from the real board or the simulated one. I separate them by time per vector, which the board sets whatever chip is inserted; the simulated board is much faster. Only bench runs count as hardware evidence below. Standalone runs leave no log on the PC, so the photos in [HARDWARE.md](HARDWARE.md) are their only record.

## Simulation

### Compaction

| Chip | Function | Exhaustive | Compacted | Reduction | Compacted vectors | Distinct signatures | Aliased classes |
|---|---|---|---|---|---|---|---|
| 74HCT00 | quad 2-input NAND | 256 | 3 | 98.8 % | `11111111`, `01010101`, `10101010` | 17 | four of 3 faults |
| 74HCT02 | quad 2-input NOR | 256 | 3 | 98.8 % | `00000000`, `01010101`, `10101010` | 17 | four of 3 faults |
| 74HCT04 | hex inverter | 64 | 2 | 96.9 % | `000000`, `111111` | 13 | twelve of 2 faults |
| 74HCT08 | quad 2-input AND | 256 | 3 | 98.8 % | `11111111`, `01010101`, `10101010` | 17 | four of 3 faults |
| 74HCT32 | quad 2-input OR | 256 | 3 | 98.8 % | `00000000`, `01010101`, `10101010` | 17 | four of 3 faults |
| 74HCT86 | quad 2-input XOR | 256 | 3 | 98.8 % | `00000000`, `01010101`, `10101010` | 25 | none |

"Distinct signatures" counts the different output patterns the compacted vectors give over the 25 behaviours (24 faults plus the good chip). An exhaustive search over all smaller vector sets finds none that reaches the same count, so the greedy sets are minimal. The aliasing is identical under the compacted set and under all 2^n vectors, so compaction costs no diagnostic resolution. The aliased classes are pin-level fault equivalence: on the 74HCT00, `G1 IN1 stuck-LO`, `G1 IN2 stuck-LO` and `G1 OUT stuck-HI` all force gate 1's output high.

<table>
  <tr>
    <td align="center" width="50%"><img src="images/plot-signature-map.png" alt="Signature map for the 74HCT00: one row for the good chip and each of the 24 faults, columns for output pins 3, 6, 8 and 11 under V1 = 11111111, V2 = 01010101 and V3 = 10101010, black for 1; letters A to D mark the four aliased classes of three rows each" width="100%"><br><sub>74HCT00: output bits of the good chip and every fault under V1 to V3 (black = 1). Letters A to D mark the four aliased classes.</sub></td>
    <td align="center" width="50%"><img src="images/plot-separation-matrix.png" alt="Triangular matrix of all pairs of 74HCT00 behaviours, each cell shaded by the first vector that separates the pair: vector 1 separates 210 pairs, vector 2 separates 64, vector 3 separates 14, and 12 pairs marked with crosses are aliased and never separated" width="100%"><br><sub>74HCT00: the vector that first separates each of the 300 pairs. Vector 1: 210, vector 2: 64, vector 3: 14, never: 12.</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/plot-greedy-vs-random.png" alt="Distinct signatures of the 74HCT00 against number of vectors applied, 1 to 24: the greedy curve reaches 17 signatures at 3 vectors and stays there; the mean of random vector sets climbs slowly with a shaded 5 to 95 % band; a dotted line on the right axis shows the share of random sets reaching all 17" width="100%"><br><sub>Greedy reaches all 17 signatures with 3 vectors; random sets need many more.</sub></td>
    <td align="center"><img src="images/dashboard-compaction.png" alt="Dashboard Compaction tab for the 74HCT00: 256 exhaustive vectors, 3 compacted, 300 fault pairs, 4 aliased groups, with the greedy step chart and the fault signature matrix" width="100%"><br><sub>The same analysis in the dashboard's Compaction tab.</sub></td>
  </tr>
</table>

### All 144 faults through the tester's logic

I injected each of the 144 single stuck-at faults (6 chips x 12 pins x stuck-at-0 or stuck-at-1) into the simulated board, ran a full test for each and passed the result through the dashboard's decision logic. `software/verify_all_ics.py` repeats this check.

| Outcome | Faults |
|---|---|
| Named uniquely | 72 |
| Named as a class of 2 (all on the 74HCT04) | 24 |
| Named as a class of 3 | 48 |
| Passed, or not explained | 0 |

Every fault was detected, and every reported class contained the injected fault. All six good chips pass. The simulated board is built from the twin, so this exercises the dictionary and the lookup code; it says nothing about the hardware.

![Resolution grid for all 144 faults: one row per chip and stuck value, one column per DIP pin marked I for chip input or O for chip output; white cells are named uniquely, light grey cells fall in a class of two (all on the 74HCT04), dark grey cells in a class of three](images/plot-fault-resolution.png)

*Each row is one chip and one stuck value; each column is a DIP pin. White: named uniquely. Light grey: class of 2. Dark grey: class of 3.*

## Bench

### Good chips against the twin

Good chips of all six types passed a full check on the bench: every response matched the twin. A good 74HCT00 matches on 256 of 256 input combinations.

<table>
  <tr>
    <td align="center" width="50%"><img src="images/dashboard-quick-heatmap.png" alt="Twin versus hardware heatmap for a good 74HCT00 after a quick test: the 3 compacted-vector cells are green and the other 253 are grey, not run" width="100%"><br><sub>Quick test: only the 3 compacted vectors are run</sub></td>
    <td align="center" width="50%"><img src="images/dashboard-twin-vs-hardware.png" alt="Twin versus hardware heatmap for a good 74HCT00 after a full verify: all 256 cells green" width="100%"><br><sub>Full verify: twin and hardware agree on all 256</sub></td>
  </tr>
</table>

### A fault on real silicon

I tied DIP 11 (the output of gate 4) of a good 74HCT00 to ground and ran a full verify from the dashboard (log of 1 October 2026, 09:07:30). It failed 192 of 256 vectors. Pin 11 read 0 on each failing vector where the twin expected 1, and the other three outputs were correct. Those 192 are exactly the vectors on which a NAND gate outputs 1. Of the 25 modelled behaviours, `Pin11_SA0` alone reproduces all 256 responses. In the same run the three compacted vectors gave signature `000011101110`, which the dictionary maps to one fault, and the tester reported `G4 OUT stuck-LO`.

Log: [`data/results/74HCT00_20261001_090730_dash.json`](../data/results/74HCT00_20261001_090730_dash.json). One forced fault is a first confirmation, not an injection campaign; the other faults are still simulation only.

<table>
  <tr>
    <td align="center" width="50%"><img src="images/dashboard-fault-sandbox.png" alt="Fault sandbox for a 74HCT00 with SA1 injected on pin 2; good chip and faulty chip drawn side by side for inputs 01000000" width="100%"><br><sub>The fault sandbox injects the same kind of fault in the twin</sub></td>
    <td align="center" width="50%"><img src="images/dashboard-fault-map.png" alt="Predicted result for G1 IN2 stuck-HI on a 74HCT00: signature 000011110111, 64/256 vectors expose it, no look-alike faults, OLED preview FAULT G1 IN2 stuck-HI, heatmap with four red rows" width="100%"><br><sub>Where <code>G1 IN2 stuck-HI</code> shows up: 64 of 256 vectors</sub></td>
  </tr>
</table>

### The 28 October 2026 session: one chip, six profiles

This session tests the wrong-profile path, not six different chips. I left one good 74HCT00 in the breadboard and pressed all six Test buttons in the dashboard's All-IC session, so the same chip was tested under each of the six profiles. Only the 74HCT00 row is the correct profile. The other five rows are a good chip tested as something it is not, and FAULT is the right answer for each. No 74HCT02, 04, 08, 32 or 86 was in the socket.

Session of 28 October 2026, 21:18 ([CSV](../data/sessions/session_2026-10-28_2118.csv), [Markdown](../data/sessions/session_2026-10-28_2118.md)):

| Profile selected | Verdict | Mismatches | Dashboard detail | Time (s) |
|---|---|---|---|---|
| 74HCT00 | PASS | 0/256 | `256/256 OK` | 1.50 |
| 74HCT02 | FAULT | 175/256 | `Bad 175/256` | 1.53 |
| 74HCT04 | FAULT | 63/64 | `Bad 63/64` | 0.59 |
| 74HCT08 | FAULT | 256/256 | `Wrong chip - behaves like 74HCT00` | 1.47 |
| 74HCT32 | FAULT | 240/256 | `Wrong chip - behaves like 74HCT00` | 1.38 |
| 74HCT86 | FAULT | 175/256 | `Wrong chip - behaves like 74HCT00` | 1.39 |

I ran the same test in four sessions (1 October at 09:08 and 12:49, 28 October at 21:07 and 21:18) and the mismatch counts were identical every time.

The counts are predictable:

- **74HCT08, 32 and 86** share the 74HCT00 pin-out. Each of the four gates gets its own input pair, so a vector matches only if all four gates agree. If the expected gate function and NAND agree on `a` of the 4 input combinations, `a^4` of the 256 vectors match and `2^8 - a^4` fail. AND is the complement of NAND (`a = 0`, 256 fail), OR agrees on the two mixed inputs (`a = 2`, 240 fail), XOR on three combinations (`a = 3`, 175 fail). Because the chip answers exactly like a 74HCT00, the dashboard reports `Wrong chip - behaves like 74HCT00`.
- **74HCT02 and 04** have different pin-outs, so the board drives some chip outputs (through the 1 kΩ resistors) and reads some chip inputs. Every reading pin has a pull-down. Under the 74HCT02 profile the board reads DIP 1, 4, 10 and 13, which are NAND inputs held low, so every vector reads `0000`. A NOR outputs 0 for three of its four input combinations, so 81 vectors match and 175 fail. Under the 74HCT04 profile the board reads DIP 2, 4, 6, 8, 10 and 12. DIP 6 and 8 are NAND outputs whose second inputs sit low, so they read 1; the rest read 0. Every vector reads `001100`, which an inverter produces only for input `110011`, so 63 of 64 fail. The logs show exactly these readings.

![Bar chart of mismatching vectors for a good 74HCT00 under the other profiles: measured 256, 240 and 175 for the 74HCT08, 32 and 86 beside the closed form 2^8 minus a^4 giving the same values; measured 175/256 for the 74HCT02 and 63/64 for the 74HCT04 on the other-pin-out side](images/plot-wrong-chip.png)

<table>
  <tr>
    <td align="center" width="50%"><img src="images/dashboard-all-ic-session.png" alt="All-IC session tab after the six tests: 74HCT00 PASS 256/256 OK, 74HCT02 FAULT Bad 175/256, 74HCT04 FAULT Bad 63/64, 74HCT08, 74HCT32 and 74HCT86 FAULT, each reported as a wrong chip that behaves like 74HCT00" width="100%"><br><sub>The session in the dashboard</sub></td>
    <td align="center" width="50%"><img src="images/dashboard-session-report.png" alt="Exported Markdown session report titled ATLAS-DIAG test session, 2026-10-28 21:20, hardware, 6/6 ICs tested, 1 PASS, with the six rows of the table above" width="100%"><br><sub>The exported report. Its header time is the export time; the tests ran from 21:18:34 to 21:19:21.</sub></td>
  </tr>
</table>

### Identify chip

Identify runs every vector under each profile and ranks them by how many vectors match the good response. With a good 74HCT00 inserted:

| Rank | Profile | Matching vectors |
|---|---|---|
| 1 | 74HCT00 | 256/256 |
| 2 | 74HCT02 | 81/256 |
| 2 | 74HCT86 | 81/256 |
| 4 | 74HCT32 | 16/256 |
| 5 | 74HCT04 | 1/64 |
| 6 | 74HCT08 | 0/256 |

These are the complements of the session counts above.

![Identify chip result: Detected chip 74HCT00 (Quad 2-input NAND), matches all vectors; bars for 74HCT00 256/256, 74HCT02 81/256, 74HCT86 81/256, 74HCT32 16/256, 74HCT04 1/64, 74HCT08 0/256](images/dashboard-identify.png)

### Why the full check exists

Two bench logs show the compacted test passing a chip it should not:

- **Wrong chip.** On 30 September I ran a chip under the 74HCT00 profile that, from its responses, was a 74HCT86. The quick test passed it. The 74HCT00 vectors apply only (1,1), (0,1) and (1,0) to each gate, and on those XOR and NAND agree; their one difference is (0,0), which none of the vectors applies. A full check of the same chip 14 s earlier failed 175 of 256 vectors. Logs: [`74HCT00_20260930_222544_dash.json`](../data/results/74HCT00_20260930_222544_dash.json) (full) and [`74HCT00_20260930_222558_dash.json`](../data/results/74HCT00_20260930_222558_dash.json) (quick).
- **Supply wiring.** During bring-up on 30 September a good 74HCT00 failed 183 of 256 vectors in each of the first two `pc_tester.py --verify` runs. I had put the decoupling capacitor in series with pin 14 instead of across pins 14 and 7, so the chip had no DC supply and could only draw power through its inputs. Its responses to the three compacted vectors were the good signature. Had testing stopped at the compacted stage, a chip with no supply would have passed. Logs: [`74HCT00_20260930_095448.json`](../data/results/74HCT00_20260930_095448.json) and [`74HCT00_20260930_095719.json`](../data/results/74HCT00_20260930_095719.json).

The compacted test is only as good as the fault model it was built from. That is why the standalone test always runs the full check, and why a PC-mode PASS should come from `--verify`, Full verify or an All-IC session.

## Timing

All times are wall-clock times measured by the PC software, from a test's first command to its last reply.

| Measurement | Value |
|---|---|
| Full 256-vector check from the PC | median 1.103 s over 24 bench runs, 4.31 ms per vector |
| Same check inside an All-IC session | add 0.31 s for profile selection and the OLED update |
| Quick test (3 vectors) from the PC | median about 0.016 s over 22 runs |
| Standalone test | not measured |

![Two dashboard metric rows for one good 74HCT00: full verify PASS, 256 vectors, 0 mismatches, 1.46 s; quick test PASS, 3 vectors, 0 mismatches, 0.02 s](images/dashboard-quick-vs-full.png)

*One full verify (1.46 s) and one quick test (0.02 s) as the dashboard shows them. The table above uses the medians from the logs.*

## Firmware footprint

| Resource | Used |
|---|---|
| Flash | 33,844 B (6.5 % of 512 KB) |
| RAM | 1,880 B (1.4 % of 128 KB), of which 1,024 B is the OLED frame buffer |

## Cost

| Item | INR |
|---|---|
| ATLAS-DIAG tester, parts ([HARDWARE.md](HARDWARE.md)) | 4,363 |
| Six test chips | 225 |
| Commercial bench tester for 74 and 4000 series logic | about 9,000 |
