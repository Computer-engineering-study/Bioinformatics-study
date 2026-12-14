# 🧬 Bioinformatics Study — a connected course

> **Biology is data waiting to be decoded — and this repo is the decoding, in order.**

Every page here answers one question and hands you the next one. There is no floating topic: DNA leads to the central dogma, the central dogma leads to sequencing, sequencing leads to files, files lead to alignment, alignment leads to variants, variants lead to interpretation — and interpretation leads to protein structure and DNA computing.

---

## 🗺️ Start here

**New here?** Read [**how-to-read.md**](how-to-read.md) first — it is the map of the whole repo, in one page.

**Want the reading order?** [**roadmap.md**](roadmap.md) gives the order, the time estimate for each page, and a 6-page priority path for one evening.

**Looking for a term?** [**glossary.md**](glossary.md) is one alphabetical index across every page.

---

## The spine — 12 questions, in order

Each row's answer *is* the next row's question.

| # | The question | Topic | Page |
| --- | --- | --- | --- |
| 1 | What stores the information? | **DNA** | [DNA.md](DNA.md) |
| 2 | How is it read? | **Central dogma** | [central-dogma.md](central-dogma.md) |
| 3 | What does the code build? | **Proteins** | [Proteins.md](Proteins.md) |
| 4 | Why isn't every cell identical? | **Regulation** | [cell-differentiation.md](cell-differentiation.md) |
| 5 | How do we measure it? | **Sequencing** | [sequencing-technologies.md](sequencing-technologies.md) |
| 6 | What does the data look like? | **File formats** | [file-formats.md](file-formats.md) |
| 7 | How do we compare sequences? | **Alignment** | [sequence-alignment.md](sequence-alignment.md) |
| 8 | What changed? | **Variants** | [variants-and-mutation.md](variants-and-mutation.md) |
| 9 | What is the cell doing? | **RNA-seq** | [rna-seq.md](rna-seq.md) |
| 10 | What does a gene *do*? | **Gene Ontology** | [gene%20ontology.md](gene%20ontology.md) |
| 11 | What shape does the protein take? | **Structure prediction** | [protein-structure-prediction.md](protein-structure-prediction.md) |
| 12 | Can biology *compute*? | **DNA computing** | [dna-computing.md](dna-computing.md) |

> **The punchline is link 12.** Once you accept that DNA is a string you can synthesise, read and manipulate, DNA computing stops being exotic — it becomes the obvious next question.

---

## Three chains — the whole repo in three lines

**Chain A — information flows forward**

```
DNA → transcription → mRNA → translation → protein → folding → 3D structure → function
```

**Chain B — information flows through evolution**

```
sequence change → variant → protein change → new function → selection → new species
```

**Chain C — information flows into computers**

```
cells → sequencing → reads → alignment → variants / expression → annotation → prediction
```

If you can recite these three chains and point to the page that explains each link, you understand the structure of the field.

---

## 📚 All pages

### Part I — Biology foundations

| Page | What it answers |
| --- | --- |
| [DNA.md](DNA.md) | Structure, function, 3′ and 5′ ends |
| [gene.md](gene.md) | What a gene is; the genetic code |
| [supercoiling_dna.md](supercoiling_dna.md) | How 2 m of DNA fits in a 6 µm nucleus |
| [rna.md](rna.md) | Types of RNA and their roles |
| [transcription.md](transcription.md) | DNA → RNA: initiation, elongation, termination |
| [rna-topic.md](rna-topic.md) | 5′ cap, splicing, RNA motifs, RNA polymerase |
| [amino_acids.md](amino_acids.md) | The 20 building blocks |
| [translation.md](translation.md) | RNA → protein; the codon table |
| [Proteins.md](Proteins.md) | Four levels of structure |
| [cell-differentiation.md](cell-differentiation.md) | Regulation, stem cells, attractor states |
| [pathways.md](pathways.md) | Metabolic and signalling pathways |

### Part II — The unifying frame

| Page | What it answers |
| --- | --- |
| [central-dogma.md](central-dogma.md) | The whole picture on one page |
| [how-to-read.md](how-to-read.md) | The map of this repo |

