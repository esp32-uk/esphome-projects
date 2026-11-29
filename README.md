# ESPHome projects

ESP32 configurations for Home Assistant. Most of these projects need little more than a development board, a sensor and a few wires. The tricky part is often choosing the right GPIOs, getting the sensor to communicate and making the data useful in Home Assistant.

The full tutorials are on [esp32.co.uk](https://esp32.co.uk/?utm_source=github&utm_medium=referral&utm_campaign=esphome_projects).

## Projects

| Project | Configuration |
| --- | --- |
| Bluetooth proxy | [YAML and wiring notes](examples/bluetooth-proxy/) |
| LD2410 presence sensor | [YAML and wiring notes](examples/ld2410-presence/) |
| LD2450 multi-target sensor | [YAML and wiring notes](examples/ld2450-presence/) |
| DS18B20 temperature sensor | [YAML and wiring notes](examples/ds18b20-temperature/) |
| PZEM-004T energy monitor | [YAML and wiring notes](examples/pzem004t-energy/) |
| Infrared transmitter | [YAML and wiring notes](examples/ir-transmitter/) |
| Deep-sleep temperature sensor | [YAML and wiring notes](examples/deep-sleep-temperature/) |

## Getting started

Copy the YAML file you want to use into your ESPHome configuration directory. These are separate device configurations, not files to merge into one node.

If you don't already have a `secrets.yaml`, copy [secrets.example.yaml](secrets.example.yaml) and enter your Wi-Fi details, OTA password and API encryption key. Generate a unique key for each device with `openssl rand -base64 32`.

The examples use a classic ESP32-WROOM-32 development board (`esp32dev`) with ESP-IDF. Check the pin assignments against your board and remember that ESP32 GPIOs are not 5 V tolerant.

Run `esphome config <project.yaml>` and `esphome compile <project.yaml>` before flashing. These are reference configurations; they have not yet been independently compiled or tested on hardware. For the energy meter, follow the wiring and electrical safety notes in its README.

## More tutorials

- [ESPHome guides](docs/esphome-guides.md)
- [All esp32.co.uk guides](docs/website-catalog.md)
- [ESP32 pinouts](https://github.com/esp32-uk/esp32-pinouts)
- [Home Assistant projects](https://github.com/esp32-uk/home-assistant-projects)
- [Sensors and peripheral boards](https://github.com/esp32-uk/electronics-peripherals)

If something doesn't work, open an issue with the board, ESPHome version and relevant logs (without passwords or keys).
