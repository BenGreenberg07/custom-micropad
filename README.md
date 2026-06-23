# 9Pad — Custom 9-Key Mechanical Macropad

A fully custom, hand-designed 9-key mechanical macropad — from schematic and PCB layout to a 3D-printed enclosure and configurable keyboard firmware. Built for [Hack Club's Blueprint](https://blueprint.hackclub.com/) program.

<p align="left">
  <img alt="Microcontroller" src="https://img.shields.io/badge/MCU-Seeed%20XIAO%20RP2040-7B2FF2">
  <img alt="Firmware" src="https://img.shields.io/badge/Firmware-KMK%20(CircuitPython)-3776AB?logo=python&logoColor=white">
  <img alt="PCB" src="https://img.shields.io/badge/PCB-KiCad-314CB6">
  <img alt="Switches" src="https://img.shields.io/badge/Switches-Cherry%20MX%20x9-E2231A">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-green">
</p>

---

## Overview

The 9Pad is a 3×3 grid of mechanical key switches that act as programmable shortcuts — perfect for media controls, app launchers, text macros, or anything you can map to a key. The whole device was designed from scratch: the circuit, the PCB, the case, and the firmware.

| | |
|---|---|
| **Layout** | 3 × 3 (9 keys) |
| **Switches** | Cherry MX compatible |
| **Controller** | Seeed Studio XIAO RP2040 |
| **Lighting** | SK6812 MINI addressable RGB |
| **Firmware** | [KMK](https://github.com/KMKfw/kmk_firmware) (CircuitPython) |
| **PCB** | Custom 2-layer board, designed in KiCad |
| **Enclosure** | 3D-printed (STEP model included) |
| **Connection** | USB-C (HID keyboard — plug & play, no drivers) |

## Features

- ⌨️ **9 fully programmable keys** — remap any key to letters, shortcuts, media keys, or multi-step macros.
- 🌈 **Addressable RGB** — onboard SK6812 LED driven directly from firmware.
- 🔌 **Plug & play** — registers as a standard USB HID keyboard on any OS, no drivers needed.
- 🛠️ **Editable on the fly** — firmware lives as a single `main.py`; edit it on the mounted drive and the pad reloads instantly.
- 🧩 **Fully open hardware** — schematic, PCB, fabrication files, and CAD all included.

## Repository Structure

```
9Pad/
├── CAD/                 # 3D enclosure model
│   └── 9Pad.step
├── FIRMWARE/            # KMK keyboard firmware
│   └── main.py
└── PCB/                 # KiCad project
    ├── PCBMacropad.kicad_sch     # Schematic
    ├── PCBMacropad.kicad_pcb     # Board layout
    └── production/               # Gerbers, BOM, pick-and-place
```

## Bill of Materials

| Component | Qty | Part |
|-----------|-----|------|
| Microcontroller | 1 | Seeed Studio XIAO RP2040 (DIP) |
| Key switches | 9 | Cherry MX compatible |
| RGB LED | 1 | SK6812 MINI (PLCC4 3.5 mm) |
| Keycaps | 9 | 1u Cherry-profile |
| PCB | 1 | Custom 2-layer (Gerbers in `PCB/production/`) |
| Enclosure | 1 | 3D-printed from `CAD/9Pad.step` |

## Firmware

The pad runs [KMK](https://github.com/KMKfw/kmk_firmware), a CircuitPython-based keyboard framework. The default layout maps the keys to a mix of letters, a shortcut, a text macro, and media controls:

```python
keyboard.keymap = [
    [
        KC.A,  KC.B,  KC.C,
        KC.LWIN(KC.D),        # Win + D  → show desktop
        KC.MACRO("Hello!"),   # types "Hello!"
        KC.MUTE,
        KC.VOLU, KC.VOLD,
    ]
]
```

### Flashing

1. Install [CircuitPython](https://circuitpython.org/board/seeeduino_xiao_rp2040/) on the XIAO RP2040.
2. Copy the [KMK library](https://github.com/KMKfw/kmk_firmware) onto the `CIRCUITPY` drive.
3. Copy `FIRMWARE/main.py` to the root of the drive.
4. Edit the `keymap` to taste — saving reloads the firmware automatically.

## Manufacturing the PCB

The `PCB/production/` folder contains everything a fab house needs:

- **Gerbers** — `PCBBMacropad.zip`
- **Bill of materials** — `PCBBMacropad_bom.csv`
- **Pick-and-place** — `PCBBMacropad_positions.csv`

Upload the Gerber zip to JLCPCB / PCBWay (or your fab of choice) and order the 2-layer board.

## License

Released under the MIT License — feel free to build your own, remix the design, or use it as a starting point for your own macropad.
