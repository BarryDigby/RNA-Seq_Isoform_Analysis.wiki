**not necessary for tutorial**

# Merging BAMs
Before proceeding with visualisation in IGV, merge each sample in tumor and normal together. IGV offers the ability to color reads according to the read group ID/Sample/Library, allowing us to identify individual samples in IGV. 

```bash 
samtools merge tumor.bam tumor_rep1.bam tumor_rep2.bam tumor_rep3.bam

samtools merge normal.bam normal_rep1 normal_rep2.bam normal_rep3.bam
```

Index the newly merged bam files using samtools when finished.

# IGV Visualisation
Navigate to this location on chromosome 22: ```chr22:40,363,200-40,367,500```.

![](https://github.com/BarryDigby/RNA-Seq_Isoform_Analysis/blob/master/images/sashimi.plot.png)

Shown above is a zoomed in window of gene ASDL. On the left, are exon cassettes (blue boxes) that are ubiquitous across all isoforms. On the right, the exon cassette has been skipped in two of the isoforms. 

# Sashimi Plots 
A useful visualization tool to see junctions between exons for RNA-seq data and have an idea of the number of spanning reads at a specific junction. Please note that this step is done before any isoform prediction is done. 

It might be worthwhile revisiting Sashimi plots when the analysis is complete, and visualise differentially expressed isoforms (using Ballgown output as a guide). Sashimi plots are only visual tools, and should never replace a proper statistical analysis. 