

# Industrial Motion Control & Energy Monitoring System
### Siemens S7-1500 | TIA Portal | ET 200SP | PROFINET | WinCC

## 1. Project Overview

This project focuses on the development of an industrial automation system based on a Siemens S7-1500 PLC, integrating two main functionalities:

- **Servo Drive Motion Control:** Position and speed control of a servo-driven conveyor system.
- **Electrical Energy Monitoring:** Acquisition and real-time visualization of electrical measurements from an energy meter through the distributed I/O architecture.

The system combines industrial motion control, field communication, data acquisition and HMI-based supervision.

## 2. System Architecture

The automation architecture is based on:

- **PLC:** Siemens S7-1500.
- **Distributed I/O:** ET 200SP.
- **Industrial Communication:** PROFINET.
- **Engineering Software:** TIA Portal.
- **Motion Control:** Servo drive for position and speed control.
- **Energy Monitoring:** Electrical energy meter.
- **HMI:** KTP700 Comfort configured with WinCC.

## 3. Main Functionalities

### A. Servo Drive Motion Control

- Development of the PLC control program using Ladder Logic and Grafcet.
- Implementation of servo drive position and speed commands.
- Integration of the ET 200SP distributed I/O system through PROFINET.
- Development and validation of the automated operating sequence.
- PLC control cycle: approximately 100 ms.
- Positioning accuracy: approximately ±2 mm under the tested conditions.

### B. Electrical Energy Meter Data Acquisition

- Acquisition of electrical measurements from an energy meter.
- Integration of the measurements into the Siemens automation system.
- Real-time visualization through a KTP700 Comfort HMI.
- Monitoring of six electrical parameters:
  - Current (I)
  - Voltage (U)
  - Power factor (cos φ)
  - Active power (P)
  - Reactive power (Q)
  - Apparent power (S)

## 4. Engineering Tools

| Category | Tools and Technologies |
|---|---|
| PLC Programming | Siemens TIA Portal |
| PLC | S7-1500 |
| Distributed I/O | ET 200SP |
| Communication | PROFINET |
| Motion Control | Servo Drive |
| HMI & Supervision | WinCC – KTP700 Comfort |
| Simulation | Maquette WAIA-Robot |
| Programming Languages | Ladder Logic, Grafcet |

## 5. Validation and Performance

The automation functions were developed and tested using the Siemens engineering environment.

The project focuses on:
- Servo positioning and speed control.
- Execution of the automated operating sequence.
- Acquisition and visualization of electrical measurements.
- Integration of PLC, distributed I/O and HMI components.

## 6. Repository Structure

- `tia-portal/`: TIA Portal project archive and relevant program exports.
- `documentation/`: System architecture and technical documentation.
- `screenshots/`: PLC programming, hardware configuration and HMI screenshots.

## 7. Author

Electromechanical Engineering Student – Mechatronics  
ESPRIT – Tunisia

**Technical Interests:** Industrial Automation, Motion Control, Industrial Instrumentation, Energy Monitoring and Industrial Supervision.
