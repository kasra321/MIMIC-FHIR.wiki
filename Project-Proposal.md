---
title: Project Proposal
description: SIADS 699 capstone proposal — standardized FHIR pipeline with synthetic-to-real anomaly detection.
tags: [report]
created: "2026-02-24"
---

# Project Proposal

Reference summary of the SIADS 699 capstone proposal submitted 2026-02-24. For the full submission document see `local/Project Proposal - Submission.md`.

**Team Emergency**: Kasra Afzali, Martin Ho

---

## Problem Statement

Clinical data in emergency departments is messy, heterogeneous, and locked inside proprietary EHR formats. This makes reproducible research difficult and cross-institution studies nearly impossible. Ad-hoc extraction scripts are fragile, non-portable, and tightly coupled to source schemas.

**Primary question**: Can a standardized FHIR-based pipeline demonstrably improve the efficiency, consistency, and reproducibility of clinical data science workflows compared to ad-hoc approaches?

**Secondary question**: Can a model trained on synthetic (Synthea) vital signs detect contextually implausible values in real-world (MIMIC-IV) data — outperforming heuristic range filters?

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

### Secondary: Synthetic-to-Real Anomaly Detection

Train on Synthea vital signs (physiologically grounded, error-free) → apply to MIMIC-IV → flag contextually implausible values conditioned on patient profile. Unlike arbitrary range filters or statistical models trained on biased clinical data, synthetic priors provide a clean baseline unaffected by systematic errors (wrong units, duplicates, input errors) and population bias inherent in ED data.

**Fallback**: If the model underperforms, deliver a comparative analysis of detection approaches (heuristic vs. statistical vs. synthetic-trained) with discussion of why synthetic priors do or do not help.

---

## Team Roles

- **Kasra Afzali — Pipeline Architect & Data Engineer**: End-to-end pipeline (Bronze/Silver/Gold), Docker, DuckDB, FHIR adapter pattern, validation framework, infrastructure docs, repository management.
- **Martin Ho — Analytics Lead & Model Developer**: Gold-layer SQLMesh models, feature engineering, anomaly detection model, EDA, statistical analysis, testing, report visualizations.

---

## Key Ethical Considerations

- **Bias mitigation via synthetic-first training**: Synthea distributions are parameterized by physiology, not measurement artifacts — avoiding encoding sensor bias (e.g., pulse oximeter inaccuracy on darker skin tones) into learned priors.
- **Privacy by architecture**: Raw data stays in local DuckDB, never committed to version control. Public materials use demo subset, aggregates, or synthetic examples only.
- **Scoped as data quality tool**: Anomaly detection is framed as research demonstration, not clinical decision support.

---

## Related Pages

- [[Implementation-Guide]] — Pipeline architecture and operational procedures
- [[Temporal-Landscape-Article]] — EDA of MIMIC-IV ED vital signs (dry-run study)
- [[Final-Report]] — Academic report structure
