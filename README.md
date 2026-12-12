<div align="center">

# Adarsh Prashar

### Backend and infra engineer building RL environments: parallel sandboxes, AutoQC and verifier red-teaming

[![LinkedIn](https://img.shields.io/badge/LinkedIn-adarshprashar-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/adarshprashar)
[![Email](https://img.shields.io/badge/Email-adarsh.prashar32@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:adarsh.prashar32@gmail.com)
[![Codeforces](https://img.shields.io/badge/Codeforces-Candidate%20Master%20%7C%202048-1F8ACB?style=flat-square&logo=codeforces&logoColor=white)](https://codeforces.com/profile/prashar32)
[![Demo](https://img.shields.io/badge/RL%20env%20platform-4%20min%20demo-7C3AED?style=flat-square)](https://drive.google.com/file/d/1d0mmuvBbnxn7Rr2BsI3UrytXawKx65Iq/view)
[![RiskKernel](https://img.shields.io/badge/RiskKernel-open%20source-22c55e?style=flat-square)](https://github.com/prashar32/riskkernel)

</div>

---

## RL environment platform

<a href="https://drive.google.com/file/d/1d0mmuvBbnxn7Rr2BsI3UrytXawKx65Iq/view">
  <img src="./assets/rl-env-redteam.png" alt="Red-team run: 89 environments attacked, 1 exploitable verifier found" width="100%" />
</a>

**[4 min demo](https://drive.google.com/file/d/1d0mmuvBbnxn7Rr2BsI3UrytXawKx65Iq/view)** - built end to end, and I use it for my own environment work. The repo is private; happy to walk through it.

The idea: an environment is only as good as its verifier. A model does not learn what you meant, it learns what you reward. So every environment is run, checked and attacked before a model trains on it.

| Part | What it does |
|---|---|
| **Parallel runs** | Environments run in parallel Docker sandboxes with resource limits, retries, caching and early stopping. ~140 trials/min on one box. |
| **AutoQC** | Lint and integrity checks, then gates: reference solution x3, no-op and cheat probes, timeouts. Calibration on stand-in models, trajectory audit, rubric review. |
| **Verifier red-team** | Agents hunt for answer files, tamper with tests and guess. It caught a hackable environment that every static check had passed. |
| **Trust report** | 0-100 score and verdict per environment: no credit without a fix, stable across reruns, accepts equivalent answers, survives the red team. |
| **Decision-trace recipe** | Turns a PR review thread or an incident history into a multi-step task graded at every decision, not just the outcome. |
| **verifiers export** | Packages any environment as a Prime Intellect `verifiers` environment for the Environments Hub, with the same partial-credit reward. |
| **Grading** | Field-level F1 partial credit. AutoQC precision and recall measured against human audit labels. |

<img src="./assets/rl-env-trust-report.png" alt="Verifier trust report" width="100%" />

Stack: Python, FastAPI, SQLite, Docker, vanilla JS.

---

## Frontier evals

- **Bespoke Labs** - design and review RL environments for frontier model training.
- **Surge AI** - frontier LLM evals and rubric design for software engineering; contributed to the **sudo L7** benchmark.
- **Mercor** - RL environments, rubrics and evals as an EPM.

---

## RiskKernel - open-source SRE layer for AI agents

**[github.com/prashar32/riskkernel](https://github.com/prashar32/riskkernel)** | Apache-2.0 | Go core + Python SDK

A self-hosted reliability runtime for AI agents. Deterministic cost, loop and time budgets and a kill switch, all enforced in compiled Go, never by an LLM.

| Capability | What it does |
|---|---|
| **Deterministic enforcement** | Cost, loop and wall-time budgets enforced in compiled Go. No "the model decides when to stop." |
| **Kill switch** | Pull the plug at the runtime layer. Survives any prompt injection or agent reasoning failure. |
| **Crash-resumable runs** | SQLite-backed run state. Restart anywhere in the loop. |
| **Human approval gates** | Side-effecting tool calls (writes, payments, deletes) need a human signature. |
| **OpenTelemetry GenAI export** | Plugs into the OTel ecosystem, no lock-in. |
| **One env var to adopt** | BYO key, no telemetry, no signups. |

Adapters for Claude Agent SDK, OpenAI Agents SDK and LangChain.

---

## Previously at Omniful

First backend engineer when the team was under 10. Stayed ~3.5 years as it crossed 150, building products from scratch that support 1M+ orders a day.

<table>
<tr>
<td width="50%" valign="top">

**Order Management Service**
1M+ orders/day | 99.9999% uptime | first commit -> launch

**Shipment Management Service** - *"the brain"*
500K+ shipments/month | +35% delivery accuracy

**ClickHouse analytics layer**
1M+ transactions/month | sub-second p95

**Rule Management Service**
-50% feature rollout time | 800+ global sellers

</td>
<td width="50%" valign="top">

**Centralized Logging Service**
Adopted by every backend team | cut incident response 40%

**Monolith -> microservices** (+ DB migration)
Led end to end | zero downtime, zero data loss

**Platform reliability**
SLO-driven monitoring, automated deploys, unified API versioning, 10x peak-traffic scaling

**IC scope**
Built platform tooling from concept to production as the team scaled to 150+

</td>
</tr>
</table>

Stack: Go | PostgreSQL | MongoDB | RocksDB | Redis | Kafka | ClickHouse | AWS

> Most of my code lives in private org repos. **[Snapshot of recent activity ->](https://github.com/adarsh-omniful)**

---

## Earlier project: The Sunrize

A multi-agent AI trading co-pilot for Indian markets, built solo end to end: six specialised agents (orchestrator, news, technicals, macro, risk, journal), a server-enforced risk engine, and live execution through the official Zerodha Kite API.

---

## Competitive programming

<table>
<tr>
<td width="50%" valign="top" align="center">

<a href="https://codeforces.com/profile/prashar32">
  <img src="https://codeforces-readme-stats.vercel.app/api/card?username=prashar32&theme=midnight-purple" alt="Codeforces stats" />
</a>

</td>
<td width="50%" valign="top" align="center">

<a href="https://leetcode.com/prashar32">
  <img src="https://leetcard.jacoblin.cool/prashar32?theme=dark&font=Source%20Code%20Pro&ext=heatmap" alt="LeetCode stats" />
</a>

</td>
</tr>
</table>

| Platform | Status |
|---|---|
| **Codeforces** | Candidate Master, 2048 *(top ~100 in India)* |
| **CodeChef** | 6 star, 2208 |
| **LeetCode** | Guardian, 2249 *(top 0.5%, all-time)* |
| **ICPC** | 2x Regionalist |
| **Google Code Jam** | Round 2 qualifier (2021) |
| **Meta Hacker Cup** | Round 2 qualifier (2021) |

**~3,000 problems solved.** Set 400+ problems for InterviewBit / Scaler Academy hiring contests.

---

## Stack

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=for-the-badge&logo=clickhouse&logoColor=black)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apache-kafka&logoColor=white)

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)

---

<div align="center">

**Open to MTS, RL engineer and research engineer roles on RL environments, evals and AI infra.**

**[adarsh.prashar32@gmail.com](mailto:adarsh.prashar32@gmail.com) | [linkedin.com/in/adarshprashar](https://linkedin.com/in/adarshprashar) | [github.com/prashar32](https://github.com/prashar32)**

</div>
