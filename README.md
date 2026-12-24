<div align="center">

# Thrust Stand PCB Design

**ESP32-based propulsion test stand carrier PCB for thrust, optical RPM, current, pack voltage, temperature sensing, OLED telemetry, and microSD logging.**

![ESP32](https://img.shields.io/badge/MCU-ESP32--DEVKITC--32E-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Altium](https://img.shields.io/badge/ECAD-Altium%20Designer-A5915F?style=for-the-badge&logo=altiumdesigner&logoColor=white)
![Sensors](https://img.shields.io/badge/Sensors-HX711%20%7C%20MAX6675%20%7C%20ACS758%20%7C%20TCRT5000-0F766E?style=for-the-badge)
![Storage](https://img.shields.io/badge/Display%20%26%20Log-SSD1306%20%7C%20MicroSD-1D4ED8?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)

[Overview](#overview) •
[PCB Views](#pcb-views) •
[Architecture](#system-architecture) •
[Pinout & Interfaces](#hardware-pinout--interfaces) •
[Repository Structure](#repository-structure) •
[Usage & Inspection](#usage--design-inspection) •
[Hardware Reference](docs/HARDWARE.md)

</div>

---

## Overview

This repository contains the Altium Designer hardware documentation—**system block diagram, complete schematic (`Sheet1.SchDoc`), 2D PCB layout, and 3D render**—for an **ESP32-DEVKITC-32E** thrust stand controller board designed to instrument brushless motor and propeller bench tests.

The carrier board integrates power regulation from a battery pack down to `3.3 V`, signal conditioning and headers for five propulsion sensors, an ESC PWM output header, a local SPI OLED display, and a microSD card slot for offline test logging.

### At-a-Glance Specifications

| Parameter | Specification (from `Schematics.pdf`) |
| :--- | :--- |
| **Microcontroller** | `ESP32-DEVKITC-32E` (`38-pin` dual-row header `J2` / `J3`) |
| **Power Regulation** | `LM2596SX-ADJ/NOPB` buck converter (`L1 = 33 µH`, `DS1 = 1N5824`, `C3 = 680 µF`, `C4 = 220 µF`) → `3V3` rail |
| **Battery Input** | `1863720000` 2-pin connector (`BATTERY_VCC`, `BATTERY_GND`) |
| **Voltage Sensing** | Resistive divider `R1 = 20 kΩ`, `R2 = 6.2 kΩ` → `IO34` (`~13.95 V` max at `3.3 V` ADC full-scale) |
| **Thrust Sensing** | `LOAD CELL` (`TMM-104-01-S-S`) → `HX711` (`SEN-13879`) → `IO32` (`DAT`), `IO33` (`CLK`) |
| **Current Sensing** | `ACS758LCB-100U` (`B3B-XH-A(LF)(SN)` 3-pin header) → `IO27` |
| **RPM Sensing** | `TCRT5000` optical sensor (`B3B-XH-A(LF)(SN)` 3-pin header) → `IO26` |
| **Temperature Sensing** | `MAX6675` thermocouple interface (`09-65-2058` 5-pin Molex) → `IO14`, `IO12`, `IO25` |
| **ESC Control** | `22-27-2021` 2-pin Molex header (`ESC_SGN` on `IO2`, `ESP32_GND2`) |
| **Display & Logging** | `SSD1306` SPI OLED (`IO22`, `IO16`, `IO13`, `IO23`, `IO19`) & `MicroSD` (`IO18`, `IO19`, `IO23`, `IO5`) |

---

## PCB Views

<div align="center">
  <img src="PCB%203D%20VIEW.png" alt="Thrust Stand PCB 3D Render" width="48%" />
  <img src="PCB%20LAYOUT.png" alt="Thrust Stand PCB 2D Layout" width="48%" />
  <br />
  <sub>Left: 3D board visualization (<code>PCB 3D VIEW.png</code>) &nbsp;|&nbsp; Right: Copper & silkscreen routing layout (<code>PCB LAYOUT.png</code>)</sub>
</div>

---

## System Architecture

```mermaid
flowchart LR
    BATT["Battery Pack (1863720000)"] --> BUCK["LM2596 Buck Stage (3V3 Rail)"]
    BATT --> VDIV["Voltage Divider (R1 20k / R2 6.2k)"]
    BATT --> ESC["ESC + Motor"]

    LC["Load Cell (TMM-104-01-S-S)"] --> HX["HX711 Amp (SEN-13879)"]
    HX -->|"DAT IO32 / CLK IO33"| ESP["ESP32-DEVKITC-32E"]
    VDIV -->|"ADC IO34"| ESP
    CURR["ACS758LCB-100U Current"] -->|"Analog IO27"| ESP
    RPM["TCRT5000 Optical RPM"] -->|"Pulse IO26"| ESP
    TEMP["MAX6675 Thermocouple"] -->|"SPI2 IO14 / IO12 / CS IO25"| ESP

    ESP -->|"PWM IO2"| ESC
    ESP -->|"SPI1 IO23 / IO19 / CS IO22 / RST IO16 / OC IO13"| OLED["OLED Display (SSD1306)"]
    ESP -->|"SPI1 CLK IO18 / MOSI IO23 / MISO IO19 / CS IO5"| SD["MicroSD Card Logging"]
```

---

## Hardware Pinout & Interfaces

All signal assignments below are extracted directly from [Schematics.pdf](Schematics.pdf):

| Subsystem | Connector / Part | ESP32 GPIO | Schematic Net(s) |
| :--- | :--- | :--- | :--- |
| **Load Cell Amplifier** | `HX711` (`SEN-13879`) + `TMM-104-01-S-S` | `IO32`, `IO33` | `HX711_DT`, `HX711_CLK` |
| **Battery Voltage Divider** | `R1` (`20k`), `R2` (`6.2k`) | `IO34` | `ESP32_ADC` |
| **Current Sensor** | `ACS758LCB` (`B3B-XH-A(LF)(SN)`) | `IO27` | `CURRENT` |
| **Optical RPM Sensor** | `TCRT5000` (`B3B-XH-A(LF)(SN)`) | `IO26` | `RPM` |
| **Temperature Sensor** | `MAX6675` (`09-65-2058`) | `IO14`, `IO12`, `IO25` | `ESP32_MOSI2`, `ESP32_MISO2`, `TEMP_CS` |
| **ESC PWM Output** | `ESC` (`22-27-2021`) | `IO2` | `ESC_SGN` |
| **OLED Display (SPI)** | `OLED_DISPLAY` (`SSD1306`) | `IO22`, `IO16`, `IO13`, `IO19`, `IO23` | `OLED_CS`, `OLED_RST`, `OLED_OC`, `ESP32_MISO1`, `ESP32_MOSI1` |
| **MicroSD Card** | `MICROSD_SPI_OR_SDIO_CARD` | `IO18`, `IO19`, `IO23`, `IO5` | `SD_CARD_CLK`, `ESP32_MISO1`, `ESP32_MOSI1`, `SD_CARD_CS` |

### Voltage Divider Scaling

$$V_{\text{ADC}} = V_{\text{batt}} \times \frac{6.2\,\text{k}\Omega}{20\,\text{k}\Omega + 6.2\,\text{k}\Omega} \approx 0.2366 \times V_{\text{batt}}$$

For the full header-by-header `J2`/`J3` pin table, BOM values, and pre-fabrication schematic/layout review notes, see [docs/HARDWARE.md](docs/HARDWARE.md).

---

## Repository Structure

```text
THRUST_STAND_PCB_DESIGN/
├── docs/
│   └── HARDWARE.md          # Complete J2/J3 pinout, BOM, divider math & design review notes
├── BLOCK DIAGRAM.pdf        # High-level system architecture block diagram
├── PCB 3D VIEW.png          # 3D rendered view of the carrier PCB
├── PCB LAYOUT.png           # 2D PCB copper routing & silkscreen layout
├── Schematics.pdf           # Altium Designer schematic export (Sheet1.SchDoc)
├── .gitignore               # Altium Designer, build artifact, and OS ignores
├── LICENSE                  # MIT License
└── README.md                # Project documentation
```

---

## Usage & Design Inspection

1. **Review Schematics & Architecture**
   - Open [Schematics.pdf](Schematics.pdf) to inspect all net connections, connector part numbers, and passive component values (`Sheet1.SchDoc`, Rev `5-25-2025`).
   - Open [BLOCK DIAGRAM.pdf](BLOCK%20DIAGRAM.pdf) for the motor-mount-to-PCB signal overview.
2. **Pre-Fabrication Hardware Checks**
   - Before exporting Gerbers from the native Altium project, review the four checklist items in [docs/HARDWARE.md](docs/HARDWARE.md#4-schematic--layout-review-notes-pre-fabrication-checklist) (specifically `LM2596SX-ADJ` feedback wiring, ground net bridging, OLED `CLK` net assignment, and `HX711` footprint placement).
3. **Firmware Bring-Up (ESP32-DEVKITC-32E)**
   - Note: This repository hosts the **hardware design documentation**; no firmware source files are currently included. When writing firmware (Arduino IDE / PlatformIO / ESP-IDF), configure peripherals against the exact GPIOs listed in [Hardware Pinout & Interfaces](#hardware-pinout--interfaces).

---

## Engineering Highlights & Roadmap

- **Integrated Propulsion Instrumentation**: Consolidates 5 physical & electrical measurements (thrust, RPM, voltage, current, temperature) plus ESC PWM actuation onto a single `ESP32-DEVKITC-32E` carrier.
- **Standardized Wire-to-Board Connectors**: Uses keyed Molex (`09-65-2058`, `22-27-2021`) and JST-XH (`B3B-XH-A(LF)(SN)`) headers for field-replaceable bench sensors.
- **Planned Enhancements**:
  - Publish native Altium Designer project files (`.PrjPcb`, `.SchDoc`, `.PcbDoc`) and Gerber/BOM manufacturing outputs.
  - Resolve the Rev 1 schematic review items (`LM2596` feedback / ground unification / OLED `CLK` routing / on-board `HX711` placement).
  - Add ESP32 firmware with CSV microSD logging, OLED telemetry pages, and calibrated ADC voltage curves.

---

<div align="center">

Designed by **Ocean Bhatnagar** • Licensed under the [MIT License](LICENSE)

</div>
