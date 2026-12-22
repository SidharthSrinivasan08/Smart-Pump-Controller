# Smart Pump Controller

**Team:** HyperX  
**Institution:** KPR Institute of Engineering and Technology, Coimbatore, Tamil Nadu, India  
**Hackathon theme:** EN-38 — Inefficient pumps waste power  
**Project type:** Hardware / Embedded Systems prototype  
**Controller:** ESP32 DevKit V1 (ESP-WROOM-32)

## Overview

The Smart Pump Controller is a tabletop, dual-tank water-pumping prototype designed to automate refilling and reduce avoidable water and electrical waste. It uses water-level sensing to decide when pumping is needed, checks that water is actually flowing, monitors electrical measurements, and presents operating information locally on an OLED display.

The prototype is designed to demonstrate:
- Automatic refill when the destination tank is low and the source tank has water.
- Automatic pump shutoff when the destination tank reaches its high-level switch.
- Dry-run and no-flow protection.
- Current, voltage, power, flow, delivered-volume and energy monitoring.
- Local status and fault indication without requiring Wi-Fi.

> **Scope note:** This is a control and monitoring prototype. It does not change the intrinsic mechanical efficiency of the pump itself. A fair energy comparison requires the same delivered water volume under the same lift/head conditions.

## Project photographs

### Dual-tank hardware setup

![Dual-tank hardware setup](images/dual-tank-setup.jpg)

### Prototype overview

![Prototype overview](images/prototype-overview.jpg)

### ESP32 and OLED display

![ESP32 and OLED display](images/esp32-oled-closeup.jpg)

### Hand-drawn hardware block diagram

![Hardware block diagram](images/hardware-block-diagram.jpg)

## Problem being addressed

Conventional water-pumping arrangements may rely on manual switches or basic timers. This can lead to:
- Tank overflow when a pump continues after the destination tank is full.
- Dry running when the source tank has insufficient water.
- Unnoticed no-flow or electrical fault conditions.
- Little or no live information about flow, power consumption or energy per litre.

## Objectives

1. Start pumping only when the destination tank requests water and the source tank has water.
2. Stop pumping when the destination tank reaches its high-level limit.
3. Provide fail-safe responses for dry-run, no-flow, overcurrent, sensor-disconnect and maximum-runtime conditions.
4. Display operating state and measured telemetry locally.
5. Evaluate energy use per litre under repeatable test conditions.

## System architecture

The ESP32 is the central controller. It receives inputs from the tank float switches, the inline flow sensor and the electrical power monitor. It controls the pump through a MOSFET driver and updates the OLED, LEDs and buzzer.

The hydraulic path transfers water from the source tank, through the pump and flow sensor, to the destination tank. The report describes a separate low-voltage power path and physical separation between the wet tank area and dry electronics workspace.

## Hardware components

| Component | Role described in the project |
|---|---|
| ESP32 DevKit V1 (ESP-WROOM-32) | Main controller and decision logic |
| 12 V DC submersible pump | Transfers water between tanks |
| Three normally-open float switches | Source-low, destination-low and destination-high sensing |
| YF-S201 Hall-effect flow sensor | Confirms water flow using pulses |
| INA219 current/voltage monitor | Measures electrical voltage and current for power/energy calculations |
| Logic-level MOSFET driver module | Switches the 12 V DC pump |
| 0.96-inch SSD1306 I2C OLED | Displays state, measurements and faults |
| Buzzer and status LEDs | Audible and visual status/fault indication |
| 12 V DC, 2 A adapter | Prototype power supply |
| Inline fuse and physical emergency-off switch | Electrical protection and manual power interruption |
| Two clear containers and tubing | Source/destination tank test rig |

The report gives a planned component budget of approximately **₹2,295–₹3,445**, subject to local price variation.

## Pin mapping

The following mapping is transcribed from the project report. Verify the physical wiring and firmware configuration before using it to reproduce the prototype.

