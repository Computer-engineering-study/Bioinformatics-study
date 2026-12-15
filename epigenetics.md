# 🎚️ Epigenetics — regulation without changing the code

## The big question

Every cell in your body has the **same DNA**. So why is a liver cell not a neuron?

Epigenetics is the answer: chemical marks on the DNA and its packaging that decide **which genes are readable** — without changing a single letter of the sequence.

> This is the "access control" layer on top of [central-dogma.md](central-dogma.md). Same source code, different permissions per cell type.

---

## The mechanisms

![DNA methylation and histone-associated chromatin organization](img/epigenetics-chromatin.jpg)

*Image: [Epigenetic DNA methylation on chromatin](https://www.whatisepigenetics.com/fundamentals/).*

### 1. DNA methylation

A methyl group added to a **cytosine** (usually in a CpG dinucleotide).

| State | Effect |
| --- | --- |
| **Hypermethylated promoter** | Gene silenced |
| **Hypomethylated promoter** | Gene can be expressed |

- Heritable through cell division
- A classic silencing mechanism
- Measured by bisulphite sequencing

### 2. Histone modification

DNA wraps around **histone** proteins (this is the nucleosome from [supercoiling_dna.md](supercoiling_dna.md)). The histone tails can be chemically marked.

| Mark | Effect |
| --- | --- |
| Acetylation (H3K27ac) | Opens chromatin → activation |
| Methylation (H3K4me3) | Active promoters |
| Methylation (H3K27me3) | Compaction → silencing |

### 3. Chromatin accessibility

Even without marks, DNA can be **physically inaccessible** if tightly packed.

- **Open chromatin** → transcription factors can bind → gene can be expressed
- **Closed chromatin** → no binding → silent

Measured by **ATAC-seq** — it sequences the *open* regions and tells you which parts of the genome are "awake".

### 4. Non-coding RNA

miRNA and lncRNA guide silencing complexes to specific transcripts, or regulate chromatin directly. See [rna-topic.md](rna-topic.md).

---

## How epigenetics is measured

| Assay | What it measures |
| --- | --- |
| **Bisulphite sequencing** | Methylation at single-base resolution |
| **ChIP-seq** | Where a specific histone mark or protein sits |
| **ATAC-seq** | Open chromatin regions |
| **Hi-C** | 3D contacts between genome regions |
| **RNA-seq** | The *output* — which genes are expressed |

**The logic:** methylation seq + ChIP seq + ATAC seq together describe the **regulatory state**; RNA-seq describes **the consequence**.

---

## The computational side

| Task | Method |
| --- | --- |
| Find **differentially methylated regions** (DMRs) | Segment the genome, test per region |
| Call **peaks** in ChIP-seq | Peak calling (MACS2) — where signal exceeds background |
| Call **peaks** in ATAC-seq | Same logic, plus Tn5 insertion bias correction |
| Integrate multiple assays | Multi-omic clustering |
| Predict regulatory elements | Sequence + signal models |

**Peak calling is a signal-processing problem:** you have read counts along the genome; a peak is a region significantly above local background. Do not think of it as biology — think of it as **identifying local maxima in a noisy signal**, then applying a threshold.

---

## Why this matters for interpretation

| Without epigenetics | With epigenetics |
| --- | --- |
| Same sequence → same phenotype | Same sequence → different cell types |
| Variants in coding regions explain disease | Non-coding variants act through regulatory elements |
| "Gene is present so it is expressed" | "Gene is present but silenced in this tissue" |

**GWAS hits mostly land in non-coding regions.** Epigenetics is how those regions have an effect: they are regulatory switches, not protein changes.

---

## The connection to cell differentiation

Your existing page [cell-differentiation.md](cell-differentiation.md) is exactly where epigenetics belongs:

```
zygote (one DNA sequence)
   │
   ├── methylation patterns differ →
   │
   ├── muscle cell      (muscle genes open, neuron genes closed)
   ├── neuron           (neuron genes open, muscle genes closed)
   └── liver cell       (liver genes open, the rest closed)
```

The **bistable switch** picture in your page is an epigenetic mechanism: the state is self-maintaining even after the original signal is gone.

---

## The "same DNA, different output" chain

```
identical DNA
    ↓ epigenetics (which regions are readable)
different chromatin states
    ↓ transcription factors bind or don't
different mRNA
    ↓ translation
different proteins
    ↓
different cell type
```

That chain is the answer to the most obvious biological question in the world: **why are we not a blob of identical cells?**

---

## The chain forward

You now know **how the same genome produces different cells**. The next question is **how sequence differences persist and spread** — the population-level version of the same story.

→ [cell-differentiation.md](cell-differentiation.md) · [rna-seq.md](rna-seq.md) · [Molecular biology techniques](molecular-biology-techniques.md) · [Back to spine](how-to-read.md)
