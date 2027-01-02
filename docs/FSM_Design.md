
# FSM Design – Battery Protection Controller

## 1. Project Objective

To design a digital logic controller that demonstrates how a battery protection system can respond to abnormal operating conditions using a Finite State Machine (FSM).

## 2. Input Signals

| Input | Description |
|---|---|
| V_LOW | Simulated low-voltage condition |
| T_HIGH | Simulated high-temperature condition |
| CRITICAL | Simulated critical fault |
| RESET | Clears the fault when conditions are safe |

## 3. State Encoding

| State | Q1 | Q0 |
|---|---|---|
| NORMAL | 0 | 0 |
| WARNING | 0 | 1 |
| FAULT | 1 | 0 |
| UNUSED | 1 | 1 |

## 4. State Behaviour

- NORMAL: No abnormal condition is detected.
- WARNING: Low voltage or high temperature activates the warning LED.
- FAULT: A critical fault activates the fault LED and buzzer and disables relay enable.

## 5. Fault Latching

The FAULT state remains active even after the critical input returns to zero.

The controller returns to NORMAL only when RESET is activated and all fault conditions are inactive.

## 6. Output Signals

| Output | Behaviour |
|---|---|
| Yellow LED | Indicates WARNING |
| Red LED | Indicates FAULT |
| Buzzer | Sounds during FAULT |
| Relay enable | Disabled during FAULT |

## 7. Simulation

The circuit was designed and tested using EWsim with two D flip-flops and combinational logic gates.

Different input combinations were tested to observe state transitions, warning indication, fault latching and reset behaviour.

## 8. Limitation

This is a digital logic simulation using manually controlled inputs. It does not directly measure battery voltage or temperature and is not a validated physical battery protection system.
