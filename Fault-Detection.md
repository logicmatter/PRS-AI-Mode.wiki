# Fault Detection - Introduction

## Fault Detection and Diagnostics (FDD) in Building Systems

Fault Detection and Diagnostics (FDD) is a layer of intelligence in building automation. Its goal is to monitor system behavior, detect when equipment is not performing as expected, and diagnose the possible cause.
1. **Detection:** Recognize when actual performance deviates from intended operation.
2. **Diagnostics:** Pinpoint the likely reason — e.g., a failed actuator, sensor drift, control loop instability, or equipment degradation.

### In HVAC and building systems:
1. All **Apps** in **Devices** create logic  to manage equipments and implement  **PID loops**.
2. Since **PID** is the mechanism that continuously runs and drives equipment toward desired setpoints, its variables provide a natural basis to determine equipment faults and performance.

### PID Varliabes:
Apps implement PID loops for in/out as values in objects called **PID Varliabes** 
- These in/out are the main obervable Points to detect and diagnose *FDD*
- A PID generally have **three (3) key variable types**:
     1. **Setpoint (SV)** – what the system wants (target condition).
     2. **Process Variable (PV)** – what the system is (measured condition).
     3. **Control Variable (CV)** – what the system does (the actuator command).

### For building systems:
- SV = Is a SetPoint that has desired room temperature, duct pressure, flow, etc.
- PV = Is a PresentValue/ProcessValue Point that has actual temperature, measured pressure, measured flow.
- CV = Is a CommandPoint or Actualton Point that say drives the  valve position, damper position, fan speed, compressor loading.

FDD analyzes these three signals together over time.

### How FDD Uses PID Variables

In the below example which is a simple sample of detemining FDD pass/fail. The rule that checks SV,PV and CV values can indicate FDD pass/fail

#### 1. SV ↔ PV gap (control error)
If PV persistently deviates from SV, FDD suspects a fault.
  - Example: 
    - Room temp (PV) is current value recorded
    - The target point it needs to ensure it reaches is called  setpoint (SV) \
    - The PID uses a point for controlling the equipmenent. and even though the cooling valve (CV) is at 100% for a certain Target Pont (SV) matches the PV and CV is not at 100% it indicates possible stuck valve, clogged coil, or lack of chilled water.


#### 2. CV limits and saturation
If CV stays pegged at 0% or 100% without PV reaching SV, the loop has lost authority.
- Example: Fan speed at 100% but duct static pressure still low → leakage, blocked duct, or undersized fan.

#### 3. Dynamic response (time behavior)
- A healthy loop shows predictable PV changes in response to CV changes.
- If PV responds too slowly, overshoots, or oscillates excessively, FDD flags control tuning or mechanical faults.

#### 4. Efficiency - Cross-loop consistency
Comparing similar equipment under similar conditions can reveal relative anomalies (e.g., one VAV box requiring twice the CV to achieve the same PV).

### Why PID Loops Are Essential for FDD
- FDD needs a baseline of “normal behavior.” PID loops inherently define that: the system should keep PV close to SV with minimal CV effort.
- Faults distort loop behavior. Whether it’s a stuck actuator, sensor error, or tuning problem, the SV/PV/CV relationship changes — and this is exactly what FDD looks for.
- PID trends give continuous evidence. With data logged in 5-minute or hourly intervals, FDD can distinguish short-term disturbances from chronic faults.


### Example Fan Coil Unit (FCU):
- `SV`: Room temperature = `72°F`
- `PV`: Measured temperature = `78°F`
- `CV`: Valve command = `100%` open for chilled water coil

If PV remains far from SV despite CV at 100%, FDD logic flags a potential fault: coil fouling, valve stuck, pump failure, or insufficient chilled water supply.

- Air Handling Unit (AHU):
  - SV: Static pressure = `1.0 in.w.g`
  - PV: Actual = `0.4 in.w.g`
  - CV: Fan speed = `100%`

**FDD Diagnosis:** blocked ducts, leakage, or malfunctioning VFD.

