# Software

Everything on the PC side is in `software/`. I developed it on Python 3.12. It needs four packages: `pyserial`, `streamlit`, `plotly` and `pandas`.

```powershell
cd software
python -m venv .venv
.venv\Scripts\activate          # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

| File | Purpose |
|---|---|
| `digital_twin.py` | Model of each chip: pin-out, gate logic, every single stuck-at fault, greedy compaction, fault dictionary, display names |
| `generate_ic_tables.py` | Runs the twin and writes `tables/*.json` and `firmware/Core/Inc/ic_table_*.h` |
| `pc_tester.py` | Command-line tester that drives the board over the serial port |
| `dashboard.py` | Streamlit dashboard |
| `atlas_core.py` | Non-UI code for the dashboard: serial link, simulated board, twin-vs-hardware comparison, hints, chip and OLED drawings, log handling |
| `test_digital_twin.py` | Unit tests for the twin |
| `verify_all_ics.py` | End-to-end check of every chip and every fault through the dashboard's diagnosis logic |
| `run_dashboard.bat` | Windows shortcut: installs the requirements and starts the dashboard |
| `tables/` | Exported JSON tables, one per chip, plus `compaction_stats.json` |

## Digital twin

`digital_twin.py` defines one class per chip (`IC74HCT00` to `IC74HCT86`) on a shared `DigitalTwin` base class. Each class has a 14-character pin configuration (`I` = chip input, `O` = chip output, `X` = power) and the gate topology; gate 1 of the 74HCT00, for example, takes pins 1 and 2 and drives pin 3.

For each chip the twin:

1. lists every input combination: 2^8 = 256 for the quad 2-input gates, 2^6 = 64 for the hex inverter;
2. lists the faults: each of the 12 signal pins stuck at 0 (`PinN_SA0`) or at 1 (`PinN_SA1`), 24 faults, plus `Good`, for 25 behaviours;
3. simulates every behaviour on every input combination to get a response matrix;
4. picks the test vectors by greedy pair-separating set cover. 25 behaviours make 300 pairs. Each step adds the vector that separates the most pairs still confused, and the search stops when no vector separates any remaining pair. Pairs left at that point are equivalent faults: no test at the pins can split them;
5. builds the fault dictionary: the joined outputs of the chosen vectors (the signature) mapped to the behaviours that give it;
6. gives each fault a short display name such as `G1 IN2 stuck-HI` or `G4 OUT stuck-LO`, short enough for the OLED.

Result:

| Chip | Exhaustive | Compacted | Vectors | Signatures | Aliased classes |
|---|---|---|---|---|---|
| 74HCT00, 74HCT08 | 256 | 3 | `11111111`, `01010101`, `10101010` | 17 | four classes of 3 |
| 74HCT02, 74HCT32 | 256 | 3 | `00000000`, `01010101`, `10101010` | 17 | four classes of 3 |
| 74HCT86 | 256 | 3 | `00000000`, `01010101`, `10101010` | 25 | none |
| 74HCT04 | 64 | 2 | `000000`, `111111` | 13 | twelve classes of 2 |

Vector bits follow the chip's input pins in DIP order, lowest pin first, and the first input is the most significant bit. An exhaustive search over all smaller vector sets shows that none reaches the same number of signatures, so these sets are minimal. The aliasing is the same under the compacted set as under all 2^n vectors, so compaction loses no diagnostic resolution; `test_digital_twin.py` checks this.

The aliased classes come from controlling values. On a NAND gate an input stuck low forces the output high, so `G1 IN1 stuck-LO`, `G1 IN2 stuck-LO` and `G1 OUT stuck-HI` respond identically to every vector. XOR has no controlling value, so all 24 of its faults are named uniquely.

The twin models logic values only. It does not model timing, bridging faults, several faults at once, supply current or chip-to-chip variation. The exhaustive check catches behaviour outside the model but cannot name it.

Main methods:

| Method | Returns |
|---|---|
| `exhaustive_test_vectors()` | every input combination as a bit string (first input = most significant bit) |
| `simulate(bits)` | output bits for one input vector |
| `compacted_test_vectors()` | the greedy vector set |
| `fault_dictionary()` | signature to list of fault names |
| `gate_map()` | fault name to display string |
| `compaction_stats()` | (exhaustive count, compacted count, number of aliased classes) |

## Table export

```powershell
python generate_ic_tables.py
```

This runs the twin once per chip and writes, from the same in-memory result:

- `software/tables/<chip>.json`: pin configuration, compacted vectors, fault dictionary and display names, read by `pc_tester.py`;
- `firmware/Core/Inc/ic_table_<chip>.h` and `ic_table_common.h`: the same data as C arrays, plus the golden table of fault-free responses to every input combination, used by the on-board full check;
- `software/tables/compaction_stats.json`: exhaustive count, compacted count and aliased classes per chip.

Run it only after changing `digital_twin.py`, then rebuild the firmware. Neither the firmware nor `pc_tester.py` computes a fault dictionary; both read what this script writes.

## Command-line tester

```powershell
python pc_tester.py --ic 74HCT00 --port COM6 --verify
```

| Option | Meaning | Default |
|---|---|---|
| `--ic` | `74HCT00`, `74HCT02`, `74HCT04`, `74HCT08`, `74HCT32` or `74HCT86` | `74HCT00` |
| `--port` | serial port, e.g. `COM6` on Windows, `/dev/ttyACM0` on Linux | `COM3` |
| `--baudrate` | serial speed | `115200` |
| `--verify` | apply every input combination and compare with the twin before diagnosing | off |

What it does:

1. opens the port, waits 2 s for the board, then sends `PING` (up to five attempts);
2. sends `SEL:<index>` and `CFG:<pin configuration>`;
3. with `--verify`, applies all 2^n vectors and compares each response with the twin. On any mismatch it prints the first ten differences, sends `RES:VERIFY_FAIL:<n>/<N>`, saves the log and stops. Many mismatches on a chip you know is good point to wiring or pin order;
4. applies the compacted vectors, joins the responses into a signature and looks it up in `tables/<chip>.json`;
5. prints PASS, the fault name (and how many faults share the signature) or UNKNOWN, and sends `RES:PASS`, `RES:FAULT:<first name>` or `RES:UNKNOWN:<signature>` so the OLED and LEDs show it;
6. saves a JSON log to `software/results/<chip>_<YYYYMMDD_HHMMSS>.json` (fields in [data/README.md](../data/README.md)).

Without `--verify`, step 5 sends `RES:PASS` on a good compacted signature alone, and the OLED shows `PASS` / `PC verified`. That is a quick test, not a full check. Use `--verify` when the pass matters.

Only one program can hold the COM port, so close the dashboard and any serial monitor first.

## Dashboard

```powershell
streamlit run dashboard.py
```

On Windows, `run_dashboard.bat` installs the requirements and does the same. The dashboard opens at `http://localhost:8501`.

![Dashboard right after connecting: sidebar with IC under test 74HCT00 (Quad 2-input NAND), COM port COM6, Connected on COM6, Online on COM6; tabs Live test, All-IC session, Fault sandbox, Compaction, History; Live test page with Quick test (3 vectors), Full verify (256 vectors) and Identify chip buttons and a Repeat full test selector set to 1](images/dashboard-startup.png)

### Sidebar

Choose the chip under test and the COM port, then click Connect. The sidebar shows Online or Offline; everything that only needs the twin works offline.

Picking `Simulated board (demo)` as the port adds two fields: the chip that is in the simulated socket and a fault to give it. The fault list holds every single stuck-at fault of that chip and three bench conditions:

| Condition | Simulated behaviour |
|---|---|
| No VCC on pin 14 | outputs float high on most vectors (phantom power through the inputs) |
| Weak ground on pin 7 | some outputs read high when many inputs are high |
| Loose contact on one output | about 5 % of reads on one output pin flip at random |

If the selected profile has a different pin-out from the simulated chip, the simulated board reads every output as 0. A real board does not; see the pin-level explanation in [RESULTS.md](RESULTS.md). The simulated chip and fault are applied when you click Connect; disconnect and connect again to change them.

![Simulation mode in an older dashboard build: simulated board with a 74HCT00 carrying Pin8_SA1; full verify gives FAULT, 256 vectors run, 64 mismatches, signature 001011111111; the chip drawing marks pin 8 as a wrong reading, the OLED preview reads ATLAS-DIAG, IC:74HCT00, FAULT, G3 OUT stuck-HI, hints say single stuck-at fault G3 OUT stuck-HI and all errors on DIP pin 8 (PC9), and the heatmap has four red columns](images/dashboard-simulated-fault.png)

*Simulation mode with a 74HCT00 carrying `Pin8_SA1`. This screenshot is from an older build, so its tab bar does not match the current one; the run itself is from the simulated board, not hardware.*

### Live test

- **Quick test** runs the 2 or 3 compacted vectors and names a fault if there is one. A pass here is labelled `quick test OK`.
- **Full verify** runs all 2^n vectors (repeat 1 to 3 times to catch loose contacts) and gives the verdict the standalone firmware would.
- **Identify chip** runs every vector under each chip's pin-out and ranks the six profiles by how many vectors match.

After a run the tab shows the verdict, vectors run, mismatches, signature and time; a drawing of the chip with each pin's level for any vector you pick, or an animation through all of them; the OLED screen the board shows; automatic hints; a twin-vs-hardware heatmap of every input combination (green match, red mismatch, grey not run); errors per output pin; and the single faults closest to what was measured. The hints recognise a wrong chip, a missing VCC, outputs stuck high or low, a weak ground, a single stuck-at fault, errors confined to one pin, and results that change between repeats.

<table>
  <tr>
    <td align="center" width="50%"><img src="images/dashboard-quick-test.png" alt="Live test after a quick test on hardware: verdict PASS, 3 vectors run, 0 mismatches, signature 000011111111, time 0.02 s; the chip drawing shows vector 11111111 with expected R:0000 and got R:0000 OK; OLED preview reads IC:74HCT00, PASS, quick test OK; hints say the result matches the digital twin and that this was a quick test only" width="100%"><br><sub>Quick test on a good 74HCT00: PASS, 3 vectors, 0.02 s, labelled <code>quick test OK</code></sub></td>
    <td align="center" width="50%"><img src="images/dashboard-full-verify.png" alt="Live test after a full verify on hardware, connected on COM6: verdict PASS, 256 vectors run, 0 mismatches, signature 000011111111, time 1.46 s; the chip drawing shows vector 00000000 with expected R:1111 and got R:1111 OK; OLED preview reads IC:74HCT00, PASS, 256/256 OK; hint says all 256 vectors agree with the fault-free model; the heatmap below starts all green" width="100%"><br><sub>Full verify on the same chip: PASS, 256 vectors, 1.46 s</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/dashboard-quick-heatmap.png" alt="Twin versus hardware heatmap after a quick test: only the 3 cells for the compacted vectors are filled, green, and the other 253 cells are grey because they were not run" width="100%"><br><sub>After a quick test only 3 cells are run; the rest stay grey</sub></td>
    <td align="center"><img src="images/dashboard-twin-vs-hardware.png" alt="Twin versus hardware heatmap after a full verify: all 256 cells green, the hardware agreed with the twin on every input combination" width="100%"><br><sub>After a full verify all 256 cells agree</sub></td>
  </tr>
</table>

![Two metric rows from the dashboard for the same good 74HCT00: full verify PASS, 256 vectors, 0 mismatches, signature 000011111111, 1.46 s; quick test PASS, 3 vectors, 0 mismatches, signature 000011111111, 0.02 s](images/dashboard-quick-vs-full.png)

*Full verify (top) against quick test (bottom) on one run each. Across the bench logs the full check takes a median of 1.103 s and the quick test about 0.016 s ([RESULTS.md](RESULTS.md)).*

![Identify chip result for a good 74HCT00: Detected chip 74HCT00 (Quad 2-input NAND), matches all vectors; bar chart of match percentage with 74HCT00 256/256, 74HCT02 81/256, 74HCT86 81/256, 74HCT32 16/256, 74HCT04 1/64 and 74HCT08 0/256](images/dashboard-identify.png)

### All-IC session

One Test button per chip. Insert each chip in turn (unplug USB before every swap) and press its button. Each test runs the full exhaustive check and also compares the result with the other chips' truth tables; a chip that behaves exactly like a different part is reported as `Wrong chip - behaves like ...`. The session report lists every chip with its vector counts, verdict, mismatches, detail, time and timestamp, and downloads as CSV or Markdown. With the simulated board, a toggle makes the simulated socket follow the chip being tested.

![All-IC session tab after six tests with a good 74HCT00 left in the socket: 6/6 ICs tested; 74HCT00 PASS 256/256 OK; 74HCT02 FAULT Bad 175/256; 74HCT04 FAULT Bad 63/64; 74HCT08, 74HCT32 and 74HCT86 FAULT, each reported as a wrong chip that behaves like 74HCT00](images/dashboard-all-ic-session.png)

<table>
  <tr>
    <td align="center" width="50%"><img src="images/dashboard-session-table.png" alt="In-app session report table for 28 October 2026: 74HCT00 PASS 0/256 1.5 s at 21:18:34; 74HCT02 FAULT 175/256 1.53 s; 74HCT04 FAULT 63/64 0.59 s; 74HCT08 FAULT 256/256 1.47 s; 74HCT32 FAULT 240/256 1.38 s; 74HCT86 FAULT 175/256 1.39 s at 21:19:21; buttons Download report (CSV), Download report (Markdown) and Clear session" width="100%"><br><sub>The session report in the app, with CSV and Markdown downloads</sub></td>
    <td align="center" width="50%"><img src="images/dashboard-session-report.png" alt="Exported Markdown report titled ATLAS-DIAG test session, 2026-10-28 21:20, Board: NUCLEO-F446RE, hardware, 6/6 ICs tested, 1 PASS, with the same six rows as the in-app table" width="100%"><br><sub>The exported Markdown report</sub></td>
  </tr>
</table>

### Fault sandbox

Pick a chip, a DIP pin and SA0 or SA1, and toggle the inputs. The tab draws the good chip and the faulty chip side by side and shows the predicted signature, how many of the 2^n vectors expose the fault, which other faults look identical, the OLED screen the tester would show, and a heatmap of the input combinations where the fault is visible. No board is needed.

<table>
  <tr>
    <td align="center" width="50%"><img src="images/dashboard-fault-sandbox.png" alt="Fault sandbox for a 74HCT00 with SA1 injected on pin 2 (input); inputs set to 01000000; the good chip and the faulty chip labelled With fault: G1 IN2 stuck-HI are drawn side by side, both reading R:1111 for this vector" width="100%"><br><sub>SA1 on pin 2 of a 74HCT00: good chip and faulty chip side by side</sub></td>
    <td align="center" width="50%"><img src="images/dashboard-fault-map.png" alt="Fault sandbox lower half: predicted signature 000011110111, vectors that expose it 64/256, look-alike faults 0, unique signature; OLED preview reads IC:74HCT00, FAULT, G1 IN2 stuck-HI; heatmap with four red rows where the first four inputs are 1000 to 1011" width="100%"><br><sub>G1 IN2 stuck-HI: unique signature, visible on 64 of 256 vectors</sub></td>
  </tr>
</table>

### Compaction

For the chosen chip: exhaustive and compacted vector counts, the number of fault pairs to separate, the number of aliased groups, a step-by-step chart of the greedy search (pairs separated at each step, pairs still confused), the signature of every fault under the compacted vectors, and the members of each aliased group. A table for all six chips downloads as `compaction_stats.csv`.

![Compaction tab for the 74HCT00: exhaustive vectors 256, compacted vectors 3 (down 98.8 %), fault pairs to separate 300, aliased groups 4; bar chart of pairs separated by greedy steps 1 to 3 (vectors 11111111, 01010101, 10101010) with a falling line of pairs still confused, and a yellow and black signature matrix of the good chip and each fault under the three vectors](images/dashboard-compaction.png)

### History

Reads every JSON log in `software/results/`, from both the dashboard and `pc_tester.py`. Filter by chip and verdict, see runs per chip and mismatches per full run over time, and export the table as `atlas_history.csv`. My logs are archived in `data/results/`; copy them into `software/results/` to browse them here.

## Tests

Run from `software/`:

```powershell
python -m unittest test_digital_twin
python verify_all_ics.py
```

`test_digital_twin.py` has 4 unittest tests, and all 4 pass:

- each chip's truth table, gate by gate;
- compaction is lossless: any two faults told apart by the exhaustive set are still told apart by the compacted set;
- every pin configuration has 14 characters;
- every fault has a display name of at most 16 characters.

`verify_all_ics.py` puts each chip, with each of its 24 faults and with no fault, into the simulated board, runs the full exhaustive test and checks that the dashboard's diagnosis names the fault. It also checks every truth table against a hand-written datasheet reference and that no chip passes the full check when a different chip is in the socket. The output ends with `PROBLEMS: 0`.
