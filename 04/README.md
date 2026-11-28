# Experiment 4 — Hill Climbing

[← Back to main README](../README.md)

## Overview

This experiment explores **hill climbing** as a local-search technique using the Eight Queens Problem. It studies the search landscape, performs individual hill-climbing runs, measures the limitations of plain hill climbing, and evaluates **random restarts** as a method for improving success probability.

## Notebook

- `AISR_04.ipynb`

## Main Tasks

- Examine a local-search landscape.
- Define the conflict measure for the Eight Queens Problem.
- Implement hill climbing for queen configurations.
- Track conflicts during a single run.
- Measure the success rate of plain hill climbing.
- Add random restarts and evaluate different restart counts.
- Compare measured and predicted success rates.
- Display a conflict-free eight-queens board.
- Verify the final solution and observations.

## Generated Figures

- `exp4_hill_climbing_search_landscape.png`
- `exp4_hill_climbing_search_runs.png`
- `exp4_random_restart_success_rate.png`
- `exp4_observation_table.png`
- `exp4_eight_queens_hill_climbing_solution.png`

Figures are saved at **300 DPI** and include **Sumit Malhotra** in the top-right corner.

## Requirements

```bash
pip install numpy matplotlib
```

## How to Run

Open `AISR_04.ipynb` and run all cells sequentially. Run the success-rate experiments before the corresponding plots and observation table so the required measurements are available.

## Key Concepts

Local search, heuristic evaluation, hill climbing, local optima, plateaus, Eight Queens, random restart, empirical success rate, and probabilistic improvement.
