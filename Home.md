# Introduction
_**Motivation for Analysis:**_ Analysis of RNA sequencing (RNA-Seq) data revealed that the vast majority of
human genes express multiple mRNA isoforms, produced by alternative pre-mRNA splicing and other mechanisms, and that most alternative isoforms vary in expression between human tissues. This tutorial aims to provide a method to detect, annotate and predict alternative splicing in deep sequencing reads.

The repository will be divided into the following areas:
* Reference Genomes + Annotations + Indexing
* Data Quality Control + Trimming Adapters
* Mapping using HISAT2
* Transcript Assembly using StringTie 
* Visualisation in IGV (Sashimi splots)
* Differential Isoform Expression Analysis using Ballgown. 


Singularity containers and Nextflow scripts to execute the analysis will be provided under <code> (when put together!). 

# Dataset
This toy dataset is derived from the HCC1395 breast cancer cell line (TNM stage IIA, grade 3, primary ductal carcinoma) and from HCC1395BL matched lymphoblastoid lines (matched normal EBV transformed lymphoblast cell line). This analysis is therefore a tumour vs. normal cell line comparison. The reads are paired-end 151-mers generated on an Illumina HiSeq instrument. In order to save time, the test data has been pre-filtered for reads that appear to map to chromosome 22.

The Data is available at ```/data/MA5112/Practicals/RNA-Seq/Stringtie_Practical/Data```. Copy the fastq.gz files to your ```/data/``` directory