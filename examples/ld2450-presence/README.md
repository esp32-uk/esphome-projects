# LD2450 multi-target presence sensor

[Full tutorial on esp32.co.uk](https://esp32.co.uk/esp32-ld2450-multi-target-presence-sensor-with-home-assistant/?utm_source=github&utm_medium=referral&utm_campaign=esphome_projects)

## Hardware and wiring

Connect TX to GPIO16, RX to GPIO17, and common GND. Confirm module supply and UART logic levels.

## Installation

Copy [ld2450-presence.yaml](ld2450-presence.yaml) into your ESPHome configuration directory and configure secrets as described in the [main README](../../README.md). Review GPIO assignments before powering the device. Run ESPHome configuration validation and compilation before flashing.

Status: reference example, not independently compiled or hardware tested.
