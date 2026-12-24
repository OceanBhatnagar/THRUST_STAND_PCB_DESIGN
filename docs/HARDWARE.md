# Hardware Reference & Schematic Analysis

Technical reference derived directly from [Schematics.pdf](../Schematics.pdf) (`Sheet1.SchDoc`, dated `5-25-2025`), [BLOCK DIAGRAM.pdf](../BLOCK%20DIAGRAM.pdf), [PCB LAYOUT.png](../PCB%20LAYOUT.png), and [PCB 3D VIEW.png](../PCB%203D%20VIEW.png).

---

## 1. Complete ESP32-DEVKITC-32E Pin Mapping

### Left Header (`J2`)

| Header Pin | ESP32 Pin | Schematic Net | Connected Subsystem | Function |
| :--- | :--- | :--- | :--- | :--- |
| `J2_1` | `3V3` | `3V3` | Buck Converter & Sensors | 3.3 V power rail |
| `J2_2` – `J2_4` | `EN`, `SENSOR_VP`, `SENSOR_VN` | — | Unconnected | — |
| `J2_5` | `IO34` | `ESP32_ADC` | Voltage Divider (`R1`, `R2`) | Battery voltage sense (ADC1_CH6) |
| `J2_6` | `IO35` | — | Unconnected | — |
| `J2_7` | `IO32` | `HX711_DT` | HX711 (`SEN-13879` pin 8) | Load cell data (`DAT`) |
| `J2_8` | `IO33` | `HX711_CLK` | HX711 (`SEN-13879` pin 7) | Load cell clock (`CLK`) |
| `J2_9` | `IO25` | `TEMP_CS` | Temperature Sensor (`09-65-2058` pin 4) | MAX6675 chip select (`CS`) |
| `J2_10` | `IO26` | `RPM` | RPM Sensor (`B3B-XH-A(LF)(SN)` pin 3) | TCRT5000 pulse input |
| `J2_11` | `IO27` | `CURRENT` | Current Sensor (`B3B-XH-A(LF)(SN)` pin 3) | ACS758LCB-100U analog output |
| `J2_12` | `IO14` | `ESP32_MOSI2` | Temperature Sensor (`09-65-2058` pin 3) | Secondary SPI `MOSI2` |
| `J2_13` | `IO12` | `ESP32_MISO2` | Temperature Sensor (`09-65-2058` pin 5) | Secondary SPI `MISO2` |
| `J2_14` | `GND` | `ESP32_GND` | Common Logic Ground | Ground reference |
| `J2_15` | `IO13` | `OLED_OC` | OLED Display (`OLED` pin 3) | OLED Data/Command (`O/C`) |
| `J2_16` – `J2_19` | `SD2`, `SD3`, `CMD`, `EXT_5V` | — | Unconnected | — |

### Right Header (`J3`)

| Header Pin | ESP32 Pin | Schematic Net | Connected Subsystem | Function |
| :--- | :--- | :--- | :--- | :--- |
| `J3_1` | `GND` | `ESP32_GND` | Common Logic Ground | Ground reference |
| `J3_2` | `IO23` | `ESP32_MOSI1` | SD Card (`pin 5`) & OLED (`pin 5`) | Primary SPI `MOSI` (`DATA` / `CMD/SI`) |
| `J3_3` | `IO22` | `OLED_CS` | OLED Display (`OLED` pin 1) | OLED chip select (`CS`) |
| `J3_4` – `J3_6` | `TXD0`, `RXD0`, `IO21` | — | Unconnected | — |
| `J3_7` | `GND` | `ESP32_GND` | Common Logic Ground | Ground reference |
| `J3_8` | `IO19` | `ESP32_MISO1` | SD Card (`pin 4`) & OLED (`pin 4`) | Primary SPI `MISO` (`D0/SO`) / OLED `CLK` net |
| `J3_9` | `IO18` | `SD_CARD_CLK` | SD Card (`pin 3`) | Primary SPI clock (`CLK`) |
| `J3_10` | `IO5` | `SD_CARD_CS` | SD Card (`pin 6`) | MicroSD chip select (`D3/CS`) |
| `J3_11` | `IO17` | — | Unconnected | — |
| `J3_12` | `IO16` | `OLED_RST` | OLED Display (`OLED` pin 2) | OLED reset (`RST`) |
| `J3_13` – `J3_14` | `IO4`, `IO0` | — | Unconnected | — |
| `J3_15` | `IO2` | `ESC_SGN` | ESC Connector (`22-27-2021` pin 1) | PWM throttle signal |
| `J3_16` – `J3_19` | `IO15`, `SD1`, `SD0`, `CLK` | — | Unconnected | — |

---

## 2. Bill of Materials & Connector Interfaces

