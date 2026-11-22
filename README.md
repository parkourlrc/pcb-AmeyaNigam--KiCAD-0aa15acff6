# KiCAD
A collection of 50 PCB design projects using KiCad, ranging from basic power supplies to advanced microcontrollers.

# 50 Projects in KiCad

## Project 1: Fixed 5V Power Supply
A simple DC-DC regulator circuit that converts 7V-12V input into a stable 5V output.

### Features:
* **L7805** Linear Regulator
* **GND Plane** for heat dissipation and signal stability
* **LED Indicator** for power status

<img width="1627" height="857" alt="Fixed 5V Linear Power Supply" src="https://github.com/user-attachments/assets/eb353575-24bc-4e21-99f7-2cc09f2eb7af" />

## Project 2: Automatic Night Light
An automatic night light circuit that detects ambient light using an LDR and drives an LED using a BJT transistor switch.

### Features:
* **LDR + Potentiometer** voltage divider for sensitivity control
* **2N3904 NPN BJT** transistor switch
* **LED Indicator** for output

<img width="1627" height="857" alt="Automatic Night Light" src="https://github.com/AmeyaNigam/KiCAD/blob/main/Project_02_Automatic_Night_Light/Project_02_Automatic_Night_Light.png" />

## Project 3: 555 Timer LED Flasher
An astable multivibrator circuit built around an NE555 timer IC that continuously flashes an LED at a set frequency.

* **NE555 Timer IC** configured in astable mode for continuous square-wave oscillation
* **Adjustable Timing Network** using resistors and capacitor 
* **Power Supply Decoupling** and control voltage filtering for stable operation
* **LED Indicator Stage** driven by current-limiting resistor

<img width="1627" height="857" alt="555 Timer IC" src="https://github.com/AmeyaNigam/KiCAD/blob/main/Project_03_555_Timer_Flasher/Project_03_555_Timer_Flasher.png" />

# Project 4: 555 + CD4033B Sequential 7-Segment Counter

A through-hole, DIP-socketed sequential decade counter PCB built in KiCad. An astable **ICM7555xP** timer generates clock pulses that step a **CD4033B** decade counter/driver (`0`–`9`) on a common-cathode **LTS-6980HR** 7-segment display.

## Circuit Overview

- **Clock Generator (`U2` — `ICM7555xP`, DIP-8):** Configured in astable mode.
- **Decade Counter & Driver (`U1` — `CD4033B`, DIP-16):** Advances on each rising clock edge from `U2` pin `3` (`OUT`) into `U1` pin `1` (`CLOCK`).
- **Display & Current Limiting (`AFF1` — `LTS-6980HR`):** Common-cathode 7-segment display with common-cathode pins (`3` and `8`) tied to `GND`. Segment outputs `a`–`g` (`U1` pins `10, 12, 13, 9, 11, 6, 7`) each connect through an individual `470 Ω` resistor (`R1`–`R7`) to the corresponding display segment (`7, 6, 4, 2, 1, 9, 10`), with `DP` (pin `5`) left unconnected.
- **Power Input & Protection (`J1`, `D8`):** 2-pin header (`J1`) feeding an `1N5819` reverse-polarity protection diode (`D8`) ahead of the supply rail.

<img width="1627" height="857" alt="CD4033B Single Digit Led Timer" src="https://github.com/AmeyaNigam/KiCAD/blob/main/Project_04_CD4033B_Single_Digit_Led_Timer/Project_04_CD4033B_Single_Digit_Led_Timer.png" />
