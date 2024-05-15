The analyses that have been done, their results, and their conclusions will all be documented on this page. The findings we obtain will differ slightly from those in the paper since we are just using a subset of the original data utilized in the study.


***


### Analysis done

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


***


### 1. Data preprocessing

**Quality control**

Before we run any more analyses, FastQC will assess the quality of the raw data. So that we may have a better notion of how our reads look and, if necessary, remove any low-quality components. FastQC produces a report with graphical representations of the reads using fastqc files as input.
The parameters used were:

-f fastqc, format we are using.

-t 2, number of threads.

-o / path, path to output directory.


***

**Questions**
1. What is the structure of a FASTQ file?

It consists of four lines, each of which represents a line for the sequence identifier, the sequence itself, the line for the quality score identification, and the quality score for the sequence  Example: @SRR039902.sra.1 GATAAGTGGCAAATATAACTATCGTATGCCGTCT +SRR039902.sra.IIIIIIIIIIIIIIIIII3I0I<I4II

An integer value used to describe the estimated chance of an error (the base being inaccurate) is known as the Quality Score (Q Score) of a base. P = 10-Q/10 Q = -10 log10(P), where P is the error probability.


2. How is the quality of the data stored in the FASTQ files? How are paired reads identified?

The same filename is used for paired reads, followed by an underscore designating which pair. SRR4342129_1 and SRR4342129_2, SRR4342133_1 and SRR4342133_2 for instance, are paired reads.


3. How is the quality of your data?

Base quality before trimming:

