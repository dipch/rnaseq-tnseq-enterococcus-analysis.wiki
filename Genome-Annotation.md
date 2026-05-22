# Genome Annotation

* Structural annotators: **Prokka 1.14.5** (UPPMAX module) and **Bakta 1.11.4** (local, DB v6.0 full)
* Functional annotator: **eggNOG-mapper 2.1.13** with eggNOG DB 5.0 (`Bacteria` tax scope, DIAMOND mode)
* Plasmid identification: **BLASTn** vs. NCBI `nt` + **nucmer** end-overlap circularity check
* Artemis Comparison tool (ACT) for visualization

---

## 1. Input — Best Assembly

Annotation was run on the assembly selected in previous step

* `canu_pacbio_pilon_r2` — Canu PacBio assembly polished with two rounds of Pilon using Illumina reads.
---

## 2. Structural Annotation

### Prokka vs. Bakta — feature counts

| Feature        | Prokka  | Bakta  |
|----------------|------------------:|-----------------:|
| Contigs        | 10                | 10               |
| Bases          | 3,155,923         | 3,155,923        |
| CDS            | 3,079             | 3,079            |
| tRNA           | 85                | 86               |
| tmRNA          | 1                 | 1                |
| rRNA           | 20                | 20               |
| misc_RNA       | 64                | —                |
| ncRNA / region | —                 | 14 / 36          |
| sORFs          | —                 | 4                |
| oriC / oriT    | —                 | 4 / 1            |
| pseudogenes    | —                 | 22               |
| Coding density | —                 | 86.3 %           |
| Hypotheticals  | 1,333 (43.3 %)    | 162 (5.3 %)      |



Both annotations produced same CDS count (3,079) and other metrics are also similar. But Bakta resolves more product names: only 162 CDS remain `hypothetical protein` in Bakta vs. 1,333 in Prokka. Bakta produces some more metrics to explore.

---

## 3. Functional Annotation (eggNOG-mapper)

### Coverage of the proteome

| Source           | Proteins in `.faa` | Proteins with eggNOG hit | Fraction |
|------------------|-------------------:|-------------------------:|---------:|
| Prokka           | 3,079              | 2,959                    | 96.1 %   |
| Bakta            | 3,079              | 2,959                    | 96.1 %   |

* Proteins with a **gene symbol** assigned (Bakta+eggNOG): **1,864 / 2,959** (63 %).
* Proteins with at least one **KEGG KO** mapping: **1,888 / 2,959** (64 %).

---

## 5. Grade-4 Questions (Annotation, Q15–Q18)



### Q15 — What types of features are detected by the software? Would you trust the prediction of some features over others and why?

**Prokka** detects: **CDS** (Prodigal), **tRNA** (Aragorn), **rRNA** (Barrnap), **tmRNA** (Aragorn), and other non-coding RNAs via **Rfam** 
**Bakta** additionally calls **ncRNAs**, **ncRNA regions**, **sORFs**, **CRISPR arrays**, **pseudogenes**, **oriC** and **oriT**.


In general tRNA, rRNA, tmRNA are highly accurate because of conserved region. CDS coordinates are also considered quite reliable for bacteria because bacterial genomes are compact and gene dense. However hypothetical protein and functional annotation might have variable reliability as it assigns function mainly by sequence similarity to known protein in databases. Similar sequence can have different function and proteins can have multiple functions

### Q16 — How can you evaluate the quality of the obtained functional annotation?

To evaluate quality of functional annotation, instead of any single metric, both gene prediction and their assigned biological function need to be checked. However, checking numbers of CDS, hypothetical proteins, tRNAs, rRNAs found etc can be helpful for getting a overview. But the approach would be compare against curated databases such as Swiss-Prot, Pfam, KEGG, UniProt etc and check for protein sequence, indentity, coverage etc. match.

### Q17 — How many features of each kind are detected in your contigs? Do you detect the same number as the authors? How do they differ?


#### Counts in our assembly vs the RefSeq reference

| Feature              | Prokka | Bakta | RefSeq E745 (`GCF_001750885.1`) |
|----------------------|------------------:|-----------------:|--------------------------------:|
| gene (loci)          | —                 | —                | **3,033**                       |
| CDS                  | **3,079**         | **3,079**        | **3,095**                       |
| pseudogene           | —                 | 22               | **138**                         |
| tRNA                 | 85                | 86               | **71**                          |
| tmRNA                | 1                 | 1                | **1**                           |
| rRNA                 | 20                | 20               | **18**                          |
| ncRNA / SRP / RNase P| —                 | 14 / – / –       | 1 / 1 / 1                       |
| ncRNA regions        | —                 | 36               | —                               |
| misc_RNA (Rfam)      | 64                | —                | —                               |
| riboswitch           | —                 | —                | 12                              |
| sORF                 | —                 | 4                | —                               |
| oriC / oriT          | —                 | 4 / 1            | —                               |

RefSeq numbers were obtained from the .gff file of The RefSeq E745 annotation entry (GCF_001750885.1). Zhang *et al.* 2017 report **~3,000 CDS** for E745.


Comparison and interpretation

* **CDS** — RefSeq **3,095** vs **3,079** 
* **tRNA** — RefSeq **71** vs **85–86**. 
* Prokka/Bakta call extra tRNAs in the plasmid contigs that NCBI PGAP filtered as low-confidence.
* **rRNA** — RefSeq **18** vs **20**. 
* **tmRNA** — RefSeq **1** vs **1** — exact match.
* **pseudogenes** — RefSeq **138** pseudogenes vs Bakta **22**.

Overall results are similar, the extra tRNAs detected by prokka/bakta might be due to low-confidence threshold. Some other factors such as pipeline difference, contig number difference etc. 


### Q18 — How many genes are annotated as 'hypothetical protein'? Why is that so? How would you tackle that problem?

**Counts in our annotations:**

| Annotator | Hypothetical CDS | Fraction of CDS |
|-----------|-----------------:|----------------:|
| Prokka    | **1,333**        | 43.3 %          |
| Bakta     | **162**          | 5.3 %           |

There is a huge difference between Prokka and Bakta in terms of hypothetical proteins. During Bakta run I downloaded the large annotation database (around 80GB) which helped finding more matches and reducing hypothetical proteins number. Although Bakta results are good, to reduce that even further, annotation refining techniques such as eggNog-mapper can be used.


