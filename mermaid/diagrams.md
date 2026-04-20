---
title: Architecture Diagrams
description: C4-style container and component diagrams for the MIMIC-FHIR analytic pipeline
tags: [architecture]
created: 2026-04-20
---

# MIMIC-FHIR Architecture Diagrams

ByteByteGo-style C4 views of the pipeline: a single **Container** diagram for
the whole system, followed by **Component** diagrams for each container.

Legend:

- **Boxes** = code containers (Python modules, SQL packages, notebooks)
- **Cylinders** = data stores (files, DuckDB schemas, vector store)
- **Dotted arrows** = data flow
- **Subtitles** = `[Technology]` / short description

---

## Container Diagram — Declarative FHIR Analytic Pipeline

```mermaid
graph LR
  linkStyle default fill:#ffffff

  subgraph diagram ["Container View: Declarative FHIR Analytic Pipeline"]
    style diagram fill:#ffffff,stroke:#ffffff

    subgraph 1 ["MIMIC-FHIR"]
      style 1 fill:#ffffff,stroke:#444444,color:#444444

      2[("<div style='font-weight: bold'>Raw FHIR Sources</div><div style='font-size: 70%; margin-top: 0px'>[Filesystem: NDJSON + Bundles]</div><div style='font-size: 80%; margin-top:10px'>MIMIC-IV ED NDJSON &<br/>Synthea FHIR Bundles,<br/>mounted read-only</div>")]
      style 2 fill:#ffffff,stroke:#444444,color:#444444

      10["<div style='font-weight: bold'>Orchestration</div><div style='font-size: 70%; margin-top: 0px'>[Container: Docker Compose, Bash]</div><div style='font-size: 80%; margin-top:10px'>run_pipeline.sh dispatches<br/>ingest / ingest_synthea /<br/>transform / recommendation_pipe</div>"]
      style 10 fill:#ffffff,stroke:#444444,color:#444444

      20["<div style='font-weight: bold'>Bronze Loader</div><div style='font-size: 70%; margin-top: 0px'>[Container: Python, DuckDB, adapter-based]</div><div style='font-size: 80%; margin-top:10px'>Source-specific adapters<br/>normalize raw FHIR into a<br/>unified bronze schema with<br/>meta.source lineage</div>"]
      style 20 fill:#ffffff,stroke:#444444,color:#444444

      30["<div style='font-weight: bold'>Silver Transform</div><div style='font-size: 70%; margin-top: 0px'>[Container: SQL on DuckDB, Python runner]</div><div style='font-size: 80%; margin-top:10px'>Flattens FHIR JSON into<br/>typed, strict-contract tables:<br/>patients, encounters,<br/>conditions, procedures,<br/>medications, vitals</div>"]
      style 30 fill:#ffffff,stroke:#444444,color:#444444

      40["<div style='font-weight: bold'>Gold Analytics</div><div style='font-size: 70%; margin-top: 0px'>[Container: SQLMesh, DuckDB]</div><div style='font-size: 80%; margin-top:10px'>Declarative intermediate +<br/>marts models: ED cohort,<br/>utilization history,<br/>condition burden,<br/>utilization_eda</div>"]
      style 40 fill:#ffffff,stroke:#444444,color:#444444

      50["<div style='font-weight: bold'>Recommender Build</div><div style='font-size: 70%; margin-top: 0px'>[Container: SQLMesh + LangChain]</div><div style='font-size: 80%; margin-top:10px'>Builds per-patient narrative<br/>documents and embeds them<br/>into a ChromaDB vector store<br/>for similarity search</div>"]
      style 50 fill:#ffffff,stroke:#444444,color:#444444

      60["<div style='font-weight: bold'>Analytic Studies</div><div style='font-size: 70%; margin-top: 0px'>[Container: Jupyter, pandas, sklearn]</div><div style='font-size: 80%; margin-top:10px'>EDA, utilization demo,<br/>patient recommender demo,<br/>PubMed redundancy study,<br/>pipeline smoke tests</div>"]
      style 60 fill:#ffffff,stroke:#444444,color:#444444

      3[("<div style='font-weight: bold'>DuckDB Warehouse</div><div style='font-size: 70%; margin-top: 0px'>[Datastore: DuckDB file]</div><div style='font-size: 80%; margin-top:10px'>bronze / silver / intermediate<br/>/ marts / recommend schemas<br/>in mimic_fhir.duckdb</div>")]
      style 3 fill:#ffffff,stroke:#444444,color:#444444

      4[("<div style='font-weight: bold'>Vector Store</div><div style='font-size: 70%; margin-top: 0px'>[Datastore: ChromaDB]</div><div style='font-size: 80%; margin-top:10px'>Per-patient embedded<br/>documents for semantic<br/>nearest-neighbor retrieval</div>")]
      style 4 fill:#ffffff,stroke:#444444,color:#444444

    end

    10-. "<div>Dispatches jobs</div>" .->20
    10-. "<div>Dispatches jobs</div>" .->30
    10-. "<div>Dispatches jobs</div>" .->40
    10-. "<div>Dispatches jobs</div>" .->50

    2-. "<div>Reads NDJSON / Bundle files</div>" .->20
    20-. "<div>Writes bronze.*</div>" .->3
    3-. "<div>Reads bronze FHIR JSON</div>" .->30
    30-. "<div>Writes silver.*</div>" .->3
    3-. "<div>Reads via external_models contract</div>" .->40
    40-. "<div>Writes intermediate.* + marts.*</div>" .->3
    3-. "<div>Reads silver tables</div>" .->50
    50-. "<div>Writes recommend.*</div>" .->3
    50-. "<div>Writes embeddings</div>" .->4
    3-. "<div>Queries marts + recommend</div>" .->60
    4-. "<div>Similarity queries</div>" .->60

  end
```

