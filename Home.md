---
title: MIMIC-FHIR Analytics Platform
description: Documentation hub for the MIMIC-FHIR medallion architecture pipeline.
tags: []
created: "2026-02-24"
---

# MIMIC-FHIR Analytics Platform

A medallion-architecture data pipeline that transforms MIMIC-IV FHIR NDJSON data into analysis-ready tables using DuckDB.

```
Raw NDJSON (15 GB) → Bronze (DuckDB) → Silver (flat vitals) → Gold (SQLMesh) → Notebooks / BI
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

## Articles

Research and design explorations surrounding the data and modeling strategy.

- [[Temporal-Landscape-Article]] — Comprehensive EDA of MIMIC-IV ED vital signs: completeness, systematic missingness, 5-vs-6 vital analysis, modeling recommendations (17 figures)
- [[LSTM-Tensor-Design]] — Tensor shapes and ELT schema for IPW/Doubly Robust causal modeling on vital sign sequences

---

## Quick Start

```bash
docker compose run ingest                     # Bronze ingestion + validation
docker compose run transform_vitals_eda       # Silver + Gold pipeline
```

## Repository

```
adapters/mimic/        Source-specific NDJSON ingestion
pipeline/              Validation + silver SQL transformations
models/                SQLMesh gold layer (intermediate + marts)
specs/                 FHIR ViewDefinition specs
notebooks/             EDA and analysis notebooks
wiki/                  This documentation (git submodule)
```
