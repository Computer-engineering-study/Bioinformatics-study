# 🧭 The Central Dogma — the backbone of everything

## The one idea

> Genetic information moves in one direction: **DNA → RNA → protein**.

This single sentence is the reason bioinformatics is a coherent subject and not a pile of tricks. Every file format, every algorithm, every prediction in this repo is downstream of it.

![Central dogma diagram showing DNA replication, transcription, RNA replication, reverse transcription, and translation](img/central-dogma-reference.jpg)

*Image: [Overview of the central dogma](https://rotel.pressbooks.pub/genetics1/part/overview-of-central-dogma-and-replication/).*

---

## The three transfers

| From | To | Name | Where | Page |
| --- | --- | --- | --- | --- |
| DNA | DNA | Replication | Nucleus | [DNA.md](DNA.md) |
| DNA | RNA | **Transcription** | Nucleus | [transcription.md](transcription.md) |
| RNA | Protein | **Translation** | Cytoplasm | [translation.md](translation.md) |
| RNA | RNA | RNA replication (viruses only) | — | — |
| RNA | DNA | Reverse transcription (retroviruses) | — | — |

The thick arrows are DNA → RNA and RNA → protein. They happen in every cell, every second.

---

## What each molecule *is*, in computer terms

| Molecule | Role | Analogy |
| --- | --- | --- |
| **DNA** | Long-term storage | A hard drive with the source code — read-only, replicated |
| **mRNA** | Working copy | A printout you can carry to the machine |
| **Protein** | The machine that does work | The compiled program that actually executes |
| **Regulation** | Access control | Which programs are allowed to run in which cell |

This is not just a metaphor. The mapping is precise enough that we can reason about biology using CS ideas:

- **Replication** = copying the source code (with error correction)
- **Transcription** = compiling the relevant functions into a working copy
- **Translation** = executing it
- **Mutation** = a bug in the source that may break the program
- **Selection** = a test suite that keeps programs that work

---

## Why it matters for bioinformatics

Because information **flows in one direction and is written in one alphabet**, all biology leaves a machine-readable trace.

| Consequence | What you can do about it |
| --- | --- |
| DNA is a string of 4 letters | Search, compare, align sequences ([alignment](sequence-alignment.md)) |
| The code is triplet-based | Find open reading frames, translate automatically ([translation.md](translation.md)) |
| The code is nearly universal | Transfer annotation between species |
| Information is copied to mRNA | Measure **which genes are active** by counting mRNA ([rna-seq.md](rna-seq.md)) |
| Protein folds into shape | Predict 3D structure from sequence ([structure prediction](protein-structure-prediction.md)) |
| DNA is a programmable string | Use DNA as a **computing substrate** ([dna-computing.md](dna-computing.md)) |

**That last row is the punchline of the whole repo.** When you understand that DNA is literally a string you can synthesise and read, DNA computing becomes the natural next question: *if DNA is a string, can we use it to compute?*

---

## The genetic code in one table

DNA is read in triplets of nucleotides, called **codons**. Each codon maps to one amino acid.

| Position | 1st base | 2nd base | 3rd base |
| --- | --- | --- | --- |
| Frame | sets which triplet | sets which codon family | often "wobble" — less strict |
| Count | 4 options | 4 options | 4 options |
| Total | | **64 codons** | |

- **64 codons** → **20 amino acids** + 1 stop signal (3 stop codons)
- The code is **degenerate** (redundant): many codons encode the same amino acid
- Redundancy is a **buffer against mutation** — a change in the 3rd position often doesn't change the protein

See the full table in [translation.md](translation.md) and [amino_acids.md](amino_acids.md).

---

## Where the central dogma *breaks down* — and why that matters

Real biology is messier. These are the exceptions that matter for a computer scientist:

| Phenomenon | What happens | Why you should care |
| --- | --- | --- |
| **Reverse transcription** | RNA → DNA (retroviruses like HIV) | Retrovirus replication, cDNA libraries |
| **Alternative splicing** | One gene → several different mRNAs | One gene ≠ one protein ([rna-topic.md](rna-topic.md)) |
| **Epigenetics** | Methylation changes expression without changing sequence | Same genome, different cell types ([cell-differentiation.md](cell-differentiation.md)) |
| **Prion** | Protein → protein conformation change | Information without nucleic acid |
| **Non-coding RNA** | Some genes produce functional RNA, not protein | A "gene" isn't always a protein ([gene.md](gene.md)) |
| **Post-translational modification** | The final protein differs from what the code says | Explains why predictions aren't perfect |

---

## The chain forward

You now know **what stores the information**. The next question is **what the information is stored in units of** — that is the gene.

→ [gene.md](gene.md) · [DNA.md](DNA.md) · [translation.md](translation.md) · [Back to spine](how-to-read.md)
