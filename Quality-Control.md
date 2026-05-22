# Quality Control
## 1. Overview

**Tools** :

| Tool | UPPMAX Module Version |
|---|---|
| FastQC | 0.12.1 (Java-17) |
| MultiQC | 1.28 (foss-2024a) |
| Trimmomatic | 0.39 (Java-17) |

**Scripts:**
- [`code/01_preprocessing.sh`](https://github.com/dipch/rnaseq-tnseq-enterococcus-analysis/blob/main/code/01_preprocessing.sh) — FastQC + MultiQC on raw reads
- [`code/02_trimming.sh`](https://github.com/dipch/rnaseq-tnseq-enterococcus-analysis/blob/main/code/02_trimming.sh) — Trimmomatic on RNA-Seq
- [`code/03_postprocessing.sh`](https://github.com/dipch/rnaseq-tnseq-enterococcus-analysis/blob/main/code/03_postprocessing.sh) — FastQC + MultiQC on trimmed reads

**Outputs**

| Path [`analyses/01_preprocessing/`] | Contents |
|---|---|
| `fastqc_raw/` | Per-file FastQC HTML + zip for raw FASTQs |
| `multiqc_raw/multiqc_raw.html` | Aggregated raw-data MultiQC report |
| `fastqc_trimmed/` | Per-file FastQC HTML + zip for trimmed RNA-Seq paired FASTQs |
| `multiqc_trimmed/multiqc_trimmed.html` | Aggregated trimmed MultiQC report |

### Method

- **Illumina Short Reads** — FastQC only, no trimming.
- **PacBio Long Reads** — FastQC performed, but not much useful information can be extracted. Canu/Flye do their own error correction during assembly.
- **Illumina RNA-Seq** — FastQC Trimmomatic adapter + quality trimming.

Finally MultiQC was used to aggregate all the results for comparison

---

## 2. Result and Grade 4 questions — QC & preprocessing

### Q1. How is the quality of your data?

As per FastQC and MultiQC reports, Per Base Sequence Quality score and Per sequence Quality Score for Illumina Short reads (both DNA and RNA) were satisfactory. Average GC content is around 40%. Before trimming, the adapter content for short RNA reads were about 40%. AFter using trimmomatic, no samples found with any adapter contamination > 0.1%. Some metrics on PacBio data failed but they expected to be corrected downstream by Canu/Flye correction.

![fastqc-status-check](fastqc-status-check.png)

### Q2. What can generate the "fails" in FastQC that you observe in your data? Can these cause problems downstream?

![fastqc-sequence-duplication-level.png](fastqc-sequence-duplication-level.png)
All the rna-reads failed in Sequence Duplication Levels. However it is expected for highly expressed genes in rna-seq data as highly expressed genes produce many identical fragments and FastQC counts them as PCR duplicates.


![fastqc-adapter-content.png](fastqc-adapter-content.png)
rna-seq data failed in adapter content threshold but after using trimmomatic no samples found with any adapter contamination > 0.1%
 
![fastqc-per-sequence-gc.png](fastqc-per-sequence-gc.png)
Per Sequence GC Content metric failed in rna serum samples only. But after pre-processing, only one but other samples passed.


### Q3. How many reads have been discarded after trimming?

From the Trimmomatic log: 
Both pair surviving rate is around ~54%. Around 40% of the reads survived as forward only. This means R1 reads passed quality check filtering but R2 reads failed. It is expected to see a drop in quality towards the end of sequencing cycle, but the drop off is quite large in this case.

| Sample | Input pairs | Both surviving | Dropped |
|---|---|---|---|
| rna_bhi_rep1 | 27.08 M | 50.90% | 5.43% |
| rna_bhi_rep2 | 23.95 M | 57.44% | 4.16% |
| rna_bhi_rep3 | 23.24 M | 53.61% | 5.02% |
| rna_serum_rep1 | 25.94 M | 50.52% | 4.50% |
| rna_serum_rep2 | 26.63 M | 55.34% | 4.93% |
| rna_serum_rep3 | 27.61 M | 50.91% | 6.06% |

### Q4. How can this affect future analyses and results?

Although the both surviving rate is quite high, dropped rate is acceptable and input read depth is high (~23-27M pairs). So we still have data for around 95% of the reads. For downstream analysis, this data can be considered manageable.

### Q5. How is the quality of your data after trimming?

After trimming some data metrics have been improved. Adapter content is cleared and all the rna samples have passed thet previously failed. All but one serum rna sample passed Per Sequence GC Content metric.
No sequences were flagged as poor quality. Overall the sequence data cane be used for downstream analysis.


### Q6. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?

```
ILLUMINACLIP:TruSeq3-PE-2.fa:2:30:10
LEADING:3
TRAILING:3
SLIDINGWINDOW:4:15
MINLEN:36
```

- **`LEADING:3` / `TRAILING:3`** — These two removes bases at the end if the Phred quality score drops below, If we increase the value then it'd trigger many read drops.

- **`SLIDINGWINDOW:4:15`** — using a 4:20 would be too strict as would cause more read drops, 4:10 would have been very lenient

- **`MINLEN:36 and ILLUMINACLIP`** — used default value

---
