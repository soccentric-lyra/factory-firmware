# factory-firmware

First application for a new NUCLEO-F767ZI board, used to provision it on the bench.

It runs in a bootloader slot and answers the [factory station](https://github.com/soccentric-lyra/factory-station) over the ST-LINK virtual COM port. The station uses it to read the board's identity, write its system information, calibration data and diagnostic map, and run a self-test.

## Features

- C on FreeRTOS, based on the same structure as `app-c-freertos`
- Writes `.sys`, `.cal` and `.diag` data, one 4 KB block each
- Checks the file header, checksums and chip ID before it touches flash, and reads the block back afterwards
- Refuses writes outside the three factory blocks, so the identity record stays intact
- Self-test of device ID, flash size, clock, RAM, CRC, flash read and option bytes
- Health check, watchdog and trial confirmation under the A/B bootloader
- Build fails above 128 KB of flash or 96 KB of RAM

## Status

The host tests of the factory command handler pass. A debug log recorded from a board is in the [overview](docs/overview.md); it shows version 0.1.0 starting on trial and confirming itself. The source is now at version 0.2.0. Writing factory data to a real board is not recorded.

The older raw command format is still enabled beside the FlatBuffers messages. A comment in `src/tasks/comms_task.c` keeps it until the hardware checklist has passed.

## Requirements

- A NUCLEO-F767ZI board that already runs the Lyra [bootloader](https://github.com/soccentric-lyra/bootloader)
- A Linux host with Docker (usable without `sudo`), GNU Make, Git and Python 3
- A checkout of `bootloader` next to this repository, for the signing and upload tools
- `pyserial` and `cryptography` for Python, used by those tools

## Quick start

```bash
git clone https://github.com/soccentric-lyra/bootloader.git
git clone https://github.com/soccentric-lyra/factory-firmware.git
python3 -m pip install -r bootloader/tools/requirements.txt
cd factory-firmware
make setup    # check Docker; installs it if it is missing
make build
make flash PORT=/dev/ttyACM0
```

Leave out `PORT` to let the tool find the board. The build writes `build/factory.elf`, `.bin`, `.hex` and `.map`, and the bootloader image `build/factory.img`. In normal use the factory station signs and installs this image.

## Usage

### Factory commands

| Command | Purpose |
|---|---|
| Info | Firmware name, version, build date and chip ID |
| Read | Read the factory data or the identity record |
| Write begin, data, end | Send one file in pieces; flash is written at the end |
| Diagnostic init | Write an empty diagnostic map |
| Self-test | Run the checks without writing flash |

The usual HWLINK commands (hello, status, LEDs, reset, enter bootloader) also work.

Factory data is in flash from `0x08105000` to `0x08107FFF`, after the identity record at `0x08104000`.

### Serial ports

| Port | Setting | Content |
|---|---|---|
| ST-LINK virtual COM port (USART3) | 115200 8N1 | Factory commands and HWLINK (binary) |
| PG14, Arduino pin D1 (USART6) | 115200 8N1 | Readable debug log; needs a USB serial adapter |

### Settings

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | found automatically | Serial port for `make flash` |
| `BOOTCTL` | `../bootloader/tools/bootctl.py` | Upload tool; the signing tool is taken from the same checkout |
| `SIGN_KEY` | development key | Key that signs the image |
| `SECURITY_COUNTER` | `3` | Anti-rollback value; must not be lower than that of the confirmed image on the board |
| `BUILD_TYPE` | `Release` | `Release` or `Debug` |
| `NATIVE` | `0` | `1` runs OpenOCD, GDB and the serial console on the host |

The development key is public. Use your own key for production.

## Commands

| Command | Purpose |
|---|---|
| `make build` | Build the firmware |
| `make rebuild` | Clean, then build |
| `make flash` | Build, sign, upload and activate |
| `make erase-all` | Erase the whole flash, bootloader included; asks first |
| `make reset` | Reset the board |
| `make probe` | Detect the ST-LINK and the chip |
| `make debug` | Build, load the ELF and open GDB at reset |
| `make serial` | Open the ST-LINK serial port |
| `make lint` | Run clang-tidy; `make lint-strict` fails on any finding |
| `make format` | Format the sources with the host clang-format |
| `make docs` | Build the Doxygen pages; `make docs-check` fails on warnings |
| `make size` | Show the firmware size |
| `make image` | Build the container image again |
| `make help` | List the main targets |

`make debug` writes the program without the bootloader's image records. Run `make flash` afterwards to return to a normal installation. On Windows with Docker Desktop, commands that need the ST-LINK over USB do not work in the container.

## Testing

```bash
make test          # needs a C compiler on the host
make docker-test   # the same in the container
```

The tests run the real command handler against a simulated flash. See [tests/README.md](tests/README.md). If `make docker-test` finds no host compiler in the container, run `make image`: other Lyra repositories use the same image name with fewer packages.

## Repository layout

| Path | Contents |
|---|---|
| `src/app/` | Entry point, faults, debug log and task reports |
| `src/protocol/` | HWLINK framing and factory command handler |
| `src/services/` | Factory flash storage, identity and CRC-32 |
| `src/tasks/` | Health, Comms, Button and LED tasks |
| `src/platform/` | Boot contract, hand-over, watchdog and confirmation |
| `src/bsp/` | Clock, cache and MPU, USART3 |
| `board/`, `ld/` | Pin map, FreeRTOS and HAL configuration, linker script |
| `protocol/` | HWLINK message schema |
| `tests/host/` | Command handler tests |
| `docker/`, `scripts/`, `ci/` | Build container, build scripts, release packaging |

## How it fits

![How factory-firmware fits in](docs/diagrams/system.drawio.svg)

It runs under `bootloader` and uses its signing and upload tools. `factory-station` talks to it over HWLINK, and `bootloader-gui` can build and flash it (not drawn).

## Documentation

- [Getting started](docs/getting-started.md)
- [Overview](docs/overview.md)
- [HWLINK schema](protocol/README.md)
- [Build container](docker/README.md)
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
