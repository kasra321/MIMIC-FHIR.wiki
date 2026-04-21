<!--
title: Patient Similarity
description: Patient similarity use case showcasing gold tables
tags: ["RAG"]
created: "2026-04-20"
-->

# Patient Similarity

The patient similarity module enables semantic search over patient records by encoding relevant patient information in gold tables as natural-language documents and storing them in a vector database. A clinician or analyst can query in plain text (e.g. _"elderly male with heart failure and hypertension"_) and retrieve the most semantically similar patients from both the MIMIC-IV and Synthea datasets.

The pipeline is built on a Retrieval-Augmented Generation (RAG) architecture: patient data is transformed into text documents, embedded using a biomedical language model, and persisted in ChromaDB. Retrieval uses cosine similarity algorithm.

## Architecture

```
Raw FHIR NDJSON (MIMIC-IV + Synthea)
          │
          ▼
  Bronze Layer — DuckDB
          │
          ▼
  Silver Layer — Flattened FHIR tables
          │
          ▼
  Gold / Recommend Layer — SQLMesh models
          │
          ▼
  Document Construction  ─── src/similarity/build_store.py
          │
          ▼
  Embedding
  BioSimCSE-BioLinkBERT-BASE
          │
          ▼
  ChromaDB Vector Store
  collection: "patient_info"
  persist_dir: data/vectorstore
          │
          ▼
  Similarity Search ---- src/similarity/query_store.py
  cosine similarity, top-k results
```

---

## Sample Document

The following is an example of the text document constructed for a single MIMIC patient prior and embedding:

```
Patient Information:
- Name: John Doe
- Gender: male
- DOB: 1945-03-12
- Race: white
- Ethnicity: non-hispanic
- Marital Status: married

Conditions
ONSET DATE, DIAGNOSIS DATE, CODE, CONDITION
1. 01-15-2020 08:30:00, 01-15-2020 09:00:00, I50.9, Heart failure, unspecified
2. 03-22-2019 14:00:00, 03-22-2019 14:45:00, I10, Essential (primary) hypertension

Procedures
PERFORMED DATE, CODE, PROCEDURE
1. 01-15-2020 10:00:00, 40701008, Echocardiography
2. 01-16-2020 08:00:00, 9632001, Cardiac catheterization

Medication Dispensed
ADMINISTERED DATE, CODE, MEDICATION
1. 01-15-2020 11:00:00, 310798, Furosemide 40mg
2. 01-16-2020 08:30:00, 200801, Lisinopril 10mg

Vitals
OBSERVATION DATE, VITALS
01-15-2020 08:30:00, 8480-6: 138mmHg | 8462-4: 88mmHg | 8867-4: 72/min | 59408-5: 97%
01-16-2020 08:00:00, 8480-6: 132mmHg | 8462-4: 84mmHg | 8867-4: 68/min
```

**Field encoding conventions:**

- Conditions use **ICD codes** (MIMIC) or SNOMED-CT codes (Synthea)
- Procedures use **SNOMED-CT codes**
- Vitals use **LOINC codes** (e.g. `8480-6` = systolic BP)
- Medications use **RxNorm codes**
- Multiple vitals on the same timestamp are pipe-separated on one line

---

## Data Ingestion

The `recommend.*` schema (managed by SQLMesh) feeds the document builder. All models use `INCREMENTAL_BY_UNIQUE_KEY` to support ingestion of additional data without affecting historical records.

---

## Implementation Details

### Embedding Model

**BioSimCSE** is a fine-tuned embedding model using BioLinkBERT using SimCSE contrastive learning. This gives better semantic meaning silimarity between medical text since it represents medical text more accurately for high text content documents compared to traditional embedding models. Two documents about similar clinical presentations are close together in embedding space.

| Property      | Value                                  |
| ------------- | -------------------------------------- |
| Model         | `kamalkraj/BioSimCSE-BioLinkBERT-BASE` |
| Dimensions    | 768                                    |
| Framework     | LangChain `HuggingFaceEmbeddings`      |
| Device        | CPU                                    |
| Normalization | L2 (`normalize_embeddings=True`)       |

### Vector Store

| Property          | Value                              |
| ----------------- | ---------------------------------- |
| Engine            | ChromaDB (`langchain_chroma`)      |
| Collection        | `patient_info`                     |
| Similarity metric | Cosine similarity (Chroma default) |
| Persistence       | `data/vectorstore/` (local)        |

Metadata stored alongside each vector:

```python
{
  "source": "mimic" | "synthea",
  "name": str,
  "gender": str,
  "dob": str,
  "race": str,
  "ethnicity": str,
  "marital_status": str
}
```

---

## Running the Pipeline

**Build the vector store:**

```bash
# Docker
docker compose run recommendation_pipe

# Local
python src/similarity/build_store.py -d all   # "mimic", "synthea", or "all"
```

**Query the store:**

```bash
python src/similarity/query_store.py -q "elderly male with heart failure on furosemide" -n 5
```

**Environment variables required:**

```bash
DUCKDB_PATH=data/warehouse/mimic_fhir.duckdb
EMBED_MODEL=kamalkraj/BioSimCSE-BioLinkBERT-BASE
VECSTORE_PATH=data/vectorstore
HF_API=<huggingface_api_key>
```

---

## Dependencies

```toml
langchain>=1.2.14
langchain-core>=1.2.23
langchain-text-splitters>=1.1.1
langchain-chroma>=0.1.2
langchain-huggingface>=1.2.1
sentence-transformers>=5.3.0
duckdb>=1.0.0
```

---

## Design Decisions

**Single collection for MIMIC + Synthea**: Both datasets share `patient_info`. Source is tracked via the `source` metadata field, enabling post-retrieval filtering if needed.

**Incremental SQLMesh models**: The `recommend.*` models use `INCREMENTAL_BY_UNIQUE_KEY`, so new patients can be appended without re-running the full pipeline.

**Cosine similarity as retrieval algorithm**: No other similarity algorithms were tested, but cosine similarity returned strong performance