### In short:
- PID controllers keep building systems stable.
- FDD observes how well PID is able to do its job.
- The interplay between SV, PV, and CV forms the diagnostic “fingerprint” of most faults in building systems.

----

# Niagara & Compass Apps
A PID loop in Niagara JACE (or any controller) is essentially a control block that continuously calculates the difference between a measured value and a desired setpoint, and then drives an output/command to minimize that difference.

The key points you interact with are:

- `Setpoint (SP)` → The target value you want (e.g., 72°F room temperature, 55°F supply air temp).
- `Process Variable / SensorPoint (PV)` → The actual measured value from a sensor (e.g., current room temp = 74°F).
- `Output / ActuationPoint / CommandPoint (CV or MV)` → The command the PID generates (e.g., valve opens to 60%).

## In Niagara terms:
- `Setpoint objects` → configuration values you tune.
- `Sensor/Feedback Points (getPoints)` → typically your NumericPoint linked to real-world sensors.
- `Command/Output Points` → linked to actuators (valves, dampers, fan speed, etc.).
- `Tuning parameters (P, I, D)` → determine loop behavior, not usually exposed as “points” unless you model them that way.

For monitoring PID efficiency / process performance / optimization / FDD:
- Compare SP vs. PV over time → efficiency of control.
- Monitor PID output trends → see if it’s oscillating, saturated, or stable.
- Track energy and runtime KPIs linked to the controlled equipment.
- Use Niagara’s history, alarms, and analytics for fault detection & diagnostics (FDD).

----

# Analytics & Rules

## 1) What you can tell from SP, PV, CV alone (control performance)
With just Setpoint (SP), Process Value / sensor (PV), and Controller Output / Command (CV) you can measure control quality, not full equipment energy efficiency. Useful metrics:

- **Error (e) / offset: **
   - Error Is Calculated per TimeBucket
   - `e(t) = SP(t) − PV(t)` — look at mean error and steady-state error.
   - Meaning for Fan Coil: If the room setpoint is 72°F but the sensor reads 75°F, the error is −3°F. A persistent offset means poor control or inadequate capacity

- **Accuracy / RMSE (root-mean-square error):**
   - `RMSE = sqrt(mean(e(t)^2))` — lower is tighter control.
   - Meaning for Fan Coil: Over a day, if temperature fluctuates ±2°F around SP, RMSE tells how tight control is on average. Lower RMSE = more comfortable space.

