# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** |MENAKAAPRIYA M| **Reg. No.:** |26018669 |
|---|---|---|---|
| **Date:** |03/12/2026 | **Batch / Section:** |26ODJ153|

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

### A. Line regulation

<img width="480" height="217" alt="Screenshot 2026-12-05 220919" src="https://github.com/user-attachments/assets/8d3f9d94-2aa0-4b6b-9e50-23b6a69cc05c" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="442" height="210" alt="Screenshot 2026-12-05 221154" src="https://github.com/user-attachments/assets/9a039db7-c013-421a-94c0-a9a3d612ca64" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="1140" height="531" alt="Screenshot 2026-12-05 221243" src="https://github.com/user-attachments/assets/f89882c7-7e29-45b6-9199-9c351f03aad9" />


**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="1131" height="470" alt="Screenshot 2026-12-05 221333" src="https://github.com/user-attachments/assets/6194e620-2822-4089-863c-7740727c722d" />


**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation 

<img width="440" height="220" alt="Screenshot 2026-12-05 221519" src="https://github.com/user-attachments/assets/b31d5147-ec7d-4e22-b7c6-9db841a517b4" />


### B. Load regulation

<img width="437" height="237" alt="Screenshot 2026-12-05 221601" src="https://github.com/user-attachments/assets/b6247b40-8fa8-4d6e-8c4b-0ca2e048cc95" />


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="500" height="227" alt="Screenshot 2026-12-05 221828" src="https://github.com/user-attachments/assets/cceadd41-a96b-4600-b26d-33c4dc017d9d" />

**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="447" height="193" alt="Screenshot 2026-12-05 221919" src="https://github.com/user-attachments/assets/0a014904-fd91-48bc-aa45-372eac363884" />

**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
