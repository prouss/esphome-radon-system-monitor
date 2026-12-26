# Firmware

ESPHome configuration for the ESP32-S3 SuperMini.

| File | Content |
|---|---|
| `radon-monitor.yaml` | Main file: board, Wi-Fi, API, updates |
| `packages/temperatures.yaml` | The three DS18B20 probes |
| `packages/heater.yaml` | Optional heater probe |
| `packages/air-pressure.yaml` | Optional SDP810 pressure sensor |
| `secrets.yaml.example` | Template for your Wi-Fi details |

## Install

1. Copy `secrets.yaml.example` to `secrets.yaml` and fill it in.
2. Connect the board by USB.
3. Run `esphome run radon-monitor.yaml`.

Later updates can be sent over Wi-Fi.

With the ESPHome app in Home Assistant, copy `radon-monitor.yaml` and the `packages` folder into your ESPHome configuration folder.

## Enable an optional sensor

In `radon-monitor.yaml`, remove the `#` in front of the package:

```yaml
packages:
  temperatures: !include packages/temperatures.yaml
  heater: !include packages/heater.yaml
```

## Check the probes

Each probe has its own GPIO, so no sensor address is needed. To find out which is which, hold one probe in your hand and see which temperature rises.

Many DS18B20 probes are inaccurate. [Test them in ice water](../hardware/ds18b20-probes.md) before you install them.

## Pressure sensor

ESPHome's [`sdp3x`](https://esphome.io/components/sensor/sdp3x/) component also supports the SDP800 series. It reports hPa, and the package converts this to Pa. **This part has not been tested with a real sensor yet.**

The sign depends on which port is connected to the pipe. If the value is negative, swap the tubes or use `multiply: -100`.

The configuration was checked with ESPHome 2026.12.2.

## License

[MIT](../LICENSES/MIT.txt)