### Part III — From biology to data

| Page | What it answers |
| --- | --- |
| [sequencing-technologies.md](sequencing-technologies.md) | How DNA becomes a text file |
| [file-formats.md](file-formats.md) | FASTQ → SAM/BAM → VCF; the coordinate trap |
| [Sequence Analysis Terminology.md](Sequence%20Analysis%20Terminology.md) | Glossary of the data vocabulary |
| [molecular-biology-techniques.md](molecular-biology-techniques.md) | PCR, CRISPR, qPCR, electrophoresis |
| [dataset.md](dataset.md) | Where public data lives; genome builds |

### Part IV — Algorithms and analysis

| Page | What it answers |
| --- | --- |
| [sequence-alignment.md](sequence-alignment.md) | DP tables, BLAST, FM-index, MSA, E-values |
| [variants-and-mutation.md](variants-and-mutation.md) | Variant calling, genotypes, consequence annotation |
| [rna-seq.md](rna-seq.md) | Measuring expression; normalisation |
| [differential-expression.md](differential-expression.md) | Negative binomial, FDR, volcano plots |
| [algorithms.md](algorithms.md) | k-mers, de Bruijn assembly, HMMs, complexity |

### Part V — Interpretation

| Page | What it answers |
| --- | --- |
| [gene ontology.md](gene%20ontology.md) | The three ontologies (BP, MF, CC) |
| [gene-ontology.md](gene-ontology.md) | Enrichment analysis and its traps |
| [Biological Processes.md](Biological%20Processes.md) | The catalogue of GO biological processes |
| [epigenetics.md](epigenetics.md) | Methylation, histones, chromatin, ATAC/ChIP |
| [evolution-and-phylogenetics.md](evolution-and-phylogenetics.md) | Hardy–Weinberg, distance, phylogenetic trees |

### Part VI — Advanced topics

| Page | What it answers |
| --- | --- |
| [protein-structure-prediction.md](protein-structure-prediction.md) | AlphaFold, covariation, pLDDT |
| [systems-biology.md](systems-biology.md) | GRNs, Boolean networks, attractors, toggle switches |
| [machine-learning-bioinformatics.md](machine-learning-bioinformatics.md) | Task mapping and the data-leakage problem |
| [dna-computing.md](dna-computing.md) | Adleman, DNA storage, strand-displacement gates |
| [glossary.md](glossary.md) | Every term, alphabetically |
| [roadmap.md](roadmap.md) | Study order and time budget |

---

## 🔗 How the pages connect — the dependency graph

Read top to bottom; each row depends on the row above.

```
                        ┌──────────────────────────┐
                        │   DNA  (storage)         │
                        └────────────┬─────────────┘
                                     │
                    ┌────────────────┴────────────────┐
                    │                                 │
            ┌───────▼───────┐                 ┌───────▼────────┐
            │  central dogma│                 │  supercoiling  │
            │  DNA→RNA→prot │                 │  epigenetics   │
            └───────┬───────┘                 └───────┬────────┘
                    │                                 │
        ┌───────────┼───────────────┐                 │
        │           │               │                 │
   ┌────▼────┐ ┌────▼─────┐  ┌──────▼──────┐   ┌──────▼───────┐
   │ rRNA    │ │ proteins │  │ transcrip.  │   │ cell differ. │
   │ transl. │ │ structure│  │ rna-topic   │   │ pathways     │
   └────┬────┘ └────┬─────┘  └──────┬──────┘   └──────┬───────┘
        │           │               │                  │
        └───────────┴───────┬───────┴──────────────────┘
                            │
                  ┌─────────▼──────────┐
                  │  SEQUENCING        │
                  │  (data generation) │
                  └─────────┬──────────┘
                            │
                  ┌─────────▼──────────┐
                  │  FILE FORMATS      │
                  │  FASTQ/SAM/VCF     │
                  └─────────┬──────────┘
                            │
              ┌─────────────┴─────────────┐
              │                           │
      ┌───────▼────────┐         ┌────────▼────────┐
      │  ALIGNMENT     │         │  RNA-seq        │
      │  DP, BLAST     │         │  expression     │
      └───────┬────────┘         └────────┬────────┘
              │                           │
      ┌───────▼────────┐         ┌────────▼────────┐
      │  VARIANTS      │         │  DIFFERENTIAL   │
      │  calling       │         │  EXPRESSION     │
      └───────┬────────┘         └────────┬────────┘
              │                           │
              └─────────────┬─────────────┘
                            │
                  ┌─────────▼──────────┐
                  │  GENE ONTOLOGY     │
                  │  enrichment        │
                  └─────────┬──────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
┌───────▼────────┐  ┌───────▼────────┐  ┌───────▼────────┐
│  STRUCTURE     │  │  EVOLUTION     │  │  SYSTEMS       │
│  prediction    │  │  phylogenetics │  │  networks      │
└────────────────┘  └────────────────┘  └───────┬────────┘
                                               │
                                       ┌───────▼────────┐
                                       │  DNA COMPUTING │
                                       │  (the payoff)  │
                                       └────────────────┘
```

