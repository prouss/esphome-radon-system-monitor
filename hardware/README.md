# Hardware

| GPIO | Function | Version 1 | Version 2 |
|---|---|---|---|
| 3 | Outdoor temperature | Yes | J3 |
| 4 | Radon air temperature | Yes | J4 |
| 5 | Water line temperature | Yes | J5 |
| 6 | Heater temperature | – | J6, optional |
| 7 | I²C SDA, air pressure | – | J7, optional |
| 8 | I²C SCL, air pressure | – | J7, optional |

```mermaid
flowchart LR
  O[Outdoor DS18B20] -- GPIO3 --> E[ESP32-S3 SuperMini]
  R[Radon air DS18B20] -- GPIO4 --> E
  W[Water line DS18B20] -- GPIO5 --> E
  H[Heater DS18B20, optional] -. GPIO6 .-> E
  P[SDP810 pressure, optional] -. GPIO7 and 8 .-> E
  E -- Wi-Fi --> HA[Home Assistant]
```

- [Version 1: prototype](v1-prototype/README.md)
- [Version 2: PCB](v2-pcb/README.md)
- [Test your DS18B20 probes](ds18b20-probes.md): many are fake or inaccurate

## Design choices

- **One GPIO per probe:** a failed probe or cable does not affect the others, and no address is needed.
- **Probes powered from 5V, pull-ups to 3V3:** the ESP32-S3 pins do not accept 5V. Never connect the pull-up resistors to 5V.
- **Pressure sensor powered from 3V3:** its I²C signals then match the ESP32.
