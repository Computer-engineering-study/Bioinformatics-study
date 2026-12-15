# 🌳 Evolution, Population Genetics and Phylogenetics

## The big question

Sequences differ between species and between individuals. **Can those differences tell us who is related to whom — and what is being selected?**

Yes. And the reasoning is the same statistical logic used everywhere in this repo: difference → distance → relationship → tree.

---

## 1. Mutation and alleles

At a single locus, a gene can exist in different versions = **alleles**.

| Term | Meaning |
| --- | --- |
| **Allele** | One version of a gene |
| **Genotype** | The combination of alleles an individual has |
| **Frequency** | How common an allele is in the population |
| **Polymorphism** | A locus with >1 allele at frequency >1% |

See [variants-and-mutation.md](variants-and-mutation.md) for how variants are detected.

---

## 2. The Hardy–Weinberg equilibrium — the null model

If a population is large, random-mating, and no selection/mutation/migration/drift, allele frequencies stay constant.

For a locus with alleles $A$ (freq $p$) and $a$ (freq $q = 1-p$):

$$\text{genotype frequencies: } p^2,\ 2pq,\ q^2$$

| Genotype | Frequency |
| --- | --- |
| $AA$ | $p^2$ |
| $Aa$ | $2pq$ |
| $aa$ | $q^2$ |

**Why this matters computationally:** it is the **null hypothesis** for population genetics. If observed genotype frequencies deviate significantly from $p^2 : 2pq : q^2$, something is acting — selection, inbreeding, population structure, genotyping error.

**It is the population-genetics equivalent of $H_0$ in [hypothesis testing](https://github.com/Computer-engineering-study/Statistics/blob/main/topics/09-hypothesis-testing.md).**

---

## 3. The four forces that change allele frequencies

| Force | Effect | Direction |
| --- | --- | --- |
| **Mutation** | Introduces new alleles | Slow, random |
| **Selection** | Favours fitter alleles | Directional |
| **Genetic drift** | Random sampling in finite populations | Random; strongest in small populations |
| **Gene flow / migration** | Moves alleles between populations | Homogenising |

### Selection on a single allele

For a deleterious dominant allele with selection coefficient $s$, its frequency declines fast. For a recessive allele it hides in heterozygotes, so it declines slowly.

$$ \text{Fixation probability of a neutral allele} \approx \frac{1}{2N} $$

**This is why most new mutations disappear.** A single copy in a population of 2N chromosomes almost surely is lost by drift.

---

## 4. Distance between sequences

This is where [sequence-alignment.md](sequence-alignment.md) pays off.

| Distance | Definition |
| --- | --- |
| **p-distance** | fraction of sites that differ |
| **Jukes–Cantor correction** | corrects for multiple substitutions at the same site |
| **Kimura 2-parameter** | separates transitions from transversions |

**Why correction is needed:** over long evolutionary time, a site can mutate multiple times (A→G→T). The observed difference (A vs T) **under-counts** the true number of events. The corrections estimate the true number.

> Same logic as everything else in this repo: observed data ≠ underlying quantity, and you need a model to bridge them.

---

## 5. Phylogenetic trees

![Phylogenetic tree showing sequence divergence from a common ancestor, with an insertion on one branch](img/phylogenetic-tree-example.png)

*Image: [Introduction to phylogenetics and multiple sequence alignment](https://training.galaxyproject.org/training-material/topics/evolution/tutorials/abc_intro_phylo-msa/slides-plain.html).*

### What a tree represents

A tree is a **hypothesis about branching order** — not a fact. Different genes can give different trees, and that disagreement is informative.

| Component | Meaning |
| --- | --- |
| **Leaf / tip** | An observed taxon or sequence |
| **Node** | A common ancestor |
| **Branch length** | Expected substitutions per site |
| **Root** | The common ancestor of all (requires an outgroup) |

### The methods

| Method | Approach | Use |
| --- | --- | --- |
| **UPGMA** | Average distance clustering | Fast, assumes a clock |
| **Neighbor-joining** | Distance-based heuristic | Fast, good default |
| **Maximum parsimony** | Fewest mutations | Intuitive, can mislead |
| **Maximum likelihood** | Probabilistic model of evolution | The standard |
| **Bayesian (MCMC)** | Posterior over trees | Best uncertainty estimates |

### How to read a tree correctly

| Do | Don't |
| --- | --- |
| Read branching order | Think closer to the right = "more evolved" |
| Use branch lengths as distance | Assume all branches mean equal time |
| Trust bootstrap support | Treat a low-support node as a fact |

**Bootstrap support** tells you how confident the node is. A node with <70% support is often not worth reporting.

---

## 6. Why phylogenetics matters for bioinformatics

| Application | How |
| --- | --- |
| **Viral tracking** | Tree from viral genomes → where did the outbreak come from? |
| **Drug resistance** | Where in the tree did the resistant lineage appear? |
| **Species identification** | Sequence as a barcode |
| **Conserved residues** | Columns that don't change across the tree = functional importance |
| **Annotating a new genome** | Transfer annotation from the nearest relative |

---

## 7. The link to structure prediction and alignment

This is the deepest connection in the repo:

```
alignment (multiple sequences)
    ↓
columns that covary  ←── correlation
    ↓
residues that touch in 3D
    ↓
the protein structure
```

That chain is exactly how [protein-structure-prediction.md](protein-structure-prediction.md) works. Evolutionary alignment **is** the input to structural prediction.

---

## The chain forward

You now know **how sequences change across generations**. The next question is **how all these pieces interact as a system** — genes regulating genes.

→ [sequence-alignment.md](sequence-alignment.md) · [variants-and-mutation.md](variants-and-mutation.md) · [Back to spine](how-to-read.md)
