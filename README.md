# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | Mekana A | **Reg. No.:** | 26019644 |
|---|---|---|---|
| **Date:** | 15/12/2026 | **Batch / Section:** | ODD JR 26-27 |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line Regulation

![Line Regulation Circuit](line_simulation.png)

**Figure 1:** Zener voltage regulator – line regulation.

### B. Load Regulation

![Load Regulation Circuit](load_reg_sim.png)

**Figure 2:** Zener voltage regulator – load regulation.

## SIMULATION USING PROTEUS

### A. Line Regulation

![Line Regulation Simulation](line_simulation.png)

**Figure 3:** Proteus simulation – line regulation.

- Input voltage = 15 V
- Series resistance = 1 kΩ
- Load resistance = 10 kΩ
- Output voltage = 6.23 V

### B. Load Regulation

![Load Regulation Simulation](load_reg_sim.png)

**Figure 4:** Proteus simulation – load regulation.

- Input voltage = 15 V
- Series resistance = 1 kΩ
- Load resistance = 2.2 kΩ
- Output voltage = 6.22 V

### C. No-Load Voltage

![No Load Voltage](no_load.png)

**No-load output voltage (VNL) = 6.23 V**

## TABULATION

### A. Line Regulation

Constant load resistance RL = 10 kΩ

Series resistance Rs = 1 kΩ

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|---|---:|---:|
| 1 | 2 | 1.82 |
| 2 | 4 | 3.64 |
| 3 | 6 | 5.45 |
| 4 | 8 | 6.17 |
| 5 | 10 | 6.20 |
| 6 | 12 | 6.21 |
| 7 | 15 | 6.23 |
| 8 | 20 | 6.24 |

### B. Load Regulation

Constant input voltage Vin = 15 V

Series resistance Rs = 1 kΩ

No-load voltage VNL = 6.23 V

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|---|---:|---:|
| 1 | 100 | 1.36 |
| 2 | 220 | 2.70 |
| 3 | 470 | 4.80 |
| 4 | 1000 | 6.19 |
| 5 | 2200 | 6.22 |
| 6 | 4700 | 6.22 |
| 7 | 10000 | 6.23 |
| 8 | 20000 | 6.23 |


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## CALCULATIONS

### A. Line Regulation

Considering the regulated region from 8 V to 20 V:

ΔVin = 20 − 8 = 12 V

ΔVo = 6.24 − 6.17 = 0.07 V

Percentage line regulation = (0.07 / 12) × 100

**Line regulation = 0.583%**

### B. Load Regulation

Considering 1 kΩ as the full-load resistance within the regulated region:

VNL = 6.23 V

VFL = 6.19 V

Percentage load regulation = [(6.23 − 6.19) / 6.19] × 100

**Load regulation = 0.646%**

## MODEL GRAPH

### A. Line Regulation (Vin vs Vo)

![Line Regulation Graph](line_regulation_graph.png)

**Figure 5:** Line regulation characteristics.

### B. Load Regulation (RL vs Vo)

![Load Regulation Graph](load_regulation_graph.png)

**Figure 6:** Load regulation characteristics.

**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