---

## Loader Components — Bronze Ingestion

```mermaid
graph TB
  linkStyle default fill:#ffffff

  subgraph diagram ["Component View: Bronze Loader"]
    style diagram fill:#ffffff,stroke:#ffffff

    subgraph 1 ["MIMIC-FHIR"]
      style 1 fill:#ffffff,stroke:#444444,color:#444444

      subgraph 20 ["Bronze Loader"]
        style 20 fill:#ffffff,stroke:#444444,color:#444444

        21["<div style='font-weight: bold'>load_bronze.py</div><div style='font-size: 70%; margin-top: 0px'>[Component: Python, DuckDB read_json_auto]</div><div style='font-size: 80%; margin-top:10px'>Recursive discovery under<br/>/data/raw/&lt;source&gt;/,<br/>NDJSON / Bundle aware,<br/>injects meta.source lineage<br/>into bronze.fhir_resources</div>"]
        style 21 fill:#ffffff,stroke:#444444,color:#444444

        22["<div style='font-weight: bold'>adapters/synthea/load_synthea.py</div><div style='font-size: 70%; margin-top: 0px'>[Component: Python, DuckDB]</div><div style='font-size: 80%; margin-top:10px'>Synthea-specific adapter:<br/>unnests Bundle.entry[],<br/>writes bronze.synthea with<br/>fullUrl + request metadata</div>"]
        style 22 fill:#ffffff,stroke:#444444,color:#444444

        23["<div style='font-weight: bold'>validate_bronze.py</div><div style='font-size: 70%; margin-top: 0px'>[Component: Python, quality gate]</div><div style='font-size: 80%; margin-top:10px'>Row count &gt; 0, required<br/>columns, null-rate thresholds<br/>on resource_id / resource_type<br/>/ meta.source</div>"]
        style 23 fill:#ffffff,stroke:#444444,color:#444444

      end

      2[("<div style='font-weight: bold'>Raw FHIR Sources</div><div style='font-size: 70%; margin-top: 0px'>[Filesystem: NDJSON + Bundles]</div>")]
      style 2 fill:#ffffff,stroke:#444444,color:#444444

      3[("<div style='font-weight: bold'>bronze.*</div><div style='font-size: 70%; margin-top: 0px'>[Datastore: DuckDB schema]</div>")]
      style 3 fill:#ffffff,stroke:#444444,color:#444444

    end

    2-. "<div>MIMIC NDJSON</div>" .->21
    2-. "<div>Synthea Bundles</div>" .->22
    21-. "<div>bronze.fhir_resources</div>" .->3
    22-. "<div>bronze.synthea</div>" .->3
    3-. "<div>Post-load QC</div>" .->23

  end
```

