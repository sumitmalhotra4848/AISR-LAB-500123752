# Experiment 6 — A Simple Neural Network

[← Back to main README](../README.md)

## Overview

This experiment builds a small **two-layer neural network using NumPy only** and trains it to learn the XOR function. It implements the forward pass, sigmoid activation, backpropagation, and gradient descent, then studies how the learning rate affects convergence.

## Notebook

- `AISR_06.ipynb`

## Main Tasks

- Define the XOR training dataset.
- Implement the sigmoid activation function.
- Initialize a `2 → 4 → 1` neural network.
- Perform a forward pass and calculate the initial mean squared error.
- Implement backpropagation and gradient-descent updates.
- Train the network for 20,000 epochs.
- Compare learning rates `0.05`, `0.50`, and `2.00`.
- Plot training loss on a logarithmic scale.
- Visualize the learned XOR decision surface.
- Produce final-MSE and prediction tables.
- Verify that the trained network correctly represents XOR.

## Generated Figures

- `exp6_xor_neural_network_training_loss.png`
- `exp6_learned_xor_decision_surface.png`
- `exp6_final_mse_observation_table.png`
- `exp6_xor_predictions_table.png`

Figures are saved at **300 DPI** and include **Sumit Malhotra** at the top-right.

## Requirements

```bash
pip install numpy matplotlib
```

## How to Run

Open `AISR_06.ipynb` and run all cells sequentially. Training is repeated for multiple learning rates, so complete those cells before generating the comparison figures and final tables.

## Network Configuration

- Architecture: `2 → 4 → 1`
- Hidden units: 4
- Activation: Sigmoid
- Loss: Mean Squared Error (MSE)
- Initialization seed: 1
- Training epochs: 20,000
- Learning rates: `0.05`, `0.50`, `2.00`

## Key Concepts

Artificial neural networks, XOR, nonlinear decision boundaries, sigmoid activation, forward propagation, backpropagation, gradient descent, mean squared error, learning rate, and convergence.
