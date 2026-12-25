# Test your DS18B20 probes

> **Many DS18B20 sensors sold online are counterfeit, especially the waterproof ones in a metal tube. Some are not accurate. Test yours before you install them.**

The first three probes bought for this project all read 2.4 to 3.0 °C too low. That is enough to raise false freeze alarms, or to hide a real difference between two probes. See the [test results](#test-results).

A genuine DS18B20 is specified to ±0.5 °C between -10 °C and +85 °C, and ±2 °C over its full range. Below -10 °C, even a genuine sensor can be less accurate.

Chris Petrich's [counterfeit DS18B20 project](https://github.com/cpetrich/counterfeit_DS18B20) explains how to recognize copies. A copy can still be accurate, so the test below matters more than the label.

## Ice water test

Test the probes before you seal them in the pipe or the coupling.

1. Fill an insulated cup with crushed ice.
2. Add just enough cold water to fill the gaps. There should be ice all the way to the bottom.
3. Put in all the probes, without touching the sides or the bottom.
4. Stir, then wait about 10 minutes, until the readings are stable.
5. Write down the reading of each probe. The correct value is **0 °C**.

| Reading | What to do |
|---|---|
| -0.5 to +0.5 °C | Good |
| Up to about 1 °C off | Usable with a correction |
| More than that | Replace it |

These limits are a suggestion. Choose the ones that suit your use.

## Correct a small error

Add an `offset` in `firmware/packages/temperatures.yaml`. If a probe reads 0.8 °C in ice water:

```yaml
  - platform: dallas_temp
    one_wire_id: bus_water
    name: "Water Evacuation Line Temperature"
    update_interval: 60s
    filters:
      - offset: -0.8
```

If the probe reads below zero in ice water, use a positive offset. For example, a reading of -2.7 °C needs `offset: 2.7`.

This corrects the reading at 0 °C, which matters most here. The error may be different at other temperatures, so also compare the probe with a good thermometer at room temperature. Replacing a bad probe is better than correcting it.

## Test results

### First set: inaccurate

Three probes in an ice bath, one reading per minute for 10 minutes. Two separate thermometers showed the water between 0 and 1 °C. The readings settled after 6 to 8 minutes.

| Probe | Reading in ice water | Correction needed |
|---|---|---|
| 1 | -3.0 °C | +3.0 °C |
| 2 | -2.4 °C | +2.4 °C |
| 3 | -2.7 °C | +2.7 °C |

The average error was 2.7 °C, about five times the ±0.5 °C allowed for a genuine sensor. At room temperature, the probes also read about 3 °C too low, so the error was nearly constant. With the corrections, the three probes agreed with each other.

These probes were replaced.

### Second set: accurate, now in use

| Probes | Reading in ice water | Correction needed |
|---|---|---|
| Esooho, [Amazon B012C597T0](https://www.amazon.ca/dp/B012C597T0) | 0 to 0.1 °C for all probes | None |

This is the result for one purchase. Quality can change from one batch to the next, so test yours too.

## Where to buy

Authorized electronics distributors, such as DigiKey and Mouser, are the safest source of genuine sensors. Marketplaces are cheaper, but test everything.