---

## Silver Transform Components

```mermaid
graph TB
  linkStyle default fill:#ffffff

  subgraph diagram ["Component View: Silver Transform"]
    style diagram fill:#ffffff,stroke:#ffffff

    subgraph 1 ["MIMIC-FHIR"]
      style 1 fill:#ffffff,stroke:#444444,color:#444444

      subgraph 30 ["Silver Transform"]
        style 30 fill:#ffffff,stroke:#444444,color:#444444

        31["<div style='font-weight: bold'>apply_views.py</div><div style='font-size: 70%; margin-top: 0px'>[Component: Python, SQL executor]</div><div style='font-size: 80%; margin-top:10px'>Executes *.sql files in<br/>build_silver/sql/ against<br/>DuckDB in sorted order</div>"]
        style 31 fill:#ffffff,stroke:#444444,color:#444444

        32["<div style='font-weight: bold'>flatten_patients.sql</div><div style='font-size: 70%; margin-top: 0px'>[Component: DuckDB SQL]</div><div style='font-size: 80%; margin-top:10px'>US Core extensions<br/>(race, ethnicity), gender,<br/>birthDate, deceasedDateTime</div>"]
        style 32 fill:#ffffff,stroke:#444444,color:#444444

        33["<div style='font-weight: bold'>flatten_encounters.sql</div><div style='font-size: 70%; margin-top: 0px'>[Component: DuckDB SQL]</div><div style='font-size: 80%; margin-top:10px'>Normalizes MIMIC vs. Synthea<br/>reference formats, emits<br/>encounter_class, period,<br/>parent_encounter_id</div>"]
        style 33 fill:#ffffff,stroke:#444444,color:#444444

        34["<div style='font-weight: bold'>flatten_conditions.sql</div><div style='font-size: 70%; margin-top: 0px'>[Component: DuckDB SQL]</div><div style='font-size: 80%; margin-top:10px'>Code system, code, verification,<br/>clinical status, subject +<br/>encounter refs</div>"]
        style 34 fill:#ffffff,stroke:#444444,color:#444444

        35["<div style='font-weight: bold'>flatten_procedure.sql</div><div style='font-size: 70%; margin-top: 0px'>[Component: DuckDB SQL]</div><div style='font-size: 80%; margin-top:10px'>Procedure code, performed<br/>period, subject + encounter<br/>refs</div>"]
        style 35 fill:#ffffff,stroke:#444444,color:#444444

        36["<div style='font-weight: bold'>flatten_medicationdispense.sql</div><div style='font-size: 70%; margin-top: 0px'>[Component: DuckDB SQL]</div><div style='font-size: 80%; margin-top:10px'>Medication code, quantity,<br/>whenHandedOver, subject +<br/>encounter refs</div>"]
        style 36 fill:#ffffff,stroke:#444444,color:#444444

        37["<div style='font-weight: bold'>flatten_location.sql<br/>flatten_organization.sql</div><div style='font-size: 70%; margin-top: 0px'>[Component: DuckDB SQL]</div><div style='font-size: 80%; margin-top:10px'>Reference-data projections<br/>for location and organization<br/>resources</div>"]
        style 37 fill:#ffffff,stroke:#444444,color:#444444

        38["<div style='font-weight: bold'>flatten_synthea.sql</div><div style='font-size: 70%; margin-top: 0px'>[Component: DuckDB SQL]</div><div style='font-size: 80%; margin-top:10px'>Synthea-schema handling<br/>(urn:uuid refs, differing JSON<br/>paths) harmonized to the<br/>same silver contract</div>"]
        style 38 fill:#ffffff,stroke:#444444,color:#444444

      end

      39["<div style='font-weight: bold'>external_models.yaml</div><div style='font-size: 70%; margin-top: 0px'>[Config: YAML schema contract]</div><div style='font-size: 80%; margin-top:10px'>Declares silver column types<br/>as the contract boundary<br/>to gold</div>"]
      style 39 fill:#ffffff,stroke:#444444,color:#444444

      3[("<div style='font-weight: bold'>bronze.*</div><div style='font-size: 70%; margin-top: 0px'>[Datastore: DuckDB schema]</div>")]
      style 3 fill:#ffffff,stroke:#444444,color:#444444

      5[("<div style='font-weight: bold'>silver.*</div><div style='font-size: 70%; margin-top: 0px'>[Datastore: DuckDB schema]</div>")]
      style 5 fill:#ffffff,stroke:#444444,color:#444444

    end

    3-. "<div>Reads FHIR JSON</div>" .->31
    31-. "<div>Executes</div>" .->32
    31-. "<div>Executes</div>" .->33
    31-. "<div>Executes</div>" .->34
    31-. "<div>Executes</div>" .->35
    31-. "<div>Executes</div>" .->36
    31-. "<div>Executes</div>" .->37
    31-. "<div>Executes</div>" .->38
    32-. "<div>Writes</div>" .->5
    33-. "<div>Writes</div>" .->5
    34-. "<div>Writes</div>" .->5
    35-. "<div>Writes</div>" .->5
    36-. "<div>Writes</div>" .->5
    37-. "<div>Writes</div>" .->5
    38-. "<div>Writes</div>" .->5
    5-. "<div>Schema contract</div>" .->39

  end
```

