<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <img src="docs/assets/banner-light.svg" width="100%" alt="Agent Containment: Stops one hacked AI agent from infecting the rest.">
</picture>

<br><br>

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Graph_algorithms-8b6cf6?style=flat-square" alt="Graph algorithms">
<img src="https://img.shields.io/badge/TLA%2B-5b21b6?style=flat-square" alt="TLA+">
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">

</div>

## Watch it in under a minute

https://github.com/user-attachments/assets/c517f638-63fe-4361-8fa7-62f3caaa26ed

## What it does

Teams of AI agents pass messages to each other. If one is hacked, it can mislead the next, and the problem can circle through the whole group. Most research asks *"which agent is bad?"* This project asks the next question: **once you know, how do you stop the spread?**

The answer is to look at the network's shape. Trouble keeps circulating through loops, so the method finds a small set of agents that breaks every loop and isolates only those.

<table>
  <tr>
    <td width="33%" valign="top"><h3>Works from live traffic</h3>It maps the messages agents actually send, not a fixed org chart.</td>
    <td width="33%" valign="top"><h3>Cuts only a few</h3>About 3.6 agents isolated per run on average.</td>
    <td width="33%" valign="top"><h3>Tested two ways</h3>Simulated at scale, then checked with a formal model.</td>
  </tr>
</table>

## Results

Average number of agents still infected, lower is better:

| Strategy | Still infected |
|---|---|
| Do nothing | 13.1 |
| Cut at random | 4.1 |
| Most connected first (PageRank) | 1.6 |
| Supervisors only | 1.3 |
| Loop-breaking on the planned network | 0.9 |
| **Loop-breaking on live traffic (this project)** | **0.8** |

That is **93.6% fewer** infected agents than doing nothing, in simulated company-style workflows. A perfect detector that instantly removes the hacked agent would score 0, and is included as a reference point. See the [full statistics](fvs-test/precomputed_results/baseline_significance_summary.md).

<img src="fvs-test/precomputed_results/figures/baseline_k_footprint.png" alt="Chart comparing how many agents stay infected under each strategy">

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/flow-dark.svg">
  <img src="docs/assets/flow-light.svg" width="100%" alt="Map the network, find loops, cut a few agents, check the spread stopped">
</picture>

In graph terms, the set of agents to cut is a *feedback vertex set*, computed on the runtime communication graph. The protocol is also model checked in TLA+ on [four example network shapes](tla/results/formal_verification_summary.md).

## Run it locally

```bash
git clone https://github.com/Sumukh-2006/Structural-Containment-in-LLM-Multi-Agent-Systems.git
cd Structural-Containment-in-LLM-Multi-Agent-Systems
docker build -t agent-containment .
docker run --rm agent-containment
```

No GPU needed. To run without Docker, or to run the TLA+ checks, see the [technical guide](docs/GUIDE.md). Saved results are in [`precomputed_results/`](fvs-test/precomputed_results).

## Who built it

[**Shashank Keshava Murthy**](https://github.com/youngcaptainkeos) and [**Sumukh Shandilya**](https://github.com/Sumukh-2006). This is the code behind the paper *Structural Containment for Security in LLM Multi Agent System: Detection Is Behavioral; Containment Is Structural*.
