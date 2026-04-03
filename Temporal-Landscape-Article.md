---
title: Temporal Landscape Article
description: EDA of MIMIC-IV ED vital signs — completeness, missingness mechanisms, and modeling potential.
tags: [article]
created: "2026-02-02"
---

# Characterizing the Temporal Landscape of MIMIC-IV ED

*A Declarative Workflow for Assessing Vital Sign Data Quality and Modeling Potential*

**History:** Article sections drafted 2026-02-02, combined into full article 2026-02-12, discussion revised 2026-02-17. Extracted as standalone repo 2026-04-03.

> **Standalone repository:** [kasra321/mimic-iv-temporal-landscape](https://github.com/kasra321/mimic-iv-temporal-landscape) — includes full article, 17 figures, notebooks, and reproducible analysis code.

See [[Implementation-Guide]] for the pipeline that produced these results, [[LSTM-Tensor-Design]] for downstream modeling specifications.

---

## Abstract

**Background:** The application of sequential deep learning models to Electronic Health Record (EHR) time-series data holds immense promise for predictive clinical analytics. The MIMIC-IV Emergency Department (ED) dataset offers a rich source of such data from the earliest stages of acute care. However, the effective application of these models is contingent upon a deep understanding of the data's underlying structural and temporal characteristics.

**Objective:** This study performs a comprehensive exploratory data analysis (EDA) of the MIMIC-IV ED vital signs data to assess its suitability for time-series forecasting and to characterize its broader modeling potential. We also demonstrate a modern, declarative workflow for conducting reproducible clinical data analysis. Additionally, we investigate whether strategic vital sign selection—specifically excluding body temperature—can improve temporal resolution and data quality.

**Methods:** We analyzed 10,996,821 vital sign measurements from 425,087 ED encounters in the MIMIC-IV database (v2.2). Using a reproducible, SQL-centric workflow, we quantified data completeness, patterns of missingness, temporal granularity, and observational sequence lengths. We conducted formal statistical testing (Chi-square, conditional distribution tests) to determine whether missingness patterns are random or systematic, and performed a comparative analysis evaluating the impact of excluding temperature from the vital sign set (5 vs 6 vitals).

**Results:** Our analysis revealed a dataset of contrasts. While individual measurement timestamps showed high completeness (93.3% contained ≥5 of 6 target vitals), we found a systematic pattern of missingness, with body temperature accounting for 90.1% of absent values in near-complete sets. Formal statistical testing (Chi-square = 97,562.66, p < 0.001) confirmed that temperature missingness is NOT Missing Completely at Random (MCAR), indicating systematic recording patterns. With all 6 vitals, the data shows severe temporal irregularity (median time delta: 162 minutes) and short sequences (mean: 3.3 per encounter). However, excluding temperature reduces the median time delta to 105 minutes (35% improvement) while increasing usable data points by 56% and complete timestamps by 37%.

**Conclusion:** The MIMIC-IV ED vital signs dataset, when requiring all 6 vitals, is not well-suited for standard recurrent neural network models. However, excluding temperature—justified by its systematic (not random) missingness pattern—substantially improves temporal resolution and data availability. We recommend using 5 vital signs (HR, RR, SpO2, SBP, DBP) for initial LSTM exploratory analysis.

---

## 1. Introduction

### 1.1. The Promise of High-Resolution EHR Data

The digital transformation of healthcare has rendered modern EHRs into vast repositories of high-resolution clinical data, offering opportunities for ML/AI to forecast patient trajectories, identify risks, and personalize interventions [1]. Time-series models (LSTMs, GRUs) hold promise for capturing complex physiological dynamics [2].

### 1.2. The MIMIC-IV ED Dataset

The MIMIC-IV database includes over 400,000 ED patient encounters [3, 4] with time-stamped vital signs, triage information, and clinical notes — a valuable resource for studying the earliest phases of critical care.

### 1.3. Study Objective

The initial hypothesis: temporal density of MIMIC-IV ED vital signs would be sufficient for granular time-series forecasting. The primary objective is a comprehensive EDA to formally test this. Secondary objective: investigate whether excluding body temperature improves data quality for temporal modeling.

### 1.4. A Modern Methodological Approach

We adopted a declarative, database-first pipeline (see [[Implementation-Guide]]) ensuring transparent, reproducible, and portable analysis.

---

## 2. Methodology

### 2.1. Data Source and Cohort

MIMIC-IV v2.2, all ED encounters with ≥2 distinct vital sign timestamps. Six target vitals by LOINC code:

- Body Temperature (`8310-5`)
- Heart Rate (`8867-4`)
- Respiratory Rate (`9279-1`)
- Oxygen Saturation (`2708-6`)
- Systolic Blood Pressure (`8480-6`)
- Diastolic Blood Pressure (`8462-4`)

### 2.2. The Declarative Analysis Framework

Database-first methodology using DuckDB. Raw data registered as SQL views; all transformations expressed as layered SQL queries. Python (pandas, matplotlib) for orchestration and visualization.

### 2.3. Study Phases

1. **Phase 1:** Data integrity and value distribution
2. **Phase 2a:** Sparsity and missingness analysis
3. **Phase 2b:** Missingness mechanism analysis (MCAR tests, correlation, conditional distributions)
4. **Phase 3:** Temporal and sequential characterization
5. **Phase 4:** Comparative analysis (6 vs 5 vitals)

### 2.4–2.8. Detailed Methods

Phase 1 validates physiological ranges and unit consistency. Phase 2a quantifies timestamp completeness and identifies systematic missingness. Phase 2b applies Chi-square independence tests, missingness correlation matrices, conditional distribution tests (T-test, KS-test), and temporal pattern analysis. Phase 3 computes time deltas via `LAG()` window functions and sequence lengths. Phase 4 runs parallel analyses for both vital sign configurations.

---

## 3. Results

### 3.1. Cohort Profile

**10,996,821** vital sign measurements across **425,087** encounters from **205,504** patients. All measurements within physiologically plausible ranges.

### 3.2. The Data Sparsity Landscape

**93.3%** of timestamps contain ≥5 of 6 vitals. 65.9% are fully complete (all 6), 27.4% near-complete (5 of 6).

![[assets/figures/fig01_vitals_per_timestamp_distribution.png]]
*Figure 1: Distribution of vitals per timestamp.*

**Systematic missingness:** In near-complete timestamps, **Body Temperature accounts for 90.1% of missing values.** SpO2 accounts for 8.2%; all others < 2%.

![[assets/figures/fig02_missing_vital_breakdown.png]]
*Figure 2: Missing vital breakdown in near-complete timestamps.*

### 3.3. Missingness Mechanism Analysis

**MCAR Test:** Chi-square = **97,562.66**, p < 0.001. **MCAR REJECTED.** Temperature missingness is systematic.

**Missingness Correlation:** Weak (0.232) between temperature and other vitals. Other vitals are highly inter-correlated — recorded together from continuous monitors.

![[assets/figures/fig03_missingness_correlation_matrix.png]]
*Figure 3: Missingness correlation matrix.*

**Conditional Distribution Tests:** All 5 other vitals show statistically significant value differences when temperature is present vs. absent (p < 0.05).

**Temporal Patterns:** Day hours 70.2% presence vs. night hours 66.0% — follows clinical workflow patterns.

![[assets/figures/fig09_temporal_patterns_hour_of_day.png]]
*Figure 4: Vital sign presence by hour of day.*

**Median Time Delta Per Vital:** Temperature 145 min vs. 88-96 min for others — measured less frequently.

![[assets/figures/fig10_statistical_comparison_temp_presence.png]]
*Figure 5: Statistical comparison of temperature presence patterns.*

### 3.4. Comparative Analysis: 6 vs 5 Vitals

| Metric | 6 Vitals | 5 Vitals | Improvement |
|--------|----------|----------|-------------|
| Complete timestamps | 1,260,313 | 1,731,513 | **+37%** |
| Completeness rate | 65.9% | 90.6% | **+24.7 pp** |
| Usable time deltas | 843,575 | 1,312,375 | **+56%** |

![[assets/figures/fig08_completeness_comparison_5v_6v.png]]
*Figure 6: Completeness comparison between configurations.*

### 3.5. Temporal Irregularity

| Percentile | 6 Vitals (min) | 5 Vitals (min) | Improvement |
|------------|----------------|----------------|-------------|
| 25th | 70 | 37 | -47% |
| **50th** | **162** | **105** | **-35%** |
| 75th | 261 | 189 | -28% |

![[assets/figures/fig11_time_delta_distribution_5v.png]]
*Figure 7: Time delta distribution (5 vitals).*

![[assets/figures/fig12_avg_delta_by_position.png]]
*Figure 8: Average delta by observation position.*

### 3.6. Sequence Length

| Metric | 6 Vitals | 5 Vitals |
|--------|----------|----------|
| Unusable (0-1 timestamps) | 13.6% | **9.0%** |
| Usable (≥2 timestamps) | 86.4% | **91.0%** |
| Mean sequence length | 3.3 | ~4.5 |

![[assets/figures/fig16_sequence_length_distribution_5v.png]]
*Figure 9: Sequence length distribution (5 vitals).*

![[assets/figures/fig17_timestep_coverage_comparison.png]]
*Figure 10: Timestep coverage comparison.*

---

## 4. Discussion

### 4.1. Hypothesis Revised

**With 6 vitals:** Unsuitability confirmed — 162-min median delta and 3.3 mean sequence length violate RNN assumptions.

**With 5 vitals:** Substantially improved — 105-min median delta, +56% usable data, 91% encounter usability.

### 4.2. The Case for Excluding Temperature

1. **MCAR rejected** (χ² = 97,562.66, p < 0.001)
2. **Weak missingness correlation** (0.232) — different recording schedule
3. **Conditional distribution differences** — all 5 vitals significantly different when temperature present vs. absent
4. **Clinical rationale** — intermittent spot-check vs. continuous monitors
5. **Data quality impact** — +37% timestamps, +56% deltas, -35% median gap

### 4.3. Reframing: State Transitions vs. Time-Series

The data is better conceptualized as a **discrete sequence of multi-dimensional states** rather than an irregularly sampled continuous signal. Each observation is a rich physiological state vector; the value lies in modeling transitions between states.

### 4.4. Modeling Recommendations

**For LSTM with 5 vitals:** Use variable-length sequences with time-since-last-measurement as an explicit feature (recommended), or fixed 120-180 min timesteps, or time-aware architectures (T-LSTM).

**Alternative approaches:** Markov models (excellent fit for state transitions, robust to irregular sampling) and feature-based classifiers (XGBoost/LightGBM on encounter-level features — often a strong baseline).

### 4.5. Limitations

- Focused on ED vital signs; patterns may differ in ICU/ward
- Temperature exclusion may not suit fever-specific prediction tasks

---

## 5. Conclusion

### Executive Summary

| Question | Finding |
|----------|---------|
| Is temperature missingness random? | **No** (MCAR rejected, p < 0.001) |
| Should we exclude temperature? | **Yes** for initial LSTM analysis |
| How much data do we gain? | **+37%** timestamps, **+56%** time deltas |
| Temporal resolution improvement? | **35%** (162 → 105 min median) |
| Recommended approach? | Variable-length sequences with time-since-last feature |

**The path forward: use 5 vital signs, embrace the data's event-driven nature, and let rigorous EDA guide model selection.**

---

## References

[1] Rajkomar, A., et al. (2019). Machine Learning in Medicine. *NEJM*, 380(14), 1347-1358.
[2] Choi, E., et al. (2016). Doctor AI. *JMLR*, 56, 301-318.
[3] Johnson, A., et al. (2023). MIMIC-IV (v2.2). *PhysioNet*.
[4] Johnson, A. E. W., et al. (2023). MIMIC-IV-ED. *Scientific Data*.
[5] Baytas, I., et al. (2017). Patient Subtyping via Time-Aware LSTM Networks. *KDD*.