---

## Gold Analytics Components — SQLMesh Intermediate + Marts

```mermaid
graph TB
  linkStyle default fill:#ffffff

  subgraph diagram ["Component View: Gold Analytics"]
    style diagram fill:#ffffff,stroke:#ffffff

    subgraph 1 ["MIMIC-FHIR"]
      style 1 fill:#ffffff,stroke:#444444,color:#444444

      subgraph 40 ["Gold Analytics"]
        style 40 fill:#ffffff,stroke:#444444,color:#444444

        41["<div style='font-weight: bold'>config.yaml</div><div style='font-size: 70%; margin-top: 0px'>[Component: SQLMesh config]</div><div style='font-size: 80%; margin-top:10px'>DuckDB gateway via<br/>$DUCKDB_PATH env var,<br/>dialect duckdb</div>"]
        style 41 fill:#ffffff,stroke:#444444,color:#444444

        42["<div style='font-weight: bold'>external_models.yaml</div><div style='font-size: 70%; margin-top: 0px'>[Component: YAML, schema contract]</div><div style='font-size: 80%; margin-top:10px'>Declares silver.* column<br/>types as the SQLMesh<br/>boundary</div>"]
        style 42 fill:#ffffff,stroke:#444444,color:#444444

        43["<div style='font-weight: bold'>intermediate/encounter_index.sql</div><div style='font-size: 70%; margin-top: 0px'>[Component: SQLMesh FULL model]</div><div style='font-size: 80%; margin-top:10px'>Filters to finished encounters,<br/>joins patients, computes<br/>age_at_visit and los_hours</div>"]
        style 43 fill:#ffffff,stroke:#444444,color:#444444

        44["<div style='font-weight: bold'>intermediate/utilization_history.sql</div><div style='font-size: 70%; margin-top: 0px'>[Component: SQLMesh FULL model]</div><div style='font-size: 80%; margin-top:10px'>24-month lookback, prior<br/>counts by class in 6m / 12m /<br/>24m windows</div>"]
        style 44 fill:#ffffff,stroke:#444444,color:#444444

        45["<div style='font-weight: bold'>intermediate/condition_burden.sql</div><div style='font-size: 70%; margin-top: 0px'>[Component: SQLMesh FULL model]</div><div style='font-size: 80%; margin-top:10px'>Per-encounter condition<br/>counts: total, chronic,<br/>distinct codes</div>"]
        style 45 fill:#ffffff,stroke:#444444,color:#444444

        46["<div style='font-weight: bold'>marts/utilization_eda.sql</div><div style='font-size: 70%; margin-top: 0px'>[Component: SQLMesh FULL model]</div><div style='font-size: 80%; margin-top:10px'>Denormalized fact joining<br/>cohort + history + burden<br/>for downstream analytics</div>"]
        style 46 fill:#ffffff,stroke:#444444,color:#444444

      end

      5[("<div style='font-weight: bold'>silver.*</div><div style='font-size: 70%; margin-top: 0px'>[Datastore: DuckDB schema]</div>")]
      style 5 fill:#ffffff,stroke:#444444,color:#444444

      6[("<div style='font-weight: bold'>intermediate.*</div><div style='font-size: 70%; margin-top: 0px'>[Datastore: DuckDB schema]</div>")]
      style 6 fill:#ffffff,stroke:#444444,color:#444444

      7[("<div style='font-weight: bold'>marts.*</div><div style='font-size: 70%; margin-top: 0px'>[Datastore: DuckDB schema]</div>")]
      style 7 fill:#ffffff,stroke:#444444,color:#444444

    end

    5-. "<div>Via contract</div>" .->42
    42-. "<div>Typed inputs</div>" .->43
    42-. "<div>Typed inputs</div>" .->44
    42-. "<div>Typed inputs</div>" .->45
    41-. "<div>Gateway config</div>" .->43
    41-. "<div>Gateway config</div>" .->44
    41-. "<div>Gateway config</div>" .->45
    41-. "<div>Gateway config</div>" .->46
    43-. "<div>Writes</div>" .->6
    44-. "<div>Writes</div>" .->6
    45-. "<div>Writes</div>" .->6
    6-. "<div>Reads</div>" .->46
    46-. "<div>Writes utilization_eda</div>" .->7

  end
```

