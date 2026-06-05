# RNA Mapping, Read Counting and Differential Expression

---

## 2. RNA mapping (BWA-MEM)

### 2.1 Method
BWA 0.7.19 + SAMtools 1.22.1 (UPPMAX modules). 

The polished Canu/Pilon-r2 assembly was chosen as the reference because its from the same strain as the RNA, and it has the highest BUSCO completeness and Pilon-corrected base accuracy of other assemblies

### 2.2 Flagstat summary

| Sample | Primary reads | Mapped | % mapped | Properly paired | % proper pairs | Mate-on-different-contig (mapQ≥5) |
|---|---:|---:|---:|---:|---:|---:|
| rna_bhi_rep1   | 27 567 808 | 27 234 992 | **98.79 %** | 26 723 264 | 96.94 % | 1 271 |
| rna_bhi_rep2   | 27 518 558 | 27 184 387 | **98.79 %** | 26 679 390 | 96.95 % | 1 361 |
| rna_bhi_rep3   | 24 919 036 | 24 634 776 | **98.86 %** | 24 178 030 | 97.03 % | 1 094 |
| rna_serum_rep1 | 26 205 150 | 25 799 616 | **98.45 %** | 25 217 342 | 96.23 % | 2 278 |
| rna_serum_rep2 | 29 476 696 | 29 055 614 | **98.57 %** | 28 427 214 | 96.44 % | 3 294 |
| rna_serum_rep3 | 28 114 694 | 27 715 820 | **98.58 %** | 27 173 814 | 96.65 % | 2 909 |


In general mapping rates are high. However serum reads map slightly less well (98.5 %) than BHI (98.8 %). 


### 2.3 Grade 4 Questions — Mapping

**Q19. What percentage of your reads map back to your contigs? Why do you think that is?**

Across the six samples the BWA-MEM mapping rate was **98.45–98.86 %**.
Since the reference assembly was generated from the same E745 strain high mapping rate was expeted. Also pre-processing the reads made the sequence data less error-pronebly gaps.

**Q20. What do you interpret from your read coverage differences across the genome?**

For RNA-seq, **coverage variation across the genome is expression level, not assembly quality**. Three patterns dominate:

1. **rRNA operons** are the tallest peaks in every library — rRNA is the most abundant transcript class even after rRNA depletion, and HTSeq counts these reads as `__no_feature` because Prokka annotates the rRNA loci as `rRNA`, not `CDS` (we counted only `CDS`). This single fact explains the very large `__no_feature` numbers in §3.2.
2. **Condition-specific peaks.** From the DESeq2 result the strongest signals are from purine biosynthesis operons with Log2FoldChange varies between +8 to +9.

![203](20-3.png)
Raw HTSeq read count from the count files showing if genes are expressed differently between conditions. In general, the counts are low in all three BHI replicates and very high in all three serum replicates. E.g. Here, purS counts for bhi replicates are 18, 12 and 6 (average 12) whereas counts for serum replicates are 6478, 7059 and 6936. (average 6821) which is 568x higher than bhi condition. Similar patterns can be seen for other genes.  

![202](20-2.png)
From normalized counts a similar pattern can be seen, purS normalized counts for bhi replicates are 16, 11 and 6 (average 11) whereas normalized counts for serum replicates are 7460, 6973 and 7378. (average 7270) which is 661x higher than bhi condition. Similar patterns can be seen for other genes.  

![204](20-4.png)
 If we consider top 15 genes than min 6.9 to max +9.3 to be specific, if LFC is +10 then, fold change fold(2^LFC) = 1024x, if LFC is +7 then, fold change fold(2^LFC) = 128x. (~128x-1024x to be precide)


4. **Baseline housekeeping plateau.** Most of the chromosome sits at a flat low-to-moderate coverage; that is the bulk of constitutively expressed genes.

Coverage at the **plasmid contigs** is much lower than the chromosome, reflecting both lower copy number per cell and lower transcriptional activity of plasmid-borne genes in these growth conditions.

**Q21. Do you see big differences between replicates?**

