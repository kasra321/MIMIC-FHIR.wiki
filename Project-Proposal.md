---
title: Project Proposal
description: SIADS 699 capstone proposal — standardized FHIR pipeline with healthcare utilization analysis comparing real and synthetic patient histories.
tags: [report]
created: "2026-02-24"
---

# Project Proposal

Reference summary of the SIADS 699 capstone proposal submitted 2026-02-24. For the full submission document see `local/Project Proposal - Submission.md`.

**Team Emergency**: Kasra Afzali, Martin Ho

---

## Inspiration

Healthcare systems generate vast amounts of clinical data through electronic health records, yet transforming this data into actionable insight remains a persistent challenge — largely because real patient data is scarce, siloed, and privacy-constrained, while synthetic alternatives like Synthea lack rigorous validation against real-world patterns. This project bridges that gap by building a unified analytical pipeline over MIMIC-IV (real ICU/ED data) and Synthea (synthetic patient histories), harmonized through the FHIR standard into a common medallion architecture. Our goal is to construct complete healthcare utilization histories for every patient — their prior visits, diagnoses, and care trajectory leading up to any given encounter — and use this to answer two intertwined questions: can we identify meaningful utilization patterns (like frequent ED use or escalating comorbidity burden) that inform risk stratification and resource allocation, and does Synthea faithfully reproduce these patterns well enough to serve as a credible stand-in for real data in research and education? By comparing longitudinal utilization profiles across real and synthetic populations, we aim to both validate synthetic data generation and demonstrate a reproducible, open-source approach to health services research using modern data engineering practices.

## Problem Statement

Clinical data in emergency departments is messy, heterogeneous, and locked inside proprietary EHR formats. This makes reproducible research difficult and cross-institution studies nearly impossible. Ad-hoc extraction scripts are fragile, non-portable, and tightly coupled to source schemas.

**Primary question**: Can a standardized FHIR-based pipeline demonstrably improve the efficiency, consistency, and reproducibility of clinical data science workflows compared to ad-hoc approaches?

**Secondary question**: Do synthetic patient histories (Synthea) faithfully reproduce the longitudinal healthcare utilization patterns observed in real-world data (MIMIC-IV) — and can we identify meaningful utilization profiles (e.g., frequent ED use, escalating comorbidity burden) that inform risk stratification?

---

## Datasets

| Dataset | Access | Role |
|---------|--------|------|
| [MIMIC-IV on FHIR](https://physionet.org/content/mimic-iv-fhir/2.1/) | Credentialed (PhysioNet DUA v1.5.0) | Real-world ED data (~19.5M resources, ~15 GB) |
| [MIMIC-IV Demo on FHIR](https://physionet.org/content/mimic-iv-fhir-demo/2.1.0/) | Open access | 100-patient subset for development and reproducible demos |
| [Synthea](https://synthea.mitre.org/) | Open (Apache 2.0) | Synthetic FHIR data with physiologically grounded distributions |

---

## MVP

### Primary: Standardized FHIR Pipeline

A reproducible, containerized medallion-architecture pipeline (Bronze → Silver → Gold) with an adapter pattern that runs identically on MIMIC-IV and Synthea. DuckDB acts as a local data lake — load raw data once, then iterate on transformations with speed, flexibility, and security.

**Tech stack**: FHIR (interoperable schema contract), DuckDB (local columnar engine / data lake), SQLMesh (declarative orchestrator with testing, layering, and dashboard).

**Evaluation**: Execution time, query accuracy against hand-verified samples, feature comparison matrix vs. ad-hoc approaches, and demonstration of source portability (identical outputs from MIMIC and Synthea).

### Secondary: Healthcare Utilization Analysis

Construct complete patient-lifetime utilization histories — prior visits by type, comorbidity burden, care trajectory — for every encounter in both MIMIC-IV and Synthea. Compare longitudinal utilization profiles across real and synthetic populations to (a) identify clinically meaningful patterns (frequent ED use, escalating acuity) and (b) validate whether Synthea produces realistic utilization trajectories suitable for research and education.

**Evaluation**: Distributional comparison of utilization features (visit frequency, comorbidity burden, encounter type mix) across datasets, cohort segmentation analysis, and assessment of Synthea's fidelity to real-world utilization patterns.

---

## Team Roles

- **Kasra Afzali — Pipeline Architect & Data Engineer**: End-to-end pipeline (Bronze/Silver/Gold), Docker, DuckDB, FHIR adapter pattern, validation framework, infrastructure docs, repository management.
- **Martin Ho — Analytics Lead & Model Developer**: Gold-layer SQLMesh models, feature engineering, anomaly detection model, EDA, statistical analysis, testing, report visualizations.

---

## Key Ethical Considerations

- **Bias awareness**: Synthea populations are parameterized, not sampled — utilization comparisons must account for differences in population composition rather than assuming distributional gaps indicate model failure.
- **Privacy by architecture**: Raw data stays in local DuckDB, never committed to version control. Public materials use demo subset, aggregates, or synthetic examples only.
- **Scoped as research**: Utilization analysis is framed as a methodological demonstration, not clinical decision support.

---

## Related Pages

- [[Implementation-Guide]] — Pipeline architecture and operational procedures
- [[Temporal-Landscape-Article]] — EDA of MIMIC-IV ED vital signs (dry-run study)
- [[Final-Report]] — Academic report structure
