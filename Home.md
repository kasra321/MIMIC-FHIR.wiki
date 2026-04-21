<!--
title: MIMIC-FHIR Analytics Platform
description: Documentation hub for the MIMIC-FHIR medallion architecture pipeline.
tags: []
created: "2026-02-24"
-->

# MIMIC-FHIR Modern Data Stack

A source-agnostic medallion architecture that transforms clinical FHIR data into analysis-ready tables using DuckDB and SQLMesh. Supports MIMIC-IV and Synthea out of the box, focused on **healthcare utilization** comparison across real and synthetic datasets.

```
FHIR sources → Bronze (DuckDB) → Silver (relational) → Gold (SQLMesh) → Notebooks / BI
```

---

## Architecture

Our architecture is centered on a FHIR contract to ensure operational consistency. The overarching data flow follows the Medallion Architecture through DuckDB and SQLMesh. The modular design features clealy bounded layers to facilitate easy debugging and rapid adjustments without disruption in other aspects of the pipeline.

<div style="text-align: center;">
  <img src="assets/architecture-background.png" width="50%">
</div>

- [[Implementation-Guide]] — Complete technical reference: medallion design, FHIR contracts, DuckDB local-first approach, SQLMesh orchestration, Docker setup, and development workflows
- [[Architecture-Diagrams|mermaid/diagrams]] — C4-style container and component diagrams for the full pipeline

---

## Data Profiling & Harmonization

- [[Data-Profiling-Harmonization]] — Cross-dataset feature comparison (MIMIC-IV vs Synthea), 4-tier harmonization strategy, feature matrix, key findings on age de-identification and terminology mismatches

---

## Healthcare Utilization

- [[Healthcare-Utilization-Analysis]] — Analytical dashboard comparing MIMIC-IV and Synthea utilization patterns via the REST API and reusable analytics module (zero SQL, zero pipeline coupling)

---

## Use Case: Patient Similarity

- [[Patient-Similarity]] - Demonstrates the effectiveness of pipeline through a patient similarity system utilizing RAGs-based retrieval methods on a vectorstore

---

## Appendix

- [[PubMed-Redundancy-Analysis]] — Landscape analysis of 1,785 MIMIC-IV publications quantifying redundant data engineering via semantic clustering, supporting the case for a shared gold layer

---

## Quick Start

```bash
# Pipeline
docker compose run ingest                     # Bronze: load all FHIR sources + validate
docker compose run ingest_synthea             # Generate and load Synthea patients
docker compose run transform_vitals_eda       # Silver flattening + Gold SQLMesh models
docker compose run recommendation_pipe        # Build recommend tables
```

## Repository

```
pipeline/              Bronze loader, validation, silver SQL transformations
models/                SQLMesh gold layer (utilization + recommend models)
src/                   Analytics and similarity modules
synthea/               Synthea patient generation script
adapters/synthea/      Synthea data ingestion
notebooks/             Dashboard, profiling, and PubMed analysis
wiki/                  This documentation (git submodule)

Dockerfile             Container specifications for building project
docker-compose.yml     Entrypoint for project
pyproject.toml         Python project setup
requirements.txt       Vanilla python environment setup
run_pipeline.sh        Combination of bash scripts for automated deployment
```