- **Mean absolute error (MAE`) and % time on setpoint (within deadband): **
   - Formula: MAE = mean(|e(t)|); % time PV is within ±x deadband of SP.
   - Meaning for Fan Coil: If deadband = ±1°F and FCU keeps the room within that 80% of the time → good control stability. Shows practical comfort delivered. So how often PV stays within `SP-(x) >= MAE <= SP + (x) `.

- **Integral metrics (penalize prolonged error):**
   - These help compare tuning and long-term performance.
     - IAE = ∫ |e(t)| dt
     - ITAE = ∫ t·|e(t)| dt


- **Transient behavior (for setpoint steps or disturbances):**
   - Overshoot (% above SP)
   - Settling time (time to stay within tolerance)
   - Oscillation frequency and amplitude (indicates under/over-tuning)

- **Control effort / saturation: **
  - Looks for CV hitting limits (0% or 100%) 
  — So check if PID oop is saturated and can't meet the SP.

- **Hunting / high variability:**
  - Check oscilations or rapid, repeated swings in CV and PV => indicating poor tuning or external oscillations.

These tell you whether the PID is doing its job, and how well, but not the full energy or process efficiency.

## 2) What additional measurements you need to estimate plant/process efficiency
To convert good control into actual energy/plant efficiency you usually need equipment- or process-specific data:
For example a Fan Coil (example):
- Fan speed or fan power (measured ideally by a power meter; otherwise fan speed %/V and fan curve)
- Supply air temp / Return air temp / Fan flow (or duty/airflow estimate)
- Chilled/hot water flow & supply/return temps across coil (for thermal energy)
- Fluid properties (water specific heat ≈ 4.186 kJ/kg·K) and density if computing heat transfer
- Equipment rated power & control curves (fan affinity curve, pump curve, valve flow characteristics)
- Operating schedule / load profile / ambient conditions / occupancy (to normalize performance)

With those you can compute actual energy used and useful output:
- Thermal load (cooling or heating delivered): Q (kW) = m_dot (kg/s) × cp (kJ/kg·K) × ΔT (K)
If flow is unknown but valve position is known, you need the valve-flow characteristic and differential pressure to estimate m_dot (so direct flow measurement is best).
- Fan power estimate (if only speed%/command is known): fan power ≈ (speed_fraction)^3 × rated_power (cube law) — approximation; better if you have a VFD current/power measurement.
- System COP or efficiency: COP = useful_output_power / input_power (e.g., kW cooling delivered divided by kW electrical used).

## 3) Practical workflow to assess efficiency & detect faults (FDD)
1, Collect time series of SP, PV, CV and additional signals (fan power, flow, supply/return temps, outside temp) at a reasonable sampling interval (e.g., 1–5 min).
2. Compute control metrics (RMSE, MAE, IAE, overshoot, settling). Compare to historical baseline or targets.
3. Check control issues: CV saturations, repeated oscillations, long steady-state error. Tag these as control-fault candidates.
4. Estimate energy: use measured power meters, or estimate fan/pump power from CV and device curves. Compute thermal energy delivered from flow & ΔT.
5. Compute process efficiency: e.g., Efficiency = ThermalOutput(kW) / ElectricalInput(kW) or kWh per delivered kWh-equivalent.
6. Normalize performance by load and outside conditions (compare performance at similar loads/ambient temps).
7. FDD rules to implement:
  - `If (CV at limit) AND (abs(SP-PV) > threshold)` → loop saturated / undersized.
  - `If (PV oscillatory) AND (CV oscillatory)` → tuning issue.
  - `If (Valve > 50% but ΔT across coil low)` → possible fouling, reduced flow, or poor valve authority.
  - `If (Fan speed high but airflow / pressure low)` → blocked filters, damper stuck, VFD fault.

## 4) Useful derived KPIs you can create
  - `% Time` on Setpoint (e.g., within ±0.5°C)
Energy per Degree-hour: energy used divided by degree-hours controlled (for thermal systems)

Control Efficiency Index: e.g., CEI = 1 / (1 + RMSE_normalized) (simple score)

Load-normalized energy (kWh / delivered kWh) — allows comparison across days/seasons.

5) Quick worked examples

A) Cooling delivered by coil (when you have flow):
Q_kW = m_dot (kg/s) × cp (kJ/kg·K) × ΔT (K) / 1000
Example: flow 0.2 kg/s, ΔT = 5°C → Q = 0.2×4.186×5 /1000 = 0.004186 kW ≈ 4.186 W — (note: typical flows are larger; this is for illustration).

B) Estimate fan power from CV% (approx):
If fan rated power = 2.2 kW at 100% and CV = 60% → speed_frac=0.6 → P ≈ 2.2 × 0.6^3 = 2.2 × 0.216 = 0.475 kW
Compare measured power meter to estimate; big deviations mean nonlinearity or sensor/estimation error.

6) Practical tips & pitfalls

Sensor placement & accuracy matter — poor sensor location causes misleading PV and bad tuning.

Deadbands and anti-windup in PID affect metrics — account for them.

Valve authority, coil fouling, and stuck dampers can make control “look” bad while the real issue is hydraulic or mechanical.

Don’t rely solely on CV→energy mapping unless you’ve validated the relationship with measured power.

Normalize for external conditions (outside temp, occupancy) before concluding a performance regression.

7) Next steps I can help with

I can sketch the Niagara point diagram you asked earlier showing SP → PID → PV and CV → actuator with measurement taps for energy/flow.

Or, if you have a sample CSV of SP/PV/CV (and any power/flow data), I can analyze it and compute the metrics above and flag likely FDD conditions.


