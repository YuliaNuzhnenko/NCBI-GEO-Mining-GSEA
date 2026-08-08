<div align="center">

# NCBI GEO Mining & GSEA Pathway Enrichment Platform

[![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)](https://r-project.org)
[![Bioconductor](https://img.shields.io/badge/Bioconductor-GEOquery-0d1117?style=flat-square)](https://bioconductor.org/packages/GEOquery/)
[![fgsea](https://img.shields.io/badge/fgsea-KEGG_MSigDB-00f0ff?style=flat-square)](https://bioconductor.org/packages/fgsea/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

An automated bioconductor pipeline for programmatic retrieval, differential expression analysis, and Gene Set Enrichment Analysis (GSEA) of public transcriptomic datasets from the NCBI Gene Expression Omnibus (GEO).

</div>


> [!NOTE]
> **Product Demonstration**: This repository serves as an architectural overview, feature documentation, and visual demonstration of the platform. Source code and underlying pipelines are maintained in private repositories for proprietary and client confidentiality purposes. Live interactive showcases are available at the [Portfolio Website](https://yulianuzhnenko.github.io/portfolio/).


---

## 🧬 Overview

Public repositories like NCBI GEO contain hundreds of thousands of transcriptomic datasets (microarray & RNA-Seq). Re-analyzing public datasets allows researchers to validate hypotheses, identify novel disease biomarkers, and evaluate pathway perturbations across independent patient cohorts.

**NCBI GEO Mining & GSEA Platform** automates public dataset re-analysis:
* Downloads series matrix files directly via GEO accession IDs (e.g. `GSE25507`).
* Performs quality control, quantile normalization, and differential expression using `limma`.
* Runs fast preranked Gene Set Enrichment Analysis (`fgsea`) against canonical MSigDB pathways (KEGG, Reactome, GO Terms, Hallmark gene sets).
* Generates publication-grade GSEA Ridge Plots, Enrichment Curves, and interactive Volcano Plots.

---

## 📷 Visualizations & Enrichment Reports

### 1. GSEA Pathway Enrichment Ridge Plot
Enriched biological pathways ranked by Normalized Enrichment Score (NES). Displays distribution of gene expression changes across disease vs. control cohorts.

![GSEA Ridge Plot](case8.png)

---

### 2. Differential Expression Volcano Plot
Annotated Volcano Plot highlighting top differentially expressed genes (DEGs) with GSEA pathway membership color overlays.

![Volcano Plot](case8_1.png)

---

## 🚀 Key Features

* **Programmatic GEO Access**: Simply input a GEO Accession Number (`GSEXXXXX`) for fully automated dataset fetch and metadata parsing.
* **Bioconductor Standard**: Uses `limma` for linear modeling and Benjamini-Hochberg FDR p-value correction.
* **Comprehensive Gene Set Databases**: Pre-loaded support for MSigDB C2 (Curated Pathways), C5 (Gene Ontology), Hallmark Gene Sets, and KEGG.
* **Publication Figures**: Automatically renders high-resolution SVG/PNG Ridge Plots, GSEA Running Score Plots, and Heatmaps via `enrichplot` and `ggplot2`.
* **Reproducible Scripts**: Generates executable R/Bioconductor scripts for client lab documentation.

---

## 📥 Input & Output Specifications

### Input
* **GEO Accession**: Valid accession ID (e.g. `GSE25507`, `GSE10072`).
* **Design Matrix**: Target contrast specification (Treatment vs. Control / Disease vs. Healthy).

### Output
* **Differential Expression Matrix**: Full gene list with $\log_2(\text{Fold Change})$, p-values, adjusted p-values (FDR).
* **GSEA Results Table**: Enriched pathways, ES, NES, p-values, and leading-edge gene lists.
* **High-Res Figures**: GSEA Ridge Plots, Volcano Plots, Heatmaps.

---

## 💻 Tech Stack & Dependencies

* **Language**: R 4.2+ / Python
* **Bioconductor Packages**: `GEOquery`, `limma`, `fgsea`, `clusterProfiler`, `enrichplot`
* **Visualization**: `ggplot2`, `ggridges`, `ComplexHeatmap`

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
