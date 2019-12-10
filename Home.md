# Welcome to the RNA_Seq_Tutorial wiki!
My goal in creating this repository is to provide a clear, easy to use workflow for MSc students to follow during MA5112 practical sessions for RNA-Seq. I hope that these workflows can be adopted by the students for future analysis (eg MA5112 assignments | collaborations). 

The repository will be divided into the following areas:
* Reference Genomes + Annotations + Indexing
* Data Quality Control + Trimming Adapters
* Alignment Based RNA-Seq
* Alignment-Free RNA-Seq
* Data Analysis in R

Each section will provide an appropriate description of the tools used and how to generate singularity images to execute the workflows using Nextflow. 

### Alignment Based vs. Alignment Free RNA-Seq
Transcriptome mapping using pseudoalignent is becoming the method of choice for gene/transcript quantification and differential expression analysis. The drawback is that you only focus on known transcripts. 
* Kallisto

However if you are interested in the discovery of new isoforms, genome mapping is useful. 
* Hisat2 - StringTie

In my experience researchers are interested in 'straight forward' mRNA quantification and subsequent differential gene expression analysis between cell conditions of interest. Personally, I have not used Hisat2 / Stringtie since MA5112 (sorry Pilib).  