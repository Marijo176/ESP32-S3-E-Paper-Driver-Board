
# ESP32-S3 E-Paper Driver Board

<p align="center">
  <img src="images/pcb-3d-top.png" height="300">
  <img src="images/pcb-3d-bottom.png" height="300">
</p>

## Overview

Custom ESP32-S3-based E-paper display driver board designed in KiCad for low-power display applications, wireless connectivity, and embedded system development.
The board is specifically designed for the Good Display GDEY029T94 2.9-inch E-paper display, featuring a resolution of 296 × 128 pixels, an SSD1680 controller, and a 24-pin FPC interface.
Display datasheet: https://files.seeedstudio.com/wiki/Other_Display/29-epaper/GDEY029T94.pdf

## Hardware Features

* ESP32-S3-WROOM-1-N8R8 module
* USB-C interface for power supply and native USB programming
* USBLC6-2SC6 USB ESD protection
* TPS62162 3.3 V / 1 A synchronous buck converter
* 24-pin, 0.5 mm pitch E-paper FPC connector
* External E-paper boost converter and negative charge pump
* MicroSD card interface with card detection
* Shared SPI bus with independent chip-select signals
* Dedicated I2C and UART expansion headers
* GPIO expansion header
* BOOT and RESET push buttons
* Power and programmable status LEDs

## E-Paper Driving Circuit

The board includes an external power conversion circuit controlled by the E-paper display controller to generate the required positive and negative driving voltages.

* Si1308EDL switching MOSFET
* 47 µH boost inductor
* MBR0530 Schottky diodes
* 2.2 Ω current-sense resistor
* External boost converter and negative charge pump
* Dedicated GDR and RESE connections
* PREVGH and PREVGL voltage rails
* SPI-based display communication

## PCB Specifications

| Parameter | Specification |
|---|---|
| PCB layers | 4 |
| PCB thickness | 1.6 mm |
| Input voltage | 5 V via USB-C |
| Logic voltage | 3.3 V |
| Voltage regulator | TPS62162 |
| Maximum regulator output current | 1 A |
| Target USB differential impedance | 90 Ω |
| Design software | KiCad |

## PCB Layer Stackup

| Layer | Function |
|---|---|
| F.Cu | Component placement, signal and power routing |
| In1.Cu | Dedicated ground plane |
| In2.Cu | 3.3 V power plane and local ground reference |
| B.Cu | Signal and power routing |

## PCB Layout

<p align="center">
  <img src="images/pcb-layout.png" width="80%">
</p>

## Schematic

### Main Schematic

<p align="center">
  <img src="images/schematic1.png" width="100%">
</p>

### E-Paper Driving Circuit

<p align="center">
  <img src="images/schematic2.png" width="100%">
</p>


