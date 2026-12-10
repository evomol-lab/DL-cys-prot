# Benchmarking Deep-Learning Tools for Cysteine Protease–Cystatin Complex Prediction

This repository contains the datasets (`.csv`) and data analysis scripts supporting the study (provisional title):

***Performance of Deep-Learning Models in Structure and Interaction Prediction of Cysteine Protease–Cystatin Complexes***

Joao Vítor Santos de França (UFRN), Thalles Barbosa Grangeiro (UFC) e João Paulo M. S. Lima (UFRN).

## Overview

Deep learning-based tools have transformed structural biology, but accurately predicting dynamic protein–protein interfaces remains a challenge. This study evaluated and compared the performance of **AlphaFold 2**, **AlphaFold 3**, and **Boltz** in three-dimensional modeling and in recovering molecular interactions between cysteine proteases and their inhibitors from the cystatin superfamily.

Using crystallographic reference structures deposited in the Protein Data Bank (PDB), predictions were performed in triplicate across all three platforms, assessing:
* Global geometric fidelity;
* Internal confidence metrics;
* Influence of reference crystallographic quality;
* Reconstruction of residue interaction networks (RINs) and critical points of structural flexibility.

**Keywords:** Cystatins; Cysteine proteases; Deep learning; Structural prediction; Residue interaction networks.

---

## Repository Scope & Structure

> **Note:** To keep the repository lightweight and focused on reproducibility, **only processed `.csv` datasets and analysis/plotting scripts are hosted here**. Raw PDB/mmCIF prediction outputs are excluded from version control.

```text
.
├── data/                   # Processed CSV tables (structural metrics, confidence scores, RIN data)
├── scripts/                # Analysis and figure generation scripts
├── requirements.txt        # Python dependencies
└── README.md
