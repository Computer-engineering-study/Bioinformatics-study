# ⚙️ Algorithms for Bioinformatics — the computer-science view

## The big question

Everything earlier in this repo used algorithms without naming them. This page names them, states their complexity, and explains the trade-offs. This is the **CS spine of bioinformatics**.

> If you come from computer science, this is your entry point. If you come from biology, this is what to learn next.

---

## The 10 algorithms that matter

| Algorithm | Problem it solves | Complexity | Page |
| --- | --- | --- | --- |
| Smith–Waterman | Local alignment | $O(mn)$ | [alignment](sequence-alignment.md) |
| Needleman–Wunsch | Global alignment | $O(mn)$ | [alignment](sequence-alignment.md) |
| BLAST | Heuristic database search | ~$O(n)$ after indexing | [alignment](sequence-alignment.md) |
| Suffix array / FM-index | Genome indexing | $O(n)$ build, $O(|q|)$ query | [alignment](sequence-alignment.md) |
| k-mer counting | k-mer spectra, QC | $O(N)$ | this page |
| De Bruijn graphs | Genome assembly | $O(N)$ | this page |
| HMM (Viterbi/forward) | Gene finding, profile HMMs | $O(nk^2)$ | this page |
| Needleman–Wunsch (banded) | Fast alignment near diagonal | $O(mw)$ | [alignment](sequence-alignment.md) |
| Hierarchical clustering | Expression clustering | $O(n^2\log n)$ | this page |
| Graph algorithms | Pathway / network analysis | varies | [pathways.md](pathways.md) |

---

## 1. K-mers — the fundamental unit of modern bioinformatics

A **k-mer** is a subsequence of length $k$. For k=3, the string `ATGCA` has k-mers: `ATG`, `TGC`, `GCA`.

### Why k-mers matter

| Use | How |
| --- | --- |
| **Alignment seeding** | Index the genome by k-mer, look up read k-mers |
| **Quality control** | A k-mer appearing once = likely sequencing error |
| **Genome size estimation** | Count how many k-mers appear twice → heterozygosity |
| **Species identification** | k-mer profile is a fingerprint |
| **Assembly** | de Bruijn graph is built entirely on k-mers |

**The k-mer count is why data structures matter:** there are $4^k$ possible k-mers. For k=21, $4^{21}\approx4.4\times10^{12}$ — you cannot allocate a table that big. Real tools use **minimizers** and **Bloom filters**.

---

## 2. Genome assembly — the de Bruijn graph

![Sequencing reads decomposed into k-mers and connected into a de Bruijn graph for assembly](img/de-bruijn-graph-example.jpg)

