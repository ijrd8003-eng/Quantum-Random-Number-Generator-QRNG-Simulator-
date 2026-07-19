# 🎲 Quantum Random Number Generator (QRNG) Simulator

A Python-based Quantum Random Number Generator (QRNG) simulator built using **IBM Qiskit** and **Qiskit Aer**. The project demonstrates how quantum superposition can be used to generate random numbers through quantum measurement and compares the results with classical pseudorandom number generation.

---

## 🌟 Features

* Generate quantum random numbers using a single-qubit quantum circuit.
* Simulate quantum measurements with the Qiskit Aer Simulator.
* Visualize measurement distributions using histograms.
* Analyze measurement statistics, including counts, mean, and standard deviation.
* Compare quantum-generated randomness with Python's classical random number generator.

---

## 🚀 Technology Stack

* **Programming Language:** Python
* **Quantum Framework:** IBM Qiskit
* **Simulation Backend:** Qiskit Aer
* **Scientific Computing:** NumPy
* **Visualization:** Matplotlib

---

## 📂 Project Structure

```text
Quantum-Random-Number-Generator/
├── qrng.py              # Generates quantum random numbers
├── statistics.py        # Calculates measurement statistics
├── histogram.py         # Displays measurement histogram
├── comparison.py        # Compares quantum and classical randomness
├── requirements.txt     # Project dependencies
└── README.md            # Project documentation
```

---

## ▶️ Running the Project

Run each module individually:

### Generate Quantum Random Numbers

```bash
python qrng.py
```

### View Statistics

```bash
python statistics.py
```

### Display Histogram

```bash
python histogram.py
```

### Compare with Classical Random Numbers

```bash
python comparison.py
```

---

## 📊 Sample Output

### Quantum Random Number Generation

```text
{'0': 508, '1': 492}
```

### Statistics

```text
Zeros: 508
Ones: 492
Mean: 500.0
Standard Deviation: 8.0
```

The histogram displays an approximately equal distribution between **0** and **1**, demonstrating the probabilistic nature of quantum measurement.

---

## 🎯 Learning Objectives

This project helps demonstrate:

* Quantum superposition
* Quantum measurement
* Quantum randomness
* Quantum circuit simulation using Qiskit
* Statistical analysis of quantum measurement outcomes
* Comparison between quantum and classical random number generation