| Designator | Part / Footprint | Subsystem | Pinout / Value |
| :--- | :--- | :--- | :--- |
| `ESP32` | `ESP32-DEVKITC-32E` | Main Controller | Dual-row 38-pin dev board (`J2`, `J3`) |
| `B1` | `LM2596SX-ADJ/NOPB` | Buck Regulator | `+VIN` (`1`), `OUT` (`2`), `GND` (`3`, `6`), `FB` (`4`), `ON/OFF` (`5`) |
| `L1` | Inductor | Buck Output Filter | `33u` (33 µH) |
| `DS1` | `1N5824` | Buck Catch Diode | Schottky barrier rectifier |
| `C3` | Input Capacitor | Buck Input Filter | `680u` (680 µF) |
| `C4` | Output Capacitor | Buck Output Filter | `220u` (220 µF) |
| `R1`, `R2` | Resistors | Voltage Divider | `R1 = 20k` (20 kΩ), `R2 = 6.2k` (6.2 kΩ) |
| `HX711` | `SEN-13879` | Load Cell Amp | 24-bit ADC bridge interface (`E+`, `E-`, `A-`, `A+`, `DAT`, `CLK`) |
| `LOAD CELL` | `TMM-104-01-S-S` | Load Cell Header | 1=`E+`, 2=`E-`, 3=`A-`, 4=`A+` |
| `BATTERY CONNECTOR` | `1863720000` | Battery Input | `A1`=`BATTERY_VCC`, `A2`=`BATTERY_GND` |
| `TEMPERATURE SENSOR` | `09-65-2058` | MAX6675 Header | 1=`ESP32_GND`, 2=`3V3`, 3=`ESP32_MOSI2`, 4=`TEMP_CS`, 5=`ESP32_MISO2` |
| `RPM SENSOR` | `B3B-XH-A(LF)(SN)` | TCRT5000 Header | 1=`ESP32_GND`, 2=`3V3`, 3=`RPM` |
| `CURRENT SENSOR` | `B3B-XH-A(LF)(SN)` | ACS758LCB-100U | 1=`3V3`, 2=`ESP32_GND`, 3=`CURRENT` |
| `ESC` | `22-27-2021` | ESC PWM Header | 1=`ESC_SGN`, 2=`ESP32_GND2` |
| `OLED_DISPLAY` | `OLED` | SSD1306 SPI OLED | 1=`CS`, 2=`RST`, 3=`O/C`, 4=`CLK`, 5=`DATA`, 6=`VIN`, 7=`3.3VO`, 8=`GND` (+ `MH1`–`MH4`) |
| `SD_CARD` | `MICROSD_SPI_OR_SDIO_CARD` | Data Logging | 1=`3V`, 2=`GND`, 3=`CLK`, 4=`D0/SO`, 5=`CMD/SI`, 6=`D3/CS`, 7–9=`NC` |

---

## 3. Voltage Divider Calculation

From `Schematics.pdf`, the battery sense divider connects `BATTERY_VCC` through `R1 = 20k` to `ESP32_ADC` (`IO34`) and `R2 = 6.2k` to `ESP32_GND`:

$$V_{\text{ADC}} = V_{\text{batt}} \times \frac{R_2}{R_1 + R_2} = V_{\text{batt}} \times \frac{6.2\,\text{k}\Omega}{20\,\text{k}\Omega + 6.2\,\text{k}\Omega} \approx 0.23664 \times V_{\text{batt}}$$

$$V_{\text{batt, max}} \text{ (at } 3.3\,\text{V full-scale)} = 3.3\,\text{V} \times \frac{26.2}{6.2} \approx 13.945\,\text{V}$$

> [!NOTE]
> The ESP32 ADC (`IO34`) is non-linear near the top and bottom of its 0–3.3 V range; software calibration (or `esp_adc_cal` LUTs) is recommended when converting ADC counts back to pack voltage.

---

## 4. Schematic & Layout Review Notes (Pre-Fabrication Checklist)

Inspecting `Schematics.pdf` and `PCB LAYOUT.png` surfaces four hardware items to verify before sending Rev 1 to fabrication:

1. **Buck Converter Feedback Variant (`B1`)**: `Schematics.pdf` specifies `LM2596SX-ADJ/NOPB` with `FB` (pin 4) wired directly to `3V3`. The `-ADJ` suffix regulates `FB` to ~1.23 V and expects a resistor divider on `FB`; either swap the BOM part to the fixed `LM2596SX-3.3/NOPB` or add a feedback divider network for `-ADJ`.
2. **Ground Net Naming (`BATTERY_GND`, `ESP32_GND`, `ESP32_GND2`)**: These three nets are drawn separately in `Schematics.pdf` (`BATTERY_GND` on `1863720000`/`C3`/`B1` `ON/OFF`, `ESP32_GND2` on `B1` `GND`/`DS1`/`C4`/`ESC`, and `ESP32_GND` on `ESP32` and sensors). Confirm they are bridged via a star/net-tie or unified ground copper pour before Gerber export.
3. **OLED SPI Clock Net (`OLED_DISPLAY` pin 4)**: In `Schematics.pdf`, `OLED` pin 4 (`CLK`) is connected to `ESP32_MISO1` (`IO19`), whereas `SD_CARD` pin 3 (`CLK`) is connected to `SD_CARD_CLK` (`IO18`). If both share hardware VSPI, `OLED` `CLK` should connect to `IO18` (`SD_CARD_CLK`), or `OLED` must be driven over bit-banged/separate SPI.
4. **HX711 Placement on PCB Layout**: `HX711` (`SEN-13879`) appears in `Schematics.pdf` between `LOAD CELL` (`TMM-104-01-S-S`) and `ESP32` (`IO32`/`IO33`), while `PCB LAYOUT.png` and `PCB 3D VIEW.png` show the `LOAD CELL` 4-pin header without an on-board `HX711` footprint. Ensure the `HX711` module footprint is placed and routed on the PCB if integrating it on-board.
