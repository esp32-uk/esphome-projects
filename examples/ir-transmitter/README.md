# ESP32 infrared transmitter

[Full tutorial on esp32.co.uk](https://esp32.co.uk/esp32-ir-blaster-for-tv-ac-control-with-home-assistant-esphome-mqtt/?utm_source=github&utm_medium=referral&utm_campaign=esphome_projects)

## Hardware and wiring

GPIO26 drives a transistor-based IR LED circuit with a suitable current-limiting resistor. Do not drive a high-current IR LED directly from a GPIO. Example NEC code is illustrative; capture the actual appliance code before use.

## Installation

Copy [ir-transmitter.yaml](ir-transmitter.yaml) into your ESPHome configuration directory and configure secrets as described in the [main README](../../README.md). Review GPIO assignments before powering the device. Run ESPHome configuration validation and compilation before flashing.

Status: reference example, not independently compiled or hardware tested.
