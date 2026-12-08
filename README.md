## Hey, I'm Nico.

**Electrical Engineer · Embedded Software Engineer · Hardware Developer**

I've been programming embedded systems since 11th grade. My first project was a little calculator with a 16×2 character LCD. Things have escalated a bit since then.

<img src="./assets/waves.svg" alt="Reference sine wave and modulated audio signal" width="100%">

### Professional background

- M.Sc. in Electrical Engineering
- 7+ years of professional engineering experience
- Embedded software development and hardware/software integration
- FPGA development and hardware design
- Semiconductor testing, measurement and verification

---

### Technical background

**Core languages**

![C](./assets/badges/c.svg)
![C++](./assets/badges/cpp.svg)
![Assembly](./assets/badges/asm.svg)
![VHDL](./assets/badges/vhdl.svg)
![Python](./assets/badges/python.svg)
![Bash](./assets/badges/bash.svg)

**Embedded & hardware**

![ARM](./assets/badges/arm.svg)
![STM32](./assets/badges/stm32.svg)
![MSP430](./assets/badges/msp430.svg)
![ATmega](./assets/badges/atmega.svg)
![PIC](./assets/badges/pic.svg)
![FPGA](./assets/badges/fpga.svg)
![KiCad](./assets/badges/kicad.svg)

**Personal projects & experimentation**

