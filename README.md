# Pico2 Mother Board

Team Tiburon (NIT Rourkela) AUV training mainboard, a cut-down version of the STM32H723 mainboard built around a **Raspberry Pi Pico 2 (RP2350)** module. KiCad 10 project.

## Overview

- Power: 2 x 4S LiPo, OR-ed with LM5050 ideal diodes, with an INA226 current/voltage monitor on a 0.5 mOhm BVR shunt.
- Thrusters: 8 x Blue Robotics Basic ESC, driven by a PCA9685 PWM expander and switched through P-FET high-side switches with a hardware kill switch.
- Sensors: BNO085 IMU, Bar30 and SEN0257 pressure sensors, leak sensor, Teledyne Wayfinder DVL (RS-232 via MAX3232), microSD (SPI).
- Other: 3 arm servos, WS2812B RGB LEDs, 12 V solenoid (torpedo), 3.3 V to 5 V UART to the Arduino Mega.
- The 5 V rail comes from an external buck converter; it is not generated on this board.
- The Pico is programmed and talks to the Raspberry Pi over its own micro-USB. There is no USB-C subsystem on this board.

## Schematic sheets

| Page | File | Contents |
|---|---|---|
| 1 | `Pico2_Mother_Board.kicad_sch` | Pico 2, BNO085, INA226, RGB LEDs, connectors, reset |
| 2 | `LM5050_Powerboard.kicad_sch` | Battery OR-ing, XT60 inputs, buck feed |
| 3 | `switchingcircuit.kicad_sch` | Thruster high-side switches, kill switch, ESC headers |
| 4 | `PCA.kicad_sch` | PCA9685 PWM for ESC1-8 |
| 5 | `Logic_converter.kicad_sch` | TXS0102 UART level shifter to the Arduino Mega |
| 6 | `DVL.kicad_sch` | MAX3232 RS-232 to the DVL |
| 7 | `SD_Card.kicad_sch` | microSD, SPI mode |
| 8 | `Solenoid_PiPower.kicad_sch` | Solenoid low-side driver, and Pi power option A (USB-C port from 5V_IN); option B (fused BATTERY+ tap) is on the LM5050 sheet |

## Project libraries

- `Tiburon.kicad_sym`: custom symbols (IRFS7730-7P).
- `IRFS7730-7PPBF.pretty`, `esc_supply.pretty`, `4754/`, `BVR-Z-R0005-1.0/KiCad/`: footprint and symbol libraries for parts not in the KiCad stock libraries.
