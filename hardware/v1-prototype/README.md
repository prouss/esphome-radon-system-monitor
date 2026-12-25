# Version 1: prototype

![Prototype in its box](images/prototype-enclosure.jpg)

## Wiring

![Wiring diagram](wiring.svg)

Each data line has a 4.7 kΩ resistor to **3V3**. The probes are powered from **5V**. Check the wire colours of your probes, because they can vary.

## Connection board

A small piece of prototype board joins the ESP32, the resistors and the probes.

![Connection board schematic](connection-board.svg)

| ESP32 pin | Wire colour | Goes to |
|---|---|---|
| GPIO3 | Blue | Outdoor probe, DQ |
| GPIO4 | Purple | Radon air probe, DQ |
| GPIO5 | Grey | Water line probe, DQ |
| 3V3 | Orange | One end of the three resistors |
| GND | Brown | GND of the three probes |
| 5V | Red | 5V of the three probes |

### Layout

![Connection board layout, top and bottom views](connection-board-layout.svg)

All the connections are on the bottom and none of them cross. The bottom view is mirrored, as you see it when you turn the board over to solder. The layout is based on the prototype, but may not match it hole for hole.

The 3V3 and 5V lines must never touch. Check this with a multimeter before connecting the ESP32.

![The connection board and its wires](images/prototype-wiring.jpg)

## Assembly

1. **[Test the probes in ice water](../ds18b20-probes.md).** Many are inaccurate, and they are hard to replace once sealed.
2. Solder the three resistors and the pin headers to a piece of prototype board, following the [layout](connection-board-layout.svg).
3. Connect the ESP32 to it with six Dupont wires: 5V, 3V3, GND, GPIO3, GPIO4 and GPIO5.
4. Connect the probes: yellow to data, red to 5V, black to GND.
5. Install the firmware and check all three temperatures **before** closing the box.
6. Pass each cable through a cable gland and tighten it.
7. Close the box and mount it with the glands facing sideways or down.

## Mains power

> **Danger: 120 V.** The cord has bare wires at one end, which must be fitted to a female connector. If you are not used to mains wiring, use a ready-made outdoor extension cord or ask an electrician.

The USB charger is inside the box and connected to 120 V. A U-shaped adapter turns the USB-C cable back beside it to save space. Use a GFCI-protected outlet, keep the mains side away from the low-voltage wires, and check that the charger is rated for your winter temperatures. If you are not sure, put the charger indoors and bring only the USB cable outside.

See the [parts list](bom.md).
