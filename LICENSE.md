# Licenses

Copyright (c) 2026 Pierre Rousseau

This repository uses a different license for each kind of content.

| Content | Where | License |
|---|---|---|
| Code | `firmware/`, and the code examples in the documentation | [MIT](LICENSES/MIT.txt) |
| Version 2 PCB: schematic, board, manufacturing files and parts list | `hardware/v2-pcb/`, including the Gerber files in `fabrication/` | [CERN-OHL-W v2](LICENSES/CERN-OHL-W-2.0.txt) |
| Documentation, diagrams and photos | Everything else | [CC BY 4.0](LICENSES/CC-BY-4.0.txt) |
| KiCad footprints, modified from the KiCad libraries | `hardware/v2-pcb/kicad/daughter-board.pretty/` | [CC BY-SA 4.0](LICENSES/CC-BY-SA-4.0.txt), with the KiCad exception below |

## In short

This summary does not replace the license texts.

- **Code:** use it as you like, and keep the copyright notice.
- **PCB:** you may make, modify and sell the board. If you distribute a modified design, or boards made from it, share your changes to the design under the same license.
- **Documentation and photos:** reuse them, give credit to Pierre Rousseau with a link to this repository, and say if you made changes.

## PCB notice

Copyright 2026 Pierre Rousseau.

This source describes Open Hardware and is licensed under the CERN-OHL-W v2.

You may redistribute and modify this documentation and make products using it under the terms of the CERN-OHL-W v2 (https://cern.ch/cern-ohl). This documentation is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. Please see the CERN-OHL-W v2 for applicable conditions.

Source location: https://github.com/prouss/esphome-radon-monitor

## KiCad footprints

The four footprints in `daughter-board.pretty` are modified versions of footprints from the [KiCad libraries](https://www.kicad.org/libraries/license/), by the KiCad community. The changes are round pads on the pin sockets and a tighter outline on the resistor. They keep the license of the original libraries, CC BY-SA 4.0, with this exception:

> To the extent that the creation of electronic designs that use 'Licensed Material' can be considered to be 'Adapted Material', then the copyright holder waives article 3 of the license with respect to these designs and any generated files which use data provided as part of the 'Licensed Material'.

The board design itself can therefore use another license.
