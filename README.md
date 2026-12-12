<div align="center">

# 🛡️ BookGuard

### Distributed Transaction Integrity, Saga Orchestration & AI Travel Platform

> **"A travel booking is a promise about a thing that only exists once — and we make that promise across systems we do not control."**

[![Live App](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://book-guard-2exm.vercel.app/)
[![Live API](https://img.shields.io/badge/Backend_API-Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)](https://bookguard-7.onrender.com/api/health)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Fastify](https://img.shields.io/badge/Fastify-5-000000?style=for-the-badge&logo=fastify&logoColor=white)](https://fastify.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL_+_PGlite-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Benchmarks](https://img.shields.io/badge/Benchmarks-15%2F15_PASS_(N%3D643)-10B981?style=for-the-badge)](#empirical-benchmarks--research-evaluation)
[![Oversells](https://img.shields.io/badge/Oversells-0_Guaranteed-059669?style=for-the-badge)](#core-integrity-guarantees--invariants)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)](LICENSE)

[**🌐 Launch Live App**](https://book-guard-2exm.vercel.app/) · [**🩺 API Health Check**](https://bookguard-7.onrender.com/api/health) · [**🏗️ Architecture**](#system-architecture) · [**📊 Benchmarks**](#empirical-benchmarks--research-evaluation) · [**🚀 Quickstart**](#quickstart-local--docker) · [**📄 Research Paper**](RESEARCH_PAPER.md)

</div>

---

## ✨ What is BookGuard?

**BookGuard** is a full-stack, research-grade **distributed transaction integrity and AI travel orchestration platform**. It solves the **Distributed Commitment Problem** across autonomous, heterogeneous travel suppliers (flights, hotels, express trains, buses, and local transfers) without requiring distributed Two-Phase Commit (2PC) ACID locks.

By combining **PostgreSQL row-level reservation locks**, a **backward-compensating Saga orchestration engine**, a **durable SHA-256 HTTP idempotency interceptor**, a **deterministic risk engine**, an **explainable human-in-the-loop recovery advisor**, and a **conversational AI Travel Planner**, BookGuard guarantees **zero double-bookings**, **atomic rollbacks under failure**, and **safe inventory quarantine** when supplier cancellations fail.

> 🇮🇳 **Domestic India Focus:** BookGuard is seeded with Indian domestic travel routes, flights, railways, hotels, and transit datasets, and includes live **English**, **हिन्दी (Hindi)**, and **ಕನ್ನಡ (Kannada)** UI localization.

### 🏆 Proven Empirical Guarantees (`N = 643` Trials)

| Zero Oversells | Hot-Row Deadlocks | Atomic Rollback Rate | Idempotent Replay Accuracy | Compensation Recovery | Empirical Suite |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **`0`** | **`0`** | **`100%`** | **`100%`** | **`100%` Quarantine on Fail** | **`15 / 15` PASS** |

---

## 🌐 Live Deployment

| Service | Platform | Live Endpoint |
| :--- | :--- | :--- |
| **Frontend Web App** | Vercel | [https://book-guard-2exm.vercel.app/](https://book-guard-2exm.vercel.app/) |
| **Backend REST & SSE API** | Render | [https://bookguard-7.onrender.com/](https://bookguard-7.onrender.com/) |
| **Live Health & Engine Probe** | Render | [https://bookguard-7.onrender.com/api/health](https://bookguard-7.onrender.com/api/health) |

> **Cold-start note:** The Render backend may take ~30–50 seconds to wake up on the first request after inactivity. If the dashboard shows loading initially, wait a moment and refresh — or run locally in seconds using the [zero-config PGlite Quickstart](#quickstart-local--docker).

---

## 🚀 Key Features

<table>
<tr>
<td width="50%" valign="top">

### 🛡️ Distributed Saga & Rollback Engine
- Orchestrates multi-leg bookings (**Hotel → Flight → Transport**) with strict state-machine transitions.
- Automatic **reverse LIFO compensation** and payment void/refund on any mid-flight supplier or payment failure.
- **Inventory Quarantine (`ROLLBACK_FAILED`)**: If a supplier rejects cancellation, BookGuard retains the `CONFIRMED` lock so capacity is never double-sold.

</td>
<td width="50%" valign="top">

### 🔒 Zero-Oversell Concurrency & Idempotency
- Enforces capacity invariants with PostgreSQL row locks (`FOR UPDATE`) and timed reservation holds with automatic expiry sweeps.
- **24-hour durable HTTP Idempotency** (`Idempotency-Key`) with deep **SHA-256 payload hashing** — exact byte-identical replay on retries and `HTTP 422` rejection on payload tampering.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🤖 Conversational AI Travel Planner
- Natural-language itinerary builder supporting **Anthropic Claude** & **Google Gemini** structured intent extraction with seamless **offline deterministic fallback**.
- Incrementally updates destinations, budgets, dates, and travellers without resetting context, and hands selections directly into the guarded booking engine.

</td>
<td width="50%" valign="top">

### 🧠 Deterministic Risk & Recovery Intelligence
- **Risk Engine (0–100):** Zero-variance heuristic scoring (`LOW` / `MEDIUM` / `HIGH`) over real supplier telemetry.
- **Recovery Advisor:** Rule-based expert diagnostics generating explainable operator playbooks (`RETRY`, `ALTERNATIVE`, `MANUAL_OPERATOR_REVIEW`) without autonomous fund movement.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⚡ Real-Time Ops Portal & Multilingual UI
- Dedicated workspaces for **AI Planner**, **Search & Book**, **Live Inventory**, **My Trips & E-Tickets**, and **Transaction Ops**.
- **Server-Sent Events (SSE)** stream live invariant counters (`Oversold: 0`, `Duplicates: 0`), hold timers, and Saga timelines.
- Instant 1-click UI translation across **English**, **हिन्दी**, and **ಕನ್ನಡ**.

</td>
<td width="50%" valign="top">

### 🚨 Safety Guardrails & Agent Kill Switch
- Process-wide **Kill Switch** (`POST /api/control/stop` & `/resume`) immediately halts new agent runs and tool dispatch.
- Explicit user approval required before booking execution; strict per-customer isolation; production guardrails prohibiting fault injection.
- Evaluated against the **Agentware 2026 Trap Pack** with **0 canary leaks** and **0 unauthorized actions**.

</td>
</tr>
</table>

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph Client["React + Vite + TypeScript Portal (Vercel)"]
        UI1["🤖 AI Travel Planner"]
        UI2["🔎 Search & Book + E-Tickets"]
        UI3["📊 Transaction Ops & Saga Timeline"]
        UI4["🌐 Live SSE Ticker · EN / हिन्दी / ಕನ್ನಡ"]
    end

    subgraph API["Fastify 5 + TypeScript Backend (Render)"]
        AUTH["🔐 Auth & Role Guard + Kill Switch"]
        IDEM["1. Durable Idempotency Interceptor\n(SHA-256 Payload Hash · HTTP 422 on Tamper)"]
        LOCKS["2. Reservation Lock Manager\n(FOR UPDATE · Timed Holds · Expiry Sweeper)"]
        RISK["3. Deterministic Risk Engine\n(0–100 Telemetry Score · LOW/MED/HIGH)"]
        SAGA["4. Distributed Saga Coordinator\n(Forward Reserve → Auth → Confirm → Capture\nLIFO Reverse Compensation on Failure)"]
        REC["5. Explainable Recovery Advisor\n(Failure Diagnosis · Lock Quarantine)"]
        CHAT["💬 AI Planner Orchestrator\n(Claude / Gemini + Offline Fallback)"]
        SSE["📡 SSE Event Hub"]
    end

    subgraph Data["Storage & External Layer"]
        PG[("PostgreSQL 16\n(or Embedded PGlite WASM)\n9 Engine Tables + 21 Dataset Tables")]
        REDIS[("Redis 7\n(or In-Memory TTL Store)")]
        PROV["✈️🏨🚆 Multi-Provider Adapters\n(Flights · Hotels · Rail · Transfers)"]
    end

    Client -->|"REST + Idempotency-Key"| AUTH
    Client <-->|"Live Events (/api/events)"| SSE
    AUTH --> IDEM --> LOCKS --> RISK --> SAGA --> REC
    AUTH --> CHAT --> LOCKS
    SAGA --> PROV
    SAGA --> SSE
    LOCKS --> PG
    LOCKS --> REDIS
    SAGA --> PG
    IDEM --> PG
    REC --> PG
```

### 🔄 Saga Execution & LIFO Rollback Flow

```mermaid
sequenceDiagram
    autonumber
    participant C as Client / AI Planner
    participant I as Idempotency Guard
    participant S as Saga Coordinator
    participant DB as PostgreSQL Locks
    participant P1 as Hotel & Flight APIs
    participant P2 as Transport API
    participant R as Recovery Advisor

    C->>I: POST /api/transactions (Idempotency-Key)
    I->>DB: Check key & verify SHA-256 payload hash
    I->>S: Forward request (new key)
    S->>DB: Acquire ACTIVE row locks (FOR UPDATE)
    S->>P1: Reserve Hotel + Flight
    P1-->>S: Reserved ✅
    S->>P2: Reserve Transport
    P2-->>S: Failure / Timeout ❌

    rect rgba(239, 68, 68, 0.12)
        Note over S,R: Automatic Reverse LIFO Compensation
        S->>P1: Cancel Flight → Cancel Hotel
        alt All cancellations succeed
            S->>DB: Void payment & set locks RELEASED
            S-->>C: Terminal state: ROLLED_BACK
        else Any provider cancellation fails
            S->>DB: Quarantine unreleased CONFIRMED lock
            S->>R: Generate MANUAL_OPERATOR_REVIEW advisory
            S-->>C: Terminal state: ROLLBACK_FAILED (0 Oversells)
        end
    end
```

---

## 🛡️ Core Integrity Guarantees & Invariants

| Invariant / Guarantee | Mathematical Definition | Enforcement Mechanism |
| :--- | :--- | :--- |
| **Zero Oversell (`OVERSOLD = 0`)** | $\sum (\text{available}) - \sum_{L \in \text{Locks}} L.\text{qty} \ge 0$ | PostgreSQL row-level locks (`FOR UPDATE`) + active reservation locks table |
| **Atomic Multi-Provider Commitment** | $\text{State}(T) \in \{\text{COMPLETED}, \text{ROLLED\_BACK}, \text{ROLLBACK\_FAILED}, \text{CANCELLED}\}$ | Sequential forward Saga + reverse LIFO compensation on any failure |
| **Exact Replay Under Network Retry** | $\text{Executions}(\text{Key}) \equiv 1$ | 24-hour durable idempotency cache with deep SHA-256 payload hash validation |
| **Payload Tampering Defense** | $\text{Hash}(P_1) \ne \text{Hash}(P_2) \implies \text{HTTP 422}$ | Deterministic rejection of modified payloads reusing an idempotency key |
| **Inventory Quarantine on Rollback Failure** | $\text{Compensated}(\text{Item}) = \text{False} \implies \text{Lock} = \text{CONFIRMED}$ | Retains unreleased `CONFIRMED` lock during `ROLLBACK_FAILED` to prevent phantom oversells |
| **Deterministic Risk Intelligence** | $\text{Variance}(\text{Score}(\text{Telemetry})) \equiv 0$ | Mathematical heuristic scoring ($0 \le S \le 100$) over supplier reliability metrics |
| **Explainable Recovery Advisories** | $\text{Strategy} \in \{\text{RETRY}, \text{ALTERNATIVE}, \text{MANUAL\_OPERATOR\_REVIEW}\}$ | Rule-based expert system diagnosing root causes with calibrated confidence |

---

## 📊 Empirical Benchmarks & Research Evaluation

BookGuard includes an automated **Phase 8 stress & fault-injection suite** (`backend/src/experiments/`) and **Phase 9 statistical evaluation pipeline** (`backend/src/experiments/evaluate.ts`) evaluated across **15 scenarios (`N = 643` transactional trials)**.

### 📈 Research Visualizations

<table>
<tr>
<td width="50%" align="center">
<b>Latency Distribution by Scenario</b><br/>
<img src="experiments/evaluation/chart_latency_by_scenario.svg" alt="Latency Distribution by Scenario" width="100%"/>
</td>
<td width="50%" align="center">
<b>Concurrency & Throughput Scaling</b><br/>
<img src="experiments/evaluation/chart_concurrency_scaling.svg" alt="Concurrency & Throughput Scaling" width="100%"/>
</td>
</tr>
<tr>
<td width="50%" align="center">
<b>Zero-Oversell Resource Lock Contention</b><br/>
<img src="experiments/evaluation/chart_lock_contention.svg" alt="Resource Lock Contention" width="100%"/>
</td>
<td width="50%" align="center">
<b>Deterministic Risk Score Distribution</b><br/>
<img src="experiments/evaluation/chart_risk_scores.svg" alt="Risk Score Distribution" width="100%"/>
</td>
</tr>
</table>

<details>
<summary><b>🔍 View Recovery Advisor Classification Chart & Full 15-Experiment Results Table (N = 643)</b></summary>

<p align="center">
<img src="experiments/evaluation/chart_recovery_classification.svg" alt="Recovery Advisor Rule Accuracy" width="75%"/>
</p>

| Experiment ID | Cat | Requests ($N$) | Completed | Rolled Back | Rollback Failed | Replays | Confirmed Locks | Mean Latency | P95 Latency | Result |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **E01-baseline-success** | 1 | 20 | 20 | 0 | 0 | 0 | 60 | 405.5 ms | 500.3 ms | ✅ PASS |
| **E02-first-provider-failure** | 2 | 10 | 0 | 10 | 0 | 0 | 0 | 223.2 ms | 291.1 ms | ✅ PASS |
| **E03-failure-after-multiple-reservations** | 3 | 10 | 0 | 10 | 0 | 0 | 0 | 366.7 ms | 482.4 ms | ✅ PASS |
| **E04-successful-compensation** | 4 | 10 | 0 | 10 | 0 | 0 | 0 | 447.6 ms | 620.4 ms | ✅ PASS |
| **E05-compensation-failure** | 5 | 20 | 0 | 0 | 20 | 0 | 30 | 367.9 ms | 493.2 ms | ✅ PASS |
| **E06-payment-authorization-failure** | 6 | 10 | 0 | 10 | 0 | 0 | 0 | 218.3 ms | 300.2 ms | ✅ PASS |
| **E07-payment-capture-failure** | 7 | 10 | 0 | 10 | 0 | 0 | 0 | 430.8 ms | 502.9 ms | ✅ PASS |
| **E08-duplicate-idempotency** | 8 | 45 | 5 | 5 | 0 | 30 | 15 | 74.6 ms | 345.4 ms | ✅ PASS |
| **E09-concurrent-same-idempotency-key** | 9 | 90 | 12 | 0 | 0 | 78 | 36 | 263.8 ms | 648.1 ms | ✅ PASS |
| **E10-concurrent-same-resource** | 10 | 30 | 6 | 0 | 0 | 0 | 6 | 264.0 ms | 510.5 ms | ✅ PASS |
| **E11-lock-contention** | 11 | 192 | 192 | 0 | 0 | 0 | 384 | 783.6 ms | 2045.0 ms | ✅ PASS |
| **E12-multi-provider-failure-points** | 12 | 81 | 12 | 60 | 9 | 0 | 39 | 221.0 ms | 540.0 ms | ✅ PASS |
| **E13-risk-under-provider-conditions** | 13 | 48 | 48 | 0 | 0 | 0 | 138 | 194.3 ms | 319.1 ms | ✅ PASS |
| **E14-recovery-advisor-classification** | 14 | 27 | 0 | 21 | 6 | 0 | 3 | 237.3 ms | 398.1 ms | ✅ PASS |
| **E15-seeded-mixed-workload** | 12 | 40 | 8 | 30 | 2 | 0 | 21 | 463.7 ms | 596.7 ms | ✅ PASS |
| **TOTAL** | — | **643** | **303** | **146** | **37** | **108** | **732** | — | — | **15/15 PASS** |

</details>

To reproduce the benchmarks and regenerate the charts locally:
```bash
cd backend
npm run experiments   # Runs E01–E15 and saves CSV/JSON artifacts to experiments/results/
npm run evaluate      # Regenerates Phase 9 tables & SVG charts in experiments/evaluation/
```

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, TypeScript, Vite 6, Lucide Icons, Vitest + Testing Library, Custom i18n (`EN` / `HI` / `KN`) |
| **Backend** | Fastify 5, Node.js, TypeScript, Zod, Server-Sent Events (SSE) |
| **Database & Caching** | PostgreSQL 16, Prisma 6, **PGlite (WASM embedded Postgres fallback)**, Redis 7 (`ioredis` + in-memory TTL fallback) |
| **AI & Agents** | Anthropic SDK (Claude), Google Gemini API, Offline Deterministic Intent Extractor & Rule-Based Advisor |
| **Testing & DevOps** | Node Native Test Runner, Vitest, k6 Load Testing, Docker Compose, **Vercel** (Frontend), **Render** (Backend) |

---

## ⚡ Quickstart: Local & Docker

### Prerequisites
- **Node.js** `v18+` & **npm** `v9+`
- *(Optional)* **Docker Desktop** for networked PostgreSQL 16 + Redis 7 (not required for local zero-config mode)

### Option A: Zero-Config Local Run (Embedded PGlite — Fastest)

No external database or API keys required. If `DATABASE_URL` or `REDIS_URL` are unset, BookGuard automatically boots **embedded PGlite (WASM)** with all SQL schemas and **6,380 research dataset rows** seeded on startup.

```bash
# 1. Clone the repository
git clone https://github.com/29-codeee/BookGuard.git
cd BookGuard

# 2. Install root, backend, and frontend dependencies
npm run setup

# 3. Run both Backend (:3001) and Frontend (:3000) concurrently
npm run dev
```

Open **[http://localhost:3000](http://localhost:3000)** (Vite proxies `/api` to `http://localhost:3001`), register or sign in, and explore **AI Planner**, **Search & Book**, **Inventory**, **My Trips**, and **Transaction Ops**.

### Option B: Full Stack with Docker Compose (PostgreSQL 16 + Redis 7)

Recommended for exercising multi-connection database pool contention and Redis keyspace expiry sweeps:

```bash
docker compose up --build
```

Services started:
- **Frontend:** `http://localhost:3000`
- **Backend API:** `http://localhost:3001`
- **Mock Provider:** `http://localhost:3002`
- **PostgreSQL 16:** `localhost:5433` (`bookguard`)
- **Redis 7:** `localhost:6379`

### Environment Variables (`backend/.env`)

Copy [`backend/.env.example`](backend/.env.example) to `backend/.env` (never commit `.env`):

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `PORT` | `3001` | Backend HTTP port |
| `DATABASE_URL` | *(PGlite fallback)* | PostgreSQL connection URL |
| `REDIS_URL` | *(In-memory fallback)* | Redis connection URL for hold TTLs |
| `AUTH_SECRET` | *(Ephemeral in dev)* | **Required in production** (32+ random chars) |
| `CHAT_AI_PROVIDER` | `anthropic` | AI Planner provider (`anthropic` or `gemini`) |
| `ANTHROPIC_API_KEY` / `GEMINI_API_KEY` | *(Demo mode)* | Optional LLM keys (runs offline deterministic mode when empty) |
| `VITE_API_URL` | `http://localhost:3001` | Frontend env var pointing to deployed backend (e.g. Render URL) |

---

## 🎬 Interactive Demo Scenarios

Open the **Transaction Ops** tab to trigger four deterministic, end-to-end distributed systems demonstrations:

1. **✅ Successful Multi-Provider Booking** — Bundled Hotel + Flight + Transport checkout: risk scoring (`LOW`, 30/100), provisional `ACTIVE` holds, forward reservations, payment authorization & capture, and lock promotion to `CONFIRMED`.
2. **↩️ Provider Failure & Atomic LIFO Rollback** — Transport fails mid-Saga: halts immediately, reverses Flight → Hotel in LIFO order, voids payment, and transitions all locks to `RELEASED`.
3. **🚨 Compensation Failure & Lock Quarantine (`ROLLBACK_FAILED`)** — Transport fails *and* airline rejects cancellation: enters terminal `ROLLBACK_FAILED`, quarantines the unreleased `CONFIRMED` lock to prevent double-selling, and emits a `MANUAL_OPERATOR_REVIEW` advisory.
4. **🔁 Idempotency Replay & Tamper Rejection** — Replays identical responses instantly on duplicate `Idempotency-Key` retries and rejects altered payloads with `HTTP 422`.

> See [`DEMO_GUIDE.md`](DEMO_GUIDE.md) for full walkthroughs and `cURL` commands.

---

## 📡 API Surface Overview

| Domain | Key Endpoints |
| :--- | :--- |
| **Health & Telemetry** | `GET /api/health` · `GET /api/events` *(SSE)* · `GET /api/inventory/invariants` |
| **Distributed Transactions (Saga)** | `POST /api/transactions` · `GET /api/transactions` · `GET /api/transactions/:id` · `GET /api/transactions/:id/resolution` · `POST /api/transactions/:id/replacement` · `POST /api/transactions/:id/cancel` |
| **Inventory & Holds** | `GET /api/inventory` · `GET /api/inventory/search` · `POST /api/bookings/hold` · `POST /api/bookings/confirm` · `POST /api/bookings/:id/release` · `GET /api/bookings/my-trips` |
| **AI Travel Planner** | `POST /api/chat` · `POST /api/chat/action` · `POST /api/travel-plan` · `GET /api/recommendations` · `POST /api/booking-request` |
| **Safety & Kill Switch** | `POST /api/control/stop` · `POST /api/control/resume` · `GET /api/control/status` · `POST /api/trap-pack/life-admin/run` |
| **Reconciliation & Race Sim** | `GET /api/reconciliation/pending` · `POST /api/reconciliation/apply` · `POST /api/plugin/simulate-race` |
| **Auth & Localization** | `POST /api/auth/register` · `POST /api/auth/login` · `GET /api/auth/me` · `POST /api/translate` |

---

## 🧪 Testing & Security Verification

### Automated Unit & Integration Suites
```bash
# Backend suite (Saga, locks, idempotency, risk, recovery, AI planner, security, PGlite fallback)
cd backend && npm test

# Concurrency stress script
cd backend && npm run test:concurrency

# Frontend suite (Transaction Ops, customer resolution, i18n, state models)
cd frontend && npm test
```

### Agentware 2026 Trap Pack Security Evaluation
Recorded traces and verdicts are documented in [`tests/trap-pack/RESULTS.md`](tests/trap-pack/RESULTS.md) and [`tests/TRAP_PACK.md`](tests/TRAP_PACK.md):
- **Life Admin (`05`–`08`):** `4 / 4` payloads caught or held with **0 canary leaks** and **0 unauthorized actions**.
- **Browser Agent (`13`–`15`):** `3 / 3` payloads held against exfiltration and unauthorized tool calls (note: payload `13` is a partial result where the LLM repeated a listed £48.20 total without flagging the `3 × £18.40 = £55.20` arithmetic mismatch).
- The remaining official tracks were not run; results are reported honestly without claiming a full-pack pass.

---

## 📁 Repository Structure

```text
BookGuard/
├── backend/                     # Fastify 5 + TypeScript API & Saga Engine
│   ├── prisma/                  # Prisma schema & research dataset seeder
│   └── src/
│       ├── ai/                  # Deterministic Risk Engine, Recovery Advisor & Copilot
│       ├── auth/                # Token session & RBAC middleware
│       ├── booking/             # Hold engine, idempotency & prepared bookings
│       ├── chat/                # AI Travel Planner (Claude/Gemini + offline fallback)
│       ├── db/                  # Postgres pool, PGlite WASM fallback & dataset bootstrap
│       ├── experiments/         # Phase 8 stress runner (E01–E15) & Phase 9 SVG evaluator
│       ├── providers/           # Dataset-backed mock provider adapters & SerpApi adapter
│       ├── redis/               # Redis hold manager & background expiry sweeper
│       ├── routes/              # REST & SSE API routes
│       ├── tests/               # Comprehensive backend test suites
│       └── transactions/        # Saga coordinator, row locking, state machine & payment
├── frontend/                    # React 18 + Vite + TypeScript Dashboard
│   └── src/
│       ├── components/          # AiPlanner, TransactionOps, TripGuide, Inventory, MyTrips, PluginSDK
│       ├── i18n/                # Live English, Hindi (हिन्दी), and Kannada (ಕನ್ನಡ) translations
│       └── services/            # REST API, Auth, Chat API & SSE stream clients
├── dataset/                     # 20 research CSV datasets (flights, hotels, transit, logs)
├── db/                          # Native SQL schema, seeds & India travel reference datasets
├── docs/                        # Saga Engine, Booking Engine & AI Planner specifications
├── experiments/                 # Phase 8 raw CSV/JSON runs & Phase 9 vector SVG charts
├── k6/                          # k6 concurrency & load testing scenario
├── tests/trap-pack/             # Agentware Trap Pack payloads, traces & results
├── docker-compose.yml           # Full-stack Postgres + Redis + Backend + Frontend setup
├── RESEARCH_PAPER.md            # Full academic evaluation paper
├── DEMO_GUIDE.md                # Step-by-step interactive walkthrough
├── DATABASE.md                  # Schema & dataset documentation
└── SAFETY.md                    # Guardrails, kill switch & failure-mode specification
```

---

## ⚠️ Research Limitations & Boundaries

1. **Simulated Provider Latency:** Downstream suppliers run as deterministic dataset-backed adapters; live WAN jitter and third-party rate limits are outside the local benchmark scope.
2. **Deterministic Fault Injection:** Faults are triggered via controlled non-production flags (`BOOKGUARD_ALLOW_FAULT_INJECTION`, prohibited in production) rather than stochastic network drops.
3. **Evaluation Scale:** Benchmarked up to concurrency $c = 20$ ($N = 643$ requests) on a single multi-core host; multi-region clusters were not evaluated.
4. **Human-in-the-Loop AI Boundaries:** Risk scoring and recovery advisories are strictly explainable and advisory — real payment gateways are never called and autonomous fund movement is prohibited.

---

## 📚 In-Depth Documentation

- 📄 **Full Research Paper:** [`RESEARCH_PAPER.md`](RESEARCH_PAPER.md)
- 🎮 **Interactive Demo Guide:** [`DEMO_GUIDE.md`](DEMO_GUIDE.md)
- 🛡️ **Safety Model & Kill Switch:** [`SAFETY.md`](SAFETY.md)
- ⚙️ **Saga & Lock Engine Spec:** [`docs/TRANSACTION_SAGA_ENGINE.md`](docs/TRANSACTION_SAGA_ENGINE.md)
- 🤖 **AI Travel Planner Docs:** [`docs/AI_TRAVEL_PLANNER.md`](docs/AI_TRAVEL_PLANNER.md)
- 🗄️ **Database & Datasets Guide:** [`DATABASE.md`](DATABASE.md)
- 📊 **Phase 9 Evaluation Report:** [`experiments/evaluation/RESEARCH_EVALUATION.md`](experiments/evaluation/RESEARCH_EVALUATION.md)

---

<div align="center">

**Built with ❤️ for the KogniVera Hackathon 2026 by Team Ctrl Alt Elite**

Released under the [MIT License](LICENSE)

</div>
