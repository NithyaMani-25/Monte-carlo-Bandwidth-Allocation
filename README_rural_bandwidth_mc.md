# Monte Carlo Reinforcement Learning-Based Adaptive Bandwidth Allocation for Rural Digital Infrastructure

## 1. Project Overview

This project is a simulation-based Reinforcement Learning prototype that
learns how to allocate limited internet bandwidth among rural villages
sharing a central internet gateway.

The initial setup contains: - One shared internet gateway with 100 Mbps
capacity. - Three villages: Village A, Village B, and Village C. -
Changing hourly bandwidth demand. - 24 allocation decisions per
simulated day. - First-Visit Monte Carlo Control with an epsilon-greedy
policy. - Comparisons against equal and fixed bandwidth allocation.

> This is a simulation. It does not connect to or control real routers.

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

## 6. Project Structure

After running the program, the output directory is created:

``` text
rural-bandwidth-monte-carlo/
├── rural_bandwidth_mc.py
├── README.md
└── mc_bandwidth_results/
    ├── training_rewards.csv
    ├── policy_comparison.csv
    ├── 01_training_rewards.png
    ├── 02_throughput_comparison.png
    ├── 03_satisfaction_comparison.png
    ├── 04_fairness_comparison.png
    └── 05_utilization_comparison.png
```

## 7. Requirements

-   Python 3.10 or later recommended.
-   NumPy.
-   Matplotlib.

Install dependencies:

``` bash
python -m pip install numpy matplotlib
```

## 8. How to Run

1.  Download `rural_bandwidth_mc.py`.
2.  Open its folder in VS Code or a terminal.
3.  Install the dependencies:

``` bash
python -m pip install numpy matplotlib
```

4.  Run the program:

``` bash
python rural_bandwidth_mc.py
```

5.  View the printed evaluation results and the files saved in
    `mc_bandwidth_results`.

The simulation uses a fixed random seed for reproducibility.

## 9. Baseline Methods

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

## 10. Performance Metrics

  -----------------------------------------------------------------------
  Metric                              Meaning
  ----------------------------------- -----------------------------------
  Throughput                          Total bandwidth actually used to
                                      serve demand, in Mbps

  Demand satisfaction                 Average fraction of each village's
                                      demand that is served

  Jain's fairness index               Fairness of demand satisfaction;
                                      closer to 1 indicates greater
                                      fairness

  Bandwidth utilization               Fraction of gateway capacity
                                      actually used

  Unmet demand                        Requested bandwidth not served, in
                                      Mbps

  Estimated latency                   Simplified congestion-delay proxy
  -----------------------------------------------------------------------

**Metric limitation:** The program's latency value is not measured
packet latency. It is a simple indicator calculated from unmet demand.
The current simulation does not implement packet-level networking or
calculate actual packet loss.

## 11. Output Files

  -----------------------------------------------------------------------
  File                                Description
  ----------------------------------- -----------------------------------
  `training_rewards.csv`              Average reward per training episode

  `policy_comparison.csv`             Test metrics for equal, fixed and
                                      Monte Carlo policies

  `01_training_rewards.png`           Monte Carlo learning curve

  `02_throughput_comparison.png`      Throughput comparison

  `03_satisfaction_comparison.png`    Demand-satisfaction comparison

  `04_fairness_comparison.png`        Fairness comparison

  `05_utilization_comparison.png`     Bandwidth-utilization comparison
  -----------------------------------------------------------------------

## 12. Research Considerations and Limitations

This is an initial experimental model. Monte Carlo is not guaranteed to
outperform the baselines.

For a defensible research evaluation:

1.  Use realistic rural network-demand data where available, or document
    the assumptions used to generate synthetic demand.
2.  Repeat experiments with multiple random seeds and report averages
    and variability.
3.  Compare all methods using identical test demand traces.
4.  Test different reward weights and explain their effects.
5.  Examine whether grouping continuous demand into low, medium and high
    levels loses useful information.
6.  Examine whether the candidate action set is sufficiently expressive.
7.  Add real network measurements or packet-level simulation before
    reporting actual latency, packet loss or reliability.
8.  Enforce practical constraints such as minimum guaranteed bandwidth
    and changing gateway capacity.

The current environment assumes that all 100 Mbps can be allocated at
each decision step. Actual throughput is limited by demand, so unused
capacity is not forcibly consumed.

## 13. Future Enhancements

-   Increase the number of villages.
-   Use real rural broadband demand measurements.
-   Include minimum bandwidth guarantees for essential services.
-   Model link failures and changing gateway capacity.
-   Add packet-level simulation to measure real latency and packet loss.
-   Compare First-Visit Monte Carlo with Every-Visit Monte Carlo,
    Q-learning and other suitable algorithms.
-   Develop a dashboard to visualize village demand and allocation
    decisions.

## 14. Expected Research Contribution

This project explores adaptive bandwidth allocation for rural digital
infrastructure. It investigates whether a Monte Carlo Reinforcement
Learning policy can balance demand satisfaction, fairness and bandwidth
utilization better than simple allocation baselines.

The effectiveness of the approach must be established through
reproducible experiments and measured results.

## 15. Project Details

-   **Project title:** Monte Carlo Reinforcement Learning-Based Adaptive
    Bandwidth Allocation for Rural Digital Infrastructure
-   **Domain:** Digital Infrastructure, Reinforcement Learning and Rural
    Broadband Networks
-   **Algorithm:** First-Visit Monte Carlo Control
-   **Implementation:** Python
-   **Project type:** Simulation-based research prototype
