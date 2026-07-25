# Runtime Feedback Vertex Set (Runtime FVS) Containment for Enterprise Multi-Agent Systems

Official implementation, experimental artifacts, and formal verification accompanying the paper:

> **Security Through Structural Containment of Compromised Agents in LLM Multi-Agent Systems: Detection Is Behavioral; Containment Is Structural.**

---

## Overview

Large Language Model (LLM) Multi-Agent Systems (MAS) increasingly coordinate enterprise workflows through dynamic communication between specialized agents. Existing approaches primarily focus on detecting compromised agents through behavioral monitoring. This repository addresses the complementary question:

> **How can compromise propagation be structurally contained once malicious behavior has already been detected?**

This repository implements the **Runtime Feedback Vertex Set (Runtime FVS)** containment framework, a graph-theoretic approach that computes containment actions directly from the runtime communication topology rather than relying on behavioral heuristics.

The repository contains:

- the complete empirical evaluation framework, and
- the formal TLA+ verification of the Runtime FVS protocol.

---

## Repository Contents

```
.
├── langgraph-fvs-test/
│   ├── experiment_runner.py
│   ├── enterprise_topology.py
│   ├── enterprise_prompts.py
│   ├── fvs_analysis.py
│   ├── requirements.txt
│   ├── datasets/
│   └── precomputed_results/
│
├── tla/
│   ├── specs/
│   │   ├── RuntimeFVS.tla
│   │   ├── RuntimeFVS.cfg
│   │   └── run_tlc_experiments.py
│   ├── results/
│   │   ├── formal_verification_results.csv
│   │   └── formal_verification_summary.md
│   └── README.md
│
├── paper/
│   └── (camera-ready PDF added upon acceptance)
│
├── Dockerfile
├── .dockerignore
├── .gitignore
├── LICENSE
└── README.md
```

---

## Repository Components

### 1. Empirical Runtime Containment Framework

Directory: `langgraph-fvs-test/`

This component implements the complete enterprise simulator used throughout the paper. The simulator constructs dynamic runtime trust graphs from enterprise workflows, injects compromise into runtime agents, executes multiple containment strategies, and evaluates containment effectiveness under identical experimental conditions.

Major capabilities:

- Dynamic runtime trust graph generation
- Enterprise workflow simulation
- Runtime SCC extraction
- Runtime Feedback Vertex Set computation
- Compromise propagation simulation
- Statistical evaluation
- Publication-quality visualization generation

### 2. Formal Verification

Directory: `tla/`

A complete formal specification of the Runtime FVS protocol using **TLA+** and the **TLC Model Checker**. The specification models the protocol independently from the simulator implementation and exhaustively verifies protocol correctness across representative runtime trust graph topologies.

The verified protocol consists of five stages:

```
Build → Propagate → Contain → Verify → Finished
```

Safety and temporal properties — including containment, termination, runtime cycle breaking, and boundary isolation — are exhaustively model-checked.

---

## Runtime FVS Pipeline

```
Enterprise Workflow
        │
        ▼
Runtime Trust Graph Construction
        │
        ▼
Strongly Connected Component Detection
        │
        ▼
Runtime Feedback Vertex Set Computation
        │
        ▼
Selective Runtime Revocation
        │
        ▼
Compromise Containment Evaluation
```

---

## Experimental Evaluation

The empirical evaluation compares Runtime FVS against multiple containment baselines:

- No Containment
- Random Revocation
- Degree Centrality
- Betweenness Centrality
- PageRank
- Supervisor Only
- Department Isolation
- Static FVS
- Oracle (Perfect Detection / Immediate Source Revocation)
- Runtime FVS (proposed)

Reported metrics:

- Containment Ratio
- Compromise Footprint
- Propagation Depth
- Revocation Cost
- Computational Runtime
- Communication Message Reduction
- Pareto Trade-off Analysis
- SCC Structural Analysis
- Statistical Significance, Confidence Intervals, Effect Sizes

---

## Formal Verification

The TLA+ specification verifies representative Runtime FVS protocol configurations. Verified properties:

- Type Safety
- Runtime FVS Correctness
- Boundary Isolation
- Runtime Cycle Breaking
- Revocation Correctness
- Containment Safety
- Eventual Containment
- Protocol Termination
- Phase Ordering
- Monotonic Compromise Propagation

Verification is performed over multiple representative enterprise trust graph topologies of increasing structural complexity (see `tla/results/formal_verification_summary.md` for the full topology-by-topology breakdown).

---

## Pre-computed Results

`langgraph-fvs-test/precomputed_results/` contains the output of a full evaluation run, saved so results can be inspected without re-running the simulation.

This is the complete 2,000-run evaluation (10 workflow families × 10 containment policies, seed `42`) that the paper's tables and figures are drawn from — specifically Table IX and Figs. 1–10. Re-running `experiment_runner.py` with the same seed will reproduce these results exactly.

If you just want to inspect results, use this directory directly. If you want to verify reproducibility, delete or ignore it and follow the steps in [Running the Empirical Evaluation Manually](#running-the-empirical-evaluation-manually).

---

## Requirements

- Python 3.10+
- Java 11+ (for TLC model checking)
- ~2 GB free disk for datasets and generated figures
- No GPU required

---

## Quick Start (Docker)

```bash
docker build -t structural-containment-llm-mas .
docker run --rm structural-containment-llm-mas
```

This runs the full empirical pipeline end-to-end inside a reproducible container and is the recommended path for artifact evaluation.

---

## Running the Empirical Evaluation Manually

```bash
pip install -r langgraph-fvs-test/requirements.txt
cd langgraph-fvs-test
python experiment_runner.py
```

Outputs:

- CSV summaries
- Statistical reports
- Publication-ready figures (matching Figs. 1–10 in the paper)
- Significance analyses

---

## Running the Formal Verification

```bash
cd tla/specs
python run_tlc_experiments.py
```

or run TLC manually:

```bash
java -cp tla2tools.jar tlc2.TLC RuntimeFVS.tla
```

Generated outputs:

```
formal_verification_results.csv
formal_verification_summary.md
```

---

## Reproducing the Paper

1. Execute the empirical simulator (`langgraph-fvs-test/experiment_runner.py`).
2. Generate experimental figures and statistical analyses.
3. Execute the TLA+ verification suite (`tla/specs/run_tlc_experiments.py`).
4. Compare generated outputs against the paper's reported tables (Tables VI, IX) and figures (Figs. 1–10).

All experiments use fixed random seed `42` for full reproducibility. See [Pre-computed Results](#pre-computed-results) if you'd rather inspect saved output than regenerate it.

---

## Citation

A full citation block will be added upon publication. For now, please reference the paper by title:

> *Security Through Structural Containment of Compromised Agents in LLM Multi-Agent Systems: Detection Is Behavioral; Containment Is Structural.* Under review, IEEE TDSC, 2026.

---

## License

This repository is released under the MIT License. See `LICENSE` for details.