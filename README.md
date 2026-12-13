<div align="center">

# Adarsh Prashar

### Backend & infra engineer building RL environments · parallel sandboxes, AutoQC and verifier red-teaming

[![LinkedIn](https://img.shields.io/badge/LinkedIn-adarshprashar-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/adarshprashar)
[![Email](https://img.shields.io/badge/Email-adarsh.prashar32@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:adarsh.prashar32@gmail.com)
[![Codeforces](https://img.shields.io/badge/Codeforces-Candidate%20Master%20·%202048-1F8ACB?style=flat-square&logo=codeforces&logoColor=white)](https://codeforces.com/profile/prashar32)
[![Demo](https://img.shields.io/badge/RL%20env%20platform-4%20min%20demo-7C3AED?style=flat-square)](https://drive.google.com/file/d/1d0mmuvBbnxn7Rr2BsI3UrytXawKx65Iq/view)
[![RiskKernel](https://img.shields.io/badge/RiskKernel-open%20source-22c55e?style=flat-square&logo=github)](https://github.com/prashar32/riskkernel)

</div>

---

## 🧪 RL environment platform

<a href="https://drive.google.com/file/d/1d0mmuvBbnxn7Rr2BsI3UrytXawKx65Iq/view">
  <img src="./assets/rl-env-redteam.png" alt="Red-team run: 89 environments attacked, 1 exploitable verifier found" width="100%" />
</a>

🎬 **[Watch the 4 min demo →](https://drive.google.com/file/d/1d0mmuvBbnxn7Rr2BsI3UrytXawKx65Iq/view)** · built end to end, and I use it for my own environment work · repo is private, happy to walk through it

> A model doesn't learn what you meant — it learns what you reward. So every environment is **run, checked and attacked** before a model trains on it.

| Part | What it does |
|---|---|
| ⚡ **Parallel runs** | Environments run in parallel [Docker](https://www.docker.com) sandboxes with resource limits, retries, caching and early stopping. ~140 trials/min on one box. |
| ✅ **AutoQC** | Lint and integrity checks, then gates: reference solution ×3, no-op and cheat probes, timeouts. Calibration on stand-in models, trajectory audit, rubric review. |
| 🗡️ **Verifier red-team** | Agents hunt for answer files, tamper with tests and guess. It caught a hackable environment that **every static check had passed**. |
| 🛡️ **Trust report** | 0–100 score and verdict per environment: no credit without a fix, stable across reruns, accepts equivalent answers, survives the red team. |
| 🧭 **Decision-trace recipe** | Turns a PR review thread or an incident history into a multi-step task graded at **every decision**, not just the outcome. |
| 📦 **verifiers export** | Packages any environment for [Prime Intellect](https://www.primeintellect.ai)'s [`verifiers`](https://github.com/PrimeIntellect-ai/verifiers) library and the [Environments Hub](https://app.primeintellect.ai/dashboard/environments), with the same partial-credit reward. |
| 📊 **Grading** | Field-level F1 partial credit. AutoQC precision and recall measured against human audit labels. |

<img src="./assets/rl-env-trust-report.png" alt="Verifier trust report" width="100%" />

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

---

## 🎯 Frontier evals

- **[Bespoke Labs](https://www.bespokelabs.ai)** — design and review RL environments for frontier model training.
- **[Surge AI](https://www.surgehq.ai)** — frontier LLM evals and rubric design for software engineering; contributed to the **[sudo L7](https://surgehq.ai/blog/sudo-l7)** benchmark.
- **[Mercor](https://mercor.com)** — RL environments, rubrics and evals as an EPM.

---

## 🛡️ RiskKernel — open-source SRE layer for AI agents

🔗 **[github.com/prashar32/riskkernel](https://github.com/prashar32/riskkernel)** · Apache-2.0 · Go core + Python SDK

A self-hosted reliability runtime for AI agents. Deterministic cost / loop / time budgets and a kill switch — all enforced in compiled [Go](https://go.dev), never by an LLM.

| Capability | What it does |
|---|---|
| **Deterministic enforcement** | Cost, loop, and wall-time budgets enforced in compiled Go. No "the model decides when to stop." |
| **Kill switch** | Pull the plug at the runtime layer. Survives any prompt-injection or agent reasoning failure. |
| **Crash-resumable runs** | [SQLite](https://www.sqlite.org)-backed run state. Restart anywhere in the loop. Git-native, owned memory. |
| **Human approval gates** | Side-effecting tool calls (writes, payments, deletes) require a human signature. |
| **[OpenTelemetry](https://opentelemetry.io) GenAI export** | Plug into the OTel ecosystem; no proprietary lock-in. |
| **One env var to adopt** | BYO key, no telemetry, no signups. |

Adapters for [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview), [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/), and [LangChain](https://www.langchain.com).

Positioning: the *risk-engine / SRE layer* for AI agents. Not a gateway ([LiteLLM](https://github.com/BerriAI/litellm)), not an observability dashboard ([Langfuse](https://langfuse.com)), not a content-guardrail engine — interoperates with all of them.

---

## 🏢 Previously at [Omniful](https://www.omniful.ai)

First backend engineer when the team was under 10. Stayed ~3.5 years as it crossed 150, building products from scratch that support **1M+ orders a day**.

<table>
<tr>
<td width="50%" valign="top">

**Order Management Service**
1M+ orders/day · 99.9999% uptime · first commit → launch

**Shipment Management Service** — *"the brain"*
500K+ shipments/month · +35% delivery accuracy

**[ClickHouse](https://clickhouse.com) analytics layer**
1M+ transactions/month · sub-second p95

**Rule Management Service**
−50% feature rollout time · 800+ global sellers

</td>
<td width="50%" valign="top">

**Centralized Logging Service**
Adopted by every backend team · cut platform-wide incident response 40%

**Monolith → microservices** (+ DB migration)
Led end-to-end · zero downtime, zero data loss

**Platform reliability**
SLO-driven monitoring, automated deploys, unified API versioning, 10× peak-traffic scaling

**IC scope**
Built platform tooling from concept to production as the team scaled to 150+

</td>
</tr>
</table>

Stack: [Go](https://go.dev) · [PostgreSQL](https://www.postgresql.org) · [MongoDB](https://www.mongodb.com) · [RocksDB](https://rocksdb.org) · [Redis](https://redis.io) · [Kafka](https://kafka.apache.org) · [ClickHouse](https://clickhouse.com) · [AWS](https://aws.amazon.com)

> Most of my code lives in private org repos. **[Snapshot of recent activity →](https://github.com/adarsh-omniful)**

---

## 🚢 Earlier project: [The Sunrize](https://thesunrize.com)

A multi-agent AI trading co-pilot for Indian markets, built solo end to end: six specialised agents (orchestrator, news, technicals, macro, risk, journal), a server-enforced risk engine, and live execution through [Zerodha Kite Connect](https://kite.trade).

---

## 🏆 Competitive Programming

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
| **[Codeforces](https://codeforces.com/profile/prashar32)** | Candidate Master · 2048 *(top ~100 in India)* |
| **[CodeChef](https://www.codechef.com/users/prashar32)** | 6★ (highest) · 2208 |
| **[LeetCode](https://leetcode.com/prashar32)** | Guardian · 2249 *(top 0.5%, all-time)* |
| **[ICPC](https://icpc.global)** | 2× Regionalist |
| **[Google Code Jam](https://en.wikipedia.org/wiki/Google_Code_Jam)** | Round 2 qualifier (2021) |
| **[Meta Hacker Cup](https://www.facebook.com/codingcompetitions/hacker-cup)** | Round 2 qualifier (2021) |

**~3,000 problems solved.** Set 400+ problems for [InterviewBit](https://www.interviewbit.com) / [Scaler Academy](https://www.scaler.com/academy) hiring contests.

---

## 🛠️ Stack

[![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://go.dev)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)

[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com)
[![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=for-the-badge&logo=clickhouse&logoColor=black)](https://clickhouse.com)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io)
[![Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apache-kafka&logoColor=white)](https://kafka.apache.org)

[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com)
[![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com)

---

<div align="center">

👀 **Open to MTS · RL engineer · research engineer roles on RL environments, evals and AI infra.**

**[adarsh.prashar32@gmail.com](mailto:adarsh.prashar32@gmail.com) · [linkedin.com/in/adarshprashar](https://linkedin.com/in/adarshprashar) · [github.com/prashar32](https://github.com/prashar32)**

</div>
