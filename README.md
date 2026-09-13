# USB Subsystem 

This folder contains the USB subsystem schematic for the Pico 2 motherboard.

## Overview

The USB interface is designed for the Raspberry Pi Pico 2 operating as a **USB device**. The external Raspberry Pi/companion computer acts as the **USB host**.

The subsystem contains:

- USB-C USB 2.0 receptacle
- USB ESD protection using USBLC6-2SC6
- USB D+ and D− signal connections
- CC1 and CC2 pull-down resistors
- VBUS and GND connections
- Interface to the Pico 2 module through a 4-pin connector

## USB Interface

| Signal | Description |

| VBUS   | USB bus power |
| USB_DP | USB D+ data line |
| USB_DM | USB D− data line |
| GND    | Ground |

The Pico 2 interface is terminated through a 4-pin connector:

**VBUS, USB_DP, USB_DM, GND**

## ESD Protection

A USBLC6-2SC6 TVS/ESD protection device is included on the USB interface to provide ESD protection for the USB data lines and VBUS.

## CC Configuration

CC1 and CC2 are connected to GND through **5.1 kΩ pull-down resistors**, configuring the USB-C port as a USB device/UFP.