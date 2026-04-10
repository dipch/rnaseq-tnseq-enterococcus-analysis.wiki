# Project Plan

**Date created:** 2026-03-26
**Last updated:** 2026-04-10

**Repository:** [rnaseq-tnseq-enterococcus-analysis](https://github.com/dipch/rnaseq-tnseq-enterococcus-analysis)
**Wiki:** [rnaseq-tnseq-enterococcus-analysis wiki](https://github.com/dipch/rnaseq-tnseq-enterococcus-analysis/wiki)

---

## Table of Contents

1. [Aim & Research Questions](#1-aim--research-questions)
2. [Organism & Data Description](#2-organism--data-description)
3. [Analysis Workflow](#3-analysis-workflow)
4. [Time Bottlenecks](#4-time-bottlenecks)
5. [Data Organisation & Storage Needs](#5-data-organisation--storage-needs)
6. [References](#6-references)

---

## 1. Aim & Research Questions

### Aim

The aim of this project is to replicate the experiments from the article **RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum**, _Zhang et al. (2017)_ [[1]](#1)

### Key Biological Questions

1. What genes allow _E. faecium_ to grow in human blood serum?
2. Which metabolic pathways (purine/nucleotide biosynthesis, carbohydrate metabolism) are upregulated in serum?
3. Which genes are essential for serum growth (identified via Tn-Seq)?



## 2. Organism & Data Description

### Organism

- **Species:** _Enterococcus faecium_ strain E745
- **Collected Sample:** Rectal swab from hospitalised patient, VRE outbreak in nephrology ward, Dutch hospital (2000)
- **Clade:** A-1 (hospital-associated)

### Sequencing Data

| Data Type     | Platform       | Read Type             | Data Format | Tissue / Origin                                                     |
| ------------- | -------------- | --------------------- | ----------- | ------------------------------------------------------------------- |
| PacBio        | RS II SMRT     | Long - Subreads (CLR) | `.fastq.gz` | _E. faecium_ E745 genomic DNA - rectal swab                         |
| Illumina DNA  | HiSeq          | Short - 100 bp PE     | `.fq.gz`    | _E. faecium_ E745 genomic DNA - rectal swab                         |
| Nanopore      | MinION R7      | Long - 2D reads       | `.fasta.gz` | _E. faecium_ E745 genomic DNA - rectal swab                         |
| RNA-Seq BHI   | Illumina HiSeq | Short - 100 bp PE     | `.fastq.gz` | _E. faecium_ E745 total RNA - BHI (rich medium)                     |
| RNA-Seq Serum | Illumina HiSeq | Short - 100 bp PE     | `.fastq.gz` | _E. faecium_ E745 total RNA - heat-inactivated human serum          |
| Tn-Seq BHI    | Illumina HiSeq | Short - 50 nt SE      | `.fastq.gz` | _E. faecium_ E745 transposon library - BHI (rich medium)            |
| Tn-Seq HSerum | Illumina HiSeq | Short - 50 nt SE      | `.fastq.gz` | _E. faecium_ E745 transposon library - heat-inactivated human serum |
| Tn-Seq Serum  | Illumina HiSeq | Short - 50 nt SE      | `.fastq.gz` | _E. faecium_ E745 transposon library - native human serum           |

> **Abbreviations**: PE = paired-end; SE = single-end; CLR = continuous long read; BHI = brain heart infusion (rich growth medium); HSerum = heat-inactivated human serum; Tn-Seq = transposon sequencing; bp = base pairs; nt = nucleotides.


## 3. Analysis Workflow

### Workflow Diagrams

![Workflow Diagram](rnaseq-tnseq-enterococcus-analysis.wiki/wf.png)

### Overview Table

| Step     | Phase                          | Analysis                                     | Software                                      | Input                                                                                 | Output                                     | Est. Time (UPPMAX)        | Deadline       |
| -------- | ------------------------------ | -------------------------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------ | ------------------------- | -------------- |
| 1.1a     | Pre processing                 | Reads QC                                     | FastQC/~~FastP~~                              | fq/fastq                                                                              | HTML report                                | ~30 min                   | **15 Apr**     |
| ~~1.1b~~ | ~~Pre processing~~             | ~~Reads QC~~                                 | ~~NanoPlot/LongP/LongQC/FastPLong~~           | ~~fasta/fastq~~                                                                       | ~~HTML report~~                            | ~~~20 min~~               | ~~**15 Apr**~~ |
| 1.2      | Pre processing                 | Aggregate QC result                          | MultiQC                                       | all long/html file                                                                    | combined HTML report                       | -                         | **15 Apr**     |
| 1.3a     | Pre processing                 | Read Trimming                                | Trimmomatic, ~~Cutadapt, Trim Galore, FastP~~ | raw illumina FASTQ.gz                                                                 | trimmed FASTQ.gz                           | ~50 min x 14file (1 core) | **15 Apr**     |
| ~~1.3b~~ | ~~Pre processing~~             | ~~Reads Trimming, Adapter Removal~~          | ~~Porechop(accept fasta)~~                    | ~~FASTA.gz~~                                                                          | ~~trimmed FASTA.gz~~                       | ~~-~~                     | ~~**15 Apr**~~ |
| ~~1.3c~~ | ~~Pre processing~~             | ~~Reads Trimming, Adapter Removal~~          | ~~FastPLong, Porechop, Nanoflit, Chopper~~    | ~~ONT FASTQ.gz~~                                                                      | ~~trimmed FASTQ.gz~~                       | ~~-~~                     | ~~**15 Apr**~~ |
| 1.4a     | Pre processing                 | Post-trim Reads QC                           | FastQC/~~FastP~~                              | fq/fastq                                                                              | HTML report                                | ~30 min                   | **15 Apr**     |
| ~~1.4b~~ | ~~Pre processing~~             | ~~Post trim Reads QC~~                       | ~~NanoPlot/LongP/LongQC/FastPLong~~           | ~~fasta/fastq~~                                                                       | ~~HTML report~~                            | ~~-~~                     | ~~**15 Apr**~~ |
| 1.5      | Pre processing                 | Post-trim Aggregate QC result                | MultiQC                                       | all long/html file                                                                    | combined HTML report                       | -                         | **15 Apr**         |
| 2.1a     | Genome Assembly                | Scaffold Long Reads first                    | ~~Flye~~/Canu                                 | pacbio or nanopore trimmed fastq                                                      | assembly fasta                             | ~2.5 h (2 cores)          | **15 Apr**     |
| 2.1b     | Genome Assembly                | Align short reads to assembly                | Samtools, BWA                                 | illumina trimmed fastq and assembled fasta                                            | aligned sorted bam                         | ~30 min (1 core)          | **21 Apr**     |
| ~~2.1c~~ | ~~Genome Assembly~~            | ~~Polish Long Reads and short reads~~        | ~~Pilon~~                                     | ~~aligned sorted bam and assembly fasta~~                                             | ~~polished assembly fasta~~                | ~~~24 h (2 cores)~~       | ~~**21 Apr**~~ |
| 2.2      | Hybrid Assembly                | Long Reads and short reads assembly together | Spades                                        | illumina short and pacbio/nanopore long reads                                         | scaffolds.fasta, contigs.fasta             | ~2 h (1 core)             | **21 Apr**     |
| 3.1      | Assembly Evaluation            | Compare assemblies                           | QUAST                                         | pacbio, nanopore, illumina assembly fasta                                             | HTML report                                | <15 min (1 core)          | **24 Apr**     |
| 3.2      | Assembly Evaluation            | Evaluate Assembly Completeness               | BUSCO                                         | polished pacbio or nanopore assembly or spades scaffolds fasta, bacteria lineage data | Report                                     | -                         | **24 Apr**     |
| 3.3      | Assembly Evaluation            | SNP Calling                                  | BCFTools, minimap2/bwa                        | polished aligned assembly bam file                                                    | .bcf/.vcf file listing SNPs/indels         | ~90 min (1 core)          | **24 Apr**     |
| 3.4      | Assembly Evaluation            | Synteny Analysis                             | Blast, mummerplot, nucmer                     | pacbio/nanopore/illlumina assembly fasta, close reference species genome seq          | .dotplot and .delta file, blast output etc | <5 min (1 core)           | **24 Apr**     |
| 3.5      | Assembly Evaluation            | Choose best Assembly                         |                                               | QUAST/BUSCO/BCFTools/MUMMER output                                                    | best assembly fasta                        | -                         | **24 Apr**     |
| 4.1      | Structural Annotation          | Structural Annotation                        | Prokka/~~Bakta~~                              | best polished assembly fasta                                                          | .faa, .gff, summary.txt etc                | <5 min (1 core)           | **28 Apr**     |
| 4.2      | Functional Annotation          | Functional Annotation                        | EggNOGmapper                                  | prokka/bakta output.faa                                                               | TSV etc                                    | ~13 h (2 cores)           | **28 Apr**     |
| 4.3      | Annotation Refinement          | Refine Annotation Results                    | EggNOGmapper, KEGGMapper, Blast, ~~BRAKER2~~  | EggNOG annotation                                                                     |                                            |                           |                |
| 4.4      | Plasmid Identification         | Identify Plasmids                            | ~~PlasmidFinder~~                             | Blast and canu output                                                                 |                                            |                           |                |
| 4.5      | Antibiotic Resistance Analysis | Identify Antibiotic Resistance Genes         | ResFinder                                     | Assembly FASTA                                                                        | ResFinder report                           |                           |                |
| 5.1      | RNA-seq                        | Index Assembled Genome                       | BWA index                                     | best dna assembly fasta                                                               | bwa index file                             | -                         | **11 May**     |
| 5.2      | RNA-seq                        | Map RNA reads to genome                      | BWA + samtools,                               | BH/Serum trimmed illumina rna short reads fastq                                       | sorted index bam                           | ~30 min                   | **11 May**     |
| 5.3      | RNA-seq                        | Count Reads mapped to genes                  | htseq                                         | bam from map rna reads,                                                               | Count tsv for each sample                  | 2-7 h PE (1 core)         | **13 May**     |
| 6.1      | Differential Expression        | Differential Expression Analysis             | DESeq2                                        | Merged count tsv files                                                                | DE table, plots                            | -                         | **19 May**     |
| 6.2      | Differential Expression        | Compare results with Reference Paper 1       | Manual Comparison                             | DESeq2 output                                                                         |                                            | -                         | **19 May**     |
| 7.1      | Tn-Seq Analysis                | Map Tn-Seq reads to genome                   | BWA, Samtools                                 | BWA index, Tn-Seq illumina short reads                                                | Sorted BAM, G                              |                           |                |
| 7.2      | Tn-Seq Analysis                | Tn-Seq Differential Expression Analysis      | DESeq2                                        | Sorted BAM, Annotation .gff                                                           | Result                                     |                           |                |

## 4. Time Bottlenecks (to be updated)

- Read trimming
- Genome assembly
- Genome polishing
- Functional Annotation
- Read counting



## 5. Data Management Plan

### Provided data (no extra storage needed for symlinked data)

| Data                                              | Format   | Files | Approx. Size | State        | Storage   | SRA Accession(s)                                              |
| ------------------------------------------------- | -------- | ----- | ------------ | ------------ | --------- | ------------------------------------------------------------- |
| PacBio subreads (CLR)                             | FASTQ.gz | 6     | ~488 MB      | Raw          | Symlinked | —                                                             |
| Illumina DNA reads                                | FQ.gz    | 2     | ~261 MB      | Pre-cleaned  | Symlinked | —                                                             |
| Nanopore reads                                    | FASTA.gz | 1     | ~38.7 MB     | Raw          | Symlinked | —                                                             |
| RNA-Seq reads (BHI, 3 reps × R1+R2)              | FASTQ.gz | 6     | ~11.5 GB     | Raw          | Symlinked | ERR1797972, ERR1797973, ERR1797974                            |
| RNA-Seq reads (BHI, 3 reps, paired+unpaired)      | FASTQ.gz | 12    | ~8.6 GB      | Pre-trimmed  | Symlinked | ERR1797972, ERR1797973, ERR1797974                            |
| RNA-Seq reads (Serum, 3 reps × R1+R2)            | FASTQ.gz | 6     | ~6.2 GB      | Raw          | Symlinked | ERR1797969 (subsampled), ERR1797970, ERR1797971               |
| RNA-Seq reads (Serum, 3 reps, paired+unpaired)    | FASTQ.gz | 12    | ~8.4 GB      | Pre-trimmed  | Symlinked | ERR1797969, ERR1797970, ERR1797971                            |
| Tn-Seq reads (BHI, 3 reps)                       | FASTQ.gz | 3     | ~726 MB      | Pre-trimmed  | Symlinked | ERR1801012, ERR1801013, ERR1801014                            |
| Tn-Seq reads (HSerum, 3 reps)                    | FASTQ.gz | 3     | ~802 MB      | Pre-trimmed  | Symlinked | ERR1801009, ERR1801010, ERR1801011                            |
| Tn-Seq reads (Serum, 3 reps)                     | FASTQ.gz | 3     | ~746 MB      | Pre-trimmed  | Symlinked | ERR1801006, ERR1801007, ERR1801008                            |

### Generated data

| Data                               | Format             | Approx. Size                         | Storage                                          |
| ---------------------------------- | ------------------ | ------------------------------------ | ------------------------------------------------ |
| FastQC reports (raw + post-trim)   | HTML, ZIP          | ~5–10 MB total                       | `/home/dich3309/rnaseq-tnseq-enterococcus-analysis` |
| MultiQC combined reports           | HTML               | ~2–5 MB each                         | `/home/dich3309/rnaseq-tnseq-enterococcus-analysis` |
| Genome assembly (Canu/SPAdes)      | FASTA              | ~3–5 MB                              | `/home/dich3309/rnaseq-tnseq-enterococcus-analysis` |
| Sorted BAM - assembly polishing    | BAM + BAI          | ~200–500 MB                          | `/home/dich3309/rnaseq-tnseq-enterococcus-analysis` |
| Polished assembly                  | FASTA              | ~3–5 MB                              | `/home/dich3309/rnaseq-tnseq-enterococcus-analysis` |
| QUAST assembly evaluation          | HTML, TSV          | ~5–10 MB                             | `/home/dich3309/rnaseq-tnseq-enterococcus-analysis` |
| BUSCO completeness report          | TXT, TSV           | ~1–5 MB                              | `/home/dich3309/rnaseq-tnseq-enterococcus-analysis` |
| BCFtools SNP calls                 | VCF/BCF            | ~1–10 MB                             | `/home/dich3309/rnaseq-tnseq-enterococcus-analysis` |
| MUMmer synteny output              | .delta, .png       | ~5–20 MB                             | `/home/dich3309/rnaseq-tnseq-enterococcus-analysis` |
| Prokka annotation                  | GFF, FAA, FFN, TXT | ~15–30 MB                            | `/home/dich3309/rnaseq-tnseq-enterococcus-analysis` |
| eggNOGmapper functional annotation | TSV                | ~50–100 MB                           | `/home/dich3309/rnaseq-tnseq-enterococcus-analysis` |
| Sorted BAM - RNA mapping           | BAM + BAI          | ~2–5 GB per sample (~12–30 GB total) | `/proj/uppmax2026-1-61/nobackup/work/`           |
| Tn-Seq sorted BAM files            | BAM + BAI          | ~100–300 MB per sample               | `/home/dich3309/rnaseq-tnseq-enterococcus-analysis` |
| HTSeq count tables                 | TSV                | ~1–2 MB per sample                   | `/home/dich3309/rnaseq-tnseq-enterococcus-analysis` |
| DESeq2 DE tables + plots           | TSV, PDF/PNG       | ~5–20 MB                             | `/home/dich3309/rnaseq-tnseq-enterococcus-analysis` |

### Provided Data

```
/proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/
├── genomics_data/
│   ├── Illumina/
│   │   ├── E745-1.L500_SZAXPI015146-56_1_clean.fq.gz     123.8 MB
│   │   └── E745-1.L500_SZAXPI015146-56_2_clean.fq.gz     137.2 MB
│   ├── Nanopore/
│   │   └── E745_all.fasta.gz                              38.7 MB
│   └── PacBio/
│       ├── m131023_233432_42174_c100519312550000001823081209281335_s1_X0.1.subreads.fastq.gz   50.5 MB
│       ├── m131023_233432_42174_c100519312550000001823081209281335_s1_X0.2.subreads.fastq.gz   58.3 MB
│       ├── m131023_233432_42174_c100519312550000001823081209281335_s1_X0.3.subreads.fastq.gz   61.6 MB
│       ├── m131024_200535_42174_c100563672550000001823084212221342_s1_p0.1.subreads.fastq.gz  102.6 MB
│       ├── m131024_200535_42174_c100563672550000001823084212221342_s1_p0.2.subreads.fastq.gz  114.3 MB
│       └── m131024_200535_42174_c100563672550000001823084212221342_s1_p0.3.subreads.fastq.gz  100.4 MB
└── transcriptomics_data/
    ├── RNA-Seq_BH/
    │   ├── raw/
    │   │   ├── ERR1797972_1.fastq.gz   2.1 GB
    │   │   ├── ERR1797972_2.fastq.gz   2.1 GB
    │   │   ├── ERR1797973_1.fastq.gz   1.8 GB
    │   │   ├── ERR1797973_2.fastq.gz   1.9 GB
    │   │   ├── ERR1797974_1.fastq.gz   1.8 GB
    │   │   └── ERR1797974_2.fastq.gz   1.8 GB
    │   └── trimmed/
    │       ├── trim_paired_ERR1797972_pass_1.fastq.gz   1.2 GB
    │       ├── trim_paired_ERR1797972_pass_2.fastq.gz   1.2 GB
    │       ├── trim_single_ERR1797972_pass_1.fastq.gz   673.6 MB
    │       ├── trim_single_ERR1797972_pass_2.fastq.gz   8.7 MB
    │       ├── trim_paired_ERR1797973_pass_1.fastq.gz   1.1 GB
    │       ├── trim_paired_ERR1797973_pass_2.fastq.gz   1.2 GB
    │       ├── trim_single_ERR1797973_pass_1.fastq.gz   532.1 MB
    │       ├── trim_single_ERR1797973_pass_2.fastq.gz   8.6 MB
    │       ├── trim_paired_ERR1797974_pass_1.fastq.gz   1.0 GB
    │       ├── trim_paired_ERR1797974_pass_2.fastq.gz   1.1 GB
    │       ├── trim_single_ERR1797974_pass_1.fastq.gz   555.7 MB
    │       └── trim_single_ERR1797974_pass_2.fastq.gz   7.5 MB
    ├── RNA-Seq_Serum/
    │   ├── raw/
    │   │   ├── ERR1797969_pass_1.fastq.gz   21.1 MB
    │   │   ├── ERR1797969_pass_2.fastq.gz   21.2 MB
    │   │   ├── ERR1797970_pass_1.fastq.gz    2.0 GB
    │   │   ├── ERR1797970_pass_2.fastq.gz    2.0 GB
    │   │   ├── ERR1797971_pass_1.fastq.gz    2.1 GB
    │   │   └── ERR1797971_pass_2.fastq.gz    2.1 GB
    │   └── trimmed/
    │       ├── trim_paired_ERR1797969_pass_1.fastq.gz   1.0 GB
    │       ├── trim_paired_ERR1797969_pass_2.fastq.gz   1.0 GB
    │       ├── trim_single_ERR1797969_pass_1.fastq.gz   604.8 MB
    │       ├── trim_single_ERR1797969_pass_2.fastq.gz   7.8 MB
    │       ├── trim_paired_ERR1797970_pass_1.fastq.gz   1.2 GB
    │       ├── trim_paired_ERR1797970_pass_2.fastq.gz   1.2 GB
    │       ├── trim_single_ERR1797970_pass_1.fastq.gz   547.0 MB
    │       ├── trim_single_ERR1797970_pass_2.fastq.gz   8.6 MB
    │       ├── trim_paired_ERR1797971_pass_1.fastq.gz   1.1 GB
    │       ├── trim_paired_ERR1797971_pass_2.fastq.gz   1.1 GB
    │       ├── trim_single_ERR1797971_pass_1.fastq.gz   591.1 MB
    │       └── trim_single_ERR1797971_pass_2.fastq.gz   8.1 MB
    ├── Tn-Seq_BHI/
    │   ├── trim_ERR1801012_pass.fastq.gz   252.3 MB
    │   ├── trim_ERR1801013_pass.fastq.gz   240.5 MB
    │   └── trim_ERR1801014_pass.fastq.gz   233.2 MB
    ├── Tn-Seq_HSerum/
    │   ├── trim_ERR1801009_pass.fastq.gz   284.0 MB
    │   ├── trim_ERR1801010_pass.fastq.gz   262.7 MB
    │   └── trim_ERR1801011_pass.fastq.gz   255.0 MB
    └── Tn-Seq_Serum/
        ├── trim_ERR1801006_pass.fastq.gz   275.2 MB
        ├── trim_ERR1801007_pass.fastq.gz   289.8 MB
        └── trim_ERR1801008_pass.fastq.gz   181.4 MB
```

### UPPMAX Directory Structure (to be updated)

```
/home/dich3309/rnaseq-tnseq-enterococcus-analysis/
├── analyses/
│   ├── 01_preprocessing/
│   │   ├── qc_raw/
│   │   ├── trimmed/
│   │   └── qc_trimmed/
│   ├── 02_genome_assembly/
│   │   ├── canu/
│   │   ├── spades/
│   │   └── bwa_alignment/
│   ├── 03_assembly_evaluation/
│   │   ├── quast/
│   │   ├── busco/
│   │   ├── bcftools/
│   │   └── mummer/
│   ├── 04_annotation/
│   │   ├── prokka/
│   │   ├── eggnog/
│   │   └── resfinder/
│   ├── 05_rna_mapping/          
│   ├── 06_read_counting/
│   │   └── htseq/
│   ├── 07_diff_expression/
│   │   └── deseq2/
│   └── 08_tnseq_mapping/
├── code/
│   ├── 1_preprocessing.sh
│   ├── 2_genome_assembly.sh
│   ├── 3_assembly_evaluation.sh
│   ├── 4_annotation.sh
│   ├── 5_rna_mapping.sh
│   ├── 6_read_counting.sh
│   ├── 7_diff_expression.R
│   └── 8_tnseq_analysis.sh
└── data/
    ├── metadata/
    │   └── sample_information.csv
    ├── raw_data/      (symlinked)
    ├── trimmed_data/  (symlinked)
    └── reference/
```

---

## 6. References

<a id="1">[1]</a>
Zhang X, de Maat V, Guzmán Prieto AM, Prajsnar TK, Bayjanov JR, de Been M, Rogers MRC, Bonten MJM, Mesnage S, Willems RJL, van Schaik W. RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant _Enterococcus faecium_ during growth in human serum. _BMC Genomics_. 2017;18:893. https://doi.org/10.1186/s12864-017-4299-9
