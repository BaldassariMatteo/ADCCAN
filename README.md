<div align="center">

# ADCCAN

### The sensor board for our Formula SAE car: it reads the sensors, drives the loads and talks over CAN

**E-Team Squadra Corse · University of Pisa · 2026/27 season**

![KiCad](https://img.shields.io/badge/KiCad-10.0-314CB0?logo=kicad&logoColor=white)
![MCU](https://img.shields.io/badge/MCU-STM32F446RE-03234B?logo=stmicroelectronics&logoColor=white)
![Bus](https://img.shields.io/badge/Bus-CAN%202.0-E30613)
![PCB](https://img.shields.io/badge/PCB-4--layer%20%2B%202--layer%20modules-2E7D32)
![Simulation](https://img.shields.io/badge/Simulated%20in-LTspice-0A66C2)
![FSAE](https://img.shields.io/badge/Formula-SAE-000000)

<img src="Assets/render_hero.png" alt="ADCCAN mainboard, 3D render" width="900">

</div>

---

## Hi there 👋

This is the **ADCCAN**, a board I designed for the electric car of **E-Team Squadra Corse**, the Formula SAE team of the University of Pisa. The name is just a mash-up of what it does: it takes signals from the car's sensors, runs them through the **ADC**, and puts the results on the **CAN** bus.

The car carries **four of these boards**, two at the front and two at the rear. Each one sits close to the sensors it serves, so long analog cables don't have to run the length of the chassis. Each board:

- reads **8 analog channels**, each with its own amplifier and anti-aliasing filter,
- polls **2 independent I²C buses** for digital sensors,
- drives **2 low-side PWM power outputs**. One of them sounds the mandatory **Ready-To-Drive buzzer**.
- provides **1 buffered 12-bit DAC output**,
- and sends everything to the rest of the car over **CAN**.

This repo has everything I made for it: KiCad projects for the mainboard and its two plug-in daughterboards, custom footprints and 3D models, the LTspice simulation of the PWM stage, and a full [project handbook](Docs/Handbook%20ADCCAN.pdf) (~40 pages) that explains every design choice. This README is the short, readable version of that handbook. If you want every equation, the handbook is the place to go.

---

## 📑 Contents

- [At a glance](#-at-a-glance)
- [Gallery](#-gallery)
- [Where it lives in the car](#-where-it-lives-in-the-car)
- [How it's built: block diagram](#-how-its-built-block-diagram)
- [The daughterboards](#-the-daughterboards)
- [PCB layout](#-pcb-layout)
- [Key components](#-key-components)
- [Repository structure](#-repository-structure)
- [Opening the project](#-opening-the-project)
- [Still to do](#-still-to-do)
- [Author](#-author)

---

## ⚡ At a glance

| | |
|---|---|
| **Microcontroller** | STM32F446RET6: ARM Cortex-M4F @ 180 MHz, LQFP-64, 16 MHz external crystal |
| **Analog inputs** | 8 channels → non-inverting pre-amp (ADA4098-2) → 2nd-order Sallen-Key LPF (TLV9004) → 12-bit SAR ADC with DMA |
| **ADC resolution** | 3.3 V / 4096 ≈ **0.806 mV per LSB** |
| **Digital inputs** | 2 × I²C with selectable pull-up voltage (3.3 / 5 V) and connector supply (3.3 / 5 / 12 V) |
| **Power outputs** | 2 × low-side PWM, Infineon IPD50N06S4L-12 (60 V, 50 A, ~12 mΩ), load supply selectable 5 V / 12 V |
| **Analog output** | 1 × 12-bit DAC, buffered by a TLV9001 op-amp |
| **Communication** | CAN via Microchip MCP2561, jumper-selectable 120 Ω split termination, CM choke + ESD protection |
| **Input supply** | +12 V vehicle LV rail; fuse, reverse-polarity protection, soft-start, TVS, EMI filter |
| **Internal rails** | +12 V (filtered) → +5 V (isolated DC/DC) → +3.3 V (LDO) |
| **Modularity** | 8 × 5-pin slots for plug-in daughterboards (analog conditioning or SDC sensing) |
| **PCB** | Mainboard: 4 layers (F.Cu / GND / PWR / B.Cu). Daughterboards: 2 layers |
| **Tools** | KiCad 10.0.5, LTspice |

---

## 📸 Gallery

<div align="center">

| Front | Back |
|:---:|:---:|
| <img src="3D%20Images/ADCCAN%20-%203D%20Front.png" alt="ADCCAN front" width="400"> | <img src="3D%20Images/ADCCAN%20-%203D%20Back.png" alt="ADCCAN back" width="383"> |

<img src="Assets/render_hero_back.png" alt="ADCCAN bottom side, 3D render" width="820">

<sub>The bottom side: the 8 Sallen-Key filter networks along the left edge, the PWM power MOSFETs at the top, and the University of Pisa cherub in the middle 🙂</sub>

</div>

---

## 🏎️ Where it lives in the car

Every board has the same hardware. What changes is which daughterboards are plugged in and how the solder jumpers are set. That's why one design can cover the whole car.

| Board | Position | What it reads / drives |
|---|---|---|
| **ADCCAN 1 & 2** | Front | Phonic wheels (wheel speed), **dual APPS** (accelerator pedal, system-critical), front & rear **brake pressure**, front shocks, pyrometers, SDC tap points |
| **ADCCAN 3 & 4** | Rear | **Coolant temperature** (NTC) and **coolant pressure** for the inverter/motor loop, rear shocks, pyrometers, SDC tap points, and the **R2D buzzer** (on one of the two) |

That gives the whole car **32 filtered analog channels, 8 I²C ports and 8 PWM outputs**. The car is a prototype and the sensor list changes all the time, so having that much spare capacity is very useful.

---

## 🧩 How it's built: block diagram

```mermaid
flowchart LR
    subgraph IN["Vehicle harness"]
        LV["+12 V LV"]
        CANBUS["CAN-H / CAN-L"]
    end

    subgraph PWR["Power supply"]
        PROT["Fuse + back-to-back PMOS<br/>reverse polarity + soft-start"]
        EMI["TVS + CM choke π-filter<br/>1000 µF bulk"]
        DCDC["Isolated DC/DC<br/>12 V → 5 V"]
        LDO["LDO<br/>5 V → 3.3 V"]
        PROT --> EMI --> DCDC --> LDO
    end

    subgraph AFE["Analog front-end ×8"]
        DB["Plug-in daughterboard<br/>divider / pull-up / SDC opto"]
        AMP["ADA4098-2<br/>non-inverting gain"]
        LPF["TLV9004<br/>Sallen-Key LPF, Q = 0.5"]
        DB --> AMP --> LPF
    end

    MCU["STM32F446RE<br/>ADC + DMA · Timers · bxCAN · DAC"]
    XCVR["MCP2561<br/>CAN transceiver"]
    I2C["2 × I²C<br/>digital sensors"]
    PWMOUT["2 × low-side NMOS<br/>PWM outputs"]
    DAC["TLV9001<br/>DAC buffer"]

    LV --> PROT
    LPF --> MCU
    I2C <--> MCU
    MCU --> PWMOUT
    MCU --> DAC
    MCU <--> XCVR <--> CANBUS
```

The schematic is a single A2 sheet split into clearly labelled functional blocks:

<details>
<summary><b>🔍 Click to see the full mainboard schematic</b></summary>
<br>
<img src="Assets/sch_full.png" alt="Full ADCCAN schematic">

<sub>A vector PDF is also available: <a href="Docs/SchematicoADCCAN.pdf">Docs/SchematicoADCCAN.pdf</a></sub>
</details>

---

## 🧱 The daughterboards

Instead of filling the mainboard with jumpers and channel-specific parts, I moved all the sensor-specific circuitry onto **small plug-in boards**. The mainboard has **eight identical 5-pin headers** along its right edge:

| Pin | Signal | |
|:---:|---|---|
| 1 | **+3.3 V** | LDO-filtered |
| 2 | **+5 V** | for automotive transducers |
| 3 | **+12 V** | protected & filtered vehicle rail |
| 4 | **SENS_x** | conditioned signal → stage-1 op-amp |
| 5 | **GND** | |

The big advantage is that **all four mainboards have exactly the same BOM**. To adapt a channel to a new sensor, you plug in a different daughterboard instead of reworking the mainboard.

<div align="center">

| Analog Conditioning DB | SDC Sensing DB |
|:---:|:---:|
| <img src="Assets/render_analog_db.png" alt="Analog daughterboard render" width="400"> | <img src="Assets/render_sdc_db.png" alt="SDC daughterboard render" width="400"> |
| <img src="Assets/sch_analog_db.png" alt="Analog daughterboard schematic" width="400"> | <img src="Assets/sch_sdc_db.png" alt="SDC daughterboard schematic" width="400"> |

</div>

### Analog Conditioning DB (`ANALOG DB`)

A 3-pin sensor connector (supply, signal, GND), **two solder jumpers** to choose the sensor supply (**3.3 / 5 / 12 V**), and four resistor positions that can be fitted as needed for each sensor type:

| Sensor type | Example | How it's configured |
|---|---|---|
| Ratiometric 0–5 V | APPS, brake/coolant pressure | 5 V excitation, R<sub>in</sub>/R<sub>gnd</sub> divider maps 0–5 V → 0–3.3 V |
| Resistive | NTC coolant thermistor | 3.3 V excitation, R<sub>PU</sub> as the bridge resistor, R<sub>in</sub> = 0 Ω |
| Linear potentiometer 0–3.3 V | Shock travel | 3.3 V excitation, R<sub>in</sub> = 0 Ω, weak R<sub>PD</sub> to detect a broken wire |

The excitation jumpers are on the bottom side, so you can change the supply voltage without desoldering anything.

### SDC Sensing DB (`SENSING SDC`)

The **Shutdown Circuit** is the car's 12 V safety loop: E-stops, inertia switch, BSPD, IMD, AMS, TSMS. If it opens, the accumulator relays open. We want to know *where* it opened, but we must not load it or connect it electrically to the logic. This board does that:

- the SDC tap goes through **1 kΩ** into the LED of a **TLP291 optocoupler** (~10.8 mA), with **1 µF** in parallel to filter bounce and spikes;
- the opto provides **3750 V<sub>rms</sub> isolation** between the SDC and the board's logic;
- on the isolated side: **SDC closed → ~3.15 V (HIGH)**. **SDC open or cable disconnected → 0 V (LOW)**, held by a 10 kΩ pull-down. A disconnected cable reads the same as an open loop, so a fault is never reported as "closed";
- pins 1 and 3 of the input connector are left **unconnected** to increase creepage distance around the active pin.

---

## 🗺️ PCB layout

<table>
<tr>
<td width="38%"><img src="Assets/layout_mainboard.png" alt="Mainboard layout"></td>
<td>

### Mainboard: 4-layer stackup

| Layer | Role |
|---|---|
| **F.Cu** | Components, PWM copper pours, short analog feedback loops, CAN differential pair |
| **GND** | Solid, unbroken ground plane: the return path for everything |
| **PWR** | +3.3 V / +5 V / +12 V zones, each under its own functional block |
| **B.Cu** | Secondary routing, Sallen-Key networks, thermal pours with via stitching |

### Floorplan

I grouped things by how much noise they make:

- **Top-left: PWM power.** High-current loops kept small and as far as possible from the analog section. Thermal vias under the MOSFET tabs.
- **Centre-left: power conditioning.** A straight path from the input connector through protection, choke, bulk cap, DC/DC and LDO.
- **Centre: digital core.** The STM32 with its crystal and decoupling right next to the pins. The CAN transceiver, choke and TVS sit next to the input connector, with CAN-H/L routed as a tightly coupled pair.
- **Right edge: analog corridor.** All 8 channels in a column next to the daughterboard headers, separated from the digital section by a **fence of ground stitching vias**. Teardrops on all pads and vias help the joints survive chassis vibration.

</td>
</tr>
</table>

<div align="center">

| Analog DB layout | SDC DB layout |
|:---:|:---:|
| <img src="Assets/layout_analog_db.png" alt="Analog DB layout" width="400"> | <img src="Assets/layout_sdc_db.png" alt="SDC DB layout" width="400"> |

</div>

Both daughterboards share **the same socket footprint and mounting hole**, so either one fits any of the 8 slots. On the SDC board, the 12 V primary side stays on the left of the optocoupler and the 3.3 V secondary side on the right, with clearance between them.

---

## 🧾 Key components

| Ref | Part | Role |
|---|---|---|
| U5 | **STM32F446RET6** | MCU: ADC, DMA, timers, bxCAN, DAC |
| U7 | **MCP2561-E/SN** | CAN transceiver |
| U3, U4, U9, U10 | **ADA4098-2** | Stage-1 Over-The-Top pre-amps (×8 channels) |
| U1, U2 | **TLV9004** | Quad op-amps for the 8 Sallen-Key filters |
| U6 | **TLV9001** | DAC buffer |
| Q5 | **SI4925DDY** | Back-to-back PMOS: reverse polarity + soft-start |
| PS1 | **RBT10W24S05** | Isolated 10 W DC/DC, 12 V → 5 V |
| U8 | **AZ1117-3.3** | LDO, 5 V → 3.3 V |
| FL1 / L3 | **ACM7060 / ACT45B** | Common-mode chokes (power / CAN) |
| Q2, Q4 | **IPD50N06S4L-12** | Low-side PWM power MOSFETs |
| Q1, Q3 | **2N7002** | Inverting fail-safe pre-drivers |
| D1, D2 / D6, D9 | **MBRS360 / SMBJ18A** | Freewheeling Schottky / clamp TVS |
| D5 / D14 | **SMF15CA / CDSOT23-T24CAN** | Input TVS / CAN ESD |
| U1 (SDC DB) | **TLP291** | Optocoupler for SDC sensing |

The complete BOMs (mainboard and both daughterboards, with the maximum stress on every part) are in Chapter 3 of the [handbook](Docs/Handbook%20ADCCAN.pdf). A KiCad-exported BOM is in [`Kicad/ADCCAN - Mainboard/ADCCAN.csv`](Kicad/ADCCAN%20-%20Mainboard/ADCCAN.csv).

---

## 📂 Repository structure

```
ADCCAN/
├── 3D Images/                         Front & back 3D renders of the mainboard
├── Assets/                            Images used in this README (3D renders, layouts, schematics)
├── Docs/
│   ├── Handbook ADCCAN.pdf            Full design handbook: theory, calculations, BOM, layout
│   ├── SchematicoADCCAN.pdf           Mainboard schematic (PDF)
│   ├── DBA.pdf                        Analog Conditioning daughterboard schematic
│   └── DSDC.pdf                       SDC Sensing daughterboard schematic
├── Footprints/                        Custom footprints, symbols & STEP models
│                                      (Molex connectors, IPD50N06, MBRS360, SMBJ18A, silkscreen art…)
├── Kicad/
│   ├── ADCCAN - Mainboard/            Mainboard KiCad project (4-layer) + BOM .csv
│   ├── Analog Conditioning - Daughterboard/
│   └── SDC Sensing - Daughterboard/
└── Simulations/
    ├── LTSpice/                       PWM stage testbench (Simulazione_PWM.asc)
    └── Analysis/                      Exported waveforms, with and without the Schottky diode
```

---

## 🛠️ Opening the project

1. Install **KiCad 10** (the projects are saved with 10.0.5; older versions won't open them).
2. Open the `.kicad_pro` file in the folder of the board you're interested in.
3. A few library paths and 3D model paths in the project still **point to absolute folders on my machine**. If something is missing:
   - add [`Footprints/`](Footprints) to your footprint/symbol libraries (*Preferences → Manage Footprint Libraries*),
   - re-link the 3D models of the Molex connectors to the `.stp` files in `Footprints/<part>/3D/`.

   Most of the other custom 3D models are embedded in the `.kicad_pcb`, so they should just work.
4. For the simulation, open [`Simulations/LTSpice/Simulazione_PWM.asc`](Simulations/LTSpice/Simulazione_PWM.asc) in **LTspice** and run it. Remove D2 to reproduce the "without Schottky" case.

---

## 📝 Still to do

This is an active project, so some things are still open:

- [ ] Pick the final **input fuse** rating (F1 is still `TBD`).
- [ ] Pick **gain and cut-off values** per channel. The Sallen-Key and pre-amp resistors/capacitors are `TBD` in the schematic because they depend on which sensor goes on which channel.
- [ ] Firmware (ADC + DMA scanning, CAN frame map, PWM control). **Not in this repo.**
- [ ] Make all library and 3D model paths project-relative.

---

## 👤 Author

**Matteo Baldassari**, Electronics @ E-Team Squadra Corse, University of Pisa

If you're on another FSAE team and found something useful here, or you spot a mistake, feel free to open an issue or get in touch. I'm always happy to talk about PCBs. 🏁

<div align="center">
<sub>Designed in Pisa with KiCad, too much coffee and a lot of datasheets.</sub>
</div>
