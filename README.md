# Mecanum Wheel Bot Project

## Project Overview
This project constructs an omni-directional, RC-controlled robot prototype, built around an Elegoo UNO R3 microcontroller and a chassis that I designed and 3D printed.

<p align="center">
<img src="docs-mecanum/images/mecanum_cover.png" alt="Mecanum bot" width="500">
</p>

## 🚀 Current Objectives (Proof of Concept)
The immediate focus is on mastering the foundational elements of robotics. The core objective is to build a highly reliable proof-of-concept capable of precise manual operation. This phase concentrates on validating the mechanical integrity, the power flow (Buck Converter and Li-po system), and achieving robust, responsive RC control.

## 🤖 Future Vision: Autonomous Vision
The ultimate aspiration for this platform is to evolve into an autonomous waste collection system (a robotic trash picker). To achieve this, the next phase requires integrating advanced features such as a camera, computer vision libraries, and AI software to enable self-locating, object recognition, and targeted movement.

![CirKit Diagram](docs-mecanum/images/crikit_diagram.png)

## ⚙️ System Description
The robot's function relies on the interaction between the microcontroller, the control inputs, and the motive hardware.

**1. Control System:**
The **RC Transmitter** sends wireless commands to the **FS-IA6 RC Receiver**. The **Elegoo Uno R3** reads these inputs and interprets them to determine the desired movement (e.g., forward, reverse, turn).

**2. Movement System:**
The Uno R3 sends control signals to the **L298N Motor Drivers**. These drivers manage the power from the **12V Li-po Battery** and distribute it to the four **DC Geared Motors**. The motors spin the **Mecanum wheels**, enabling omni-directional movement commanded by the RC input.

**3. Power Flow:**
Power is supplied by the **Li-po battery**. A **buck converter** steps down the voltage to a stable 5V, which provides reliable power to the Uno R3 and other logic components. The **3D Printed Chassis** ensures structural integrity.

![Motor Wiring Diagram](docs-mecanum/images/mecanum_wiring.png)
*Figure 2: Schematic showing the connectivity of the Uno R3, L298N drivers, and the 12V power supply. This illustrates the current RC control circuit.*

## ⚙️ Hardware (Bill of Materials - BOM)
The following components were used to achieve omni-directional movement and RC control:

| Component           | Model/Spec             | Quantity | Purpose                        |
| :------------------ | :--------------------- | :------- | :----------------------------- |
| **Microcontroller** | Elegoo Uno R3          | 1        | Core processing unit           |
| **Motors**          | DC Geared motor        | 4        | Wheel drive                    |
| **Wheels**          | Mecanum wheel          | 4        | Omni-directional movement      |
| **Motor Driver**    | L298N Motor Driver     | 2        | Controls motor power/direction |
| **Receiver**        | FS-IA6 RC Receiver     | 1        | Receives wireless commands     |
| **Transmitter**     | RC Transmitter         | 1        | Manual input device            |
| **Power Regulator** | Buck Converter (to 5V) | 1        | Stepping down main power       |
| **Power Source**    | 12V Li-po 2200mAh      | 1        | Robot power supply             |
| **Chassis**         | 3D Printed Chassis     | 1        | Structural frame               |

## ✅ Next Steps
*   Full Source Code Repository Setup
*   Autonomous function
