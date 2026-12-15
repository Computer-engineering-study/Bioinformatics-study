# 🔗 Sequence Alignment — comparing strings that changed over time

## The big question

Two sequences differ. **How different?** Not just "how many letters differ" — because biology also inserts and deletes letters, and a single insertion shifts everything after it.

Sequence alignment is the algorithm family that answers this correctly.

---

## The core problem, stated plainly

| Sequence | |
| --- | --- |
| A | `ATGCTAGCTAG` |
| B | `ATGCAGCTAG` |

You can see they differ by one base. But now:

| Sequence | |
| --- | --- |
| A | `ATGCTAGCTAG` |
| B | `ATGC-TAGCTAG` |

Those are actually **the same** sequence, just with one insertion. If you naively compare position by position, you get 11 mismatches. If you align them properly, you get 1 insertion and 0 mismatches.

> **Alignment = deciding where the gaps go.** Once gaps are placed, differences become meaningful.

---

## Why this matters biologically

Sequences evolve by:

- **Substitution** — one base replaced by another
- **Insertion** — a base is added
- **Deletion** — a base is removed

Mutations accumulate over time. So:

$$ \text{similarity} \propto \text{relatedness} $$

**Alignment is how we measure similarity, and similarity is how we infer relatedness.** That's why alignment is central to phylogeny, annotation, and structure prediction.

---

## Scoring — you need a number to optimise

To say "this alignment is better than that one" you need a score.

| Event | Typical score |
| --- | --- |
| Match | positive (+1 to +2) |
| Mismatch | negative (−1) |
| Gap open | large negative (−5 to −10) |
| Gap extend | small negative (−1) |

### Why gap open is penalised more than gap extend

A single deletion of 10 bases is **one event**. Two separate deletions of 1 base each are **two events**. Charging a big penalty to open a gap and a small one to extend it matches the biology.

### The substitution matrix

Not all mismatches are equal. Changing Isoleucine to Leucine (very similar amino acids) costs the protein much less than changing Tryptophan to Glycine (opposite chemistry).

| Matrix | Used for | Idea |
| --- | --- | --- |
| **PAM** | Close relatives | Small evolutionary distance |
| **BLOSUM62** | Standard for proteins | Derived from observed substitutions in conserved blocks |

**BLOSUM62 is the default.** It encodes real statistics: how often each substitution is seen in aligned conserved regions.

---

## Pairwise alignment — three flavours

![Alignment paths illustrate matches along diagonals and gaps as horizontal or vertical steps](img/sequence-alignment-paths.png)

*Image: [Pairwise sequence alignment paths](https://www.insilicodesign.com/en/post/pairwise-sequence-alignment-revealing-genetic-differences-and-similarities).*

### 1. Global (Needleman–Wunsch)

Aligns **the whole length of both** sequences.

- Use when: sequences are similar in length and related throughout
- Example: comparing two alleles of the same gene

### 2. Local (Smith–Waterman)

Finds the **best matching sub-region**, ignoring the rest.

- Use when: sequences share only a domain or motif
- Example: does this new protein contain a known kinase domain?

### 3. Semi-global / glocal

Align one sequence fully against a substring of the other.

- Use when: one sequence is a fragment of the other
- Example: aligning a read to a reference genome

---

## The algorithm you should be able to draw

The DP table is the heart of it. Rows are one sequence, columns are the other.

```
        A   T   G   C
    ┌───┬───┬───┬───┬───┐
    │ 0 │ -1│ -2│ -3│ -4│
    ├───┼───┼───┼───┼───┤
 A  │ -1│ 1 │ 0 │ -1│ -2│
    ├───┼───┼───┼───┼───┤
 T  │ -2│ 0 │ 2 │ 1 │ 0 │
    ├───┼───┼───┼───┼───┤
 G  │ -3│ -1│ 1 │ 3 │ 2 │
    └───┴───┴───┴───┴───┘
```

Each cell takes the **max of three moves**:

1. **Diagonal** — match the two current characters (add match/mismatch score)
2. **Up** — gap in sequence 2 (add gap penalty)
3. **Left** — gap in sequence 1 (add gap penalty)

Trace back from the bottom-right to the top-left to recover the alignment.

**Complexity:** $O(mn)$ time and $O(mn)$ space. For two 1000-base sequences: about a million cells — trivial. For a read against a 3-billion-base genome: impossible.

---

## So how does real read alignment work at genome scale?

Nobody runs Smith–Waterman of a read against 3 billion bases. Real aligners (BWA, Bowtie2, minimap2) use **seeding + extension**:

```
1. Take the read
2. Break into short seeds (e.g. 20-mer)
3. Find exact matches of the seeds using an index (FM-index / suffix array)
4. For the few candidate positions, run local alignment
5. Report the best hit with a MAPQ score
```

| Trick | Effect |
| --- | --- |
| Index the genome (FM-index) | Lookup in O(read length) instead of O(genome) |
| Seed first, align later | Avoids the $O(mn)$ wall |
| Banded DP | Align only near the diagonal when sequences are close |
| Burrows–Wheeler transform | Compresses the genome **and** makes it searchable |

> **This is a beautiful CS result:** the Burrows–Wheeler transform (also used in `bzip2`) makes a 3 Gb genome both tiny on disk **and** searchable in time proportional to the read length, not the genome length.

---

## Multiple sequence alignment

Aligning 2 sequences is easy. Aligning $k$ sequences is hard — it is **NP-hard** in general.

Approaches:

| Method | Idea | When |
| --- | --- | --- |
| Progressive | Align closest pair, add next closest | Standard (ClustalW, MAFFT) |
| Iterative | Refine the result repeatedly | Better quality |
| Consistency-based | Use pairwise evidence globally | T-Coffee |

**What you get from an MSA:**

- **Conserved columns** — positions that don't change → functionally important
- **Variation columns** — positions that tolerate change
- **Gap patterns** — where insertions/deletions are tolerated
- **A distance matrix** → feed into [phylogenetic trees](evolution-and-phylogenetics.md)

---

## The connection to database search

**BLAST** (Basic Local Alignment Search Tool) does not do full alignment. It does:

1. Find short high-scoring word matches (**seed**)
2. Extend them in both directions without gaps
3. Keep high-scoring pairs (HSPs) and report them

It is fast because it is **heuristic** — it can miss alignments, but it is orders of magnitude faster. That trade-off (sensitivity vs speed) is the recurring theme of bioinformatics algorithms.

---

## Reading the scores

| Score | What it means |
| --- | --- |
| **Raw score** | Depends on length and matrix — not comparable across searches |
| **E-value** | Expected number of hits this good by chance in a database of this size |
| **Bit score** | Normalised raw score |

**The E-value is the one to read.**

| E-value | Interpretation |
| --- | --- |
| $10^{-50}$ | Essentially certainly homologous |
| $10^{-5}$ | Likely related |
| $0.1$ | Probably chance |
| $>1$ | Chance |

> E-value scales with database size. A hit with E=0.001 is impressive in a small database and unimpressive in a huge one — which is exactly why the E-value exists.

---

## The chain forward

You can now compare two sequences. From comparisons you get **differences**. Differences between a sample and a reference are what we call **variants**.

→ [variants-and-mutation.md](variants-and-mutation.md) · [algorithms.md](algorithms.md) · [Back to spine](how-to-read.md)
