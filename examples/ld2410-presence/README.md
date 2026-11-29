# LD2410 presence sensor

[Full tutorial on esp32.co.uk](https://esp32.co.uk/esp32-ld2410-mmwave-presence-sensor-with-home-assistant/?utm_source=github&utm_medium=referral&utm_campaign=esphome_projects)

## Hardware and wiring

Connect sensor TX to GPIO16 (RX), RX to GPIO17 (TX), and common GND. Power the specific module according to its datasheet and confirm 3.3 V UART levels.

## Installation

Copy [ld2410-presence.yaml](ld2410-presence.yaml) into your ESPHome configuration directory and configure secrets as described in the [main README](../../README.md). Review GPIO assignments before powering the device. Run ESPHome configuration validation and compilation before flashing.

Status: reference example, not independently compiled or hardware tested.
