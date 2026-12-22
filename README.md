# Particle Filter – Portfolio Exam 1

## Project Overview

This project implements a particle filter to estimate the positions and velocities of multiple balls moving inside a rectangular box.

## Assignment Objectives

- Simulate balls moving under gravity.
- Model collisions with the walls, ceiling and floor.
- Estimate positions and velocities from noisy position observations.
- Handle multiple indistinguishable balls.
- Continue tracking during sensor failure.
- Visualise the particle filter at different time steps.

## Programming Language

Python 3.12.16

## Project Status

The main particle filter prediction now uses the exact collision model.

## Assignment

The assignment requirements are provided in `Portfolio1.pdf`.

## Initial Implementation

The notebook defines the ball state as `(x, y, vx, vy)`.

The project dependencies are listed in `requirements.txt`.

## Current Notebook

`PF V2.ipynb` contains the project introduction, approach heading, imports and initial parameters. The notebook introduced the original ball motion and collision functions before switching to exact timing.


## Ball Motion and Collisions

`physics_step()` advances the ball under gravity and handles boundary bounces and floor stopping. It checks collisions after advancing the position. `sample_launch_state()` generates a starting state.


## Exact Collision Timing

The notebook now includes `physics_step_exact()` with `vertical_step_exact()` and `horizontal_step_exact()`. These calculate collision times within a step and use the remaining time after a bounce. The unused original `physics_step()` has been removed.


## Particle Initialisation and Prediction

`MultiBallParticleFilter` now initialises particle states and predicts their movement using `physics_step_exact()`. The initial observation can initialise particle positions. Weight updates and resampling will follow.


## Observation Weighting and Matching

The filter now scores particles against noisy position observations. Probabilistic matching handles unknown assignments between balls and observations. When no observation is available, the update keeps the existing weights.


## Resampling and State Estimation

The filter resamples when the effective particle count is low. It estimates position and velocity from a dense region of the particle distribution.


## Sensor Observations

The `Experiment` class simulates ball motion and generates noisy position observations at variable intervals. Observations are shuffled before reaching the filter. The sensor can also fail for a configurable interval.


## Sensor Dropout

`DROPOUT_START_STEP` and `DROPOUT_DURATION_STEPS` control when the sensor fails and for how long. The filter continues predicting during the failure.


## Trajectory Comparison

The overview plots true and estimated ball trajectories and noisy observations. The report shows position and velocity RMSE.


## Particle Snapshots

Snapshot plots show particle weights, true positions, estimated positions and velocities, and available observations. The plots can display floor stopping labels.


## Interactive Time Viewer

The slider displays any saved time step from the experiment. It requires `ipywidgets` in the notebook environment.


## Collision Model Cleanup

The unused step-end collision function was removed. The filter and simulation use `physics_step_exact()`.


## Viva Parameters

The parameter cell above the time-step plots lets you change the ball count, physics, sensor settings and particle count. It reruns the experiment with those settings.
