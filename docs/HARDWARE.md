# Hardware

The tester is one NUCLEO-F446RE, two breadboards, a 0.96-inch SSD1306 OLED, two result LEDs, a separate power LED, a push button and the resistors listed below. The parts cost 4,363 INR. The chip under test sits straight in a small breadboard; I dropped the ZIF socket from the first plan.

![The ATLAS-DIAG bench with numbered callouts: 1 NUCLEO-F446RE, 2 main breadboard, 3 74HCT chip on a small breadboard, 4 row of 1 kOhm series resistors, 5 SSD1306 OLED reading IC:74HCT00, PASS, 256/256 OK, 6 FAULT and PASS LEDs with the green PASS LED lit](images/bench-overview.jpg)

*1 NUCLEO-F446RE, 2 main breadboard, 3 chip under test on the small breadboard, 4 the twelve 1 kΩ series resistors, 5 SSD1306 OLED, 6 FAULT (red) and PASS (green) LEDs.*

![System block diagram: PC with pc_tester.py and the dashboard over USB (power plus ST-LINK virtual COM at 115200 baud) to the NUCLEO-F446RE; USART2 on PA2/PA3, I2C1 on PB8/PB9 to the SSD1306 at address 0x3C, PB12 and PA8 to the PASS and FAULT LEDs through 330 Ohm, PA10 button to GND, on-board B1 and LD2, and a 12-line GPIO port (PC2 to PC7, PC9 to PC12, PD2, PB1) through 1 kOhm resistors to DIP 1 to 6 and 8 to 13; DIP 7 to GND and DIP 14 to +5 V by direct wires](images/block-diagram.png)

## Design choices

Every chip pin except 7 and 14 goes to an STM32 GPIO through its own 1 kΩ series resistor, twelve lines in all. The firmware switches each line between output (to drive a chip input) and input (to read a chip output) for each chip type, so the wiring does not change when you swap chips. If a GPIO ever drives against a chip output, for example when the wrong chip is inserted or the Identify feature tries another pin-out, the resistor limits the current to about 5 mA.

Pin 7 goes to the GND rail and pin 14 to the 5 V rail by short direct wires with no resistor. The rails take their power from the NUCLEO's 5V and GND header pins. A long or loose ground wire shows up as failures that get worse as more inputs are driven high. If you fit a decoupling capacitor, it goes across DIP 14 and DIP 7. Never put it in series with pin 14: I did that during bring-up, the chip lost its supply, and it still returned the good compacted signature (see [RESULTS.md](RESULTS.md)).

There is no level shifter. The STM32 drives 3.3 V, above the 2.0 V input-high threshold of 74HCT logic, and the chip's 5 V outputs come back into GPIO pins that are 5 V tolerant. The firmware keeps idle and unused lines as digital inputs, never analog, because the 5 V tolerance does not apply in analog mode.

This only works for HCT parts. Plain 74HC chips at 5 V need about 3.5 V for a valid logic high, which a 3.3 V output does not reliably give.

## Chip wiring (pin by pin)

This table matches the bench wiring and `pin_map[]` in `firmware/Core/Src/atlas_app.c`. "in" is a chip input (the board drives it) and "out" is a chip output (the board reads it). The header column gives the NUCLEO-F446RE Morpho connector pin used on the bench.

| DIP pin | STM32 pin | Header | 74HCT00 / 08 / 32 / 86 | 74HCT02 | 74HCT04 |
|---|---|---|---|---|---|
| 1 | PC2 | CN7-35 | in (G1) | out (G1) | in (G1) |
| 2 | PC3 | CN7-37 | in (G1) | in (G1) | out (G1) |
| 3 | PC4 | CN10-34 | out (G1) | in (G1) | in (G2) |
| 4 | PC5 | CN10-6 | in (G2) | out (G2) | out (G2) |
| 5 | PC6 | CN10-4 | in (G2) | in (G2) | in (G3) |
| 6 | PC7 | CN10-19 | out (G2) | in (G2) | out (G3) |
| 7 | none | GND rail | GND | GND | GND |
| 8 | PC9 | CN10-1 | out (G3) | in (G3) | out (G4) |
| 9 | PC10 | CN7-1 | in (G3) | in (G3) | in (G4) |
| 10 | PC11 | CN7-2 | in (G3) | out (G3) | out (G5) |
| 11 | PC12 | CN7-3 | out (G4) | in (G4) | in (G5) |
| 12 | PD2 | CN7-4 | in (G4) | in (G4) | out (G6) |
| 13 | PB1 | CN10-24 | in (G4) | out (G4) | in (G6) |
| 14 | none | 5 V rail | +5 V | +5 V | +5 V |

`pin_map[]` also lists PC8 and PB2 at the positions of DIP 7 and DIP 14. They are not wired. Every chip profile marks those two positions as unused (`X`), so the firmware never drives them.

