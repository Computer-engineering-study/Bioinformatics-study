# 🗃️ Datasets and Databases — where the data actually lives

## The big question

You cannot sequence 100,000 genomes yourself. **Where do the public datasets come from, and what are they for?**

This page is the map of the public data landscape — the practical side of [file-formats.md](file-formats.md).

---

## The major primary databases

![Map linking sequence repositories, INSDC archives, specialist databases, and other biological resources](img/bioinformatics-databases-map.png)

*Image: [Sequence-database relationships](https://dmnfarrell.github.io/bioinformatics/sequence-databases).*

| Database | What it stores | Access |
| --- | --- | --- |
| **NCBI GenBank / RefSeq** | Sequences (DNA, RNA, protein) | Free, API |
| **ENA (European Nucleotide Archive)** | Raw sequencing data | Free |
| **SRA (Sequence Read Archive)** | Raw reads | Free |
| **GEO (Gene Expression Omnibus)** | Expression datasets | Free |
| **ArrayExpress** | Expression datasets | Free |
| **Pfam** | Protein family models | Free |
| **UniProt** | Protein sequence + annotation | Free |
| **PDB** | 3D structures | Free |
| **Ensembl** | Genomes + annotation | Free |
| **TCGA / GDC** | Cancer genomics | Controlled access |
| **UK Biobank** | Population cohort | Controlled access |
| **1000 Genomes** | Population variation | Free |
| **dbSNP** | Variant catalogue | Free |
| **gnomAD** | Population allele frequencies | Free |
| **GO / AmiGO** | Gene Ontology | Free |

---

## How a typical paper works

```
1. Generate data (sequencing)
2. Upload raw reads to SRA / ENA
3. Upload processed data to GEO
4. Publish code on GitHub
5. Other people download and re-analyse
```

**The reanalysis step is where most bioinformatics happens.** Reproducibility depends entirely on steps 2–4 being done properly.

---

## What to know about downloading public data

| Consideration | What to check |
| --- | --- |
| **Accession** | Every dataset has an ID (GSE#####, PRJNA######, SRR######) |
| **Raw or processed** | Processed files are convenient but hide the pipeline |
| **Reference version** | Which genome build (GRCh37 vs GRCh38)? **Must match** |
| **Batch** | Which samples came from which run |
| **Metadata** | Age, sex, tissue, condition — needed for modelling |
| **Consent / controlled** | Sensitive data needs application and approval |
| **Licence** | Can you republish derived data? |

**The most common disaster:** using a processed file with an annotation version you are not matching to your own data. Gene identifiers change between annotation versions (`Ensembl ID` versions vs `HGNC symbol` vs `Entrez ID`), and a wrong join silently drops half your genes.

---

## The genome builds — the #1 practical trap

| Build | Also called | When |
| --- | --- | --- |
| GRCh37 | hg19 | Historic, still widely used |
| GRCh38 | hg19? no — hg38 | Current standard |
| T2T-CHM13 | telomere-to-telomere | Complete, no gaps |

**Coordinates are not comparable between builds.** A variant at chr1:1,000,000 in GRCh37 is not chr1:1,000,000 in GRCh38. Tools like `liftover` convert, but they lose some positions.

---

## Other data types you will meet

| Data | Format | Typical size |
| --- | --- | --- |
| Raw reads | FASTQ.gz | 10–100 GB |
| Aligned reads | BAM | 5–50 GB |
| Variant calls | VCF | MB |
| Count matrix | TSV / h5ad (single-cell) | MB–GB |
| Protein structure | PDB / mmCIF | KB–MB |
| Gene annotation | GTF / GFF3 | 100 MB |
| Pathway / network | SBML / GraphML | small |
| Ontology | OBO / OWL | MB |

---

## The connection to the rest of the repo

| Page | Database it feeds into |
| --- | --- |
| [sequencing-technologies.md](sequencing-technologies.md) | SRA / ENA (raw reads) |
| [file-formats.md](file-formats.md) | Formats you download |
| [variants-and-mutation.md](variants-and-mutation.md) | dbSNP, gnomAD |
| [rna-seq.md](rna-seq.md) | GEO, ArrayExpress |
| [protein-structure-prediction.md](protein-structure-prediction.md) | PDB, AlphaFold DB |
| [gene ontology.md](gene%20ontology.md) | GO / AmiGO, InterPro, Pfam |
| [evolution-and-phylogenetics.md](evolution-and-phylogenetics.md) | 1000 Genomes, phylogenetics DBs |

---

## The practical checklist for any public dataset

- [ ] What is the accession number?
- [ ] What genome build?
- [ ] Which annotation version — and do my gene IDs match?
- [ ] How many samples, and what is the metadata?
- [ ] Is there a batch structure I must account for?
- [ ] Is the data quantitative or relative?
- [ ] What does the original paper say about the limitations?

---

## The chain forward

You now know **where the data lives**. The next question is **what laboratory steps produced it** — because every artefact in your file was created by a specific bench technique.

→ [file-formats.md](file-formats.md) · [algorithms.md](algorithms.md) · [Back to spine](how-to-read.md)
