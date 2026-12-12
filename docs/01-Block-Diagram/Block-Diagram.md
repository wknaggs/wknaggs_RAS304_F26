---
title: Individual Block Diagram
tags:
- ras304
- block-diagram
---

## Overview

A block diagram is an extremely helpful tool in the engineering process as it is a rough representation of the wiring and general idea of a project. It can be used to help pick components as well as build a software plan, and can be used to create prototypes and schematics. It is one of the most fundamental steps during the engineering process as the steps after it build upon it.

This diagram has been updated for the final design. It shows the motor controller subsystem as designed and assembled for the PCB: a barrel jack power input, a fuse and LM7805 regulator, the Curiosity Nano microcontroller, and two H-bridges driving two DC motors. 

![Block Diagram Motor Control](MotorControlBlockDiagramWalker.png)
**Figure 01:** Showing the updated motor controller subsystem block diagram.

## How Each Block Meets the Team Requirements

* **Power input (barrel jack):** Provides the external supply for the subsystem so the arm can run independently of a computer. This supports the requirement that the subsystem be powered from a single external source.
* **Fuse (1.5A):** Protects the board and the user if a motor stalls or a short occurs. This supports the safety requirement for the system.
* **Voltage regulator (LM7805):** Steps the supply voltage down to 5V for the Curiosity Nano and the H-bridge logic, while the motor supply bypasses it. This keeps the sensitive electronics within their rated voltage range, as shown in the power budget.
* **Main controller board input:** Sends the desired motion to the Curiosity Nano. This supports the requirement that the subsystems communicate so the system can account for motor angle and component temperature.
* **Curiosity Nano (microcontroller):** Reads the commands from the main controller and generates the PWM signals for each motor. This supports the precise movement requirement for the 2 degree of freedom arm.
* **H-bridges (x2):** Take the low power PWM and direction signals and switch the higher voltage and current the motors need. Using one per motor allows each joint to be controlled and reversed independently.
* **DC motors (x2):** Actuate the two joints of the arm, meeting the movement requirement.
* **Encoder headers:** Recieves and provides data to the other boards allowing for temperature readings, motor control from the central controller, and other data transmission such as emergency stops.
* **Status LED and test points:** Allow quick confirmation that the board is powered and give places to probe signals during testing and debugging.

## Resources

The block diagram image and the source files used to create it are available as a Zip folder [*here*](Block_Diagram_Source.zip).