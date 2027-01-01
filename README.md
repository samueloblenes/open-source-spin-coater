# Open-Source Spin Coater

A low-cost, open-source spin coater developed for thin-film deposition, experimental nanofabrication, and materials research, featuring closed-loop rotational speed control and a modular hardware architecture.

## Overview

Spin coating is a thin-film deposition technique in which a liquid is distributed across a rotating substrate through centrifugal spreading and solvent evaporation. It is widely used in semiconductor fabrication, photolithography, and materials science research.

This project aims to develop an accessible alternative to commercial laboratory spin coaters using readily available components, custom electronics, and open-source firmware.

The primary design objectives are:

- Precise and repeatable rotational speed control.
- Accessible, low-cost component selection.
- A straightforward user interface.
- Modular electronic and mechanical design.
- Comprehensive documentation to support reproduction and further development.
- Experimental characterization of speed control and thin-film deposition performance.

## Development Status

| Version | Description | Status |
| :--- | :--- | :--- |
| V1 | Non-vacuum spin coater and closed-loop motor controller | Prototype developed; characterization pending |
| V2 | Spin coater with an integrated vacuum-chuck assembly | Preliminary mechanical design; not yet built |

Version 1 focuses on developing and validating the electronic control system and firmware. Version 2 builds upon this platform by introducing vacuum-assisted substrate retention.

---

## Version 1 — Spin Coater Prototype

Version 1 is a simplified spin coater platform intended to establish the electronic architecture, motor control system, and user interface before introducing the additional mechanical complexity of a vacuum chuck.

<!-- Insert photograph of assembled V1 prototype here. -->

### Features

- Raspberry Pi Pico (RP2040) microcontroller.
- Brushless DC motor driven by an electronic speed controller (ESC).
- ESC telemetry for rotational speed feedback.
- Closed-loop PID motor speed control.
- Adjustable RPM setpoint through a rotary encoder.
- 16×2 LCD displaying measured and target rotational speeds.
- Custom controller PCB under development.
- Modular connections for external peripherals.

### System Architecture

The system consists of three main subsystems: power distribution, motor control, and the user interface.

```mermaid
flowchart TD
    P[12 V DC Power Supply] --> ESC[Electronic Speed Controller]
    P --> B[DC-DC Power Converter]
    B --> MCU[Raspberry Pi Pico]
    B --> LCD[16x2 LCD]
    ENC[Rotary Encoder and Push Button] --> MCU
    MCU --> LCD
    MCU -->|Motor Command| ESC
    ESC -->|RPM Feedback| MCU
    ESC --> M[Brushless DC Motor]
    M --> C[Substrate Holder]
```

### Electronics Design

The electronic control system is based on the Raspberry Pi Pico, which interfaces with the motor controller, LCD, and rotary encoder.

A BLHeli_32 electronic speed controller drives the brushless motor. Motor speed feedback is obtained from the ESC and used by the microcontroller to regulate rotational speed.

The custom controller PCB is intended to consolidate the control electronics, distribute power, and provide organized connections for external peripherals.

#### Primary Components

| Component | Function |
| :--- | :--- |
| Raspberry Pi Pico | Microcontroller and control algorithm |
| Brushless DC motor | Rotation of the substrate holder |
| BLHeli_32 ESC | Motor drive and rotational speed feedback |
| DC-DC converter | Logic power supply |
| 16×2 I2C LCD | Operating status and RPM display |
| Rotary encoder | RPM adjustment and user input |
| 12 V DC power supply | Main system power |

#### System Schematic

<!-- Insert system schematic here. -->

#### Controller PCB

<!-- Insert PCB schematic and PCB renders here. -->

### Closed-Loop Motor Control

Unlike an open-loop motor controller, which applies a predetermined motor command, the closed-loop controller continuously compares the measured rotational speed with the desired setpoint.

The rotational speed error is defined as:

$$
e(t)=N_{\mathrm{set}}(t)-N_{\mathrm{measured}}(t)
$$

A PID controller determines the motor control output:

$$
u(t)=K_p e(t)+K_i\int_0^t e(\tau)\,d\tau+K_d\frac{de(t)}{dt}
$$

where:

- $N_{\mathrm{set}}$ is the desired rotational speed.
- $N_{\mathrm{measured}}$ is the measured rotational speed.
- $K_p$ is the proportional gain.
- $K_i$ is the integral gain.
- $K_d$ is the derivative gain.
- $u(t)$ is the motor control output.