![Rust](./assets/badges/rust.svg)
![C#](./assets/badges/csharp.svg)
![LaTeX](./assets/badges/latex.svg)
![Local AI](./assets/badges/local-ai.svg)

| Area | Technologies & interests |
|---|---|
| Software | C, C++, Assembly, Python, Bash, Embedded Linux, RTOS |
| Embedded systems | ARM Cortex-M, STM32, TI MSP430, AVR ATmega, Microchip PIC, device drivers, interrupts, DMA |
| Interfaces & debugging | SPI, I²C, I²S, UART, CAN, DMX, SWD, JTAG |
| Laboratory | Multimeters, oscilloscopes, logic analyzers, spectrum analyzers |
| Digital hardware | FPGA, VHDL, Xilinx, Vivado |
| Electronics | Analog, digital and mixed-signal circuit design |
| Hardware development | Schematics, PCB layout, KiCad, prototyping, board bring-up |
| Audio engineering | DSP, synthesis, audio electronics, Eurorack |
| Test engineering | Automated testing, measurement, debugging and verification |
| Systems engineering | Software architecture, system theory, mathematical modelling and simulation |
| Development tools | Git, SVN, CI/CD, Jenkins, Jira, DevOps, AI-assisted development |
| Personal projects & experimentation | Rust, C#, LaTeX, local AI |

---

### OSCΛRIA AUDIO

<a href="https://www.oscaria-audio.com">
  <img src="https://www.oscaria-audio.com/assets/Website.png" alt="Oscaria Audio" width="180">
</a>

My independent project at the intersection of electronics, software, sound and design.

- Eurorack synthesizer modules
- Analog and digital audio electronics
- Custom hardware and PCB development
- Firmware and digital signal processing
- Audio software and industrial design

[![Modules](./assets/badges/modules.svg)](https://www.oscaria-audio.com/modules/)
[![KARON](./assets/badges/karon.svg)](https://www.oscaria-audio.com/karon/)
[![Taktwerk RTOS](./assets/badges/taktwerk.svg)](https://www.oscaria-audio.com/taktwerk-rtos/)
[![Lab Notes](./assets/badges/notes.svg)](https://www.oscaria-audio.com/lab_notes/)

[www.oscaria-audio.com](https://www.oscaria-audio.com)

---

### How I work

- I like understanding things from first principles.
- I tend to think in systems rather than individual components.
- I enjoy combining ideas from engineering, mathematics, music and design.
- I prefer experimenting, building and measuring over making assumptions.
- I care about aesthetics, usability and technical quality.
- If a tool doesn't exist, I like building my own.

---

### Selected Engineering Projects

A selection of my independent engineering and research projects at the intersection of embedded systems, electronics, software architecture, digital signal processing and applied mathematics.

My focus is on modular architectures, reusable software components, hardware-independent implementations, mathematical modelling and systematic verification.

Most source repositories are currently private.

#### KARON - Audio-Based Firmware Update System

*Embedded Systems · Communication Theory · Applied Mathematics · Software Architecture*

- Portable bare-metal A/B bootloader for microcontrollers, enabling firmware updates over standard analog audio connections without additional communication hardware.
- Development of KIM (KARON Invariant Modulation), a communication architecture derived from research into spectral modulation, signal-space geometry, amplitude and phase invariants, differential signalling and channel coding.
- Real-time fixed-point signal processing, adaptive clock recovery, software-based resampling, layered error detection and Reed-Solomon forward error correction.
- Transmission at 12 kbit/s on an ARM Cortex-M0, reducing full firmware update time from approximately 84 minutes to 95 seconds compared to the original 4-FSK implementation.
- Transactional firmware management with A/B slots, trial boots, automatic rollback, recovery mechanisms and power-loss-aware state management.
- Modular, hardware-independent architecture designed for portability across microcontrollers, reusable communication components and integration into multiple embedded products.
- Python-based tooling for audio encoding, firmware packaging, independent decoding, mathematical simulation and automated verification.
- Extensive mathematical derivations, reproducible experiments, technical research papers, host-based regression tests, Renode simulation and physical hardware testing.

**Technologies:** C, Python, ARM Cortex-M, STM32, DSP, Fixed-Point Arithmetic, Coding Theory, CMake, Renode

**Status:** v0.1.0 pre-release - hardware-tested development candidate, ongoing communication research and product integration.

---

#### Cross-Project Engineering Infrastructure

*Software Engineering · Developer Tooling · Quality Assurance · AI-Assisted Development*

- Development of a shared engineering infrastructure for embedded systems, hardware products, audio software and reusable software libraries.
- Standardised software architecture, coding conventions, interface contracts, real-time requirements, architecture decision records and release processes.
- Automated verification pipelines integrating unit tests, mathematical reference models, static analysis, sanitizers, regression testing and cross-platform builds.
- Dependency-aware test selection, reproducible verification environments and fingerprint-based reuse of valid test results.
- Custom Python tooling for project configuration, repository management, compliance checks, technical documentation and development automation.
- Structured AI-assisted engineering workflows with shared agent configurations, specialised review agents, automated safeguards and human-controlled engineering decisions.
- Local development dashboard providing repository status, GitHub integration, project activity, verification results and storage management.
- Separation of engineering infrastructure from product and library repositories, ensuring independent builds, portability and publication-ready source code.

**Technologies:** Python, Git, GitHub, CI/CD, CMake, Clang-Tidy, Sanitizers, Claude Code, Windows, macOS

**Status:** Operational engineering infrastructure used across multiple active projects - continuous development and cross-project integration.

---

#### Real-Time Audio Analysis Module

*Mixed-Signal Hardware · Embedded DSP · Real-Time Software*

- Custom Eurorack instrument for low-frequency phase analysis, stereo compatibility and signal cancellation measurement.
- Analog and mixed-signal circuit design, custom PCB development and modular bare-metal STM32F0 firmware.
- Dual-channel signal acquisition at 48 kHz, DMA-based data processing, fixed-point IIR filtering, mid/side analysis, correlation measurement and real-time OLED visualisation.
- Second-generation architecture planned around an STM32G-series microcontroller, TFT graphics, reusable DSP components and KARON firmware updates.

**Technologies:** C, ARM Cortex-M, STM32, ADC, DMA, I²C, DSP, KiCad, CMake

**Status:** Hardware prototype and functional firmware - engineering review and second-generation development.

---

#### Programmable Clock and Groove Generator

*Real-Time Systems · Algorithm Development · Embedded Hardware*

- Standalone Eurorack instrument for rhythmic synchronisation, groove generation and precise trigger sequencing.
- Deterministic event scheduling, internal and external clock synchronisation, phase-aligned transitions, swing, humanisation and probabilistic rhythmic algorithms.
- Mathematical modelling, interactive simulation and modular software architecture with hardware-independent timing and rhythm algorithms.
- Custom STM32G-series hardware, electronic schematics and planned integration of KARON for audio-based firmware updates.

**Technologies:** C, STM32G, ARM Cortex-M, Real-Time Scheduling, Timers, KiCad, Mathematical Modelling

**Status:** Software implementation under test - schematic design completed, hardware development and verification ongoing.

---

#### Experimental Software Synthesizer

*Modern C++ · Digital Signal Processing · Audio Software Architecture*

- Monophonic drone synthesizer combining wavetable synthesis, modal resonators, physical modelling and generative modulation.
- Custom DSP algorithms including FFT-based spectral processing, feedback delay networks, Karplus-Strong synthesis, spectral freezing and nonlinear audio effects.
- Framework-independent C++20 audio engine, reusable DSP library and separation of signal processing, application logic and JUCE integration.
- Allocation-free audio processing, numerical stability analysis, deterministic regression testing, sanitizers and cross-platform verification, with future embedded portability in mind.

**Technologies:** C++20, JUCE, VST3, FFT, DSP, CMake, Python, Windows, macOS

**Status:** Functional VST3 and standalone application - active development and DSP architecture refinement.

---

#### Embedded Real-Time Operating System for Audio

*Operating Systems · Embedded Rust · Computer Architecture*

- Lightweight preemptive RTOS designed for deterministic, low-latency embedded audio applications.
- Priority-based scheduling with 32 priority levels, O(1) task selection, round-robin execution, priority inheritance, software timers, event flags and message queues.
- Original C implementation for ARM Cortex-M4, including low-level context switching, interrupt-safe task coordination and resource-conscious kernel design.
- Currently exploring embedded Rust through a separate `no_std` kernel implementation, ARM assembly integration, hardware abstraction, modular kernel profiles and automated cross-compilation.

**Technologies:** C, Rust, ARM Assembly, Cortex-M0/M4, STM32, RTOS, QEMU, GitHub Actions

**Status:** Existing C kernel - experimental Rust implementation and operating system architecture research in progress.

---

### Beyond engineering

| Area | Interests |
|---|---|
| Music | Electronic music production, DJing, modular synthesis |
| Design | Graphic design, industrial design, visual aesthetics |
| Games | Game design, worldbuilding, game development |
| Science | Mathematics, physics, system theory |
| DIY | Electronics, instruments and audio hardware |
| Amateur radio | Class A licence, callsign DB7SN, RF technology |
| Travel & culture | Couchsurfing, cultural exchange, meeting people from around the world |

I obtained my Class A amateur radio licence mainly out of curiosity and an interest in radio technology, although I'm not currently active on the air.

---

### Currently exploring

- Audio software and DSP architectures
- Mathematical modelling and system simulation
- AI-assisted engineering, coding agents and development workflows
- Experimental software and game development

Most of my projects are private for now.
