# Optimization of Harbor Container Loading and Allocation Using Class-Based Operational Time Mapping

**M.Sc. Engineering Thesis — National Kaohsiung Normal University (NKNU)**
Yasir Afaque · July 2025

---

## Abstract

This study tackles the challenge of optimizing harbor container allocation to improve operational efficiency and reduce handling time. A Genetic Algorithm (GA), implemented through the Evolver optimization tool in Microsoft Excel, was used to solve the problem. The mathematical model includes realistic operational limits such as stacking rules, container sizes, destination logic, and class-based operational time mapping (CBOTM).

Simulations were run on datasets with **100 and 500 container entries** to assess both performance and scalability. Key results:

| Metric | 100 Containers | 500 Containers |
|---|---|---|
| Handling time reduction | **26.9%** | Scalable |
| Re-handling move reduction | **76.9%** | Strong class alignment |
| Crane idle time reduction | **66.7%** | Near-feasible at scale |
| Combo class accuracy | ~94% | ~86% |

---

## Research Overview

### Problem
Container terminals face compounding inefficiencies from poor stacking strategies, timing mismatches, and the absence of unified classification-based allocation logic. Existing models typically address a single domain — berth scheduling *or* yard allocation *or* crane assignment — without integrating all three.

### Solution
A hybrid **GA + CBOTM** framework implemented in Excel/Evolver that:
- Groups containers by priority class, weight class, and size class into a 24-combination ComboID system
- Maps each combination to a calibrated operational handling time
- Minimises total time subject to soft and hard constraints for capacity, stacking order, and class balance
- Produces fully auditable, spreadsheet-visible allocation decisions

### Key Innovation — Class-Based Operational Time Mapping (CBOTM)
Rather than treating all containers as equivalent, CBOTM assigns each container a time weight based on its class profile. This drives the GA to produce class-coherent yard layouts that reduce re-handles and crane idle time — not just optimise abstract costs.

---

## Methodology

```
Problem Identification
       ↓
Mathematical Modelling (Objective + Penalty Functions)
       ↓
Data Cleaning & Augmentation (Kaggle shipping dataset)
       ↓
ComboID Assignment & CBOTM Matrix Setup
       ↓
GA Implementation via Evolver (Excel)
       ↓
Simulation: 100-container & 500-container datasets
       ↓
Validation & Comparative Analysis
```

### GA Parameters
| Parameter | 100-Container Run | 500-Container Run |
|---|---|---|
| Population size | 600 | 1200 |
| Crossover rate | 0.6 | 0.7 |
| Mutation rate | 0.08 | 0.1 |
| Max trials | 20,000 | 20,000 |
| Stopping criterion | Progress < 0.01% | Progress < 0.01% |

### Objective Function
The fitness function minimises total CBOTM handling time plus calibrated soft penalties for:
- Capacity overflow (`u_s`)
- Stacking/safety violations (`v_s`)
- Class-balance deviation (`z_g`)
- Time-window violations (`w_{i,s}`)
- Class/combo mismatch (`m_{i,s}`)

---

## Results Summary

### 100-Container Case
- Fully feasible solution (zero capacity and stacking violations)
- Objective dominated by CBOTM time (97.68% time / 2.32% penalties)
- Rapid convergence — best found at trial 65,826 of 85,826

### 500-Container Case
- Scalable performance with minor residual violations (4 capacity, 2 stacking)
- Objective remained time-dominated (96.58% time / 3.17% penalties)
- Longer convergence plateau reflects increased combinatorial complexity

---

## Tools & Technologies

- **Optimisation engine:** Evolver (GA add-in for Microsoft Excel) by Palisade Corporation
- **Modelling environment:** Microsoft Excel (VLOOKUP, SUMPRODUCT, INDEX-MATCH, conditional logic)
- **Dataset source:** Global shipping dataset (Kaggle), cleaned and augmented
- **Visualisation:** Evolver Watcher (progress, diversity, population, log panels)

---

## Repository Contents

```
📄 revised_thesis.pdf          Full M.Sc. thesis document
📄 README.md                   This file
```

> The full Excel simulation workbook (Data_100, Data_500, ComboTable, Summary sheets) is available on request.

---

## Academic Details

| Field | Detail |
|---|---|
| Degree | Master of Science — Engineering International Graduate Program |
| Institution | National Kaohsiung Normal University (NKNU), Kaohsiung, Taiwan |
| Supervisor | Prof. Dr. Pei Zhen Sun |
| Co-Supervisor | Prof. Dr. Shu Chun Ho |
| Submission date | July 23, 2025 |
| Funding | Taiwan Ministry of Education (MOE) Scholarship |

**Keywords:** Genetic Algorithm · Evolver · Container Allocation · Port Optimisation · Class-Based Operational Time Mapping · Harbor Logistics · Maritime Operations

---

## Relevance to UX & Systems Design

This research directly informs my approach to UX design:

- **Systems thinking** — understanding how a single design decision (e.g. the ComboID classification) restructures the entire downstream system, directly parallels how an onboarding flow change cascades through an entire app architecture
- **Quantitative evaluation** — building and validating measurable performance metrics transfers directly to UX KPIs, usability testing, and data-informed iteration
- **Constraint modelling** — designing within hard and soft constraints (safety rules, capacity limits) mirrors UX design within accessibility requirements, platform constraints, and user mental models
- **Iterative refinement** — the GA's selection–crossover–mutation loop mirrors the UX design cycle: prototype → test → synthesise → iterate

---

## Contact

**Yasir Afaque**
Kaohsiung, Taiwan
yasirafaque25@gmail.com
[LinkedIn](https://www.linkedin.com/in/yasir-afaque) · [UX Portfolio](https://yasir164.github.io/ux-portfolio) · [GitHub](https://github.com/Yasir164)
