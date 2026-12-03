# BMS Controller - 4 Cell EV BMS FSM Controller (Simulink)
## 1. Project overview
This project is a **Battery Management System (BSM)** for a 4-Cell EV Battery Pack, designed in MATLAB R2026a
The main aim is to protect the battery from:
- Over-Voltage (OV)
- Under-Voltage (UV)
- Over-Temperature (OT)
- Cell Imbalance
The BMS monitors cell voltages `v1,v2,v3,v4` and temperature `temp`, and controls `bal_en`,`contactor_on`,`fault_flag` and `state`.
## 2. File Structure
|File|What it does|
|:---|:---|
|`BMS.m`|**Main File** Auto build and run. Creates `bms_controller_sim.slx` automatically|
|`bms_controller_sim.slx`|Shows the block diagram representation of the model|
|`Waves_MATLAB.jpg`|Shows the expected waveforms|
|`Readme.md`|This file|
## 3. Code Explanation
- First the code closes the old model, deletes and creates a new model
- So, every time when we run, a new model is created
- `new_system` - A new Simulink model is created
- `StopTime` = 2.5. Simulation runs from 0 to 2.5 seconds
- `FixedStep = 0.1` - At every 0.01 second interval, one sample is taken of 10ms, like a real BMS System
- `Sim_Clock` - Provides the time signal
- `BMS_Stimulus` - Generates the fake battery signals (`v1-v4`, `temp`, `rst`)
- `BMS_Controller` - It acts as a main control circuit to the Finite State Machine (FSM)
- `V_Mux` - Shows the 4 voltages combined in a single MUX
- `Flag_Mux` - displays both `contactor_on` and `fault_flag` combined
- `BMS_Scope` - showcases the waveforms of the plots
- The code helps to showcase the scope in 5 rows and 1 column. The scope is automatically opened after the simulation is started
## 4. Why Auto-Build?
There would be errors while connecting the block diagrams separately, so in order to ensure error free run every time, this is very much effective and efficient
## 5. Signal Scaling and Thresholds
| Signal| Scaling| Threshold|
|:-----|:----|:----|
|Cell Voltage| 20mV=1 count |BAL_ON = 200(4.00 V)| Balancing Start|
|Cell Voltage| 20mV=1 count | BAL_OFF = 198(3.96 V)| Balancing Stop|
|Cell Voltage| 20mV=1 count |OV_TH = 210(4.20 V)| Over-Voltage Fault|
|Cell Voltage| 20mV=1 count | UV_TH = 150(3.00 V)| Under-Voltage Fault|
|Temperature| 1 count = 1 °C| OT_TH = 60 °C| Over-Temperature Fault|
## 6. BMS States
|State Code| State Name| Condition|
|:----|:----|:----|
|0| ST_NORMAL| All cells normal, contactor ON|
|1| ST_BAL| One cell > BAL_ON, balancing ON
|2| ST_FAULT| OV/UV/OT Fault, contactor OFF|
## 7. Output Logic
- `bal_en` = 1 only in ST_BAL state. Turns on bleed resistor for high cell
- `contactor_on` = 1 in Normal and BAL = 0 in fault
- `fault_flag` = 1 only in FAULT State
- `motor_en` = `contactor_on` && `fault_flag` - Motor runs only when there is no fault
## 8. Waveform Explanation
Scope has 5 plots: X-Axis is time (0 to 2.5 seconds)
Plot 1: Cell voltages (`v1 - v4`)
- Green line at ~130 Base cell, normal at 2.6 V
- Orange line: 0.35 s to 0.80 s at ~200(4.00 V), crossed BAL_ON, Balancing started
- 
