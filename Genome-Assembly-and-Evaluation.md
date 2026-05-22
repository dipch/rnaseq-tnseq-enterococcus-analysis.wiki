# Genome Assembly and Evaluation
## 1. Overview

**Tools** :

| Tool | UPPMAX Module Version | Purpose |
|---|---|---|
| Canu | 2.2 | Long-read assembly (PacBio, Nanopore) |
| Flye | 2.9.3 | Long-read assembly (PacBio, Nanopore) |
| SPAdes | 4.0.0 | Short-read and hybrid assembly |
| BWA | 0.7.18 | Map Illumina reads to assembly for Pilon |
| SAMtools | 1.22 | BAM sort/index |
| Pilon | 1.24 | Short-read polishing of long-read assemblies |
| QUAST | 5.2.0 | Assembly Evalutation |
| BUSCO | 5.8.2 | Assembly Evalutation |
| MUMmer | 4.0.0 | Assembly Evalutation |


### Method

- **Multiple assemblers run for comparison** — Canu (PacBio, Nanopore), Flye (PacBio, Nanopore), SPAdes (Illumina-only, hybrid PacBio+Illumina, hybrid Nanopore+Illumina).
- **Polishing** — Canu PacBio and Flye PacBio assemblies polished with Pilon using BWA-MEM-aligned Illumina  reads. Canu PacBio with multiple Pilon polishing (`pilon_r1`, `pilon_r2`).
- **Final assembly chosen for downstream** — `efaecium_e745_canu_pacbio_pilon_r2.fasta` 
- **Evaluation** — QUAST for length / N50 / contig counts; BUSCO for gene-completeness; MUMmer `nucmer` + `mummerplot` for synteny against NCBI RefSeq E745 (`GCF_001750885.1`).

---

## 2. Result

### QUAST Assembly Evaluation Report

---

#### Inputs Evaluated
Eleven assemblies were evaluated, covering long read only, short read only, long+short read hybrid, and long read then polish with short read strategies.

| # | Assemblies | Assembler | Reads data |
|---|---|---|---|
| 1 | `canu_pacbio` | Canu | PacBio CLR |
| 2 | `canu_pacbio_pilon_r1` | Canu + Pilon round 1 | PacBio + Illumina |
| 3 | `canu_pacbio_pilon_r2` | Canu + Pilon round 2 | PacBio + Illumina |
| 4 | `canu_nanopore` | Canu | ONT |
| 5 | `flye_pacbio` | Flye | PacBio CLR |
| 6 | `flye_pacbio_pilon` | Flye + Pilon | PacBio + Illumina |
| 7 | `flye_nanopore` | Flye | ONT |
| 8 | `spades_scaffolds_illumina` | SPAdes | Illumina |
| 9 | `spades_scaffolds_pacbio_illumina` | SPAdes hybrid (default) | Illumina + PacBio |
| 10 | `spades_scaffolds_pacbio_illumina_isolate` | SPAdes hybrid (`--isolate`) | Illumina + PacBio |
| 11 | `spades_scaffolds_nanopore_illumina` | SPAdes hybrid | Illumina + ONT |


#### Quast result comparison Table

All metrics below come from the with-reference QUAST run against published E745 reference.

