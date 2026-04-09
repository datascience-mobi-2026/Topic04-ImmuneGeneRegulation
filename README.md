# Topic 04: Decoding Gene Regulatory Landscapes of Immune Cells with Paired ATAC-seq and RNA-seq Data

### Project Overview and Guidelines

- [Introduction](#introduction)
- [Learning Objectives](#learning-objectives)
- [Work Plan](#work-plan)
- [Description of Datasets](#description-of-datasets)
- [Literature Review](#literature-review)
- [How to Structure Your Project](#how-to-structure-your-project)
  - [Project Proposal](#project-proposal)
  - [Project Requirements](#project-requirements)

### Supervisor

Dr. Alexander Sasse — [a.sasse@zmbh.uni-heidelberg.de](mailto:a.sasse@zmbh.uni-heidelberg.de)

---

## Introduction

Differential gene expression enables multicellular organisms to derive distinct cell types and tissues from the same genome. Gene expression is controlled by interconnected transcriptional and post-transcriptional regulatory processes involving thousands of regulatory factors, forming complex but robust gene-regulatory networks (GRNs) across time and space [(Ramirez et al., 2017)](#1).

At the transcriptional level, **cis-regulatory elements (CREs)** are genomic regions that can be bound by regulatory factors to control nearby or distal genes. In **promoter sequences** — roughly defined as the regions flanking the transcription start site (TSS) — transcription factors (TFs) recognize specific sequence patterns (motifs) and recruit chromatin remodelers and RNA polymerase II (Pol-II) complexes to initiate transcription. Higher eukaryotes additionally rely on distal CREs called **enhancers**, which are located upstream or downstream of the TSS, often within introns or at considerable genomic distance. Enhancers interact with promoters to facilitate or fine-tune transcription initiation. The combinatorial interplay between multiple CREs generates the complex transcriptional dynamics required for proper development and cell differentiation.

**RNA-seq** revolutionized transcriptomics by enabling unbiased, high-throughput quantification of gene expression across the entire transcriptome. It has been widely applied in cell differentiation studies, disease research, and functional genomics. However, RNA-seq alone does not reveal the upstream regulatory mechanisms that drive transcription — for that, we need to measure chromatin accessibility.

Chromatin accessibility determines which regulatory regions are physically available for TF binding and transcriptional activation. Early techniques such as DNase-seq and ChIP-seq provided valuable information on chromatin states and TF occupancy but required large numbers of input cells and labor-intensive protocols. The development of **ATAC-seq** (Assay for Transposase-Accessible Chromatin using sequencing) in 2013 offered a more efficient and scalable alternative [(Buenrostro et al., 2013)](#2). ATAC-seq uses a hyperactive Tn5 transposase that preferentially inserts sequencing adapters into open chromatin regions, enabling high-resolution mapping of active regulatory elements — including promoters and enhancers — with far fewer input cells. ATAC-seq also permits inference of nucleosome positioning and TF binding dynamics [(Hu et al., 2025)](#4).

By **integrating ATAC-seq with RNA-seq**, researchers can directly link changes in chromatin accessibility to transcriptional output, providing mechanistic insight into gene regulation [(Yan et al., 2020)](#5). This paired approach has been applied across many biological contexts: identifying tumor-specific regulatory elements in cancer [(Corces et al., 2018)](#6), mapping lineage-specific enhancers during development [(Cusanovich et al., 2018)](#7), and characterizing immune cell activation and differentiation [(Yoshida et al., 2019](#8); [Calderon et al., 2019](#9)). By jointly analyzing open chromatin regions and gene expression profiles, researchers can reconstruct the regulatory networks that define and distinguish cell states.

<div style="text-align: center">
  <img src="Abstract.png" alt="Visual Abstract (from Yoshida et al. 2019)" width="60%" />
  <p><b>Fig. 1.</b> Analyzing the interplay of cis-regulatory elements during mouse immune cell differentiation (Yoshida et al., 2019).</p>
</div>

---

## Learning Objectives

By the end of this project, you will be able to:

1. **Assess and clean** multi-modal genomics datasets (ATAC-seq and RNA-seq) by applying quality control metrics, identifying technical biases, and making principled decisions about filtering and normalization.
2. **Characterize chromatin accessibility landscapes** across immune cell types by quantifying signal variability, distinguishing regulatory element classes (promoters vs. enhancers), and relating accessibility to genomic features such as distance to the TSS.
3. **Apply unsupervised learning methods** — including hierarchical clustering, k-means, and dimensionality reduction — to identify structure in high-dimensional chromatin and expression data.
4. **Integrate chromatin accessibility with gene expression** by using correlation analysis and regression models to associate CREs with their target genes, and to distinguish activating from repressing regulatory elements.
5. **Interpret biological results** in the context of immune cell identity and differentiation, with a focus on your assigned cell lineage.
6. *(Voluntary)* **Infer transcription factor activity** by combining TF motif information, changes in chromatin accessibility, and TF expression data.

---

## Work Plan

In this project, you will investigate the transcriptional regulatory landscape of immune cells using paired ATAC-seq and RNA-seq measurements across 90 immune cell types. The goal is to classify regulatory mechanisms controlling gene expression and understand how CREs orchestrate transcriptional changes during differentiation. Two overarching biological questions guide the analysis:

- How do cis-regulatory landscapes differ between lineage-related cell types to establish cellular identity?
- How do changes in CRE activity program the differentiation cascade within cell lineages?

Each group will focus on a specific immune cell lineage:

| Group   | Cell Lineage                  |
| ------- | ----------------------------- |
| Group 1 | B cells                       |
| Group 2 | αβT & T.act cells             |
| Group 3 | αβT & γδT cells               |
| Group 4 | ILC cells                     |
| Group 5 | Myeloid, monocytes & DC cells |

---

### Part 1 — Chromatin Landscape: Differences and Similarities Across Immune Cells

**1.1 Quality Control**
- Is the chromatin signal within cells experimentally biased? Does the signal (mean, median, std) depend on sequencing depth, number of input cells, or other QC metrics?
- Should any cell types be excluded from downstream analysis, or is additional normalization required?

**1.2 Signal Variability Across CREs**
- Should any peaks be filtered out due to insufficient signal?
- Do promoters exhibit a distinct accessibility signature compared to enhancers?
- Is there a relationship between accessibility signal and distance to the TSS?
- Do intronic enhancers differ in signal from intergenic enhancers?

**1.3 Cell Type Clustering**
- Do related cell types cluster together based on their ATAC-seq signal?
- Does the clustering recapitulate known lineage relationships?
- Which similarity metric best captures the structure of the data in a hierarchically clustered heatmap?

**1.4 CRE Classification**
- Can CREs be grouped into distinct classes based on signal level and cross-cell variability? Within all cell types or lineage specific?
- Can you visualize the accessibility behavior of each CRE cluster?
- Can you identify cell-lineage-specific CRE clusters? What distinguishes them — when are they active, and for how long?

---

### Part 2 — Linking Chromatin Accessibility to Gene Expression

**2.1 Consistency Between Modalities**
- Does clustering of the gene expression matrix produce the same cell type relationships as the ATAC-seq clustering?

**2.2 Gene Expression Patterns**
- Can genes be grouped into clusters based on their expression profiles across cell types?
- Can you identify a lineage-specific gene set for your assigned cell type?
- Are there subclusters of particular biological interest?

**2.3 CRE–Gene Association via Correlation**
- Can correlation analysis combined with genomic distance be used to link ATAC-seq peaks to genes?
- Where are associated CREs located relative to the TSS? Where is the density of associations highest?
- How many CREs are typically associated with a single gene?
- Is every promoter associated with its own gene — or are some promoters associated with other genes?
- What is the closest associated CRE for a given gene? Are there CREs associated with multiple genes?

**2.4 CRE–Gene Association via Regression**
- How much variance in gene expression can a regression model explain per gene?
- How do regression coefficients change when the model is fit on your lineage alone versus all cell types?
- Which CREs drive expression of your lineage-specific genes?
- How do regression-based associations differ from simple correlation-based associations?
- Can you distinguish activating from repressing CREs based on the sign of their regression coefficients?
- How many genes are primarily regulated by a repressive CRE? Can promoters act repressively?
- Where are repressing CREs located relative to activating CREs?
- Are there CREs that repress one gene but activate another?
- Does CRE clustering change when the direction of effect on gene expression is incorporated?

---

### Part 3 — *(Voluntary)* Transcription Factor Activity

Can information about TF motif matches, changes in ATAC-seq signal, and changes in TF gene expression be combined to associate specific TFs with the regulation of individual peaks, peak clusters, and target genes?
- Which TFs are most important for your assigned cell lineage?

---

## Description of Datasets

The data can be visualized interactively in the UCSC Genome Browser via: [http://rstats.immgen.org/Chromatin/chromatin.html](http://rstats.immgen.org/Chromatin/chromatin.html)

Download the datasets for your analysis here:

| Dataset                                                      | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [Processed ATAC-seq data and called peaks](https://sharehost.hms.harvard.edu/immgen/ImmGenATAC18_AllOCRsInfo.csv) | Open chromatin regions (OCRs) with accessibility scores across cell types |
| [Processed RNA-seq data](https://www.cell.com/cms/10.1016/j.cell.2018.12.036/attachment/4392da81-c56e-471a-b1df-0e72f03ecd77/mmc2.csv) | Gene expression profiles across immune cell types            |
| [QC metrics for ATAC-seq samples](https://www.cell.com/cms/10.1016/j.cell.2018.12.036/attachment/e5df7329-d77d-40b3-a03a-34bdbe4b402c/mmc1.xlsx) | Summary of immune cell populations and sequencing QC statistics |
| [Gene annotations (mm10)](http://hgdownload.cse.ucsc.edu/goldenPath/mm10/database/refFlat.txt.gz) | Transcript, coding, and exon start/end positions             |
| [ChromVAR TF motif associations *(voluntary)*](https://sharehost.hms.harvard.edu/immgen/ImmGenATAC18_AllTFmotifsInOCRs.txt) | TF motif scores for all OCRs                                 |

> **Note on the gene annotation file:** Columns are: Gene Name, Transcript Name, Chromosome, Strand, 5′ Transcript Start, 3′ Transcript End, Coding Region Start, Coding Region End, Exon Count, Exon Starts, Exon Ends. Use the Strand column to correctly determine the TSS for each gene.

---

## Literature Review

- <a id="1"></a>**Ramirez et al., 2017** — Ramirez, R. N., et al. Dynamic Gene Regulatory Networks of Human Myeloid Differentiation. *Cell Systems, 4*(4), 416–429. [https://doi.org/10.1016/j.cels.2017.03.005](https://doi.org/10.1016/j.cels.2017.03.005)

- <a id="2"></a>**Buenrostro et al., 2013** — Buenrostro, J. D., et al. Transposition of native chromatin for fast and sensitive epigenomic profiling of open chromatin, DNA-binding proteins and nucleosome position. *Nature Methods, 10*(12), 1213–1218. [https://doi.org/10.1038/nmeth.2688](https://doi.org/10.1038/nmeth.2688)

- <a id="4"></a>**Hu et al., 2025** — Hu, Y., et al. Multiscale footprints reveal the organization of cis-regulatory elements. *Nature, 638*, 779–786. [https://doi.org/10.1038/s41586-024-08443-4](https://doi.org/10.1038/s41586-024-08443-4)

- <a id="5"></a>**Yan et al., 2020** — Yan, F., et al. From reads to insight: a hitchhiker's guide to ATAC-seq data analysis. *Genome Biology, 21*, 22. [https://doi.org/10.1186/s13059-020-1929-3](https://doi.org/10.1186/s13059-020-1929-3)

- <a id="6"></a>**Corces et al., 2018** — Corces, M. R., et al. The chromatin accessibility landscape of primary human cancers. *Science, 362*(6413), eaav1898. [https://doi.org/10.1126/science.aav1898](https://doi.org/10.1126/science.aav1898)

- <a id="7"></a>**Cusanovich et al., 2018** — Cusanovich, D. A., et al. The cis-regulatory dynamics of embryonic development at single-cell resolution. *Nature, 555*(7697), 538–542. [https://doi.org/10.1038/nature25981](https://doi.org/10.1038/nature25981)

- <a id="8"></a>**Yoshida et al., 2019** — Yoshida, H., et al. The cis-Regulatory Atlas of the Mouse Immune System. *Cell, 176*(4), 897–912. [https://doi.org/10.1016/j.cell.2018.12.036](https://doi.org/10.1016/j.cell.2018.12.036)

- <a id="9"></a>**Calderon et al., 2019** — Calderon, D., et al. Landscape of stimulation-responsive chromatin across diverse human immune cells. *Nature Genetics, 51*(10), 1494–1505. [https://doi.org/10.1038/s41588-019-0505-9](https://doi.org/10.1038/s41588-019-0505-9)

---

## How to Structure Your Project

### Project Proposal

Your first deliverable is a **project proposal** that includes:

- A brief literature review situating this dataset in the field
- The specific questions your group plans to address
- An approximate timeline

You will present the proposal in a **10-minute presentation + 5-minute discussion**, scheduled three weeks after the start of the semester.

---

### Project Requirements

Your final project **must** include each of the following analytical components. If you work through the questions in the Work Plan above, you will naturally cover all of them.

| Component                                 | Examples                                                     |
| ----------------------------------------- | ------------------------------------------------------------ |
| **Descriptive statistics**                | Signal distributions, summary tables, QC metrics             |
| **Data visualization**                    | Heatmaps, scatter plots, genome-track-style plots            |
| **Dimensionality reduction & clustering** | PCA, hierarchical clustering, k-means                        |
| **Statistical testing**                   | t-tests, proportion tests, permutation tests (e.g. differential gene expression analysis) |
| **Linear regression**                     | Univariate or multivariate association of CREs with gene expression |

#### Data Cleanup

Before any analysis, explore and clean each dataset. This includes:

- Removing or imputing missing values
- Filtering low-signal peaks or low-variance features
- Identifying and addressing potential batch effects
- Removing technical outlier samples (only when there is a clear technical justification)
- Ensuring correct data types (numeric values encoded as numbers, categorical variables handled appropriately)
- Re-ordering rows and columns in meaningful ways to aid interpretation

> Note: both data sets have already been extensively cleaned and filtered before publication. 

#### Data Exploration

With clean data in hand, perform exploratory data analysis to understand the structure of each dataset:

- Examine the overall distribution of signals across samples and features
- Visualize distributions and spot anomalies
- Explore inter-dependencies and correlations between samples or features of interest
- Test informal hypotheses (e.g., is a given signal higher in one condition than another?)

#### Dimensionality Reduction

You are working with high-dimensional matrices where features greatly outnumber observations. Use dimensionality reduction to make this tractable:

- Apply methods to reduce the feature space and visualize the data
- Cluster samples to reveal groups of similar and dissimilar cell types
- Assess how well biologically meaningful groups separate under different feature sets

#### Data Modelling

Use linear regression to quantify relationships between variables — for instance, to predict gene expression from chromatin accessibility at associated CREs — and to interpret which features drive the relationship.
