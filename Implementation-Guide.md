<!--
title: Implementation Guide
description: Complete technical guide — architecture design, justification, operational setup, and review notes.
tags: [architecture]
created: "2026-02-01"
-->

# Implementation Guide

This document consolidates all architectural and operational documentation for the MIMIC-FHIR analytics platform. It covers the design rationale, implementation details, technology choices, and operational procedures.

---

## 1. Architecture Overview

### 1.1. The Medallion Pattern

The pipeline implements a medallion architecture (Bronze-Silver-Gold) within a single DuckDB database, with ingestion and transformation separated into independent, containerized workflows.

<div style="text-align: center;">
  <img src="assets/medallion-background.png" width="70%">
</div>

- **Bronze** — Raw FHIR resources ingested verbatim from NDJSON files. Each row stores the complete JSON document alongside its resource type and identifier. Faithful, queryable mirror of the source data.
- **Silver** — Flattened, typed, and filtered tables derived from bronze. Nested FHIR structures (e.g., `Observation.code.coding[]`) are unnested into columnar form. Domain-scoped: each table represents a specific clinical concept.
- **Gold** — Analytical models built atop silver tables. Aggregations, pivots, window functions, and derived features for specific analytical use cases.

```mermaid
graph TD
    A[Source: NDJSON / Bundle JSON] --> B{Loader: load_bronze.py};
    B --> C[DB Schema: bronze.*];
    C --> V{Validation Gate};
    V -->|pass| D{Silver Transformation};
    V -->|fail| X[Pipeline Halts];
    D --> E[DB Schema: silver.*];
    E --> F{Gold Modeling — SQLMesh};
    F --> G[DB Schema: marts.*];
    G --> N[Notebooks / EDA];
```

### 1.2. Separation of Ingestion and Transformation

Independent workflows for ingestion, transformation and individual use cases:

1. **Ingestion pipeline** (`ingest` & `ingest_synthea`) — Processes FHIR resources from any source (NDJSON, Bundle JSON). Designed to run **once** per dataset (or when source data updates). Includes validation.
2. **Transformation pipeline** (`transform_vitals_eda`) — Reads bronze, applies silver views, runs SQLMesh gold models. Designed for quick transformation across all bronze tables.
3. **Use case pipeline** (`recommendation_pipe`) — Creates gold tables using SQLMesh to supplement use cases

---

## 2. Design Justification

### 2.1. FHIR as the Bronze Layer Contract

**Problem:** Healthcare data exists in myriad formats (Epic Clarity, OMOP CDM, HL7v2). Each requires bespoke extraction logic, creating brittle pipelines.

**Solution:** By establishing `bronze.fhir_resources` as the contract table, we create a **source-agnostic boundary**. Downstream transformations query this table without knowledge of whether the source was MIMIC-IV, Synthea, or an Epic FHIR endpoint.

```
MIMIC NDJSON    → ingestion/load_bronze.py --source mimic-iv       → bronze.fhir_resources
Synthea Bundles → ingestion/load_bronze.py --source synthea-sample → bronze.fhir_resources
Any FHIR source → ingestion/load_bronze.py --source <name>         → bronze.fhir_resources
                                                                            ↓
                                                        [Identical Silver/Gold pipeline]
```

**Trade-off acknowledged:** Not all datasets arrive in FHIR format. The initial cost of FHIR conformance is offset by reusability (same Silver/Gold SQL across datasets), semantic clarity (LOINC, SNOMED, RxNorm), and tooling ecosystem (HAPI FHIR, FlatQuack, SQL-on-FHIR).

### 2.2. DuckDB: Local-First Analytical Execution

**Why not cloud?** For academic health research:

- IRB/HIPAA often prohibit uploading to third-party cloud infrastructure
- Exploratory workloads incur $50-500/run without guaranteed ROI
- Reviewers can't replicate analyses requiring cloud accounts
- Institutional IT approval delays extend timelines by months

**DuckDB's fit:**

| Dataset                 | Approximate Size |
| ----------------------- | ---------------- |
| MIMIC-IV (complete)     | 100-150 GB       |
| UK Biobank              | 200-300 GB       |
| Synthea (100K patients) | 5-10 GB          |

DuckDB scans MIMIC-IV's ~500M observations in under 5 minutes on a consumer M1 MacBook. The vertical scaling ceiling exceeds the data volume of the vast majority of clinical research.

**Migration path:** DuckDB's SQL is PostgreSQL-compatible, SQLMesh abstracts the backend. Swap `config.yaml` to Snowflake/BigQuery when scale requires it (estimated 4-6 weeks effort).

### 2.3. SQLMesh: Declarative Transformation Orchestration

