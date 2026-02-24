---
title: Final Report
description: Living project documentation — report outline, introduction, and architecture sections.
tags: [report]
created: "2026-02-12"
---

# Final Report

Dynamically updated project documentation. This page consolidates the academic report structure, introduction, and architecture sections. Updated as the project evolves.

---

## Report Structure

1. **Introduction** — below
2. **Background / Literature Review** — Prior work, gaps, concepts
3. **Data and Context** — Sources, ethics, data quality (see [[Temporal-Landscape-Article]] for EDA)
4. **Methods / Methodology** — Study design, pipeline architecture (see [[Implementation-Guide]])
5. **Results** — Findings (see [[Temporal-Landscape-Article]])
6. **Discussion** — Interpretation, implications, limitations
7. **Conclusion and Future Work** — Contributions, next steps

---

## 1. Introduction

### 1.1. The Interoperability Problem in Clinical Data Science

The digital transformation of healthcare has rendered modern Electronic Health Records (EHR) into vast repositories of high-resolution clinical data [1]. Yet this data remains fragmented across proprietary formats, making reproducible research difficult and cross-institution studies nearly impossible. Ad-hoc extraction scripts are fragile, non-portable, and tightly coupled to source schemas — creating a bottleneck where data engineering consumes the majority of research effort before any analysis can begin.

### 1.2. FHIR as a Standardization Layer

FHIR (Fast Healthcare Interoperability Resources) has emerged as the dominant standard for healthcare data exchange. By adopting FHIR as the schema contract for a data pipeline, source-specific complexity is isolated in an adapter layer while downstream transformations and analyses remain source-agnostic. This project demonstrates this approach using two FHIR-formatted datasets: MIMIC-IV (real-world ED data from 400,000+ encounters [3, 4]) and Synthea (synthetic data with physiologically grounded distributions).

### 1.3. Study Objectives

**Primary objective**: Build and evaluate a standardized, source-agnostic FHIR pipeline using a medallion architecture, measuring its efficiency, consistency, and reproducibility against ad-hoc alternatives. See [[Implementation-Guide]] for the architecture and [[Project-Proposal]] for the full proposal.

**Secondary objective**: Conduct a test study showcasing the pipeline's multi-source capability — training an anomaly detection model on synthetic data and applying it to real-world data to identify contextually implausible vital signs. This approach leverages the fact that synthetic data provides a clean physiological prior, free from the systematic errors and population bias inherent in clinical datasets.

An initial EDA of MIMIC-IV ED vital signs was conducted as a dry run to validate the pipeline architecture. See [[Temporal-Landscape-Article]] for the full analysis.

### 1.4. A Modern Methodological Approach

A key contribution is the curation of a lean yet powerful tech stack: FHIR for interoperable schemas, DuckDB as a local columnar data lake, and SQLMesh for declarative pipeline orchestration. See [[Implementation-Guide]] for the full pipeline architecture.

---

## 4. Architecture Sections

The architecture content (design justification, implementation details, trade-offs) has been consolidated into the [[Implementation-Guide]], which covers:

- Medallion pattern design and rationale
- FHIR as bronze layer contract (adapter pattern)
- DuckDB local-first justification
- SQLMesh declarative orchestration
- Docker containerization
- Naming conventions and memory management
- Operational procedures

---

## References

[1] Rajkomar, A., et al. (2019). Machine Learning in Medicine. *NEJM*, 380(14), 1347-1358.
[2] Choi, E., et al. (2016). Doctor AI. *JMLR*, 56, 301-318.
[3] Johnson, A., et al. (2023). MIMIC-IV (v2.2). *PhysioNet*.
[4] Johnson, A. E. W., et al. (2023). MIMIC-IV-ED. *Scientific Data*.
