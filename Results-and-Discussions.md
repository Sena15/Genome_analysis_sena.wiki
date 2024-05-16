The analyses that have been done, their results, and their conclusions will all be documented on this page. The findings we obtain will differ slightly from those in the paper since we are just using a subset of the original data utilized in the study.


***


# Analysis done

**The main analyses that can be used**

1. Data preprocessing

2. Metagenomic assembly

3. Binning

4. Quality check of assembly and bins

5. phylogenetic placements of bins

6. Annotations

7. RNA expression analysis of assembled genomes

***


# Data preprocessing

## **[Quality control](https://github.com/Sena15/Genome_analysis_sena/blob/4e993b70c405169c2eb4432a68d6fa5d4ec99aa6/Scripts/fastqc_code.sh)**

Before we run any more analyses, FastQC will assess the quality of the raw data. So that we may have a better notion of how our reads look and, if necessary, remove any low-quality components. FastQC produces a report with graphical representations of the reads using fastqc files as input.

The parameters used were:

-f fastqc, format we are using.

-t 2, number of threads.

-o / path, path to output directory.


***

###  **Questions**

**1. What is the structure of a FASTQ file?**

> A FASTQ file has four lines for each sequence:

> - The first has a '@' character at the start, then the sequence header
> - The sequence is in the second.
> - The third has a '+' character at the start and can have the same heading as the first.
> - The quality values for every base in the sequence are encoded as ASCII characters in the fourth.  

> For example: @SRR039902.sra.1 GATAAGTGGCAAATATAACTATCGTATGCCGTCT +SRR039902.sra.IIIIIIIIIIIIIIIIII3I0I<I4II


**2. How is the quality of the data stored in the FASTQ files? How are paired reads identified?**

> Each ASCII character in the sequence corresponds to an unique Phred quality score, and the data quality is saved as ASCII characters, one character for each base. Since they have a header, paired readings may be different from one another. SRR4342129_1 and SRR4342129_2, SRR4342133_1 and SRR4342133_2 for instance, are paired reads.


**3. How is the quality of your data?**

Base quality before trimming:

<img src="https://github.com/Sena15/Genome_analysis_sena/blob/main/Images/per_base_quality_before%20trim.png" width="500" height="500">



**4. What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?**

> The adaptor sequences are also present in the reads because Illumina requires adaptors to be attached to the ends of each read for sequencing; these can cause subsequent problems, such as in assembly, since the ends of the reads may not overlap with other reads, or in read mapping, since the wrong bases may cause the sequences to not align. Because of the accumulation of mistakes during the sequencing cycles, the sequence quality decreases as the read progresses. The final results of the read have the most errors since there is a tiny inaccuracy in certain molecules in the cluster's nucleotide incorporation in every cycle.


***


## **Trimming: [Trimmomatic](https://github.com/Sena15/Genome_analysis_sena/blob/4e993b70c405169c2eb4432a68d6fa5d4ec99aa6/Scripts/trimmomatic_command.txt)**

Trimmomatic is a fast, multithreaded command line utility that may be used to trim, crop, and remove adapters from Illumina (FASTQ) data. According to the library preparation and downstream application, these adapters may actually be an issue, so it is preferable to get rid of them. Since our data consists of paired-end Illumina reads, we will use Trimmomatic's "pair-end mode," which accepts two input files and generates four output files (two paired and two unpaired). 

The parameters used were:

PE - paired end mode 

phred33 - Quality control

ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10 

LEADING:3

TRAILING:3 

SLIDINGWINDOW:4:30 

MINLEN:50

***

### **Questions**

**1. How many reads have been discarded after trimming?**

> The adapter sequences were removed, as well as all the leading and trailing bases with quality below 3, all sequences where the average quality per base is below 15 in a 4-base wide sliding window and all reads shorter than 36 bases. Almost, 864.184 reads were discarded.

**2. How can this affect your future analyses and results?**

