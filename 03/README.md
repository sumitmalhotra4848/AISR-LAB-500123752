# Experiment 3 — Breadth-First and Depth-First Search

[← Back to main README](../README.md)

## Overview

This experiment compares **Breadth-First Search (BFS)** and **Depth-First Search (DFS)** on a reproducibly generated maze. The maze is treated as an implicit graph, and the notebook compares search paths and node-expansion behaviour.

## Notebook

- `AISR_03.ipynb`

## Main Tasks

- Generate a reproducible maze.
- Represent maze movement as graph connectivity.
- Implement a common search framework for BFS and DFS.
- Run and validate both search strategies.
- Visualize expansion order and discovered paths.
- Compare BFS and DFS using an observation table.
- Perform final verification of the computed results.

## Generated Figures

- `exp3_maze_bfs_dfs.png`
- `exp3_bfs_dfs_comparison.png`
- `exp3_breadth_first_search.png`
- `exp3_depth_first_search.png`
- `exp3_observation_table.png`

Figures are saved at **300 DPI** and include **Sumit Malhotra** at the top-right.

## Requirements

```bash
pip install numpy matplotlib
```

## How to Run

Open `AISR_03.ipynb` and run all cells from top to bottom. Maze generation should be executed before the search cells because the BFS and DFS implementations operate on that generated environment.

## Key Concepts

Graph search, queues, stacks, BFS, DFS, maze navigation, path reconstruction, expansion order, completeness, and path comparison.
