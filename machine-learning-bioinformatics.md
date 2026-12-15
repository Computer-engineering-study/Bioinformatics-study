# 🤖 Machine Learning for Bioinformatics

## The big question

You have sequences, structures, expression matrices and networks. **Which of these are prediction problems, and which are not?**

This page maps bioinformatics tasks onto ML problem types — and, more importantly, explains why **most bioinformatics ML is hard for data reasons, not model reasons**.

---

## The mapping — ML task types

| Bioinformatics problem | ML formulation | Label |
| --- | --- | --- |
| Does this variant cause disease? | Binary classification | pathogenic / benign |
| Which genes are active? | Regression / classification | expression / cell type |
| What does this protein do? | Multi-label classification | GO terms |
| What is its 3D structure? | Structured regression | coordinates |
| Which reads align here? | Indexing, not ML | — |
| How does a drug bind? | Regression | binding affinity |
| Single-cell cell type | Clustering + classification | cluster label |

---

## The central problem — datasets are not i.i.d.

This is the single most important question in bioinformatics ML. Standard ML assumes examples are independent and identically distributed. **Bioinformatics data violates that assumption in five specific ways.**

### 1. Sequences are related to each other

Two protein sequences can be 90% identical. If one is in training and one in test, the test score is meaningless — the model has **seen the answer in a disguised form**.

> **Fix:** split by **sequence similarity clustering** (e.g. MMseqs2 clusters), not by random split.

### 2. Batches are not random

Samples collected in different labs, on different days, processed by different people differ technically. This is a **batch effect**.

> **Fix:** account for batch in the model, or correct it, or design the experiment so batch ≠ condition.

### 3. Labels are noisy and incomplete

"Which genes are essential?" — the true answer depends on the cell type, the assay, and the lab. Published gene essentiality datasets disagree with each other.

> **Fix:** estimate label noise; use confident subsets; report uncertainty.

### 4. Class imbalance is extreme

In variant pathogenicity, ~99% of variants are benign. A model predicting "benign" always gets 99% accuracy and is useless.

> **Fix:** precision-recall curves, not ROC. Report the positive class metrics.

### 5. The test set is the future

If you train on data from 2015 and test on 2015, you are not testing generalisation. Genomes sequenced in 2020 have different biases.

> **Fix:** temporal splits, external validation cohorts.

---

## A worked failure case — the protein function problem

Task: given a protein sequence, predict its GO terms.

| Naive approach | Outcome |
| --- | --- |
| Random split of proteins | Accuracy 95% ✗ |
| Cluster split by sequence similarity | Accuracy 55% ✓ |

**Why the random split collapsed:** homologs of the same protein ended up in both train and test. The model learned "this exact family → this GO term" — memorisation, not generalisation.

**This failure repeats across bioinformatics.** Every paper that claims 95% accuracy on a random split should be suspicious.

---

## Data leakage — the invisible danger

![Information boundary diagram showing why model preprocessing must be fit only on training data](img/ml-data-leakage-boundary.png)

*Image: [Preventing data leakage in model evaluation](https://alldaystech.com/guides/data-science/prevent-data-leakage-validation-splits-common-traps).*

| Leakage | Example |
| --- | --- |
| Homologous sequences across splits | See above |
| Same patient's samples in both splits | Two biopsies from one person |
| Feature selection before split | Selecting genes using all data |
| Normalisation before split | Imputing with global mean |
| Batch confounded with label | All "disease" samples from one lab |

**Rule:** do **all** preprocessing — scaling, imputation, feature selection — **after** splitting. Fit on train, apply to test.

---

## The method families and when they are appropriate

| Family | Use | Why |
| --- | --- | --- |
| **Logistic regression** | Variant pathogenicity, expression | Interpretable, baseline |
| **Random forest / GBM** | Tabular omics | Strong on small n, large p |
| **CNN** | Sequence motifs, regulatory sequence | Local patterns |
| **RNN / LSTM** | Sequence context | Long-range dependencies (mostly superseded) |
| **Transformer** | Sequence, structure | Attention over long contexts |
| **GNN** | Molecule, network | Graph structure |
| **Clustering (UMAP, Leiden)** | Single-cell | No labels needed |
| **Autoencoder** | Dimension reduction | Latent structure in omics |

**Honest hierarchy for tabular omics data:** start with logistic regression and a random forest. Deep learning rarely wins on n ~ 100–1000 samples with 20,000 features — and is much harder to validate.

---

## Explainability — what to report

| Method | What it tells you |
| --- | --- |
| Feature importance (RF) | Which genes drive the model |
| SHAP | Per-prediction feature contributions |
| Attention maps | What a transformer looked at |
| Motif discovery | Which sequence patterns drive protein binding |
| Ablation | Drop a feature, see the change |

**Interpretability is not optional in biology.** A model with 99% accuracy and no explanation cannot be validated by an experiment, cannot be trusted in a clinic, and cannot generate a hypothesis. A model with 70% accuracy and an interpretable mechanism can.

---

## The correct workflow

```
1. Split by biology (clusters / patients / time) — NOT randomly
2. Preprocess after the split
3. Baseline: simple model
4. Strong baseline: gradient boosting or fixed architecture
5. Report: PR curve, calibration, per-class metrics
6. Explain: feature attribution
7. Validate: external dataset or wet lab
8. Report limitations honestly
```

---

## The meta-point

> In bioinformatics, **the dataset is the contribution**. A new model on a leaked/biased dataset is worth less than a careful model on a new well-curated dataset.

That is why every page in this repo spends more space on *how the data was produced* than on *what algorithm was applied*. The measurement defines the truth of the result.

---

## The chain forward

You now know **where ML fits and where it leaks**. The next question is **how to get data worth learning from in the first place** — and where it comes from.

→ [differential-expression.md](differential-expression.md) · [algorithms.md](algorithms.md) · [Back to spine](how-to-read.md)