> The transcriptome may become incomplete if too many reads are eliminated, especially if bias was present throughout the trimming procedure. When read counting, this can cause some results to be removed. The quantity of rejected reads in this case is quite minimal when compared to the most transcribed reads, therefore it shouldn't have a major impact on the result.


**3. How is the quality of your data after trimming?**

> All the sequences have a quality score higher than 30. Which is an improvement from the original results.

Base quality after trimming:

<img src = "https://github.com/Sena15/Genome_analysis_sena/blob/main/Images/per_base_quality_after%20trim.png" width="500" height="500">

**4. What do the LEADING, TRAILING and SLIDINGWINDOW options do?**

> * LEADING: removes bases from the beginning of a read if they are below a threshold quality set.
> * TRAILING: removes bases from the end of a read if they are below a threshold quality set.
> * SLIDING WINDOW: performs a sliding window trimming, cutting if the average quality within the window falls below the quality threshold.

***

### Conclusion

There was already enough quality in the trimmed DNA. The quality of the untrimmed RNA was not good enough for further processing, according to the FastQC study. After trimming, the read quality has significantly increased. Paired reads have greater quality than unpaired reads.


***

# Metagenomic assembly

## **[Megahit](https://github.com/Sena15/Genome_analysis_sena/blob/4e993b70c405169c2eb4432a68d6fa5d4ec99aa6/Scripts/megahit_command.txt)**

An assembler especially designed for large and complex metagenomics NGS reads [1]. For this software we input fastq files and get as output fasta files, containing contigs. Megahit was run on the DNA data, SRR4342129 and SRR4342133. The parameters used were:

--kmin-1pass

--k-min 65

--k-max 105

--k-step 10


***

### **Questions**

**1. How many contigs do you expect? How many do you obtain?**

> For the paper, a total of 217,715,956 bp in 28,080 contigs greater than 3 kbp were produced using all reads. However, as we are just starting with a small portion of the data, as we have already mentioned, we are not expecting to get that many.

> For SRR4342129, I got 223007, and for SRR4342133, I got 216789.


**2. What is the difference between a ‘contig’ and a ‘unitig’?**

> * Contigs are collections of one or more unitigs, which are segments of DNA that overlap to form an area of DNA. 
> * A unitig is a kind of contig that satisfies all reads, overlaps, and mate constraints.


**3. What is the difference between a ‘contig’ and a ‘scaffold’?**

> A scaffold is an assembly of contigs with spacing between them that has been determined and organized. Mate pairs that cross the gap and are fixed in nearby contigs are used to calculate each gap distance.


**4. What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?**

> A k-mer is a subsequence of length k in a biological sequence. The size of an assembly's k-mers has a significant impact on its structure. Short contigs with many connections are produced by small k-mers, whereas longer contigs with fewer connections are produced by large k-mers. 
Consequently, the optimal k-mer size is contingent upon the sequence length (in this example, 50-101 pb); k-mer ~ 60 can be a suitable k-mer size for a sequence of 100 pb. Megahit may do the assembly more many once using varying k-mers; in this instance, we chose k-max 105 and k-min 65.


**5. Can you see any other letter apart from AGTC in your assembly? If so, what are those?**

> In my data, I couldn't find any characters other than AGTC, but if there were, they would stand for a "ambiguous nucleotide," a gap, or just "N" for any base.

***

### Conclusion

The metagenome assemblies produced more contigs of shorter length than the assembly in the paper, despite their success. As expected, just one sample was utilized for each assembly rather than the six DNA sequence files as used in the study. The assembly's quality is greatly affected by the values chosen for k. Our two DNA samples were assigned the same values as Thrash et al. used in order to guarantee accurate results. Lower k- or k-step values would have required more time to analyze, but they may have also resulted in longer average contigs.


***

# Assembly evaluation

## **[Metaquast](https://github.com/Sena15/Genome_analysis_sena/blob/4e993b70c405169c2eb4432a68d6fa5d4ec99aa6/Scripts/metaquast_code.sh)**

