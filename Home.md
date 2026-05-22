# RNA-seq & Tn-seq Analysis of Vancomycin-Resistant *Enterococcus faecium*



This wiki documents a bioinformatics replication study of *RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant *Enterococcus faecium* during growth in human serum — _Zhang et al. (2017)_* [[1]](#1), conducted as part of the Genome Analysis course at Uppsala University (2026). The project re-analyses RNA-seq and Tn-seq data from *Enterococcus faecium* strain E745 to identify genes and pathways required for growth in human blood serum.

---
![Enterococcus faecium colony image collage](efaecium.png)
_Image: Collage of *Enterococcus faecium* colony images from the DIBaS dataset [[2]](#2). Gram-stained; imaged with an Olympus CX31 microscope (SC30 camera) at 100× oil-immersion objective._

## Wiki Contents

**Project**
- [Project Plan](Project-Plan) — Aims, workflow overview, data management plan, UPPMAX directory structure

**Analyses**
- [Quality Control](Quality-Control) — Raw + post-trim FastQC / MultiQC summary, Trimmomatic parameters and survival statistics, and Grade 4 Q1–Q6 answers
- [Genome Assembly and Evaluation](Genome-Assembly-and-Evaluation) — Canu / Flye / SPAdes assemblies, Pilon polishing, QUAST + BUSCO + MUMmer evaluation, and Grade 4 Q7–Q14 answers
- [Genome Annotation](Genome-Annotation) — Prokka structural annotation, eggNOG functional annotation, and Grade 4 Q15–Q18 answers
- [RNA Mapping, Counting & Expression](RNA-Mapping-Counting-Expression) — BWA-MEM mapping, HTSeq counts, DESeq2 (serum vs BHI), and Grade 4 Q19–Q27 answers

**Logs**
- [Daily Work Log](Daily-Work-Log) — Chronological record of work sessions
- [Error Log](Error-Log) — Technical issues and solutions
- [AI Usage Declaration](AI-Usage-Declaration) — Disclosure of AI tool usage per course policy

---

## References

<a id="1">[1]</a>
Zhang X, de Maat V, Guzmán Prieto AM, Prajsnar TK, Bayjanov JR, de Been M, Rogers MRC, Bonten MJM, Mesnage S, Willems RJL, van Schaik W. RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant _Enterococcus faecium_ during growth in human serum. _BMC Genomics_. 2017;18:893. https://doi.org/10.1186/s12864-017-4299-9

<a id="2">[2]</a>
Zieliński B, Plichta A, Misztal K, Spurek P, Brzychczy-Włoch M, Ochońska D. Deep learning approach to bacterial colony classification. _PLOS ONE_. 2017;12(9):1–14. https://doi.org/10.1371/journal.pone.0184554
