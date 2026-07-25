# Multi-Agent System (MAS) Simulator — FVS Containment Framework

This directory contains the empirical simulator, graph containment algorithms, and statistical analysis pipeline for validating Feedback Vertex Set (FVS) based compromise containment in Enterprise Multi-Agent Systems.

---

## Architectural Overview

The simulator models an enterprise software development and business workflow across five core departments: **Executive, Research, Engineering, Security, and Operations**.

### 1. Dynamic Role-Based Runtime Graph Construction

Instead of using static, pre-defined department channels, the simulator dynamically constructs a **Runtime Trust Graph** for each workflow based on participating specialists:

- **Active Specialist Contraction**: Using a directed graph contraction algorithm (`contract_department_graph`), the simulator takes the full department structure and contracts paths around inactive specialists (`u -> v -> w` becomes a shortcut edge `u -> w` if agent `v` is inactive).
- **Workflow Traversal**: The workflow traverses departments in a path determined by the specific enterprise prompt task. Inside each active department, the contracted internal topology is generated and stitched together via cross-department handoffs to form the active runtime graph.

### 2. Bounded Compromise Propagation & Containment

- **Compromise Injection**: A target node on the active workflow path is compromised.
- **Propagation Simulation**: The compromise propagates downstream via peer-to-peer agent communication. Propagation depth (hops from source) is tracked via linear-time BFS.
- **FVS Target Revocation**: The simulator identifies the Feedback Vertex Set of the active runtime graph, revokes these target agents (cutting all feedback and review loops), and re-simulates propagation to evaluate containment effectiveness.

---

## Containment Policy Baselines

To evaluate the effectiveness of **Runtime FVS**, the simulator evaluates it against 9 baseline containment policies under identical workflow inputs, compromised nodes, runtime graphs, and seeds (10 policies total):

1. **No Containment** — no containment actions are taken; compromise propagates unhindered.
2. **Random Revocation** — randomly selects and revokes τ<sub>FVS</sub> nodes from active candidates (averaged over 100 independent trials per run).
3. **Degree Centrality** — revokes the top τ<sub>FVS</sub> nodes with the highest degree centrality.
4. **Betweenness Centrality** — revokes the top τ<sub>FVS</sub> nodes with the highest betweenness centrality.
5. **PageRank** — revokes the top τ<sub>FVS</sub> nodes with the highest PageRank score.
6. **Supervisor Only** — revokes department supervisor agents of active departments in the route.
7. **Department Isolation** — disconnects all inter-department communication edges connected to the compromised department, keeping agent states intact.
8. **Static Enterprise FVS** — revokes the complete static FVS set calculated once on the global enterprise graph topology (higher operational cost).
9. **Oracle Compromised Node** — directly revokes the compromised agent itself (blocks propagation but incurs high disruption cost).
10. **Runtime FVS (proposed)** — the reference dynamic feedback vertex set algorithm.

---

## Experimental Results Directory Structure

For every run of `python experiment_runner.py`, a new directory `experiments/exp_NNN/` is atomically created. It contains:

### 1. Analytical Summary CSVs

- **`results.csv`** — raw metrics for the reference Runtime FVS runs.
- **`policy_{name}_summary.csv`** — run-by-run records for each of the 9 alternative containment baselines.
- **`overall_comparison.csv`** — compiled aggregate comparison table reporting mean, median, standard deviation, and 95% confidence intervals for all 10 policies.
- **`statistical_significance.csv`** — the primary hypothesis testing database. For each metric–baseline combination, it logs the chosen test, test statistic, raw p-value, False Discovery Rate (FDR) adjusted p-value, Cohen's d or rank-biserial effect size, effect size magnitude label, and statistical significance flag.
- **`effect_sizes.csv`** — summary of percentage improvements and effect sizes.
- **`confidence_interval_validation.csv`** — validation trace comparing the reported confidence intervals against Student's t recomputations.

### 2. Publication Reports (Markdown & LaTeX)

- **`baseline_significance_summary.md`**
  - Automatically generated comparison sections detailing performance gains, adjusted p-values, and effect sizes (e.g., Cohen's d).
  - Includes ready-to-paste LaTeX tables summarizing paired significance test comparisons, for direct use in the paper.
- **`confidence_interval_report.md`**
  - Mathematical proof and validation logs recomputing 95% CIs directly from raw data using the Student's t-distribution.
  - Flags precision differences relative to standard normal approximations (z = 1.96).

### 3. Visualizations (`experiments/exp_NNN/figures/`)

All plots are exported in both 600 DPI PNG and vector PDF formats:

- **Theorem Flow Grid Layouts** (`run_NNN_before_after`) — 4-panel figures showing (a) Runtime Trust Graph, (b) SCC & Feedback Cycles, (c) Before Containment, and (d) After FVS Containment. FVS nodes are marked with double outlines (black-white rings); unreachable nodes fade to 35% opacity to highlight isolated compromise propagation.
- **Executive Summary Tables** (`run_NNN_summary`) — standalone summary cards presenting 15 key graph and containment metrics.
- **Baseline Comparison Charts**:
  - `baseline_containment_ratio` — average containment ratio with 95% CI error bars.
  - `baseline_k_footprint` — boxplot comparing K Before vs. K After across all policies.
  - `baseline_propagation_depth` — boxplot of propagation hops after containment.
  - `baseline_message_reduction` — bar chart of message count reductions.
  - `baseline_revocation_cost` — average count of revoked agents (cost of policy).
  - `baseline_runtime_comparison` — log-scale computational execution times in milliseconds.
  - `baseline_pareto_frontier` — scatter plot of containment ratio vs. revocation size, highlighting the optimal Pareto frontier.
  - `baseline_tau_distribution` — boxplot showing the distribution of revocation sizes by policy.

---

## Running the Experiments

### 1. Prerequisites

Install dependencies in your Python virtual environment:

```bash
pip install -r requirements.txt
```

### 2. Run Configuration

Configure runs, seeds, and rotation settings inside `experiment_config.json`:

```json
{
  "runs": 2000,
  "enterprise_sizes": [32],
  "workflow_families": 10,
  "prompts_per_family": 10,
  "compromise_rotation": true,
  "seed": 42
}
```

This is the configuration used to produce the full **2,000-run evaluation** reported in the paper (Section X-A, Table VI), using the fixed random seed `42` for reproducibility.

### 3. Execution

Run the simulator to execute all 2,000 workflow simulations, perform baseline testing, compute statistical significance, and generate all plots:

```bash
python experiment_runner.py
```

Outputs are saved in the next available directory under `experiments/exp_NNN/`.