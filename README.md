# Nash Equilibrium in Online Retail  
## *Price Competition with Advertising and Social Network Influence*

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python)  
![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-blue?logo=pandas)  
![NetworkX](https://img.shields.io/badge/NetworkX-3.0%2B-blue?logo=networkx)  
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7%2B-blue?logo=python)  
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

---

### Project Overview

This project simulates **competitive pricing and advertising strategies** between two online sellers using **real UK retail transaction data**. We model demand as a function of:

- **Price sensitivity**  
- **Advertising spend**  
- **Social influence** propagated through a **customer network** (NetworkX)

A **Nash equilibrium** is computed via **damped best-response iteration**. Sensitivity analysis shows how **social influence amplifies profit gaps**.

---

### Key Features

| Feature | Description |
|-------|-----------|
| **Real Data** | 525k → 364k cleaned UK retail transactions |
| **Product Selection** | "BLUE KASHMIRI COFFEE TABLE" with \$100+ price variation |
| **Demand Model** | `D_i = 10 + 0.6m_i + 3.0(p_j - p_i) + γ·influence_i` |
| **Nash Solver** | Damped best-response (λ=0.3) → stable equilibrium |
| **Social Network** | 100-node small-world graph (Watts-Strogatz) |
| **Network Influence** | 1-hop weighted influence score |
| **Visualization** | Profit landscape, Nash path, social impact |

---

### Results

| Metric | Seller A | Seller B |
|-------|----------|----------|
| **Equilibrium Price** | \$49.21 | \$49.45 |
| **Ad Budget** | \$98.9 | \$98.9 |
| **Profit (γ=0.1)** | \$1,702 | \$1,723 |
| **Profit (γ=1.6)** | \$2,110 | **\$2,555** (+48%) |
| **Network Influence** | 2.80 | **13.40** (4.8×) |

> **Insight**: Even **1 vs 2 customers** → **4.8× influence** → **21% profit gap** at high social influence.

---

### Repository Structure
