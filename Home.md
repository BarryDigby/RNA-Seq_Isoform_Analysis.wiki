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
The practice dataset includes 3 replicates of data from the HCC1395 breast cancer cell line and 3 replicates of data from HCC1395BL matched lymphoblastoid line. So, this will be a tumor vs normal (cell line) comparison. The reads are paired-end 151-mers generated on an Illumina HiSeq instrument. The test data has been pre-filtered for reads that appear to map to chromosome 22.