| Assembly | # contigs | Total length (bp) | Largest contig (bp) | NG50 | NGA50 | LG50 | Genome fraction (%) | # misassemblies | Mism. /100 kbp | Indels /100 kbp | Dup. ratio | N's /100 kbp | GC % | Unaligned len (bp) | # features (full + part) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| canu_pacbio | <mark>10</mark> | 3,155,801 | 2,775,137 | 2,775,137 | <mark>2,126,761</mark> | <mark>1</mark> | 98.217 | 7 | 10.28 | 15.26 | 1.013 | <mark>0.00</mark> | 37.79 | <mark>0</mark> | 3328 + 13 |
| canu_pacbio_pilon_r1 | <mark>10</mark> | 3,155,939 | <mark>2,775,227</mark> | <mark>2,775,227</mark> | 1,888,367 | <mark>1</mark> | 98.217 | 8 | 10.63 | 8.57 | 1.013 | <mark>0.00</mark> | 37.79 | <mark>0</mark> | 3328 + 13 |
| canu_pacbio_pilon_r2 | <mark>10</mark> | 3,155,923 | 2,775,212 | 2,775,212 | 1,888,356 | <mark>1</mark> | 98.217 | 8 | 10.63 | 8.31 | 1.013 | <mark>0.00</mark> | 37.79 | <mark>0</mark> | 3328 + 13 |
| canu_nanopore | 44 | 367,099 | 23,096 | — | — | — | 9.080 | 2 | 343.71 | 2999.67 | 0.961 | 0.00 | 38.86 | 90,605 | 254 + 43 |
| flye_pacbio | 11 | 3,142,598 | 1,415,035 | 1,362,975 | 1,362,975 | 2 | 97.635 | 3 | 26.07 | 52.55 | 1.014 | <mark>0.00</mark> | 37.82 | 4,200 | 3310 + 15 |
| flye_pacbio_pilon | 11 | 3,139,688 | 1,415,042 | 1,362,979 | 1,362,979 | 2 | 97.544 | 4 | 25.36 | 50.97 | 1.014 | <mark>0.00</mark> | 37.82 | 4,200 | 3308 + 15 |
| flye_nanopore | 84 | 3,884,554 | 393,342 | 106,688 | — | 9 | 8.929 | 0 | 1335.02 | 3407.45 | 0.974 | 0.00 | 41.43 | 3,609,128 | 253 + 10 |
| spades_scaffolds_illumina | 189 | 2,930,010 | 114,283 | 44,893 | 49,767 | 21 | 92.209 | <mark>0</mark> | <mark>2.50</mark> | <mark>2.91</mark> | 1.001 | 10.24 | 37.65 | 6,560 | 3010 + 68 |
| spades_scaffolds_pacbio_illumina | 45 | 3,128,596 | 385,945 | 162,800 | 128,639 | 7 | 98.157 | 4 | 50.81 | 7.31 | 1.003 | 6.42 | <mark>37.71</mark> | 4,989 | <mark>3336</mark> + 16 |
| spades_scaffolds_pacbio_illumina_isolate | 56 | 3,082,492 | 304,474 | 122,393 | 122,393 | 9 | 96.934 | <mark>0</mark> | 16.12 | 2.96 | <mark>1.000</mark> | 115.88 | 37.66 | 8,122 | 3204 + 26 |
| spades_scaffolds_nanopore_illumina | 11 | 3,141,506 | 1,652,082 | 1,652,082 | 1,643,321 | <mark>1</mark> | <mark>98.226</mark> | 4 | 36.14 | 6.28 | 1.003 | 215.47 | 37.66 | 5,602 | 3283 + 18 |


#### Quast Stats
![ga-quast-stat.png](ga-quast-stat.png)
#### Cumulative Length Plot
![ga-quast-clplot.png](ga-quast-clplot.png)
#### Misassemblies plot
![ga-quast-misassplot.png](ga-quast-misassplot.png)
#### NGAx plot
![ga-quast-ngaxplot.png](ga-quast-ngaxplot.png)



Long-read assemblies (Canu, Flye) have high NGA50s but more misassemblies. Short-read SPAdes has many more contigs but zero misassemblies and the low mismatch and indel rates. Meaning Illumina short reads simply makes less base errors than Pacbio CLR and Oxford Nanopore.

Pilon polishing of Canu PacBio reduced indels from 15.26 → 8.57 → 8.31 per 100 kbp and 1 misassembly increased. Mismatches and Total length changed slightly. Pilon polishing of Flye PacBio also made some smaller improvements 

canu_nanopore and flye_nanopore assemblies failed which is due to the sequence data error as most of the bases did not match with E745.


#### BUSCO results — `enterococcaceae_odb12` 

