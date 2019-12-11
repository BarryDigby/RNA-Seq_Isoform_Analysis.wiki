# Introduction
My goal in creating this repository is to provide a clear, easy to use workflow for MSc students to follow during MA5112 practical sessions for RNA-Seq. I hope that these workflows can be adopted by the students for future analysis (eg MA5112 assignments | collaborations). 

The repository will be divided into the following areas:
* Reference Genomes + Annotations + Indexing
* Data Quality Control + Trimming Adapters
* Alignment Based RNA-Seq
* Alignment-Free RNA-Seq
* Data Analysis in R

Each section will provide an appropriate description of the tools used and how to generate singularity images to execute the workflows using Nextflow. 

### Alignment Based vs. Alignment Free RNA-Seq
Transcriptome mapping using **pseudoalignment** is becoming the method of choice for gene/transcript quantification and differential expression analysis. Pseudoalignment involves rapidly determining the compatibility of reads with target cDNA, without the need for alignment. The drawback is that you only focus on known transcripts. 
* Kallisto > TXImport > DESeq2

'Straight forward' mRNA quantification and subsequent differential gene expression analysis between cell conditions of interest can be performed accurately and **extremely quickly** using Kallisto.

The 'new tuxedo suite' contains Hisat2, Stringtie and Ballgown which have superseded Hisat, Tophat and Cufflinks. The tuxedo suite aims to align reads to a genome and is capable of assembling transcripts including novel splice variants for novel isoform detection. 
* Hisat2 > StringTie > Ballgown

Stringtie offers the advantage of generating a global, unified set of transcripts (isoforms) across multiple RNA-Seq samples, at the cost of speed and workflow complexity. 

### Reference for Tutorial:
The contents of this tutorial are based on:

Malachi Griffith*, Jason R. Walker, Nicholas C. Spies, Benjamin J. Ainscough, Obi L. Griffith*. 2015. Informatics for RNA-seq: A web resource for analysis on the cloud. PLoS Comp Biol. 11(8):e1004393.