```mermaid
flowchart LR
    S[RPM Setpoint] --> E((Σ))
    E --> PID[PID Controller]
    PID --> ESC[ESC]
    ESC --> M[Motor]
    M --> O[Actual RPM]
    O --> F[Speed Feedback]
    F -->|Negative Feedback| E
```

The controller is intended to compensate for changes in motor loading and maintain a consistent rotational speed throughout the coating process.

Controller tuning and quantitative validation are ongoing.

### User Interface

The spin coater is operated through a rotary encoder with an integrated push button and a 16×2 character LCD.

The interface allows the operator to:

- Select the desired rotational speed.
- Initiate spin coating.
- Monitor the measured rotational speed.
- Adjust the target rotational speed.
- Request a stop.

<!-- Insert photographs of the LCD interface here. -->

### Firmware

The firmware is developed using the Arduino-compatible RP2040 environment.

The main firmware functions include:

- Rotary encoder and push-button input processing.
- LCD state management.
- Motor command generation.
- Processing of ESC-derived speed feedback.
- Closed-loop speed regulation.
- Diagnostic logging.
- Motor start and stop management.

Additional development includes controller tuning, verification of fault handling, and validation of the firmware against the final mechanical and electronic assembly.

### Mechanical Design

The Version 1 mechanical assembly provides a platform for developing and experimentally validating the electronic control system without the additional complexity of an integrated vacuum chuck.

<!-- Insert CAD model and mechanical assembly photographs here. -->

### Experimental Characterization

The performance of the spin coater will be evaluated through a series of controlled experiments.

#### Performance Specifications

| Performance Parameter | Result |
| :--- | :--- |
| Validated operating speed range | Pending characterization |
| Rotational speed accuracy | Pending characterization |
| Steady-state speed stability | Pending characterization |
| Controller rise time | Pending characterization |
| Settling time | Pending characterization |
| Percent overshoot | Pending characterization |
| Run-to-run repeatability | Pending characterization |
| Film thickness and uniformity | Pending characterization |
| Total system cost | Pending final BOM |

#### RPM Accuracy

Rotational speed measurements obtained from the ESC will be compared against an independent optical tachometer to evaluate measurement accuracy across the validated operating range.

<!-- Insert RPM accuracy plot here. -->

#### Closed-Loop Step Response

The transient response of the controller will be characterized by recording the measured rotational speed following changes in the RPM setpoint.

The primary performance metrics are:

- Rise time.
- Settling time.
- Percent overshoot.
- Steady-state error.

<!-- Insert PID step response plot here. -->

#### Steady-State Speed Stability

Measured RPM will be recorded over extended periods at several setpoints to characterize rotational speed stability.

<!-- Insert steady-state RPM plots here. -->

#### Repeatability

Identical spin cycles will be repeated to evaluate the consistency of the motor controller and mechanical system.

<!-- Insert repeatability plot here. -->

#### Thin-Film Deposition

Thin-film deposition experiments will be conducted to characterize the relationship between rotational speed and resulting film thickness.

Where suitable measurement instrumentation is available, film uniformity and deposition repeatability will also be evaluated.

<!-- Insert coated substrate photographs and film thickness plots here. -->

Experimental datasets, analysis scripts, and figures will be published as testing progresses.

---

## Version 2 — Vacuum-Chuck Spin Coater

The second development stage introduces a vacuum-assisted substrate retention system, expanding upon the motor control platform developed in Version 1.

> [!NOTE]
> Version 2 is currently a preliminary mechanical design. The vacuum-chuck assembly has not yet been manufactured or experimentally validated.

### Mechanical Concept

The proposed design incorporates a vacuum chuck, rotating assembly, coating chamber, and external vacuum connection within a compact enclosure.

The vacuum system is intended to retain the substrate on the rotating chuck without requiring conventional mechanical clamps.

<p align="center">
  <img src="docs/images/spin%20coater%20preliminary%20design.png" width="75%" alt="Preliminary vacuum-chuck spin coater CAD model" />
</p>

<p align="center">
  <em>Figure 1. Preliminary CAD model of the proposed vacuum-chuck spin coater.</em>
</p>

### Vacuum-Chuck Operating Principle

A pressure differential between the underside of the substrate and the surrounding atmosphere produces a holding force.

The theoretical holding force is approximately:

$$
F=\Delta P A_{\mathrm{eff}}
$$

where:

- $F$ is the theoretical normal holding force.
- $\Delta P$ is the pressure differential.
- $A_{\mathrm{eff}}$ is the effective sealed area.

The actual retention capability depends on the vacuum seal, substrate geometry, friction, pressure stability, and mechanical properties of the chuck.

### Mechanical Assembly

