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

Forward Deployed & AI Systems Engineer building enterprise agent workflows, document intelligence, and deterministic data integration pipelines. I specialize in bridging non-deterministic AI models (LLMs, vision extraction, agentic tool-calling) with mission-critical enterprise runtimes (ERP, TMS, SQL Server).

* **Core Focus:** Agentic workflow automation, multimodal document extraction, deterministic rule validation (ISO checksums, mass balance, regulatory standards), and decoupled database staging.
* **Architecture Pattern:** Implementing explicit deterministic verification barriers between stochastic AI models and production databases—preventing hallucinations from corrupting operational systems of record.
* **Core Stack:** Python 3.11, FastAPI, Pydantic v2, Model Context Protocol (MCP), Microsoft SQL Server (T-SQL Staging), PostgreSQL, C# / .NET 8 integrations, and Docker.
* **Role Alignment:** Immediate availability for high-velocity Forward Deployed Engineer (FDE), Solutions Engineer, and AI Systems roles.

---

## 🛠️ Featured Systems & Reference Architectures

A series of deployed reference architectures demonstrating a repeatable production pattern: ingesting unstructured enterprise inputs, executing agentic tool-calling with deterministic validation, and safely staging verified records for downstream systems.

### 🚢 1. [Redline-Gateway // Enterprise Document Ingestion & Customs Validation](https://github.com/AllenFletcherAI/Redline-Gateway)

> **Status:** Deployed production reference architecture demonstrating multimodal intake, deterministic reconciliation, and ERP-safe database staging.  
> **Live Interactive Demo:** [https://redline-gateway.onrender.com](https://redline-gateway.onrender.com)  
> **Workflow Target:** Enterprise supply chain & freight operations modeled on European forwarding standards (Red Line Spedition / mw1group).

* **Deterministic Validation Engine:** Validates ISO 6346 Modulo-11 container check digits to prevent gate-in rejections, verifies gross vs. net weight consistency under § 412 HGB, and strictly enforces Incoterms 2020 syntax.
* **3-Way Dossier Cross-Audit:** Reconciles discrepancies across the freight triad (Ocean Bill of Lading, Commercial Invoice, and Packing List) to flag demurrage risks (€150–€350/day per container).
* **Decoupled MS-SQL Staging:** Emits parameterized T-SQL transactions into isolated staging tables (`[dbo].[myscm_Staging_Shipments]`), protecting production schemas from direct unvalidated writes.
* **Audit Trail & Integrity:** Implements SHA-256 cryptographic hashing across all extracted payloads to maintain an immutable compliance ledger aligned with GoBD principles.
* **Integration Client:** Includes an asynchronous C# / .NET 8 client (`RedLineGatewayClient.cs`) with typed responses.

---

### 📦 2. [S-Group Gateway // Seaport Ingestion & Fleet Telematics Gateway](https://github.com/AllenFletcherAI/S-Group-Gateway)

> **Status:** Reference architecture for high-throughput port-to-inland corridor operations (Hamburg Seaport Hub).  
> **Focus:** Multi-modal freight document intake, BALM § 34 StVZO axle-load validation, and customs pre-clearance.

* **Feeder Fleet Dispatch & Capacity Engine:** Deterministically enforces road transport axle limits (34 Europallet / 40-tonne limits) prior to automated dispatch.
* **Corridor Telematics & Privacy:** Manages transit waypoints along logistics corridors with automated GDPR-compliant telematics retention routines.
* **Customs Pre-Clearance:** Generates validated electronic summaries structured for automated customs clearance processing.

---

### 📑 3. Additional Domain Gateways

* **[Kroop-Gateway](https://github.com/AllenFletcherAI/Kroop-Gateway):** Air & road freight intake pipeline verifying IATA AWB air waybill check digits, CMR consignment notes, and automated tariff code (HS/TARIC) validation.
* **[Michl-Gateway](https://github.com/AllenFletcherAI/Michl-Gateway):** Cross-border transport document validator with dual-currency handling and consignment weight discrepancy detection.
* **[Oceanwide-Gateway](https://github.com/AllenFletcherAI/Oceanwide-Gateway):** Intermodal container gateway managing EDI-to-JSON translation, container seal integrity verification, and terminal gate-in audits.

---

## ⚙️ Core Technical Stack

```text
 ┌────────────────────────────────────────────────────────────────────────────────────────┐
 │                               CORE TECHNICAL STACK                                     │
 ├─────────────────────────┬──────────────────────────────────────────────────────────────┤
 │ AI & Agent Protocols    │ Model Context Protocol (MCP) · Tool Calling · Gemini Vision  │
 │ Backend & APIs          │ Python 3.11 · FastAPI · Pydantic v2 · Uvicorn · REST APIs    │
 │ Document & Vision AI    │ Multimodal LLM Extraction · PyPDF · Structured OCR · JSON    │
 │ Integration & Client    │ C# / .NET 8 · HTTP Client Libraries · JSON Schema Validation │
 │ Data & Persistence      │ Microsoft SQL Server (T-SQL Staging) · PostgreSQL · SQLite   │
 │ Infrastructure          │ Docker · Render (Cloud Deployment) · Linux Containers · Git  │
 └─────────────────────────┴──────────────────────────────────────────────────────────────┘
```

---

## 🏛️ Academic Background & Availability

* **Academic Degree:** 5-Year Integrated Master of Technology (M.Tech) in Computer Science & Engineering (Specialization: Artificial Intelligence & Machine Learning), Vellore Institute of Technology (VIT).
* **Availability:** Available immediately across India for on-site (Mumbai, Bangalore, Pune), hybrid, or remote **Forward Deployed Engineer (FDE)** and **AI Solutions Engineer** roles.
