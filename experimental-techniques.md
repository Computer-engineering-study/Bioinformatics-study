# 🧬 Experimental Techniques — How We Investigate Biology

> **Every biological question needs an experiment. Every experiment produces evidence. Bioinformatics turns that evidence into knowledge.**

## 🎯 What is this page about?

Molecular biology uses different experimental techniques to investigate DNA, RNA, proteins, gene expression, and gene regulation.

Some experiments measure the amount of a molecule, some identify molecular interactions, and others investigate the function of genes.

Understanding these techniques is essential for bioinformatics because most biological datasets originate from laboratory experiments.

This page connects three important questions:

1. **What does the experiment measure?**
2. **What biological question can it answer?**
3. **What information does it provide for computational analysis?**

---

## 1. The major categories of experimental techniques

| Category | What it investigates | Examples |
|---|---|---|
| Genomics | DNA sequences and genetic variations | WGS, WES, Sanger sequencing |
| Transcriptomics | RNA molecules and gene expression | RNA-seq, microarray, qPCR |
| Epigenomics | DNA methylation and chromatin regulation | ChIP-seq, ATAC-seq, CUT&Tag |
| Proteomics | Protein abundance and interactions | Western blot, ELISA, Mass Spectrometry |
| Chromatin organization | 3D structure and DNA interactions | Hi-C, HiChIP |
| Single-cell biology | Molecular differences between individual cells | scRNA-seq, scATAC-seq |
| Functional genomics | Gene function and regulatory mechanisms | CRISPR, RNAi, reporter assays |
| RNA-protein interactions | Interactions between RNA and proteins | RIP-seq, CLIP-seq |

---

## 2. Top 30 commonly used experimental techniques

The following techniques are widely used in molecular biology, genomics, cancer research, and bioinformatics. Their order is an approximate learning-priority ranking, not a strict publication-frequency ranking.

### A. DNA and genomics

| # | Technique | Definition |
|---|---|---|
| 1 | PCR | Polymerase Chain Reaction — amplifies a specific DNA sequence to produce millions of copies. |
| 2 | qPCR | Quantitative PCR — measures DNA amplification in real time. |
| 3 | Sanger Sequencing | Determines the nucleotide sequence of a specific DNA fragment using chain-termination sequencing. |
| 4 | WGS | Whole Genome Sequencing — sequences nearly the entire genome to identify genetic variations and mutations. |
| 5 | WES | Whole Exome Sequencing — sequences protein-coding regions of the genome. |
| 6 | DNA Microarray | Uses thousands of DNA probes to investigate known genetic variations or gene expression levels. |
| 7 | GWAS | Genome-Wide Association Study — identifies genetic variants statistically associated with diseases or biological traits. |

### B. RNA and gene expression

| # | Technique | Definition |
|---|---|---|
| 8 | RNA-seq | RNA Sequencing — sequences RNA molecules to identify and quantify gene expression across the transcriptome. |
| 9 | RT-PCR | Reverse Transcription PCR — converts RNA into cDNA and amplifies selected sequences. |
| 10 | scRNA-seq | Single-Cell RNA Sequencing — measures gene expression separately in individual cells. |
| 11 | RNAi | RNA Interference — reduces gene expression using small RNA molecules that target specific transcripts. |
| 12 | RIP-seq | RNA Immunoprecipitation Sequencing — identifies RNA molecules associated with a specific RNA-binding protein. |

### C. Epigenetics and gene regulation

| # | Technique | Definition |
|---|---|---|
| 13 | ChIP-seq | Chromatin Immunoprecipitation Sequencing — identifies genomic locations where a specific protein, such as a transcription factor, binds to DNA. |
| 14 | ATAC-seq | Assay for Transposase-Accessible Chromatin using Sequencing — identifies accessible chromatin regions that may contain active regulatory elements. |
| 15 | CUT&Tag | Cleavage Under Targets and Tagmentation — identifies genomic regions associated with specific proteins or histone modifications. |
| 16 | DNA Methylation Sequencing | Identifies methylated DNA regions to investigate epigenetic regulation. |
| 17 | Bisulfite Sequencing | Uses bisulfite conversion to distinguish methylated from unmethylated cytosines and measure DNA methylation. |

### D. Protein analysis

