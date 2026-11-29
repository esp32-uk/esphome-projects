# ESPHome projects for Home Assistant

Practical ESP32 configuration examples from [esp32.co.uk](https://esp32.co.uk/?utm_source=github&utm_medium=referral&utm_campaign=esphome_projects). Each example is a starting point you can adapt to your own hardware.

## Getting started

1. Install [ESPHome Device Builder](https://esphome.io/).
2. Copy one project YAML into your ESPHome configuration directory. Each is a standalone node, not a package to merge with other examples.
3. Copy `secrets.example.yaml` to `secrets.yaml` if you do not already have one, and set your Wi-Fi credentials, unique 32-byte base64 API encryption key and OTA password. Generate an encryption key with `openssl rand -base64 32`. Use a different key per device in production.
4. Check the board type, pin assignments and voltage levels. Run `esphome config <project.yaml>`, then `esphome compile <project.yaml>` before flashing over USB.
5. Add the node to Home Assistant through the ESPHome integration.

These examples target a classic ESP32-WROOM-32 development board (esp32dev) with ESP-IDF unless noted. They are documentation-based examples, not hardware-tested or build-verified releases. Never connect 5 V logic directly to ESP32 GPIOs.

## Projects

See the [examples directory](examples/) for configurations and wiring notes. The detailed tutorials cover hardware selection, troubleshooting and deployment.

## Contributions

Issues and corrections are welcome. Include your exact board, ESPHome version, relevant logs and a minimal reproduction. Do not upload passwords, API keys or private network details.

For mains-powered or moving equipment, do not rely on ESPHome as a safety system. Use appropriately rated hardware, independent protection and qualified installation.
