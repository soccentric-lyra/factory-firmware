# factory-firmware

## Overview

A FreeRTOS application in C that is the first application a fresh NUCLEO-F767ZI runs after the bootloader is flashed. It answers the factory station over the ST-LINK virtual COM port and writes system info, calibration data and the diagnostic map.

## How it fits

![How factory-firmware fits in](docs/diagrams/system.drawio.svg)

It runs under `bootloader` and uses its signing and upload tools. `factory-station` talks to it over HWLINK, and `bootloader-gui` can build and flash it (not drawn).

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