| # | Technique | Definition |
|---|---|---|
| 18 | Western Blot | Detects specific proteins using antibodies and estimates their relative abundance and molecular weight. |
| 19 | ELISA | Enzyme-Linked Immunosorbent Assay — detects and quantifies specific proteins or other molecules using antibodies. |
| 20 | Co-IP | Co-Immunoprecipitation — investigates protein-protein interactions by isolating a target protein and its associated partners. |
| 21 | Mass Spectrometry | Identifies and quantifies proteins or peptides based on their mass-to-charge ratios. |

### E. Cellular and functional biology

| # | Technique | Definition |
|---|---|---|
| 22 | Flow Cytometry | Measures cellular characteristics using fluorescence and light scattering. |
| 23 | Immunohistochemistry (IHC) | Detects specific proteins in tissue sections using antibodies. |
| 24 | Immunofluorescence (IF) | Uses fluorescent antibodies to detect specific proteins in cells or tissues. |
| 25 | FISH | Fluorescence In Situ Hybridization — uses fluorescent probes to detect specific DNA or RNA sequences in cells. |
| 26 | CRISPR-Cas9 | Edits DNA at specific genomic locations to investigate or modify gene function. |
| 27 | Luciferase Reporter Assay | Measures promoter or enhancer activity using a light-producing reporter protein. |
| 28 | EMSA | Electrophoretic Mobility Shift Assay — detects protein binding to specific DNA or RNA sequences through changes in electrophoretic mobility. |

### F. Chromatin interactions

| # | Technique | Definition |
|---|---|---|
| 29 | Hi-C | Investigates genome-wide physical interactions between different chromatin regions. |
| 30 | HiChIP | Identifies chromatin interactions associated with a particular protein or histone modification. |

---

## 3. Quick comparison — Which experiment answers which question?

This is one of the most important sections for understanding scientific papers.

| Biological question | Experimental technique |
|---|---|
| Which genes are expressed? | RNA-seq |
| Which genes are differentially expressed? | RNA-seq + differential expression analysis |
| How much does a particular gene express? | qRT-PCR |
| Which genes are expressed in individual cells? | scRNA-seq |
| Which genomic regions are accessible? | ATAC-seq |
| Where does a transcription factor bind? | ChIP-seq |
| Where are specific histone modifications located? | ChIP-seq / CUT&Tag |
| Where are DNA methylation sites? | WGBS / RRBS |
| Which enhancers are functionally active? | STARR-seq / MPRA |
| Which promoter regulates a gene? | Reporter assay / CRISPRi |
| Do two DNA regions physically interact? | 3C / Hi-C |
| Do enhancers interact with promoters? | Hi-C / Capture-C / HiChIP |
| Which proteins interact with each other? | Co-IP / Y2H |
| Which proteins bind to RNA? | RIP-seq / CLIP-seq |
| Which RNA molecules interact with a protein? | RIP-seq / CLIP-seq |
| What proteins are present in a sample? | Mass spectrometry |
| How much of a particular protein exists? | Western blot / ELISA |
| What happens when a gene is disabled? | CRISPR knockout |
| What is the activity of a promoter? | Luciferase reporter assay |
| What happens to gene expression after treatment? | RNA-seq / qRT-PCR |
| What happens to cellular metabolism? | Metabolomics / LC-MS |
| Where is a specific RNA located in tissue? | FISH / RNAscope |

### Understanding the differences between three important techniques

**RNA-seq — Gene expression**

Question: Which genes are being expressed, and how much?

Output: Expression measurements for thousands of genes.

**ATAC-seq — Chromatin accessibility**

Question: Which genomic regions are accessible to regulatory proteins?

Output: Accessible genomic regions, often represented as peaks.

**ChIP-seq — Protein-DNA binding**

Question: Where does a particular transcription factor or histone modification occur in the genome?

Output: Genomic binding regions, often represented as peaks.

An important distinction: ATAC-seq measures accessibility, not direct transcription factor binding. ChIP-seq investigates the binding or genomic association of a particular target protein.

---

## 4. How experimental techniques connect to bioinformatics

Laboratory experiments generate raw biological data. Bioinformatics processes, analyzes, and interprets these data.