---

## 🎯 What each new page adds — and why it was missing

| New page | Fills the gap | Connects to |
| --- | --- | --- |
| [how-to-read.md](how-to-read.md) | No map existed | everything |
| [central-dogma.md](central-dogma.md) | The frame was implicit | DNA, RNA, proteins |
| [sequencing-technologies.md](sequencing-technologies.md) | Repo described DNA but not how data is read | files, alignment |
| [file-formats.md](file-formats.md) | Only a term list existed | sequencing → alignment |
| [sequence-alignment.md](sequence-alignment.md) | No algorithm content at all | variants, MSA, structure |
| [variants-and-mutation.md](variants-and-mutation.md) | Mutation mentioned in one paragraph | alignment → annotation |
| [rna-seq.md](rna-seq.md) | Expression described, not measured | transcription → DE |
| [differential-expression.md](differential-expression.md) | No statistics anywhere | RNA-seq → GO |
| [gene-ontology.md](gene-ontology.md) | GO described, enrichment not | DE → biology |
| [epigenetics.md](epigenetics.md) | Mentioned in cell-differentiation only | chromatin → regulation |
| [evolution-and-phylogenetics.md](evolution-and-phylogenetics.md) | Not covered | alignment → trees |
| [protein-structure-prediction.md](protein-structure-prediction.md) | Proteins described, folding predicted? | alignment → function |
| [algorithms.md](algorithms.md) | The CS side was absent | everything computational |
| [machine-learning-bioinformatics.md](machine-learning-bioinformatics.md) | Not covered | datasets, prediction |
| [systems-biology.md](systems-biology.md) | pathways.md but no network theory | differentiation → network |
| [molecular-biology-techniques.md](molecular-biology-techniques.md) | No wet lab context | sequencing, DNA computing |
| [dataset.md](dataset.md) | Where does data come from? | everything |
| [dna-computing.md](dna-computing.md) | Not covered | the whole repo |
| [glossary.md](glossary.md) | Terms scattered across pages | everything |
| [roadmap.md](roadmap.md) | No reading order | everything |

---

## ✅ If you have one evening — read these six

1. [central-dogma.md](central-dogma.md) — the frame
2. [sequencing-technologies.md](sequencing-technologies.md) — how data exists
3. [file-formats.md](file-formats.md) — what the data looks like
4. [sequence-alignment.md](sequence-alignment.md) — the core algorithm
5. [variants-and-mutation.md](variants-and-mutation.md) — the main application
6. [dna-computing.md](dna-computing.md) — the conceptual payoff

---

## 📝 About this repo

Part of the **Bioinformatics Learning Series** — built to bridge biology and computation.

The biology pages are the *foundation*. The new analytical pages are the *bridge*. The DNA computing page is the *destination*: once you have seen the whole chain, the idea that a cell computes — and that we can compute with DNA — is no longer surprising.

> Biology is data waiting to be decoded. This repo is the decoding, in order.

---

[How to read this repo](how-to-read.md) · [Roadmap](roadmap.md) · [Glossary](glossary.md)
