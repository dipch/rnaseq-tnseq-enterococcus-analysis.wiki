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

| Contig | Length | BHI | Serum |
|---------|--------|------:|-------:|
| tig00000001 (chromosome) | 2.78 Mb | 903× | 755× |
| tig00000002 | 219 kb | 107× | 185× |
| tig00000003 | 28.9 kb | 160× | 248× |
| tig00000004 | 14.7 kb | 28× | 33× |
| tig00000005 | 40 kb | 330× | 1250× |
| tig00000006 | 15 kb | 43× | 61× |
| tig00000007 | 16 kb | 118× | 334× |
| tig00000009 | 24.9 kb | 25× | 42× |
| tig00000010 | 15.5 kb | 75× | 93× |
| tig00000011 | 7 kb | 80× | 101× | 


The chromosome (tig00000001) carries the most coverage because it contains most of the expressed genes in the cell. The chromosome has lower coverage in serum than in BHI (903x vs 755x) which might be due to lower total chromosomal transcript abundance in serum. Coverage for plasmid contigs are much lower than chromosome which might be due to lower transcriptional activity. Interestingly, tig00000005 contig, which increases from 330× in bhi to 1250× coverage in serum. This unusually large increase suggests that this contig contains genes that become highly expressed in serum conditions and present at a high copy number per cell than chromosome. However, since we have only mean coverage for three replicates per condition, it's not optimal to determine the statistical significance and biological interpretation just from this metric only.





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


### 4.2 Discussion & Conclusion
#### 4.2.1 PCA
![PCA](pca.png)

PCA plot suggest that there is a clear separation between replicates of Serum and BHI condition meaning growth condition is the main differentiating factor between the replicate variances. The variance of intra condition cluster replicates is far less than the inter condition cluster replicates which suggest replcates within each condition are similar. 

#### 4.2.2 Volcano Plot
![Volcano plot — serum vs BHI](volcano.png)

From the volcano plot of the serum and BHI comparison. Every dot is one gene. On the x-axis is the log-2 fold change of which, to the right are genes turned on in serum, to the left genes turned on in BHI. On the y-axis  the higher up a gene sits, the more confident about its change. The dashed lines are significance cut-offs threshold. The genes furthest up and to the right the strongest serum-induced genes (acquisition and nucleotide biosynthesis etc)

#### 4.2.3 DESeq2
| Category | Count |
|---|---:|
| Total annotated CDS | 3,079 |
| Total genes analysed (DESeq2) | 2,876 |
| Significantly upregulated in serum | 621 |
| Significantly downregulated in serum | 597 |
| **Total DEGs** | **1,218** |


My Prokka annotation has 3,079 CDS total. After filtering out, 2876 genes were tested by DESeq2. This analysis calls 1,218 significant DEGs (padj < 0.05 and |log2FC| > 1): 621 up in serum and 597 up in BHI. The paper's RNA-seq reported 860 DEGs, this is mostly due to difference in significance cutoff value but, importantly the strongest signals agree with paper.

| Direction | Module | Representative genes | log₂FC | COG / pathway |
|---|---|---|---|---|
| ↑ in serum | De novo purine biosynthesis | purS, purF, purM, purH (+5 more) | +8 to +9 | F / ko00230 |
| ↑ in serum | Peptide import (Opp/Dpp) | oppB, oppD, oppF, dppC, dppE | +6 to +7 | E / ko02010 |
| ↑ in serum | Iron / siderophore import | yclN, yclO, yclP, yclQ | +5 to +6 | P / ko02010 |
| ↑ in serum | Stress response | gspA, clpP | +6 to +7 | O |
| ↓ in serum | Fatty-acid biosynthesis (FAS-II) | fabD, fabF, fabG, acpA, accA/B/D | −4.9 to −5.7 | I / ko00061 |
| ↓ in serum | Sugar PTS systems | lacS, lacC, fruA, ptsG, scrB | −2.5 to −6 | G / ko02060 |


From the DESeq2 result the strongest signals are from purine biosynthesis operons with Log2FoldChange varies between +8 to +9.

![203](20-3.png)
Raw HTSeq read count from the count files showing if genes are expressed differently between conditions. In general, the counts are low in all three BHI replicates and very high in all three serum replicates. E.g. Here, purS counts for bhi replicates are 18, 12 and 6 (average 12) whereas counts for serum replicates are 6478, 7059 and 6936. (average 6821) which is 568x higher than bhi condition. Similar patterns can be seen for other genes.  




































Human serum is lacks of free nucleobases and nucleosides, so to replicate its DNA/RNA the cell must synthesise purines and pyrimidines from scratch. 
Serum offers little free sugar but abundant protein/peptide. Inducing oligo- and di-peptide (oppB, dppC etc) transporters lets the cell collect host-derived peptides as a nitrogen, amino-acid and carbon source. Serum is also iron-restricted. Up-regulating a gene for iron acquisition system is a way for a bloodstream pathogen to collect host iron. Overall, purine biosynthesis, nutrient collecting and stress adaptation proteins are upregulated in serum. Fatty-acid biosynthesis (fabD/F/G/H, acpA, accA/B/D) genes are the  strongly repressed here. Also sugar uptake systems are tuned off since sugar are scarce in serum. Overall, serum triggers a shift from fast biosynthetic growth to a nutrient-acquisition, nucleotide synthesis and stress defence phase.

This matches with findings and conclusion of Paper I (Zhang et al. 2017). They profiled the same strain under the same two conditions (human serum vs BHI) using two methods: RNA-seq and Tn-seq which is what identified and validated their key serum-growth genes). Where, from RNA-seq, the purine-biosynthesis cluster was among the most up-regulated genes, and by Tn-seq that de novo nucleotide biosynthesis (purD, purH, purL, pyrK_2, pyrF) is required for growth in serum, this strongly supports the finding of my experiment. To conclude my RNA-seq analyses reproduces the central conclusion of Zhang et al. 2017 — strong serum-induced up-regulation of de novo purine biosynthesis as the top signal. 


### 4.3 Grade 4 Questions (Differential expressions)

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







































































