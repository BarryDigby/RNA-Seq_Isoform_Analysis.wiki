Before receiving a FASTQ file from a researcher, you should have constructed a 'Reference' and 'Annotation' directory in your workspace. When conducting an analysis, you will have the choice of using GRCh38/hg38 or the GRCh37/hg19 reference genome. Whilst the differences between these reference genomes is beyond our scope, the take home message is GRCh38 refers to the ENSEMBL build, whilst hg19 is part of the UCSC build. If you choose to use the ENSEMBL build, you **must** therefore use ENSEMBL generated annotation files (GTF, GFF, cDNA etc) to avoid complications and inconsistencies. My preference is to use ENSEMBL references for downstream analysis in R using BiomaRt. 

# Reference Genome
The ENSEMBL reference files can be found at:  ftp://ftp.ensembl.org/pub/release-86/fasta/homo_sapiens/dna/
Make a directory for the reference genome files: 

```bash
mkdir Ref
cd Ref/
wget ftp://ftp.ensembl.org/pub/release-86/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.chromosome.22.fa.gz
gunzip Homo_sapiens.GRCh38.dna.chromosome.22.fa.gz
```
For the purposes of this tutorial, we will only be working with chromosome 22. For the full ENSEMBL reference genome, use the following link: ftp://ftp.ensembl.org/pub/release-86/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.primary_assembly.fa.gz 

_note: In ENSEMBL genome builds, 'rm' & 'sm' refers to hard masked repeat sequences and soft masked repeat sequences, respectively. Hard masked sequences have their repeat sequences replaced by N's, whilst soft masked repeat sequences are given in lower case._