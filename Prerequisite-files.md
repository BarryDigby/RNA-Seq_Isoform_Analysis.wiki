Before receiving a FASTQ file from a researcher, you should have constructed a 'Reference' and 'Annotation' directory in your workspace. When conducting an analysis, you will have the choice of using GRCh38/hg38 or the GRCh37/hg19 reference genome. Whilst the differences between these reference genomes is beyond our scope, the take home message is GRCh38 refers to the ENSEMBL build, whilst hg19 is part of the UCSC build.

Per the STAR Aligner user manual:
> One can use ENSEMBL FASTA files with ENSEMBL GTF files, and UCSC FASTA files with UCSC GTF files. However, since UCSC uses chr1, chr2, chr3.. naming convention and ENSEMBL uses 1, 2, 3 naming, ENSEMBL FASTA and UCSC GTF files should not be mixed together (and vice versa)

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