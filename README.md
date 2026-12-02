# ATLAS: An Agentic Mobile Decision Platform for Autonomous Land Acquisition and Underwriting

[![Document](https://img.shields.io/badge/Document-Project%20Report%20(PDF)-blue)](./Final%20year%20project%20report!.pdf)
[![Status](https://img.shields.io/badge/Status-Proposed%20Design%20%26%20Analysis-informational)](#nature-of-the-report)

> **Project Report** — Department of Computer Science and Engineering, **Sri Ram Swaroop Memorial University**, Barabanki, Uttar Pradesh, India

---

## 📋 Academic & Submission Details

| Field | Details |
| :--- | :--- |
| **Project / Product Name** | **ATLAS: An Agentic Mobile Decision Platform for Autonomous Land Acquisition and Underwriting** |
| **Report Type** | B.Tech Project Report ([`Final year project report!.pdf`](./Final%20year%20project%20report!.pdf)) |
| **University** | Sri Ram Swaroop Memorial University, Barabanki, Uttar Pradesh, India |
| **Department** | Department of Computer Science and Engineering |
| **Course** | B.Tech Computer Science and Engineering |
| **Submitted By** | **Rajneesh Verma** (Roll Number: `202310101110106`)<br>**Ashutosh Pandey** (Roll Number: `202310101110069`) |
| **Submitted To** | **Dr. Yusuf Parvej** |

---

## 📖 Abstract

Land acquisition is a high-value, high-risk activity in which decisions depend on information scattered across revenue records, legal documents, maps, and market sources, typically verified by hand. This project presents the design of **ATLAS** (*An Agentic Mobile Decision Platform for Autonomous Land Acquisition and Underwriting*).

ATLAS combines a mobile-first application with a multi-agent architecture in which an orchestrator coordinates specialized agents for **discovery**, **document verification**, **underwriting**, **risk assessment**, and **reporting**:
- **Language Models (LLMs)** are used for document understanding, task planning, and natural-language explanation.
- **Deterministic Engines** perform geospatial analysis, valuation, and financial modeling so that numerical outputs remain reproducible.
- **Human-in-the-Loop (HITL) Controls** ensure that approval of any commitment remains with accountable humans.

**Keywords:** `agentic AI` · `multi-agent systems` · `land acquisition` · `underwriting` · `geospatial information systems` · `decision-support systems` · `mobile computing` · `risk assessment`

---

## ⚠️ Nature of the Report

ATLAS is a **proposed system design and analytical specification**. The report does not claim a completed or deployed implementation and presents no empirical or experimental results. Numerical values—such as risk factor weights, policy cut-offs, and valuation examples—are explicitly defined as configurable defaults or hypothetical illustrations for demonstration and future validation.

---

## 🎯 Problem Statement & Objectives

### Challenges Addressed
1. **Fragmented Information:** Ownership records, maps, valuation references, legal documents, and market data reside in disconnected formats and offices.
2. **Manual & Repetitive Verification:** Analysts manually re-key scanned records and cross-check survey numbers, names, and areas.
3. **Inconsistent Assessment:** Valuation and risk scoring vary across analysts without standardized assumptions.
4. **Weak Decision Traceability:** Decisions lack an evidence-linked, auditable record of supporting facts and approvers.
5. **Limited Field Support:** Site scouts and managers lack unified mobile workflows connecting field capture to executive approval.

### Core Objectives
- Study existing land-acquisition and underwriting practices and identify automation gaps (`G1`–`G7`).
- Define a bounded-autonomy multi-agent architecture coordinated via a shared state (*blackboard* pattern).
- Design a role-based mobile decision platform for field capture, review, and executive approval.
- Integrate deterministic geospatial, valuation, financial feasibility, and weighted risk-scoring engines with hard-stop rules.
- Establish layered security, privacy-by-design (DPDP Act, 2023), and an objective validation plan.

---

## ✨ Core Features

| Feature | Description |
| :--- | :--- |
| **Opportunity Management** | End-to-end lifecycle tracking (`Discovered` → `Screened` → `Under verification` → `Underwritten` → `Under review` → `Approved` → `In negotiation` → `Closed`). |
| **Autonomous Discovery & Screening** | Multi-channel lead ingestion, geodesic/survey duplicate detection, and configurable pass/fail/needs-info screening rules. |
| **Document Intelligence** | OCR + layout-aware extraction from sale deeds, *khatauni*/*khasra* extracts, mutation entries, encumbrance certificates, and tax receipts, with cross-document mismatch flagging. |
| **Geospatial Analysis** | CRS normalization (`EPSG:4326` storage; projected CRS such as UTM Zone 44N `EPSG:32644` for area/length), hazard/zoning overlays, proximity buffers, and shape metrics. |
| **Valuation & Financial Feasibility** | Multi-method valuation range (Sales Comparison / Hedonic, Residual Land Value, and ML models) alongside DCF metrics (**NPV**, **IRR**, equity multiple, payback period) and what-if sensitivity analysis. |
| **Risk Scoring & Hard-Stop Rules** | Weighted 0–100 multi-factor risk scoring combined with independent hard-stop escalation rules (e.g., broken chain of title, protected-area overlap). |
| **Human-in-the-Loop Approval** | Confidence-based escalation, mandatory rationale for overrides, and explicit named human approval for commitments. |
| **Immutable Audit Trail** | Append-only, hash-chained log of agent steps, tool calls, evidence references, and human decisions. |

---

## 🤖 Agentic AI Architecture

ATLAS separates reasoning from numerical computation and operates at **Level 3 (Supervised Autonomy)** for analysis and **Level 2 (Conditional)** for resource-committing actions (Level 4 full autonomy is deliberately excluded).

### Specialized Agents (Blackboard Orchestration)
Agents do not communicate directly via free-form chat; they read and write structured state managed by the **Orchestrator** along a Directed Acyclic Graph (DAG) task pipeline:

1. **Orchestrator:** Plans the task DAG, dispatches idempotent tasks, enforces step/retry limits, evaluates hard-stop rules, and triggers human escalation.
2. **Discovery Agent:** Ingests leads/listings, detects probable duplicates, and applies organizational screening criteria.
3. **Verification Agent:** Performs OCR, structured field extraction, and cross-document consistency checks; flags discrepancies without declaring title clear.
4. **Underwriting Agent:** Invokes geospatial, valuation, and financial engines using approved assumption sets.
5. **Risk Agent:** Aggregates factor scores (Legal/Title `0.25`, Financial `0.20`, Regulatory/Zoning `0.15`, Location/Market `0.15`, Environmental `0.15`, Data Quality `0.10` — configurable defaults) and evaluates hard-stop rules.
6. **Report Agent:** Composes evidence-linked assessment reports strictly from verified run state (no fabricated facts or numbers).

---

## 📱 Mobile Decision Platform

Designed mobile-first for field scouts and mobile approvers with encrypted local storage for offline capture:

- **User Roles (RBAC + ABAC):** `Land Analyst`, `Acquisition Manager`, `Legal Reviewer`, and `Administrator`.
- **Key Screens:** Login & Biometric Unlock, Pipeline Dashboard, Opportunity List, Interactive Map View, Opportunity Detail, Risk & Valuation Report, Agent Activity Timeline, Decision Screen (with required rationale), and Alerts.
- **Decision-Support Tools:** Risk breakdown, low–high valuation ranges, interactive what-if assumption sliders, side-by-side parcel comparison, and one-tap evidence inspection.

---

## 🛠️ Proposed Technology Stack

| Layer | Proposed Technology | Alternatives Noted |
| :--- | :--- | :--- |
| **Mobile Client** | Flutter (Dart) + MapLibre (OSM tiles) | React Native, Native apps |
| **API & Backend Services** | Python with FastAPI (REST + WebSocket + OpenAPI) | Node.js, Java Spring |
| **Task Queue & Cache** | Celery workers + Redis | Cloud queue services, Memcached |
| **Database & Spatial** | PostgreSQL with PostGIS + `pgvector` | Managed cloud equivalents, dedicated vector DBs |
| **Document Storage & OCR** | S3-compatible object storage + Tesseract OCR | Cloud OCR services |
| **AI & ML** | Internal LLM Gateway + `scikit-learn`, XGBoost | Self-hosted open models, LightGBM |
| **Deployment & Observability** | Docker, CI/CD, OpenTelemetry, Prometheus, Grafana | Kubernetes, cloud monitoring suites |

---

## 🔒 Security, Privacy & Regulatory Context

- **Authentication & Access:** OAuth 2.0 + OpenID Connect, MFA for approvers/administrators, short-lived JWTs, server-side RBAC/ABAC, and device integrity checks.
- **Data Classification & Encryption:** TLS 1.2+ in transit, strong encryption at rest (with field-level encryption for restricted PII/title records), malware scanning on uploads, and India-region cloud residency.
- **AI Security Mitigations:** Prompt-injection isolation (documents treated strictly as data), tool allow-lists, JSON schema output validation, and PII redaction before external LLM gateway calls.
- **Indicative Indian Legal & Regulatory Framework:**
  - *Digital Personal Data Protection Act, 2023 (DPDP)*
  - *Registration Act, 1908* & *Transfer of Property Act, 1882*
  - *Indian Stamp Act, 1899* & state stamp laws
  - *Real Estate (Regulation and Development) Act, 2016 (RERA)*
  - *RFCTLARR Act, 2013* & *Environment (Protection) Act, 1986*
  - *Information Technology Act, 2000*

---

## 🧪 Testing, Validation Plan & Expected Outcomes

The report defines a four-stage validation methodology (planned, not yet executed):
1. **Offline Back-Testing:** Evaluating valuation (MAPE, interval coverage) and risk rank agreement against historical anonymized cases.
2. **Expert Review:** Domain panel (valuers, legal reviewers, managers) scoring generated reports via structured rubrics.
3. **Shadow Mode:** Parallel execution alongside existing processes without influencing live decisions.
4. **Limited Pilot:** Controlled field trial comparing analyst time, discrepancy detection, consistency, and traceability (`H1`–`H5`).

---

## 📚 Report Structure

- **Chapter 1:** Introduction
- **Chapter 2:** Literature Review and Existing System
- **Chapter 3:** Proposed System: ATLAS
- **Chapter 4:** Agentic AI Architecture
- **Chapter 5:** Mobile Decision Platform
- **Chapter 6:** Autonomous Land Acquisition
- **Chapter 7:** Land Underwriting and Risk Assessment
- **Chapter 8:** System Architecture and Design
- **Chapter 9:** Technology Stack and Implementation
- **Chapter 10:** Security, Privacy and Compliance
- **Chapter 11:** Testing and Validation
- **Chapter 12:** Results and Discussion
- **Chapter 13:** Future Scope
- **Chapter 14:** Conclusion
- **Appendices A–C:** Sample Assessment Report JSON, Tool Contract & Policy Configuration, Glossary of Terms

---

## 📄 Full Report

Read the complete project report here: **[`Final year project report!.pdf`](./Final%20year%20project%20report!.pdf)**
