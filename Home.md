---
title: MIMIC-FHIR Analytics Platform
description: Documentation hub for the MIMIC-FHIR medallion architecture pipeline.
tags: []
created: "2026-02-24"
---

# MIMIC-FHIR Analytics Platform

A medallion-architecture data pipeline that transforms MIMIC-IV and Synthea FHIR data into analysis-ready tables using DuckDB, focused on **healthcare utilization** comparison across real and synthetic datasets.

```
Raw NDJSON → Bronze (DuckDB) → Silver (patients, encounters, conditions) → Gold (SQLMesh) → Notebooks / BI
```

---

## Implementation Guide

Complete technical reference — architecture design, justification, operational procedures, and decision log.

- [[Implementation-Guide]] — Medallion architecture, FHIR contracts, DuckDB local-first design, SQLMesh orchestration, Docker setup, naming conventions, and development workflows

---

## Report

Living project documentation updated as the project evolves.

- [[Project-Proposal]] — SIADS 699 capstone proposal: standardized FHIR pipeline with synthetic-to-real anomaly detection
- [[Final-Report]] — Academic report structure, introduction, study objectives, and architecture section references
- [[Changelog]] — Version history by development phase (derived from git log)

---

## Data Profiling & Harmonization

- [[Data-Profiling-Harmonization]] — Cross-dataset feature comparison (MIMIC-IV vs Synthea), 4-tier harmonization strategy, feature matrix, key findings on age de-identification and terminology mismatches

## Archive: Vitals EDA

Prior work on encounter-level vital sign analysis, preserved on `archive/vitals-eda` branch.

- [[Temporal-Landscape-Article]] — EDA of MIMIC-IV ED vital signs: completeness, systematic missingness, 5-vs-6 vital analysis
- [[LSTM-Tensor-Design]] — Tensor shapes and ELT schema for IPW/Doubly Robust causal modeling

---

## Quick Start

```bash
docker compose run ingest                     # Bronze ingestion + validation
docker compose run transform_vitals_eda       # Silver + Gold pipeline
```

## Repository

```
pipeline/              Bronze loader, validation, silver SQL transformations
models/                SQLMesh gold layer (utilization models)
adapters/synthea/      Synthea data ingestion
notebooks/             Profiling, harmonization, and analysis notebooks
wiki/                  This documentation (git submodule)
```
