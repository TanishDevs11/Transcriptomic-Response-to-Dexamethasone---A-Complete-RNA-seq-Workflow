# Transcriptomic-Response-to-Dexamethasone-A-Complete-RNA-seq-Workflow Using the Airway Dataset

This repository contains a fully reproducible RNA-seq analysis workflow implemented in R, using the **airway** dataset from Bioconductor. The analysis replicates the transcriptional response to dexamethasone originally described by Himes et al. (2014).  
The workflow covers dataset loading, metadata exploration, QC procedures, PCA, sample-to-sample distance analysis, normalization, and preparation for differential expression analysis.

---

## 📘 Citation: Research Paper

**Himes BE, Jiang X, Wagner P, Hu R, Wang Q, Klanderman B, Whitsett JA, Tantisira KG, Weiss ST.**  
*"RNA-Seq Transcriptome Profiling Identifies CRISPLD2 as a Glucocorticoid Responsive Gene in Human Airway Epithelial Cells."*  
**PLoS One. 2014 Jun 13;9(6):e99625.**  
DOI: 10.1371/journal.pone.0099625  
PubMed: https://pubmed.ncbi.nlm.nih.gov/24926665/

---

## 📦 Citation: Dataset (Bioconductor)

**Airway RNA-seq Dexamethasone Dataset**  
Available via the Bioconductor **airway** package:  
https://bioconductor.org/packages/airway

Dataset created by: Himes et al., 2014  
Bioconductor package authors:  
*Dan Tenenbaum, Sean Davis, Valerie Obenchain, Martin Morgan*

If you use this dataset, cite both the **airway package** and the original **Himes et al., 2014** publication.

---

## 📂 Contents of This Repository

- `airway_pipeline.R` — R script containing all steps completed so far  
- `README.md` — documentation and citations  
- `.gitignore` — keeps the repo clean  

(Plots and additional scripts may be added as the pipeline progresses.)

---

## 🔬 Workflow Overview

The current analysis includes:

- Loading the airway dataset  
- Metadata and sample structure exploration  
- Library size QC  
- Raw count distribution (log10 boxplots)  
- Variance stabilizing transformation (VST)  
- PCA and interpretation  
- Sample-to-sample distance heatmap  
- Preparation for DESeq2 normalization and differential expression

---

## 📄 License

This project is released under the **MIT License**, applying only to the code and documentation authored in this repository.  
The **airway data** and **original research article** remain under the copyright of their respective authors.

---

## 👤 Author

**Tanish**  
B.Sc. Biotechnology  
GitHub: *https://github.com/TanishDevs11*

