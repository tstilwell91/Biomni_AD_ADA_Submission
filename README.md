# Microglia Transcriptional Dysregulation in Alzheimer's Disease
### Pathway Enrichment, GWAS Risk Gene Overlap, and Cross-Dataset Consistency

This project explores transcriptional dysregulation in **microglia from Alzheimer's disease (AD) brains** using published single-cell RNA-seq datasets.  
The analysis integrates **pathway enrichment**, **genetic risk loci**, and **cross-dataset consistency** to identify robust transcriptional signals in AD microglia.

The workflow was executed using the **Biomni Phylo platform**, which provides AI-assisted scientific analysis agents capable of orchestrating bioinformatics workflows.

---

# Overview

Microglia are the primary immune cells of the central nervous system and play a central role in Alzheimer's disease pathology.

This project:

1. Extracts **microglia differential expression (DEG) signatures** from published human AD single-cell datasets.
2. Performs **pathway enrichment analysis** on microglial DEGs.
3. Integrates **Alzheimer's disease GWAS risk loci** with transcriptional signatures.
4. Evaluates **directional consistency of risk genes across independent cohorts**.

The goal is to identify **robust transcriptional–genetic convergence points** across AD studies.

---

# Datasets

Three independent human AD single-cell RNA-seq studies were analyzed:

| Study | Year | Journal |
|------|------|------|
| Mathys et al. | 2019 | Nature |
| Zhou et al. | 2020 | Nature Medicine |
| Morabito et al. | 2021 | Nature Genetics |

Microglial DEGs were extracted from each dataset and analyzed independently before integrating results across studies.

---

# Analysis Workflow

## 1. Differential Expression
Microglia DEGs were extracted from each dataset (AD vs control).

## 2. Pathway Enrichment
Over-representation analysis (ORA) was performed using:

- Hallmark gene sets
- Reactome pathways
- Gene Ontology Biological Processes

Enriched pathways were grouped into three biological buckets:

- **Innate immune / inflammatory signaling**
- **Antigen presentation (MHC-II)**
- **Metabolic / lipid programs**

## 3. GWAS Risk Gene Integration
A curated list of **17 Alzheimer's disease GWAS risk genes** was intersected with microglia DEGs to identify genes linking genetic risk to transcriptional dysregulation.

## 4. Cross-Dataset Directional Consistency
For each GWAS gene detected as a DEG, the direction of expression change (log2FC) was compared across datasets to determine whether dysregulation is **consistent or cohort-dependent**.

---

# Key Findings

### Innate immune programs dominate AD microglial dysregulation
Across datasets, **30–71% of enriched pathways** correspond to innate immune and inflammatory signaling.

### Antigen presentation signals are present but secondary
MHC-II and antigen presentation pathways appear most strongly in the Morabito dataset, suggesting **context-dependent microglial immune activation**.

### Robust transcriptional–genetic convergence occurs at APOE and TREM2
Among the 17 AD GWAS risk genes examined, **only APOE and TREM2 show consistent upregulation across independent cohorts**, identifying them as the strongest convergence points between genetic risk and transcriptional dysregulation.

### Discordant GWAS genes suggest microglial substate heterogeneity
Several genes (e.g., **SORL1, INPP5D, HLA genes**) show opposite directions across cohorts, likely reflecting differences in microglial activation states rather than simple disease effects.

---

# Summary Figure

The integrated analysis is summarized in the figure below.

![AD Microglia Summary](figures/AD_microglia_summary_figure.png)

Panel A shows pathway enrichment distribution across datasets.  
Panel B maps GWAS risk genes detected in microglia DEGs.  
Panel C highlights transcriptional–genetic convergence across cohorts.

---

# Biomni Workflow

This analysis was executed using the **Biomni Phylo platform**.

Attempts were made to reproduce the workflow locally using **Biomni-Lite**:

- The **AD1 Alzheimer’s disease agent** currently requires **Anthropic Claude models**.
- The **A1 general research agent** produced repeated errors due to missing tool dependencies.
- After installing required tools, several runs still produced **500 server errors** during tool execution.

Because of these issues, the final analysis was completed using the **Biomni Phylo hosted environment**.

Future work will revisit local execution once:

- Biomni-Lite dependencies stabilize
- access to the **ADDI Alzheimer’s Disease Workbench** becomes available (workspace request pending)

---

# Repository Structure

```
figures/
    AD_microglia_summary_figure.png
    AD_microglia_summary_figure.svg
    microglia_pathway_buckets.png
    microglia_pathway_buckets.svg
    gwas_directional_consistency.png
    gwas_directional_consistency.svg

results/
    microglia_pathway_bucket_summary.csv
    gwas_genes_in_microglia_DEGs.csv
    gwas_directional_consistency.csv

notebooks/
    execution_trace.ipynb

docs/
    biomni_workflow_prompts.txt
```

---

# References

Mathys et al., 2019 — Nature  
Zhou et al., 2020 — Nature Medicine  
Morabito et al., 2021 — Nature Genetics  

Major AD GWAS studies:

- Bellenguez et al., 2022  
- Wightman et al., 2021  
- Kunkle et al., 2019  
- Lambert et al., 2013  
