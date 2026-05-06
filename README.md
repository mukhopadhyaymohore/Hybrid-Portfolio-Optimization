# Hybrid Quantum-Classical Framework for Multi-Objective Portfolio Optimization

---

## Overview

This project designs, implements, and critically evaluates a hybrid quantum-classical framework for solving a constrained multi-objective portfolio optimization problem. The problem is formulated as a QUBO (Quadratic Unconstrained Binary Optimization) and solved using five methods — from classical brute force to CVaR-QAOA — with honest comparative analysis including a quantum advantage assessment.

---

## Problem Statement

Select the best 3 assets from a universe of 6, simultaneously balancing:
- **Maximize** expected return
- **Minimize** portfolio risk
- **Minimize** concentration (diversification across sectors)

Subject to three enforced constraints:
1. Cardinality: exactly 3 assets selected
2. Risk threshold: portfolio std dev ≤ 18%
3. Sector diversification: max 1 asset per sector

---

## Methods Implemented

| Method | Type | Purpose |
|---|---|---|
| Brute Force | Classical | Enumerate all C(6,3)=20 combinations, apply constraints |
| Pareto Front Analysis | Classical | Trace all optimal risk-return trade-offs |
| Exact QUBO Solver | Classical | Ground truth on quantum-encoded problem |
| Standard QAOA (p=2) | Quantum | Variational quantum circuit with COBYLA optimizer |
| CVaR-QAOA (α=0.2) | Hybrid | Quantum measurement filtering for improved optimization |

---

## Key Results

| Method | Portfolio | Return | Risk | HHI |
|---|---|---|---|---|
| Brute Force | BETA + DELTA + ZETA | 17.33% | 17.21% | 0.3333 |
| Exact QUBO | ALPHA + GAMMA + EPSILON | 9.33% | 7.28% | 0.3333 |
| Standard QAOA | ALPHA + GAMMA + EPSILON | 9.33% | 7.28% | 0.3333 |
| **CVaR-QAOA** | **BETA + DELTA + EPSILON** | **13.00%** | **11.33%** | **0.3333** |

**CVaR-QAOA achieved 62.25% improvement over Standard QAOA using an identical circuit, converging in 49 iterations vs 150.**

---

## Quantum Advantage Assessment

| Method | Quantum Advantage? |
|---|---|
| Standard QAOA | No — classical brute force is faster at n=6 |
| CVaR-QAOA | Quantum utility demonstrated — 62.25% cost improvement, 3x faster convergence |

CVaR-QAOA exploits the quantum measurement probability distribution as a search filter — retaining only the best α=20% of outcomes. This is a quantum-native mechanism with no direct classical equivalent. Full quantum advantage becomes relevant at n≥50 where brute force becomes computationally intractable.

---

## Project Structure

```
├── notebook.ipynb          # Main implementation notebook
├── research_note.docx      # Full research note with mathematical formulation
├── presentation.pptx       # Presentation slides
└── README.md
```

---

## Notebook Structure

| Cell | Description |
|---|---|
| 1 | Imports and setup |
| 2 | Asset universe — synthetic data, covariance matrix |
| 3 | Brute force enumeration with constraint checks |
| 4 | Pareto front analysis via weighted scalarization |
| 5 | QUBO formulation with 3 constraint types |
| 6 | Ising Hamiltonian conversion |
| 7 | Exact classical QUBO solver |
| 8 | Standard QAOA (p=2, COBYLA) |
| 9 | QAOA convergence tracking |
| 10 | Comparative analysis table |
| 11 | Scalability analysis and plots |
| 8b–8h | CVaR-QAOA implementation, convergence, alpha sensitivity, final comparison |
| 19 | Critical evaluation — quantum advantage assessment |
| 20 | Research note summary |

---

## Installation

```bash
# Create environment (Python 3.10 or 3.11 recommended)
py -3.11 -m venv projectq_env

# Activate
projectq_env\Scripts\activate        # Windows
source projectq_env/bin/activate     # Mac/Linux

# Install dependencies
pip install "qiskit==1.1.0" "qiskit-algorithms==0.3.0" "qiskit-optimization==0.6.0" "qiskit-finance==0.4.0" numpy scipy matplotlib
```

---

## Dependencies

| Package | Version | Purpose |
|---|---|---|
| qiskit | 1.1.0 | Quantum circuit construction |
| qiskit-algorithms | 0.3.0 | QAOA, optimizers |
| qiskit-optimization | 0.6.0 | QUBO formulation, converters |
| qiskit-finance | 0.4.0 | Portfolio optimization utilities |
| numpy | latest | Numerical computation |
| scipy | latest | Classical optimization (COBYLA) |
| matplotlib | latest | Visualization |

---

## QUBO Formulation

```
min  -λ₁ · μᵀx  +  λ₂ · xᵀΣx  +  λ₃ · HHI(x)  +  sector_penalty(x)

where:
  λ₁ = 1.0  (return weight)
  λ₂ = 2.0  (risk weight — deliberately risk-averse)
  λ₃ = 0.5  (concentration weight)
  P₃ = 4.0  (sector penalty per same-sector pair)

Subject to: Σᵢ xᵢ = 3  (hard equality constraint)
```

Ising encoding: **6 qubits · 21 Pauli terms · offset = 149.916**

---

## CVaR-QAOA

Standard QAOA averages all quantum measurement outcomes equally. CVaR-QAOA keeps only the best α% and uses those to update the optimizer:

```
CVaR_α(C) = (1/α) · E[C · 1{C ≤ VaR_α(C)}]
```

Alpha sensitivity results:

| Alpha | Samples Used | Best Cost |
|---|---|---|
| 0.10 | Top 10% | -143.12 |
| 0.20 | Top 20% | -142.00 |
| 0.50 | Top 50% | -136.13 |
| 1.00 | All 100% | -88.87 (= Standard QAOA) |

---

## Limitations

- Synthetic data used — real deployment requires historical price calibration
- Binary selection only — fractional weights need different encoding
- All results on noise-free simulator — real NISQ hardware untested
- No computational speed advantage at n=6
- CVaR best solution found with probability 0.0065 — larger shot counts needed at scale
- Barren plateaus expected beyond n=20 without warm-start initialization

---