Pin configurations as sent in the `CFG:` command (DIP pin 1 first, `I` = chip input, `O` = chip output, `X` = power):

| Chip | Configuration |
|---|---|
| 74HCT00, 74HCT08, 74HCT32, 74HCT86 | `IIOIIOXOIIOIIX` |
| 74HCT02 | `OIIOIIXIIOIIOX` |
| 74HCT04 | `IOIOIOXOIOIOIX` |

The chip sits across the centre gap of its breadboard with the notch facing left, so pin 1 is at the bottom left and lands on the PC2 line. Use the same orientation every time.

## Other connections

| Part | Connection | Notes |
|---|---|---|
| SSD1306 OLED, 128 x 64, I2C address 0x3C | SCL to PB8 (CN10-3, D15), SDA to PB9 (CN10-5, D14), VCC to the 5 V rail, GND to the GND rail | I2C1 at 100 kHz. PB8 and PB9 are 5 V tolerant, so a module with pull-ups to 5 V is fine. |
| PASS LED (green) | PB12 (CN10-16) to 330 Ω to the LED's long leg; short leg to GND | lit after a pass |
| FAULT LED (red) | PA8 to 330 Ω to the LED's long leg; short leg to GND | lit after a fault or an unknown result |
| Power LED (on the breadboard) | NUCLEO 5 V and GND rails, with its current-limiting resistor | shows that the breadboard supply is powered |
| Test button | PA10 to a push button to GND | internal pull-up, no resistor needed |
| B1 user button | PC13, on the NUCLEO | works the same as the external button |
| LD2 user LED | PA5, on the NUCLEO | on while the board applies a vector in PC mode, blinks during the full check |
| USB | ST-LINK connector on the NUCLEO | 5 V supply and the virtual COM port (USART2, PA2/PA3, 115200 baud) |

Do not wire anything else to the pins the board already uses: PA2 and PA3 (virtual COM port), PA5 (LD2), PA13 and PA14 (SWD), PC13 (B1), PH0 and PH1 (clock input from the ST-LINK).

## Parts and cost

Prices are what I paid in India in 2026, in INR. The 65 INR set includes the separate power LED and its current-limiting resistor. You also need a USB cable and either a PC or a USB power bank.

| Item | Qty | Unit price | Cost |
|---|---|---|---|
| NUCLEO-F446RE development board | 1 | 3,800 | 3,800 |
| 0.96-inch SSD1306 I2C OLED, 128 x 64 | 1 | 280 | 280 |
| Breadboard, main | 1 | 160 | 160 |
| Breadboard, small (for the chip) | 1 | 20 | 20 |
| 1 kΩ resistor | 12 | 3 | 36 |
| 330 Ω resistor | 2 | 1 | 2 |
| Push button, three LEDs (PASS, FAULT and power), power-LED current-limiting resistor, jumper wires, ribbon cable | 1 set | 65 | 65 |
| **Tester total** | | | **4,363** |

Chips I used as devices under test:

| Chip | Function | Price |
|---|---|---|
| 74HCT00 | quad 2-input NAND | 35 |
| 74HCT02 | quad 2-input NOR | 35 |
| 74HCT04 | hex inverter | 35 |
| 74HCT08 | quad 2-input AND | 40 |
| 74HCT32 | quad 2-input OR | 35 |
| 74HCT86 | quad 2-input XOR | 45 |
| **Total** | | **225** |

For comparison, a commercial bench tester for 74 and 4000 series logic sells for about 9,000 INR, about twice the parts cost of this one. It covers far more device families, so this is a price comparison only.

## Build

<table>
  <tr>
    <td align="center" width="50%"><img src="images/bench-series-resistors.jpg" alt="Main breadboard with the row of 1 kOhm resistors in series with the chip signal lines, jumpers from the NUCLEO headers above, a ribbon cable leaving towards the chip breadboard, and the red FAULT LED lit" width="100%"><br><sub>The twelve 1 kΩ series resistors on the main breadboard. The red FAULT LED is lit.</sub></td>
    <td align="center" width="50%"><img src="images/chip-on-breadboard.jpg" alt="A 14-pin DIP chip pressed into the small breadboard with the notch on the left, a small orange ceramic decoupling capacitor near the top row, seven jumpers on the top pins and a seven-colour ribbon on the bottom pins" width="100%"><br><sub>The chip in the small breadboard, notch to the left, with a ceramic decoupling capacitor. A ribbon cable keeps the pin order to the main breadboard.</sub></td>
  </tr>
</table>

Bring-up order:

