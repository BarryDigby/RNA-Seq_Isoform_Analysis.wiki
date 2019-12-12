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

* SM = Sample. The name of the sample sequenced in this read group. We can think of this in terms of cell conditions. In our case, it is simply tumor or normal. 

*ID = Read group identifier. This tag identifies which read group each read belongs to, so each read group's ID must be unique. To uniquely identify each subset of reads in the samples, adding the 'rep' tag to tumor or normal will suffice. (e.g normal_rep1)

*LB = DNA preparation library identifier. **not relevant for RNA-Seq**. MarkDuplicates uses the LB field to determine which read groups might contain molecular duplicates, in case the same DNA library was sequenced on multiple lanes.

