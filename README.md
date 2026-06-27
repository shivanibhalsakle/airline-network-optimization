# Airline Network Profit Optimization using Mixed Integer Linear Programming

## Overview

This project develops a Mixed Integer Linear Programming (MILP) model to optimize flight frequencies across a network of airline routes while maximizing projected profitability under operational capacity constraints.

The optimization model was implemented in Python using Gurobi and evaluates the optimal allocation of limited flight-hour capacity across 30 international routes. The project also extends the optimization framework with a machine learning component to improve profit estimation for decision-making.

---

## Business Problem

Airlines operate under limited aircraft availability and flight-hour capacity. Determining how many flights should be scheduled on each route directly impacts profitability.

The objective of this project is to identify the optimal number of flights for each route while satisfying operational constraints and maximizing projected network profit.

---

## Technologies

- Python
- Gurobi Optimizer
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## Optimization Approach

The optimization model was formulated as a Mixed Integer Linear Programming (MILP) problem.

### Objective

Maximize total projected network profit.

### Constraints

- Flight-hour capacity
- Historical maximum flight frequencies
- Non-negative integer decision variables

The model aggregates flight-level data into route-level parameters before solving the optimization problem using Gurobi.

---

## Machine Learning Extension

A supervised machine learning model was developed to predict flight-level profitability using historical operational features.

The predicted profits can be incorporated into the optimization model, enabling more data-driven flight scheduling decisions compared to relying solely on historical averages.

---

## Results

### Key Outcomes

- Increased projected network profit by **$43.0M (7.47%)**
- Optimized flight frequencies across **30 airline routes**
- Utilized approximately **84%** of available flight-hour capacity
- Performed capacity and profitability sensitivity analyses

### Top Profit-Contributing Routes

![Top Routes](images/top_routes_profit.png)

---

### Flight-Hour Capacity Utilization

![Capacity Utilization](images/capacity_utilization.png)

---

### Capacity Sensitivity Analysis

![Capacity Sensitivity](images/capacity_sensitivity.png)

---

### Profit Sensitivity Analysis

![Profit Sensitivity](images/profit_sensitivity.png)

---

## Repository Structure

```
airline-network-optimization/
├── Airline_Optimization.ipynb
├── README.md
├── requirements.txt
├── data/
├── results/
└── images/
```

---

## Future Improvements

- Multi-objective optimization
- Dynamic demand forecasting
- Aircraft assignment optimization
- Crew scheduling integration
- Stochastic demand modeling