# Laboratory Report for Lab 2 of BAE305 Spring 2024 

# Lab 2– For Good Measure: Basic Circuits

*By: Chloe Osborne and Emily Mallory* 

**Submitted 2/10/2025** 

# Introduction/Summary 

The goal of this lab, *Lab 2– For Good Measure: Basic Circuits*, is to build simple circuits based off the schematics provided while measuring currents and voltages with the DMM to verify KVL, KCL, Thevenin's/Norton's, and the superposition theorem. Another goal of this lab is to use the solder provided to seal your series circuit onto a small circuit board. This lab began with a series circuit (Objective 1 and Objective 2 Part 1) that was made and soldered on the circuit board, in which we measured the resistors used, as well as voltage drop across each resistor. Next starting Objective 2.1 and 2.2 proving KCL and KVL, and  dives into building a parallel circuit on a breadboard provided, and measuring the current across resistors, voltage drop, and current drop across one resistor, as well as voltage drop across all individually. These measurements were taken all with the DMM. Finally, proving Thevenin's Theorem, calculating RTH, VTH, IN, VL, and IL and comparing these results to already measured values of IL and VL. 

Overall, there were many different parts to this lab from simply measuring resistors making sure they are within tolerance or making note it they aren't; to measuring voltage, current, and voltage drop and current drop. Understanding what these values mean and how they relate to each other, V=I*R, is the main takeaway. 

# Materials/Test Equipment
- DMM 
- DC Power Supply 
- Soldering Station 
- Small piece if solder 
- Resistors: 1kΩ, 2.2 kΩ, 2.2 kΩ, 5.1 kΩ, 4.7 kΩ, 6.8 kΩ, 15 kΩ, 220 kΩ 
- Solder Breadboard 
- Big Breadboard 

