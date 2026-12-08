# Firmware

The firmware in `firmware/` is an STM32CubeIDE project called `Atlas` for the NUCLEO-F446RE. I configured it in STM32CubeMX 6.18.1, and it uses the STM32Cube FW_F4 HAL V1.28.3. The core runs at 180 MHz: the ST-LINK supplies 8 MHz to the HSE input in bypass mode, and the PLL uses M = 4, N = 180, P = 2 (`SystemClock_Config()` in `main.c`).

The development build reported 33,844 B of flash (6.5 % of 512 KB) and 1,880 B of static RAM (1.4 % of 128 KB), of which 1,024 B is the OLED frame buffer. I did not archive that build's configuration or output, so treat these figures as indicative.

## Project structure

| Path | Contents |
|---|---|
| `Core/Src/atlas_app.c`, `Core/Inc/atlas_app.h` | The tester: pin control, UART protocol, standalone test, OLED screens, LEDs, button, I2C bus recovery |
| `Core/Src/main.c` | STM32CubeMX start-up code: clock, USART2, I2C1 and GPIO set-up, then `App_Init()` once and `App_Loop()` forever, from its `USER CODE` sections |
| `Core/Inc/ic_table_*.h`, `ic_table_common.h` | Chip tables written by `software/generate_ic_tables.py`: compacted vectors, fault dictionary and golden responses. Do not edit by hand. |
| `Core/Src/ssd1306.c`, `ssd1306_fonts.c`, `Core/Inc/ssd1306*.h` | SSD1306 OLED driver from [afiskon/stm32-ssd1306](https://github.com/afiskon/stm32-ssd1306) (MIT), set up for I2C1 at address 0x3C |
| `Core/Src/stm32f4xx_*.c`, `syscalls.c`, `sysmem.c`, `system_stm32f4xx.c` | HAL support, interrupt handlers and system files from STM32CubeMX |
| `Atlas.ioc` | STM32CubeMX pin and clock configuration |
| `Core/Startup/`, `STM32F446RETX_FLASH.ld`, `STM32F446RETX_RAM.ld` | Start-up assembly and linker scripts |
| `Drivers/` | ST HAL and CMSIS, under ST's licences |

The application code lives outside `main.c`, so regenerating code from `Atlas.ioc` does not overwrite it. STM32CubeMX names the fault LED `LED_FAULT1` in `main.h`; `atlas_app.c` accepts that name.

## Build and flash

1. Install STM32CubeIDE with the STM32F4 package.
2. File > Import > General > Existing Projects into Workspace. Select the `firmware` folder as the root directory. The project appears as `Atlas`.
3. Project > Build Project. The Debug configuration writes `Debug/Atlas.elf`.
4. Connect the NUCLEO to the PC through the ST-LINK USB connector.
5. Run > Run As > STM32 C/C++ Application, or Debug As to step through the code.
6. After a reset the OLED shows `READY`, and the virtual COM port prints `ATLAS-DIAG ready` followed by `OLED:OK` (or `OLED:NOT FOUND (check SDA/SCL/VCC)`).

STM32CubeProgrammer can also load the `.elf`.

## Regenerating the chip tables

The headers in `Core/Inc/ic_table_*.h` come from the digital twin. If you change a chip model in `software/digital_twin.py`, run this from `software/`:

```powershell
python generate_ic_tables.py
```

It rewrites `software/tables/*.json` and `firmware/Core/Inc/ic_table_*.h` from the same run of the twin. Rebuild and flash afterwards. The firmware never computes a fault dictionary itself.

Each chip header holds the chip name, the 14-character pin configuration, the compacted vectors, a golden table with one byte per input combination (bit j is the expected level of output j) and the fault table: one row per behaviour with the signature, the fault name (for example `Pin11_SA0`) and the display text (for example `G4 OUT stuck-LO`).

## Modes

The firmware polls the UART and the buttons in one loop, so both modes are always available. A PC command and a button press are handled in turn.

### Standalone mode

No PC is needed. Power the board from a PC USB port or a power bank.

| Button action | Result |
|---|---|
| Tap (released after more than 30 ms and before 1 s) | Selects the next chip: 74HCT00, 02, 04, 08, 32, 86, then back to 00. Both result LEDs turn off. |
| Hold for more than 1 s | Runs the test on the selected chip. The test starts while the button is still held. |

The external button on PA10 and the on-board B1 button (PC13) do the same thing. Both are active low.

A standalone test (`RunStandaloneTest()` in `atlas_app.c`) does this:

1. The OLED shows `TESTING`, both result LEDs go off and the pins are configured for the selected chip.
2. Stage 1: the 2 or 3 compacted vectors are applied and their responses joined into a signature.
3. Stage 2: all 2^n input vectors are applied in binary order and each response is compared with the golden table. LD2 toggles every 16 vectors.
4. All chip lines are parked as inputs and the signature is looked up in the fault table.

The verdict:

- No mismatches in stage 2: `PASS` with `256/256 OK` (or `64/64 OK`), green LED.
- Mismatches, and the signature matches a fault entry: `FAULT` with the fault's display text, red LED. If several faults share the signature, the detail line cycles through them every 1.5 s.
- Mismatches, and the signature is the good one or matches nothing: `FAULT` with `Bad n/N`, red LED. The chip is wrong, but not by a single stuck-at fault: missing supply, bridged pins, a different chip, or several faults.

Each standalone test also prints one line on the UART, so a terminal on the COM port keeps a record:

```
IC:74HCT00 RESULT:PASS FULL:256/256 SIG:000011111111
IC:74HCT00 RESULT:FAULT Pin11_SA0 (G4 OUT stuck-LO) FULL_BAD:192/256 SIG:000011101110
IC:<chip> RESULT:FAULT MULTI/UNKNOWN FULL_BAD:<n>/<N> FIRST V:<vector> exp R:<bits> got R:<bits> SIG:<signature>
```

The third form carries the first failing vector with the expected and actual response.

### PC mode

`pc_tester.py` and the dashboard drive the board with the commands below. The PC does the comparison with the twin and sends the verdict back with a `RES:` command, so the OLED and LEDs show it. In PC mode the two stages are separate requests from the PC; see [SOFTWARE.md](SOFTWARE.md).

## OLED messages

The OLED is a 128 x 64 SSD1306 with four lines: `ATLAS-DIAG`, the chip (`IC:74HCT00`), a large status word, and a detail line.

| Status | Detail line | LED | When |
|---|---|---|---|
| `READY` | `Tap=IC  Hold=Test` | none | idle, after start-up or a tap |
| `TESTING` | (blank) | LD2 blinks | standalone test running |
| `PASS` | `256/256 OK` or `64/64 OK` | green | standalone: every input combination matched |
| `FAULT` | fault name, e.g. `G4 OUT stuck-LO` | red | matches one single stuck-at fault, or the first member of a class (standalone then cycles) |
| `FAULT` | `Bad n/N` | red | full check failed with no single stuck-at explanation (standalone; from `pc_tester.py` as `RES:VERIFY_FAIL`; from the dashboard as `RES:FAULT:Bad n/N`) |
| `PC MODE` | `Testing...` | none | the PC has sent `SEL:` |
| `PASS` | `PC verified` | green | the PC has sent `RES:PASS` |
| `UNKNOWN` | the signature | red | the PC has sent `RES:UNKNOWN:<signature>` |

<table>
  <tr>
    <td align="center" width="25%"><img src="images/oled-ready.jpg" alt="OLED reading ATLAS-DIAG, IC:74HCT00, READY, Tap=IC Hold=Test" width="100%"><br><sub><code>READY</code></sub></td>
    <td align="center" width="25%"><img src="images/pc-mode-testing.jpg" alt="OLED reading ATLAS-DIAG, IC:74HCT04, PC MODE, Testing..." width="100%"><br><sub><code>PC MODE</code></sub></td>
    <td align="center" width="25%"><img src="images/oled-pass-pc.jpg" alt="OLED reading ATLAS-DIAG, IC:74HCT00, PASS, PC verified" width="100%"><br><sub><code>PASS</code> from the PC</sub></td>
    <td align="center" width="25%"><img src="images/oled-fault.jpg" alt="OLED reading ATLAS-DIAG, IC:74HCT02, FAULT, Bad 175/256" width="100%"><br><sub><code>FAULT</code> / <code>Bad 175/256</code></sub></td>
  </tr>
</table>

## LEDs

| LED | Pin | Meaning |
|---|---|---|
| Green (PASS), on the breadboard | PB12 | last test passed |
| Red (FAULT), on the breadboard | PA8 | last test failed (fault, class, unknown or wrong chip) |
| Power LED, on the breadboard | NUCLEO 5 V and GND rails | indicates that the breadboard supply is powered; not controlled by firmware |
| LD2, green, on the NUCLEO | PA5 | busy: on while a `V:` vector is applied, toggles during a standalone full check |

Both result LEDs turn off when a new chip is selected with the button, when a standalone test starts, and when the PC sends `SEL:`.

## UART protocol

The ST-LINK virtual COM port (USART2, PA2/PA3) runs at 115,200 baud, 8N1, polled. Commands are ASCII lines ending in `\n` or `\r`. The receive buffer holds 63 characters; a longer line is dropped. Every reply is one line ending in `\n`.

| Command | Reply | Effect |
|---|---|---|
| `PING` | `PONG` | link check |
| `SEL:<n>` | `SEL_OK`, or `ERR:SEL` | selects chip n, from 0 to 5 (0 = 74HCT00, 1 = 02, 2 = 04, 3 = 08, 4 = 32, 5 = 86); OLED shows `PC MODE` / `Testing...`, result LEDs off |
| `CFG:<14 chars>` | `CFG_OK`, or `ERR:LEN` | sets each DIP pin, pin 1 first: `I` = board drives (chip input), `O` = board reads (chip output), `X` = unused |
| `V:<bits>` | `R:<bits>`, or `ERR:VLEN` | applies one vector: one bit per `I` pin in DIP order. The reply has one bit per `O` pin in DIP order. |
| `RES:PASS` | `RES_OK` | OLED `PASS` / `PC verified`, green LED |
| `RES:FAULT:<text>` | `RES_OK` | OLED `FAULT` and the text, red LED |
| `RES:UNKNOWN:<signature>` | `RES_OK` | OLED `UNKNOWN` and the signature, red LED |
| `RES:VERIFY_FAIL:<n>/<N>` | `RES_OK` | OLED `FAULT` / `Bad n/N`, red LED |
| `RES:` with anything else | `ERR:RES` | |
| anything else | `ERR:CMD` | |

After setting the inputs of a vector the firmware waits with `HAL_Delay(1)` before reading the outputs. HCT logic settles in nanoseconds, so this is a generous margin I chose for simplicity.

A typical PC exchange for a good 74HCT00 (`>` is sent by the PC, `<` is the board's reply):

```
> PING
< PONG
> SEL:0
< SEL_OK
> CFG:IIOIIOXOIIOIIX
< CFG_OK
> V:11111111
< R:0000
> V:01010101
< R:1111
> V:10101010
< R:1111
> RES:PASS
< RES_OK
```

The board answers `SEL:` and `RES:` only after it has redrawn the OLED (about 0.3 s), because the UART is polled and the next command must not arrive while the board is busy. The PC tools wait for the reply.

## Pin handling

Before any reconfiguration, `ConfigurePins()` parks all fourteen mapped lines as inputs without pull, so no pin is driven against the chip while directions change. An `I` pin has its output latch written low before it switches to push-pull output. `O` and `X` pins become inputs with the internal pull-down, so a dead or open output reads 0 instead of floating. DIP 7 and 14 are `X` in every profile and are never driven. A standalone test ends by parking every line as an input again.

## I2C bus recovery and OLED re-initialisation

If the MCU resets in the middle of an OLED transfer, the SSD1306 can hold SDA low, and the STM32 I2C peripheral then reports the bus as busy until a power cycle. At start-up, and whenever the OLED does not answer before a redraw, `I2C_BusRecover()`:

1. de-initialises and resets I2C1,
2. switches PB8 and PB9 to open-drain GPIO and clocks SCL nine times by hand,
3. sends a STOP condition (SDA rising while SCL is high),
4. re-initialises I2C1, which returns the pins to their I2C function.

The firmware also re-initialises the OLED controller before every full screen. If the 5 V rail dips, for example when a chip is inserted with power on, the SSD1306 resets itself to display-off; re-initialising each time brings it back without an MCU reset. That is what makes each full screen take about 0.3 s.