<p align="center">
  <img src="docs/images/spin%20coater%20section%20view.png" width="75%" alt="Cross-sectional view of the vacuum-chuck mechanical assembly" />
</p>

<p align="center">
  <em>Figure 2. Cross-sectional view of the preliminary vacuum-chuck mechanical assembly.</em>
</p>

The proposed mechanical design includes:

- Vacuum-assisted substrate retention.
- Bearing-supported rotating assembly.
- Integrated motor mounting.
- External vacuum connection.
- Coating chamber and protective enclosure.
- Integration with the Version 1 electronic control platform.

### Remaining Design Considerations

Further mechanical development will address:

- Vacuum sealing and leakage.
- Reliability of the rotating vacuum interface.
- Chuck concentricity, balance, and runout.
- Substrate retention and vacuum monitoring.
- Chemical compatibility of mechanical components.
- Integration of guarding and fault protection.
- Manufacturing tolerances and assembly.
- Experimental validation of the mechanical assembly.

The Version 2 CAD models are design concepts and should not be interpreted as a validated, ready-to-use mechanical design.

---

## Repository Structure

The repository will contain the source files and documentation required to reproduce and further develop the project.

```text
open-source-spin-coater/
├── README.md
├── LICENSE_hardware
├── LICENSE_software
│
├── firmware/
│   └── SpinCoater_V1/
│       └── SpinCoater_V1.ino
│
├── hardware/
│   ├── electronics/
│   │   ├── schematics/
│   │   ├── pcb/
│   │   ├── manufacturing/
│   │   └── BOM.csv
│   │
│   └── mechanical/
│       ├── v1/
│       └── v2-vacuum-chuck/
│
├── docs/
│   ├── images/
│   ├── assembly.md
│   ├── operation.md
│   ├── electrical-design.md
│   ├── mechanical-design.md
│   ├── firmware-design.md
│   └── vacuum-chuck-design.md
│
└── testing/
    ├── README.md
    ├── raw-data/
    ├── analysis/
    ├── figures/
    └── test-report.pdf
```

Design files and documentation will be added progressively as the project develops.

## Development Roadmap

### Version 1 — Electronics and Motor Control

- [x] Component selection and system architecture
- [x] Electronics prototype
- [x] LCD and rotary encoder interface
- [x] Motor speed feedback
- [x] Closed-loop motor controller prototype
- [ ] Finalize and verify custom PCB design
- [ ] Manufacture and assemble controller PCB
- [ ] Complete mechanical assembly and guarding
- [ ] Validate rotational speed accuracy
- [ ] Characterize controller transient response
- [ ] Characterize steady-state speed stability
- [ ] Evaluate run-to-run repeatability
- [ ] Conduct thin-film deposition experiments
- [ ] Publish complete build documentation
- [ ] Publish experimental characterization results

### Version 2 — Vacuum-Chuck Integration

- [x] Preliminary vacuum-chuck mechanical design
- [x] Preliminary enclosure and assembly design
- [ ] Finalize mechanical design
- [ ] Manufacture chuck and associated components
- [ ] Integrate vacuum system
- [ ] Validate mechanical assembly and substrate retention
- [ ] Integrate electronic control system
- [ ] Perform experimental characterization

## Safety and Limitations

> [!WARNING]
> This project is an experimental laboratory instrument under development and has not been certified for commercial or unattended operation.

High-speed rotating components, unsecured substrates, electrical systems, and coating chemicals present potential hazards.

Operation requires appropriate mechanical containment, secure substrate retention, an independent power cutoff, and suitable chemical handling controls.

Firmware-based stopping and fault detection are not substitutes for physical safety measures.

All operating limits must be established and verified for the specific mechanical and electrical configuration.

## Acknowledgments

This project builds upon ideas and approaches from existing open-source spin coater projects, including:

- [Maasi](https://github.com/klotzsch-lab/Maasi) — Klotzsch Lab, Humboldt University of Berlin. Inspiration for brushless motor control and ESC-based speed feedback.
- [Blueprint IoT](https://www.youtube.com/watch?v=gWZm44vas9E) — Inspiration for the vacuum-chuck mechanical concept.

## License

This project is distributed under separate hardware and software licenses.

- **Hardware:** [CERN Open Hardware Licence Version 2 — Strongly Reciprocal (CERN-OHL-S-2.0)](LICENSE_hardware)
- **Software and firmware:** [MIT License](LICENSE_software)

## Author

**Samuel O'Blenes**

Nanotechnology Engineering, University of Waterloo

GitHub: [@samueloblenes](https://github.com/samueloblenes)