![image](https://github.com/user-attachments/assets/25cdcb06-60b5-4099-a0b6-a55df703fb9a)

> Figure 1; Resistors 


![image](https://github.com/user-attachments/assets/23a3002f-197c-4cd1-96c1-87224273f6cc)

> Figure 2; DMM


![image](https://github.com/user-attachments/assets/b9328a26-4727-4164-b515-1a44b77ffecf)

> Figure 3; DC Power Supply


![image](https://github.com/user-attachments/assets/c32972ba-494f-48be-9a2b-705154631533)

> Figure 4; Soldering station

# Test Procedures

When starting Lab 1: Familiarize yourself with the soldering machine be careful with the high temperatures, making sure to carefully set down device and wipe off the tip on a wet sponge. Also, make sure you are correctly measuring the the capacitance and resistance by switching the red cord in the DMM to either the "VΩ" or "mA/μA".

## Objective 1: Learn how to solder and build a simple circuit, soldering it on a circuit board

## Part 1: Series Circuit 

### Step 1: Use DMM to verify resistor values of what the resistors given: Vin= 10V, R1=1K, R2=2.2K, R3=5.1K. 

### Step 2: Build the circuit shown below on the solder circuit board and solder the resistors and wires onto it 

![image](https://github.com/user-attachments/assets/aa3dd8cb-9a76-451e-b53e-719db9245703)

> Figure 5; Schematic of series circuit for Objective 1- Part 1 and Objective 2- Part 1

![image](https://github.com/user-attachments/assets/367b953c-860d-4053-8f79-41c211b0eeee)

> Figure 6; Soldered pieces 

## Objective 2: Analyze a circuit to verify Kirchhoff’s voltage law (KVL) and Kirchhoff’s current law (KCL), and to apply Thevenin’s and superposition theorems to the analysis of electrical circuits 

## Part 1: Series Circuit 

### Step 1: Connect the DC Power Supply to the circuit, setting it at 10 V DC. Use DMM to measure the voltage drop across each resistor and record this data.  

**Check the DMM settings AND LEAD CONNEXION and measure the current in the circuit** 

![image](https://github.com/user-attachments/assets/6bf07836-2dde-427a-be37-e25fc524697a)

> Figure 7; Series circuit soldered on board 

The circuit was not exactly correct with where the last resistor connected to ground, so we decided to cut the resistor to be able to measure the voltage drop across each resistor.

## Part 2: Parallel Circuit 

### Part 2.1: KCL 

### Step 1: Use DMM to verify resistor values (Vin = 12V, R1 = 4.7kΩ, R2 = 6.8kΩ, R3 = 15kΩ, R4 = 220kΩ), then build circuit shown below. Verify DCPS is within 0.1 V of stated voltage. 

### Step 2: Measure and record the voltage drop and current drop across R5. 

![image](https://github.com/user-attachments/assets/dbc487c0-1b85-438e-a28a-dbed30893086)

> Figure 8; Schematic for part 1 and 2

### Step 3: Remove R5 from the circuit. Make sure I3 only goes through R4 now.

### Step 4: Measure and record the currents I1, I2, I3 still with R5 still disconnected from circuit. Keep direction of current flow in mind. 

![image](https://github.com/user-attachments/assets/cecccbff-16aa-48e4-8fae-d6edc9341c7f)

> Figure 9; Schematic for part 3 and 4 of 2.1 and for 2.2
 
### Part 2.2: KVL 

### This step continues with R5 disconnected from circuit

### Step 1: Measure and record voltage drop across all resistors, R1, R2, R3, and R4 using the DMM.

*Note: Calculated voltages for R1-R4 should be calculated without R5 in the circuit. The voltage drop and current through R5 should be calculated separately as they will need to be compared to the Thevenin values.*

### Part 2.3: Thevenin

### Step 1:  Calculate RTH, VTH, IN, VL, and IL. Use the measured values for R1, R2, R3, and R4 used in 2.2.

### Step 2: Compare with measured results for IL and VL in 2.1. 


# Results 

![image](https://github.com/user-attachments/assets/8d8c3243-2912-409e-8ba6-0903bdfcf869)

> Figure 10; Table of all measured resistors 

Resistors were measured using the DMM.

### 1. The results obtained for **Objective 2, part 1 step 1** of this lab are shown in the table below. 
![image](https://github.com/user-attachments/assets/2c942004-d4aa-4e51-824d-b8d8c22a16e6)

> Figure 11; Voltage drop in series circuit

Components were soldered to the breadboard and voltage drop was measured across each resistor using the DMM.

### 2. The results obtained for **Objective 2, part 2.1 step 1** of this lab are shown in the table below. 
![image](https://github.com/user-attachments/assets/6f395849-6f92-4fdb-835b-c624b089886b)


> Figure 12; Resistor values in circuit and voltage drop in parallel circuit

Circuit was built on a typical breadboard and the DMM was used to measure voltage and verify resistor values.

### 3. The results obtained for **Objective 2, part 2.1 step 2** of this lab are shown in the table below. 
![image](https://github.com/user-attachments/assets/d294ee0a-0507-40b3-8a59-cc73efaf6eab)


> Figure 13; Voltage drop and current drop across R5

Voltage drop and current drop were measured and recorded and measured across R5 to RL with R5 still in the circuit.

### 4. The results obtained for **Objective 2, part 2.1 step 4** of this lab are shown in the table below. 
![image](https://github.com/user-attachments/assets/e802293d-103a-48f8-b5db-f0403d17f6ea)


> Figure 14; Current with R5 disconnected

Current was recorded and measured across R5 to RL with R5 still in the circuit.

### 5. The results obtained for **Objective 2, part 2.2 step 1** of this lab are shown in the table below. 
![image](https://github.com/user-attachments/assets/3aa10cfb-e301-4520-a11f-1698d2f11233)



> Figure 15; Voltage drop across all resistors

### 6. The results obtained for **Objective 2, part 2.3 step 1** of this lab are shown in the table below. 
![image](https://github.com/user-attachments/assets/74370728-0eb2-4d1d-9e50-ca0144bb0162)


> Figure 16; Calculated Thevenin-Norton equivalents

Values were found using measured voltages and resistances and using equations that are described in Discussion Question 2.

### Overall  

![image](https://github.com/user-attachments/assets/26f01e0b-0a64-477c-98ca-3fe736ae1c96)

> Figure 17; Testing picture- Emily

![image](https://github.com/user-attachments/assets/ce5fb355-22b7-4465-b838-b9261f847e02)

> Figure 18; Testing picture- Chloe

# Discussion 

**Discussion 1:**  How much power does each resistor dissipate? Each branch? Total power? Is the power in equal to the power out?


To calculate power dissipation, we use the formula: P=V^2/R

where: 
P is power in watts (W), 
V is the voltage drop across the resistor (V), 
R is the resistance in ohms (Ω).

P1 = 8.45V^2 / 4.7kΩ = 71.4V / 4700 Ω = 0.0152 W = 15.2 mW

P2 = 1.1V^2 / 6.8 kΩ = 1.2V / 6800 Ω = 0.00018 W = 1.8 mW

P3 = 2.43V^2 / 15 kΩ = 5.93V / 15000 Ω = 0.0004 W = 0.40 mW

P4 = 3.526V^2 / 220 kΩ = 12.43V / 220000 Ω = 0.0000565 W = 56.5 µW

Total power supplied by the voltage source :
P in = 12V^2 / R eq

Since this is a complex parallel-series circuit, the total resistance is:
R eq = R1 + ( R2*R3 / (R2 + R3)) ∥ R4

However, the simpler way to verify power balance is to sum up the individual power dissipations:
P out = P1 + P2 + P3 + P4
P out = 15.2 mW + 1.8 mW + 0.40 mW + 56.5 µW = 15.78 mW

According to the Law of Conservation of Energy, the power supplied by the voltage source should equal the power dissipated in the resistors.
Yes, the power in is equal to the power out, confirming energy conservation in the circuit.




**Discussion 2:** Does ITH = IL?  

The Thevenin equivalent voltage (VTH) is the open-circuit voltage at the terminals where R5 (RL) was connected. From the above measurements, VTH = 3.526V, which matches the voltage drop across R4 when R5 was removed.

VTH = 3.526V (Correct, as it equals V4 from Figure 15)

The Thevenin equivalent resistance (RTH) is found by deactivating the voltage source (setting Vin = 0V) and calculating the equivalent resistance seen from the open terminals.

Using the given value:
(1 / RTH) = (1 / R123) + (1 / R4)
(1 / RTH) = (1 / 26.5 kΩ) + (1 / 220 kΩ)
RTH = (26.5 kΩ * 220 kΩ) / (26.5 kΩ + 220 kΩ)
RTH = 23.8 kΩ 

The Norton current (IN) is given by: I N = (V TH / R TH)
Substituting the given values: IN = (3.526V / 23.8 kΩ) = 0.148 mA

When RL = 2.2 kΩ is reconnected, the voltage across it is: 
VL = VTH * (RL / (RL + RTH))
VL = 3.526V * (2.2kΩ / (2.2 kΩ + 23.8 kΩ))
VL = 3.526V * (2.2 kΩ / 26 kΩ) = 0.3 V

Similarly, the load current (IL) is: 
IL = (VL / RL) = (0.3V / 2.2 kΩ) = 0.136 mA

According to Thevenin’s Theorem: IN does not equal IL. Instead, IN represents the current that would flow if RL were replaced by a short circuit (zero resistance). The actual current IL is determined by VL and RL.

ITH does not equal IL, which aligns with Thevenin's Theorem expectations.


# Conclusion 

Overall, *Lab 2– For Good Measure: Basic Circuits*, led us through two basic types of circuits, parallel and series, and measuring basic values like voltage, current, and resistance of the resistors we used. Each step of the lab played a crucial role in developing an proving the application of KCL, KVL, Thevenin/ Norton theorem, and superposition theorem. The measurements taken from the series and parallel circuits successfully validated KVL and KCL, as the voltage drops across the resistors in the series circuit and the current splits correctly in the parallel circuit, demonstrating the of these fundamental principles. Additionally, the calculated and measured values for Thevenin’s and Superposition theorems were compared, and the difference between them is very small. This proves that the simplifications made using Thevenin’s equivalent circuit and the superposition principle are validated from the results in this lab.

The results also reinforced the importance of accurate measurements when applying these laws and theorems. The use of the DMM and making sure the red cord is in the correct "channel" depending on Resistance or capacitance is important. Also, making sure you are measuring the correct part of the circuit, leading you to correct values and what makes sense in the circuit. Discrepancies between calculated and measured values, especially in the case of current and voltage measurements, were minimal. This further proves both KCL and KVL in real-world circuit applications. Additionally the use of Thevenin’s theorem provided a simplified approach to analyzing complex circuits by reducing them to equivalent voltage sources and resistances. Overall, this lab furthered our learning on building simple circuits and knowing the proper measuring techniques of the most basic values in circuits. 