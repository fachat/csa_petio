
# PET-IO

Note: this is a part of a larger set of repositories, with [upet_family](https://github.com/fachat/upet_family) as the main repository.

This is the IO board for a re-incarnation of the Commodore PET to be used together with the Ultra-CPU board, or other [CS/A CPU boards](https://www.6502.org/users/andre/csa/petio/index.html).

It is build on a Eurocard board and has only parts that can still be obtained new in 2026. It uses the (still available) WDC65C22 and WDC65C21 as I/O chips, but also works with older versions of these chips.
It uses the [CS/A bus interface](http://www.6502.org/users/andre/csa/index.html) to connect with the CPU board.

![The board](images/newboard.jpg)

## Features

In addition to the PET I/O, this board has a feature where using an obscure, seldom (if at all?) used I/O line, some tape lines can be switched to an ATN in line and an ATNA out line.
This way, the board can act as a disk drive, not just as a controller.

Also, it has an option to use a Commodore 64 keyboard - if the software detects it.

## Known Issues

- The board only provides TTL-Level Tape I/O, not the real Voltage and power for a real tape drive. This is by design (and board size restrictions)
- The older boards are only available in Eagle format. Newer ones (from 1.4 on) are/will be in Kicad.
- The 1.4A is as of now untested (waiting for a new beeper footprint test)

## History

### 1.4A - 2026/12

- This board replaces the DB25 keyboard connector for the PET-B SK keyboards with the UltiPET keyboard connector based on an IDC cable, and adds I2C connection to it (from the bus).
- Also allows resetting the bus/cpu from the keyboard connector, and sending interrupts to the bus from the keyboard

### 1.3B - 2024/02

- Option to not mirror PIAs on their upper half of the 16 byte I/O window they usually have (i.e. only two mirrors, at $e8x0-$e8x7, leaving space for UARTs...)
- Optional VCC on the userport Video Pin
- Fix IEEE488 resistor values

### 1.3A - 2021/11

Replaced the MC3446 with 74LS641 drivers which are still available

### 1.2B - 2021/11

Still using the (basically now unobtainium) MC3446 IEEE488 driver chips. 
