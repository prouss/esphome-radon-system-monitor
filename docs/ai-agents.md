# Using AI agents

If you have not tried an AI agent yet, a project like this one is a good place to start. You can describe your goal in plain words, ask for a diagram or a file, and correct the answer as you go.

The prompts below were given to the free version of Gemini in November 2026 to build the [version 1 prototype](../hardware/v1-prototype/README.md). Their spelling and grammar have been corrected. Try them, or change them to fit your own project, and see how an AI agent can help you.

## Prompts

### Start with one probe

> I would like to know how to wire a DS18B20 temperature sensor probe to an ESP32-S3. My goal is to add the outdoor temperature to my Home Assistant.

### Add more probes

> Now let's say that I want to connect more than one probe. I have a `TCA9548A IIC Expansion Module Development Board`, ASIN `B0C9JH3LGY` on Amazon.

**You do not need this module for DS18B20 probes.** The TCA9548A is for I2C devices, and the DS18B20 uses another protocol, 1-Wire. This project connects each probe to its own GPIO pin instead.

> I would like to have three probes: one for the outdoor temperature, one for the air temperature in my radon evacuation system, and one for the water evacuation line.

### Ask for a wiring diagram

> Could you generate a wiring diagram?

> The wiring diagram is not correct. The wires' colors change midway. Could you redo it?

> OK, it looks like this is too difficult for you. I suggest doing it in two parts. Part 1: the board diagram, showing where to connect the three data wires, the 5V and the ground. Part 2: a probe assembly diagram with the pull-up resistor.

> I would like to have an image of the ESP32 board that shows which pins are used.

> Now, please generate an image of the wiring of the probe assembly with the pull-up resistor.

### Flash and mount the board

> I would like the instructions for flashing the device.

> Now I would like to find a way to mount the board in a project box. What are your suggestions?

## What these prompts show

- **Start small.** The first prompt is about one probe. The others build on it.
- **Say what you want to achieve,** not only which parts you have.
- **Check the answers.** The first wiring diagram was wrong. Compare the wiring with the datasheets before you connect the power, and be extra careful with anything connected to 120 V.
- **Split a task that is too difficult.** Asking for two simple diagrams instead of one is a good way to continue.
