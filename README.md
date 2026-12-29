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
- [Hardware deep dive](#-hardware-deep-dive)
  - [Power supply](#-power-supply)
  - [Microcontroller & debug](#-microcontroller--debug)
  - [Analog front-end](#-analog-front-end-8-channels)
  - [I2C buses](#-i2c-buses)
  - [CAN interface](#-can-interface)
  - [PWM power outputs (and the story behind them)](#-pwm-power-outputs-and-the-story-behind-them)
  - [Buffered DAC output](#-buffered-dac-output)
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

## 🔬 Hardware deep dive

### 🔋 Power supply

<img src="Assets/sch_power_supply.png" alt="Power supply schematic">

The car's 12 V low-voltage rail is not a clean supply. It sees load dumps, inductive spikes from relays and pumps, and the occasional person who plugs a connector in backwards in the pits. So the power stage has a lot of protection, in this order:

1. **Fuse (F1)**: the first line of defence against shorts.
2. **Reverse-polarity protection + soft-start in one part.** I used a dual P-channel MOSFET (**SI4925DDY**) with the two channels connected **back-to-back** (common source, common gate). With a single PMOS, the body diode would conduct straight into the 1000 µF bulk capacitor at power-up, and a soft-start would be impossible. With two, the body diodes face each other:
   - with **reversed polarity**, both FETs stay off and nothing gets through;
   - with **correct polarity**, an RC network on the gate (10 kΩ × 2.2 µF, τ = 22 ms) ramps the gate voltage slowly, so the bulk capacitor charges gently instead of drawing a huge inrush current. The FETs start conducting after about **6.3 ms**.

   Once fully on, the pair has only **~44 mΩ** in series. At 0.8 A that is **~28 mW**, compared with ~360 mW for a Schottky diode (or ~640 mW for a silicon one), and a diode wouldn't give any inrush limiting either.
3. **SMF15CA bidirectional TVS** to clamp transients on the harness.
4. **Symmetric π-filter around a common-mode choke** (ACM7060) to stop conducted EMI in both directions.
5. **1000 µF bulk capacitor**, which supplies the current pulses drawn by the PWM loads.

The regulated rails then come from a **hybrid** architecture:

| Stage | Part | Why |
|---|---|---|
| 12 V → 5 V | **RBT10W24S05**, isolated 10 W DC/DC module, with an LC input filter (10 µH + 4.7 µF, f<sub>c</sub> ≈ 23 kHz) | Handles the large voltage drop efficiently. Linear regulators would have wasted **~3.2 W** as heat. |
| 5 V → 3.3 V | **AZ1117** LDO | The DC/DC already removes most of the drop, so the LDO only sees 1.7 V (**~0.43 W** at 250 mA). Its PSRR cleans up the switching ripple before it reaches VDDA and the op-amps. |

Why not use a buck converter straight to 3.3 V? One ADC LSB is about **0.8 mV**, and a buck typically leaves **10–30 mV** of ripple. Feeding that into the analog reference would cost **4–5 bits** of effective resolution. That trade wasn't worth it.

Each rail (+12 V, +5 V, +3.3 V) has a **test point** and a **status LED**. The +12 V LED uses two 270 Ω resistors in series instead of one 540 Ω, so the ~185 mW is split between two packages and each one stays well within its rating.

---

### 🧠 Microcontroller & debug

<table>
<tr>
<td width="45%"><img src="Assets/sch_stm32.png" alt="STM32 schematic"></td>
<td>

The board is built around an **STM32F446RE**. It was chosen for its **three 12-bit SAR ADCs** (up to 2.4 MSPS), the **DMA**, which moves the 8 channels into circular buffers without the CPU getting involved, its hardware **timers** for clean PWM, and the integrated **bxCAN** controller.

Decoupling follows ST's guidelines:
- one **100 nF per VDD pin** plus a **4.7 µF** bulk capacitor,
- **VDDA isolated through an inductor** and decoupled with 1 µF + 100 nF + 10 nF, so clock noise stays out of the ADC,
- **1 µF on VCAP_1** for the internal 1.2 V core regulator.

Around the MCU there are the usual quality-of-life parts:
- 16 MHz **crystal** with its load capacitors,
- **BOOT0 switch**, to choose between Flash and the system bootloader,
- 6-pin **SWD header** (SWDIO, SWCLK, SWO, NRST) for ST-LINK, plus a **reset button**,
- **9 debug LEDs**: CAN-RX, CAN-TX, SWDIO activity, and six general-purpose ones (LED0–LED5).

</td>
</tr>
</table>

<details>
<summary><b>📌 Main peripheral mapping</b></summary>

| Function | Pins |
|---|---|
| Analog channels ADC_0 … ADC_7 | PA0, PA1, PA6, PC0, PC1, PC3, PA2, PA5 |
| CAN TX / RX | PB13 / PB5 |
| PWM_1 / PWM_2 | PB14 / PB15 |
| DAC | PA4 (DAC1_OUT1) |
| I²C1 SDA / SCL | PB7 / PB8 |
| I²C2 SDA / SCL | PC12 / PB10 |
| Aux GPIO on I²C connectors | PA3 (GPIO1), PD2 (GPIO2) |
| SWD | PA13 (SWDIO), PA14 (SWCLK), PB3 (SWO) |
| HSE crystal | PH0 / PH1 |

The full pin-by-pin table is in Section 2.1.3.2 of the [handbook](Docs/Handbook%20ADCCAN.pdf).
</details>

<details>
<summary><b>🔍 Crystal, BOOT, SWD and LED schematic</b></summary>
<br>
<img src="Assets/sch_aux_blocks.png" alt="Auxiliary blocks schematic">
</details>

---

### 📈 Analog front-end (8 channels)

<img src="Assets/sch_analog_frontend.png" alt="Analog front-end schematic">

This is the core of the board. Every channel has two cascaded stages, and each stage uses an op-amp chosen for its specific job:

**Stage 1: protection and gain (ADA4098-2).**
The signal arrives from the daughterboard, where a passive divider has already scaled it if needed. It then goes into a non-inverting amplifier:

$$V_{S} = V_{in}\cdot\underbrace{\frac{R_{gnd}}{R_{in}+R_{gnd}}}_{\text{daughterboard}}\cdot\underbrace{\left(1+\frac{R_f}{R_g}\right)}_{\text{mainboard}}$$

The ADA4098-2 is an **Over-The-Top** op-amp: its inputs tolerate up to **+70 V** without latch-up or phase reversal, even with the board unpowered. So if someone connects a 12 V sensor to a channel with no divider fitted, nothing breaks. Since the op-amp runs from 3.3 V, its output can't go above the rail, which protects everything downstream.

A **3-pad solder jumper** between the stages lets you either use the gain stage or bypass it, depending on the sensor.

**Stage 2: anti-aliasing (TLV9004 Sallen-Key).**
This is a unity-gain, second-order low-pass filter:

$$A(s)=\frac{1}{R_1R_2C_1C_2\,s^2 + C_2(R_1+R_2)\,s + 1}$$

I deliberately used **equal R and equal C**, which gives **Q = 0.5**: two coincident real poles and no Butterworth peaking.

<table>
<tr>
<td width="50%"><img src="Assets/bode_sallen_key.png" alt="Sallen-Key Bode plot"></td>
<td>

**Why Q = 0.5 instead of Butterworth?**

A Butterworth filter (Q = 0.707) has the flattest passband, but its step response **overshoots by about 4.3 %**. That matters on **system-critical signals** like the APPS and brake pressure: a pedal stab could push the filtered signal outside the plausibility window and trigger a false fault.

With Q = 0.5 the step response is **monotonic, with 0 % overshoot**. As a bonus, using identical R and C on all 16 filter positions makes assembly easier and makes Q much less sensitive to component tolerances.

The op-amp output also charges the ADC's sample-and-hold capacitor almost instantly, so there's no channel-to-channel crosstalk during fast DMA scans.

</td>
</tr>
</table>

---

### 🔗 I2C buses

<img src="Assets/sch_i2c.png" alt="I2C schematic" width="700">

There are two independent I²C ports for digital sensors such as IMUs or steering-angle encoders. Solder jumpers set both the **pull-up voltage** (3.3 V or 5 V) and the **supply provided on the connector** (3.3 / 5 / 12 V). Series resistors at the MCU pins damp reflections on the sensor cables and limit ESD current into the pins. Each connector also carries a **spare GPIO**.

---

### 🚌 CAN interface

<img src="Assets/sch_can.png" alt="CAN schematic" width="700">

The **MCP2561** converts the STM32's logic-level CAN TX/RX into the differential bus signal (CAN-H ≈ 3.5 V and CAN-L ≈ 1.5 V when dominant, both ≈ 2.5 V when recessive). It's an automotive-grade part with TXD timeout, under-voltage lockout, thermal shutdown and ±24 V bus fault protection.

Around it:
- **Split 120 Ω termination** (2 × 60 Ω plus a 4.7 µF capacitor to ground) that you **enable with a jumper (JP28)**. Only the two boards at the physical ends of the bus need it.
- **ACT45B common-mode choke** and a **dedicated CAN ESD/TVS diode**.
- **Test points** on CAN-H and CAN-L, for when you need to put a scope on the bus at 2 AM before an event.

---

### 🔌 PWM power outputs (and the story behind them)

<img src="Assets/sch_pwm_stage.png" alt="PWM output stage schematic">

This section went through the biggest redesign, because the previous version of the board **didn't really work**. It used a high-side PMOS, and it had three problems:

<table>
<tr>
<td width="40%"><img src="Assets/sch_pwm_old.png" alt="Old PWM stage"><br><sub>The old high-side design</sub></td>
<td>

1. **The PMOS was mounted with drain and source swapped.** The body diode conducted permanently, so the load stayed powered whatever the gate signal did.
2. **Unsafe start-up.** During power-up or MCU reset, the pre-driver's gate pull-down turned the power FET *on*. Loads could switch on by themselves.
3. **No inductive-load protection.** Every turn-off sent the inductive kickback into the MOSFET's avalanche rating.

</td>
</tr>
</table>

**The new design** is a **low-side, logic-level NMOS** stage built around the Infineon **IPD50N06S4L-12** (60 V, 50 A, R<sub>DS(on)</sub> ≈ 12 mΩ):

- **Fail-safe at boot.** The pre-driver gate (2N7002) is **pulled up** to 3.3 V. While the STM32 pins are high-impedance (power-up, reset, a firmware crash before the pins are configured), the pre-driver is on, which holds the power FET gate at 0 V, so **the load stays off**. The firmware has to actively drive the pin low to switch the load on.
  > ⚠️ **Firmware note:** the logic is **inverted**. PWM pin LOW = load ON.
- **Fast turn-on.** A 1 kΩ gate pull-up charges the ~1.9 nF input capacitance in ~1.9 µs (under 0.2 % of a 1 ms PWM period). A 33 Ω series gate resistor damps ringing on the gate trace.
- **Two layers of inductive protection.** A **Schottky freewheeling diode** (MBRS360) across the load, plus a **unidirectional TVS** (SMBJ18A) from drain to ground.
- **Load supply selectable** per channel with a solder jumper: **+5 V or +12 V** on pin 1, switched return on pin 2.
- Conduction loss is **1.2 W at 10 A**. The old PMOS (~60 mΩ) would have dissipated **6 W** and needed a heatsink.

One of the rear boards uses this stage to drive the **Ready-To-Drive buzzer** required by the rules (EV 4.12). That alone was a good enough reason to get it right.

#### LTspice: why the Schottky diode matters

To check the design, and to show why you need **both** the Schottky and the TVS, I simulated the stage switching a 10 mH inductive load at **1 kHz, 50 % duty** ([`Simulations/LTSpice`](Simulations/LTSpice)).

<div align="center">
<img src="Assets/ltspice_testbench.png" alt="LTspice testbench" width="600">
</div>

| ❌ Without Schottky | ✅ With Schottky |
|:---:|:---:|
| <img src="Assets/sim_pwm_no_schottky.png" alt="Simulation without Schottky" width="420"> | <img src="Assets/sim_pwm_schottky.png" alt="Simulation with Schottky" width="420"> |
| Drain jumps to the **TVS clamp (~24 V)** at every turn-off, then **rings between 2 and 24 V** | Drain clamped cleanly at **~12.4 V**: a tidy square wave |
| Inductor current drops to zero every cycle | Inductor runs in **continuous conduction**, 0.45 ↔ 0.75 A |
| TVS absorbs the full inductive energy every cycle → **~1.2–2.5 W**, which would cook an SMB package | TVS current stays at **0 A** and is kept for real harness transients. The Schottky dissipates only **~0.13 W** |

In short: the Schottky handles the normal, repetitive freewheeling current, and the TVS is only there for the occasional transient.

---

### 🎛️ Buffered DAC output

The STM32's DAC (PA4) gives 0–3.3 V at 12 bits, but its internal buffer can't source much current and doesn't like capacitive loads. So it goes through a **TLV9001 voltage follower** to a dedicated 2-pin connector. This is useful for driving an external module, generating a reference voltage, or bench testing.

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
├── Assets/                            Images used in this README (renders, schematic crops, plots)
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
