<div align="center">

# ATLAS-DIAG

<img src="docs/images/bench-overview.jpg" alt="The ATLAS-DIAG bench with numbered callouts: 1 NUCLEO-F446RE board, 2 main breadboard, 3 74HCT chip on a small breadboard, 4 row of 1 kOhm series resistors, 5 SSD1306 OLED reading ATLAS-DIAG, IC:74HCT00, PASS, 256/256 OK, 6 red FAULT and green PASS LEDs with the green one lit" width="520">

A tester for 74HCT logic chips that names the stuck pin. STM32 NUCLEO-F446RE, an OLED, one button and a Python digital twin.

![Board](https://img.shields.io/badge/board-STM32%20NUCLEO--F446RE-03234B?logo=stmicroelectronics&logoColor=white)
![Firmware](https://img.shields.io/badge/firmware-C%20%2B%20STM32%20HAL-A8B9CC?logo=c&logoColor=white)
![Python](https://img.shields.io/badge/python-3.12-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/dashboard-Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Licence](https://img.shields.io/badge/licence-MIT-2E7D32)
![Status](https://img.shields.io/badge/status-research%20prototype-E67E22)

</div>

ATLAS-DIAG tests six 74HCT chips (00 NAND, 02 NOR, 04 inverter, 08 AND, 32 OR, 86 XOR). When a chip fails, it tells you which pin is stuck and whether it is stuck high or low. Where no test at the pins can separate two faults, it names the whole class instead of guessing.

What I measured on the bench and in simulation:

- 3 test vectors out of 256 are enough to diagnose a quad 2-input gate chip, and 2 out of 64 for the 74HCT04. An exhaustive search shows no smaller set exists.
- All 144 single stuck-at faults (24 per chip) are detected in simulation. 72 are named uniquely and the other 72 come back as a class of 2 or 3 that pin-level tests cannot split.
- On real silicon I tied pin 11 of a good 74HCT00 to ground. The tester reported `G4 OUT stuck-LO`, with 192 of 256 vectors wrong, exactly as the twin predicts.
- A full 256-vector check from the PC takes 1.10 s (median of 24 bench runs).
- The parts cost 4,363 INR.

## Why I built this

A commercial bench IC tester for 74 and 4000 series logic costs about 9,000 INR. Teaching-lab microcontroller testers print good or bad, sometimes per gate. I found no design that names the failed pin. I wanted a tester a student could build that says which pin failed and why. This one uses parts costing 4,363 INR.

## Numbers at a glance

| Item | Value |
|---|---|
| Chips | 74HCT00, 74HCT02, 74HCT04, 74HCT08, 74HCT32, 74HCT86 (14-pin DIP) |
| Fault model | 24 single stuck-at faults per chip (stuck-at-0 and stuck-at-1 on each of the 12 signal pins), 144 in total |
| Compaction | quad gates: 256 to 3 vectors (98.8 % fewer); 74HCT04: 64 to 2 (96.9 % fewer) |
| Simulated injection, 144 faults | all detected; 72 named uniquely, 24 in classes of 2 (all on the 74HCT04), 48 in classes of 3 |
| Fault on real silicon | DIP 11 of a 74HCT00 tied to ground: `G4 OUT stuck-LO`, 192/256 vectors wrong |
| Full check from the PC | median 1.103 s over 24 bench runs, 4.31 ms per vector |
| Quick test from the PC | median about 0.016 s over 22 runs |
| Firmware | 33,844 B flash (6.5 % of 512 KB), 1,880 B RAM (1.4 % of 128 KB) |
| Parts cost | 4,363 INR for the tester, plus 225 INR for the six test chips |
| Data | 165 JSON run logs, 30 September to 28 October 2026 |

## How it works

The digital twin in `software/digital_twin.py` is the reference for everything. For each chip it holds the pin-out and gate logic, simulates the good chip and all 24 single stuck-at faults, and picks test vectors by greedy pair-separating set cover: each step adds the vector that tells apart the most pairs of behaviours that are still confused. `generate_ic_tables.py` exports the vectors, the fault dictionary and the full fault-free response table as JSON for the PC tools and as C headers for the firmware. The PC and the board always use the same tables.

```mermaid
flowchart LR
    T["Digital twin<br/>digital_twin.py<br/>logic + 24 stuck-at faults per chip"] --> G["Table generator<br/>generate_ic_tables.py<br/>greedy compaction, fault dictionary"]
    G --> J["software/tables/*.json"]
    G --> H["firmware/Core/Inc/ic_table_*.h"]
    H --> F["STM32 firmware<br/>atlas_app.c"]
    F --> B["NUCLEO-F446RE<br/>12 GPIO lines, 1 kΩ each"]
    B <--> D["74HCT chip<br/>under test"]
    B --> V{"Verdict"}
    V --> O["OLED + PASS / FAULT LED"]
    J --> P["pc_tester.py and<br/>Streamlit dashboard"]
    P <-->|"USB serial, 115200 baud"| F
```

A standalone test has two stages. The compacted vectors give a short output signature, which the firmware looks up in the fault dictionary. Then it applies every input combination (256 for the quad gates, 64 for the inverter) and compares each response with the twin's golden table. A chip only shows PASS when every combination matches.

```mermaid
flowchart TD
    S(["Standalone: hold the button for over 1 s"]) --> Q["Stage 1: apply the 2 or 3 compacted vectors"]
    Q --> SIG["Join the outputs into a signature"]
    SIG --> FULL["Stage 2: apply all 2^n vectors and<br/>compare with the golden table"]
    FULL --> M{"All responses match?"}
    M -- yes --> PASS(["PASS<br/>green LED, '256/256 OK'"])
    M -- no --> L{"Signature names<br/>a stuck-at fault?"}
    L -- "one fault" --> F1(["FAULT<br/>names the pin, e.g. 'G4 OUT stuck-LO'"])
    L -- "a class of faults" --> F2(["FAULT<br/>OLED cycles through the class members"])
    L -- "no fault, or the good signature" --> F3(["FAULT 'Bad n/N'<br/>not a single stuck-at fault"])
```

Some faults look identical at the pins. On a NAND gate an input stuck low forces the output high, so `G1 IN1 stuck-LO`, `G1 IN2 stuck-LO` and `G1 OUT stuck-HI` give the same response to every vector. The tester reports them together.

The second stage is there because the compacted test only covers faults in the model. On the bench, a chip with no supply connection returned the good compacted signature, and an XOR chip tested as a NAND passed the quick test. The full check failed both. In PC mode the two stages are separate, so use `pc_tester.py --verify`, the dashboard's Full verify button or an All-IC session before trusting a PASS. [docs/RESULTS.md](docs/RESULTS.md) has the details.

<img src="docs/images/block-diagram.png" alt="System block diagram: the PC with pc_tester.py and the Streamlit dashboard connects over USB (5 V power and ST-LINK virtual COM, 115200 baud) to the NUCLEO-F446RE at 180 MHz; inside, USART2 on PA2/PA3 feeds atlas_app.c, which drives I2C1 on PB8/PB9 to the SSD1306 OLED at 0x3C, PB12 and PA8 to the PASS and FAULT LEDs through 330 Ohm, reads the PA10 button and B1, and drives a 12-line GPIO port through 1 kOhm resistors to DIP 1 to 6 and 8 to 13 of the 74HCT chip, with DIP 7 to GND and DIP 14 to +5 V by direct wires" width="100%">

<table>
  <tr>
    <td align="center" width="33%"><img src="docs/images/power-bank-pass.jpg" alt="Tester running from a USB power bank with no PC; OLED reads IC:74HCT00, PASS, 256/256 OK and the green LED is lit" width="100%"><br><sub>Standalone on a power bank: 74HCT00 passes 256/256</sub></td>
    <td align="center" width="33%"><img src="docs/images/board-pc-pass.jpg" alt="Close view of the NUCLEO board and OLED in PC mode; OLED reads IC:74HCT00, PASS, PC verified and the green LED is lit" width="100%"><br><sub>PC mode: the PC sends the verdict back to the OLED</sub></td>
    <td align="center" width="33%"><img src="docs/images/dashboard-twin-vs-hardware.png" alt="Dashboard heatmap of all 256 input combinations of a 74HCT00 after a full verify; every cell is green, meaning the hardware matched the twin on all 256 vectors" width="100%"><br><sub>Dashboard: twin and hardware agree on all 256 vectors</sub></td>
  </tr>
</table>

## Quick start

### Hardware

[docs/HARDWARE.md](docs/HARDWARE.md) has the parts list with prices, the pin-by-pin wiring table and build photos. In short: twelve GPIO lines go to DIP 1 to 6 and 8 to 13 of the chip, each through its own 1 kΩ resistor; DIP 7 and 14 go straight to the GND and 5 V rails; the OLED sits on I2C1 (PB8, PB9); the PASS and FAULT LEDs are on PB12 and PA8; a separate power LED uses the NUCLEO 5 V and GND rails; the button is on PA10.

### Firmware

1. Install [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html).
2. File > Import > General > Existing Projects into Workspace, and choose the `firmware` folder. The project is called `Atlas`.
3. Project > Build Project, connect the NUCLEO over USB, then Run > Run As > STM32 C/C++ Application.
4. With no chip inserted, the OLED should show `READY` and `Tap=IC Hold=Test`.

[docs/FIRMWARE.md](docs/FIRMWARE.md) covers the serial protocol, the button, the OLED messages and how to regenerate the chip tables.

### PC software

```powershell
cd software
python -m venv .venv
.venv\Scripts\activate          # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
streamlit run dashboard.py      # or double-click run_dashboard.bat on Windows
```

The dashboard opens at `http://localhost:8501`. Pick the board's COM port in the sidebar and click Connect. Without hardware, pick `Simulated board (demo)` as the port. The Fault sandbox and Compaction tabs need no board at all.

Command-line tester:

```powershell
# full check of every input combination against the twin, then the compacted diagnosis
python pc_tester.py --ic 74HCT00 --port COM6 --verify

# compacted vectors only
python pc_tester.py --ic 74HCT04 --port COM6

# Linux
python pc_tester.py --ic 74HCT86 --port /dev/ttyACM0 --baudrate 115200 --verify
```

| Option | Meaning | Default |
|---|---|---|
| `--ic` | `74HCT00`, `74HCT02`, `74HCT04`, `74HCT08`, `74HCT32` or `74HCT86` | `74HCT00` |
| `--port` | serial port of the ST-LINK virtual COM port | `COM3` |
| `--baudrate` | must match the firmware | `115200` |
| `--verify` | run every input combination against the twin before diagnosing | off |

Without `--verify`, a good compacted signature is reported as PASS. Use `--verify` for a real pass. Each run is logged as JSON in `software/results/`. Only one program can hold the COM port, so close the dashboard and any serial monitor first.

Checks that need no hardware, run from `software/`:

```powershell
python -m unittest test_digital_twin -v   # 4 tests: truth tables, compaction, pin strings, display names
python verify_all_ics.py                  # every chip with every fault through the dashboard's diagnosis, ends with PROBLEMS: 0
```

[docs/SOFTWARE.md](docs/SOFTWARE.md) explains the twin, the table export, the CLI and each dashboard tab.

## Repository layout

```
ATLAS-DIAG/
├── README.md
├── LICENSE                 MIT (files under firmware/Drivers keep ST's licences)
├── CITATION.cff
├── docs/
│   ├── HARDWARE.md         parts and cost, wiring, build, the three ways to run it
│   ├── FIRMWARE.md         project structure, UART protocol, modes, OLED messages
│   ├── SOFTWARE.md         digital twin, compaction, table export, CLI, dashboard, tests
│   ├── RESULTS.md          simulation and bench results, timing, data pointers
│   └── images/             photos, dashboard screenshots, plots
├── firmware/               STM32CubeIDE project "Atlas" for the NUCLEO-F446RE
│   ├── Atlas.ioc           STM32CubeMX pin and clock configuration
│   ├── Core/Src/           atlas_app.c (tester logic), main.c, ssd1306.c (OLED driver), HAL support files
│   ├── Core/Inc/           ic_table_*.h (written by the table generator), atlas_app.h, main.h, OLED headers
│   ├── Core/Startup/       startup_stm32f446retx.s
│   ├── Drivers/            ST HAL and CMSIS
│   └── STM32F446RETX_FLASH.ld, STM32F446RETX_RAM.ld
├── software/
│   ├── digital_twin.py     chip models, fault simulation, greedy compaction, fault dictionary
│   ├── generate_ic_tables.py   exports JSON tables and C headers
│   ├── pc_tester.py        command-line tester
│   ├── dashboard.py        Streamlit dashboard
│   ├── atlas_core.py       serial link, simulated board and analysis used by the dashboard
│   ├── test_digital_twin.py, verify_all_ics.py
│   ├── tables/             one JSON table per chip, plus compaction_stats.json
│   ├── requirements.txt
│   └── run_dashboard.bat
└── data/
    ├── README.md           field-by-field description of the logs
    ├── results/            165 JSON run logs
    ├── sessions/           All-IC session reports (CSV and Markdown)
    ├── atlas_history.csv   history table exported from the dashboard
    └── compaction_stats.csv
```

## Paper

A journal paper on ATLAS-DIAG is under review. A link will be added here once it is published.

## Roadmap

- A physical injection campaign covering all 24 faults of one quad gate chip, with samples on the inverter and the XOR. So far one fault has been forced on real silicon; the rest are simulated.
- Several samples of each chip type, from more than one manufacturer.
- Chip identification in the firmware, so standalone mode can name a wrong chip.
- A microsecond settling wait in place of the 1 ms delay per vector.
- Board type, repeat count and firmware version in every log.

## Citation

If you use this work, please cite it with [CITATION.cff](CITATION.cff). GitHub shows a "Cite this repository" button for it.

```bibtex
@software{atlas_diag_2026,
  author  = {Chordia, Arihant and {B J}, Manasa and {C P}, Alan Sham},
  title   = {{ATLAS-DIAG}: A Low-Cost Digital-Twin-Driven Tester for Pin-Level Stuck-at Fault Diagnosis of 74HCT Logic Chips},
  year    = {2026},
  version = {1.1.0},
  url     = {https://github.com/Arii-git/ATLAS-DIAG}
}
```

## Licence

My own code and documentation are released under the [MIT licence](LICENSE). Files under `firmware/Drivers/` are STMicroelectronics HAL and CMSIS sources and keep their own licences (see the `LICENSE.txt` files in those folders). The SSD1306 driver in `firmware/Core/Src/ssd1306.c` comes from [afiskon/stm32-ssd1306](https://github.com/afiskon/stm32-ssd1306) (MIT), originally written by Olivier Van den Eede.

## Authors

- Arihant Chordia
- Manasa B J
- Alan Sham C P

Department of Electronics and Communication Engineering, SRM Institute of Science and Technology, Kattankulathur, Chennai, India.

## Acknowledgement

Thanks to the Department of Electronics and Communication Engineering, SRM Institute of Science and Technology, Kattankulathur, for supporting this project.
