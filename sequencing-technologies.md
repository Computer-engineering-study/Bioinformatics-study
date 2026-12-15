# 🧪 Sequencing Technologies — reading the information

## The big question this page answers

The previous pages described DNA as a string. **But how do we actually read the string?** Nobody can see nucleotides. Sequencing is the technology that converts a physical molecule into a digital string.

> Everything computational in bioinformatics starts with a **sequencer** turning molecules into a text file.

---

## The core trick (why sequencing works at all)

All sequencing methods rest on one chemical fact: **complementary bases pair up**.

```
A  pairs with  T
C  pairs with  G
```

If you know one strand, you know the other.

The trick, in four steps:

1. Break DNA into millions of **small fragments**
2. **Read each fragment** by letting it pair with labelled nucleotides
3. Get millions of short **reads** (strings of A/C/G/T)
4. **Overlap the reads** to reconstruct the original long sequence

> This is why bioinformatics is not optional. A single human genome is ~3 billion letters. Reading it produces about 100–300 billion letters of data. No human reads that. Algorithms do.

---

## First generation — Sanger sequencing (1977)

| Aspect | Detail |
| --- | --- |
| How | Chain termination with labelled dideoxynucleotides |
| Output | One long, very accurate read |
| Length | ~500–1000 bp per read |
| Accuracy | ~99.99% |
| Throughput | Low — one variant at a time |
| Still used | Yes — validating single variants, small plasmids |

**The "gold standard"** — if you need one sequence perfectly right, this is still the answer. It is slow and expensive, but accurate.

> Think of it as a **slow, extremely reliable single-threaded reader**.

---

## Second generation — massively parallel (NGS)

The revolution was not better chemistry. It was **parallelism**: instead of one read at a time, read millions of fragments simultaneously on a flow cell.

| Platform | Method | Read length | Character |
| --- | --- | --- | --- |
| **Illumina** | Sequencing-by-synthesis, reversible terminators | 50–300 bp | Dominant; very accurate, high throughput |
| **Ion Torrent** | Detects H⁺ released when a base is added | ~200 bp | Fast, cheaper |
| **Pyrosequencing (454)** | Detects light from pyrophosphate release | ~400–700 bp | Historical, discontinued |

**Illumina is the one you must know.** This is what "NGS" almost always means today.

### Why short reads are still the standard

- Accuracy is very high
- Cost per base is very low
- Most questions (variant calling, expression counting) don't need long reads

### What short reads *cannot* do

- Span long **repeats** — you cannot tell where a repeat starts or ends
- Resolve **structural variants** (large insertions, deletions, inversions)
- Phase **haplotypes** — which variants are on the same chromosome copy
- Connect **exons far apart** in a transcript

Those four gaps are exactly why third-generation sequencing exists.

---

## Third generation — long reads

| Platform | Method | Read length | Trade-off |
| --- | --- | --- | --- |
| **PacBio HiFi** | Single molecule, circular consensus | 15–25 kb | High accuracy (Q30+) |
| **Oxford Nanopore** | Protein pore, current changes as the strand passes | 10 kb–1 Mb | Portable, can read native RNA; historically higher error |
| **PacBio CLR** | Older single-pass | Long | Higher error rate |

### What long reads solve

| Problem | Why short reads fail | Why long reads win |
| --- | --- | --- |
| Repeats | Read too short to cover the repeat | One read spans the whole repeat |
| Structural variants | Breakpoints fall inside reads | Entire event sits in one read |
| Haplotypes | Variants never co-occur on one read | One read covers several variants |
| Full transcript isoforms | Splicing joins distant exons | One read covers exon–exon–exon |

---

## "What does sequencing actually do to my DNA?" — a walkthrough

```
1. Extract DNA from cells
2. Fragment it (physical or enzymatic)
3. Ligate adapters to the ends          ← these are the handles for PCR + sequencing
4. Amplify (optional) or not (PCR-free)
5. Load onto the flow cell
6. Sequencer reads base by base, emitting a base + a quality score
7. Output: FASTQ file (one per read)
8. Quality control → alignment → variant calling      ← the next pages
```

![Oxford Nanopore sequencing principle: DNA passes through a nanopore and changes in electrical current are used to infer sequence](img/nanopore-sequencing-principle.png)

*Image: [Oxford Nanopore sequencing](https://www.yourgenome.org/theme/what-is-oxford-nanopore-technologies-ont-sequencing/), credited there to Laura Olivares Boldú, Wellcome Connecting Science.*

**Note step 6: every base comes with a quality score.** The sequencer does not just say "A" — it says "A, and I'm 99.9% sure". That quality information is what the FASTQ format carries, and it is what quality control filters on.

---

## Key numbers to remember

| Fact | Value |
| --- | --- |
| Human genome size | ~3 × 10⁹ bp |
| Human genes | ~20,000 protein-coding |
| DNA length per cell | ~2 metres, packed into a ~6 µm nucleus |
| Sanger read length | ~500–1000 bp |
| Illumina read length | 50–300 bp |
| Nanopore read length | up to ~1 Mb |
| Typical sequencing depth (WGS) | ~30× |

---

## Sequencing by *what* you sequence

| Name | What it reads | Question it answers | Page |
| --- | --- | --- | --- |
| **WGS** (whole genome) | All DNA | What variants do I have? | [variants-and-mutation.md](variants-and-mutation.md) |
| **WES** (whole exome) | Only the ~1–2% coding regions | Cheaper variant discovery | [variants-and-mutation.md](variants-and-mutation.md) |
| **RNA-seq** | All mRNA | Which genes are active, and how much? | [rna-seq.md](rna-seq.md) |
| **ChIP-seq** | DNA bound by a protein | Where does this protein bind? | [epigenetics.md](epigenetics.md) |
| **ATAC-seq** | Accessible chromatin | Which DNA is "open"? | [epigenetics.md](epigenetics.md) |
| **Amplicon / targeted** | Specific regions | Deep coverage of a few genes | [variants-and-mutation.md](variants-and-mutation.md) |

---

## Why this page matters for the rest of the repo

| Downstream page | Starts from |
| --- | --- |
| [file-formats.md](file-formats.md) | The FASTQ output of this page |
| [sequence-alignment.md](sequence-alignment.md) | The reads produced here |
| [variants-and-mutation.md](variants-and-mutation.md) | Aligned reads from DNA sequencing |
| [rna-seq.md](rna-seq.md) | Reads from RNA sequencing |
| [assembly](algorithms.md) | Reads that must be glued back together |

---

## The chain forward

You now know **how the information is read**. The next question is **what the reading becomes** — a file with a defined format, a defined coordinate system, and a defined set of things that can go wrong.

→ Next: [file-formats.md](file-formats.md) · [Back to spine](how-to-read.md)
