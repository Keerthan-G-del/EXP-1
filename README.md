## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | Keerthan G | **Reg. No.:** | 26013052 |
|---|---|---|---|
| **Date:** | 25-11-2026 | **Batch / Section:** | 26ODJ121 |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="1204" height="1600" alt="WhatsApp Image 2026-12-02 at 9 22 27 PM (1)" src="https://github.com/user-attachments/assets/ef2e02ca-e759-4930-9c46-9dad1a9b89ca" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1204" height="1600" alt="WhatsApp Image 2026-12-02 at 9 22 26 PM (2)" src="https://github.com/user-attachments/assets/d7c96d0d-e68d-4311-a6f0-644fa56c933d" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation
<img width="1920" height="1080" alt="Screenshot (12)" src="https://github.com/user-attachments/assets/554bde1f-ad45-419c-a73c-9e0d0287ce74" />



**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1920" height="1080" alt="Screenshot (8)" src="https://github.com/user-attachments/assets/f091bf36-0da8-4d54-bcb9-b1e210cc6598" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |  |  |  | | |
| Practical | | | | | |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | | | | | | |
| Practical | | | | | | |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.




**Figure 5:** KVL calculation
<img width="1600" height="1204" alt="WhatsApp Image 2026-12-02 at 9 22 26 PM" src="https://github.com/user-attachments/assets/a97e8cb8-a628-4cd9-ab89-9814a882f068" />
<img width="1600" height="1204" alt="WhatsApp Image 2026-12-02 at 9 22 25 PM (2)" src="https://github.com/user-attachments/assets/7704637c-f850-43f7-ac7f-838480f5de64" />
### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.



**Figure 6:** KCL calculation
<img width="1600" height="1204" alt="WhatsApp Image 2026-12-02 at 9 22 25 PM (1)" src="https://github.com/user-attachments/assets/0c6e0c02-6a42-4bad-a264-a1c42567882e" />
<img width="1600" height="1204" alt="WhatsApp Image 2026-12-02 at 9 22 25 PM" src="https://github.com/user-attachments/assets/d5bd8518-92e2-42ce-9be5-699dcf3c5c04" />

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
