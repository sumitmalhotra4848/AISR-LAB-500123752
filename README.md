# Algorithms for Intelligent Systems and Robotics (AISR) Laboratory

This repository contains the laboratory work for **CSAI4014 — Algorithms for Intelligent Systems and Robotics**. The experiments cover signal analysis, classical search, local search, reinforcement learning, neural networks, swarm robotics, navigation, and cross-embodiment simulation.

## Repository Structure

| Folder | Experiment | Main material |
|---|---|---|
| [`01/`](01/) | Experiment 1 — Time and Frequency Domain | Signal construction, FFT, aliasing, pendulum dynamics |
| [`02/`](02/) | Experiment 2 — Eight Queens Problem | Generate-and-test, backtracking, scaling comparison |
| [`03/`](03/) | Experiment 3 — BFS and DFS | Maze generation, graph search, path/expansion comparison |
| [`04/`](04/) | Experiment 4 — Hill Climbing | Eight-queens local search and random restarts |
| [`05/`](05/) | Experiment 5 — Reinforcement Learning | Grid-world Q-learning and exploration-rate analysis |
| [`06/`](06/) | Experiment 6 — Simple Neural Network | NumPy XOR network, backpropagation, learning-rate comparison |
| [`07/`](07/) | Experiment 7 | See the existing README and guide in the folder |
| [`08/`](08/) | Experiment 8 | See the existing README and manual in the folder |

## Experiments 1–6

Experiments 1–6 are implemented as Jupyter notebooks. Each folder now includes a dedicated README describing the experiment, notebook, dependencies, expected generated figures, and execution steps.

The notebooks save report-ready figures as **300 DPI PNG files**. Plot figures include **Sumit Malhotra** in the top-right corner.

## Running the Notebooks

1. Open the required experiment folder.
2. Launch its `.ipynb` notebook in Jupyter Notebook, JupyterLab, VS Code, or Google Colab.
3. Run the notebook from top to bottom so variables and intermediate results are created in the correct order.
4. Generated PNG figures are saved in the notebook's current working directory.

For Experiments 1–6, the principal Python packages used across the notebooks are **NumPy** and **Matplotlib**; Experiment 1 also uses **SciPy**. Individual README files list the relevant requirements for each experiment.

## Documentation

- [Experiment 1 README](01/README.md)
- [Experiment 2 README](02/README.md)
- [Experiment 3 README](03/README.md)
- [Experiment 4 README](04/README.md)
- [Experiment 5 README](05/README.md)
- [Experiment 6 README](06/README.md)
- [Experiment 7 README](07/README.md)
- [Experiment 8 README](08/README.md)

## Author

**Sumit Malhotra**
