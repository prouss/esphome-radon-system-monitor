# Test your DS18B20 probes

> **Many DS18B20 sensors sold online are counterfeit, especially the waterproof ones in a metal tube. Some are not accurate. Test yours before you install them.**

The first three probes bought for this project all read 2.4 to 3.0 °C (4.3 to 5.4 °F) too low. That is enough to raise false freeze alarms, or to hide a real difference between two probes. See the [test results](#test-results).

A genuine DS18B20 is specified to ±0.5 °C (±0.9 °F) between -10 °C and +85 °C (14 and 185 °F), and ±2 °C (±3.6 °F) over its full range. Below -10 °C (14 °F), even a genuine sensor can be less accurate.

Chris Petrich's [counterfeit DS18B20 project](https://github.com/cpetrich/counterfeit_DS18B20) explains how to recognize copies. A copy can still be accurate, so the test below matters more than the label.

## Ice water test

Test the probes before you seal them in the pipe or the coupling.

1. Fill an insulated cup with crushed ice.
2. Add just enough cold water to fill the gaps. There should be ice all the way to the bottom.
3. Put in all the probes, without touching the sides or the bottom.
4. Stir, then wait about 10 minutes, until the readings are stable.
5. Write down the reading of each probe. The correct value is **0 °C (32 °F)**.

| Reading | What to do |
|---|---|
| -0.5 to +0.5 °C (31.1 to 32.9 °F) | Good |
| Up to about 1 °C (1.8 °F) off | Usable with a correction |
| More than that | Replace it |

These limits are a suggestion. Choose the ones that suit your use.

## Correct a small error

Add an `offset` in `firmware/packages/temperatures.yaml`. If a probe reads 0.8 °C (33.4 °F) in ice water:

```yaml
  - platform: dallas_temp
    one_wire_id: bus_water
    name: "Water Evacuation Line Temperature"
    update_interval: 60s
    filters:
      - offset: -0.8
```

If the probe reads below zero in ice water, use a positive offset. For example, a reading of -2.7 °C (27.1 °F) needs `offset: 2.7`. The offset is always in °C.

This corrects the reading at 0 °C (32 °F), which matters most here. The error may be different at other temperatures, so also compare the probe with a good thermometer at room temperature. Replacing a bad probe is better than correcting it.

## Test results

### First set: inaccurate

Three probes in an ice bath, one reading per minute for 10 minutes. Two separate thermometers showed the water between 0 and 1 °C (32 and 33.8 °F). The readings settled after 6 to 8 minutes.

| Probe | Reading in ice water | Correction needed |
|---|---|---|
| 1 | -3.0 °C (26.6 °F) | +3.0 °C (+5.4 °F) |
| 2 | -2.4 °C (27.7 °F) | +2.4 °C (+4.3 °F) |
| 3 | -2.7 °C (27.1 °F) | +2.7 °C (+4.9 °F) |

The average error was 2.7 °C (4.9 °F), about five times the ±0.5 °C (±0.9 °F) allowed for a genuine sensor. At room temperature, the probes also read about 3 °C (5 °F) too low, so the error was nearly constant. With the corrections, the three probes agreed with each other.

These probes were replaced.

### Second set: accurate, now in use

| Probes | Reading in ice water | Correction needed |
|---|---|---|
| Esooho, [Amazon B012C597T0](https://www.amazon.ca/dp/B012C597T0) | 0 to 0.1 °C (32 to 32.2 °F) for all probes | None |

This is the result for one purchase. Quality can change from one batch to the next, so test yours too.

## Where to buy

Authorized electronics distributors, such as DigiKey and Mouser, are the safest source of genuine sensors. Marketplaces are cheaper, but test everything.
