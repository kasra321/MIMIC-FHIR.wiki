<!--
title: Data Profiling & Harmonization
description: Cross-dataset feature comparison between MIMIC-IV and Synthea for healthcare utilization studies.
tags: [architecture]
created: "2026-03-30"
-->

# Data Profiling & Harmonization

Systematic comparison of MIMIC-IV and Synthea FHIR datasets to identify patient-lifetime features suitable for cross-dataset A/B studies. We focus on patient-level aggregations (demographics, visit counts, comorbidity burden) rather than encounter-level observations, since Synthea's within-encounter data is seeded/jittered and not meaningfully comparable.

Full analysis: `notebooks/data_profiling_harmonization.ipynb`

---

## Bronze Inventory

Both datasets coexist in `bronze.fhir_resources`, distinguished by `meta.source`.

| Resource Type      | MIMIC-IV   | Synthea |
| ------------------ | ---------- | ------- |
| Observation        | 14,352,966 | 43,096  |
| Condition          | 5,655,376  | 3,443   |
| MedicationDispense | 1,586,053  | —       |
| Encounter          | 929,499    | 5,545   |
| Patient            | 299,712    | 107     |
| Procedure          | —          | 15,674  |
| MedicationRequest  | —          | 4,175   |
| Location           | 39         | 292     |
| Organization       | 1          | 291     |

MIMIC is dominated by Observations (vitals/labs) and Conditions (ICD diagnoses). Synthea has broader resource variety but far fewer rows.

---

## Feature Summary Matrix

| Feature          | MIMIC-IV Path                                  | Synthea Path                | Notes                                            |
| ---------------- | ---------------------------------------------- | --------------------------- | ------------------------------------------------ |
| Gender           | Patient.gender                                 | Patient.gender              |                                                  |
| Age              | Patient.birthDate                              | Patient.birthDate           | MIMIC dates shifted ~100yr for de-identification |
| Deceased         | Patient.deceasedDateTime                       | Patient.deceasedDateTime    | ~10% both                                        |
| Marital Status   | Patient.maritalStatus                          | Patient.maritalStatus       |                                                  |
| Race/Ethnicity   | Patient.extension (US Core)                    | Patient.extension (US Core) | MIMIC 88%, Synthea 100%                          |
| Language         | Patient.communication                          | Patient.communication       | MIMIC 55%                                        |
| Encounter Class  | Encounter.class.code                           | Encounter.class.code        | Value set mapping needed                         |
| Encounter Period | Encounter.period                               | Encounter.period            |                                                  |
| Encounter Type   | Encounter.type (SNOMED)                        | Encounter.type (SNOMED)     |                                                  |
| Admit Source     | Encounter.hospitalization.admitSource          | —                           | MIMIC 92%, Synthea 0%                            |
| Discharge Disp.  | Encounter.hospitalization.dischargeDisposition | —                           | MIMIC 79%, Synthea ~0%                           |
| Dx Code          | Condition.code (ICD-9/10)                      | Condition.code (SNOMED)     | Crosswalk needed                                 |
| Dx Category      | Condition.category                             | Condition.category          |                                                  |
| Medication Code  | MedicationDispense (GSN)                       | MedicationRequest (RxNorm)  | Excluded — see below                             |

---

## Harmonization Tiers

| Tier                          | Strategy                                                    | Features                                                         |
| ----------------------------- | ----------------------------------------------------------- | ---------------------------------------------------------------- |
| **1 — Direct**                | Same FHIR path, same value set. Extract and compare.        | Age, Gender, Race/Ethnicity, Marital Status, LOS                 |
| **2 — Value Set Mapping**     | Same path, different code values. Requires mapping table.   | Encounter Class (MIMIC ACUTE/OBSENC/SS → Synthea IMP)            |
| **3 — Ontological Crosswalk** | Same concept, different coding systems. Requires UMLS/OMOP. | Condition codes (ICD-9/10 ↔ SNOMED)                              |
| **4 — Excluded**              | Different resource types, code systems, clinical semantics. | Medications (MedicationDispense/GSN vs MedicationRequest/RxNorm) |

---

## Key Findings

### MIMIC Age De-identification

MIMIC-IV shifts all dates ~100 years into the future (encounters span 2105–2212). `Patient.birthDate` was back-calculated from `anchor_age - transfers.intime`, so it lives in the same shifted timeline. Computing age as `birthDate - CURRENT_DATE` produces nonsensical negative values.

**Solution**: For MIMIC, compute age relative to encounter dates. For Synthea (real calendar dates), `CURRENT_DATE` works. Both approaches avoid dependence on absolute timestamps.

### Encounter Class Divergence

MIMIC uses granular HL7 ActCode values (EMER, ACUTE, OBSENC, SS, AMB). Synthea uses broader codes (EMER, IMP, AMB, HH, VR). A roll-up mapping unifies them:

- ACUTE, OBSENC, SS, IMP → `inpatient`
- EMER → `emergency`
- AMB → `ambulatory`

### Condition Code Mismatch

MIMIC uses ICD-9 (57%) and ICD-10 (43%). Synthea uses SNOMED-CT exclusively. Condition _counts_ per patient are comparable without a crosswalk; specific diagnosis matching requires UMLS or OMOP vocabulary mapping.

### Medication Exclusion

Medications are excluded from comparison: MIMIC records `MedicationDispense` (GSN codes, 0% dosage), Synthea records `MedicationRequest` (RxNorm, 52% code coverage). Different resource types, incompatible code systems, and high sparsity make comparison unreliable.
