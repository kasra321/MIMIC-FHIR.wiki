---
title: Changelog
description: Version history of the MIMIC-FHIR pipeline derived from git log.
tags: [report]
created: "2026-01-22"
---

# Changelog

All notable changes to the MIMIC-FHIR project, organized by development phase. Derived from `git log --all --oneline`.

See [[Implementation-Guide]] for architecture details, [[Final-Report]] for project documentation.

---

## healthcare-utilization — 2026-03-30

Pivoted project focus from encounter-level vitals EDA to patient-lifetime healthcare utilization comparison. Addresses [#3](https://github.com/kasra321/MIMIC-FHIR/issues/3).

- **Branch cleanup**: Created `archive/vitals-eda` to preserve prior vitals/LSTM work. Created `lean/utilization-pivot` with vitals modules removed (11 files, ~24k lines)
- **Analytics merge**: Merged `origin/analytics` branch — added Synthea ingestion pipeline, silver tables for location/organization/procedure/medication_dispense, and 12 synthea-specific silver tables. Resolved naming conflict (plural wins: `patients`, `encounters`, `conditions`)
- **Data profiling notebook**: Created `notebooks/data_profiling_harmonization.ipynb` — bronze inventory, field completeness by source, encounter class distribution, condition code systems, medication resource comparison
- **4-tier harmonization strategy**: Direct (demographics/LOS) → Value Set Mapping (encounter classes) → Ontological Crosswalk (ICD↔SNOMED via UMLS) → Excluded (medications)
- **MIMIC age fix**: Discovered MIMIC birthDate is shifted ~100yr into the future for de-identification; age must be computed relative to encounter dates, not `CURRENT_DATE`
- **Cleanup**: Removed tracked SQLMesh cache/logs, added `models/.cache/` and `models/logs/` to `.gitignore`
- Created [[Data-Profiling-Harmonization]] wiki page

---

## c4-alignment — 2026-02-27

Aligned codebase with C4 architecture review findings. Closes [#1](https://github.com/kasra321/MIMIC-FHIR/issues/1).

- Replaced adapter pattern (`adapters/mimic/`) with unified smart loader (`ingestion/load_bronze.py`)
  - Auto-detects NDJSON vs Bundle JSON by file extension
  - `--source` CLI argument → `dataset_source` column for provenance tracking
- Co-located validation with ingestion: `pipeline/validate_bronze.py` → `ingestion/validate_bronze.py`
- Renamed Docker services: `ingest` → `fhir-ingestion`, `transform_vitals_eda` → `vitals-pipeline`
- Documented C4 model as advisory dashboard in CLAUDE.md (codebase is source of truth)
- Documented silver tables as shared master reference tables
- Added ViewDefinition migration note to `flatten_obs_vitals.sql`
- Fixed wiki: `silver.observation_vitals` → `silver.obs_vitals`, `marts.eda_vitals` → `marts.vitals_eda`, broken `[[Architecture-Design]]` wikilink
- Updated C4 `workspace.dsl` to reflect smart loader and new directory structure

---

## proposal — 2026-02-24

Project reframing and SIADS 699 proposal submission.

- Reframed project: primary objective is standardized FHIR pipeline evaluation; secondary is synthetic-to-real anomaly detection
- Created [[Project-Proposal]] wiki page with consolidated proposal reference
- Updated [[Final-Report]] introduction to align with new framing (interoperability problem, FHIR standardization, dual objectives)
- Added Synthea as secondary dataset; MIMIC-IV Demo on FHIR for reproducible demos
- Defined team roles: Kasra (pipeline/infra), Martin (analytics/model)
- Added `/update_wiki` command to `.claude/commands/`

---

## c4model — 2026-02-17

Architecture documentation phase. (`c7c75e6`, `fb953a2`)

- Added C4 model architecture diagrams
- Consolidated documentation into wiki submodule
- Added `.mcp.json` for MCP server integration
- Set up `wiki/` as git submodule (MIMIC-FHIR.wiki.git)
- Created `local/` scratch space, updated `.gitignore`

---

## docker — 2026-02-12

Containerized the pipeline into separate ingest and transform workflows. (`ce85454`, `7fa3a4b`)

- Added `Dockerfile` (Python 3.11-slim) and `docker-compose.yml`
- Split pipeline into `ingest` and `transform_vitals_eda` Docker services
- Added `run_pipeline.sh` orchestrator with sub-commands
- Restructured: moved `src/bronze/` → `adapters/mimic/load_bronze.py`, `src/silver/` → `pipeline/build_silver/`
- Added `pipeline/validate_bronze.py` (row counts, schema, null rates < 5%)
- Added SQLMesh gold models: `vitals_wide.sql`, `vitals_eda.sql`
- Added SQLMesh config with DuckDB gateway and external model for `silver.obs_vitals`
- Moved ViewDefinition specs to `specs/`
- Removed `src/` package in favor of adapter/pipeline layout
- Wrote implementation guide, architecture justification, architecture design documents
- Created `CHANGELOG.md`

---

## eda_pipeline — 2026-02-12

Refined the EDA pipeline and queries. (`c965893`)

- Updated EDA queries and vitals module
- Synced EDA notebooks (5-vital and 3-vital variants)

---

## lstm_basic — 2026-02-09 to 2026-02-10

Extended EDA with temporal features and 3-vital analysis. (`abdcde3`, `a1ca8b9`)

- Completed EDA for 3-vital subset (HR, RR, SpO2)
- Added sequence length distribution analysis
- Added time-delta analysis between observations
- Extended `src/eda/queries.py` and `src/eda/vitals.py`

---

## fq — 2026-01-28 to 2026-02-09

Silver layer, EDA, and research article. (`15e198b` → `8fb1a7c`)

- Added silver layer EDA notebook
- Added gold layer loader
- Built LSTM timestamp analysis notebooks (single → 5-vital → 6-vital)
- Created research article with 17 figures — see [[Temporal-Landscape-Article]]
- Added `src/eda/` module with DuckDB query helpers
- Wrote full 8-section research report

---

## main — 2026-01-22 to 2026-01-27

Initial pipeline and project setup. (`c8175b5` → `7d68ec7`)

- **Initial commit**: Consolidated from prior multi-agent Pipeline structure
- **Bronze**: NDJSON and Bundle JSON ingestion into DuckDB
- **Silver**: FHIR ViewDefinition compilation via flatquack, Parquet materialization
- ViewDefinition specs for vital signs (LOINC-filtered)
- Project setup: `pyproject.toml`, uv lock file
- README, LSTM architecture design document — see [[LSTM-Tensor-Design]]