![PCA](pca.png)
![Sample-to-sample distance heatmap](sample_distance_heatmap.png)

The replicates show no big difference between their internal group.
Both the PCA plot and sample distance heatmap shows the replicates within each group clusters closely. PC1 separated the two types of samples, while PC2 finding was less meaningful. 

---

## 3. Read counting (HTSeq)

### 3.1 Method
HTSeq 2.1.2 was used to count how many reads map to different genomic features.

### 3.2 HTSeq summary

| Sample | `__no_feature` | `__ambiguous` | `__too_low_aQual` | `__not_aligned` | `__alignment_not_unique` |
|---|---:|---:|---:|---:|---:|
| rna_bhi_rep1   | 831 895   | 1 051 276 | 165 564 | 165 526 | 0 |
| rna_bhi_rep2   | 807 690   | 1 153 779 | 157 606 | 166 165 | 0 |
| rna_bhi_rep3   | 760 315   |   987 433 | 146 582 | 141 299 | 0 |
| rna_serum_rep1 | 4 116 180 |   566 383 | 239 080 | 201 628 | 0 |
| rna_serum_rep2 | 4 399 191 |   679 152 | 283 675 | 209 231 | 0 |
| rna_serum_rep3 | 4 436 682 |   605 555 | 260 891 | 198 201 | 0 |

There is a clear difference between bhi and serum samples in terms of _no_feature although mapping rates are identical. This means, these serum reads align well with the assembly but fall outside of annotated CDS and HTSeq dropped them.

### 3.3 Grade 4 Questions (Read counting)
**Q22. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?**

![norm_counts_histogram.png](norm_counts_histogram.png)

The count distribution here is rightly skewed. Some genes have zero or low counts, But majority of the genes have high frequency count around 10. A threshold of around 10 can be suitable for considering if the gene is expressed highly. Although it can be adjusted based on downstream analysis need.

---

## 4. Differential expression (DESeq2)

### 4.1 Method 
`DESeq2` 1.x was used to identify which genes are significantly up or down regulated between two different experimental conditions, BHI and serum and then compared with the outcome of original study.



### 4.2 Grade 4 Questions (Differential expressions)

**Q23. If your expression results differ from those in the published article, why could it be?**

The number of Differentially Expressed Gene count is lower in the reference paper (~340 vs ~1200) But the purine biosynthesis operons are the strongest signal in both analysis. In both analysis these are strongly up regulated. Pyrimidine biosysnthesis operons are also up regulated slightly. Using a stricter padj threshold still produced higher DEG than the reference paper. The possible reason for this is different assembly (fragmented) and alignment method, rRNA depletion etc. However the core conclusion (upregulated purine/pyrimidine biosysnthesis) is reproduced in this analysis.


**Q24. How do the different samples and replicates cluster together?**

![PCA](pca.png)
![Sample-to-sample distance heatmap](sample_distance_heatmap.png)
![Volcano plot — serum vs BHI](volcano.png)
![MA plot (apeglm-shrunken)](ma_plot.png)

PC1 separates BHI from serum and captures the majority of variance
PC2 captures small within-class variance. The three replicates per condition cluster closelt. Similar result can be seen in the heatmap. Overall no outlier can be found

**Q25. How did you sort your differential expression results? Why?**

the deseq2 tsv file output was sorted by adjusted p value (padj) in ascending order to get the statistically significant result on top, and then sorted by log2FoldChange to get the genes with large changes which helps with biological interpretation

**Q26. Do you need a normalization step? What would you normalize against? Does DESeq do it?**

Because of different number of reads and size, normalization step was needed. DESeq2 normalises automatically using median-of-ratios method. It normalizes against pseudo reference sample which is the geometric mean of each genes across all samples.


**Q27. What would you do to increase the statistical power of your expression analysis?**

Three replicate per condition is the minimum suggested practice, increasing biological replicate will make the expression analyses more robust as it would improve detection of smaller effects. Also, increasing sequencing depth can help recovering weakly expressed genes.

---