# ESP32 Bluetooth proxy

[Full tutorial on esp32.co.uk](https://esp32.co.uk/esp32-bluetooth-proxy-for-home-assistant-full-2025-guide-esphome-method/?utm_source=github&utm_medium=referral&utm_campaign=esphome_projects)

## Hardware and wiring

Classic ESP32 with USB power. Place it near BLE devices; Wi-Fi and BLE share the radio.

## Installation

Copy [bluetooth-proxy.yaml](bluetooth-proxy.yaml) into your ESPHome configuration directory and configure secrets as described in the [main README](../../README.md). Review GPIO assignments before powering the device. Run ESPHome configuration validation and compilation before flashing.

Status: reference example, not independently compiled or hardware tested.
