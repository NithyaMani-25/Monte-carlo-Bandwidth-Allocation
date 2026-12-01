# Monte Carlo Reinforcement Learning-Based Adaptive Bandwidth Allocation for Rural Digital Infrastructure

## 1. Project Overview

This project is a Reinforcement Learning prototype that
learns how to allocate limited internet bandwidth among rural villages
sharing a central internet gateway.

The initial setup contains: - One shared internet gateway with 100 Mbps
capacity. - Three villages: Village A, Village B, and Village C. -
Changing hourly bandwidth demand. - 24 allocation decisions per
simulated day. - First-Visit Monte Carlo Control with an epsilon-greedy
policy. - Comparisons against equal and fixed bandwidth allocation.


## 2. Problem Statement

Rural villages may share limited broadband infrastructure. Their
bandwidth requirements can differ and change during the day. Fixed
allocation may not adapt to these changing requirements.

This project investigates whether Monte Carlo Reinforcement Learning can
learn an adaptive allocation policy that balances: 1. Demand
satisfaction. 2. Fairness among villages. 3. Efficient use of available
bandwidth.

The sum of allocations must never exceed the gateway capacity.

## 3. Objectives

-   Simulate a shared rural broadband network.
-   Generate changing bandwidth demand.
-   Formulate bandwidth allocation as an RL problem.
-   Implement First-Visit Monte Carlo Control.
-   Compare Monte Carlo with equal and fixed allocation.
-   Evaluate throughput, demand satisfaction, fairness, utilization and
    unmet demand.
-   Save experiment results as CSV files and graphs.

## 4. System Workflow

1.  The gateway provides a fixed bandwidth capacity.
2.  The environment generates hourly demand for each village.
3.  Demand levels and time period are encoded as an RL state.
4.  The agent selects a feasible bandwidth allocation.
5.  The environment calculates served demand and reward.
6.  One episode ends after 24 hourly decisions.
7.  First-Visit Monte Carlo calculates returns and updates Q-values.
8.  The trained policy is evaluated against baseline methods.

## 5. Reinforcement Learning Formulation

### State

The state contains the demand level of each village and the time period:

\[ s_t=(L_A,L_B,L_C,P_t) \]

Each village demand is grouped into: - Low: 0--20 Mbps. - Medium: 21--40
Mbps. - High: above 40 Mbps.

There are 3 demand levels for each of 3 villages and 4 time periods:

\[ 3\^3 `\times 4`{=tex} = 108 `\text{ states}`{=tex} \]

### Action

An action is a bandwidth allocation to the three villages. The initial
implementation uses 10 Mbps increments and ensures:

\[ b_A+b_B+b_C=100 \]

All candidate allocations are generated automatically.

### Reward

The reward combines demand satisfaction, fairness and bandwidth
utilization:

\[ R_t=100(0.55S_t+0.30F_t+0.15U_t) \]

where: - (S_t): average village demand satisfaction. - (F_t): Jain's
fairness index over village satisfaction ratios. - (U_t): fraction of
gateway capacity actually used.

The weights are initial experimental choices. They should be justified
and tested in research experiments.

### Episode and Return

One episode represents one simulated day with 24 hourly allocation
decisions.

The discounted return is:

\[
G_t=R\_{t+1}+`\gamma `{=tex}R\_{t+2}+`\cdots`{=tex}+`\gamma`{=tex}\^{T-t-1}R_T
\]

### First-Visit Monte Carlo Update

After the episode ends, the first occurrence of each state-action pair
is updated:

\[ Q(s,a)`\leftarrow `{=tex}Q(s,a)+`\frac{1}{N(s,a)}`{=tex}\[G-Q(s,a)\]
\]

Here, (Q(s,a)) is the estimated value, (G) is the observed return, and
(N(s,a)) is the number of first-visit returns recorded for that pair.

The agent uses epsilon-greedy action selection during training to
balance exploration and exploitation.


## 6. Requirements

-   Python 3.10 or later recommended.
-   NumPy.
-   Matplotlib.

Install dependencies:

``` bash
python -m pip install numpy matplotlib
```


## 7. Baseline Methods

### Equal allocation

The gateway capacity is divided equally:

\[ b_A=b_B=b_C=`\frac{100}{3}`{=tex}`\text{ Mbps}`{=tex} \]

### Fixed allocation

The same allocation is used at every time step: - Village A: 40 Mbps. -
Village B: 35 Mbps. - Village C: 25 Mbps.

### Monte Carlo allocation

The trained agent observes the current state and selects an allocation
using its learned state-action values.

All methods are evaluated on simulated test episodes.


## 8. Future Enhancements
-   Increase the number of villages.
-   Use real rural broadband demand measurements.
-    Q-learning and other suitable algorithms.
-   Develop a dashboard to visualize village demand and allocation
    decisions.


-   **Implementation:** Python
-   **Project type:** Simulation-based research prototype
