# ATmega328P Bare-Metal Programming

My journey learning bare-metal programming on the ATmega328P, working directly with registers and the datasheet instead of Arduino libraries.

## Goals

- Understand the ATmega328P peripherals at register level
- Write reusable drivers from scratch
- Build projects that combine multiple peripherals
- Document concepts and problems solved along the way

## Hardware and Tools

- **Microcontroller:** ATmega328P
- **Language:** C
- **IDE:** VS Code with PlatformIO
- **Toolchain:** avr-gcc and avr-libc (no Arduino framework)
- **Version control:** Git and GitHub

## Repository Structure

| Folder | Contents |
|---|---|
| `learning/` | One folder per concept |
| `projects/` | Applications combining several concepts |
| `common/` | Reusable drivers (`include/` and `src/`) |
| `docs/` | Setup notes, fuse notes and references |

## How to Build

1. Open a topic folder (for example `learning/led_blink`) in VS Code.
2. Click **Build** in the PlatformIO toolbar.
3. Connect the programmer or board and click **Upload**.

## Reference

- ATmega328P datasheet (Microchip)

## Author

**Kush Barot** ([@kushbarot](https://github.com/kushbarot))