![](https://github.com/Sena15/Genome_analysis_sena/blob/main/Images/per_base_quality_before%20trim.png)


4. What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?

We only have problems with the RNA data since it has not been trimmed, and this might be because the sequence contains adaptors at the end of it. This would be verified by the fastqc graph because the quality of the sequence declines significantly toward the end.


***


**Trimming: Trimmomatic**

Trimmomatic is a fast, multithreaded command line utility that may be used to trim, crop, and remove adapters from Illumina (FASTQ) data. According to the library preparation and downstream application, these adapters may actually be an issue, so it is preferable to get rid of them. Since our data consists of paired-end Illumina reads, we will use Trimmomatic's "pair-end mode," which accepts two input files and generates four output files (two paired and two unpaired)****. The criteria were as follows:

PE - paired end mode 

phred33 - Quality control

ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10 

LEADING:3

TRAILING:3 

SLIDINGWINDOW:4:30 

MINLEN:50

***

**Questions**

1. How many reads have been discarded after trimming?

reads discarded - 864.18

2. How can this affect your future analyses and results?

It is expected that the final results will be more accurate because the data is of higher quality. Even if we do lose some information in the process, it will still result in fewer readings but a higher percentage of mappable reads.


3. How is the quality of your data after trimming?

All the sequences have a quality score higher than 30. Which is an improvement from the original results.

Base quality after trimming:

![](https://github.com/Sena15/Genome_analysis_sena/blob/main/Images/per_base_quality_after%20trim.png)

4. What do the LEADING, TRAILING and SLIDINGWINDOW options do?

LEADING: removes bases from the beginning of a read if they are below a threshold quality set.
TRAILING: removes bases from the end of a read if they are below a threshold quality set.
SLIDING WINDOW: performs a sliding window trimming, cutting if the average quality within the window falls below the quality threshold.


***

### 2. Metagenomic assembly

**Megahit**

An assembler especially designed for large and complex metagenomics NGS reads [1]. For this software we input fastq files and get as output fasta files, containing contigs. Megahit was run on the DNA data, SRR4342129 and SRR4342133. The parameters used were:

--kmin-1pass

--k-min 65

--k-max 105

--k-step 10


***

**Questions**

1. How many contigs do you expect? How many do you obtain?

All reads were utilized to produce a total of 217,715,956 bp in 28,080 contigs larger than 3 kbp for the article. But we cannot expect to get that many since, as we previously indicated, we are starting with a fraction of the data.

I obtained 223007 for SRR4342129 and 216789 216789 for SRR4342133.

2. What is the difference between a ‘contig’ and a ‘unitig’?

Contigs, which are made up of one or more unitigs, are DNA segments that, when they are overlapped, comprise a DNA region. A sort of contig that is compatible with all the reads, overlaps, and mate restrictions is called a unitig.


3. What is the difference between a ‘contig’ and a ‘scaffold’?

A scaffold is a collection of contigs that has been arranged and given distances between each contig. Each gap distance is calculated using mate pairs that span the gap and are anchored in neighboring contigs.


4. What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?

A biological sequence may contain k-mers, which are subsequences of length k. The k-mer size has a significant impact on how an assembly is structured. Large k-mers result in longer contigs with fewer connections while small k-mers yield shorter contigs with a lot of connections. A decent k-mer size for a sequence of 100 pb can be k-mer 60. As a result, the optimal k-mer size depends on the sequence length (in this case, 50-101 pb). Megahit can carry out the assembly more many once with various k-mers; in this instance, we utilized k-max 105 and k-min 65.


5. Can you see any other letter apart from AGTC in your assembly? If so, what are those?

In my data, I couldn't find any characters other than AGTC, but if there were, they would stand for a "ambiguous nucleotide," a gap, or just "N" for any base.

***

### Assembly evaluation

**Metaquast**
Evaluates how good a newly generated genome assembly is. It can work both with and without a reference genome to compare with, and accepts multiple assemblies [2]. The contigs produced during the assembly are compared to reference sequences. For this software we input fasta files and get as output fasta files as well as html reports on the data.

***

**Questions**
1. What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig)

N50: This is the total number of contigs, ranging in length from this point onward, that can cover at least half of the assembly. The concept behind N90 is the same, but 90% of the assembly is covered.


2. How does your assembly compare with the reference assembly? What can have caused the differences?

The number of contigs we have is lower, the overall coverage will be less, and our beginning data is different because we only have a small piece of what they used.


3. Why do you think your assembly is better/worse than the public one?

I believe the public one is better as they are working with longer contigs and more data.

4. When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes. Is this expected? Does that mean your assembly is bad? Why?

It's possible that because Metaquast employs a predetermined number of databases, the reference genomes it used weren't a suitable match for our assembly. This is predicted given that our samples included uncultivated bacteria, which means that any potential genomes may not yet be accessible in public databases. Therefore, it isn't a guarantee that our assembly is flawed.


***

Results from SRR4342129:

![](https://github.com/Sena15/Genome_analysis_sena/blob/main/Images/new1.png)

Results from SRR4342133:

![](https://github.com/Sena15/Genome_analysis_sena/blob/main/Images/new33.png)

As previously stated, the reference publication used larger contigs and more data, and the following table shows that the great majority of our contigs are shorter than 1 kbp.

***

### 3. binning

**Metabat**

We must identify the several species that are present in our sample after compiling readings. We employed Metabat, a metagenome binning tool that incorporates empirical probabilistic distances between genome abundance and tetranucleotide frequency [3], for this job. Fasta files are sent to this software as input, and fasta files are returned in return. Metabat formed 12 and 23 bins.

***

**Questions**

1. Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they? Why are they suitable features to use?

Contig coverage informs you of the typical number of reads that were made available for each base inside a contig. The nucleotide sequence in a contig was validated by numerous reads, indicating excellent coverage. It can help you determine how much you can rely on your contigs and, hence, your assembly. Tetranucleotide frequency displays how frequently a particular sequence of four bases (such as AATG or GCGC) can be found in a genome. These short DNA pieces frequently deviate from the anticipated frequency in closely related species, making it possible to compare genomes without first aligning them.

2. Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins. Do the numbers add up?

![](https://github.com/Sena15/Genome_analysis_sena/blob/main/Images/sequence_headers_29.png)

![](https://github.com/Sena15/Genome_analysis_sena/blob/main/Images/sequence_headers_33.png)

There are fewer contigs than there are overall. This is a result of the filters employed when MetaBat was operating. The default minimum length of 2500 bp imposed by Metabat resulted in the exclusion of many contigs.

***

### 4. Binning evaluation

**CheckM**

When working with metagenomes, CheckM offers a set of tools for evaluating the quality of genomes. It provides you with a number of fundamental genome/bin statistics, estimates the completeness and contamination, and provides you with a rough taxonomic ID [4]. This software produces report files and accepts fasta files as input the parameters used were. 

-x fa - Format is specified 

--reduced_tree


***

**Questions**

1. How does CheckM estimate completeness of your genomes? And the contamination values? Do you think this reflects the actual completeness and contamination of your genomes?

CheckM calculates the genome's completeness by counting the number of marker sets while taking into account the possibility that only some of the marker sets will be recognized. Based on the number of multicopy marker genes found in each marker set, genome contamination is estimated.
Since we are only using a small number of genomes and marker genes to evaluate the bins and taking into account the fact that some of the species haven't been sequenced previously, these figures might not accurately reflect reality.

2. What is the difference between the estimates of “contamination” and “heterogeneity”?

Only the multicopy marker genes that are above an amino acid threshold are considered in the calculation of heterogeneity, which is used to demonstrate how phylogenetically diverse the contaminated samples are. We would presume that those marker pairs with extremely similar sequences originate from very closely related organisms.


3. How precise are the taxonomic ID’s you initially got?

Except the root all of them contain at least the kingdom, some of them the class (Gammaproteobacteria, Actinobacteria).

4. Is it useful to have a rough ID of your assembled genome? Why?

A preliminary ID might be quite useful to learn the species makeup because we are working with metagenomes. The information about the family is still important even if we don't get to the species category. Additionally, when we contrast our results with the phylogenetic placement when we perform Phylophlan, we will learn more information.


***

**Results**

for SRR4342129:

![](https://github.com/Sena15/Genome_analysis_sena/blob/main/Images/checkm_29.png)

for SRR4342133

![](https://github.com/Sena15/Genome_analysis_sena/blob/main/Images/checkm_33.png)


We receive a large number of parameters from CheckM, as shown in the table above, but we wish to pay particular attention to completeness and contamination. These two characteristics will help us determine the bin's quality. Therefore, for the next analyses, we only chose the bins that had a low level of contamination and a high degree of completeness.


***


### 5. Functional Annotation

**Prokka**
Prokka is a software pipeline that combines different tools for the annotation of prokaryotic genomes. It combines both structural and functional annotation by predicting and identifying genetic elements encoded in the genome [5]. This software takes as input fasta files and returns, among others gff files. The parameters used were:

--kingdom: the default setting is bacteria, but in same cases it was specified to be archaea.

--prefix: file name output.


***

**Questions**

1. What types of features are detected by the software? Which ones are more reliable a priori?

Contigs, bases, CDS, rRNA, tmRNA, tRNA, and repeat sections are all covered by the software. Since RNAs are encoded by highly conserved sections and would be less subject to alteration, they may be the most dependable.

2. Why is it more difficult to do the functional annotation in eukaryotic genomes?

Unlike bacterial genomes, eukaryotic genomes have introns, exons, and several repetitive regions. Because of these traits, it is difficult to determine how many proteins will be produced from the number of exons in eukaryotes because we need to search for the ORF. Eukaryotes' upstream genomes are variable as well. All of these add to the process of annotation's little complexity.


3. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?

When a gene's sequence is compared to other sequences with known functions that are kept in the database, the software is unable to match the gene function and assigns the gene the "hypothetical protein" tag. You could use a different annotation program or upload the "hypothetical protein" to different databases to resolve this issue.

4.How can you evaluate the quality of the obtained functional annotation?

You may always try a different annotation program to check whether the outcomes are somewhat comparable and, if so, if you can trust them. To determine how significant the results are, it is also important to consider the e-value; the lower the e-value, the more significant the results.


5. How comparable are the results obtained from two different structural annotation softwares?

It would be difficult to compare the two softwares in our situation because we are working with a metagenome that lacks a reference genome. However, if the reference genome is annotated, it is possible to compare various types of data. To do this, we might, for instance, look at the number of tRNA or the matching start and end of CDSs.

***

### 6. Mapping

BWA/SAM tools

Low-divergent sequences can be mapped using BWA against a reference genome as long as they don't have an exon-intron structure. These labs will utilize it frequently to map reads against assembled genomes for various objectives.

The most recent method, BWA-MEM, which we utilized is typically advised for high-quality queries because it is quicker and more accurate. Algorithm BWA-MEM accomplishes local alignment. It might generate several principal alignments for various sections of the query sequence. This capability is essential for lengthy sequences. Some techniques, like Picard's markDuplicates, do not, however, function with split alignments.

Samtools is a set of utilities that manipulate alignments in the BAM format. It imports from and exports to the SAM (Sequence Alignment/Map) format, does sorting, merging and indexing, and allows to retrieve reads in any regions swiftly. Parameters used:

samtools view

samtools sort

samtools flagstag


This softwares will tells us how the genes are expressed in the different bins by mapping against the RNA reads. And because we are the RNA reads are from the oxic and hypoxic environments this will give us information on how the genes are expressed in different conditions.

***

**Questions**

1. What percentage of your reads map back to your contigs? Why do you think that is?

While the reads from the pair SRR4342139 are from a hypoxic environment, those from the pair SRR4342137 come from an oxic environment. We can see how the two settings will impact the protein function using this software. It is challenging to draw any meaningful inferences from this data alone; greater statistical strength is required.

2. What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?

The removal of introns during alternative splicing in eukaryotes may result in inaccurate mapping. Repetitive sequences are a problem that might impact both. I think that sequencing errors in RNA or DNA could be a problem for both initiatives.


3. What do you interpret from your read coverage differences across the genome?

Either a difference in transcription activity or the abundance of the bins can account for the discrepancy in bin percentages. It is impossible to determine if the variation in read coverage is caused by different DNA or somewhat different RNA levels without using DNA Mapping as a comparison.

***

### 7. Read counting

**HTseq**

You might be interested in learning how many RNA reads map to various genomic characteristics, such as genes or a particular contig, after mapping the reads to a reference. This is a crucial step in doing a differential expression analysis to examine the expression of certain genes.

Only the bins with contamination levels less than 11% underwent this study.

Parameters used:

-f bam: format of the input. In our case BAM.

-r pos: the alignment has been sorted by alignment position.

-t CDS: feature type, which is CDS in the GFF-file (coding sequence).

-i ID: GFF-attribute which will be used as feature ID.

-s no: whether the data is from a strand-specific assay. The default is yes, so we change it to no.

Additionally, the sorted BAM-file as well as the GFF-file from the annotation were given as inputs. As Htseq will complain about nucleotide sequences being present in the GFF-file, those were removed simultaneously when running Htseq. Htseq was run twice for each bin, as one bin has t.

***

**Questions**

1. What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?

The expressed genes were calculated. Most of the genes are not expressed just by looking at it roughly. 

2. In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?

Since many of the highly expressed proteins aren't recognized by Prokka, we can't compare the different bins and come to reliable conclusions. The found genes are widespread and prevent us from drawing any conclusions about metabolism.

***

### 8. phylogeny

**Phylophlan**

is a computational pipeline for reconstructing phylogenetic trees with high resolution and accuracy using whole-genome sequence data. For metagenomic analysis, it is particularly recommended. This software produces a Newick Tree and a PhyloXML file from a genome file and two fasta files as its input and output, respectively.

 The parameters used were:

-t: taxonomic predictions.

--nproc: number of cores.
 

***

**Questions**

1. How precise are the taxonomic ID’s you got? How could you improve them?

The information is more accurate than the results from CheckM, which typically only provided information about the kingdom, because the taxonomic IDs we collected provide information up to the species classification. By comparing the results of several databases for the same dataset, we may arrive at a consensus taxonomic ID and increase the reliability of the results. This information could be improved using other databases that currently exist and are specifically used for the assignment of taxonomic IDs.


2. What are the implications of erroneous IDs to the analyses?

When phylogenetic placement assigns a species to the incorrect taxon, the anticipated abundance of that species may increase or decrease, which may result in incorrect assumptions about the composition of microbes when the DNA samples are further analyzed. For instance, it could imply in this study that bacteria are discovered in the dead zone despite not being able to thrive there.

***

### REFERENCES

1. MEGAHIT - Metagenomics. 
2. Mikheenko, Alla, et al. “MetaQUAST: Evaluation of Metagenome Assemblies.” Bioinformatics, vol. 32, no. 7, Apr. 2016, pp. 1088–90. DOI.org (Crossref), doi:10.1093/bioinformatics/btv697.
3. Berkeleylab / MetaBAT / Wiki / Home — Bitbucket. https://bitbucket.org/berkeleylab/metabat/wiki/Home.
4. “Ecogenomics/CheckM.” GitHub. github.com, https://github.com/Ecogenomics/CheckM.
5. Seemann, Torsten. Tseemann/Prokka. 2014. 2020. GitHub, https://github.com/tseemann/prokka.
6. Bwa. http://bio-bwa.sourceforge.net/bwa.shtml.
