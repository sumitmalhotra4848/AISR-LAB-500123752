# Experiment 2 — The Eight Queens Problem

[← Back to main README](../README.md)

## Overview

This experiment solves the **Eight Queens Problem** using two approaches: exhaustive generate-and-test with permutations and backtracking with pruning. It verifies the solutions and compares how the two approaches scale for board sizes from `n = 4` to `n = 10`.

## Notebook

- `AISR_02.ipynb`

## Main Tasks

- Implement a queen-conflict counter.
- Solve the 8-queens problem using generate-and-test.
- Solve it using backtracking with pruning.
- Display the first valid 8-queens solution on a chessboard.
- Compare runtime and search effort as board size increases.
- Produce an observation table and verification results.

## Generated Figures

- `exp2_8queens_solution.png`
- `exp2_runtime_comparison.png`
- `exp2_observation_table.png`

Figures are saved at **300 DPI**, with **Sumit Malhotra** shown in the top-right corner of report figures.

## Requirements

```bash
pip install numpy matplotlib
```

The notebook also uses Python's standard-library `itertools` and `time` modules.

## How to Run

Open `AISR_02.ipynb` and run all cells in order. The scaling experiment executes both search methods for multiple board sizes, so allow it to complete before running the plotting and observation-table cells.

## Key Concepts

Constraint satisfaction, exhaustive search, permutations, backtracking, pruning, search-space reduction, runtime comparison, and algorithmic scaling.