| Assembly | C (%) | S (%) | D (%) | F (%) | M (%) | C count | S | D | F | M |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **`reference_e745` (RefSeq)** | **99.6** | **99.2** | **0.4** | **0.1** | **0.3** | **711** | **708** | **3** | **1** | **2** |
| canu_pacbio | 98.6 | 98.2 | 0.4 | 0.7 | 0.7 | 704 | 701 | 3 | 5 | 5 |
| **canu_pacbio_pilon_r1** | **99.6** | **99.2** | **0.4** | **0.1** | **0.3** | **711** | **708** | **3** | **1** | **2** |
| **canu_pacbio_pilon_r2** | **99.6** | **99.2** | **0.4** | **0.1** | **0.3** | **711** | **708** | **3** | **1** | **2** |
| canu_nanopore | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0 | 0 | 0 | 714 |
| flye_pacbio | 99.4 | 99.0 | 0.4 | 0.3 | 0.3 | 710 | 707 | 3 | 2 | 2 |
| **flye_pacbio_pilon** | **99.6** | **99.2** | **0.4** | **0.1** | **0.3** | **711** | **708** | **3** | **1** | **2** |
| flye_nanopore | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0 | 0 | 0 | 714 |
| spades_scaffolds_illumina | 99.6 | 99.2 | 0.4 | 0.1 | 0.3 | 711 | 708 | 3 | 1 | 2 |
| spades_scaffolds_pacbio_illumina | 99.6 | 99.2 | 0.4 | 0.1 | 0.3 | 711 | 708 | 3 | 1 | 2 |
| spades_scaffolds_pacbio_illumina_isolate | 99.6 | 99.2 | 0.4 | 0.1 | 0.3 | 711 | 708 | 3 | 1 | 2 |
| spades_scaffolds_nanopore_illumina | 99.6 | 99.2 | 0.4 | 0.1 | 0.3 | 711 | 708 | 3 | 1 | 2 |

#### BUSCO results — `enterococcus_odb12` 

| Assembly | C (%) | S (%) | D (%) | F (%) | M (%) | C count | S | D | F | M |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **`reference_e745` (RefSeq)** | **99.0** | **98.8** | **0.2** | **0.4** | **0.6** | **973** | **971** | **2** | **4** | **6** |
| canu_pacbio | 98.3 | 98.1 | 0.2 | 0.7 | 1.0 | 966 | 964 | 2 | 7 | 10 |
| **canu_pacbio_pilon_r1** | **99.0** | **98.8** | **0.2** | **0.4** | **0.6** | **973** | **971** | **2** | **4** | **6** |
| **canu_pacbio_pilon_r2** | **99.0** | **98.8** | **0.2** | **0.4** | **0.6** | **973** | **971** | **2** | **4** | **6** |
| canu_nanopore | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0 | 0 | 0 | 983 |
| flye_pacbio | 99.0 | 98.8 | 0.2 | 0.4 | 0.6 | 973 | 971 | 2 | 4 | 6 |
| **flye_pacbio_pilon** | **99.0** | **98.8** | **0.2** | **0.4** | **0.6** | **973** | **971** | **2** | **4** | **6** |
| flye_nanopore | 0.0 | 0.0 | 0.0 | 0.1 | 99.9 | 0 | 0 | 0 | 1 | 982 |
| spades_scaffolds_illumina | 99.0 | 98.8 | 0.2 | 0.4 | 0.6 | 973 | 971 | 2 | 4 | 6 |
| spades_scaffolds_pacbio_illumina | 99.0 | 98.8 | 0.2 | 0.4 | 0.6 | 973 | 971 | 2 | 4 | 6 |
| spades_scaffolds_pacbio_illumina_isolate | 99.0 | 98.8 | 0.2 | 0.4 | 0.6 | 973 | 971 | 2 | 4 | 6 |
| spades_scaffolds_nanopore_illumina | 99.0 | 98.8 | 0.2 | 0.4 | 0.6 | 973 | 971 | 2 | 4 | 6 |



---
## 3. Grade 4 questions — Assembly & Evaluation

### Q7. What information can you get from the plots and reports given by the assembler?

- **Canu** — `.report` file for metrics, `.layout.tigInfo` for contig info, and `.fasta` file
- **Flye** — `assembly_info.txt` for metrics and contig info, and `.fasta` file
- **SPAdes** — `scaffolds.fasta`, `contigs.fasta`, `assembly_graph.gfa`, `scaffolds.paths`. 

from these output files, corrected read length distribution, coverage, circularity, repeat, coverage histogram, per-contig length etc information can be obtained.


### Q8. What intermediate steps generate informative output about the assembly?

Canu runs three stages — correction, trimming, unitigging — each creates its own directory.
correction stage turns noisy long reads into high acc reads. trimming stage remove low quality starting and ending from the corrected reads so that unitig assembly only see the high-confidence sequence part. Unitgging combines trimmed reads into unambiguous unitigs. 


### Q9. How many contigs do you expect? How many do you obtain?

**Expected** In the study they mentioned 15 contigs obtained using Pacbio assembly with Celera, and final NCBI Refseq entry has 7 records (RefSeq `GCF_001750885.1` / `CP014529`–`CP014535`).

