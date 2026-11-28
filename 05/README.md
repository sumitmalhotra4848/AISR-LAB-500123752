# Experiment 5 — Reinforcement Learning

[← Back to main README](../README.md)

## Overview

This experiment implements **Q-learning** in a grid-world environment. The agent learns action values from rewards and penalties, and the notebook investigates how different exploration rates affect learning and the resulting greedy policy.

## Notebook

- `AISR_05.ipynb`

## Main Tasks

- Define a grid-world with a start state, goal, pit, walls, and step costs.
- Implement the environment transition function.
- Visualize the grid-world environment.
- Implement tabular Q-learning.
- Train agents using different epsilon exploration rates.
- Plot smoothed learning curves.
- Extract and display the greedy policy for `epsilon = 0.20`.
- Compare training results using an observation table.
- Verify Q-table dimensions, learning curves, and policy outputs.

## Generated Figures

- `exp5_grid_world_environment.png`
- `exp5_q_learning_exploration_rate.png`
- `exp5_greedy_policy_after_q_learning.png`
- `exp5_observation_table.png`

Figures are saved at **300 DPI** and include **Sumit Malhotra** at the top-right.

## Requirements

```bash
pip install numpy matplotlib
```

## How to Run

Open `AISR_05.ipynb` and run all cells in sequence. Complete the training cells before running the learning-curve, policy, and observation-table cells.

## Experimental Setup in the Notebook

The notebook uses a goal reward of `+10`, a pit reward of `-10`, a step reward of `-0.1`, learning rate `alpha = 0.5`, discount factor `gamma = 0.95`, 600 training episodes, and a maximum of 120 steps per episode.

## Key Concepts

Reinforcement learning, Markov decision process, Q-learning, Q-table, reward, discount factor, learning rate, epsilon-greedy exploration, exploitation, moving-average learning curve, and greedy policy.
