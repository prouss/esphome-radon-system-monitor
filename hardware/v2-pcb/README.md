# Version 2: PCB

> **Status: not yet built or tested.** The design passes KiCad's electrical design rule checks, but no board has been made.

![Board: top view on the left, bottom view on the right](images/board-preview.png)

The ESP32-S3 SuperMini plugs on top of this board, without wires. The sensors plug into JST-XH connectors.

- 32 × 32.5 mm (1.26 × 1.28"), all traces on one layer
- Through-hole parts only
- [Schematic (PDF)](schematic.pdf) and [KiCad project](kicad/) (KiCad 7 or newer)

## Connectors

| Connector | Use | GPIO | Pin 1 | Pin 2 | Pin 3 | Pin 4 |
|---|---|---|---|---|---|---|
| J3 | Outdoor | 3 | 5V | GND | DQ | – |
| J4 | Radon air | 4 | 5V | GND | DQ | – |
| J5 | Water line | 5 | 5V | GND | DQ | – |
| J6 | Heater, optional | 6 | 5V | GND | DQ | – |
| J7 | SDP810, optional | 7, 8 | SCL | 3V3 | GND | SDA |

On the JST-XH connectors, pin 1 has the square-shaped pad. J7 follows the pin order of the SDP810.

## Order the board

1. Download the [Gerber zip for revision 4](fabrication/esp32-sensor-daughter-board-rev-4-gerbers.zip).
2. Upload it to a PCB manufacturer. A 1-layer or 2-layer board works.
3. Before ordering, print the board at 1:1 and check that your parts fit.

The files in `fabrication/` are the Gerber and drill files exported from the KiCad project, zipped for upload to a manufacturer. Export them again when the design changes.

## Assemble

1. Solder the resistors, then the sockets, then the JST-XH connectors.
2. Solder male pins **under** the ESP32, only at the nine positions used.
3. Before connecting anything, check with a multimeter that 5V, 3V3 and GND are not shorted together.
4. Plug in the ESP32 with its USB-C port at the end marked `USB-C THIS END`. **Plugging it in backwards could damage it.**

Leave out R5 and R6 if your SDP810 is on a module that already has I²C pull-up resistors.

See the [parts list](bom.md).

## License

Copyright 2026 Pierre Rousseau. Licensed under [CERN-OHL-W v2](../../LICENSES/CERN-OHL-W-2.0.txt), without any warranty. See the [full notice](../../LICENSE.md#pcb-notice). The footprints in `kicad/daughter-board.pretty` come from the KiCad libraries and keep [their own license](../../LICENSE.md#kicad-footprints).
