# etel-ADCCAN_26-27

The **ADCCAN** is a distributed data acquisition board whose purpose is to interface with onboard sensors, execute signal conditioning and low-side power actuation and broadcast frames over the vehicle's CAN bus.

## Core Functions

* **Multi-Channel Acquisition:** Conditions and samples 8 analog sensor channels via continuous 12-bit SAR ADC scans, while polling 2 independent $I^2C$ digital sensor buses.
* **Power Actuation & Analog Output:** Drives 2 independent low-side PWM channels and provides 1 buffered 12-bit DAC analog output.

## Architectural Topology

* **Processing & Bus Interface:** Built around an `STM32F` paired with a `MCP2561` CAN transceiver.
* **Modular Mainboard + Daughterboard Architecture:** A 4-layer mainboard exposes eight 5-pin headers supporting swappable 2-layer plug-in modules:
  * *Analog Conditioning Daughterboard (`ANALOG DB`):* Provides jumper-selectable sensor excitation and off-board passive voltage dividers and pull-up/pull-down networks.
  * *SDC Sensing Daughterboard (`SENSING SDC`):* Monitors $+12\text{ V}$ Shutdown Circuit interlock nodes via a `TLP291` phototransistor optocoupler with input RC filtering and fail-safe secondary pull-down.
* **Dual-Stage Analog Front-End:** Cascades non-inverting pre-amplifiers into unity-gain 2nd-order Sallen-Key low-pass filters with solder-jumper gain bypass.
* **Low-Side PWM Stage:** Uses N-channel power MOSFETs driven by inverting pre-drivers that default to OFF at power-up/reset, protected against inductive kickback by anti-parallel freewheeling Schottky diodes and TVS clamps.