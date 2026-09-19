# FPGA-Based Galaxian Platform

![galaxian-cover](/assets/galaxian.png)

A collection of FPGA projects developed as part of the *Programmable Hardware* course using VHDL, AMD/Xilinx Vivado, Vitis, MicroBlaze, AXI4, and *High-Level Synthesis* (HLS).

The repository documents the complete development of a hardware/software platform capable of running a simplified version of the classic arcade game **Galaxian** on a Xilinx Artix-7 FPGA.

The work covers the entire FPGA design flow:

- RTL design in VHDL
- Functional simulation
- Logic synthesis
- FPGA implementation
- Hardware validation
- Custom IP development
- AXI4 peripheral design
- Hardware/software co-design
- VGA graphics generation
- Embedded software development
- Hardware debugging with Integrated Logic Analyzer (ILA)
- HLS

# Hardware platform

- Digilent Nexys4 DDR
- Xilinx Artix-7 XC7A100T FPGA
- VGA Display
- Wireless PSX Controller
- MicroBlaze Soft Processor

![nexys](/assets/nexys-4-ddr-2.png)

# Technology Stack

## Hardware

- VHDL
- AXI4-Lite
- Block RAM (BRAM)
- VGA Video Interface
- UART
- System ILA

## Software

- Embedded C
- Bare-Metal Applications
- Xilinx Drivers

## Development Tools

- Vivado 2023.1
- Vitis IDE 2023.1
- Vitis HLS 2023.1
- XSIM

# Project Evolution

```text
PR1 ─> Binary to BCD Decoder
PR2 ─> Programmable Pulse Generator
PR3 ─> VGA Controller + Graphics Engine
PR4 ─> AXI Platform + MicroBlaze
PR5 ─> Galaxian Game Software
PR6 ─> Hardware Debugging with ILA
PR7 ─> High-Level Synthesis + PSX Controller
```

# Practice 1 - Binary to Seven-Segment Decoder

## Goal

This part consisted on to design and validate a complete FPGA module capable of converting an 8-bit binary value into its decimal representation and displaying it on the seven-segment displays available on the Nexys4 DDR board.

## Components

1. *bin2bcd*: Binary-to-BCD converter using the Double Dabble algorithm.

2. *bcd2sseg*: BCD-to-seven-segment decoder.

3. *sseg2disp*: Display multiplexing controller.

4. *pr1hp*: Top-level module integrating all blocks.

![p1-arch](/assets/p1-arch.png)

## Key Skills

- VHDL RTL Design
- Combinational Logic
- Functional Simulation
- FPGA Constraints
- FPGA Validation
- IP Packaging

# Practice 2 - Programmable Pulse Generator

## Goal

Design a parameterizable pulse generator and integrate it into a MicroBlaze-based platform.

## Components

1. *pulsegen*: Generates periodic output pulses using a programmable frequency divider.

2. *pr2hp*: Top-level pulse generator module.

3. *pr2hp_v1_0*: Custom reusable IP core.

![p1-arch](/assets/p2-arch.png)

## Additional Work

- MicroBlaze Integration
- UART Communication
- GPIO Control
- Embedded C Programming
- Hardware Validation using Logic Analyzer

# Practice 3 - VGA Video Controller

## Goal

Implement a complete VGA subsystem capable of generating video timing signals and rendering graphical objects.

## Components

1. *vgacontroller*

      Generated:

      - HSYNC
      - VSYNC
      - Visible Area Detection
      - Pixel Coordinates

      Resolution:

      - 1024×576 @ 64 Hz

2. *graphics*: Pixel renderer capable of displaying next elements using BRAM-based sprite memories:

- Spaceship
- Missile
- Alien formations

3. *pr3hp_v1_0*: Reusable VGA graphics IP.

![p3-arch](/assets/p3-arch.png)

# Practice 4 - AXI-Based Galaxian Platform

## Goal

Transform the VGA graphics engine into a memory-mapped AXI peripheral controlled by a soft processor.

## Components

1. *pr3hpAXI_v1_0*: Custom AXI4-Lite peripheral exposing game object coordinates and status registers.

### Platform Architecture

- MicroBlaze
- IOModule
- AXI Interconnect
- VGA Engine
- Seven-Segment Display Controller

The processor communicates with the game graphics engine through AXI transactions.

![p4-arch](/assets/p4-arch.png)

# Practice 5 - Galaxian Game Software

## Goal

Develop the software layer running on MicroBlaze.

## Features

1. Game State Management

- Start Screen
- Gameplay
- Game Over

2. Game Objects

- Spaceship movement
- Missile firing
- Alien movement
- Collision detection

3. Score System

Alien eliminations are counted and displayed on seven-segment displays.

4. Peripherals

- VGA graphics
- LEDs
- Push buttons
- Switches

![p5-arch](/assets/p5-arch.png)

# Practice 6 - Hardware Debugging

## Goal

Debug the complete Galaxian platform directly on hardware.

## Tools

1. System ILA

Used to monitor:

- AXI transactions
- Interrupt signals
- Internal processor communications
- Game state updates

2. Vivado Logic Analyzer

Used to:

- Define triggers
- Capture waveforms
- Validate hardware/software interaction

This stage provided visibility into the internal FPGA operation during real execution.

![p6-arch](/assets/p6-arch.png)

# Practice 7 - High-Level Synthesis and PSX Controller

## Goal

Develop FPGA IP cores starting from C/C++ descriptions using Vitis HLS.

## HLS Components

1. *pr7hp_enable*: Generates timing signals required for the PlayStation controller communication protocol.

2. *pr7hpAXI_control*: Implements:

      - PSX serial protocol
      - Button decoding
      - AXI register interface

## Wireless PSX Controller Support

The final platform replaces board buttons with a wireless PlayStation-compatible controller.

Supported actions:

- Move ship left
- Move ship right
- Shoot
- Start game
- Enable game

## HLS Workflow

- C Simulation
- C Synthesis
- C/RTL Co-Simulation
- RTL Export
- Vivado Integration

This project demonstrates the migration from traditional RTL design towards modern FPGA development workflows based on High-Level Synthesis.


# Main Learning Outcomes

Through these projects I gained practical experience in:

- FPGA architectures
- VHDL design
- Hardware verification
- AXI4 protocol design
- Custom IP development
- MicroBlaze systems
- Embedded software development
- VGA graphics systems
- Hardware debugging
- HLS-based FPGA design
- Hardware/software co-design

Whole work of laboratories, as well as every session explanation can be found [here](https://alumnosulpgc-my.sharepoint.com/:f:/g/personal/jorge_lopez111_alu_ulpgc_es/En3qfDaW8tJHmzcMxf12VSoBXOkoUHhPXAqgzNTbOvK2wg).

<div align="center">
  <a href="https://eite.ulpgc.es/index.php/es/">
   <img src="https://www.ulpgc.es/sites/default/files/ArchivosULPGC/identidad-corporativa/NuevoLogo/eite_hc.png" width=300>
  </a>
  <a href="https://www.diea.ulpgc.es/">
    <img src="https://www.ulpgc.es/sites/default/files/ArchivosULPGC/identidad-corporativa/NuevoLogo/dingelectronica_hc.png" width=300>
  </a>
</div>
