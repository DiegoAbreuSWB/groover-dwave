# Grover's Algorithm and Quantum Hamiltonian Modeling

This repository contains the computational implementation of a study relating Grover's search algorithm to Hamiltonian-based quantum modeling, with emphasis on spectral structure and energy gap analysis.

The project explores how unstructured search problems can be described both in the circuit (gate-based) model and in a Hamiltonian (analog / annealing-inspired) framework.

---

## 📌 Project Objectives

The main goals of this implementation are:

- Review the theoretical foundations of Grover's algorithm
- Construct the oracle and diffusion operators
- Represent the search problem in Hamiltonian form
- Analyze eigenvalues and spectral structure
- Investigate the energy gap behavior
- Explore connections with adiabatic quantum computation

---

## 🧠 Theoretical Background

Grover's algorithm provides a quadratic speedup for unstructured search problems.

In the circuit model, the Grover operator is defined as:

\[
G = (2|\psi\rangle\langle\psi| - I) O
\]

where:
- \( O \) is the oracle operator
- \( |\psi\rangle \) is the uniform superposition state

From a Hamiltonian perspective, the search problem can be expressed as a problem Hamiltonian whose ground state encodes the marked solution.

The spectral gap plays a central role in determining convergence properties and relates directly to adiabatic formulations of search.

---

## 📂 Repository Contents

- `groover_dwave.ipynb` — Main notebook containing:
  - Construction of the oracle
  - State space representation
  - Hamiltonian modeling
  - Eigenvalue computation
  - Spectral gap analysis
  - Visualization of results

---

## ▶️ How to Run

1. Clone the repository:

git clone https://github.com/DiegoAbreuSWB/groover-dwave.git
cd groover-dwave


2. Install required libraries:

pip install -r requirements.txt


3. Launch Jupyter Notebook:

jupyter notebook


4. Open `groover_dwave.ipynb` and execute the cells.

---

## 📊 Outputs

The notebook generates:

- State evolution representations
- Eigenvalue spectra
- Spectral gap curves
- Visualization of amplitude amplification
- Comparative interpretation between circuit and Hamiltonian models

---

## 🔬 Conceptual Contribution

This project connects:

- Gate-based quantum search (Grover)
- Hamiltonian modeling
- Spectral gap analysis
- Adiabatic computation perspective

It provides a unified view between digital and analog quantum computation frameworks.

---

## 👤 Author

Diego Abreu

---

## 📄 Academic Purpose

This repository was developed for academic research in quantum computation and quantum algorithm analysis