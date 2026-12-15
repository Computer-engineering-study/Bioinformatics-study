# 🧱 Protein Structure Prediction — from sequence to 3D

## The big question

A protein is a string of amino acids. That string **folds** into a specific 3D shape. The shape determines the function.

> **Levinthal's paradox:** a 100-residue protein has 10^{100} possible conformations, but most proteins fold in milliseconds. If folding were a random search, it would take longer than the age of the universe.

So folding is not a random search — it is guided by physics. **Predicting the folded structure from the sequence alone** has been one of biology's hardest problems for 50 years.

---

## The hierarchy — don't skip a level

| Level | What it is | Held by |
| --- | --- | --- |
| **Primary** | The amino acid sequence | Peptide bonds |
| **Secondary** | α-helix, β-sheet | Hydrogen bonds in the backbone |
| **Tertiary** | Full 3D fold of one chain | Hydrophobic interactions, disulfides, van der Waals |
| **Quaternary** | Assembly of multiple chains | Same forces, between chains |

See [Proteins.md](Proteins.md) and [amino_acids.md](amino_acids.md) for the biology.

---

## Why prediction is hard — the energy landscape

The folded protein sits at a **free energy minimum**. Predicting the structure means solving an optimisation problem:

$$ \text{find conformation } \mathbf{x} \text{ minimising } G(\mathbf{x}) $$

The problem is:

1. **State space is astronomical** (10¹⁰⁰ conformations)
2. **Energy function is expensive** — quantum chemistry for even a few atoms
3. **The landscape is rugged** — many local minima
4. **Same sequence, different folds possible** (prions are the extreme case)

---

## The historical methods, and why they failed

| Method | Idea | Limitation |
| --- | --- | --- |
| **Homology modelling** | If a homolog's structure is known, copy it | Needs a template |
| **Threading** | Fit the sequence onto known folds | Still needs a fold library |
| **Ab initio (Rosetta)** | Physics-based sampling | Expensive; medium accuracy |
| **CASP benchmarks** | Blind competition every 2 years | Tracks progress honestly |

**The key limitation of all of them:** homology modelling could never work for a protein with no known homolog. That was the whole point of the problem.

---

## The breakthrough — AlphaFold

| Aspect | Detail |
| --- | --- |
| **What** | Deep learning predicts structure from sequence (plus an MSA) |
| **Input** | Sequence + multiple sequence alignment of homologs |
| **Key insight** | **Evolutionary covariation** — residues that touch in 3D mutate *together* |
| **Output** | Predicted 3D coordinates + per-residue confidence (pLDDT) |
| **Result** | Matched experimental accuracy on many targets; CASP14 watershed |

### The evolutionary coupling logic

If two residues are in physical contact in the folded protein, a mutation in one must be compensated by a mutation in the other. So:

> **Correlated mutations across evolution = physical proximity in 3D.**

This is a **statistics** insight, not a chemistry insight. From a large MSA, you can detect residue–residue contacts purely by looking at co-variation. AlphaFold turned those contacts into 3D structure at scale.

![Example predicted protein fold rendered as a ribbon structure](img/alphafold-protein-example.png)

*Image: [AlphaFold model example](https://biomodel.uah.es/Jmol/fold_AI/index.htm).*

### Reading the confidence

| pLDDT | Meaning |
| --- | --- |
| >90 | Very high confidence |
| 70–90 | Confident |
| 50–70 | Low confidence |
| <50 | Likely disordered |

**A prediction with pLDDT < 50 is not "a wrong prediction" — it often means the region is genuinely disordered in reality.**

---

## Why the breakthrough needed the MSA

The single most under-appreciated point:

**AlphaFold does not just read one sequence. It reads thousands of aligned homologs.**

So the model is using **evolutionary information** — computed by an algorithm from [sequence-alignment.md](sequence-alignment.md) — as its primary signal. Remove the MSA and accuracy collapses.

> That is why structure prediction is **not** a replacement for sequence analysis. It is built on top of it.

---

## The uses of predicted structures

| Use | How |
| --- | --- |
| **Drug design** | Bind a small molecule to a predicted pocket |
| **Variant interpretation** | Does a missense variant disrupt structure? |
| **Protein engineering** | Design a protein for a goal |
| **Protein–protein interaction** | Predict how two chains dock |
| **Annotation** | Predict function for an uncharacterised protein |
| **Antibody design** | Model antigen–antibody contacts |

---

## What prediction still cannot do

| Limitation | Why |
| --- | --- |
| **Dynamics** | A structure is one snapshot; proteins move |
| **Folding pathway** | How it reaches the state, not just where it ends |
| **Multi-state proteins** | Proteins that switch conformation |
| **Binding affinity** | Structure says *where* a drug binds, not *how strongly* |
| **Context** | Structure in a cell ≠ structure in a crystal |
| **Post-translational modification** | Phosphorylation changes the protein — structure prediction needs to be told |

---

## The connection to the rest of the repo

| Page | How it connects |
| --- | --- |
| [amino_acids.md](amino_acids.md) | The 20 letters of the sequence alphabet |
| [translation.md](translation.md) | How the sequence is built from mRNA |
| [sequence-alignment.md](sequence-alignment.md) | The MSA that makes covariation visible |
| [variants-and-mutation.md](variants-and-mutation.md) | Missense variants act *through* structure |
| [gene ontology.md](gene%20ontology.md) | Molecular function (MF) is a structural property |

**The one-sentence link:** GO's "Molecular Function" ontology asks *"what does the protein do?"* — and the answer lies in its 3D shape, which is what this page predicts from the sequence.

---

## The chain forward

You now know **how shape is predicted from sequence**. The next question is **how sequence changes accumulate over time** — the same comparison logic, run across millions of years.

→ [algorithms.md](algorithms.md) · [Back to spine](how-to-read.md)