Evaluates how good a newly generated genome assembly is. It can work both with and without a reference genome to compare with, and accepts multiple assemblies [2]. The contigs produced during the assembly are compared to reference sequences. For this software we input fasta files and get as output fasta files as well as html reports on the data.

***

### **Questions**

**1. What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig)**

> * N50: It is the amount of all contigs from this length to greater that can cover at least half of the assembly. 
> * N90: is the same concept but for the cover of the 90% of the assembly.


**2. How does your assembly compare with the reference assembly? What can have caused the differences?**

> The number of contigs we have is lower, the overall coverage will be less, and our beginning data is different because we only have a small piece of what they used.


**3. Why do you think your assembly is better/worse than the public one?**

> I believe the public one is better as they are working with longer contigs and more data.

**4. When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes. Is this expected? Does that mean your assembly is bad? Why?**

> It's possible that because Metaquast employs a predetermined number of databases, the reference genomes it used weren't a suitable match for our assembly. This is predicted given that our samples included uncultivated bacteria, which means that any potential genomes may not yet be accessible in public databases. Therefore, it isn't a guarantee that our assembly is flawed.


***

**Results from SRR4342129 and SRR4342133:**

<img src="https://github.com/Sena15/Genome_analysis_sena/blob/main/Images/new1.png" width="300" height="500"> <img src="https://github.com/Sena15/Genome_analysis_sena/blob/main/Images/new33.png" width="300" height="500"> 

> As previously stated, the reference publication used larger contigs and more data, and the following table shows that the great majority of our contigs are shorter than 1 kbp.

***

### Conclusion

Given the source of our reference genomes, it is not unexpected that there are so few aligned bases or contigs, according to the evaluation conducted with MetaQuast. We expected low alignment values to the reference genomes since the sample most likely consisted uncultivated bacteria. Choosing the reference genomes separately might improve (i.e., yield more alignments) the MetaQuast results. Evaluating the quality of a de novo metagenome from an environment that has not been extensively investigated previously is a difficult task.

***

# Binning

## **[Metabat](https://github.com/Sena15/Genome_analysis_sena/blob/4e993b70c405169c2eb4432a68d6fa5d4ec99aa6/Scripts/binning_code.sh)**

We must identify the several species that are present in our sample after compiling readings. We employed Metabat, a metagenome binning tool that incorporates empirical probabilistic distances between genome abundance and tetranucleotide frequency [3], for this job. Fasta files are sent to this software as input, and fasta files are returned in return. Metabat formed 12 and 23 bins.

***

### **Questions**

**1. Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they? Why are they suitable features to use?**

> Contig coverage informs you of the typical number of reads that were made available for each base inside a contig. The nucleotide sequence in a contig was validated by numerous reads, indicating excellent coverage. It can help you determine how much you can rely on your contigs and, hence, your assembly. Tetranucleotide frequency displays how frequently a particular sequence of four bases (such as AATG or GCGC) can be found in a genome. These short DNA pieces frequently deviate from the anticipated frequency in closely related species, making it possible to compare genomes without first aligning them.

**2. Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins. Do the numbers add up?**

<img src="https://github.com/Sena15/Genome_analysis_sena/blob/main/Images/sequence_headers_29.png" width="550" height="500"> <img src="https://github.com/Sena15/Genome_analysis_sena/blob/main/Images/sequence_headers_33.png" width="600" height="500">

> There are fewer contigs than there are overall. This is a result of the filters employed when MetaBat was operating. The default minimum length of 2500 bp imposed by Metabat resulted in the exclusion of many contigs.

***

### Conclusion

MetaBat exceeds other methods in terms of the number of bins found when used as a metagenome binning tool. The short length of a few contigs in our assembly may account for the software's incapacity to produce further bins. More bins would have been produced by a better assembly that made use of all DNA sequence data, since the average contig lengths and contig coverage would have been larger.

***

# Binning evaluation

## **[CheckM](https://github.com/Sena15/Genome_analysis_sena/blob/4e993b70c405169c2eb4432a68d6fa5d4ec99aa6/Scripts/checkm_code.sh)**

