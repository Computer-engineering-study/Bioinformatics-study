# 🔬 Variants and Mutation — finding the differences

## The big question

Every two people differ by roughly **1 in 1000 bases** — about 3 million positions in the 3-billion-letter genome. **Which of these differences matter, and how do we find them from raw reads?**

---

## The vocabulary — four words people mix up

| Term | Meaning | Where it lives |
| --- | --- | --- |
| **Mutation** | The physical event of a change | At the molecular level |
| **Variant** | A difference observed between sequences | In the data |
| **Allele** | One version of a variant at a locus | In the population |
| **Polymorphism** | A variant present in >1% of the population | In the population |

**The point:** "mutation" describes the *event*, "variant" describes the *observation*. A variant is a mutation somebody managed to detect. That distinction is not pedantry — variant calling is about detection, not about the event.

---

## The classes of variant, by size

| Type | Size | Example | Detection |
| --- | --- | --- | --- |
| **SNV / SNP** | 1 base | A → G | Easy with short reads |
| **MNP** | a few adjacent bases | AC → GT | Easy |
| **Insertion** | 1 to many bases | — | Needs CIGAR |
| **Deletion** | 1 to many bases | — | Needs CIGAR |
| **Indel** | the general term | ins or del | Moderate |
| **Structural variant (SV)** | >50 bp | deletion, duplication, inversion, translocation | Hard — needs long reads |
| **CNV** | copy number change | 1 copy → 3 copies | Needs depth analysis |

![Examples of structural variants, including insertion, inversion, translocation, deletion, and copy-number changes](img/structural-variant-types.png)

*Image: [Structural variation overview](https://gatk.broadinstitute.org/hc/en-us/articles/9022476791323-Structural-Variants).*

### Why SNVs are easy and SVs are hard

A short read (150 bp) covering an SNV contains the whole variant = the signal is inside one read.

A short read covering a 10 kb deletion contains *at most* one breakpoint, and the breakpoint may fall in a repeat region. = the signal is fragmented, ambiguous.

That single difference explains the entire short-read vs long-read debate in [sequencing-technologies.md](sequencing-technologies.md).

---

## How variant calling works — the pipeline

```
FASTQ → align to reference → BAM → pileup → filter → VCF
```

### Step 1 — align
Each read is placed on the reference. Now you know, for every position, which reads cover it.

![IGV genome-browser view of aligned sequencing reads and coverage around a genomic region](img/igv-read-alignment-example.png)

*Image: [Viewing read alignments in IGV](https://rnabio.org/module-02-alignment/0002/05/02/AlignVis_IGV/).*

### Step 2 — pileup
Stack all reads at each position:

```
position 100,234
reference:  A
reads:      A A A G A A G A A A      ← 7 A's, 3 G's
```

### Step 3 — decide
Is this position a **variant**, or is it **noise**? Three observables decide:

| Signal | Question |
| --- | --- |
| **Depth** | How many reads cover this position? |
| **Allele fraction** | What fraction carry the variant? |
| **Quality / MAPQ** | How reliable are those reads? |

The **allele fraction** is the key number:

| Observation | Interpretation |
| --- | --- |
| ~50% variant | Heterozygous — one of the two chromosome copies |
| ~100% variant | Homozygous alternative — both copies |
| ~25% variant | Possible somatic / subclonal / contamination |
| ~2% variant | Noise, or very low-level somatic |

### Step 4 — filter
Real callers emit many false positives. Filters remove:

- Low depth (e.g. DP < 10)
- Low mapping quality (MAPQ < 20)
- Strand bias (variant on only one strand → sequencing artifact)
- Too close to indels (alignment artefacts)
- Low base quality

**`FILTER = PASS`** in a VCF means "survived all these filters". It does not mean "true".

---

## What variant calling actually outputs

A VCF line, again, but now you understand each field:

```
chr1  10234  .  A  G  850  PASS  DP=30;AF=0.5  GT:DP  0/1:30
```

| Field | Reading |
| --- | --- |
| `A` → `G` | a substitution |
| `QUAL=850` | strong confidence (Phred-scaled) |
| `DP=30` | covered by 30 reads |
| `AF=0.5` | half the reads carry it → heterozygous |
| `0/1` | the genotype call |

---

## Annotation — from "what changed" to "so what"

A variant is useless until you know **which gene it lands in** and **what it does to the protein**.

| Consequence class | Meaning | Severity |
| --- | --- | --- |
| **Synonymous** (silent) | Same amino acid | Low |
| **Missense** | Different amino acid | Variable |
| **Nonsense** | Creates a stop codon → truncated protein | High |
| **Frameshift** | Indel not divisible by 3 → wrong from here on | High |
| **Splice-site** | Breaks an intron boundary | Predictable, often high |
| **In-frame indel** | Multiple of 3 | Moderate |
| **UTR / promoter** | Regulatory, not coding | Variable |

### The genetic code link

Remember from [central-dogma.md](central-dogma.md) that the code is **degenerate** — many codons code the same amino acid. That redundancy is exactly why **synonymous variants** exist: the 3rd codon position often changes without changing the protein.

> A single base change can be harmless (synonymous) or devastating (frameshift). The position and the reading frame decide which.

![Diagram comparing silent, missense, and nonsense point mutations and their effects on a codon](img/codon-mutation-consequences.png)

*Image: [Types of point mutations](https://bio.libretexts.org/Courses/MiraCosta_College/Biotechnology_in_Society/08%3A_Genotype_to_Phenotype_and_Mutations/8.05%3A_Types_of_Mutations).*

---

## What mutation does across generations

Mutation is the raw material of evolution, and it acts on a population on a timescale of generations.

For a rare dominant mutation:

$$P(\text{fix}) \approx 2s$$

where $s$ is the selection coefficient. For a neutral (deleterious-neutral or truly neutral) variant, fixation probability is $1/(2N)$ in a diploid population — tiny. That is why most novel mutations disappear.

That connects directly to:

- **Selection** — none of this affects the protein
- **Drift** — random change of allele frequency, dominant in small populations
- **Population genetics** — allele frequencies over generations

→ see [evolution-and-phylogenetics.md](evolution-and-phylogenetics.md)

---

## A worked mental picture

| Step | What you have |
| --- | --- |
| Sequence the sample | 300 million short reads |
| Align to reference | 98% map uniquely |
| Pileup | 30× coverage at most positions |
| Call variants | ~4 million candidate differences |
| Filter | ~3 million pass |
| Annotate | ~10,000 in coding regions |
| Prioritise | ~200 look damaging |
| Interpret | 1 or 2 explain the patient |

> **This "funnel" is the real work of a genomics pipeline.** The bioinformatics is mostly about making the funnel narrow correctly without discarding the true signal.

---

## The chain forward

You now know **what changed in the genome**. The next question is **what the cell is doing right now** — and that is measured not by DNA but by RNA.

→ Next: [rna-seq.md](rna-seq.md) · [epigenetics.md](epigenetics.md) · [Back to spine](how-to-read.md)
