# Battery sensor with deep sleep

[Full tutorial on esp32.co.uk](https://esp32.co.uk/esp32-battery-powered-sensors-deep-sleep-low-power-design-guide/?utm_source=github&utm_medium=referral&utm_campaign=esphome_projects)

## Hardware and wiring

Use a low-quiescent-current ESP32 board and regulated supply. A USB dev board may consume substantial current in deep sleep. GPIO27 connects to a powered DS18B20 with 4.7 kΩ pull-up to 3.3 V. Device is unreachable during sleep; temporarily disable deep_sleep when updating.

## Installation

Copy [deep-sleep-temperature.yaml](deep-sleep-temperature.yaml) into your ESPHome configuration directory and configure secrets as described in the [main README](../../README.md). Review GPIO assignments before powering the device. Run ESPHome configuration validation and compilation before flashing.

Status: reference example, not independently compiled or hardware tested.
