# I2C Temperature Display

Reads a temperature sensor over I2C and shows it on a two-digit 7-segment display, using an STM32 Nucleo-G031K8. A button switches between Celsius and Fahrenheit.

This was a two-person lab for my Digital Design Lab class. I wrote the firmware and drew the schematic, and my partner built the circuit.

![Schematic](docs/schematic.png)

## Features

- I2C driver written in C from the reference manual, no HAL
- Timeouts and NACK handling, so a stuck bus can't freeze the program
- Sensor and I/O expander share one 100 kHz bus
- Debounced button
- Display updates about twice a second

## Parts

- STM32 Nucleo-G031K8
- TC74 temperature sensor
- MCP23017 I/O expander
- HDSP-523A 7-segment display
