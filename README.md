# Particle Filter — Sensor Fusion (Portfolio Exam 1)
**Reasoning and Decision Making under Uncertainty **  
**Prof. Dr. Frank Deinzer | THWS Würzburg-Schweinfurt**

---

## Submitted By

Sahana Mysore Venkatesh

---

## Overview

The notebook simulates balls moving inside a rectangular box. A particle filter estimates their positions and velocities from noisy, unordered position observations. The same filter handles similar and different launch conditions.

---

## Problem Statement

Track n ≥ 1 balls with unknown launch positions and velocities using noisy position observations.

**Core requirements**

- Balls are indistinguishable to the sensor.
- Observation times vary and the sensor can fail for a continuous interval.
- The filter must continue estimating during sensor failure.
- Balls bounce at the box boundaries and stop when their vertical floor impact speed falls below `V_MIN`.

---

## Approach Implemented

- Each ball has a set of particles containing possible states `[x, y, vx, vy]`.
- Prediction uses the exact collision model to advance particle states.
- The update scores particles against noisy observations. Probabilistic matching considers possible assignments for small ball counts, with a best-assignment fallback.
- Resampling is triggered when the effective particle count is low.
- State estimation uses a dense particle region to estimate position and velocity.

---

## Simulation Details

| Component | Description |
|---|---|
| State | `[x, y, vx, vy]` per particle |
| Motion | Gravity and boundary collisions with restitution |
| Observation | Noisy 2D positions in arbitrary order |
| Timing | Variable gaps between observations |
| Dropout | Configurable start step and duration |
| Stopping | Vertical impact speed below `V_MIN` |

---

## Visualizations Produced

1. **Trajectory comparison** — true and estimated paths with observations.
2. **Particle snapshots** — particle weights, true positions, estimates, velocity arrows and observations.
3. **Stopping annotations** — impact speed and stopping time.
4. **Interactive viewer** — inspect individual saved time steps.
5. **Launch scenarios** — compare similar and different launches.


---

## Key Parameters

| Parameter | Default | Meaning |
|---|---|---|
| `N_BALLS` | 3 (2 in viva cell) | Number of balls |
| `NOISE_STD` | 3.0 | Observation noise standard deviation (m) |
| `PARTICLES_PER_BALL` | 4000 | Particles per ball |
| `DT` | 0.05 | Time step (s) |
| `SIMULATION_STEPS` | 800 | Number of motion steps |
| `RESTITUTION` | 0.8 | Perpendicular speed retained after a bounce |
| `V_MIN` | 1.0 | Floor stopping threshold (m/s) |

Edit the parameter cell above the time-step plots and rerun it to generate updated results.

---

## How to Run

Python 3.12.16 was used for development.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab PF.ipynb
```

Run the notebook cells from top to bottom. In VS Code, select the virtual environment as the notebook kernel. The interactive viewer requires `ipywidgets`.