**Obtained — Canu PacBio Pilon r2 (final assembly): 10 contigs, 3.16 Mb total.
![ga_obtained_contigs.png](ga_obtained_contigs.png)


### Q10. Do you expect the same result between different assemblers, for the same data?  If you tried different assemblers, what differences do you see in the result and why do you think that is?

Here is a comparison of the assemblers and no of contigs obtained:

| Assembly | # contigs |
|---|---:|
| canu_pacbio | 10 |
| canu_pacbio_pilon_r1 | 10 |
| canu_pacbio_pilon_r2 | 10 |
| canu_nanopore | 44 |
| flye_pacbio | 11 |
| flye_pacbio_pilon | 11 |
| flye_nanopore | 84 |
| spades_scaffolds_illumina | 189 |
| spades_scaffolds_pacbio_illumina | 45 |
| spades_scaffolds_pacbio_illumina_isolate | 56 |
| spades_scaffolds_nanopore_illumina | 11 |

Different assemblers produced different contigs. In general, Long-read assemblers (Canu, Flye) span repeat regions and resolve in a near-complete choromosome reconstruction. Spades (hybrid) assembly cannot span repeats and produce higher number of contigs.

### Q11. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?

k-mer is a DNA sequence of length k extracted from a longer read or genome. i.e. if the sequence is ACTG, then 3-mers (k=3) will be ACT, CTG. Smaller k-mer value (typically <30bp) yeilds more sensitivity as it can detect overlap in noisy data, can work with low coverage data. However it's harder to resolve repeat as there may be more false connection and hence more misassemblies possible. Larger k-mer value (typically >30bp) is more likely to be unique, can resolve complex repeat regions and produce less false connection which produces more accurate contigs. However they are not suitable for low coverage data and dont work well with sequencing error.



### Q12. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?

Both Canu and Flye has a error correction step before performing assembly. The purpose of this step is to read raw long reads and  detect chimeric reads or reads with low quality ends. This improves the accuracy of bases in reads. 

### Q13. How does your assembly compare with the reference assembly?

The reference is NCBI RefSeq E745 (`GCF_001750885.1`), a closed genome of **3.17 Mb** (chromosome + 6 plasmids). The best assembly of this experiment Canu PacBio Pilon r2 is **3.16 Mb** in 10 contigs. Detailed result are included in result section. The best assembly (canu_pacbio_pilon_r2) recovers 98.2 % of the reference (genome fraction). Total length is slightly shorter (3,155,923 vs 3,168,410). 


### Q14. Do you think your assembly is better/worse than the public one?

Worse than the reference assembly. However based on certain metrics such as BUSCO 99.6% genomic feature complete, chromosome single-contig, all 6 plasmids (mentioned in reference paper) recovered, 98.2% genome fraction etc. this assembly is good enough for downstream analysis such as RNA-seq/Tn-seq mapping, gene annotation, and SNV calling.

---
## 4. Grade 5 questions — Genome assembly with Nanopore and Illumina reads

### Q1. Which assembly is more suitable for downstream analyses? Why?

**`canu_pacbio_pilon_r2`** is the most suitable assembly for downstream analyses, because it performs best on contiguity-vs-correctness trade-off. It has similar largest contig size, total length, mismatch and NG50 value as other long read assemblies, Worse NGA50 value but much better indels rate. Hybrid assemblies has very high contig number and poor NG50 values.


### Q2. What is the size of the largest contig of each assembly?

| Assembly | Largest contig (bp) |
|---|---:|
| reference_e745 | **2,765,010** |
| canu_pacbio | **2,775,137** |
| canu_pacbio_pilon_r1 | **2,775,227** |
| canu_pacbio_pilon_r2 | **2,775,212** |
| canu_nanopore | 23,096 |
| flye_pacbio | 1,415,035 |
| flye_pacbio_pilon | 1,415,042 |
| flye_nanopore | 393,342 |
| spades_scaffolds_illumina | 114,283 |
| spades_scaffolds_pacbio_illumina | 385,945 |
| spades_scaffolds_pacbio_illumina_isolate | 304,474 |
| spades_scaffolds_nanopore_illumina | **1,652,082** |


### Q3. Which assembly do you think is more accurate?

For base-level accuracy: `spades_scaffolds_illumina` as it has lowest mismatch and indels
For structural accuracy: `spades_scaffolds_illumina` as it has 0 misassemblies
For overall contiguity and accuracy: `canu_pacbio_pilon_r2`.

