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

## Course credit and archived environment

The gate notebooks and study material follow Anastasios Markellos’s [Quantum Computing in Python using Qiskit](https://www.udemy.com/course/quantum-computing-in-python-using-qiskit/). The [Windows Conda export](Codes/environment.yml) records Python 3.8.20, Qiskit 0.34.1, Aer 0.10.2 and Terra 0.19.1. These are archived resolved versions, not portable minimum requirements. Qiskit and Aer handle circuits and shot simulation. Jupyter is the interactive tool, and the environment also records visualization dependencies.

On a matching Windows Conda installation, start from `conda env create -f Codes/environment.yml`, `conda activate qiskit-course` and `jupyter notebook`. If the export includes a machine-specific prefix, use an environment name or clean copy of the export. Run the desired notebook in order. The saved plots and histograms are study outputs. No standalone test suite is provided, and neither the setup commands nor the notebooks were executed in this review.
