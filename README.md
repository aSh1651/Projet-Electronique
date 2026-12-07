# OverTrailer — Remote-Controlled Motorized Cart (STM32 & SBUS)

<p align="center">
  <img src="PIC/OVERTRAILER_initial" alt="OverTrailer Project Preview" width="700">
</p>

An embedded electronics and firmware project enabling wireless remote control of a motorized cart ("OverTrailer") driven by hoverboard hub motors, using an STM32L4 microcontroller and a Radiolink SBUS receiver.

![STM32](https://img.shields.io/badge/STM32-03234B?logo=stmicroelectronics&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?logo=c&logoColor=white)
![STM32CubeIDE](https://img.shields.io/badge/STM32CubeIDE-03234B?logo=stmicroelectronics&logoColor=white)
![SBUS](https://img.shields.io/badge/Protocol-SBUS_100kbps-FF7F00)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

**Status:** Functional prototype developed as part of an electronics and embedded systems engineering project, building upon previous work on hoverboard wheel motorization and closed-loop control.

---

## Overview

**OverTrailer** is an embedded control system designed to wirelessly pilot a two-wheeled motorized cart using a Radiolink RC transmitter and receiver. The firmware runs on an **STM32L4** microcontroller (Nucleo board) and decodes incoming 25-byte SBUS frames in real time to control the speed and direction of each hoverboard wheel independently.

The system is able to:
- Receive and parse 16-channel SBUS frames at 100,000 baud (`USART3`)
- Decode left and right joystick positions with configurable neutral deadzones
- Drive left and right hoverboard motor controllers independently via PWM speed signals (`TIM1`) and digital direction pins (`GPIOA`)
- Output real-time channel diagnostics and frame error logs over serial UART (`USART2` at 115,200 baud)

---

## Demonstration

<p align="center">
  <img src="images/demonstration.jpg" alt="OverTrailer Demonstration" width="650">
</p>

> *Demo video available at:* [![Watch the demonstration](images/project-preview.jpg)](https://youtube.com/)

---

## Features

- **Real-Time SBUS Decoding:** Extracts 11-bit channel values (16 channels) from 25-byte SBUS frames starting with header byte `0x0F`.
- **Differential Tank-Style Drive:** Independent control of the left wheel (Channel 3) and right wheel (Channel 2) for forward, reverse, and pivot maneuvers.
- **Deadzone Filtering:** Built-in neutral threshold (`±110` around rest positions `958` and `956`) to prevent unintended motor creep.
- **Hardware PWM Generation:** High-resolution speed control using `TIM1` (`Channel 1` & `Channel 2`, period `65535`, duty cycle `50000`).
- **Serial Diagnostic Console:** Live monitoring of decoded channel values (`CH1`–`CH4`) and frame reception errors via ST-Link Virtual COM Port.
- **Modular C Architecture:** Clean separation between SBUS protocol parsing (`sbus.c/.h`), motor actuation (`roues.c/.h`), and system orchestration (`main.c`).

---

## Hardware

| Component | Model / Specification | Role |
|---|---|---|
| **Microcontroller** | STM32L4 (Nucleo-L476RG) | Main embedded processing unit (80 MHz PLL clock) |
| **RC Transmitter & Receiver** | Radiolink (SBUS output) | Wireless remote control link |
| **Signal Inverter** | NPN Transistor / Logic Inverter | Inverts SBUS signal polarity for STM32 UART |
| **Motors** | 2× Hoverboard Brushless Hub Motors | Propulsion of left and right wheels |
| **Motor Drivers** | Hoverboard ESC / Controller Boards | Power stage driven by PWM speed + direction signals |
| **Power Supply** | 36V Li-Ion Battery Pack + Step-Down | Powers motor drivers and logic electronics |

### Pinout & Main Connections

| STM32L476RG Pin | Peripheral | Connected Component | Function |
|---|---|---|---|
| `PC11` | `USART3_RX` | Radiolink Receiver (via inverter) | SBUS data input (100 kbps, 8E2) |
| `PA8` | `TIM1_CH1` | Right Wheel Driver (Speed) | PWM speed reference |
| `PA9` | `TIM1_CH2` | Left Wheel Driver (Speed) | PWM speed reference |
| `PA10` | `GPIO_Output` | Right Wheel Driver (Dir) | Right wheel direction (`1` = Reverse, `0` = Forward) |
| `PA11` | `GPIO_Output` | Left Wheel Driver (Dir) | Left wheel direction (`1` = Forward, `0` = Reverse) |
| `PA2` / `PA3` | `USART2` (`TX`/`RX`) | ST-Link USB Virtual COM | Debug & serial diagnostics (115,200 bps) |
| `PA5` | `GPIO_Output` | On-board Green LED (`LD2`) | Status / heartbeat indicator |
| `PC13` | `GPIO_EXTI13` | On-board Blue PushButton (`B1`) | User input / mode trigger |
| `PA13` / `PA14` / `PB3` | `SWDIO` / `SWCLK` / `SWO` | ST-Link Debugger | Programming & hardware trace |
| `GND` | Ground | Common Ground | Shared ground reference across MCU, receiver & drivers |
<p align="center">
  <img src="PIC/conf-pins.PNG" alt="Pins configuration" width="700">
</p>
> **Warning:** SBUS uses inverted UART logic (3.3V). Make sure a hardware signal inverter is placed between the Radiolink receiver and `USART3_RX` (unless hardware RX inversion is enabled), and verify that all grounds are connected before powering the 36V motor stage.

---

## Circuit Diagram

<p align="center">
  <img src="PIC/circuit-diagram.png" alt="Circuit Diagram" width="700">
</p>

<p align="center">
  <img src="PIC/pcb_pic_before_welding.png" alt="PCB before welding the other components(resistor and male connectors" width="700">
</p>

---

## Software Requirements

- **STM32CubeIDE** (v1.13 or later) or **arm-none-eabi-gcc** toolchain
- **STM32CubeMX** (optional, `.ioc` configuration included)
- **ST-Link USB Drivers**
- **Serial Terminal** (PuTTY, Tera Term, or STM32CubeIDE built-in console)
- **Git**

---

## Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Asmabenamor-coder/Projet-Electronique.git](https://github.com/Asmabenamor-coder/Projet-Electronique.git)
   cd Projet-Electronique
