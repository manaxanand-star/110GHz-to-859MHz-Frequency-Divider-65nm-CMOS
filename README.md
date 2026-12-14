
# 110 GHz to Sub-1 GHz Frequency Divider in 65 nm CMOS

![Technology](https://img.shields.io/badge/Technology-65nm%20CMOS-blue)
![Tool](https://img.shields.io/badge/Simulation-Cadence-red)
![Domain](https://img.shields.io/badge/Domain-RF%20%26%20Analog%20IC%20Design-green)
![Division Ratio](https://img.shields.io/badge/Division%20Ratio-128%3A1-orange)

## Overview

This project focuses on the design and simulation of a high-frequency divider chain for D-band Phase-Locked Loop (PLL) applications using 65 nm CMOS technology.

The designed frequency divider converts a 110 GHz input signal into a sub-1 GHz output signal suitable for the Phase-Frequency Detector (PFD) of a PLL.

The architecture combines three Injection-Locked Frequency Dividers (ILFDs) and four Current-Mode Logic (CML) dividers, achieving an overall frequency division ratio of 128:1.

## Project Objectives

- Design a high-frequency divider chain operating at a nominal input frequency of 110 GHz.
- Achieve a sub-1 GHz output frequency.
- Implement distributed-LC injection-locked frequency dividers.
- Implement high-speed CML-based divide-by-2 circuits.
- Characterize the locking range of ILFD stages.
- Verify the complete cascaded architecture using Cadence simulations.

## Design Specifications

| Parameter | Specification |
|---|---|
| CMOS Technology | 65 nm |
| Application | D-Band PLL |
| Nominal Input Frequency | 110 GHz |
| Target Input Range | 100–120 GHz |
| Target Output Range | 0.78–1.2 GHz |
| Theoretical Output | 859.375 MHz |
| Simulated Final FFT Peak | 850 MHz |
| Total Division Ratio | 128:1 |
| Number of Stages | 7 |
| ILFD Stages | 3 |
| CML Stages | 4 |
| Simulation Environment | Cadence |

## System Architecture

```mermaid
flowchart TD
    A[110 GHz Input] --> B[ILFD Stage 1]
    B -->|55 GHz| C[ILFD Stage 2]
    C -->|27.5 GHz| D[ILFD Stage 3]
    D -->|13.75 GHz| E[CML Stage 1]
    E -->|6.875 GHz| F[CML Stage 2]
    F -->|3.4375 GHz| G[CML Stage 3]
    G -->|1.71875 GHz| H[CML Stage 4]
    H --> I[859.375 MHz Nominal Output]
```

The overall frequency division ratio is:

**N = 2³ × 2⁴ = 128**

**Output Frequency = 110 GHz / 128 = 859.375 MHz**

## Circuit Design

### 1. Injection-Locked Frequency Divider (ILFD)

The first three stages employ a distributed-LC oscillator architecture with lower-node injection to achieve frequency division at millimeter-wave frequencies.

Key design concepts:

- Distributed-LC resonator architecture
- Cross-coupled NMOS oscillator
- Lower-node injection mechanism
- Negative resistance and oscillation startup
- Nonlinear frequency mixing
- Injection locking and phase synchronization
- Resonant frequency tuning
- Phase and gain conditions
- Locking-range characterization

The ILFD section achieves a division ratio of 8:1.

**110 GHz → 55 GHz → 27.5 GHz → 13.75 GHz**

### 2. Current-Mode Logic (CML) Frequency Divider

The remaining four stages employ differential CML-based master-slave latch circuits.

Key design concepts:

- Differential current steering
- Master-slave latch architecture
- Cross-coupled regenerative feedback
- High-speed switching
- Resistive load and bias-current considerations
- Output swing and timing analysis

The CML section achieves a division ratio of 16:1.

**13.75 GHz → 6.875 GHz → 3.4375 GHz → 1.71875 GHz → 859.375 MHz**

## Simulation Methodology

The complete frequency divider chain was designed and simulated in Cadence.

The verification methodology includes:

- Transistor-level schematic design
- Transient analysis
- Fast Fourier Transform (FFT) analysis
- Resonant frequency tuning
- Input-frequency sweeps
- Locking-range characterization
- Complete seven-stage cascaded simulation
- Inter-stage loading and waveform analysis

## Simulation Results

| Stage | Input Frequency | Theoretical Output | Simulated FFT Peak |
|---|---:|---:|---:|
| ILFD 1 | 110 GHz | 55 GHz | 55 GHz |
| ILFD 2 | 55 GHz | 27.5 GHz | 27.5 GHz |
| ILFD 3 | 27.5 GHz | 13.75 GHz | 13.5–14 GHz |
| CML 1 | 13.75 GHz | 6.875 GHz | 6.85–6.9 GHz |
| CML 2 | 6.875 GHz | 3.4375 GHz | 3.45 GHz |
| CML 3 | 3.4375 GHz | 1.71875 GHz | 1.7 GHz |
| CML 4 | 1.71875 GHz | 859.375 MHz | 850 MHz |

The complete cascaded simulation demonstrates frequency division from 110 GHz to approximately 850 MHz.

The simulated final FFT peak agrees with the theoretical output frequency of 859.375 MHz within the FFT resolution.

## Locking-Range Analysis

| Parameter | ILFD Stage 1 | ILFD Stage 3 |
|---|---:|---:|
| Nominal Input | 110 GHz | 27.5 GHz |
| Lower Locking Edge | 95 GHz | 24 GHz |
| Upper Locking Edge | 111 GHz | 28 GHz |
| Absolute Locking Range | 16 GHz | 4 GHz |
| Fractional Locking Range | 15.5% | 15.4% |

The simulated locking ranges demonstrate the feasibility of distributed-LC ILFD architectures for high-frequency division.

Further optimization is required to achieve complete coverage of the specified 100–120 GHz input band.

## Key Achievements

- Designed a seven-stage RF frequency divider chain in 65 nm CMOS.
- Achieved an overall frequency division ratio of 128:1.
- Demonstrated frequency division from 110 GHz to approximately 850 MHz through circuit simulation.
- Implemented distributed-LC ILFD and differential CML architectures.
- Obtained fractional locking ranges of approximately 15% for ILFD stages 1 and 3.
- Verified frequency division using full-cascade transient and FFT simulations.
- Analyzed inter-stage loading and circuit design limitations.

## Tools and Technologies

- Cadence
- 65 nm CMOS Technology
- Analog and RF Integrated Circuit Design
- Millimeter-Wave Circuit Design
- LC Oscillators
- Injection-Locked Frequency Dividers
- Current-Mode Logic
- Phase-Locked Loops
- Transient Analysis
- FFT and Frequency-Domain Analysis

## Future Improvements

- Extend the locking range to cover the complete 100–120 GHz input band.
- Optimize transistor dimensions and resonant tank parameters.
- Complete locking-range characterization of the remaining stages.
- Perform input-amplitude sweeps.
- Evaluate final-stage output swing and edge rate.
- Compare distributed-LC and conventional-LC ILFD architectures.

## Project Documentation

- [Detailed Project Report](Frequency_Divider_Report.pdf)
- [Project Presentation](Frequency_Divider_Presentation.pptx)

## References

1. B.-Y. Lin and S.-I. Liu, "Analysis and Design of D-Band Injection-Locked Frequency Dividers," IEEE Journal of Solid-State Circuits, vol. 46, no. 6, pp. 1250–1264, June 2011.

2. B. Razavi, "A Study of Injection Locking and Pulling in Oscillators," IEEE Journal of Solid-State Circuits, vol. 39, no. 9, pp. 1415–1424, September 2004.

## Author

**Manax Anand**

Indian Institute of Technology Gandhinagar (IITGN)



---

This repository documents an academic circuit design and simulation project. All reported project results are simulation-based and do not represent fabricated-silicon measurements.

