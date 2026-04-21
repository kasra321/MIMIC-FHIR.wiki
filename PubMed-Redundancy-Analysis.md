<!--
title: "Appendix: PubMed Redundancy Analysis"
description: Embedding-based clustering of MIMIC-IV literature to quantify research redundancy in data transformations
tags: [report]
created: "2026-04-20"
-->

# Appendix: PubMed Redundancy Analysis

> **Notebook:** [`notebooks/pubmed_redundancy_analysis.ipynb`](../notebooks/pubmed_redundancy_analysis.ipynb)
> **Module:** [`src/pubmed/clustering.py`](../src/pubmed/clustering.py)

## Motivation

A key claim of this project is that MIMIC-IV researchers repeatedly implement the same data transformations. To quantify this, we analysed 1,615 PubMed abstracts published on MIMIC-IV between 2025 and 2026.

## Method

1. **Fetch** — abstracts retrieved via the PubMed API (`metapub`)
2. **Extract** — structured fields (methodology, outcome metric, disease area, data transforms) extracted per article using Gemini LLM
3. **Embed** — per-field sentence embeddings (`all-MiniLM-L6-v2`) with combined vector representation
4. **Cluster** — optimal _k_ via silhouette score, hierarchical agglomerative clustering

## Key Finding

**96.9%** of outcome-based MIMIC-IV research relies on identical categories of data transformations, reinforcing the case for a shared, declarative gold layer.

## Figures

_(See executed notebook for dendrograms, t-SNE scatter, similarity heatmap, and per-cluster summary table.)_

---

_Full analysis details and reproducible code are in the notebook. This page serves as a navigational placeholder for the wiki._