1. Place the two breadboards side by side and run the 5 V and GND rails from the NUCLEO's 5V and GND pins. Check with a multimeter that the rails are not shorted.
2. Connect DIP 7 to the GND rail and DIP 14 to the 5 V rail with short, firm wires.
3. Wire the twelve signal lines through the 1 kΩ resistors as in the table above. Leave the chip out.
4. Wire the OLED, the PASS and FAULT LEDs with their 330 Ω resistors, the separate power LED with its current-limiting resistor, and the button.
5. Flash the firmware ([FIRMWARE.md](FIRMWARE.md)). With no chip inserted, the OLED should show `READY`.
6. Unplug USB, seat a known-good 74HCT00, plug USB back in and run `python pc_tester.py --ic 74HCT00 --port COMx --verify`. All 256 vectors should match the twin. If many fail, the wiring or pin order is wrong; fix that before trusting any diagnosis.
7. Repeat step 6 for the other five chips, then try a standalone test with the button.

## Three ways to run it

### Standalone on PC USB

The board takes power from the PC's USB port and the PC software is not needed. Tap the button to step through the six chips, hold it for more than 1 s to test. If a terminal is open on the COM port, the board also prints a one-line result for each test.

<table>
  <tr>
    <td align="center" width="33%"><img src="images/oled-ready.jpg" alt="OLED close-up reading ATLAS-DIAG, IC:74HCT00, READY, Tap=IC Hold=Test" width="100%"><br><sub>Idle: chip selected, waiting for the button</sub></td>
    <td align="center" width="33%"><img src="images/standalone-fault.jpg" alt="Whole bench powered from PC USB; OLED reads ATLAS-DIAG, IC:74HCT02, FAULT, Bad 175/256 and the red FAULT LED is lit" width="100%"><br><sub>Standalone FAULT on USB: 74HCT02 profile, <code>Bad 175/256</code>, red LED</sub></td>
    <td align="center" width="33%"><img src="images/oled-fault.jpg" alt="OLED close-up reading ATLAS-DIAG, IC:74HCT02, FAULT, Bad 175/256" width="100%"><br><sub>The same FAULT screen up close</sub></td>
  </tr>
</table>

`Bad n/N` means the full check failed and no single stuck-at fault explains it. 175/256 is the count the 74HCT02 profile gives when a 74HCT00 is in the socket ([RESULTS.md](RESULTS.md)).

### Standalone on a power bank

Same as above, with a USB power bank in place of the PC. Nothing else changes.

<table>
  <tr>
    <td align="center" width="33%"><img src="images/power-bank-ready.jpg" alt="Tester powered from a USB power bank; OLED reads ATLAS-DIAG, IC:74HCT00, READY, Tap=IC Hold=Test and no result LED is lit" width="100%"><br><sub>Power bank, idle: <code>READY</code></sub></td>
    <td align="center" width="33%"><img src="images/power-bank-pass.jpg" alt="Tester powered from a USB power bank; OLED reads IC:74HCT00, PASS, 256/256 OK and the green PASS LED is lit" width="100%"><br><sub>Power bank, 74HCT00 PASS <code>256/256 OK</code>, green LED</sub></td>
    <td align="center" width="33%"><img src="images/power-bank-fault.jpg" alt="Tester powered from a USB power bank; OLED reads IC:74HCT02, FAULT, Bad 175/256 and the red FAULT LED is lit" width="100%"><br><sub>Power bank, 74HCT02 profile FAULT <code>Bad 175/256</code>, red LED</sub></td>
  </tr>
</table>

### PC mode

`pc_tester.py` or the dashboard drives the board over the ST-LINK virtual COM port. The PC picks the chip, sends each vector, compares the responses with the twin and sends the verdict back, so the OLED and LEDs show it too. [SOFTWARE.md](SOFTWARE.md) covers both tools.

<table>
  <tr>
    <td align="center" width="33%"><img src="images/pc-mode-testing.jpg" alt="OLED reading ATLAS-DIAG, IC:74HCT04, PC MODE, Testing... while the PC drives the test" width="100%"><br><sub>While the PC runs the test: <code>PC MODE</code> / <code>Testing...</code></sub></td>
    <td align="center" width="33%"><img src="images/board-pc-pass.jpg" alt="NUCLEO board and OLED after a PC test; OLED reads IC:74HCT00, PASS, PC verified and the green LED is lit" width="100%"><br><sub>Verdict sent back by the PC, green LED</sub></td>
    <td align="center" width="33%"><img src="images/oled-pass-pc.jpg" alt="OLED close-up reading ATLAS-DIAG, IC:74HCT00, PASS, PC verified" width="100%"><br><sub><code>PASS</code> / <code>PC verified</code> up close</sub></td>
  </tr>
</table>

## Safety notes

- Unplug USB before inserting or removing a chip. A chip pushed in with power on can dip the 5 V rail. The firmware re-initialises the OLED before every screen to recover from this, but swapping with power off is safer for the chip and the board.
- Check the chip orientation before powering up. A chip inserted backwards puts 5 V on its ground pin.
- Never connect DIP 7 or DIP 14 to a GPIO pin. They go to the supply rails only.
- Select the right chip before testing. The 1 kΩ resistors protect against a wrong selection, but a matching profile avoids driving chip outputs at all.
- Keep the power wires short and firm, and re-check the rails for shorts after any wiring change.
