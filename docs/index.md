---
title: Welcome
tags:
- ras304
- team103
---
<center>
<font size= "6">Walker Knaggs Datasheet</font><br>
as part of<br>
<font size= "8"> 2 Degree of Freedom Robotic Arm</font><br>
for<br>
<font size= "5"> Team 103 </font><br>

**Submission: December 12 2026**
</center>

## Other Pages
- [Block Diagram](https://wknaggs.github.io/wknaggs_RAS304_F26/01-Block-Diagram/Block-Diagram/)
- [Component Selection](https://wknaggs.github.io/wknaggs_RAS304_F26/02-Component-Selection/Component-Selection/)
- [Bill of Materials](https://wknaggs.github.io/wknaggs_RAS304_F26/03-BOM/BOM/)
- [Schematic and PCB](https://wknaggs.github.io/wknaggs_RAS304_F26/04-Schematic/schematic/)
- [Power Budget](https://wknaggs.github.io/wknaggs_RAS304_F26/05-Power-Budget/Power-Budget/)
- [Microcontroller Code](https://wknaggs.github.io/wknaggs_RAS304_F26/06-microcontroller-code/Code/)
- [Hardware 2.0](https://wknaggs.github.io/wknaggs_RAS304_F26/07-Hardware%20V2.0/Hardware2.0/)
- [Resources](https://wknaggs.github.io/wknaggs_RAS304_F26/08-Resources/Resources/)

## Introduction

This datasheet documents the design of the motor controller subsystem that I built for Team 103's robotic arm. It is meant to give a reader everything needed to understand, build, and test the subsystem: the design plan, the parts chosen and why, the power requirements, the schematic and PCB, the microcontroller code, and what I would change in a second revision.

### Project Summary

Team 103's project is a small 2 degree of freedom robotic arm. The arm needs motor controllers for precise movement, encoders for position feedback, a microcontroller for computation, and a way to drive the motors. An additional subsystem adds safety by monitoring the system and protecting the motor controller and the user. The software ties these subsystems together, since letting the microcontrollers communicate allows the system to account for the angle of each motor and the temperature of the components.

The full project, including the other subsystems and the software proposal, is in the [team report](https://ras304-f26-103.github.io/).

### My Contribution

My contribution is the motor controller subsystem. A PIC Curiosity Nano microcontroller receives commands from the main controller and generates PWM signals for two H-bridges, which drive the two DC motors that move the arm joints. An LM7805 regulator supplies 5V to the microcontroller and H-bridge logic from a barrel jack power input, and a fuse protects the board.


To find the part of the datasheet you are interested in:

- To see how the subsystem fits into the larger design, review the [Block Diagram](https://wknaggs.github.io/wknaggs_RAS304_F26/01-Block-Diagram/Block-Diagram/).
- To see why each major part was chosen, review the [Component Selection](https://wknaggs.github.io/wknaggs_RAS304_F26/02-Component-Selection/Component-Selection/) page.
- To review the details of the material used to construct the subsystem, review the [BOM](https://wknaggs.github.io/wknaggs_RAS304_F26/03-BOM/BOM/) section.
- To see the circuit and the board layout, including the ECAD files and Gerbers, review the [Schematic and PCB](https://wknaggs.github.io/wknaggs_RAS304_F26/04-Schematic/schematic/) page.
- To see the power requirements and expected battery life, review the [Power Budget](https://wknaggs.github.io/wknaggs_RAS304_F26/05-Power-Budget/Power-Budget/).
- To see the code that runs the subsystem, review the [Microcontroller Code](https://wknaggs.github.io/wknaggs_RAS304_F26/06-microcontroller-code/Code/) page.
- To see what I would change in a next revision, review the [Hardware 2.0](https://wknaggs.github.io/wknaggs_RAS304_F26/07-Hardware%20V2.0/Hardware2.0/) page.
- To download the project files, including the MPLAB X project and the CAD and 3D print files, review the [Resources](https://wknaggs.github.io/wknaggs_RAS304_F26/08-Resources/Resources/) page.