| Experimental technique | Typical data | Bioinformatics application |
|---|---|---|
| RNA-seq | FASTQ reads | Alignment, quantification, differential expression |
| WGS | FASTQ reads | Genome alignment, variant calling |
| WES | FASTQ reads | Variant identification in coding regions |
| ChIP-seq | FASTQ reads | Peak calling, motif analysis |
| ATAC-seq | FASTQ reads | Peak calling, accessibility analysis |
| CUT&Tag | FASTQ reads | Protein-binding and histone-mark analysis |
| DNA microarray | Probe intensity matrix | Normalization, differential expression |
| scRNA-seq | Cell-by-gene count matrix | Clustering, cell-type identification |
| Hi-C | Contact matrix | 3D genome organization analysis |
| DNA methylation sequencing | Methylation measurements | Differential methylation analysis |
| GWAS | Genotype and phenotype data | Statistical association analysis |
| Mass spectrometry | Mass spectra | Protein identification and quantification |
| CRISPR screen | Guide RNA abundance | Functional gene screening |

### The general workflow

```text
Biological sample
       |
       v
Laboratory experiment
       |
       v
Raw experimental data
       |
       v
Quality control (QC)
       |
       v
Preprocessing
       |
       v
Alignment / Quantification
       |
       v
Statistical analysis
       |
       v
Biological interpretation
       |
       v
Scientific conclusion
```

Not every experiment follows exactly the same pipeline. For example, microarray data usually begin with probe intensities rather than FASTQ sequencing reads.

---

## 5. Experimental techniques in gene regulatory networks

A gene regulatory network (GRN) describes how transcription factors and regulatory elements influence gene expression.

Several experimental techniques can be combined to investigate this network.

| Network component | Experimental technique | What it reveals |
|---|---|---|
| Gene expression | RNA-seq | Expression levels of target genes |
| Transcription factor binding | ChIP-seq | TF binding locations |
| Regulatory element accessibility | ATAC-seq | Open chromatin regions |
| Histone modifications | ChIP-seq / CUT&Tag | Chromatin regulatory states |
| DNA methylation | Bisulfite sequencing | DNA methylation patterns |
| Enhancer-promoter interactions | Hi-C / HiChIP | Physical chromatin interactions |
| Regulatory function | CRISPRi / CRISPRa | Functional effects of regulatory regions |
| Promoter activity | Luciferase assay | Activity of selected promoters |

### Example: Investigating an enhancer

Suppose we want to determine whether an enhancer regulates Gene A.

1. **ATAC-seq:** Determine whether the enhancer region is accessible.
2. **ChIP-seq:** Investigate whether a transcription factor binds to this region.
3. **Hi-C or HiChIP:** Investigate whether the enhancer interacts with the promoter of Gene A.
4. **RNA-seq:** Measure Gene A expression.
5. **CRISPRi:** Suppress the enhancer and investigate whether Gene A expression changes.

Combining these experiments provides evidence about the regulatory relationship between the enhancer and Gene A.

---

## 6. Important distinctions

### PCR vs qPCR vs RT-PCR vs qRT-PCR

| Technique | Main purpose |
|---|---|
| PCR | Amplifies DNA |
| qPCR | Quantifies DNA amplification |
| RT-PCR | Converts RNA to cDNA and amplifies it |
| qRT-PCR | Converts RNA to cDNA and quantitatively measures it |

### RNA-seq vs Microarray

| Feature | RNA-seq | Microarray |
|---|---|---|
| Technology | Sequencing | Hybridization |
| Detects unknown transcripts | Potentially yes | Generally no |
| Measures gene expression | Yes | Yes |
| Requires predefined probes | No | Yes |
| Detects novel transcripts | Yes, depending on coverage and analysis | Limited |
| Output | Sequencing reads and expression counts | Probe intensity values |

### ChIP-seq vs ATAC-seq

| Feature | ChIP-seq | ATAC-seq |
|---|---|---|
| Main target | Specific protein or histone mark | Accessible chromatin |
| Antibody required | Yes | No |
| Detects TF binding | Yes, for the selected TF | Not directly |
| Detects open chromatin | Indirectly, depending on target | Yes |
| Typical output | Binding peaks | Accessibility peaks |

### CRISPR knockout vs CRISPRi vs CRISPRa

