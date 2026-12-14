# Qrisp Quantum Computing Lab

A hands-on learning and experimentation repository exploring quantum programming with **Qrisp**, quantum circuit simulation, entanglement, and execution on IQM quantum hardware.

## About

This repository documents my practical exploration of quantum computing using Qrisp, a Python-based quantum programming framework.

The experiments are based on the practical exercises from IQM Academy's Quantum School, Day 1 Lab.

My objective is to develop a deeper understanding of quantum computing by implementing circuits, examining quantum states, running simulations, and exploring execution on real quantum hardware.

This repository will also serve as a record of my learning progress, experiments, observations, and improvements.

## Technologies

- Python
- Qrisp
- NumPy
- Jupyter Notebook / Google Colab
- IQM Resonance
- IQM Quantum Hardware

## Experiments

### 1. Single-Qubit Quantum Gates

Exploring fundamental quantum gates and their effects on qubit states.

- Pauli-X gate
- Hadamard gate
- Pauli-Z gate
- Quantum state transformations
- Bloch sphere interpretation
- Quantum state preparation

### 2. Quantum Entanglement

Building and investigating entangled quantum states.

- Bell states
- Phi-plus state
- Phi-minus state
- Psi-plus state
- Psi-minus state
- Three-qubit GHZ state
- Ten-qubit GHZ state

### 3. Quantum Hardware Execution

Exploring the execution of quantum circuits using IQM Resonance.

- Connecting to IQM Resonance
- Configuring the Qrisp IQM backend
- Submitting quantum circuits
- Retrieving measurement results
- Comparing simulator and hardware results

### 4. Quantum Types

Exploring Qrisp's higher-level quantum data structures.

- QuantumFloat
- QuantumBool
- Quantum arithmetic
- Quantum comparisons
- Quantum multiplication

### 5. Controlled Operations and Quantum Environments

Investigating controlled quantum operations and their relationship with quantum circuits.

- ControlEnvironment
- Controlled subroutines
- Multi-qubit control
- Quantum measurements
- Entanglement between control and target registers

### 6. Further Exploration

- QuantumModulus
- QuantumArray
- GHZ state preparation using QuantumArray

## Repository Structure

```text
qrisp-quantum-computing-lab/
├── notebooks/
├── experiments/
├── docs/
├── images/
├── README.md
└── requirements.txt
```

## Setup

Install Qrisp:

```bash
python -m pip install --upgrade pip
python -m pip install "qrisp[iqm]"
```

Import the required modules:

```python
from qrisp import *
```

For IQM hardware execution, an IQM Resonance account and API access token are required.

Configure the token through an environment variable rather than committing credentials to GitHub.

## Learning Approach

Each experiment aims to document:

1. The underlying quantum computing concept.
2. The mathematical representation.
3. The Qrisp implementation.
4. The resulting quantum state or measurement.
5. Observations and explanations.
6. Differences between simulated and hardware execution, where applicable.

## Acknowledgements

The initial practical exercises are based on the IQM Academy Quantum School, Day 1 Lab.

Thanks to IQM Quantum Computers and the contributors to the Qrisp framework for providing the learning resources and tools.

## Disclaimer

This is an educational learning repository. It is not intended to represent original research or a production-ready quantum computing application.

Experiments and documentation will be updated as I continue learning and exploring quantum programming.

## License

The original educational material and any reused code retain their applicable licensing and attribution requirements. See the relevant source materials for details.
