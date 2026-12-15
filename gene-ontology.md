# 🏷️ Gene Ontology and Functional Annotation

> This page expands your existing [gene ontology.md](gene%20ontology.md). Read that first for the three ontologies; this page is the *how to use it* layer.

## The big question

You have a list of 400 genes that changed expression. **What do they have in common?**

Gene Ontology (GO) is the standard vocabulary that makes this question answerable — and the statistical method that answers it is **enrichment analysis**.

---

## Why a controlled vocabulary is needed

| Problem | Example |
| --- | --- |
| Synonyms | "cell death" vs "apoptosis" vs "programmed cell death" |
| Different databases | GeneDB says one thing, UniProt says another |
| Cross-species | Mouse "apoptosis" vs human "apoptosis" — same thing? |
| Granularity | Is "cell cycle" one concept or fifty? |

GO solves all four with:

1. **One vocabulary** — a single term per concept
2. **A unique ID** — `GO:0006915` for apoptosis
3. **A hierarchy** — terms are parents and children of each other
4. **Evidence codes** — how the annotation was established

---

## The three ontologies (recap)

| Ontology | Answers | Example |
| --- | --- | --- |
| **Biological Process (BP)** | Why / to what end? | `GO:0006915` apoptosis |
| **Molecular Function (MF)** | What chemical activity? | `GO:0003677` DNA binding |
| **Cellular Component (CC)** | Where? | `GO:0005634` nucleus |

**Each gene gets annotated with terms from all three.** A gene can have 50 annotations.

---

## The structure is a DAG, not a tree

This is the part most people miss.

```
        biological_process
         /       |        \
   cell death  metabolic   response
      |          |
  apoptosis   catabolic
```

A term can have **multiple parents**. That makes GO a **directed acyclic graph (DAG)**, not a tree.

| Relation | Meaning |
| --- | --- |
| **is_a** | apoptosis **is a** cell death |
| **part_of** | mitochondrion **is part of** the cell |
| **regulates** | this process **regulates** that one |
| **negatively_regulates** | inhibition |

**Why the DAG matters computationally:** to test a gene set, you must propagate annotations up the hierarchy. If gene A is annotated "apoptosis", it is also implicitly "cell death" and "biological process". Any enrichment method that ignores the DAG will under-count.

---

## Evidence codes — not all annotations are equal

| Code | Meaning | Trust |
| --- | --- | --- |
| **EXP** | Inferred from experiment | High |
| **IDA** | Direct assay | High |
| **IMP** | Mutant phenotype | High |
| **IEA** | Inferred from electronic annotation | Lower — automated |
| **ISS** | Sequence similarity | Medium |

**IEA annotations are automated and ~40% of GO.** If your analysis rests entirely on IEA, your conclusion is weaker than on EXP. Good papers filter by evidence code.

---

## GO enrichment — the statistics

### The setup

- You have 400 changed genes out of 20,000 total
- A GO term "apoptosis" contains 500 genes
- **30 of your 400 are in apoptosis** — is that more than expected?

### What is "expected by chance"?

$$ \text{expected} = \frac{\text{gene set size} \times \text{term size}}{\text{genome size}} = \frac{400 \times 500}{20000} = 10 $$

You observed 30. Expected was 10. **That is a 3× enrichment.**

### The test — hypergeometric

The correct test for "more of my genes fall in this category than random chance predicts" is the **hypergeometric test** (a form of Fisher's exact test):

$$ P(X \ge k) = \sum_{i=k}^{\min(n,K)} \frac{\binom{K}{i}\binom{N-K}{n-i}}{\binom{N}{n}} $$

where:

| Symbol | Meaning |
| --- | --- |
| $N$ | total genes (20,000) |
| $K$ | genes in the GO term (500) |
| $n$ | your gene list (400) |
| $k$ | overlap observed (30) |

![Example Gene Ontology enrichment dot plot; dot size and color encode count and adjusted significance](img/go-enrichment-dotplot.png)

*Image: [Enrichment dot plot](http://yulab-smu.top/clusterProfiler-book/chapter12.html).*

### The multiple-testing trap (again)

You test **thousands of GO terms**. At $\alpha=0.05$ with 5,000 terms, you expect 250 false positives.

| Fix | Effect |
| --- | --- |
| Bonferroni | Very conservative — probably too strict |
| **Benjamini–Hochberg FDR** | Standard |
| **g:Profiler / clusterProfiler** | These implement the standard pipeline |

**Report the FDR-adjusted q-value.** This is the same multiple-testing logic as [rna-seq.md](rna-seq.md) differential expression — the same problem, because the same statistics applies.

---

## The other traps in enrichment

| Trap | Why it fails |
| --- | --- |
| **Gene set too arbitrary** | "Genes that went up" ≠ biologically defined set |
| **Gene length bias** | Long genes get more reads and appear more often in GO sets |
| **Annotation bias** | Well-studied genes (p53, BRCA1) have many annotations; understudied genes have few |
| **Term redundancy** | 10 terms that are topologically close all significant — one signal |
| **Ignoring the DAG** | Counting only direct annotations misses parent terms |

**The annotation-bias point is the deepest one:** GO annotations describe *what humans have studied*, not *what genes do*. Well-known genes dominate GO. Enrichment can therefore reflect research attention as much as biology.

---

## What enrichment is really used for

| Use | Example |
| --- | --- |
| Interpret a DE gene list | "The down-regulated genes are enriched for mitochondria" |
| Compare two disciplines | Which processes distinguish cell type A from B |
| Prioritise a pathway | Where to look next in the lab |
| Sanity check | If a "muscle biology" experiment enriches for "immune response", suspect contamination |

---

## The chain forward

You have now interpreted *what a gene does*. The next question is *what shape the protein takes* — because shape is how the function is physically carried out.

→ [protein-structure-prediction.md](protein-structure-prediction.md) · [gene%20ontology.md](gene%20ontology.md) (your original) · [Back to spine](how-to-read.md)
