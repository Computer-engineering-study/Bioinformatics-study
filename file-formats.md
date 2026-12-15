# 📁 File Formats — how sequencing data is stored

## The big question

The sequencer produced hundreds of millions of reads with quality scores. **How is that stored so a computer can process it without running out of memory?**

Every format in this page exists to answer a specific engineering problem: *this data is too big to hold in memory, too noisy to trust blindly, or too repetitive to store naively.*

---

## The formats, in the order you meet them

![FASTQ, BAM, and VCF as successive data types in a population-genomics workflow](img/file-formats-popgenomics.jpg)

*Image: [Population-genomics file workflow](https://www.cd-genomics.com/pop-genomics/resources/prepare-fastq-bam-vcf-population-genomics-analysis.html).*

```
sequencer → FASTQ → (QC) → aligned → SAM → (sorted/indexed) → BAM/CRAM → variants → VCF
```

| Format | Holds | Text or binary | Size |
| --- | --- | --- | --- |
| **FASTA** | Sequences only | Text | Small |
| **FASTQ** | Sequences + quality | Text | Large |
| **SAM** | Reads aligned to a reference | Text | Very large |
| **BAM** | Same as SAM | Binary, compressed | ~5× smaller |
| **CRAM** | Same, reference-based compression | Binary | Even smaller |
| **VCF** | Variants | Text | Small |
| **BED** | Genomic intervals | Text | Tiny |
| **GTF / GFF** | Gene annotations | Text | Small |

---

## FASTA — the simplest one

```
>seq1 description of the sequence
ATGCGTACGTAGCTAGCTAGCTAG
```

Three rules:
1. Header line starts with `>`
2. Sequence follows on one or more lines
3. **No quality information**

**Used for:** reference genomes, protein sequences, any plain sequence.

> A FASTA file is just a string with a name tag. When someone says "the genome is a string", this is the file they mean.

---

## FASTQ — FASTA plus quality

```
@read1
ATGCGTACGT
+
IIIIIIIIII
```

| Line | Content |
| --- | --- |
| 1 | `@` + read name |
| 2 | the bases |
| 3 | `+` (separator) |
| 4 | one quality character **per base** |

### The quality score — Phred scale

$$Q = -10 \log_{10}(P_{\text{error}})$$

| Q | Error probability | Meaning |
| --- | --- | --- |
| 10 | 1 in 10 | 90% accurate |
| 20 | 1 in 100 | 99% accurate |
| 30 | 1 in 1000 | 99.9% accurate |
| 40 | 1 in 10,000 | 99.99% accurate |

**Q30 is the usual threshold.** Anything below Q20 is usually filtered out in QC.

**Why this matters:** without quality scores you would trust every base equally. With them, the aligner can down-weight a low-quality base instead of treating it as a fact.

---

## SAM — reads placed on the reference

Sequencing gives you short reads. You then find where each read sits in the reference genome. SAM is the record of that placement.

### The essential columns

| Column | Name | What it says |
| --- | --- | --- |
| 1 | QNAME | read name |
| 2 | FLAG | bit flags (is it paired? mapped? reverse strand?) |
| 3 | RNAME | which chromosome |
| 4 | POS | position (1-based) |
| 5 | MAPQ | mapping quality — how sure the aligner is |
| 6 | CIGAR | how the read aligns (matches, insertions, deletions) |
| 10 | SEQ | the read sequence |
| 11 | QUAL | base qualities |

### CIGAR — worth understanding properly

`10M2I5M3D` means:

- `10M` — 10 bases match
- `2I` — 2 bases inserted in the read (present in read, absent in reference)
- `5M` — 5 more matches
- `3D` — 3 bases deleted (present in reference, absent in read)

> **CIGAR is where insertions and deletions actually live.** Variant callers read CIGAR to find them.

### FLAG — the bitmask

| Bit | Meaning |
| --- | --- |
| 0x1 | paired |
| 0x2 | properly paired |
| 0x4 | unmapped |
| 0x10 | reverse strand |
| 0x40 | first in pair |
| 0x80 | second in pair |
| 0x100 | secondary alignment |
| 0x400 | duplicate |

A read with FLAG = 99 = 1+2+32+64 = paired, properly paired, mate reverse, first in pair. Flags are a **compact way to store many booleans in one integer** — a nice CS pattern.

---

## BAM and CRAM — same data, smaller

| Format | What it is | When to use |
| --- | --- | --- |
| SAM | plain text | debugging, small files |
| **BAM** | BGZF-compressed binary SAM | the default working format |
| CRAM | reference-based compression | long-term archive |

**BAM is still sorted and indexed.** Sorting by position + `.bai` index lets you ask "what reads cover position 5,000,000?" without reading the whole file. That index is why you never scan a BAM linearly.

---

## VCF — the variants only

After alignment, you don't keep all the reads. You keep **the differences** from the reference.

```
#CHROM POS     ID REF ALT QUAL FILTER INFO          FORMAT  SAMPLE1
chr1   10234   .  A   G   850  PASS   DP=30;AF=0.5 GT:DP   0/1:30
```

| Field | Meaning |
| --- | --- |
| REF / ALT | reference base / observed variant |
| QUAL | confidence in this variant |
| FILTER | PASS = passed filters |
| INFO | annotations — depth (DP), frequency (AF), etc. |
| FORMAT | per-sample fields |
| GT | genotype: `0/0` ref, `0/1` het, `1/1` hom alt |

**`0/1` means heterozygous** — one copy of each allele. **`1/1` means homozygous alt** — both copies carry the variant. That's the whole genotype vocabulary.

---

## BED and GTF — intervals and annotations

**BED** — a genomic interval:
```
chr1   1000   2000   geneA   0   +
```
`chromosome  start  end  name  score  strand` — **0-based, half-open** [start, end).

**GTF / GFF** — the same idea, plus what the interval *is*:
```
chr1  HAVANA  gene  1000  2000  .  +  .  gene_id "ENSG000001"; gene_name "BRCA1";
```

**Watch the coordinate trap:** BED is 0-based half-open, GTF is 1-based closed, SAM/VCF are 1-based. Mixing them up produces off-by-one errors that look like real biology. **This is the single most common bug in bioinformatics code.**

---

## The whole pipeline as a picture

```
sample
  │
  ├─ DNA ──► FASTQ ──► align ──► BAM ──► variant calling ──► VCF
  │                                                    │
  │                                                    └─► annotation (BED/GTF + GO)
  │
  └─ RNA ──► FASTQ ──► align/quantify ──► count matrix ──► differential expression
```

---

## A note on your repo

The existing page [Sequence Analysis Terminology.md](Sequence%20Analysis%20Terminology.md) lists these formats as a glossary. This page is the *narrative* version: what each format is for, why it exists, and what breaks if you mix them up. Read the glossary for definitions, this page for the reasoning.

---

## The chain forward

You now know **what the data looks like on disk**. The next question is **what you do with it** — and the first thing you ever do is compare the reads to a reference, which is alignment.

→ Next: [sequence-alignment.md](sequence-alignment.md) · [Back to spine](how-to-read.md)
