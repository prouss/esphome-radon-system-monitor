# Home Assistant

Entity names below are examples. Replace them with yours.

## Graph

Put the temperatures and the radon level on the same page. Radon comes from two Airthings monitors, through the [Airthings integration](https://www.home-assistant.io/integrations/airthings/):

- View Radon (2989) in the basement
- View Plus (2960) in a second-floor bedroom

```yaml
type: vertical-stack
cards:
  - type: history-graph
    title: Radon system temperatures
    hours_to_show: 72
    entities:
      - entity: sensor.YOUR_outdoor_temperature
        name: Outdoor
      - entity: sensor.YOUR_radon_evacuation_air_temperature
        name: Radon air
      - entity: sensor.YOUR_water_evacuation_line_temperature
        name: Water line
  - type: history-graph
    title: Radon
    hours_to_show: 72
    entities:
      - entity: sensor.YOUR_basement_radon
        name: Basement
      - entity: sensor.YOUR_bedroom_radon
        name: Bedroom
```

## Freeze alert

```yaml
alias: Radon condensate line close to freezing
triggers:
  - trigger: numeric_state
    entity_id: sensor.YOUR_water_evacuation_line_temperature
    below: 3
    for: "00:30:00"
actions:
  - action: notify.YOUR_phone
    data:
      title: Radon system
      message: >
        The condensate line is at
        {{ states('sensor.YOUR_water_evacuation_line_temperature') }} °C.
```

Add a second alert for when a temperature becomes `unavailable`. Otherwise, a disconnected monitor looks the same as no problem.
