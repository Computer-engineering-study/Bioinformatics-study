# 🕸️ Systems Biology — the network view

## The big question

So far every page looked at **one molecule at a time** — a gene, a protein, a variant. But genes work in **circuits**. Systems biology asks: **what happens at the level of the whole network?**

> This is the "whole system" layer above [pathways.md](pathways.md) and [cell-differentiation.md](cell-differentiation.md).

---

## Why one-gene thinking fails

| One-gene view | Systems view |
| --- | --- |
| A gene causes a disease | 500 interacting genes produce a disease |
| A pathway is a straight line | A pathway is a network with feedback |
| Knocking out a gene gives a function | Knocking out a gene is buffered by 5 others |
| Correlation = relationship | Correlation = relationship conditional on network structure |

**The intellectual move:** treat the cell as a **computational system** with components, states, and dynamics — not a list of parts.

---

## The layers of a biological network

| Network | Nodes | Edges | Data source |
| --- | --- | --- | --- |
| **Gene regulatory network (GRN)** | genes / TFs | regulation (activation/repression) | ChIP-seq, motif + expression |
| **Protein–protein interaction (PPI)** | proteins | physical binding | Y2H, AP-MS, AlphaFold |
| **Metabolic network** | metabolites | enzyme-catalysed reactions | biochemistry + genomics |
| **Signalling network** | proteins | phosphorylation cascade | phosphoproteomics |
| **Cellular context** | compartments | transport | annotation |

A gene in a PPI network is the same node as in the metabolic network — **the layers are coupled.**

---

## The dynamics — why attractor states matter

Your [cell-differentiation.md](cell-differentiation.md) page already contains the key idea: **attractor states**.

```
gene expression space
        │
   ┌────┴────┐
   ↓         ↓
  state A   state B     ← two stable patterns
  (muscle)  (neuron)
```

- Each stable state is an **attractor** in the GRN dynamical system
- Differentiation = the system settles into one attractor
- The **bistable switch** (two TFs inhibiting each other) is the minimal mechanism
- **Epigenetics** stabilises the state

![Gene regulatory network](img/grn.png)

**This is why a cell doesn't drift back:** the state is self-maintaining. The regulatory network implements memory.

---

## Boolean networks — the simplest formal model

Each gene is ON or OFF. Each gene's state at $t+1$ is a Boolean function of its regulators at $t$:

$$ x_i(t+1) = f_i\big(x_{j}(t)\big) $$

| Property | Meaning |
| --- | --- |
| $2^n$ states | For n = 20 genes: 1M states |
| **Attractors** | States where the system cycles forever |
| **Basin of attraction** | All states that flow into an attractor |
| **Robustness** | Perturbing one bit returns to the same attractor |

**The point:** with only 20 genes you already get complex dynamics with multiple attractors. That gives a natural explanation for cell types ── and for why **the same genome can encode many stable states**.

> A Boolean network is a computer. The cell's attractors are its "programs". Differentiation is loading a different program from the same code.

---

## The feedback motifs — the building blocks

Networks are built from repeated small circuits. These four do most of the work:

| Motif | Structure | Function |
| --- | --- | --- |
| **Negative autoregulation** | A inhibits A | Stable steady-state, faster response |
| **Positive autoregulation** | A activates A | Bistability, memory |
| **Toggle switch** | A inhibits B, B inhibits A | Bistable, cell fate choice |
| **Feed-forward loop** | A → B → C, and A → C | Noise filtering / delay |

**The toggle switch is the direct formalisation of your bistable switch image.** Two mutually inhibiting regulators have two stable states — a binary memory bit built from genes.

---

## From structure to prediction

| Question | Method |
| --- | --- |
| Which nodes are essential? | Network centrality + knockout simulations |
| What happens if I knock this out? | In-silico perturbation on the network |
| Which genes act together? | Module detection (community detection) |
| Which module drives the disease? | Differential network analysis |
| What is the stable state? | Attractor analysis of the GRN model |

---

## The connection to single-cell data

The network edges are usually **inferred**, not measured:

- **co-expression** gives statistical evidence
- **ChIP-seq** gives physical evidence
- **genetic perturbation** gives causal evidence

Inference is an inference problem with the same pitfalls as [machine-learning-bioinformatics.md](machine-learning-bioinformatics.md):

| Pitfall | Consequence |
| --- | --- |
| Correlated expression ≠ regulation | False edges |
| Confounding by cell type | A cell-type difference appears as a regulatory edge |
| Mixed static snapshots | Temporal edges fabricated from cross-sectional data |

---

## The deep connection to DNA computing

A Boolean network is a **molecular computer** governed by the chemistry of the cell. DNA computing in [dna-computing.md](dna-computing.md) builds circuits out of synthetic DNA; a GRN builds them out of evolved regulation.

**Same idea, two directions:**

| DNA computing | Systems biology |
| --- | --- |
| Build a gate from DNA strands | Discover a gate in a GRN |
| Input strand → output strand | TF → target gene |
| Design a circuit | Map an existing circuit |
| Strand displacement = computation | Regulation = computation |

> A cell **is** a molecular computer. DNA computing is the attempt to build one deliberately.

---

## The chain forward

You now know **how genes form networks that decide cell fate**. The final question is **whether such a network can be deliberately engineered** — and whether computation itself can be built from the same molecules.

→ [pathways.md](pathways.md) · [cell-differentiation.md](cell-differentiation.md) · [dna-computing.md](dna-computing.md) · [Back to spine](how-to-read.md)
