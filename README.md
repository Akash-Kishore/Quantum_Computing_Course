# Quantum Computing Course Notes and Experiments

A personal collection of introductory Qiskit notebooks used to build familiarity with single-qubit states, gates, measurement and quantum-state visualization.

## Learning structure

- [Ground State](Codes/Ground%20State/): gate experiments starting from the ground state.
- [Excited State](Codes/Excited%20State/): corresponding experiments starting from the excited state.
- [Study Material](Study%20Material/): supplementary material and fidelity notebook.
- [environment.yml](Codes/environment.yml): archived Conda environment for the notebooks.

The gate notebooks cover identity, Pauli X/Y/Z, Hadamard and rotations around X/Y/Z, using statevectors, density matrices and visualizations to understand how the state changes. Selected examples explore simulation and fidelity.

## Motivation and use

The aim is to connect the linear algebra of gates with observable circuit behavior. Open the notebooks in Jupyter and run cells in order. The exported environment is an older Windows-specific snapshot; use compatible Qiskit versions or migrate deprecated API calls deliberately rather than assuming the latest SDK is compatible.

This is a self-study repository, not an accredited course or a claim of advanced expertise.
