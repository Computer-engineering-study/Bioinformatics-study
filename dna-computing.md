# 🧬 DNA Computing — using molecules as a computer

## Why this page is the punchline of the repo

Everything before this page treated DNA as something to **read**. But DNA is also a **physical string of symbols that we can synthesise and manipulate at will**.

That makes an obvious question unavoidable:

> **If DNA is a string, and chemistry can manipulate strings in parallel at a molecular scale, can DNA compute?**

The answer is yes — and DNA computing is what happens when you take [central-dogma.md](central-dogma.md) seriously as a *computer architecture*.

---

## The idea in one paragraph

A test tube contains **10¹⁵ DNA molecules**. Each molecule is a strand of stored symbols. Combinatorial chemistry can:

- make **every possible combination** of strands at once (massive parallelism)
- **filter** strands by a matching rule (hybridisation = string matching)
- **join** strands (ligation = concatenation)
- **cut** strands (restriction enzymes = substring deletion)
- **copy** strands (PCR = amplification)
- **read** the result (sequencing)

Every one of those operations is a **primitive on strings**. So a test tube is a machine with a mind-boggling parallel unit count and a slow, clumsy I/O.

---

## The founding experiment — Adleman, 1994

![Directed graph used to illustrate a Hamiltonian-path problem, the type of search Adleman encoded in DNA](img/hamiltonian-path-example.jpg)

*Image: [DNA computing and Hamiltonian paths](https://www.cim.mcgill.ca/~scott/RIT/dna_computing.html).*

Leonard Adleman solved the **Hamiltonian path problem** in DNA.

| | |
| --- | --- |
| Problem | Find a path visiting every node of a graph exactly once |
| Complexity | NP-complete |
| Encoding | Each node = a DNA sequence; each edge = a strand connecting two node sequences |
| Step 1 | Synthesis: generate strands for **every possible path** |
| Step 2 | PCR: amplify only paths that start and end correctly |
| Step 3 | Gel electrophoresis: keep strands of the right length (7 vertices) |
| Step 4 | Affinity purification: keep only paths containing every vertex |
| Step 5 | Sequencing: read off the answer |

**The scale of the trick:** the "generate all paths" step happens **simultaneously in one test tube**. The parallelism is chemical, not electronic.

**The honest caveat:** Adleman solved a 7-node graph. The number of strands needed grows exponentially with graph size — as does the error rate. DNA computing is not going to replace your laptop.

---

## What DNA computing is actually good at

| Strength | Why |
| --- | --- |
| **Massive parallelism** | 10¹⁵ molecules per tube, all reacting at once |
| **Information density** | 1 gram of DNA can store ~200 PB in theory |
| **Energy efficiency** | Molecular reactions need almost no power |
| **Long-term storage** | DNA is readable after thousands of years (unlike tapes) |
| **Nanoscale** | Computation happens at the size of the molecules themselves |

| Weakness | Why |
| --- | --- |
| **Slow** | Reactions take minutes to hours; CPUs take nanoseconds |
| **Error-prone** | Base-level errors, incomplete reactions |
| **Hard to read out** | Sequencing is slow and expensive relative to electronics |
| **No easy loops/conditionals** | You cannot "branch" cheaply in chemistry |
| **Reusability** | You consume the reagents |

**The right way to think about it:** DNA computing is not a competitor to silicon. It is a **special-purpose massively-parallel substrate** for problems that are combinatorial and tolerant of slowness.

---

## The four pillars of DNA computing

### 1. DNA storage — writing and reading

**Write:** synthesise a sequence that encodes your bits (A/C/G/T → 2 bits per base).
**Read:** sequence it back and decode.

| Design problem | Solution |
| --- | --- |
| Random access | Index each strand with a short address sequence |
| Errors | Reed–Solomon or similar error-correcting code |
| Coverage | Store many copies and majority-vote |
| Orientation | Mark the start of each strand |

**Why this is serious:** humanity's digital data doubles every few years; magnetic storage degrades in decades. DNA is the densest, most durable medium known.

### 2. DNA logic gates — computing with reactions

Instead of transistors, use **strand displacement**:

- A gate is a DNA complex that holds a strand
- An input strand binds → displaces an output strand
- The released output strand becomes the input of the next gate

Enabled: AND, OR, NOT, fan-out.

**The catch:** each gate consumes its input strand. Gates are not reusable — you need a fresh supply. This makes circuit design hard, and is why DNA circuits are small (tens of gates, not billions).

### 3. DNA origami — building nanoscale structures

A long scaffold strand (viral genome) is folded by hundreds of short "staple" strands into a chosen 2D or 3D shape.

**Use:** nano-breadboards for molecular computation, targeted drug delivery vessels, molecular sensors.

### 4. Combinatorial search — Adleman's trick

Generate **all candidates at once**, then filter chemically. The chemical filters (PCR, gel, affinity) each implement a *mathematical constraint*.

This is the "generate and test" paradigm made physical. The parallelism of generation is why it works at all.

---

## Worked example: a minimal DNA logic gate

**Goal:** implement `output = A AND B`

| Strand | Role |
| --- | --- |
| G | gate complex (contains output strand, blocked) |
| A, B | inputs |

Mechanism: only when **both** A and B bind (in order) is the output strand displaced. One input alone leaves the gate intact.

**What to take from it:** the "wire" is a strand, the "signal" is the presence of a strand, the "gate" is a DNA complex. Computation is entirely physical.

---

## Where DNA computing and bioinformatics meet

This is the part that connects the whole repo.

| DNA computing | Bioinformatics equivalent |
| --- | --- |
| Encoding information in sequences | [file-formats.md](file-formats.md) — FASTA is a sequence file |
| Reading a strand | [sequencing-technologies.md](sequencing-technologies.md) |
| Hybridisation = string matching | [sequence-alignment.md](sequence-alignment.md) |
| Error correction in storage | Quality scores, [variants-and-mutation.md](variants-and-mutation.md) |
| Correcting synthesis errors | The same coding theory used in sequencing |
| DNA as a substrate | The same chemistry that makes [PCR and restriction enzymes](molecular-biology-techniques.md) work |

**The deepest connection:** both fields rest on the same fact — DNA is a **symbolic, programmable, readable string**. Bioinformatics treats it as **data to analyse**. DNA computing treats it as **data to execute**. They are the two sides of the same coin.

---

## The honest summary

| Claim you may have heard | Reality |
| --- | --- |
| "DNA will replace computers" | No — it is 10⁹× slower per operation |
| "DNA computing is dead" | No — DNA storage is an active, funded field |
| "It solves NP-hard problems easily" | It **generates** all solutions in parallel; verification and error rate limit it |
| "It's purely theoretical" | DNA storage has working demos with MB-GB scale data |

**What it actually demonstrates:** computation is not tied to silicon. Any substrate with strings, rules, and the ability to manipulate them can compute. DNA is one such substrate — which is also true of every living cell.

---

## The chain forward

You have reached the end of the spine. The chain closes: **DNA stores, copies, and now also computes.**

→ [how-to-read.md](how-to-read.md) · [glossary.md](glossary.md) · [roadmap.md](roadmap.md)