---

## Recommender Build Components — Similarity + Vector Store

```mermaid
graph TB
  linkStyle default fill:#ffffff

  subgraph diagram ["Component View: Recommender Build"]
    style diagram fill:#ffffff,stroke:#ffffff

    subgraph 1 ["MIMIC-FHIR"]
      style 1 fill:#ffffff,stroke:#444444,color:#444444

      subgraph 50 ["Recommender Build"]
        style 50 fill:#ffffff,stroke:#444444,color:#444444

        51["<div style='font-weight: bold'>recommend/mi_*.sql</div><div style='font-size: 70%; margin-top: 0px'>[Component: SQLMesh INCREMENTAL_BY_UNIQUE_KEY]</div><div style='font-size: 80%; margin-top:10px'>MIMIC per-patient denorm:<br/>mi_patient, mi_condition,<br/>mi_procedure,<br/>mi_medication_dispense,<br/>mi_vitals</div>"]
        style 51 fill:#ffffff,stroke:#444444,color:#444444

        52["<div style='font-weight: bold'>recommend/syn_*.sql</div><div style='font-size: 70%; margin-top: 0px'>[Component: SQLMesh INCREMENTAL_BY_UNIQUE_KEY]</div><div style='font-size: 80%; margin-top:10px'>Synthea per-patient denorm:<br/>syn_patient, syn_condition,<br/>syn_procedure,<br/>syn_medication_dispense,<br/>syn_vitals</div>"]
        style 52 fill:#ffffff,stroke:#444444,color:#444444

        53["<div style='font-weight: bold'>src/similarity/build_store.py</div><div style='font-size: 70%; margin-top: 0px'>[Component: Python, LangChain]</div><div style='font-size: 80%; margin-top:10px'>Assembles per-patient<br/>narrative documents,<br/>chunks via<br/>RecursiveCharacterTextSplitter,<br/>embeds with<br/>HuggingFaceEmbeddings,<br/>writes to Chroma</div>"]
        style 53 fill:#ffffff,stroke:#444444,color:#444444

      end

      5[("<div style='font-weight: bold'>silver.*</div><div style='font-size: 70%; margin-top: 0px'>[Datastore: DuckDB schema]</div>")]
      style 5 fill:#ffffff,stroke:#444444,color:#444444

      8[("<div style='font-weight: bold'>recommend.*</div><div style='font-size: 70%; margin-top: 0px'>[Datastore: DuckDB schema]</div>")]
      style 8 fill:#ffffff,stroke:#444444,color:#444444

      4[("<div style='font-weight: bold'>Vector Store</div><div style='font-size: 70%; margin-top: 0px'>[Datastore: ChromaDB]</div>")]
      style 4 fill:#ffffff,stroke:#444444,color:#444444

    end

    5-. "<div>Reads</div>" .->51
    5-. "<div>Reads</div>" .->52
    51-. "<div>Writes</div>" .->8
    52-. "<div>Writes</div>" .->8
    8-. "<div>Reads per-patient rows</div>" .->53
    53-. "<div>Writes embeddings</div>" .->4

  end
```

---

## Analytic Studies Components