When working with metagenomes, CheckM offers a set of tools for evaluating the quality of genomes. It provides you with a number of fundamental genome/bin statistics, estimates the completeness and contamination, and provides you with a rough taxonomic ID [4]. This software produces report files and accepts fasta files as input the parameters used were. 

-x fa - Format is specified 

--reduced_tree


***

### **Questions**

**1. How does CheckM estimate completeness of your genomes? And the contamination values? Do you think this reflects the actual completeness and contamination of your genomes?**

> CheckM calculates the genome's completeness by counting the number of marker sets while taking into account the possibility that only some of the marker sets will be recognized. Based on the number of multicopy marker genes found in each marker set, genome contamination is estimated.
> Since we are only using a small number of genomes and marker genes to evaluate the bins and taking into account the fact that some of the species haven't been sequenced previously, these figures might not accurately reflect reality.

**2. What is the difference between the estimates of “contamination” and “heterogeneity”?**

> Only the multicopy marker genes that are above an amino acid threshold are considered in the calculation of heterogeneity, which is used to demonstrate how phylogenetically diverse the contaminated samples are. We would presume that those marker pairs with extremely similar sequences originate from very closely related organisms.


**3. How precise are the taxonomic ID’s you initially got?**

> Except the root all of them contain at least the kingdom, some of them the class (Gammaproteobacteria, Actinobacteria).

**4. Is it useful to have a rough ID of your assembled genome? Why?**

> A preliminary ID might be quite useful to learn the species makeup because we are working with metagenomes. The information about the family is still important even if we don't get to the species category. Additionally, when we contrast our results with the phylogenetic placement when we perform Phylophlan, we will learn more information.


***

**Results**

for SRR4342129:

