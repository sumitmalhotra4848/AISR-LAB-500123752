# Experiment 1 — Time and Frequency Domain

[← Back to main README](../README.md)

## Overview

This experiment studies signals in the **time and frequency domains** and connects numerical analysis with a physical dynamical system. The notebook constructs a noisy multi-frequency signal, examines its spectrum using the FFT, demonstrates aliasing, and simulates a nonlinear pendulum under different damping conditions and initial amplitudes.

## Notebook

- `AISR_01.ipynb`

## Main Tasks

- Construct a signal containing 5 Hz, 20 Hz, and 50 Hz sinusoidal components with added noise.
- Plot the signal in the time domain.
- Compute and inspect the one-sided FFT amplitude spectrum.
- Demonstrate aliasing using an intentionally low sampling frequency.
- Simulate pendulum motion with different damping coefficients.
- Plot pendulum phase portraits.
- Measure how the nonlinear pendulum period changes with initial amplitude and compare it with the small-angle prediction.

## Generated Figures

- `exp1_constructed_signal_time_domain.png`
- `exp1_one_sided_amplitude_spectrum.png`
- `exp1_pendulum_damping_comparison.png`
- `exp1_pendulum_phase_portrait.png`
- `exp1_pendulum_period_vs_initial_amplitude.png`

Figures are saved at **300 DPI**, and the report plots include **Sumit Malhotra** in the top-right corner.

## Requirements

```bash
pip install numpy matplotlib scipy
```

## How to Run

Open `AISR_01.ipynb` and run all cells sequentially. The notebook prints numerical observations and saves the generated plots as PNG files in the current working directory.

## Key Concepts

FFT, sampling frequency, Nyquist frequency, frequency resolution, aliasing, nonlinear pendulum dynamics, damping, phase portrait, and amplitude-dependent period.