**Problem with imperative pipelines:** Implicit dependencies, no versioning, testing debt, no incremental computation.

**SQLMesh provides:** DAG-based dependency resolution, schema contracts via external models, testing framework, environment isolation (`sqlmesh plan` previews before apply).

**Separation of Silver and Gold:**

- **Silver** (pipeline/build_silver/) — Hand-written SQL for FHIR extraction. Data engineers focus here.
- **Gold** (models/) — SQLMesh-managed analytical models. Analysts focus here.

Different teams can work in parallel without coordination overhead.

---

## 3. Implementation Details

### 3.1. Project Structure

```
ingestion/load_bronze.py           Unified FHIR loader (NDJSON + Bundle JSON, --source tagging)
ingestion/validate_bronze.py       Bronze validation gate (source-agnostic)
pipeline/build_silver/sql/         Hand-written silver SQL (source of truth)
pipeline/build_silver/apply_views.py  Executes silver SQL
specs/*.vd.json                    FHIR ViewDefinition specs (reference)
models/config.yaml                 SQLMesh gateway + DuckDB connection
models/external_models.yaml        Declares silver.* as external
models/models/intermediate/        Pivots and reshaping
models/models/marts/               Final analytical tables
notebooks/                         EDA notebooks
```

### 3.2. Bronze Ingestion

**File:** `ingestion/load_bronze.py`

Key decisions:

- **Unified smart loader** — detects format by extension (`.ndjson` → line-per-resource, `.json` → Bundle/individual)
- `--source` CLI argument → `dataset_source` column for provenance (outside FHIR JSON, preserving raw fidelity)
- `CREATE OR REPLACE TABLE` — static datasets, full reload is simpler than upsert
- Filename sanitization via regex allowlist — prevents SQL injection
- Single table with JSON column — avoids schema proliferation, keeps bronze generic

### 3.3. Bronze Validation Gate

**File:** `ingestion/validate_bronze.py`

Lean, source-agnostic checks: row count > 0, required columns exist (`resource_type`, `resource_id`, `resource`, `source_file`, `dataset_source`), null rate < 5% on critical fields. `sys.exit(1)` halts the pipeline on failure.

### 3.4. Silver Transformation (Spec-and-Tune Workflow)

**Workflow:** spec → generate reference → write by hand → verify → commit

1. **Write a ViewDefinition spec** (`specs/*.vd.json`) — declarative description of desired columns using FHIR paths
2. **Optionally run FlatQuack** to generate reference SQL (FlatQuack is in development; output needs minor formatting fixes — tabs, commas)
3. **Write the Silver SQL by hand** in `pipeline/build_silver/sql/` — these are the source of truth
4. **Verify** against database, commit

The specs document intent declaratively; the hand-written SQL implements it robustly.

**Flatten view pattern:** Scripts use `LATERAL unnest` joins to expand nested FHIR arrays into flat rows. Naming convention: `flatten_{resource}_{domain}.sql` → `silver.{resource}_{domain}` table.

### 3.5. Gold Modeling with SQLMesh

External models declare Silver tables so SQLMesh knows their schema without managing them:

```yaml
- name: silver.obs_vitals
  columns:
    resource_id: varchar
    patient_id: varchar
    encounter_id: varchar
    effective_datetime: timestamp
    loinc_code: varchar
    value: double
    unit: varchar
```

**Data lineage:** `silver.obs_vitals → intermediate.vitals_wide → marts.vitals_eda → notebooks`

**Why `kind FULL`?** MIMIC is a static research dataset — no incremental updates needed.

### 3.6. Docker

Two services in `docker-compose.yml`:

- `fhir-ingestion` — mounts raw data (read-only) + warehouse
- `vitals-pipeline` — mounts only warehouse (no access to raw files, enforcing the architectural boundary at filesystem level)

### 3.7. Memory Management

```sql
SET memory_limit = '4GB';
SET threads = 2;
SET preserve_insertion_order = false;
```

Introduced after OOM failure during lateral unnest on 19.5M bronze rows.

### 3.8. Naming Conventions

| Layer           | Pattern                           | Example                  |
| --------------- | --------------------------------- | ------------------------ |
| Silver scripts  | `flatten_{resource}_{domain}.sql` | `flatten_obs_vitals.sql` |
| Silver tables   | `silver.{resource}_{domain}`      | `silver.obs_vitals`      |
| Intermediate    | `{domain}_{shape}.sql`            | `vitals_wide.sql`        |
| Marts           | `{domain}_{purpose}.sql`          | `vitals_eda.sql`         |
| Docker services | `{domain}-{role}`                 | `vitals-pipeline`        |

---

## 4. Operational Procedures

### 4.1. Initial Setup

