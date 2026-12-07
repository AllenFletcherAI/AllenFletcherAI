<div align="center">

# Allen Fletcher

**Forward Deployed Engineer | AI Systems, Enterprise Integrations & Agentic Workflows**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/allen-fletcher)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/AllenFletcherAI)
[![Email](https://img.shields.io/badge/Direct-allensimeonfletcher%40gmail.com-blue?style=flat&logo=gmail&logoColor=white)](mailto:allensimeonfletcher@gmail.com)
[![Availability](https://img.shields.io/badge/Availability-Immediate%20%7C%20On--Site%20%26%20Remote-brightgreen?style=flat)]()
[![Degree](https://img.shields.io/badge/Degree-Integrated%20M.Tech%20%7C%20AI%20%26%20ML-blueviolet?style=flat)]()

</div>

---

## ⚡ Focus & Engineering Approach

Forward Deployed & AI Systems Engineer building enterprise agent workflows, document intelligence, real-time telemetry, and deterministic data integration pipelines. I specialize in bridging non-deterministic AI models (LLMs, vision extraction, agentic tool-calling) with mission-critical enterprise runtimes (ERP, TMS, SQL Server).

* **Core Focus:** Agentic workflow automation, multimodal document extraction, deterministic rule validation (ISO checksums, statutory tax math, mass conservation), real-time audio/network telemetry, and reproducible offline LLM benchmarking.
* **Architecture Pattern:** Implementing explicit deterministic verification barriers between stochastic AI models and production systems—preventing hallucinations from corrupting operational systems of record.
* **Core Stack:** Python 3.11, FastAPI, Pydantic v2, Model Context Protocol (MCP), JavaScript/TypeScript, Cloudflare Workers, Microsoft SQL Server (T-SQL Staging), PostgreSQL, SQLite (WAL), C# / .NET 8 integrations, and Docker.
* **Role Alignment:** Immediate availability for high-velocity **Forward Deployed Engineer (FDE)**, **Solutions Engineer**, and **AI Systems** roles (India on-site/hybrid/remote, and EU Blue Card § 18g STEM eligible).

---

## 🛠️ Featured Systems

### 1. [Haulitz // Universal 10-Domain Deterministic Verification Gateway](https://github.com/AllenFletcherAI/Haulitz)

> **Live Edge Service:** [https://haulitz.allensimeonfletcher.workers.dev/](https://haulitz.allensimeonfletcher.workers.dev/)  
> **Test Suite:** `30 / 30` deterministic verification scenarios passing (`node tests/verify_haulitz.js`)

* **10-Domain Coverage:** Enforces statutory, mathematical, and checksum invariants across FinTech (§ 14 UStG, ISO 7064 IBAN), Maritime Freight (ADSp 2017, ISO 6346 Modulo-11), Supply Chain, InsurTech, LegalTech (LkSG), HealthTech (GOÄ), E-Commerce (EAN-13), CleanTech, PropTech (HeizkostenV), and Enterprise ERP.
* **Zero Floating-Point Drift:** Uses 64-bit integer cents and DIN 1333 round-half-to-even arithmetic paired with sequential GoBD SHA-256 cryptographic hash chains.
* **Decoupled ERP Integration:** Generates parameterized T-SQL staging statements and typed C# .NET 8 client code (`Microsoft.Data.SqlClient`).

---

### 2. [Adalat-Pulse // Courtroom Hardware & Telemetry Diagnostic Gateway](https://github.com/AllenFletcherAI/adalat-pulse)

> **Mission:** Edge-ready 5-second pre-flight network and acoustic QA gateway built for judicial speech-to-text deployments (**Koyal ASR**) across 11 Indian partner states.  
> **Stack:** Python 3.11, FastAPI, WebSockets, Web Audio FFT, Pydantic v2, SQLite (WAL), Airtable, Slack Block Kit, Linear GraphQL.

* **Deterministic 4-Gate Telemetry:** Combines live WebSocket burst RTT/jitter/packet-loss probes with 512-point FFT acoustic clarity scoring to issue `OPTIMAL`, `DEGRADED`, or `CRITICAL` verdicts before hearings start.
* **103-Bench Bilingual Audio Corpus:** Per-bench acoustic diagnostic harness with synchronized dual-script teleprompters and interactive golden-baseline gauges.
* **Automated Incident Routing:** Dispatches P0 breaches to Slack and Linear, syncs fleet state to Airtable, and triggers local stenographer audio buffer fallbacks on degraded uplinks.

---

### 3. [Offline LLM Evaluation Harness & Functional Prompt Taxonomy](https://github.com/AllenFletcherAI/llm-eval-harness)

> **Research Basis:** M.Tech Thesis (*"A Functional Taxonomy of Prompt Engineering for Large Language Models"*, VIT Bhopal, 2026)

* **100% Offline Reproducible Stack:** Runs local FP16 inference (`Phi-3-mini-4k-instruct`, 3.8B params, `7.6 GB`) on an NVIDIA RTX 3050 (`4.29 GB` VRAM, CUDA 12.1) with `T = 0.0` determinism and zero external API reliance.
* **72 Controlled Experiments:** Evaluated 20 prompting techniques across 5 functional categories (`Cognitive Structuring`, `Verification`, `External Grounding`, `Optimization`, `Structural Conditioning`) over **GSM8K**, **MMLU** (57 topics, 15,908 questions), **HaluEval**, and **TruthfulQA**.
* **Empirical Findings:** Quantified accuracy vs. token/latency trade-offs (`+32.1%` Agentic RAG, `+28.5%` Tree-of-Thought, `2.4x` GAAPO token efficiency), validated via a `1.00` F1 taxonomy classifier and Bonferroni-corrected Welch's *t*-tests (`p < 0.001`).

---

## 📦 Archived Domain Prototypes *(Consolidated into Haulitz)*

Earlier single-target logistics prototypes that evolved into the unified `Haulitz` platform:
* **[Redline-Gateway](https://github.com/AllenFletcherAI/Redline-Gateway)** ([Live Demo](https://redline-gateway.onrender.com)) · **[S-Group-Gateway](https://github.com/AllenFletcherAI/S-Group-gateway)** · **[Kroop-Gateway](https://github.com/AllenFletcherAI/Kroop-Gateway)** · **[Michl-Gateway](https://github.com/AllenFletcherAI/Michl-Gateway)** · **[Oceanwide-Gateway](https://github.com/AllenFletcherAI/Oceanwide-Gateway)**

---

## ⚙️ Core Technical Stack

```text
 ┌────────────────────────────────────────────────────────────────────────────────────────┐
 │                               CORE TECHNICAL STACK                                     │
 ├─────────────────────────┬──────────────────────────────────────────────────────────────┤
 │ AI & Agent Protocols    │ Model Context Protocol (MCP) · Tool Calling · Local LLMs     │
 │ Backend & APIs          │ Python 3.11 · FastAPI · Pydantic v2 · WebSockets · REST APIs │
 │ Frontend & Edge         │ TypeScript · JavaScript (ES6+) · Cloudflare Workers · React  │
 │ Integration & Client    │ C# / .NET 8 · Go · Parameterized T-SQL · JSON Schema         │
 │ Data & Persistence      │ Microsoft SQL Server · PostgreSQL · SQLite (WAL) · Redis     │
 │ Infrastructure          │ Docker · GitHub Actions · Render · Linux Containers · Git    │
 └─────────────────────────┴──────────────────────────────────────────────────────────────┘
```

---

## 🏛️ Academic Background & Availability

* **Academic Degree:** 5-Year Integrated Master of Technology (M.Tech) in Computer Science & Engineering (Specialization: Artificial Intelligence & Machine Learning), Vellore Institute of Technology (VIT Bhopal) — Anabin **H+** / Consecutive Master equivalence (**EU Blue Card § 18g STEM** eligible).
* **Availability:** Available immediately across India for on-site (Mumbai, Bangalore, Pune), hybrid, or remote **Forward Deployed Engineer (FDE)** and **AI Solutions Engineer** roles.