```mermaid
graph TB
  linkStyle default fill:#ffffff

  subgraph diagram ["Component View: Analytic Studies"]
    style diagram fill:#ffffff,stroke:#ffffff

    subgraph 1 ["MIMIC-FHIR"]
      style 1 fill:#ffffff,stroke:#444444,color:#444444

      subgraph 60 ["Analytic Studies"]
        style 60 fill:#ffffff,stroke:#444444,color:#444444

        61["<div style='font-weight: bold'>data_profiling_harmonization.ipynb</div><div style='font-size: 70%; margin-top: 0px'>[Component: Jupyter, pandas]</div><div style='font-size: 80%; margin-top:10px'>Profiles MIMIC vs. Synthea<br/>schemas, tests harmonization<br/>logic before it enters silver</div>"]
        style 61 fill:#ffffff,stroke:#444444,color:#444444

        62["<div style='font-weight: bold'>healthcare_utilization_demo.ipynb</div><div style='font-size: 70%; margin-top: 0px'>[Component: Jupyter, pandas]</div><div style='font-size: 80%; margin-top:10px'>ED utilization demo against<br/>marts.utilization_eda: LOS,<br/>readmission, cohort compare</div>"]
        style 62 fill:#ffffff,stroke:#444444,color:#444444

        63["<div style='font-weight: bold'>patient_recommender.ipynb</div><div style='font-size: 70%; margin-top: 0px'>[Component: Jupyter, LangChain]</div><div style='font-size: 80%; margin-top:10px'>End-to-end similarity demo:<br/>build store, semantic search,<br/>nearest-neighbor retrieval</div>"]
        style 63 fill:#ffffff,stroke:#444444,color:#444444

        64["<div style='font-weight: bold'>pubmed_redundancy_analysis.ipynb</div><div style='font-size: 70%; margin-top: 0px'>[Component: Jupyter, sklearn, scipy]</div><div style='font-size: 80%; margin-top:10px'>Embeds 1,615 MIMIC-IV<br/>abstracts, clusters to<br/>quantify redundant<br/>data-prep effort in the field</div>"]
        style 64 fill:#ffffff,stroke:#444444,color:#444444

        65["<div style='font-weight: bold'>duckdb_sqlmesh.ipynb</div><div style='font-size: 70%; margin-top: 0px'>[Component: Jupyter]</div><div style='font-size: 80%; margin-top:10px'>Exploration of DuckDB + SQLMesh<br/>patterns used throughout<br/>the pipeline</div>"]
        style 65 fill:#ffffff,stroke:#444444,color:#444444

        66["<div style='font-weight: bold'>pipeline_test.ipynb</div><div style='font-size: 70%; margin-top: 0px'>[Component: Jupyter, integration test]</div><div style='font-size: 80%; margin-top:10px'>Smoke-test: runs pipeline<br/>and queries each schema<br/>for row counts + sanity checks</div>"]
        style 66 fill:#ffffff,stroke:#444444,color:#444444

        67["<div style='font-weight: bold'>src/pubmed/clustering.py</div><div style='font-size: 70%; margin-top: 0px'>[Component: Python library]</div><div style='font-size: 80%; margin-top:10px'>Per-field embedding +<br/>dynamic-k clustering used<br/>by the PubMed notebook</div>"]
        style 67 fill:#ffffff,stroke:#444444,color:#444444

      end

      7[("<div style='font-weight: bold'>marts.*</div><div style='font-size: 70%; margin-top: 0px'>[Datastore: DuckDB schema]</div>")]
      style 7 fill:#ffffff,stroke:#444444,color:#444444

      4[("<div style='font-weight: bold'>Vector Store</div><div style='font-size: 70%; margin-top: 0px'>[Datastore: ChromaDB]</div>")]
      style 4 fill:#ffffff,stroke:#444444,color:#444444

      3[("<div style='font-weight: bold'>bronze.* / silver.*</div><div style='font-size: 70%; margin-top: 0px'>[Datastore: DuckDB schemas]</div>")]
      style 3 fill:#ffffff,stroke:#444444,color:#444444

    end

    3-. "<div>Schema profiling</div>" .->61
    3-. "<div>Smoke queries</div>" .->66
    7-. "<div>Cohort analytics</div>" .->62
    4-. "<div>Similarity queries</div>" .->63
    67-. "<div>Imported by</div>" .->64

  end
```
