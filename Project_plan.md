# Project plan 

## **Overview** 

The research objective is to identify the metabolic potential and gene expression activity in the dead zones. various analyses can be helpful in finding the cosmopolitan bacterioplankton  lineages in the northern Gulf of Mexico. 
 

## **Methodology**

### The main analyses that can be used

1. Data preprocessing

2. Metagenomic assembly

3. Binning

4. Quality check of assembly and bins

5. phylogenetic placements of bins

6. Annotations

7. RNA expression analysis of assembled genomes


## **Timeline**

### Approximate run time for each of the analyses

Quality control - FastQC - ~ 15 min

Trimming - Trimmomatic - ~ 1.5 hours 

Assembly Genome - Megahit - ~ 6 hours

Binning - Metabat - ~ < 30 mins

Quality check -CheckM - ~ 2 hours

Evaluation - Metaquast - ~ 50 mins

Phylogenetic analysis - phylophlan - ~ 6 hours

Annotation - Prokka - ~ 1 hour

Alignment - BWA - ~ 3 hours

Differential expression - HTseq - ~ 3 hours


## **Required resources like tools, software**

Reads preprocessing - **sickle** - command line tool used to trim and crop the sequences. 

DNA Assembly - **Megahit** - Assembler used to identify complex and long metagenomic NGS reads. 

Binning - **Metabat** - An automated metagenome binning software which gives the contig coverage and tetranucleotide frequency.

Quality check for assembly and evaluation of bins - **checkM** - used for accessing the quality of the genomes. the completeness and contamination can be calculated from the statistics of the genome/bins.

Phylogenetic placements - **phylophlan** - Computational pipeline for building highly accurate and resolved phylogenetic trees based on WGS data. 

Functional Annotation - **Prokka** - pipeline that combines different tools for the annotation of prokaryote genomes.

RNA expression analysis of assembled genomes

Mapping - **BWA** - mapping low-divergent sequences against a reference genome.

For finding the actual expression analysis we use **HTseq**

