# ESPHome radon system monitor

Temperature monitoring for a home radon mitigation system in a cold climate, built with an ESP32-S3, ESPHome and Home Assistant.

![Radon fan, pipes and monitor box on the outside wall](radon-system/images/probes-overview.jpg)

> **This project does not measure radon.** It monitors the fan, pipe and drain line. Always use a separate radon detector.

## Why

The radon fan and most of its pipe are outdoors. The air pulled from under the slab is humid, so water condenses in the cold pipe and must drain without freezing. This project records the temperatures that show whether that is a risk.

The first radon test, in the winter of 2020-2021, showed **229 Bq/m³** in the basement. The Canadian guideline is 200 Bq/m³. Sealing gaps and more ventilation lowered it to around 130, but it rose above **300 Bq/m³** in the summer of 2026, when foundation repairs exposed the stone under the slab. Sealing the openings again was not enough to get below the guideline. The fan was then started. After about 7 weeks with the fan on low, the average is **73 Bq/m³**. See the [radon measurements](docs/radon-measurements.md).

## What is measured

| Sensor | Location | Purpose | Status |
|---|---|---|---|
| Outdoor | Open air, near the fan | Reference | In use |
| Radon air | In the 4" pipe, inside the house | Air before it cools outdoors | In use |
| Water line | Top of the condensate line | Early sign of freezing | In use |
| Heater | On a future heater | Confirms that it works | Optional |
| Air pressure | On the 4" pipe, before the fan | Shows that the fan is pulling | Optional |

![Probe locations](radon-system/images/probe-locations.svg)

## The three parts of this project

1. **[The radon system](radon-system/README.md)**: how it is built, [parts list](radon-system/bom.md) and [cold climate notes](radon-system/cold-climate.md)
2. **The ESPHome project**: [firmware](firmware/README.md), [hardware overview](hardware/README.md) and [prototype assembly](hardware/v1-prototype/README.md)
3. **[The version 2 PCB](hardware/v2-pcb/README.md)**: a small board with plug-in connectors

Also see [Home Assistant](docs/home-assistant.md), [radon measurements](docs/radon-measurements.md) and [results](docs/results.md).

## Which version?

| | Version 1 | Version 2 |
|---|---|---|
| Build | Hand-wired prototype board | Custom PCB |
| Sensors | 3 temperatures | 3 temperatures, plus optional heater and air pressure |
| Status | Working | Designed, **not yet built or tested** |

Both use the same firmware.

## Quick start

1. [Test your DS18B20 probes](hardware/ds18b20-probes.md). Many sold online are fake or inaccurate.
2. Build the [prototype](hardware/v1-prototype/README.md).
3. Copy `firmware/secrets.yaml.example` to `firmware/secrets.yaml` and enter your Wi-Fi details.
4. Connect the board by USB and run `esphome run firmware/radon-monitor.yaml`.
5. Add the device in Home Assistant.

## Safety

- Radon is a health risk. Follow your national guidance and test your home. In Canada, see [Health Canada](https://www.canada.ca/en/health-canada/services/environmental-workplace-health/reports-publications/radiation/radon-reduction-guide-canadians-health-canada.html).
- The monitor box contains a mains-powered USB charger. Use a GFCI-protected outlet and follow your local electrical code.
- This is a personal project, not professional advice.

## License

- **Code:** [MIT](LICENSES/MIT.txt)
- **Version 2 PCB:** [CERN-OHL-W v2](LICENSES/CERN-OHL-W-2.0.txt)
- **Documentation and photos:** [CC BY 4.0](LICENSES/CC-BY-4.0.txt)

See [LICENSE.md](LICENSE.md) for the details, including the KiCad footprints.
