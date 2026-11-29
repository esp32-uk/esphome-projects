# DS18B20 temperature monitor

[Full tutorial on esp32.co.uk](https://esp32.co.uk/esp32-ds18b20-with-home-assistant-esphome-mqtt-complete-2025-guide/?utm_source=github&utm_medium=referral&utm_campaign=esphome_projects)

## Hardware and wiring

Use a three-wire DS18B20 powered at 3.3 V, common GND, DQ on GPIO27 and a 4.7 kΩ pull-up from DQ to 3.3 V. Example assumes exactly one sensor on the bus.

## Installation

Copy [ds18b20-temperature.yaml](ds18b20-temperature.yaml) into your ESPHome configuration directory and configure secrets as described in the [main README](../../README.md). Review GPIO assignments before powering the device. Run ESPHome configuration validation and compilation before flashing.

Status: reference example, not independently compiled or hardware tested.
