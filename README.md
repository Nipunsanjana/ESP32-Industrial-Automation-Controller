# ESP32-Based Industrial Automation Controller

**Nipun Sanjana · Hardware Rev. 1.0 · Embedded Systems / PCB Design / Industrial Automation**

A custom 24 V DC industrial-style control carrier designed in KiCad, accompanied by Arduino C++ reference firmware, a Ladder Diagram demonstration in OpenPLC, and an interactive browser-based SCADA/HMI prototype for a virtual conveyor and workstation.

![KiCad CAD render of the ESP32 Industrial Automation Controller](assets/pcb-render.jpg)

*Figure 1 — Updated KiCad 3D assembly visualization with detailed ESP32 and OLED models. CAD render only; the physical board has not been fabricated and tested.*

## Project overview

| Interface | Design specification |
|---|---|
| Controller | ESP-WROOM-32, 38-pin development board |
| Power | Nominal 24 V DC field supply; regulated 5 V rail |
| Digital inputs | 4 sinking channels, PC817 signal conditioning |
| Digital outputs | 3 low-side MOSFET commands |
| Relay outputs | 2 ULN2003A-driven relay channels |
| Analog input | Nominal 0–10 V signal target, divider and clamp network |
| Temperature | DS18B20-compatible 1-Wire port |
| Local display | 0.96-inch 128 × 64 I²C OLED |
| PCB tool | KiCad 8, two copper layers and GND plane |
| Web interface | Standalone, interactive SCADA/HMI simulation; hardware network integration planned |

## Engineering documentation

- [Engineering Design Report (PDF, 10 pages)](docs/ESP32_Industrial_Automation_Controller_Design_Report.pdf) — system architecture, circuit design rationale, front and back copper routing, firmware, ladder programming, SCADA/HMI simulation evidence and schematic.
- [Arduino reference firmware](firmware/IndustrialController/IndustrialController.ino)
- [Interactive SCADA/HMI prototype (HTML)](web/ESP32_Industrial_Control_Dashboard.html) — download and open locally in a browser.
- [PLC implementation and GPIO migration guide](docs/LADDER.md)
- [Electrical commissioning and design limits](docs/COMMISSIONING.md)
- [Host control-logic tests](tests/test_logic.cpp)

## PCB layout and copper layers

The copper-layer views are exported from the saved PCB geometry using consistent scale and orientation. Colours identify layers for presentation; they do not represent the physical board finish.

### Front copper — F.Cu

![Front copper routing](assets/Front_Copper.png)

### Back copper — B.Cu

![Back copper routing and ground plane](assets/Back_Copper.png)

## Hardware and firmware architecture

```mermaid
flowchart LR
    I[Field inputs: DI / AI / temperature] --> C[ESP32 process image]
    P[24 V DC and 5 V regulation] --> C
    C --> O[MOSFET and relay commands]
    C --> D[OLED and serial monitoring]
```

### GPIO assignment

| Signal | GPIO | Electrical convention |
|---|---|---|
| DI1 / DI2 / DI3 / DI4 | 34 / 35 / 32 / 33 | Active LOW at PC817 collectors |
| DO1 / DO2 / DO3 | 16 / 17 / 18 | Active HIGH |
| Relay K1 / K2 | 23 / 19 | Active HIGH |
| AI1 | 36 | ADC1; nominal voltage-divider factor 4 |
| Temperature | 4 | 1-Wire; verify probe wiring |
| OLED SDA / SCL | 21 / 22 | 3.3 V I²C; verify module pinout |

## PLC Ladder Logic demonstration

### About OpenPLC Editor