*Image: [De Bruijn graph assembly explanation](https://iba-amrt.vlabs.ac.in/exp/debruijn-graph/theory.html).*

### The problem

You have millions of short reads. You don't have the original sequence. **Reconstruct it.**

> This is the inverse of sequencing. Sequencing breaks a string into reads; assembly glues reads back into a string.

### Why naive overlap does not scale

All-pairs overlap: $O(N^2)$ for $N$ reads. With 100M reads that is $10^{16}$ comparisons. Impossible.

### De Bruijn graph approach

Make each **k-mer a node** (or each (k−1)-mer an edge). An edge exists if two k-mers overlap by k−1 bases.

```
Read: ATGCA  →  ATG → TGC → GCA
```

**Assembly becomes finding a path through the graph** (an Eulerian path). Complexity: linear in the number of k-mers.

| Approach | Complexity | Good for |
| --- | --- | --- |
| Overlap-Layout-Consensus | $O(N^2)$ | Long reads (fewer of them) |
| **De Bruijn graph** | $O(N)$ | Short reads (many of them) |

**The trade-off:** de Bruijn graphs collapse repeats. If the same k-mer appears twice in the genome, the graph merges those branches. Multiplicity information is what tools (e.g. de Bruijn with coverage) try to recover.

### The graph is the reason repeats cause trouble

```
A → B → C
     ↘ C → D     ← C reached two ways in the graph
```

A repeat creates a **bubble** in the graph — the assembler can't tell which branch is which. That is why repeat resolution needs either **long reads** or **paired-end** information.

---

## 3. Hidden Markov Models — sequence labelling

**What an HMM does:** assign a state to each position in a sequence, where the state is hidden and the sequence is the observation.

**Where it is used:**

| Application | States | Observations |
| --- | --- | --- |
| **Gene finding** | exon / intron / intergenic | nucleotides |
| **CpG island detection** | island / non-island | nucleotides |
| **Profile HMM for a family** | match / insert / delete | amino acids |
| **Chromatin state** | promoter / enhancer / silent | histone marks |

### The three classic questions

| Question | Algorithm | Complexity |
| --- | --- | --- |
| What is the most likely state path? | **Viterbi** | $O(nk^2)$ |
| What is the probability of the sequence? | **Forward** | $O(nk^2)$ |
| How do I learn the parameters? | **Baum–Welch** | iterative |

**Why HMMs rather than a simple classifier:** the *state* at position $i$ depends on the state at position $i-1$. An exon is not an isolated character — it is an extended region. HMMs encode that dependence explicitly.

**Modern replacement:** deep learning (CNNs, transformers) for many of these tasks — but HMMs remain the interpretable baseline, and profile HMMs (Pfam) are still the standard way to define a protein family.

---

## 4. Graph and network algorithms

Biological networks (pathways, PPI, gene regulatory) are graphs. Standard algorithms apply:

| Task | Algorithm |
| --- | --- |
| Shortest path | Dijkstra / BFS |
| Central nodes | Degree, betweenness, eigenvector centrality |
| Clusters / modules | Louvain, spectral clustering |
| Differential network | Compare edge weights between conditions |
| Random walks with restart | Prioritise disease genes |

**See [pathways.md](pathways.md) and [systems-biology.md](systems-biology.md).**

---

## 5. Suffix arrays and the FM-index

The single most important data structure in genomics tools.

**The problem:** search a 3-billion-letter string for a 100-letter pattern in $O(|pattern|)$ time, not $O(genome)$.

**The solution:**

1. Build a suffix array — sorted index of all suffixes → $O(n)$ with SA-IS algorithm
2. Build the Burrows–Wheeler transform on top → compressible
3. Query in $O(|pattern|)$ by backward search

**Why it matters:** a genome FASTA is ~3 GB uncompressed. With FM-index + BWT it becomes ~700 MB **and** becomes searchable in 100 steps. This is the trick that made read alignment at genome scale possible.

> Same BWT as in `bzip2`. A compression algorithm from early 90s data compression is the core of modern genomics. That's not a coincidence — both are about indexing repetitive text.

---

## 6. Complexity table — what to expect

| Task | n | Feasible? |
| --- | --- | --- |
| Pairwise alignment | 2 × 1 kb | Yes, $O(n^2)$ = 1M cells |
| Read vs genome | 150 bp vs 3 Gb | Only with indexing |
| Genome–genome alignment | 3 Gb vs 3 Gb | No, needs heuristics (minimap2) |
| k-mer counting | 100M reads × 150 | Yes, $O(N)$ with hash table |
| All-pairs protein comparison | 20,000 × 20,000 | Only with prefiltering |
| Multiple alignment of 1000 sequences | — | Only progressive/heuristic |

**Pattern:** bioinformatics is not about hard algorithms; it is about **making $O(n^2)$ problems linear through indexing and heuristics**. Every major tool is an application of that idea.

---

## 7. What to implement yourself to understand it

| Implement | Learn |
| --- | --- |
| Needleman–Wunsch (50 lines) | DP tables, alignment logic |
| k-mer counter (20 lines) | The data structure behind everything |
| de Bruijn assembly (100 lines) | Graph-based assembly, repeats |
| Simple HMM + Viterbi (80 lines) | Sequence labelling |
| Suffix array (built naively, then SA-IS) | Why indexing works |

> **Do not skip this.** Running BWA and reading a paper about BWT are not the same as having built an index. Building the naive version is what makes the fast version make sense.

---

## The chain forward

You now know **the core algorithms of the field**. The next question is **how the same problems look to a machine-learning lens** — and where that lens misleads.

→ [sequence-alignment.md](sequence-alignment.md) · [machine-learning-bioinformatics.md](machine-learning-bioinformatics.md) · [Back to spine](how-to-read.md)
