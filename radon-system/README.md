# The radon system

A fan pulls air from under the basement slab and releases it outdoors through a vertical pipe. This is called sub-slab depressurization.

![Fan and pipes on the outside wall](images/radon-system-outside.jpg)

## Why it was installed

A 90-day laboratory test measured 229 Bq/m³ (6.2 pCi/L) in the basement, above the Canadian guideline of 200 Bq/m³ (5.4 pCi/L). Sealing the gaps around the drains and pipes, and running the air exchanger continuously, lowered the average to around 130 Bq/m³ (3.5 pCi/L).

In the summer of 2026, part of the wall insulation was removed to repair foundation cracks. This exposed the crushed stone at the edge of the slab, and the average rose above 300 Bq/m³ (8.1 pCi/L), with peaks around 400 (11). The cracks were repaired and the edge of the slab was closed with foam, but the radon stayed above the guideline. The radon system was started after that. See the [radon measurements](../docs/radon-measurements.md).

## The house

- Three storeys: basement, first floor and second floor
- Heated floors
- Styrofoam insulation under the slab
- Styrofoam on the foundation walls, installed before the slab was poured, so it also fills the space between the wall and the slab

## Air path

Pipe, tube and fitting sizes are nominal. They are given in inches first, because that is how they are sold in Canada.

1. Hole in the slab, about 30 cm (1 ft) from the edge, midway along one side
2. 4" (100 mm) pipe through the basement wall
3. Radon fan, outdoors
4. Tee-wye, then the vertical exit pipe
5. Vent cap at the outlet

The hole is not at the ideal position in the centre of the slab. It was the practical choice, and the first [radon measurements](../docs/radon-measurements.md) are good.

The gaps between the pipes and the concrete are sealed with normal expanding foam.

## Pipe cement

> **Use the cement recommended by the pipe manufacturer.** For RadonX, IPEX specifies its yellow RadonX cement (for example 286505, 473 ml or 16 US fl oz) with System 636 primer, and says not to use any other cement.

The RadonX cement could not be found when this system was built, so the joints were made with Oatey medium gray PVC cement (48908). It is a general PVC cement, not the one IPEX specifies for RadonX. If you can, order the RadonX cement before you start.

## Water path

Water that condenses in the exit pipe falls to the bottom of the tee-wye, which is closed with a cap. An insulated vinyl tube, 5/8" (16 mm) inside diameter, carries it from the cap to the 4" (100 mm) pipe below the fan. It then flows back under the slab, where the soil absorbs it. A male adapter connects the tube at each end.

This tube links the outlet side of the fan to its suction side, so a little air probably circulates through it.

## Fan speed

The fan has two speeds and runs on **low**, to limit the heat lost from the heated slab. The trade-off is less suction and less warm air in the outdoor pipe.

Low speed has been enough so far: the basement average is 73 Bq/m³ (2.0 pCi/L), compared with more than 300 (8.1) in the summer before the fan and 229 (6.2) in the first test. The air exchanger is back in automatic mode ([details and limits](../docs/radon-measurements.md)). If you do the same, check your own radon level with the fan on low.

## Manometer

The manometer that came with the fan reads about **100 Pa (0.4 inches of water)**. It shows how hard the fan is pulling. It does not show the radon level or the airflow.

The normal value differs in each house. Write yours on the pipe and look for changes:

| Reading | Possible meaning |
|---|---|
| Usual value | Normal |
| Zero (both sides level) | Fan stopped, or pipe blocked |
| Clearly lower | Outlet partly blocked, or air leak |
| Clearly higher | Restriction before the fan, such as water in the pipe |

## Installing the probes

[Test the probes in ice water](../hardware/ds18b20-probes.md) before you seal them in place.

![How the probes are sealed](images/probe-installation.svg)

**Outdoor probe:** hangs in open air near the exit pipe.

**Radon air probe:** the cable enters the 4" (100 mm) pipe through a small hole below the fan, sealed with silicone. It runs back inside the pipe, so the probe sits in the section inside the house.

![Cable entry sealed with white silicone](images/radon-air-probe.jpg)

**Water line probe:** a hole in soft vinyl tube is hard to seal, so the cable goes through a rigid coupling instead:

1. Drill a hole at 45° in the centre of a 1/2" (13 mm) polypropylene insert coupling.
2. Pass the probe cable through it, with the probe on the inside.
3. Seal the hole with marine epoxy and let it cure completely.
4. Cut the vinyl tube near the top and insert the coupling.
5. Check for leaks, then cover everything with foam insulation.

> **Better choice: a brass or PVC coupling.** The [epoxy manufacturer](https://datasheets.tdx.henkel.com/LEPAGE-Epoxy-Marine-en_CA.pdf) says not to use this epoxy on polypropylene or nylon, but recommends it for brass and PVC. The coupling used here is polypropylene, so the seal could come loose. Check it regularly for leaks.

Keep the coupling covered with the foam insulation, to protect it from sunlight.

See the [parts list](bom.md) and [cold climate notes](cold-climate.md).
