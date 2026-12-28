
# FSM-Based Battery Protection Controller

**Project Status:** In Progress

## 1. Project Overview

This project focuses on designing a digital logic-based battery protection controller using a Finite State Machine (FSM).

The controller monitors simulated battery-condition signals and determines the appropriate operating state. Depending on the detected conditions, it operates in one of three states: NORMAL, WARNING, or FAULT.

The project is being developed and tested using EWsim.

## 2. Problem Statement

Battery-powered systems require protection against abnormal operating conditions.

For example:
- Low battery voltage can affect battery operation.
- Excessive temperature can create unsafe operating conditions.
- Critical faults may require the connected load to be disconnected.

This project explores how digital logic and sequential circuits can be used to implement a controller that responds to these conditions.

## 3. Project Objectives

- Understand and implement a Finite State Machine.
- Design a three-state control system.
- Understand the role of combinational and sequential logic.
- Use flip-flops to store the current state.
- Simulate warning and fault-handling behaviour.
- Understand basic digital control-system architecture.

## 4. System Inputs

The controller uses four digital inputs.

| Input | Description |
|---|---|
| V_LOW | Indicates a low-voltage warning condition. |
| T_HIGH | Indicates a high-temperature warning condition. |
| CRITICAL | Indicates a critical fault. |
| RESET | Requests a system reset. |

The inputs are represented using digital switches in the simulation.

**Logic convention:**
- 0 = Condition not detected.
- 1 = Condition detected.

These switches simulate the outputs of sensing and protection circuits. Physical voltage and temperature sensors are not implemented at this stage.

## 5. System Outputs

| Output | Purpose |
|---|---|
| RELAY_EN | Controls the simulated load connection. |
| WARN_LED | Indicates a warning condition. |
| FAULT_LED | Indicates a critical fault. |
| BUZZER | Provides a fault indication. |

## 6. Finite State Machine Design

The controller is designed around three operating states.

### NORMAL
- No warning or critical fault is detected.
- Load operation is permitted.
- Warning and fault indicators remain OFF.

### WARNING
- Low-voltage or high-temperature warning is detected.
- Warning indicator is activated.
- Load remains connected in this simplified design.

### FAULT
- A critical fault is detected.
- Load is disconnected.
- Fault LED and buzzer are activated.
- The controller remains in FAULT until a valid reset is requested.

### State Transition Rules

| Current State | Input Condition | Next State |
|---|---|---|
| NORMAL | No warning or fault | NORMAL |
| NORMAL | V_LOW or T_HIGH | WARNING |
| NORMAL | CRITICAL | FAULT |
| WARNING | Warning clears | NORMAL |
| WARNING | Warning remains | WARNING |
| WARNING | CRITICAL | FAULT |
| FAULT | Reset requested and all conditions safe | NORMAL |
| FAULT | Otherwise | FAULT |

A critical fault has priority over a warning condition.

## 7. State Encoding

Binary encoding is selected for the three states.

| State | Q1 | Q0 |
|---|---|---|
| NORMAL | 0 | 0 |
| WARNING | 0 | 1 |
| FAULT | 1 | 0 |

The number of flip-flops required for binary state encoding is calculated using:

n = ceiling(log2(N))

Where:
- n = Number of flip-flops.
- N = Number of states.

For three states:

n = ceiling(log2(3)) = 2

Therefore, two flip-flops are required.

D flip-flops have been selected as the planned state-storage elements because the next-state logic can directly drive their D inputs.

## 8. Planned Components

| Component | Purpose |
|---|---|
| Digital switches | Simulate input signals |
| Logic gates | Implement decision-making logic |
| D flip-flops | Store FSM state bits |
| LEDs | Indicate operating conditions |
| Buzzer | Indicate critical faults |
| Relay output | Represent load disconnection |

## 9. Development Progress

### Completed
- Identified the battery protection problem.
- Defined project objectives.
- Identified the four digital inputs.
- Defined the expected outputs.
- Studied NORMAL, WARNING and FAULT states.
- Prepared the state encoding.
- Studied different types of flip-flops.
- Selected D flip-flops for the planned FSM implementation.
- Placed the four digital input switches in EWsim.

### In Progress
- Understanding D flip-flop operation.
- Designing the next-state logic.
- Implementing the FSM using digital components.

### Pending
- Complete the circuit implementation.
- Connect the sequential logic.
- Implement output control.
- Test all state transitions.
- Record simulation results.

## 10. Testing Plan

The following cases will be tested after circuit implementation:

1. Normal operating conditions.
2. Low-voltage warning.
3. High-temperature warning.
4. Critical fault detection.
5. Critical fault persistence after the input clears.
6. Reset request while a fault is active.
7. Valid reset after all fault conditions clear.

Expected and observed results will be documented after simulation.

## 11. Limitations

- This is a digital logic simulation, not a complete commercial Battery Management System (BMS).
- Physical voltage and temperature sensing circuits are not implemented.
- Digital switches are used to simulate sensor signals.
- The design does not demonstrate real battery protection or safety certification.

## 12. Future Improvements

- Complete the FSM circuit.
- Develop and verify the state-transition logic.
- Add simulation test results.
- Explore microcontroller-based implementation.
- Study how actual sensing and protection circuits interface with a controller.

---

**Project Type:** Digital Electronics / FSM Design  
**Simulation Platform:** EWsim  
**Status:** In Progress