### Q4. Compare total assembly length to known/expected genome size.

The reference E745 genome (RefSeq `GCF_001750885.1`) is **3,168,410 bp** (chromosome + plasmids). 

| Assembly | Total length (bp) | % of reference |
|---|---:|---:|
| canu_pacbio | 3,155,801 | 99.6 % |
| canu_pacbio_pilon_r1 | 3,155,939 | 99.6 % |
| canu_pacbio_pilon_r2 | 3,155,923 | 99.6 % |
| canu_nanopore | 367,099 | 11.6 % |
| flye_pacbio | 3,142,598 | 99.2 % |
| flye_pacbio_pilon | 3,139,688 | 99.1 % |
| flye_nanopore | 3,884,554 | 122.6 % |
| spades_scaffolds_illumina | 2,930,010 | 92.5 % |
| spades_scaffolds_pacbio_illumina | 3,128,596 | 98.7 % |
| spades_scaffolds_pacbio_illumina_isolate | 3,082,492 | 97.3 % |
| spades_scaffolds_nanopore_illumina | 3,141,506 | 99.2 % |

## 4. Grade 5 Questions - Polishing
### 1. What types of corrections were made?
* SNPs 
* Insertions
* Deletions
* Complex

### 2. How many corrections of each type?

245 total
* Insertions	174
* Deletions	46
* SNPs	18
* Complex	7

### 3. How did QUAST change after polishing?
* indel error rate dropped by 50% (15.26 → 8.31 per 100 kbp)
* Contiguity (N50, contig count, genome fraction) etc remained changed

### 4. Why do we typically use Illumina reads for polishing?

Illumina short reads are highly accurate compared to long reads. Long reads are less accurate but they have high contiguity to span repeats and can produce an almost complete assembly. But per base accuracy is lower. Which is the opposite of Illumina short reads and hence Illumina short reads can complement the issue.

### 5. What does the polishing result tell you about the original assembly?

The original Canu assembly was quite good. No of Contigs, N50, NGA50, Largest contigs etc remained unchaged. The most noticeable improves was in indels rate. If original assembly was used for downstream analysis it would still produced satisfactory result.


## 5. Grade 5 questions — Assembly evaluation extra methods (BUSCO and Mummerplot/ACT)

## Q1 — Which BUSCO dataset did you use and why?

Two lineages datasets were used 
- **`enterococcaceae_odb12`** — family-level
- **`enterococcus_odb12`** — genus-level

The datasets were selected under the assumption that genus level dataset is stricter than family level dataset. the genus level dataset helps to explore more lineage-specific genes while family level dataset is more lenient and helps to explore generalized genes. 

## Q2 - Identify one BUSCO gene marked as “Fragmented”. Why do you think it was marked as fragmented?

![ga-busco-fragmented.png](ga-busco-fragmented.png)

This might be due to the gene being partially present in the sequence or gene prediction failure to produce complete gene model. Or too divergent or complex gene structures that are hard to locate and predict fully.

## Q3 - Identify one BUSCO gene marked as “Multi-copy.” How many copies are present, and what is the function of this gene?

![ga-busco-duplicate.png](ga-busco-duplicate.png)
Busco ID: 1360at1350, has 2 copies. This is present in both chromosome (tig00000001_pilon_pilon, start 689045 end  687480) and plasmid (tig00000002_pilon_pilon, start 123297, end 124910)

Function of this gene:
* Nucleotide transport and metabolism
* Coenzyme transport and metabolism
* Amino acid transport and metabolism
* https://www.orthodb.org/?query=1360at1350

## Q4 How did you filter the alignments for your synteny plot?

1. **Alignment** — `nucmer`  of the polished Canu-PacBio assembly against the reference [GCF_001750885.1](../data/reference_genome/ncbi_dataset_refseq/ncbi_dataset/data/GCF_001750885.1/GCF_001750885.1_ASM175088v1_genomic.fna).
2. **Filter** — `delta-filter -1` to keep only the one-to-one global best alignment between each reference/query region. 

## Q5 - What type of rearrangements can you see in your synteny plot?

![ga-mummer.png](ga-mummer.png)

The mummerplot result turns out good. The majority of the main reference chromosome is covered by a single, solid purple diagonal line. On the top right side of the plot, shorter diagonal lines represents plasmid elements. Some of this lines are light blue which depicts reverse alignment means the contig match the reference sequence in reverse.