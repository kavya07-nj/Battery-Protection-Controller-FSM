
# FSM State Transition Table

## 1. State Definitions

| State | Q1 | Q0 |
|---|---|---|
| NORMAL | 0 | 0 |
| WARNING | 0 | 1 |
| FAULT | 1 | 0 |
| UNUSED | 1 | 1 |

## 2. Combined Warning Condition

W = V_LOW OR T_HIGH

If either V_LOW or T_HIGH is HIGH, the warning condition becomes active.

## 3. State Transition Table

| Present State | CRITICAL | W | RESET | Next State |
|---|---:|---:|---:|---|
| NORMAL | 0 | 0 | X | NORMAL |
| NORMAL | 0 | 1 | X | WARNING |
| NORMAL | 1 | X | X | FAULT |
| WARNING | 0 | 0 | X | NORMAL |
| WARNING | 0 | 1 | X | WARNING |
| WARNING | 1 | X | X | FAULT |
| FAULT | 0 | 0 | 0 | FAULT |
| FAULT | 0 | 0 | 1 | NORMAL |
| FAULT | 0 | 1 | X | FAULT |
| FAULT | 1 | X | X | FAULT |

**X = Don't care**

## 4. Priority of Conditions

1. CRITICAL has the highest priority and sends the controller to FAULT.
2. V_LOW or T_HIGH causes the WARNING state when no critical fault is present.
3. A critical fault remains latched even after the critical input returns LOW.
4. RESET clears the fault only when CRITICAL, V_LOW and T_HIGH are all LOW.

## 5. Key Observation

The controller uses two D flip-flops to remember its current state. The next-state logic determines the next state based on the current state and input conditions.
