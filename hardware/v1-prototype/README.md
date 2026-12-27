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

### How this prototype was built

- **Connector:** an Eaton 86W-SP-L 2-wire polarized connector. A part that stuck out on one side was cut off to fit in the box. The cut is outside the insulating body, and enough plastic remains around the contacts.
- **Wires:** white to neutral and black to live. The connector has no ground contact, so the green wire was cut back, more than 1.5 cm (0.6") from the live parts.
- **Outlet:** the cord is plugged into a GFCI-protected outlet.
- **Mounting:** the photo shows the first version, held with double-sided tape. Use the method below instead.

If you can, choose a connector that fits without cutting. If you must trim one, never cut into the body around the contacts.

### Fasten the 120 V parts

Tape can let go with cold, heat and humidity. Hold the connector and the charger with cable ties and cable tie mounts, so that they cannot separate or touch the low-voltage side.

1. **Unplug the cord from the wall outlet.**
2. Push the charger all the way into the connector. No metal should be visible between them.
3. Choose the mounts:
   - **Best:** mounts made to be glued with two-part epoxy. Use an epoxy whose label lists ABS, the plastic of this box, and your lowest winter temperature.
   - **Simpler:** self-adhesive mounts with *high bond acrylic* tape, rated from -35 to 93 °C (-31 to 199 °F) by [Panduit](https://www.panduit.com/content/dam/panduit/en/products/media/8/88/788/2788/111842788.pdf). Avoid rubber-based tape, which is for indoor use only.
4. Work indoors at room temperature. Clean the bottom of the box with isopropyl alcohol and let it dry. For epoxy, sand the surface lightly first.
5. Place at least one mount for the connector and one for the charger. Wait 24 hours for epoxy, or 8 hours for acrylic tape, before you load them.
6. Put one cable tie around the connector and one around the charger. Tighten them until nothing moves, without crushing the parts. Use ties rated for your winter temperatures.
7. Pull gently on the cord and the charger. Nothing should move. Then close the box and plug it in.

**Do not glue the connector or the charger itself.** You may need to replace them, the charger must be able to release its heat, and glue holds poorly on a rubber connector. Do not drill through the box either, because water could enter.

See the [parts list](bom.md).
