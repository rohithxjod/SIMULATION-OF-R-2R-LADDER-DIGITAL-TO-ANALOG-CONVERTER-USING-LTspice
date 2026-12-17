# SIMULATION OF R-2R LADDER DIGITAL TO ANALOG CONVERTER USING LTspice

## 1. AIM

To design and simulate an R-2R ladder digital-to-analog converter (DAC) circuit using LTspice and observe the corresponding analog output voltage for different digital input combinations.

## 2. SOFTWARE REQUIRED

- LTspice

## 3. COMPONENTS REQUIRED

| S.No | Component | Value |
|---|---|---|
| 1 | Resistors | 10 kΩ (R) |
| 2 | Resistors | 20 kΩ (2R) |
| 3 | DC Voltage Source | 5 V |
| 4 | Operational Amplifier | 1 |
| 5 | Digital Input Sources | 4 |
| 6 | Ground | 1 |

## 4. THEORY

An R-2R ladder DAC is a digital-to-analog converter that converts a digital binary input into an equivalent analog output voltage.

It consists of a resistor network using only two resistor values, R and 2R. The ladder network produces binary-weighted currents or voltages based on the applied digital inputs.

Each digital input represents either logic HIGH (1) or logic LOW (0). The output voltage depends on the combination of binary inputs.

The R-2R ladder is widely used because it requires only two different resistor values, provides good accuracy and is easy to implement.

## 5. CIRCUIT DESCRIPTION

- The circuit consists of R and 2R resistors connected in a ladder arrangement.
- Digital inputs are applied through switches or voltage sources.
- Logic HIGH represents 5 V.
- Logic LOW represents 0 V.
- The ladder network generates an equivalent analog signal.
- An operational amplifier can be used at the output to provide voltage conversion and buffering.

## 6. DESIGN SPECIFICATIONS

| Parameter | Value |
|---|---|
| DAC type | R-2R Ladder |
| Number of bits | 4-bit |
| R | 10 kΩ |
| 2R | 20 kΩ |
| Logic HIGH | 5 V |
| Logic LOW | 0 V |
| Reference voltage | 5 V |

## 7. FORMULAE AND CALCULATIONS

For an ideal 4-bit R-2R ladder DAC with an inverting operational amplifier:

\[
V_{out}=-V_{ref}\left(
\frac{b_3}{2}+
\frac{b_2}{4}+
\frac{b_1}{8}+
\frac{b_0}{16}
\right)
\]

Where:

- \(V_{ref}\) = Reference voltage
- \(b_3,b_2,b_1,b_0\) = Digital input bits
- \(b_3\) = MSB
- \(b_0\) = LSB

Given:

\[
V_{ref}=5V
\]

For digital input 0001:

\[
V_{out}=-5\left(\frac{1}{16}\right)
\]

\[
V_{out}=-0.3125V
\]

For digital input 0010:

\[
V_{out}=-5\left(\frac{1}{8}\right)
\]

\[
V_{out}=-0.625V
\]

For digital input 0100:

\[
V_{out}=-5\left(\frac{1}{4}\right)
\]

\[
V_{out}=-1.25V
\]

For digital input 1000:

\[
V_{out}=-5\left(\frac{1}{2}\right)
\]

\[
V_{out}=-2.5V
\]

## 8. SIMULATION PROCEDURE USING LTspice

1. Open LTspice software.
2. Create a new schematic.
3. Place the required R and 2R resistors.
4. Connect the resistors in R-2R ladder configuration.
5. Place four digital input voltage sources.
6. Set the input voltage levels to 0 V and 5 V.
7. Connect the digital inputs to the ladder network through switches or voltage sources.
8. Connect the output to the operational amplifier circuit.
9. Connect the required power supply and ground.
10. Set the resistor values to 10 kΩ and 20 kΩ.
11. Configure the simulation using transient analysis.
12. Set the simulation stop time according to the input sequence.
13. Run the simulation.
14. Observe the analog output voltage for different binary input combinations.

## 9. SIMULATION SETTINGS

| Parameter | Value |
|---|---|
| Analysis | Transient |
| DAC resolution | 4-bit |
| Reference voltage | 5 V |
| R | 10 kΩ |
| 2R | 20 kΩ |
| Logic HIGH | 5 V |
| Logic LOW | 0 V |

## 10. OBSERVATION TABLE

| S.No | Digital Input | Decimal Value | Theoretical Output (V) |
|---|---|---:|---:|
| 1 | 0000 | 0 | 0 |
| 2 | 0001 | 1 | -0.3125 |
| 3 | 0010 | 2 | -0.625 |
| 4 | 0011 | 3 | -0.9375 |
| 5 | 0100 | 4 | -1.25 |
| 6 | 0101 | 5 | -1.5625 |
| 7 | 0110 | 6 | -1.875 |
| 8 | 0111 | 7 | -2.1875 |
| 9 | 1000 | 8 | -2.5 |
| 10 | 1111 | 15 | -4.6875 |

## 11. SIMULATION OUTPUT

The LTspice waveform viewer displays the analog output corresponding to the applied digital input combinations.

As the digital input increases from 0000 to 1111, the magnitude of the analog output increases in equal steps.

The output follows a staircase waveform when the digital inputs are applied sequentially.

<img width="1918" height="1001" alt="image" src="https://github.com/user-attachments/assets/b0202f94-e72e-4214-aeae-6033896add8d" />

## 12. APPLICATIONS

1. Digital audio systems.
2. Signal generation.
3. Data acquisition systems.
4. Digital control systems.
5. Microprocessor-based applications.

## 13. RESULT

Thus, the 4-bit R-2R ladder digital-to-analog converter was designed and simulated using LTspice. The analog output voltage was obtained for different digital input combinations and verified with theoretical calculations.
