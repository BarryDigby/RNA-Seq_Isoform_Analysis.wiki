# Hisat2
HISAT2 is a fast and sensitive alignment program for mapping next-generation sequencing reads (both DNA and RNA) to a population of human genomes. HISAT2 uses a large set of small GFM indexes that collectively cover the whole genome (each index representing a genomic region of 56 Kbp, with 55,000 indexes needed to cover the human population). These small indexes (called local indexes), combined with several alignment strategies, enable rapid and accurate alignment of sequencing reads. This new indexing scheme is called a Hierarchical Graph FM index (HGFM).

For the tutorial, we will perform read mapping, and pipe the output directly to samtools to convert the SAM file to a BAM file. This reduces the amount of steps, memory, and computational work for the workflow. 

Hisat2 requires you to provide 'Read Group' information for each sample. It is good practice to learn how to identify patterns in the fastq sample names, and exploit them using regex to save yourself the trouble of manually entering these fields. The concept of Read Group identifiers will come up again in Variant calling using GATK, so it is best to get comfortable with it now.

### Read Group Example
Take a sample from our analysis:
```bash 
hcc1395_normal_rep1_r1.fastq.gz 
hcc1395_normal_rep1_r2.fastq.gz

hcc1395_tumor_rep3_r1.fastq.gz
hcc1395_tumor_rep3_r2.fastq.gz
```

*Ignore R1 and R2 for Read Group identifiers, as they will be merged at this step in the analysis. 
* Tumor/Normal can act as the Sample ID.
* Normal_Rep1 , Tumour_Rep3 can act as the Read Group ID. This is a unique identifier for each sample. 
* The full name 'hcc1395_normal_rep1' can serve as the Library. 

