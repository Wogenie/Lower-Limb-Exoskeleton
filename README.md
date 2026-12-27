# Lower-Limb Exoskeleton

A design project exploring a wearable lower-limb exoskeleton intended to assist human walking and help reduce fatigue. The concept is organized around five core functions: sensing user motion, processing control information, providing actuator assistance, supporting the leg mechanically, and maintaining user safety.

> **Project status:** The currently documented work describes the system concept and its functional decomposition. Specific component selections, detailed mechanical dimensions, control algorithms, prototype implementation, and experimental results should be added as they are finalized.

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [System Architecture](#system-architecture)
- [Functional Subsystems](#functional-subsystems)
- [Concept of Operation](#concept-of-operation)
- [Design Considerations](#design-considerations)
- [Development and Testing Plan](#development-and-testing-plan)
- [Current Status](#current-status)
- [Repository Structure](#repository-structure)
- [Safety Notice](#safety-notice)

## Project Overview

A lower-limb exoskeleton is a wearable mechanical system designed to work alongside the user's legs. In this project, the intended system detects leg movement and user intent, processes the collected information through a controller, and uses motors or other actuators to provide assistive torque. A supporting mechanical frame holds the device in position, while a safety function monitors loading and helps prevent harmful operation.

The system concept takes two main inputs:

- **Human leg motion:** movement information used to understand the user's motion and intent.
- **Electrical power:** energy supplied by a battery to operate the system's electronic and assistive components.

The intended outputs are assisted walking and reduced physical fatigue. These are design goals, not yet reported experimental outcomes.

## Objectives

- Develop a system concept that can detect lower-limb movement and user intent.
- Process motion information to determine an appropriate level of assistance.
- Apply assistive torque through motors or actuators.
- Provide a mechanical structure that supports and attaches the device to the leg.
- Include safety functions for monitoring loads and reducing the risk of harm.
- Establish a foundation for future prototyping and controlled evaluation.

## System Architecture

The following diagram summarizes the functional concept. It describes intended information and energy flow; it does not imply that a specific sensor, controller, actuator, or control algorithm has already been selected.

```mermaid
flowchart LR
    A[Human leg motion] --> B[Motion sensing]
    P[Battery power] --> C[Control and power system]
    B --> C
    C --> D[Assistance decision]
    D --> E[Motors / actuators]
    E --> F[Assistive torque]
    G[Mechanical support frame] --- F
    H[Safety monitoring] -. monitors load / operation .-> C
    H -. safety intervention .-> E
    F --> I[Assisted walking goal]
    G --> I
```

## Functional Subsystems

| Subsystem | Main responsibility | Design description |
|---|---|---|
| Motion sensing | Detect leg movement and user intent | Sensors provide motion-related information to the control process. The exact sensor types and placement are to be specified. |
| Control process | Determine the required assistance | A controller processes sensor data and decides the assistance level. The control method and hardware are to be documented. |
| Assistance mechanism | Provide assistive torque | Motors or other actuators generate the torque intended to support walking. Actuator type, transmission, torque range, and joint configuration remain to be specified. |
| Mechanical support | Support and secure the device | A mechanical frame supports the leg and provides the structure for mounting the system components. Materials, dimensions, adjustability, and attachment details remain to be specified. |
| Safety system | Monitor loads and help prevent harm | Safety functions monitor system loading and operation. Specific sensors, limits, emergency-stop behavior, and fail-safe responses must be defined and tested. |
| Power supply | Supply operating energy | A battery is identified as the system's power input. Battery chemistry, voltage, capacity, protection, and power-management design remain to be specified. |

## Concept of Operation

1. **User movement:** The user begins a leg movement.
2. **Motion detection:** Sensors detect relevant movement and information related to user intent.
3. **Control processing:** The controller processes the sensor information and determines an assistance level.
4. **Actuator assistance:** Motors or actuators apply the commanded assistive torque.
5. **Mechanical support:** The frame holds the device in position and transfers the intended support to the leg.
6. **Safety monitoring:** The safety function monitors loading and operation and should prevent or stop unsafe behavior according to defined limits.
7. **Intended result:** The system aims to support walking and reduce user fatigue.

The exact timing, gait phases, control strategy, and coordination between joints will depend on the final mechanical and electronic design.

## Design Considerations

The following topics should guide detailed design and be resolved before any human testing:

- **Biomechanical alignment:** The exoskeleton's mechanical joints and attachment points must be aligned appropriately with the user's anatomy.
- **User comfort and fit:** The structure should accommodate the intended users without excessive pressure, restriction, or unwanted movement.
- **Assistance control:** Assistance should be appropriate to the user's movement and should not oppose natural motion unexpectedly.
- **Mechanical loading:** The frame, joints, fasteners, and transmission should be designed for expected loads with suitable safety factors.
- **Electrical safety:** Battery wiring, power electronics, insulation, overcurrent protection, and thermal behavior must be considered.
- **Fail-safe behavior:** The system should have a defined response to sensor failure, communication loss, controller faults, excessive load, and power loss.
- **Maintainability:** Components should be accessible for inspection, adjustment, and replacement.

## Development and Testing Plan

A practical development sequence is:

1. **Requirements definition:** Identify intended users, walking-assistance goals, operating conditions, constraints, and safety requirements.
2. **Concept and system design:** Define the mechanical arrangement, sensing approach, control architecture, actuator concept, and power system.
3. **Detailed design:** Complete mechanical drawings, electrical schematics, component specifications, and control logic.
4. **Prototype development:** Build and integrate the mechanical, electrical, and control subsystems.
5. **Bench testing:** Verify sensing, actuator response, power behavior, load monitoring, and emergency-stop functions without a user attached.
6. **Controlled evaluation:** Only after appropriate engineering, risk, and institutional review, evaluate fit, motion assistance, stability, and usability under qualified supervision.

### Suggested evaluation measures

No measured results are currently documented in the available project material. When testing is performed, useful measures may include:

- Motion-sensor accuracy and repeatability.
- Controller response time and stability.
- Actuator torque and response characteristics.
- Mechanical strength and structural deflection under defined loads.
- Safety-monitoring response under fault and overload conditions.
- Battery operating time and power consumption.
- User comfort, fit, and walking-related measures during an approved evaluation.

All measurements should be reported with the test setup, conditions, and limitations.

## Current Status

The project material currently establishes the user need and the system's five principal functions:

- Sense user motion.
- Process information and decide the assistance level.
- Provide assistance using motors or actuators.
- Support the leg with a mechanical frame.
- Monitor loading and support safe operation.

The following information should be added as the design progresses:

- Selected sensors and their locations.
- Actuator and transmission specifications.
- Supported joint(s) and degrees of freedom.
- Mechanical materials, dimensions, and CAD drawings.
- Controller hardware, firmware, and control algorithm.
- Battery and power-management specifications.
- Prototype photographs, test procedures, and measured results.

## Repository Structure

The layout below is a suggested organization. Adapt it to match the actual files in the repository.

```text
lower-limb-exoskeleton/
├── README.md
├── docs/
│   ├── system-architecture/
│   ├── mechanical-design/
│   ├── electronics/
│   └── testing/
├── cad/
├── electronics/
├── firmware/
├── software/
└── tests/
```

## Safety Notice

This repository documents an engineering design project. It is not evidence that the system is clinically validated, certified, or safe for unsupervised use. Do not attach or operate an unvalidated powered prototype on a person. Human testing should only take place after a documented risk assessment, appropriate mechanical and electrical safeguards, and approval and supervision by qualified personnel.

---

**Author:** Wogenie L. S.  
**Project:** Lower-Limb Exoskeleton  
**Documentation status:** Initial README based on the project's functional-decomposition diagram; update this file as hardware, software, and test details are confirmed.

