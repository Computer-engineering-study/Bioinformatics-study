# 🗺️ How to Read This Repo

This repo answers one question in layers:

> **How does life store, copy, read, and change information — and how do we read that information with a computer?**

Everything here is a step on one road. Nothing is a disconnected topic.

---

## The spine: 12 links, in order

Each link answers a question that the previous link leaves open.

| # | Question | Concept | Page |
| --- | --- | --- | --- |
| 1 | What is the information *stored in*? | DNA | [DNA.md](DNA.md) |
| 2 | How is that information *read*? | Central dogma | [central-dogma.md](central-dogma.md) |
| 3 | How is it *turned into a machine*? | Proteins | [Proteins.md](Proteins.md) |
| 4 | How does one genome make *many cell types*? | Regulation | [cell-differentiation.md](cell-differentiation.md) |
| 5 | How do we *measure* all this? | Sequencing | [sequencing-technologies.md](sequencing-technologies.md) |
| 6 | What do the measurements *look like as files*? | Formats | [file-formats.md](file-formats.md) |
| 7 | How do we *compare* sequences? | Alignment | [sequence-alignment.md](sequence-alignment.md) |
| 8 | How do we *find differences*? | Variants | [variants-and-mutation.md](variants-and-mutation.md) |
| 9 | How do we *measure expression*? | RNA-seq | [rna-seq.md](rna-seq.md) |
| 10 | How do we *decide what a gene does*? | Annotation | [gene-ontology.md](gene%20ontology.md) |
| 11 | How do we *predict 3D shape*? | Structures | [protein-structure-prediction.md](protein-structure-prediction.md) |
| 12 | How do we use biology *as a computer*? | DNA computing | [dna-computing.md](dna-computing.md) |

After the spine, these apply it:

- [Algorithms in bioinformatics](algorithms.md) — the CS view of steps 7–11
- [Machine learning for bioinformatics](machine-learning-bioinformatics.md) — the data-science view
- [Glossary](glossary.md) — one alphabetised index of every term
- [Roadmap](roadmap.md) — what to study in what order, and how long it takes

---

## Where your existing notes fit

The biology foundations you already wrote are the **first half** of the spine:

| Your page | Its place in the spine |
| --- | --- |
| [DNA.md](DNA.md) | Link 1 — the storage medium |
| [gene.md](gene.md) | Link 1.5 — the *unit* of storage |
| [supercoiling_dna.md](supercoiling_dna.md) | Link 1.5 — how 2 m of DNA fits in a 6 µm nucleus |
| [rna.md](rna.md) | Link 2 — the working copy |
| [transcription.md](transcription.md) | Link 2 — copy DNA → RNA |
| [rna-topic.md](rna-topic.md) | Link 2 — RNA processing (cap, splicing, motifs) |
| [translation.md](translation.md) | Link 3 — RNA → protein |
| [amino_acids.md](amino_acids.md) | Link 3 — the 20 building blocks |
| [Proteins.md](Proteins.md) | Link 3 — structure and function |
| [cell-differentiation.md](cell-differentiation.md) | Link 4 — regulation and cell fate |
| [pathways.md](pathways.md) | Link 4 — regulation as a network |
| [gene ontology.md](gene%20ontology.md) | Link 10 — the vocabulary for annotation |
| [Biological Processes.md](Biological%20Processes.md) | Link 10 — the catalogue of processes |
| [Sequence Analysis Terminology.md](Sequence%20Analysis%20Terminology.md) | Links 5–9 — the vocabulary for data |

---

## The one-sentence version

> DNA is **storage**. RNA is a **working copy**. Protein is **the machine**. Regulation decides **which machine runs when**. Sequencing turns all of it into **data**. Algorithms turn data into **answers**.

---

## Three chains worth memorising

These three chains connect the whole repo. If you can recite them, you understand the structure.

**Chain A — information flows forward**

```
DNA → (transcription) → mRNA → (translation) → protein → (folding) → 3D structure → function
```

**Chain B — information flows backward in evolution**

```
sequence change → variant → protein change → new function → natural selection → new species
```

**Chain C — information flows into computers**

```
cells → DNA extraction → sequencing → reads → alignment → variants/expression
     → annotation → prediction → model
```

---

## How to test yourself

After each page, cover the page and try to answer:

1. What question did this page answer?
2. What question does it leave open, and which page answers that?
3. Could I explain this to someone who knows no biology?

If question 2 fails, you're reading disconnected facts instead of a chain.

---

[Back to README](README.md) · [Roadmap](roadmap.md)