[OpenPLC Editor](https://autonomylogic.com/products/openplc) is a free, open-source programming environment for programmable logic controllers (PLCs). It supports industrial automation programming using IEC 61131-3 languages, including Ladder Diagram (LD), Structured Text (ST) and Function Block Diagram (FBD). Its built-in simulator and debugger enable engineers to develop, observe and test control logic before deploying it to physical hardware.

**Official resources**

- [Download OpenPLC Editor — Windows, macOS or Linux](https://autonomylogic.com/products/openplc)
- [OpenPLC Editor documentation](https://edge.autonomylogic.com/docs/openplc-editor/installation/)
- [OpenPLC Editor source code on GitHub](https://github.com/Autonomy-Logic/openplc-editor)

### Project-specific control strategy

OpenPLC Editor was used in this project to develop and simulate the PLC control strategy independently of the ESP32 hardware. The demonstration provides a foundation for future PLC runtime deployment and verified GPIO mapping.

The OpenPLC Simulator demonstration implements conveyor/workstation selection, run-enable status, a 2-second TON delay, and an inhibit alarm. It exercises four simulated Boolean inputs and five commanded outputs.

![Five-rung Ladder Diagram authored in OpenPLC Editor](assets/ladder-program.png)

*Figure 2 — Observed user-created Ladder Diagram.*

[View the PLC variable declarations](assets/plc-variables.png).

The OpenPLC screenshots are software simulation evidence, not bench measurements. The Ladder Diagram project source can be added separately when exported from the editor. ESP32 PLC target installation, runtime deployment, raw-input polarity normalization, and OLED/temperature integration are pending. The Arduino sketch does not execute Ladder Diagram programs.

## Web Interface & Network Access

A standalone SCADA/HMI-style dashboard demonstrates how the controller could monitor and supervise a virtual industrial process cell. The animated conveyor and workstation are driven by the same Boolean relationships and on-delay timing used in the Ladder Diagram demonstration.

![Animated conveyor and workstation SCADA dashboard with the delayed station relay energized](assets/scada-dashboard.webp)

*Figure 3 — Browser simulation paused in the part-detected state. The workstation command and delayed relay are active, while the conveyor command is OFF. This is simulated evidence, not data from the physical ESP32.*

### Functional prototype

- Live virtual I/O status for 4 digital inputs, 3 digital outputs and 2 relay outputs.
- Animated conveyor, workpiece, object-detection sensor, station actuator and status tower.
- Two-second TON station delay, automatic demo cycle, cycle counter, pause/resume and event log.
- Example analog-voltage and DS18B20 temperature trends.
- Planned HTTP device-endpoint settings stored locally in the browser.

### Run the dashboard

1. Download [ESP32_Industrial_Control_Dashboard.html](web/ESP32_Industrial_Control_Dashboard.html) from the repository.
2. Open the downloaded HTML file in a modern browser. No additional libraries or internet connection are needed.
3. Select **Simulate cycle** to visualize the process, or toggle the virtual digital inputs. **Pause demo** freezes the demonstration for inspection.
4. Confirm that the process inhibition condition stops the virtual conveyor and station commands and activates the alarm relay indication.

**Integration status:** This interface is a browser-only simulation with illustrative sensor readings and actuator motion. Real ESP32 Wi-Fi connectivity, HTTP API implementation, authentication, network communication and end-to-end hardware control remain planned. No commands are transmitted to physical hardware.

## Firmware quick start

**Prerequisites:** Arduino IDE with the Espressif ESP32 board package; Adafruit SSD1306, Adafruit GFX, OneWire and DallasTemperature libraries.

1. Open `firmware/IndustrialController/IndustrialController.ino`.
2. Select the compatible ESP32-WROOM-32 development-board target.
3. Compile/verify before any upload. Upload only with external field power and loads disconnected.
4. Open Serial Monitor at 115200 baud. The OLED is intended to display debounced inputs, estimated analog voltage, temperature validity and commanded output states.
5. Default `ENABLE_BENCH_DEMO = false` is monitor-only. The optional Arduino demo logic is separate from the OpenPLC conveyor demonstration and is not production control logic.

### Host-side logic tests

```sh
g++ -std=c++11 -Wall -Wextra -pedantic tests/test_logic.cpp -o controller_logic_test
./controller_logic_test
```

The included GitHub Actions workflow is intended to compile the ESP32 sketch and run the host-side logic checks after repository upload. An ESP32 target build has not yet been verified.

## Validation status

| Activity | Status |
|---|---|
| Schematic, PCB layout and 3D rendering | Documented |
| Reference firmware control-logic tests | Passed on host |
| Ladder Diagram program and simulator screenshot | Demonstrated in software |
| Browser SCADA/HMI cycle, timer and alarm simulation | Demonstrated in software |
| ESP32 Web API and network integration | Planned |
| ESP32 target compile and upload | Pending |
| PCB assembly, electrical and thermal testing | Pending |
| OpenPLC firmware deployment on the ESP32 | Pending |

## Design limitations

The board is a design-stage portfolio prototype and is **not a certified industrial or safety-rated PLC**. AI1 is a nominal 0–10 V signal input target; the adjacent 24 V terminal supplies a sensor and must not be connected directly to the ADC signal. Verify diode part numbers, physical footprints, input polarity, OLED pinout, supply protection and the antenna clearance before manufacture. Read the [commissioning notes](docs/COMMISSIONING.md) before any hardware testing. Do not connect mains or machinery during prototype development.

---

**Project owner:** Nipun Sanjana

The source code is a reference implementation developed for this portfolio project. Third-party libraries have their own licenses. No open-source license has yet been assigned to this project; the owner can select one separately.
