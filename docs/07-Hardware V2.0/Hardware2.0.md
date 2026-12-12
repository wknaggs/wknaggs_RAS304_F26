---
title: Hardware 2.0
tags:
- ras304
- hardware-2.0
---

## Overview

For a second revision of the motor controller subsystem. The first board worked electrically, but several footprint spacing problems made it difficult to assemble and test, and the software and mounting hardware were only basic. This revision fixes the PCB footprints, adds custom CAD and 3D printed parts, expands the microcontroller code, and adds buttons to make debugging faster. 

## PCB Footprint Spacing Fixes

The biggest problem with the first board was footprint spacing. The H-Bridges and the fuse had pads that did not line up with the physical part, which meant pins had to be bent or wires used as an in between for connections to the board. Some pins such as the H-Bridges were also placed so close together that there was little room to solder or probe them making them prone to having a short.

The lesson from this revision is that a footprint should always be double checked when measuring the physical part. A few minutes of checking would have imporoved the functionality of the board greatly.

## CAD and 3D Printing

More time would be spent on CAD in this revision. The first prints did not fit well and had poor tolerances, so the parts would be changed in several ways, adjusted for tolerances, and reprinted until the fit was correct.


## Code Updates

The code could be expanded beyond basic PWM output. Such as a more complex system using a canbus to allow for multiple motors to be controlled off of only a few pins. These changes would make the motor controller have greater functionality and be able to be expanded upon more easily.

## Debug Buttons

In Hardware 2.0, pushbuttons would be added to the board to make testing easier. The buttons could be manual control of each output to the motors allowing for each pin's output to be tested individually. Each button would be read as an input on the microcontroller with a pull-up or pull-down resistor, and the code would debounce the input to prevent false presses. These buttons would allow each motor and H-bridge to be tested separately from the main controller, which would make finding faults much faster.

## Conclusions

Hardware 2.0 would be easier to build, easier to test, and more reliable than the first revision. Fixing the footprints would remove the assembly problems, the 3D printed parts would improve the mechanical fit, and the new code and debug buttons would make problems faster to find and fix.