| Technique | Effect |
|---|---|
| CRISPR knockout | Disables or disrupts a gene |
| CRISPRi | Suppresses gene expression |
| CRISPRa | Activates or increases gene expression |

---

## 7. Experimental data versus computational analysis

Not every technique used in a scientific paper is a laboratory experiment.

It is important to distinguish between data-generation techniques and computational methods.

| Experimental technique | Computational analysis |
|---|---|
| RNA-seq | Differential expression analysis |
| ChIP-seq | Peak calling |
| ATAC-seq | Chromatin accessibility analysis |
| WGS | Variant calling |
| scRNA-seq | Cell clustering |
| Microarray | Expression normalization |
| Hi-C | Contact matrix analysis |
| DNA methylation sequencing | Differential methylation analysis |

### Examples of computational bioinformatics methods

- **PCA:** Principal Component Analysis — reduces dimensionality and identifies major patterns in datasets.
- **WGCNA:** Weighted Gene Co-expression Network Analysis — identifies groups of co-expressed genes.
- **DESeq2:** Statistical framework for differential expression analysis of RNA-seq count data.
- **limma:** Statistical framework for analyzing gene-expression and other high-dimensional data.
- **GSEA:** Gene Set Enrichment Analysis — determines whether predefined gene sets show coordinated expression changes.
- **BLAST:** Compares biological sequences to identify similarities.
- **STAR:** Aligns RNA-seq reads to a reference genome.
- **BWA:** Aligns DNA sequencing reads to a reference genome.
- **MACS2:** Identifies enriched genomic regions in ChIP-seq and related experiments.

---

## 8. How to choose an experiment

Before selecting an experimental technique, define the biological question.

| If your goal is... | Consider using... |
|---|---|
| Measuring gene expression | RNA-seq |
| Validating expression of a specific gene | qRT-PCR |
| Identifying DNA mutations | WGS / WES |
| Investigating transcription factor binding | ChIP-seq |
| Finding accessible regulatory elements | ATAC-seq |
| Investigating DNA methylation | Bisulfite sequencing |
| Investigating protein abundance | Western blot / ELISA |
| Investigating protein interactions | Co-IP |
| Investigating 3D chromatin interactions | Hi-C |
| Testing gene function | CRISPR-Cas9 |
| Testing enhancer activity | Luciferase assay / MPRA |
| Studying individual cell populations | scRNA-seq |

---

## 9. Final perspective

A biological experiment is not simply a way to generate data. It is a method for testing a specific biological hypothesis.

Different experiments provide different types of evidence:

- RNA-seq tells us what is expressed.
- ChIP-seq tells us where a selected protein binds.
- ATAC-seq tells us which regions are accessible.
- DNA methylation sequencing tells us about epigenetic modifications.
- Hi-C investigates the three-dimensional organization of chromatin.
- CRISPR experiments help establish functional relationships.

The strongest biological conclusions often come from combining multiple experimental techniques rather than relying on a single dataset.

> **The experiment generates the evidence. Bioinformatics analyzes the evidence. Biology explains what it means.**

---

## 🔗 Related topics in this repository

- [Central Dogma](central-dogma.md) — How information flows from DNA to RNA to proteins.
- [DNA](DNA.md) — DNA structure and function.
- [RNA](rna.md) — Different RNA molecules and their roles.
- [Transcription](transcription.md) — How RNA is produced from DNA.
- [Sequencing Technologies](sequencing-technologies.md) — How biological sequences become digital data.
- [File Formats](file-formats.md) — FASTQ, SAM, BAM, VCF, and other formats.
- [RNA-seq](rna-seq.md) — Gene expression analysis.
- [Differential Expression](differential-expression.md) — Statistical comparison of gene expression.
- [Epigenetics](epigenetics.md) — DNA methylation, histones, and chromatin regulation.
- [Systems Biology](systems-biology.md) — Gene regulatory networks and biological systems.
- [Machine Learning in Bioinformatics](machine-learning-bioinformatics.md) — Computational approaches to biological datasets.
- [Molecular Biology Techniques](molecular-biology-techniques.md) — Basic laboratory methods.

---

*Part of the Bioinformatics Learning Series — connecting experimental biology, computational analysis, and biological interpretation.*