| Module / signal | ESP32 connection described in report |
|---|---|
| OLED SSD1306 | SDA → GPIO 21; SCL → GPIO 22; VCC → 3.3 V; GND → common |
| INA219 | Shared I2C bus: GPIO 21 / GPIO 22; VCC → 3.3 V; VIN+ / VIN− in series with the pump supply |
| Source-low float | GPIO 25 |
| Destination-low float | GPIO 26 |
| Destination-high float | GPIO 33 |
| YF-S201 flow sensor | Signal → GPIO 27; VCC → 5 V; common GND; 3.3 V signal pull-up |
| MOSFET pump driver | Control → GPIO 18 |
| Buzzer | GPIO 19 |
| Status LEDs | GPIO 4 and GPIO 5, through resistors |

**Electrical safety:** The report describes a low-voltage 12 V DC prototype, a fuse, an emergency-off switch, common ground and separation of wet and dry areas. Do not connect mains voltage or modify pump power wiring based only on this README. Any physical reproduction or electrical changes should be checked by a qualified supervisor.

## Operating principle

The project report describes three controller states:

- **IDLE:** Pump is off while the controller checks tank levels and safety conditions.
- **FILLING:** Pump is on while flow and electrical measurements are monitored.
- **FAULT:** Pump is switched off and the fault is indicated. The report describes a manual reset after the fault condition is cleared.

### Main control sequence

1. The controller reads the source and destination float switches.
2. It starts filling only when the destination-low condition requests water and the source tank indicates water is available.
3. During filling, it monitors flow pulses and INA219 measurements.
4. It stops normally when the destination-high switch is reached.
5. It enters a fault/off condition for conditions such as source-empty, no-flow, overcurrent, maximum runtime or sensor-disconnect.
6. The OLED and indicators communicate the current state or fault.

## Monitoring and calculations

The report describes these measurements:

- Flow rate (L/min)
- Delivered volume (L)
- Voltage (V)
- Current (A)
- Instantaneous power (W)
- Accumulated energy (Wh)
- Specific energy (Wh/L)

The report gives the following calculation relationships:

- Power: `P (W) = V (V) × I (A)`
- Energy: `E (Wh) ≈ P (W) × time (s) / 3600`
- Specific energy: `Wh/L = energy (Wh) / delivered volume (L)`

The report includes an illustrative baseline calculation. It should not be treated as a measured result unless independently calibrated and reproduced.

## Verification described in the report

The report lists checks for:
- Automatic refill start when destination-low is active and source water is available.
- Full-tank automatic shutoff.
- Dry-run lockout when the source is empty.
- No-flow protection.
- Overcurrent and maximum-runtime protection.
- Safe response to a disconnected sensor.

The report specifically documents the dry-run lockout on the OLED: the destination requests water, but the source is empty, so the pump remains off.

## Applications

Potential applications discussed in the report include:
- Residential and institutional overhead tank automation.
- Small-scale agriculture and micro-irrigation.
- Commercial fluid-transfer systems.
- Pump monitoring and energy auditing.

These are proposed application areas, not claims of field deployment.

## Future scope

The report proposes:
- Wi-Fi dashboard and mobile alerts while retaining local safety control.
- Leak and backflow detection.
- Additional dry-run cross-validation using multiple sensor signals.
- Data logging and runtime estimation.
- A carefully engineered path toward larger pump systems.

## Firmware and source-code availability

The original ESP32 firmware source file was **not available for this repository package**. Therefore, this repository documents the hardware prototype, architecture, component list, pin mapping and project report; it does not claim to contain the original firmware.

The report identifies Arduino IDE / ESP32 core and C/C++ libraries as the development stack. A future firmware upload should be added only when the actual project source is recovered and checked.

## Documentation

The complete 11-page project report is included here:

[`documentation/Smart_Pump_Controller_Project_Report.pdf`](documentation/Smart_Pump_Controller_Project_Report.pdf)

## Team

**Team HyperX**  
KPR Institute of Engineering and Technology  
Project theme: EN-38 — Inefficient pumps waste power

## Notes

- Component prices are estimates from the report and may change.
- Flow and energy values require calibration for meaningful comparisons.
- This repository is a documentation package for the reported prototype, not a certified pump controller.
- No open-source license has been assigned yet. Please obtain the team's agreement before adding a license or reusing project materials.
