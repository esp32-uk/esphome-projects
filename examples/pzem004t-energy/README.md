# PZEM-004T energy monitoring

[Full tutorial on esp32.co.uk](https://esp32.co.uk/esp32-pzem-004t-energy-monitor-esphome-mqtt/?utm_source=github&utm_medium=referral&utm_campaign=esphome_projects)

## Hardware and wiring

For PZEM-004T v3 Modbus only. UART TX GPIO17, RX GPIO16, common ground on the low-voltage interface. Verify isolation, interface supply and logic levels; use suitable level shifting if required. Mains terminals and CT wiring require a qualified installer, suitable enclosure and independent protection. Never work on live mains.

## Installation

Copy [pzem004t-energy.yaml](pzem004t-energy.yaml) into your ESPHome configuration directory and configure secrets as described in the [main README](../../README.md). Review GPIO assignments before powering the device. Run ESPHome configuration validation and compilation before flashing.

Status: reference example, not independently compiled or hardware tested.