![](https://github.com/Sena15/Genome_analysis_sena/blob/main/Images/checkm_29.png)

for SRR4342133

![](https://github.com/Sena15/Genome_analysis_sena/blob/main/Images/checkm_33.png)


> We receive a large number of parameters from CheckM, as shown in the table above, but we wish to pay particular attention to completeness and contamination. These two characteristics will help us determine the bin's quality. Therefore, for the next analyses, we only chose the bins that had a low level of contamination and a high degree of completeness.

***

### Conclusion

Almost all of the bins that were recovered have small levels of contamination. In all, about 50% of the bins are nearly finished.A judge of the lineage prediction is not really possible just now because to the generality of the phylogenetic placements and the fact that nothing surprising has revealed. It would have been useful to compare the bin quality with the outcomes of an alternative metagenome binning method if there had been more time.


***


# Functional Annotation

## **[Prokka](https://github.com/Sena15/Genome_analysis_sena/blob/4e993b70c405169c2eb4432a68d6fa5d4ec99aa6/Scripts/prokka_annotation.sh)**

Prokka is a software pipeline that combines different tools for the annotation of prokaryotic genomes. It combines both structural and functional annotation by predicting and identifying genetic elements encoded in the genome [5]. This software takes as input fasta files and returns, among others gff files. The parameters used were:

--kingdom: the default setting is bacteria, but in same cases it was specified to be archaea.

--prefix: file name output.


***

### **Questions**

**1. What types of features are detected by the software? Which ones are more reliable a priori?**

> Contigs, bases, CDS, rRNA, tmRNA, tRNA, and repeat sections are all covered by the software. Since RNAs are encoded by highly conserved sections and would be less subject to alteration, they may be the most dependable.

**2. Why is it more difficult to do the functional annotation in eukaryotic genomes?**

> Unlike bacterial genomes, eukaryotic genomes have introns, exons, and several repetitive regions. Because of these traits, it is difficult to determine how many proteins will be produced from the number of exons in eukaryotes because we need to search for the ORF. Eukaryotes' upstream genomes are variable as well. All of these add to the process of annotation's little complexity.


**3. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?**

> When a gene's sequence is compared to other sequences with known functions that are kept in the database, the software is unable to match the gene function and assigns the gene the "hypothetical protein" tag. You could use a different annotation program or upload the "hypothetical protein" to different databases to resolve this issue.

**4.How can you evaluate the quality of the obtained functional annotation?**

> You may always try a different annotation program to check whether the outcomes are somewhat comparable and, if so, if you can trust them. To determine how significant the results are, it is also important to consider the e-value; the lower the e-value, the more significant the results.


**5. How comparable are the results obtained from two different structural annotation softwares?**

> It would be difficult to compare the two softwares in our situation because we are working with a metagenome that lacks a reference genome. However, if the reference genome is annotated, it is possible to compare various types of data. To do this, we might, for instance, look at the number of tRNA or the matching start and end of CDSs.

***

### Conclusion

Prokka's analysis identified many coding sequence parts as well as other functional annotations such different RNAs and repeat areas. There is a definite correlation between the number of bases and the amount of CDS in a bin. Since a large number of CDS could not be linked with a particular protein, the majority is uncertain. This should be fixed if time permits because it creates a problem for upcoming expression level analysis.


***

# Mapping

## **[BWA/SAM tools](https://github.com/Sena15/Genome_analysis_sena/blob/4e993b70c405169c2eb4432a68d6fa5d4ec99aa6/Scripts/bwa29_code.sh)**

Low-divergent sequences can be mapped using BWA against a reference genome as long as they don't have an exon-intron structure. These labs will utilize it frequently to map reads against assembled genomes for various objectives.

The most recent method, BWA-MEM, which we utilized is typically advised for high-quality queries because it is quicker and more accurate. Algorithm BWA-MEM accomplishes local alignment. It might generate several principal alignments for various sections of the query sequence. This capability is essential for lengthy sequences. Some techniques, like Picard's markDuplicates, do not, however, function with split alignments.

Samtools is a set of utilities that manipulate alignments in the BAM format. It imports from and exports to the SAM (Sequence Alignment/Map) format, does sorting, merging and indexing, and allows to retrieve reads in any regions swiftly. Parameters used:

samtools view

samtools sort

samtools flagstag


This softwares will tells us how the genes are expressed in the different bins by mapping against the RNA reads. And because we are the RNA reads are from the oxic and hypoxic environments this will give us information on how the genes are expressed in different conditions.

***

### **Questions**

**1. What percentage of your reads map back to your contigs? Why do you think that is?**

> While the reads from the pair SRR4342139 are from a hypoxic environment, those from the pair SRR4342137 come from an oxic environment. We can see how the two settings will impact the protein function using this software. It is challenging to draw any meaningful inferences from this data alone; greater statistical strength is required.

**2. What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?**

> The removal of introns during alternative splicing in eukaryotes may result in inaccurate mapping. Repetitive sequences are a problem that might impact both. I think that sequencing errors in RNA or DNA could be a problem for both initiatives.


**3. What do you interpret from your read coverage differences across the genome?**

> Either a difference in transcription activity or the abundance of the bins can account for the discrepancy in bin percentages. It is impossible to determine if the variation in read coverage is caused by different DNA or somewhat different RNA levels without using DNA Mapping as a comparison.

***

### Conclusion

Although there was a lot of diversity between the bins, the RNA mapping revealed usually low percentages of mapped reads. For the same reasons as previously mentioned, low values are again anticipated when working with metagenomic and metatranscriptomic data. Since the findings of the DNA mapping are required to appropriately interpret the RNA mapped reads, not many inferences can be made from this.


***

# Read counting

## **[HTseq](https://github.com/Sena15/Genome_analysis_sena/blob/4e993b70c405169c2eb4432a68d6fa5d4ec99aa6/Scripts/HTseq29_code.sh)** 

If you are interested in learning how many RNA reads map to various genomic characteristics, such as genes or a particular contig, after mapping the reads to a reference. 

This is a crucial step in doing a differential expression analysis to examine the expression of certain genes.

Only the bins with contamination levels less than 11% underwent this study.

Parameters used:

-f bam: format of the input. In our case BAM.

-r pos: the alignment has been sorted by alignment position.

-t CDS: feature type, which is CDS in the GFF-file (coding sequence).

-i ID: GFF-attribute which will be used as feature ID.

-s no: whether the data is from a strand-specific assay. The default is yes, so we change it to no.

Additionally, the sorted BAM-file as well as the GFF-file from the annotation were given as inputs. As Htseq will complain about nucleotide sequences being present in the GFF-file, those were removed simultaneously when running Htseq. Htseq was run twice for each bin, as one bin has t.

***

### **Questions**

**1. What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?**

> The expressed genes were calculated. Most of the genes are not expressed just by looking at it roughly. 

**2. In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?**

> Low sequencing depth, which is defined by low read counts per sample, and high biological variability—complex microbial communities, whose species composition and abundance may vary significantly between samples—may be some of the contributing variables. Metagenomic studies often focus on these communities. The substantial biological variability might undermine the statistical power to identify genes that are differently expressed since it is challenging to distinguish real changes from the natural variation seen in the microbial population.


***

### Conclusion

Since the bins cannot be compared to one another and since Prokka fails to identify many highly expressed proteins, there are limited interpretation options. The highly expressed genes that have been found are widely distributed and don't provide any insights into the differences in metabolism.


***

# phylogeny

## **[Phylophlan](https://github.com/Sena15/Genome_analysis_sena/blob/4e993b70c405169c2eb4432a68d6fa5d4ec99aa6/Scripts/phylophlan29_code.sh)**

is a computational pipeline for reconstructing phylogenetic trees with high resolution and accuracy using whole-genome sequence data. For metagenomic analysis, it is particularly recommended. This software produces a Newick Tree and a PhyloXML file from a genome file and two fasta files as its input and output, respectively.

 The parameters used were:

-t: taxonomic predictions.

--nproc: number of cores.
 

***

The bins with contamination levels less than 11% were the only ones subjected to this study. The "Interactive Tree of Life" website was used to process the tree that was acquired from PhylophlAn and provide a visual representation:

<img src="https://github.com/Sena15/Genome_analysis_sena/blob/main/Images/Results_phylophlan.png" width="500" height="500">

### **Questions**

**1. How precise are the taxonomic ID’s you got? How could you improve them?**

> The information is more accurate than the data from CheckM, which mostly provided information about the kingdom, because the taxonomic IDs we were able to collect allowed us to classify the species. Additional databases that are specifically used for assigning taxonomic IDs might be utilized to improve this information. By comparing the findings from many databases for the same dataset, we can arrive at a consensus taxonomic ID and increase the reliability of the results.


**2. What are the implications of erroneous IDs to the analyses?**

> When a species is assigned to the incorrect taxon during phylogenetic placement, assumptions about the composition of microorganisms may be incorrectly made in subsequent DNA sample analysis, which might lead to an incorrect result. This could also raise or decrease the anticipated abundance of a species. For instance, this article may indicate that bacteria that aren't supposed to be able to live there are detected in the dead zone.

***

### Conclusion

Several of the bins belong to the same clade in the tree of life and have genomes that are closely connected to one another. Given that every branch indicated by Phylophlan agrees with CheckM's prediction, the phylogenetic placement seems to be successful.

***

# REFERENCES

FastQC (https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)

Trimmomatic (http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)

Megahit (https://github.com/voutcn/megahit)

MetaQuast (https://quast.sourceforge.net/docs/manual.html)

Metabat (https://bitbucket.org/berkeleylab/metabat/wiki/Home)

CheckM (https://github.com/Ecogenomics/CheckM/wiki/Quick-Start)

Prokka (https://github.com/tseemann/prokka#invoking-prokka)

BWA (https://bio-bwa.sourceforge.net/bwa.shtml)

HTSeq (https://htseq.readthedocs.io/en/release_0.9.1/count.html#count)

Phylophlan (https://github.com/biobakery/phylophlan/wiki)
