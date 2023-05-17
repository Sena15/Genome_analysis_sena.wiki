
***
# Results and Discussions:

This page will record the analyses performed, the findings, and an analysis of those findings. We are only using a portion of the original data used in the research, thus the results we get will not be precisely the same as those in the paper.

***


### Analysis done:

**The main analyses that can be used**

1. Data preprocessing

2. Metagenomic assembly

3. Binning

4. Quality check of assembly and bins

5. phylogenetic placements of bins

6. Annotations

7. RNA expression analysis of assembled genomes

***


### softwares/tools used to run the analysis

Quality control - FastQC 

Trimming - Trimmomatic 

Assembly Genome - Megahit 

Binning - Metabat 

Quality check -CheckM

Evaluation - Metaquast

Phylogenetic analysis - phylophlan

Annotation - Prokka

Alignment - BWA

Differential expression - HTseq

### 1. Data preprocessing

**Quality control**

Before we run any more analyses, FastQC will assess the quality of the raw data. So that we may have a better notion of how our reads seem and, if necessary, remove any low-quality components. FastQC produces a report with graphical representations of the reads using fastqc files as input [1]. 
The criteria were as follows:

-f fastqc
-t 2
-o / path to output directory

***

**Questions**
What is the structure of a FASTQ file?
How is the quality of the data stored in the FASTQ files? How are paired reads identified?
How is the quality of your data?
What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?





