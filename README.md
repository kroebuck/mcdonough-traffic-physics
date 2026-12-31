# Microscopic Traffic Flow & Signal Shockwave Simulation (McDonough Rd, GA)

A first-principles computational physics simulation modeling longitudinal vehicle dynamics, signalized intersection queue formation, and kinematic shockwave propagation along **McDonough Road (Fayetteville, GA)** between **Rocky Fork Blvd** and **GA-54**.

Built in pure **Python / NumPy**, this project bridges **microscopic Newtonian car-following ODEs** (Intelligent Driver Model) with **macroscopic continuum traffic fluid mechanics** (Lighthill–Whitham–Richards theory and the Rankine–Hugoniot jump condition).

---

## Key Quantitative Findings

* **Emergent Corridor Capacity ($q_{\text{max}}$):** Sweeping equilibrium densities across a 1,000 m periodic ring road yielded an emergent single-lane arterial capacity of **1,644 veh/hr/lane** at a critical density of **$k_{\text{crit}} \approx 64\text{ veh/mi}$** (for posted speed v₀ = 45 mph, reaction headway T = 1.5 s).
* **Microscopic–Macroscopic Shockwave Agreement:** Under GDOT-calibrated AM peak demand ($q_{\text{in}} = 1,007\text{ veh/hr}$), red-light braking waves propagated upstream at **$w_{\text{sim}} = -6.4\text{ ft/s}$** (-4.36 mph), matching the analytical Rankine–Hugoniot continuum prediction (**$w_{\text{theory}} = \Delta q / \Delta k = -6.89\text{ ft/s}$**) within **7%**.
* **GA-54 Signal Spillback Sensitivity (C = 120 s):**
  * **g/C = 0.55 (66s Green):** Queue clears every cycle; peak reach **1,312 ft** (no spillback).
  * **g/C = 0.45 (54s Green):** Near-critical operation; peak reach **1,926 ft**.
  * **g/C = 0.38 (46s Green):** Oversaturated regime ($c_{\text{eff}} \approx 625\text{ veh/hr} < 1,007\text{ veh/hr}$); residual queues ratchet upstream at **\~ 106 ft/cycle**, reaching **2,219 ft** in 10 minutes and spilling back **4,800 ft** across Rocky Fork Blvd after **\~ 59 minutes** of sustained peak inflow.

---

## Visual Results

### 1. Red-Light Queue Shockwave & Rarefaction Fan
![Time-Space Shockwave Diagram](./time_space_shockwave.png?raw=true)
*Time–space vehicle trajectories colored by instantaneous speed (mph). Stopping at the red signal (t = 20--65 s) triggers a backward-propagating braking shockwave (w ≈ -6.4 ft/s), while signal release at t = 65 s generates a forward-accelerating rarefaction fan governed by headway T = 1.5 s.*

### 2. Multi-Cycle Spillback Sensitivity (`Rocky Fork Blvd` → `GA-54`)
![Spillback Comparison](./spillback_comparison.png?raw=true)
*Comparison of queue evolution across three green-split ratios (* $\mathit{g/C}$ *in {0.55, 0.45, 0.38}) over a 4,800 ft corridor segment.*

### 3. Emergent Fundamental Diagram & Rankine–Hugoniot Chord
![Fundamental Diagram](./fundamental_diagram.png?raw=true)
*Macroscopic Flow–Density (q--k) curve reconstructed from periodic ring-road equilibria, overlaid with the Rankine–Hugoniot shockwave chord connecting the GDOT operating state (22.4 veh/mi, 1,007 veh/hr) to standstill jam density (236.7 veh/mi).*

---

## Mathematical Formulation

### Intelligent Driver Model (IDM) Equations of Motion
Each vehicle n integrates coupled second-order ODEs in SI units (Δ t = 0.1 s):

$\displaystyle \frac{dv_n}{dt} = a_{\max} \left[ 1 - \left( \frac{v_n}{v_0} \right)^{\delta} - \left( \frac{s^*(v_n, \Delta v_n)}{s_n} \right)^2 \right]$

$\displaystyle s^*(v_n, \Delta v_n) = s_0 + \max\left(0, v_n T + \frac{v_n \Delta v_n}{2 \sqrt{a_{\max} b}}\right)$

| Parameter | Symbol | Value | Physical Interpretation |
| :--- | :--- | :--- | :--- |
| Desired Speed | v₀ | 20.12 m/s (45 mph) | Posted arterial speed limit |
| Safe Time Headway | T | 1.5 s | Steady-state car-following time gap |
| Minimum Jam Gap | s₀ | 2.0 m (6.6 ft) | Standstill bumper-to-bumper clearance |
| Max Acceleration | $a_{\max}$ | 1.4 m/s² | Comfortable suburban acceleration |
| Comfortable Braking | b | 2.0 m/s² | Comfortable deceleration rate |
| Vehicle Length | $L_{\text{veh}}$ | 4.8 m (15.7 ft) | Standard passenger car length |

---

## Repository Structure

```text
mcdonough_physics/
├── notebooks/
│   └── 01_idm_shockwave_physics.ipynb   # Full derivation, ODE solver, and experiments
├── time_space_shockwave.png             # Milestone 1: Single-cycle shockwave & rarefaction fan
├── spillback_comparison.png             # Milestone 2: Multi-cycle g/C spillback sweep
├── fundamental_diagram.png              # Milestone 3: Ring-road q-k curve & shockwave chord
└── README.md
```

## How to Run
```bash
git clone https://github.com<your-username>/mcdonough-traffic-physics.git
cd mcdonough-traffic-physics
python3 -m venv venv && source venv/bin/activate
pip install numpy pandas matplotlib jupyterlab
jupyter lab notebooks/01_idm_shockwave_physics.ipynb
```
