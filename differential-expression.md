# 📈 Differential Expression — the statistics of "what changed"

## The big question

You measured expression of 20,000 genes in two conditions. **Which changes are real, and which are noise?**

This page is the statistical core of [rna-seq.md](rna-seq.md) — the part that is really a statistics problem wearing a biology hat.

---

## The problem, stated as a statistic problem

For each gene $g$ you have counts in control and treated samples:

$$ H_0: \mu_{g,\text{control}} = \mu_{g,\text{treated}} $$

You must do this **20,000 times**. Two problems immediately arise:

1. **The data are not normal** — counts are non-negative, skewed, and heteroscedastic
2. **Testing 20,000 times** creates false positives

Both have standard answers. Learn these; they generalise to every other omics dataset.

---

## Why a t-test is wrong

| Problem | Consequence |
| --- | --- |
| Counts are discrete, skewed, bounded at 0 | Normality fails; small counts are the norm |
| Variance grows with mean | A gene with mean 1000 has far more variance than mean 5 |
| Replicates are few (n=3) | Sample variance is a bad estimate |
| No variance information for low-count genes | t-test has no power |

---

## The negative binomial model

RNA-seq counts are over-dispersed relative to Poisson. The negative binomial adds a **dispersion parameter** to capture that:

$$ \mathrm{Var}(Y) = \mu + \alpha \mu^2 $$

| Parameter | Meaning |
| --- | --- |
| $\mu$ | Mean count |
| $\alpha$ | Dispersion — how much extra variance |
| $\mu + \alpha\mu^2$ | Total variance |

**Key properties:**

- When $\alpha \to 0$, the negative binomial becomes Poisson
- The dispersion $\alpha$ is **shared across genes** (empirical Bayes shrinkage), which is how you get variance estimates from only 3 replicates

> This is the statistical trick that makes 3-vs-3 RNA-seq work: **borrow strength across genes**. You don't estimate variance per gene in isolation; you shrink each gene's estimate toward a global trend.

---

## The exact test — DESeq2 logic step by step

1. **Normalise** for library size: compute per-sample size factors from median-of-ratios
2. **Estimate dispersion** per gene, then shrink toward a mean-dispersion trend
3. **Fit** the negative binomial GLM: `count ~ condition`
4. **Test** the condition coefficient against zero (Wald test)
5. **Correct** for multiple testing (Benjamini–Hochberg)

| Step | What could go wrong |
| --- | --- |
| Normalisation | One giant gene skews naive CPM |
| Dispersion | Too few replicates → unstable estimates |
| GLM fit | Confounded design (condition ↔ batch) |
| Multiple testing | Reporting raw p-values |

---

## Multiple testing — the part everyone must know

$$ \text{expected false positives} = m \times \alpha $$

With $m=20{,}000$ and $\alpha=0.05$:

$$ 20{,}000 \times 0.05 = 1{,}000 \text{ false positives} $$

**That number, 1000, is the whole reason raw p-values are useless here.**

| Correction | Controls | Cost |
| --- | --- | --- |
| **Bonferroni** | Probability of *any* false positive | Very conservative |
| **Benjamini–Hochberg (FDR)** | Proportion of false positives among discoveries | Standard |
| **Storey's q-value** | True positive rate among discoveries | More power |

**Definition of the FDR:** if you report 100 genes with FDR = 0.05, you expect **about 5 of them to be false**.

> This is the same multiple testing logic as GO enrichment in [gene-ontology.md](gene%20ontology.md). Always report **adjusted** values.

---

## Fold change and log fold change

$$ \text{FC} = \frac{\mu_{\text{treated}}}{\mu_{\text{control}}} \qquad \text{logFC} = \log_2(\text{FC}) $$

**Why log:**

| FC | log₂ FC |
| --- | --- |
| 2 | +1 |
| 0.5 | −1 |
| 4 | +2 |
| 1 | 0 (no change) |

Log makes **up-regulation and down-regulation symmetric** — a 2× increase and a 2× decrease become +1 and −1 instead of 2 and 0.5.

---

## The volcano plot — reading it properly

![Example RNA-seq volcano plot with downregulated, non-significant, and upregulated genes](img/differential-expression-volcano.png)

*Image: [RNA-seq volcano plot](https://training.galaxyproject.org/training-material/topics/transcriptomics/tutorials/rna-seq-viz-with-volcanoplot/tutorial.html).*

A volcano plot is **logFC (x) vs −log₁₀(FDR) (y)**.

| Region | Interpretation |
| --- | --- |
| Top-right | Strongly up-regulated, statistically confident |
| Top-left | Strongly down-regulated, confident |
| Bottom middle | No change, or too noisy |
| Top middle | Significant but tiny effect (large n) |
| Far right, low | Big change, but noisy |

**A gene is only interesting if it is both far from the centre AND high.** Large effect with FDR 0.6 means nothing.

---

## What to report

| Quantity | Why |
| --- | --- |
| **logFC** | Effect size |
| **FDR / q-value** | Confidence |
| **Normalised counts** | So others can check |
| **Number tested** | Context for the FDR |
| **Design + replicates** | Determinative for power |

**Do not report only the "significant" genes.** Report the method, the threshold, and the full table.

---

## The biological interpretation step

After the statistics, the question is always "so what?":

```
DE gene list (e.g. 400 genes)
    ↓
GO enrichment (gene-ontology.md) → what processes are affected?
    ↓
Pathway analysis (pathways.md) → which pathway is the story?
    ↓
Validation (qPCR / protein) → is it real?
```

---

## The generalisable lesson

Everything on this page generalises:

| Idea | Reappears in |
| --- | --- |
| Negative binomial for over-dispersed counts | [dataset.md](dataset.md), single-cell |
| Multiple testing correction | GO enrichment, GWAS, variant calling |
| Log transform of ratios | Proteomics, microbiome composition |
| Empirical Bayes shrinkage | Every "few replicates" design |
| Effect size + confidence | Any claims about biology |

---

## The chain forward

You now know **which genes changed**. A list of gene names is not an answer — the next question is **what those genes do together**, which is what Gene Ontology is for.

→ [rna-seq.md](rna-seq.md) · [gene-ontology.md](gene%20ontology.md) · [Back to spine](how-to-read.md)
