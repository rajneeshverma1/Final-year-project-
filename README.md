# ATLAS: An Agentic Mobile Decision Platform for Autonomous Land Acquisition and Underwriting

Project Report for B.Tech Computer Science and Engineering.

## Academic Details

- University: Sri Ram Swaroop Memorial University, Barabanki, Uttar Pradesh, India
- Department: Department of Computer Science and Engineering
- Course: B.Tech Computer Science and Engineering
- Project Report: Final year project report!.pdf
- Product Name: ATLAS
- Submitted By:
  - Rajneesh Verma (Roll Number: 202310101110106)
  - Ashutosh Pandey (Roll Number: 202310101110069)
- Submitted To: Dr. Yusuf Parvej

## Overview

ATLAS is a proposed mobile-first decision-support platform for land acquisition and underwriting. It uses a multi-agent architecture where an orchestrator coordinates specialized agents for discovery, document verification, underwriting, risk assessment, and reporting.

Language models handle document understanding, task planning, and explanation, while geospatial analysis, valuation, and financial modeling run on deterministic engines. Human-in-the-loop controls ensure final decisions stay with accountable reviewers.

Note: This report presents a proposed design and analysis, not a completed implementation or experimental results.

## Core Components

- Discovery and Screening: Collects land leads, detects duplicates, and applies screening rules.
- Document Verification: Uses OCR and structured extraction to cross-check sale deeds, revenue records, mutation entries, and encumbrance certificates.
- Geospatial Analysis: Normalizes parcel boundaries (WGS 84 / UTM) and checks zoning, access, proximity, and hazard overlaps.
- Valuation and Feasibility: Combines sales comparison, residual land value, and ML estimates with NPV/IRR cash-flow analysis.
- Risk Scoring: Computes a weighted risk score with hard-stop escalation rules.
- Mobile Decision App: Role-based workflows (Land Analyst, Acquisition Manager, Legal Reviewer, Administrator) for field capture and approvals.

## Proposed Tech Stack

- Mobile: Flutter (Dart), MapLibre
- Backend: Python, FastAPI, Celery, Redis
- Database: PostgreSQL with PostGIS, pgvector, S3-compatible object storage
- AI and ML: OCR (Tesseract), internal LLM gateway, scikit-learn, XGBoost
- Security and Compliance: OAuth 2.0 / OIDC, JWT, RBAC, TLS, DPDP Act 2023 alignment

## Report File

The full project report is available in `Final year project report!.pdf` in this repository.