1. Clone the repository (with `--recurse-submodules` for wiki)
2. Place FHIR NDJSON files into `./data/raw/`
3. `docker compose build && docker compose run fhir-ingestion`
4. `docker compose run vitals-pipeline`
5. Connect to `./data/warehouse/mimic_fhir.duckdb` with any DuckDB client

### 4.2. Developing Silver Views

1. Write or edit ViewDefinition spec in `specs/`
2. Write Silver SQL in `pipeline/build_silver/sql/`
3. Optionally run FlatQuack for reference: `npx flatquack -m build -v specs/ -p "**/*.vd.json"`
4. Verify against database, commit

### 4.3. Developing Gold Models

1. Add or edit models in `models/models/`
2. Preview: `cd models && sqlmesh plan`
3. Apply: `sqlmesh run`

### 4.4. Adding a New Data Source

1. Place FHIR files (NDJSON or Bundle JSON) in `./data/raw/`
2. Run `python ingestion/load_bronze.py --source <source-name>`
3. Everything downstream works unchanged — the smart loader auto-detects format

---

## 5. Architectural Trade-offs

### 5.1. Accepted Limitations

Optimized for **offline batch analytics**, not real-time stream processing. Assumes:

- Data arrives in bulk exports, not live event streams
- Query latency in seconds/minutes is acceptable
- Single-node vertical scaling suffices (datasets < 10TB)

### 5.2. When to Migrate

Signals that scale exceeds DuckDB's capacity:

- Dataset approaching 10TB
- Routine aggregations exceeding 10 minutes
- Need for horizontal scaling or multi-tenant deployment

Migration: Replace DuckDB in `config.yaml` with Snowflake/BigQuery, adapt SQL dialect differences. Existing SQLMesh models transfer with minimal modification.

---

## 6. Early Design Exploration

_Preserved from initial brainstorming (2026-01-27 — 2026-02-01) that shaped the final architecture._

### 6.1. The Adapter Pattern Vision (Superseded)

_Replaced by a single smart loader (`ingestion/load_bronze.py`) that auto-detects NDJSON vs Bundle JSON. The `--source` CLI argument provides dataset provenance without needing separate adapter scripts per source._

```
╔══════════════════════╗         ╔═══════════════════════════════╗
║   INGESTION DOMAIN   ║         ║      ANALYTICS DOMAIN         ║
║   (varies by source) ║         ║   (stable, reusable)          ║
║                      ║         ║                               ║
║  MIMIC NDJSON ──►    ║         ║   ViewDefinitions (silver)    ║
║  Live EHR ──────►    ║  Bronze ║   SQLMesh models (gold)       ║
║  Synthea ──────►     ╠════╦════╣   ML feature stores           ║
║  Claims data ───►    ║    ║    ║   Dashboards                  ║
║  Registry data ─►    ║    ║    ║                               ║
╚══════════════════════╝    ║    ╚═══════════════════════════════╝
                            ║
                    FHIR-in-DuckDB
                     (the contract)
```

### 6.2. Schema Contract (Original Proposal)

```sql
CREATE TABLE bronze.Observation (
    resource_id   VARCHAR NOT NULL,
    resource      JSON    NOT NULL,
    loaded_at     TIMESTAMP,
    source_system VARCHAR
);
```

Validation requirements: resource must contain valid FHIR R4 JSON. Idempotency: re-running an adapter produces the same Bronze state.

### 6.3. Key Decisions Log

| Decision                               | Outcome                                 | Rationale                                        |
| -------------------------------------- | --------------------------------------- | ------------------------------------------------ |
| Bronze: upsert vs. replace             | `CREATE OR REPLACE`                     | Static dataset, simpler                          |
| Bronze: per-resource vs. single table  | Single table with JSON                  | Avoids schema proliferation                      |
| Silver: FlatQuack vs. hand-written SQL | Hand-written (FlatQuack as reference)   | FlatQuack in development, needs formatting fixes |
| SQLMesh config format                  | YAML (not Python)                       | Simpler, declarative                             |
| Orchestration                          | `sqlmesh run` (not `plan --auto-apply`) | Explicit control                                 |
| Notebook access                        | Read from materialized SQLMesh tables   | No embedded SQL in notebooks                     |

---

## References

1. HL7 FHIR Specification R4: https://hl7.org/fhir/R4/
2. MIMIC-IV on FHIR: https://physionet.org/content/mimic-iv-fhir/
3. DuckDB Documentation: https://duckdb.org/docs/
4. SQLMesh Documentation: https://sqlmesh.readthedocs.io/
5. Databricks. (2022). Medallion Architecture.
6. Raasveldt, M., & Muhleisen, H. (2019). DuckDB. _SIGMOD_.
