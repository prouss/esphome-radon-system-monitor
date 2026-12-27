# Radon measurements

> **With the fan on low speed, basement radon averages 73 Bq/m³ (2.0 pCi/L).** It was 229 (6.2) in the first test, and more than 300 (8.1) in the summer of 2026, before the fan was installed. This is an early result: see [the limits](#limits-of-this-comparison).

This page follows the radon level in the house, from the first laboratory test to today. The Canadian guideline is **200 Bq/m³ (5.4 pCi/L)**. Values in pCi/L are converted (1 pCi/L = 37 Bq/m³) and rounded.

## Timeline

| Date | Event |
|---|---|
| Dec 14, 2020 to Mar 14, 2021 | Laboratory test in the basement: **229 Bq/m³** (6.2 pCi/L) |
| Jun 8, 2021 | Airthings Corentium Home purchased |
| After the laboratory test, dates not recorded | Gaps sealed with foam, air exchanger set to run continuously: average **around 130 Bq/m³** (3.5 pCi/L) |
| Summer 2026 | Wall insulation partly removed to repair foundation cracks: average **above 300 Bq/m³** (8.1 pCi/L), peaks around 400 (11). Decision to install a radon system. |
| Aug 2, 2026 | Airthings View Plus purchased |
| Before the fan started, date not recorded | Cracks repaired and edge of the slab sealed with foam: still **above the guideline** |
| About Nov 7, 2026 | Radon fan started, on low speed. Corentium Home reset shortly after. |
| Nov 27, 2026 | Airthings View Radon purchased |

## First test: 229 Bq/m³ (6.2 pCi/L)

| | |
|---|---|
| Type | Alpha track detector, analyzed by a laboratory (AccuStar Labs) |
| Distributed by | Quebec Lung Association |
| Room | Basement office |
| Duration | 90 days, in winter |
| Result | **229 Bq/m³** (6.2 pCi/L) |
| Uncertainty | About ±15%, so between about 195 and 263 Bq/m³ (5.3 and 7.1 pCi/L) |

The result was above the guideline, and the laboratory recommended taking action.

Radon is often higher in winter, when the house is closed and heated. A winter test can therefore be higher than the yearly average.

## Before the fan: what lowered and raised the radon

### First measures: about 130 Bq/m³ (3.5 pCi/L)

After the laboratory test, two changes brought the average down to around 130 Bq/m³ (3.5 pCi/L):

1. **Sealing the gaps.** The spaces around the drains in the basement floor were filled with insulating foam. Before that, the crushed stone under the slab was visible around them. Foam was also added around the pipes that pass through the foundation.
2. **Continuous ventilation.** The air exchanger was set to run all the time. This is not ideal, but it was an easy way to lower the radon a little.

The effect of each change was not measured separately.

### Summer 2026: more than 300 Bq/m³ (8.1 pCi/L)

Part of the insulation on the foundation walls was removed to repair cracks. In this house, the slab was poured after the walls were insulated with styrofoam, so the styrofoam also fills the space between the wall and the edge of the slab. Removing it exposed the 19 mm (3/4") clean crushed stone under the slab.

The average rose to more than 300 Bq/m³ (8.1 pCi/L), with peaks around 400 (11). That is when the decision was made to install a radon evacuation system.

### Repairs: still above the guideline

Before the fan was started:

- The larger cracks were filled with epoxy, and the smaller ones with urethane.
- The opening between the walls and the slab was closed with insulating foam, as a temporary solution. The wall insulation has not been replaced yet.

The radon was still above the guideline after this, so sealing alone was not enough.

### With the fan

The radon is now under control, so the air exchanger no longer runs continuously. It is back in automatic mode.

## Monitors

| Monitor | Model | Purchased | Location | Home Assistant |
|---|---|---|---|---|
| Airthings Corentium Home | 224 / 244 | Jun 8, 2021 | Basement, same room as the first test | No, read on its screen |
| Airthings View Plus | 2960 | Aug 2, 2026 | Bedroom, second floor, since the fan started. Moved between the three floors before that. | Yes |
| Airthings View Radon | 2989 | Nov 27, 2026 | Basement, beside the Corentium Home | Yes |

Airthings gives a typical accuracy of about 10% after 7 days and 5% after 2 months, at 200 Bq/m³ (5.4 pCi/L). The first days of a new monitor are not reliable.

## Results

Use averages over the longest period available. Compare the same room, and if possible the same season.

### Basement

| Period | Fan | Monitor | Average, Bq/m³ (pCi/L) |
|---|---|---|---|
| Dec 2020 to Mar 2021, 90 days | None | Laboratory test | **229** (6.2) |
| After sealing and continuous ventilation, dates not recorded | None | Corentium Home | around 130 (3.5) |
| Summer 2026, wall insulation partly removed | None | Corentium Home | **above 300** (8.1), peaks around 400 (11) |
| After the repairs, before the fan | None | Corentium Home | above 200 (5.4), exact value not recorded |
| From about Nov 7 to Dec 26, 2026, about 7 weeks | Low | Corentium Home, long term | **73** (2.0) |
| 7 days before Dec 26, 2026 | Low | Corentium Home, 7 days | 71 (1.9) |
| 1 day before Dec 26, 2026 | Low | Corentium Home, 1 day | 63 (1.7) |
| Nov 29 to Dec 26, 2026, about 4 weeks | Low | View Radon | **40** (1.1) |
| 7 days before Dec 26, 2026 | Low | View Radon | 34 (0.9) |

![Corentium Home: long-term average 73 Bq/m³ (2.0 pCi/L), 7-day average 71 (1.9)](images/corentium-home-2026-12-26.jpg)

The Corentium Home was reset after the fan started, so its long-term average contains only values with the fan on. The 7-day average is close to it, so the level looks stable.

All the Corentium Home values come from the same monitor in the same room, so they can be compared with each other. The drop to 73 Bq/m³ (2.0 pCi/L) came after the slab edge was sealed again, and the level stays low with the air exchanger back in automatic mode. This suggests that the fan explains most of it.

**The two basement monitors do not agree.** They are side by side, but over the same 7 days the View Radon shows 34 Bq/m³ (0.9 pCi/L) and the Corentium Home shows 71 (1.9), about twice as much. The cause is not known, and neither monitor has been checked against a reference. Both are well below the guideline.

### Other floors

| Period | Fan | Floor | Monitor | Average, Bq/m³ (pCi/L) |
|---|---|---|---|---|
| Nov 7 to Dec 26, 2026, about 7 weeks | Low | Second floor, bedroom | View Plus | **9** (0.2) |

The View Plus and View Radon averages come from the charts of the Airthings web dashboard, read on Dec 26, 2026. The long-term averages use one value every 4 hours. Some View Plus data is missing, mostly between Nov 19 and Nov 27.

## Limits of this comparison

- **Different methods:** a laboratory detector for the first test, a digital monitor for all the later values.
- **Different periods:** a full winter (229 Bq/m³, or 6.2 pCi/L), a summer (above 300, or 8.1), then the end of autumn and the start of winter (73, or 2.0).
- **Approximate values:** the 130 and 300 Bq/m³ (3.5 and 8.1 pCi/L) averages are rounded, and their exact dates were not recorded.
- **Monitors that disagree:** 73 Bq/m³ (2.0 pCi/L) comes from the Corentium Home. The View Radon beside it shows a lower level.
- **Short period:** about 7 weeks. At least 3 months, in winter, would be better.
- **The house changed:** gaps and cracks were sealed, the ventilation was changed and wall insulation was removed between the first test and the fan. The average just before the fan started was above the guideline, but its exact value was not recorded, so the effect of the fan alone cannot be calculated.

Even with these limits, 73 Bq/m³ (2.0 pCi/L) is well below every earlier average, including the 130 Bq/m³ (3.5 pCi/L) reached without a fan.

## Next steps

- [ ] Find out why the Corentium Home and the View Radon, side by side, do not agree
- [ ] Replace the wall insulation and the temporary foam at the edge of the slab, then measure again
- [ ] Read the averages again in February 2027, after 3 months with the fan
- [ ] Repeat the 90-day laboratory test in the same room, with the fan on. It is the most direct comparison.

## Advice for your own project

- **Write down the averages before you start the fan or reset a monitor.** They cannot be recovered afterwards.
- **Look for openings to the soil,** such as gaps around drains and pipes, and along the edge of the slab.
- **Measure again after any work on the foundation.** Here, removing some insulation more than doubled the average.
- **Write down the date each time you move a monitor.**
- **Do not compare the basement with the upper floors.** Radon is usually higher in the lowest level.
