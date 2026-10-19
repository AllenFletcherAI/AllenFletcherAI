<div align="center">

# Allen Fletcher

**ML Systems Engineer | Document Intelligence & Logistics Data Pipelines**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/allen-fletcher)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/AllenFletcherAI)
[![Email](https://img.shields.io/badge/Direct-allensimeonfletcher%40gmail.com-blue?style=flat&logo=gmail&logoColor=white)](mailto:allensimeonfletcher@gmail.com)
[![Status: Anabin H+](https://img.shields.io/badge/Academic%20Parity-Anabin%20H%2B%20%7C%20Consecutive%20Master-success?style=flat)]()
[![Location Target: Germany](https://img.shields.io/badge/Target%20Location-Germany%20%7C%20Relocating-blue?style=flat)]()

</div>

---

## ⚡ Focus & Engineering Approach

ML Systems Engineer building document intelligence and data-integration systems for logistics and supply chain workflows. I design systems that combine model-based document extraction with deterministic validation rules to stage verified, ERP-ready records.

* **Core Focus:** Multimodal document extraction, deterministic business rule validation (ISO container checksums, mass conservation, Incoterms), and decoupled database staging.
* **Architecture Pattern:** Decoupling stochastic model outputs from enterprise databases through an explicit verification barrier—preventing hallucinations from reaching operational systems.
* **Core Stack:** Python 3.11, FastAPI, Pydantic v2, Microsoft SQL Server (T-SQL Staging), C# / .NET 8 client integrations, and Docker.
* **Mobility & Location:** Relocating to Germany. Holds an Anabin-verified 5-year Integrated Master's / M.Tech in Computer Science & AI (H+ / Master equivalence), eligible for the EU Blue Card (§ 18g AufenthG) route.

---

## 🛠️ Featured Systems & Reference Architectures

A series of deployed reference systems demonstrating a repeatable pattern: extracting messy transport documents, validating domain-specific business rules, and safely staging structured data for enterprise systems.

### 🚢 1. [Redline-Gateway // Shipping Document Ingestion & Customs Validation](https://github.com/AllenFletcherAI/Redline-Gateway)

> **Status:** Deployed portfolio system demonstrating document extraction, deterministic reconciliation, and ERP-safe staging for freight workflows.  
> **Live Interactive Demo:** [https://redline-gateway.onrender.com](https://redline-gateway.onrender.com)  
> **Workflow Model:** International ocean/air freight operations modeled on European forwarder workflows (Red Line Spedition / mw1group).

* **Deterministic Rule Engine:** Validates ISO 6346 Modulo-11 container check digits to catch gate-in rejections, verifies gross vs. net weight consistency under § 412 HGB, and checks Incoterms 2020 syntax.
* **3-Way Dossier Cross-Audit:** Reconciles discrepancies across the freight triad (Ocean Bill of Lading, Commercial Invoice, and Packing List) and flags potential demurrage liability (€150–€350/day per container).
* **Decoupled MS-SQL Staging:** Emits parameterized T-SQL statements into isolated staging tables (`[dbo].[myscm_Staging_Shipments]`), protecting production ERP schemas from direct unvalidated writes.
* **Audit Trail & Integrity:** Implements SHA-256 cryptographic hashing on all processed payloads to maintain an immutable record-keeping trail aligned with GoBD principles (§§ 146, 147 AO).
* **Integration Client:** Includes an asynchronous C# / .NET 8 client (`RedLineGatewayClient.cs`) with typed responses.

---

### 📦 2. [S-Group Gateway // Seaport Ingestion & Fleet Telematics Gateway](https://github.com/AllenFletcherAI/S-Group-Gateway)

> **Status:** Reference architecture for port-to-inland corridor operations (Hamburg Seaport Hub).  
> **Focus:** Multi-modal freight document intake, BALM § 34 StVZO axle-load validation, and German customs pre-clearance.

* **Feeder Fleet Dispatch & Capacity Engine:** Deterministically enforces legal German road transport limits (34 Europallet / 40-tonne limits) before scheduling dispatch.
* **Corridor Telematics & Privacy:** Manages sovereign transit waypoints along the A7/A5 German logistics artery with automated GDPR-compliant telematics retention routines.
* **Customs Pre-Clearance:** Generates validated electronic summaries ready for German ATLAS 9.1 processing.

---

### 📑 3. Additional Domain Gateways

* **[Kroop-Gateway](https://github.com/AllenFletcherAI/Kroop-Gateway):** Air & road freight intake pipeline verifying IATA AWB air waybill check digits, CMR consignment notes, and automated tariff code (HS/TARIC) validation.
* **[Michl-Gateway](https://github.com/AllenFletcherAI/Michl-Gateway):** Cross-border overland transport document validator with dual-currency handling and consignment weight discrepancy detection.
* **[Oceanwide-Gateway](https://github.com/AllenFletcherAI/Oceanwide-Gateway):** Intermodal container gateway managing EDI-to-JSON translation, container seal integrity verification, and terminal gate-in audits.

---

## 🌐 Logistics Domain Knowledge

```text
 ┌────────────────────────────────────────────────────────────────────────────────────────┐
 │                      FREIGHT & CUSTOMS DOMAIN COMPETENCIES                             │
 ├─────────────────────────┬──────────────────────────────────────────────────────────────┤
 │ Freight Modalities      │ Ocean (FCL/LCL, Master/House B/L) · Air (IATA AWB) · Road CMR│
 │ Customs & Regulation    │ German ATLAS 9.1 IT procedures · HS / TARIC tariff codes     │
 │ Trade & Legal Rules     │ ICC Incoterms 2020 (CIF, FOB, DAP, DDP) · ADSp 2017 · § 412  │
 │ Compliance Concepts     │ GoBD-aligned immutable SHA-256 ledgers · GDPR data retention │
 │ Target Integration      │ MS-SQL Server Staging · SAP TM / ERP API staging patterns    │
 └─────────────────────────┴──────────────────────────────────────────────────────────────┘
```

---

## ⚙️ Core Technical Stack

```text
 ┌────────────────────────────────────────────────────────────────────────────────────────┐
 │                               CORE TECHNICAL STACK                                     │
 ├─────────────────────────┬──────────────────────────────────────────────────────────────┤
 │ Backend & APIs          │ Python 3.11 · FastAPI · Pydantic v2 · Uvicorn · REST APIs   │
 │ Document & Vision AI    │ Google Gemini Vision API · PyPDF · Pillow · Structured OCR   │
 │ Integration & Client    │ C# / .NET 8 · HTTP Client Libraries · JSON Schema Validation │
 │ Data & Persistence      │ Microsoft SQL Server (T-SQL Staging) · PostgreSQL · SQLite   │
 │ Infrastructure          │ Docker · Render (Frankfurt EU-Central) · Linux containers    │
 └─────────────────────────┴──────────────────────────────────────────────────────────────┘
```

---

## 🏛️ Academic Background & Work Authorization

* **Academic Degree:** 5-Year Integrated Master of Technology (M.Tech) in Computer Science & Engineering (Specialization: Artificial Intelligence & Machine Learning).
* **Anabin Status:** Institution recognized as **H+**; degree evaluated as equivalent to a German university Master's degree.
* **Relocation & Visa:** Relocating to Germany. Eligible for the **EU Blue Card (§ 18g AufenthG)** under the STEM / IT specialist shortage category.
