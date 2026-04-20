---
title: MIMIC-FHIR Analytics Platform
description: Documentation hub for the MIMIC-FHIR medallion architecture pipeline.
tags: []
created: "2026-02-24"
---

# MIMIC-FHIR Analytics Platform

A source-agnostic medallion architecture that transforms clinical FHIR data into analysis-ready tables using DuckDB and SQLMesh. Supports MIMIC-IV and Synthea out of the box, focused on **healthcare utilization** comparison across real and synthetic datasets.

```
FHIR sources → Bronze (DuckDB) → Silver (relational) → Gold (SQLMesh) → API → Notebooks / BI
```

---

## Architecture

- [[Implementation-Guide]] — Complete technical reference: medallion design, FHIR contracts, DuckDB local-first approach, SQLMesh orchestration, Docker setup, and development workflows
- [[Architecture-Diagrams|mermaid/diagrams]] — C4-style container and component diagrams for the full pipeline

---

## Data Profiling & Harmonization

- [[Data-Profiling-Harmonization]] — Cross-dataset feature comparison (MIMIC-IV vs Synthea), 4-tier harmonization strategy, feature matrix, key findings on age de-identification and terminology mismatches

---

## Appendix

- [[PubMed-Redundancy-Analysis]] — Embedding-based clustering of 1,615 MIMIC-IV publications showing 96.9% redundancy in data transformations, supporting the case for a shared gold layer

---

## Quick Start

```bash
# Pipeline
docker compose run ingest                     # Bronze: load all FHIR sources + validate
docker compose run ingest_synthea             # Generate and load Synthea patients
docker compose run transform_vitals_eda       # Silver flattening + Gold SQLMesh models
docker compose run recommendation_pipe        # Build recommend tables

# API
uvicorn api.main:app                          # http://localhost:8000/docs
```

## Repository

```
pipeline/              Bronze loader, validation, silver SQL transformations
models/                SQLMesh gold layer (utilization + recommend models)
api/                   FastAPI read-only API over the gold layer
src/                   Analytics and similarity modules
adapters/synthea/      Synthea data ingestion
notebooks/             Dashboard, profiling, and PubMed analysis
wiki/                  This documentation (git submodule)
```
