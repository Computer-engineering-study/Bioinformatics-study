# 🧫 Molecular Biology Techniques — how the measurements are actually made

## The big question

Every page in this repo starts with "we measured…". **Measured how?** This page lists the wet-lab techniques, and — crucially — what each technique can and cannot see.

> Understanding the technique is how you know the limits of the dataset.

---

## The core techniques

| Technique | What it does | Key idea |
| --- | --- | --- |
| **PCR** | Amplify a DNA region | Exponential copying with primers |
| **qPCR / RT-qPCR** | Measure RNA amount | Copy + fluorescence threshold |
| **Gel electrophoresis** | Separate DNA by size | Smaller fragments move further |
| **Restriction digest** | Cut DNA at a sequence | Sequence-specific scissors |
| **Ligation** | Join DNA ends | Glue |
| **Cloning / plasmids** | Copy a gene in bacteria | Amplify in a living host |
| **CRISPR-Cas9** | Edit/extract a sequence | Programmable cut |
| **Sanger sequencing** | Read a sequence | Chain termination |
| **Sequencing (NGS)** | Read millions of sequences | See [sequencing-technologies.md](sequencing-technologies.md) |
| **Western blot** | Detect a protein | Antibody + size |

---

## PCR — the single most important technique

![PCR cycles showing DNA denaturation, primer annealing, and extension to amplify a target](img/pcr-cycle-libretexts.jpg)

*Image: [PCR amplification diagram](https://bio.libretexts.org/Bookshelves/Microbiology/Microbiology_Laboratory_Manual_(Hartline)/01%3A_Labs/1.31%3A_PCR).*

### Three steps per cycle

| Step | Temperature | What happens |
| --- | --- | --- |
| **Denature** | ~95°C | Strands separate |
| **Anneal** | ~55°C | Primers bind |
| **Extend** | ~72°C | Polymerase copies the template |

Repeat 30 times: $2^{30} \approx 10^{9}$ copies.

### Why this matters computationally

| Concept | Meaning |
| --- | --- |
| **Primer** | A short sequence that defines *exactly where* amplification starts |
| **Amplicon** | The region between two primers |
| **Specificity** | A primer binds only where its sequence matches — a **string match** |

> PCR is literally **string matching implemented in chemistry**: a primer binds to a sequence if and only if it matches. Everything in [dna-computing.md](dna-computing.md) exploits this operation.

### Amplicon sequencing

Sequence a targeted region (e.g. a gene panel or a 16S region) at very high depth. Cheaper than WGS. This is how clinical gene panels work.

---

## CRISPR — programmable sequence targeting

The key trick of CRISPR-Cas9:

- **Cas9** is an enzyme that cuts DNA
- **Guide RNA** specifies where to cut, by matching a 20-base target
- **The cut** can disable a gene (knockout) or allow a new sequence to be inserted

| Concept | Meaning for a bioinformatician |
| --- | --- |
| Guide sequence | A 20-mer string you design |
| Off-targets | Other sequences similar to the guide |
| PAM | A 3-base motif needed next to the target |
| Knockout | The gene loses function |

**The computational frontier:** choosing guide RNAs with minimal off-target binding is a **string search problem** — scan the genome for approximate matches.

---

## qPCR — measuring RNA expression without sequencing

qPCR measures the quantity of a specific RNA transcript. Cycle threshold ($C_t$) is the cycle at which fluorescence crosses a threshold:

$$ \text{higher } C_t \Rightarrow \text{lower amount of starting RNA} $$

**Why use it:** cheaper than RNA-seq for validating a handful of genes. **Why it's not a replacement:** it needs a primer per gene, and you must choose the genes in advance — impossible for discovery.

---

## Electrophoresis — separating by size

DNA is negatively charged, so it moves toward the positive electrode through a gel. Smaller fragments travel further.

**This is a physical size filter** — and that exact operation is the step in Adleman's DNA computing algorithm that keeps only strands of the correct length ([dna-computing.md](dna-computing.md)).

---

## The measurement → data mapping

| If the question is… | Use | Output |
| --- | --- | --- |
| What is the DNA sequence? | WGS | FASTQ → BAM → VCF |
| Which genes are expressed? | RNA-seq | count matrix |
| Which RNA is most abundant? | qPCR | $C_t$ values |
| Where does this protein bind? | ChIP-seq | peaks |
| Which chromatin is open? | ATAC-seq | peaks |
| Is this DNA methylated? | Bisulfite-seq | methylation per position |
| How much of this protein? | Western blot / proteomics | band intensity / MS counts |
| Is this variant in a cell line? | Amplicon sequencing | deep read counts |

---

## Limitations to state when interpreting data

| Technique | Limitation |
| --- | --- |
| PCR | Primer dimers, amplification bias, contamination |
| qPCR | Needs a reference gene; relative quantification |
| Bulk RNA-seq | Averages cell types — hides heterogeneity |
| WGS | Cannot resolve repeats without long reads |
| ChIP-seq | Antibody specificity |
| CRISPR | Off-target edits |
| Western blot | Antibody cross-reactivity |

**Every limitation is a source of a false positive.** Reading the methods section of a paper is how you know what to distrust in the results.

---

## The chain forward

You now know **how the data is physically made**. The last question is the conceptual one: **if DNA is a manipulable string, can it be a computer?**

→ [sequencing-technologies.md](sequencing-technologies.md) · [dna-computing.md](dna-computing.md) · [Back to spine](how-to-read.md)
