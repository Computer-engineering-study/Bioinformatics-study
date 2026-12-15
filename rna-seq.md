# 📊 RNA-seq — measuring which genes are active

## The big question

Every cell has the same DNA. So why is a muscle cell not a nerve cell?

Because **different genes are switched on**. RNA-seq measures *which* genes are on, and *how strongly*. It quantifies transcription rather than decoding sequence.

> Variant calling asks *"what is the DNA?"*  
> RNA-seq asks *"what is the cell doing with it right now?"*

---

## The idea in one line

> Count how many mRNA molecules of each gene exist in the cell. **More mRNA = more expression.**

![Illustration of RNA-seq library preparation, from mRNA extraction through cDNA synthesis, fragmentation, adapter addition, and amplification](img/rna-seq-library-preparation.jpg)

*Image: [RNA-seq library preparation](https://www.cd-genomics.com/resouce-rna-seq-library-preparation-principles-protocol.html).*

---

## The pipeline

```
cells → extract RNA → select mRNA / deplete rRNA → fragment
      → reverse-transcribe to cDNA → sequence → FASTQ
      → align / quantify → count matrix → statistics → biology
```

### Why reverse transcription is unavoidable

Sequencing machines read **DNA**. RNA cannot be sequenced directly (historically). So the protocol converts RNA → complementary DNA (cDNA) with **reverse transcriptase** — an enzyme that violates the central dogma in the useful direction.

That is the exception from [central-dogma.md](central-dogma.md) turning into a practical tool.

---

## From reads to numbers: the count matrix

After alignment, you count reads per gene:

| Gene | Sample 1 (control) | Sample 2 (treated) |
| --- | --- | --- |
| GAPDH | 1200 | 1180 |
| TP53 | 340 | 890 |
| MYC | 80 | 60 |

That matrix is the **real output** of RNA-seq. Everything after this is statistics, not biology.

### The problem with raw counts

Raw counts are not comparable between samples, because:

1. **Library size differs** — one sample might have 2× more reads total
2. **Gene length differs** — a 10 kb gene produces more fragments than a 1 kb gene at the same expression level
3. **Composition differs** — if one very abundant gene takes 40% of reads, everything else looks lower

### The three normalisations

| Method | Question it answers |
| --- | --- |
| **CPM** (counts per million) | Fixes library size only |
| **RPKM / FPKM** | Fixes library size + gene length |
| **TPM** | Fixes both, and makes samples comparable |
| **DESeq2 median-of-ratios** | Robust to a few hugely abundant genes |

**TPM is the one to remember** for within-sample comparison; **DESeq2's normalisation** is the one to remember for differential expression.

---

## Differential expression — the actual question

**Which genes change between conditions?** For each gene, test:

$$H_0:\ \mu_{\text{control}} = \mu_{\text{treated}}$$

### Why you can't just use a t-test

1. **Counts are not normal** — they are bounded at zero and skewed
2. **Variance grows with the mean** — a gene with mean 1000 has far more variance than one with mean 5
3. **Thousands of genes tested at once** → multiple testing problem

### The negative binomial model

RNA-seq counts are modelled as **negative binomial**, which has a separate dispersion parameter:

$$\mathrm{Var} = \mu + \alpha\mu^2$$

The $\alpha\mu^2$ term captures the extra variance (overdispersion) that Poisson cannot. This is why **DESeq2 and edgeR use negative binomial, not Poisson**.

### The multiple-testing problem — do not skip this

Test 20,000 genes at $\alpha=0.05$ → expect **1,000 false positives by chance alone**.

| Correction | What it controls |
| --- | --- |
| **Bonferroni** | $\alpha'=\alpha/m$ — controls family-wise error; very conservative |
| **Benjamini–Hochberg (FDR)** | Controls the *proportion* of false discoveries; the standard in RNA-seq |

**Read the FDR (adjusted p-value), not the raw p-value.** A gene with raw p = 0.001 and FDR = 0.3 is not a finding.

---

## Beyond counting: what else RNA-seq tells you

| Question | How |
| --- | --- |
| Which genes are expressed? | Count per gene |
| How much did expression change? | Fold change + FDR |
| Which **isoforms**? | Transcript-level quantification (Salmon, kallisto) |
| Are there **novel transcripts**? | Splice-aware alignment + assembly (StringTie) |
| Are there **RNA variants**? | Variant calling on the RNA reads (RNA editing) |
| Is the sample **contaminated**? | Check for unexpected species/gene expression |

---

## The connection to your existing notes

RNA-seq is the *measurement* of everything in the first half of your repo:

| Your page | How RNA-seq sees it |
| --- | --- |
| [transcription.md](transcription.md) | The process being measured |
| [rna-topic.md](rna-topic.md) | Splicing → why isoform-level matters |
| [cell-differentiation.md](cell-differentiation.md) | The mechanism being quantified: which TFs switch which genes |
| [pathways.md](pathways.md) | A pathway is "on" if its genes are co-expressed |
| [gene ontology.md](gene%20ontology.md) | The vocabulary for "what do these 400 changed genes have in common?" |

That last row is the payoff: after you get a list of differentially expressed genes, the next question is always *"what do they do?"* — and the answer comes from **GO enrichment**.

---

## The practical warning

| Pitfall | Why it happens |
| --- | --- |
| Batch effects | Samples processed on different days differ for technical reasons |
| Library size confounding | More reads ≠ more expression |
| Gene length bias | Longer genes collect more reads |
| Reference genome mismatch | Wrong annotation version → wrong counts |
| Replicates too few | With n=2 per group, almost nothing is significant |

**Rule of thumb: at least 3 biological replicates per condition, ideally more.**

---

## The chain forward

You now know **how expression is measured**. But counts alone say nothing — you need to ask which differences are real, which is statistics.

→ Next: [gene-ontology.md](gene%20ontology.md) · [differential-expression.md](differential-expression.md) · [Back to spine](how-to-read.md)
