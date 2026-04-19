# CAL-RL  
**Deployment-Conditioned & Constrained RL Framework & Algorithm for Tool Agents Using Constraint Abstraction Layer [CAL]**

This repository contains the official implementation for the research project. 
---

## Overview

Modern LLM-based agents operate in real-world environments where they:

- call external tools (APIs, browsers, systems)
- incur latency and monetary cost
- operate under memory and compute constraints
- must satisfy safety and reliability requirements

However, existing reinforcement learning (RL) approaches:

- optimize task reward only  
- hard-code cost and latency into reward functions  
- do not adapt to changing deployment constraints  
- require rewriting objectives when constraints change  

---

## Our Approach

We introduce a **modular, deployment-conditioned RL framework** that enables agents to learn under **dynamic, composable constraints**.

Instead of optimizing:


Where constraints can include:

- latency ≤ X  
- cost ≤ Y  
- memory ≤ Z  
- safety and reliability requirements  

---

## Key Contributions

### 1. Constraint Abstraction Layer (CAL)

We introduce a **Constraint Abstraction Layer (CAL)** that:

- decouples constraint logic from policy learning  
- allows constraints to be defined as independent modules  
- enables runtime composition of constraints  
- removes the need to rewrite the RL objective  

Example constraints:

- `LatencyConstraint`
- `CostConstraint`
- `MemoryConstraint`
- `SafetyConstraint`

This enables:

- adding/removing constraints without retraining from scratch  
- scalable integration of multiple constraints  
- flexible deployment across different environments  

---

### 2. Deployment-Conditioned Policy Learning

We train policies that adapt to **deployment-specific constraints**, allowing:

- generalization across different constraint regimes  
- adaptation to changing budgets (cost, latency, memory)  
- improved robustness in real-world environments  

---

### 3. Predictive Constraint Modeling

Instead of learning reactively from constraint violations, we introduce:

> **Predictive modeling of constraint costs before action execution**

Examples:

- predicting tool latency before calling it  
- estimating API cost before execution  
- forecasting memory usage  

This allows the agent to:

- avoid violating constraints proactively  
- make better decisions under uncertainty  
- reduce constraint violation rates  

---

## System Architecture

The framework consists of:

- **Environment Layer**  
  Simulates tool-using agent environments  

- **Trajectory Logging**  
  Records state, actions, rewards, costs, and constraints  

- **Constraint Abstraction Layer (CAL)**  
  Modular constraint definitions and composition  

- **Optimization Engine**  
  Reinforcement learning under constraints  

- **Evaluation Framework**  
  Measures performance, constraint violations, and stability  

---

## Research Questions

This work investigates:

- Can modular constraint abstraction scale without degrading learning stability?  
- Does predictive constraint modeling reduce constraint violations?  
- Can policies generalize across varying constraint regimes without retraining?  
- How well do agents adapt to dynamic changes in cost and latency?  

---

## Evaluation

We evaluate across:

- task success rate  
- constraint violation rate  
- training stability  
- convergence time  
- adaptation to changing constraints  

Comparisons include:

- standard constrained RL  
- predictive constraint modeling (ours)  

---

## Repository Structure

## Status

🚧 This is an active research project.  
Additional features under development: