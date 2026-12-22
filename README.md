# Particle Filter – Portfolio Exam 1

## Project overview

This project estimates the positions and velocities of multiple indistinguishable balls moving inside a rectangular box using a particle filter.

## Assignment

The assignment specification is in `Portfolio1.pdf`.

## Requirements

Python 3.12.16 was used for development. The Python dependencies are listed in `requirements.txt`.

## Setup

From the project folder on macOS, run

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Run

```bash
python -m jupyterlab PF.ipynb
```

Run the notebook cells from top to bottom. In VS Code, select the Python kernel from the virtual environment.

## Implementation

- Ball motion under gravity and exact collision timing
- Boundary restitution and floor stopping using `V_MIN`
- Particle initialisation, prediction, weighting, resampling and state estimation
- Probabilistic matching of unordered observations
- Configurable observation noise, intervals and sensor dropout

## Visualisation and evaluation

The notebook includes trajectory comparisons, particle snapshots, velocity arrows, stopping labels and an interactive time-step viewer. The slider requires `ipywidgets`.

Launch scenarios and robustness checks report position and velocity RMSE.

## Change parameters

Edit the parameter cell above the time-step plots. Change values such as `N_BALLS`, `DT`, `SIMULATION_STEPS`, `RESTITUTION`, `V_MIN`, `NOISE_STD` and `PARTICLES_PER_BALL`. Run the cell again, then rerun the plots below it.
