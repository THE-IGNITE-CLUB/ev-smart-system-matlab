# EV Supervisory Combined System - PV + BMS + PWM PI Controller

> MATLAB / Simulink based Supervisory Control System for Electric Vehicle (EV)
> with PV source, Battery Management System (BMS), PWM PI Controller and EV Motor Plant.

**Tools Used:** MATLAB R2026a, Simulink
**Model File:** `ev_supervisory_combined_sim.slx`
**Simulation Time:** 1.0 sec

---

## 1. Project Overview

This project simulates a complete EV supervisory system in a single Simulink model.

The system decides when to charge, when to drive, and when to stop based on Battery SOC, BMS health, and PV power availability. It protects the battery from over-charge / over-discharge and controls motor speed smoothly using a PI controller + PWM.

**Flow:**
PV Panel (Sun_Clock) --> BMS Supervisory --> PWM PI Controller --> EV Motor Plant --> Scope

## 2. System Architecture / Block Diagram

### Simulink Model: `ev_supervisory_combined.slx`

| Block | Function |
| :--- | :--- |
| **PV Module** | Generates power from solar input. Input is `Sun_Clock`. Output is PV voltage / current. |
| **BMS_Supervisory** | Brain of the system. Monitors SOC, voltage, current, temperature. Gives `enable`, `charge`, `discharge`, `fault` signals. |
| **PWM_PI_Controller** | Takes `speed_ref` and `actual_speed`, calculates error, PI controller gives duty cycle. Output is PWM signal to motor. |
| **EV_Motor_Plant** | DC Motor model of EV. Takes PWM duty as input, gives actual motor speed as output. |
| **EV_System_Scope** | Displays all 4 main waveforms together for analysis. |
| **Flag_Mux** | Combines all flag signals (enable / fault / charge) into Scope. |

**Signal Flow:**
1. PV generates power
2. BMS checks: Is battery safe? Is SOC within limit?
3. If YES -> BMS sends `enable = 1` to controller
4. PI Controller compares `Ref Speed` vs `Actual Speed`
5. PI output -> PWM Duty -> Motor runs
6. If BMS detects fault / low SOC -> `enable = 0` -> Motor stops safely

---

## 3. Project Structure
EV-Supervisory-Combined/
│
├── README.md
├── ev_supervisory_combined.slx   # Main Simulink Model
├── PVM_BMS.m                     # Combined Build & Run Script
├── PWM.m                         # PWM Generation Code
├── BMS.m                         # BMS Logic Code
└── WAVES_MATLAB.jpg
## 4. Code Explanation

### 4.1 Main Runner Code - `PVM_BMS.m`
- clear; clc; - Clears workspace and command window for a fresh run
- model = `ev_supervisory_combined`; - Stores model name in a variable
- bdIsLoaded(model) - Checks if model is already open
- close_system(model, 0) - Closes it without saving to avoid duplicate error
- new_system(model); open_system(model); - Creates and opens the model
- set_param(model, 'StopTime', '1.0') - Sets simulation for 1 sec
- sim(model); - Runs the simulation and opens Scope
## 4.2 BMS Logic - BMS.m (Concept)
% BMS Supervisory Logic - Simplified
if SOC > 20 && SOC < 95 && fault == 0
    enable = 1;      % Allow motor to run
    charge = 1;      % Allow PV charging
else
    enable = 0;      % Stop motor for safety
    charge = 0;
end
## 4.3 PWM + PI Controller - PWM.m (Concept)
% PI Controller
error = speed_ref - actual_speed;
duty = Kp * error + Ki * integral(error);

% PWM Generation
% duty 0 to 1 -> PWM ON time
if duty > 1, duty = 1; end
if duty < 0, duty = 0; end
**Why PI + PWM?**
- PI removes steady-state error, speed reaches exactly reference speed
- PWM controls average voltage to motor by switching ON/OFF fast
## 5. How to Run?
- Open MATLAB R2026a
- Open folder containing all .m and .slx files
- Run PWM_BMS.m
- Model will open and simulate automatically for 1.0 sec
- Scope EV_System_Scope will open with waveforms
## 6. Waveforms explanation
- Waveform 1 (Top) - Motor Speed / System Output
- Curve rises smoothly from 0 to ∼100, stays flat, then dips to ∼40, then rises again to ∼100.
- Meaning:
- Rising part: Motor starting. PI controller slowly increases speed to avoid jerk.
- Flat part: Steady state. Motor reached reference speed. PI is stable.
- Dip part: Load increased OR BMS reduced power OR PV power dropped. Speed drops.
- Recovery part: PI controller increases duty, motor recovers to reference speed.
- Conclusion: Controller is working. System is stable and recovers from disturbance.
- Waveform 2 (2nd) - Duty Cycle / Battery Current
- Step rises quickly to ∼100, flat, then drops to ∼0, then rises again.
- Meaning
- High (100): Motor is running at full duty, battery is discharging.
- Low (0): Controller stopped PWM, motor is OFF / coasting.
- This step change matches with Waveform 3 - when enable goes OFF, duty goes to 0.
- Conclusion: PWM is correctly following BMS enable signal.
- Waveform 3 (3rd) - Enable / Charge Flag from BMS
- Starts HIGH (1), then goes LOW (0) for long time, then goes HIGH again.
- Meaning:
- HIGH = 1: BMS says SAFE. Battery SOC is OK. Allow operation.
- LOW = 0: BMS says STOP. Either SOC is low/high, or fault detected, or PV charging mode active.
- Conclusion: Supervisory logic is working. BMS is protecting the battery.
- Waveform 4 (Bottom) - PWM Pulses / Fault Flag
- Small square pulses switching between HIGH and LOW, with a gap in middle.
- Meaning:
- Pulses: This is the actual PWM signal going to motor driver. ON/OFF switching.
- Gap (No pulses): When BMS enable = 0, PWM is completely stopped for safety.
- Two lines: Two different flags - e.g., enable and fault - they are opposite. When one is 1, other is 0.
- Conclusion: Safety interlock is working. No PWM when fault is present.
## Overall Result Table
| Time Phase |Speed | Duty|
|:-----|:----|:----|
|Starting| Rising |High|
|Steady Run| Constant ∼100| High|
|Protection| Dropping| 0|
|Recovery| Rising again| High|
Final Result: System is Stable, Safe and Self-Recovering.
## 7. Key Learnings
- Supervisory control is different from normal control - it decides ON/OFF logic.
- BMS is not just monitoring, it actively controls the whole EV.
- PI + PWM gives smooth speed control without jerks.
- Safety always has highest priority over speed.
## Authors
1. Malla Manas - BTECH - EEE - SVU COLLEGE OF ENGINEERING, TIRUPATI
2. Devarakonda Charan - BTECH - EEE - SVU COLLEGE OF ENGINEERING, TIRUPATI

    ├── simulink_model.png
    └── WAVES_MATLAB.jpg          # Scope Waveforms
