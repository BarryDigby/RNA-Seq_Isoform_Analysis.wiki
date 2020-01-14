Before receiving a FASTQ file from a researcher, you should have constructed a 'Reference' and 'Annotation' directory in your workspace. When conducting an analysis, you will have the choice of using GRCh38/hg38 or the GRCh37/hg19 reference genome. Whilst the differences between these reference genomes is beyond our scope, the take home message is GRCh38 refers to the ENSEMBL build, whilst hg19 is part of the UCSC build.

Per the STAR Aligner user manual:
> One can use ENSEMBL FASTA files with ENSEMBL GTF files, and UCSC FASTA files with UCSC GTF files. However, since UCSC uses chr1, chr2, chr3.. naming convention and ENSEMBL uses 1, 2, 3 naming, ENSEMBL FASTA and UCSC GTF files should not be mixed together (and vice versa)

# Reference Genome
The ENSEMBL reference files can be found at:  ftp://ftp.ensembl.org/pub/release-86/fasta/homo_sapiens/dna/
Make a directory for the reference genome files: 

```bash
mkdir Reference
cd Reference/
wget ftp://ftp.ensembl.org/pub/release-86/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.chromosome.22.fa.gz
gunzip Homo_sapiens.GRCh38.dna.chromosome.22.fa.gz
```
For the purposes of this tutorial, we will only be working with chromosome 22. For the full ENSEMBL reference genome, use the following link: ftp://ftp.ensembl.org/pub/release-86/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.primary_assembly.fa.gz 

_note: In ENSEMBL genome builds, 'rm' & 'sm' refers to hard masked repeat sequences and soft masked repeat sequences, respectively. Hard masked sequences have their repeat sequences replaced by N's, whilst soft masked repeat sequences are given in lower case._

# Annotation files
As we are using GRCh38, we will be using ENSEMBL for GTF files. For more information on GTF/GFF files, refer to the ENSEMBL website here: https://www.ensembl.org/info/website/upload/gff.html. 

```bash 
mkdir Annotation
cd Annotation/
wget ftp://ftp.ensembl.org/pub/release-86/gtf/homo_sapiens/Homo_sapiens.GRCh38.86.gtf.gz
gunzip Homo_sapiens.GRCh38.86.gtf.gz
```
Due to time constraints for the tutorial we will slice the ENSEMBL GTF file to only include chromosome 22. Code is provided at the bottom of this page to show how it was generated for this tutorial. 

## GTF Files usage for Hisat2/StringTie
When running the HISAT2/StringTie/Ballgown pipeline, known gene/transcript annotations are used for several purposes:
* During the HISAT2 index creation step, annotations may be provided to create local indexes to represent transcripts as well as a global index for the entire reference genome. This allows for faster mapping and better mapping across exon boundaries and splice sites. If an alignment still can not be found it will attempt to determine if the read corresponds to a novel exon-exon junction.
* During the StringTie step, a .gtf file can be used to specify transcript models to guide the assembly process and limit expression estimates to predefined transcripts using the '-G' and '-e' options together. The '-e' option will give you one expression estimate for each of the transcripts in your .gtf file, giving you a 'microarray like' expression result.
* During the StringTie step, if the '-G' option is specified without the '-e' option the .gtf file is used only to 'guide' the assembly of transcripts. Instead of assuming only the known transcript models are correct, the resulting expression estimates will correspond to both known and novel/predicted transcripts.

# Indexing 
To provide fast access to the reference genome, pipelines usually require the reference genome to be indexed. 
First create a splice site file, then an exon file. Finally make the aligner FM index.

```bash
hisat2_extract_splice_sites.py ../Reference/chr22.gtf > chr22.ss
hisat2_extract_exons.py ../Reference/chr22.gtf > chr22.exon
hisat2-build -p 8 --ss chr22.ss --exon chr22.exon ../Reference/chr22.fa ../Reference/chr22.idx
```

## Code to slice GTF by chromosome
```bash 
head Homo_sapiens.GRCh38.86.gtf
```
```bash
#!genome-build GRCh38.p7
#!genome-version GRCh38
#!genome-date 2013-12
#!genome-build-accession NCBI:GCA_000001405.22
#!genebuild-last-updated 2016-06
1	havana	gene	11869	14409	.	+	.	gene_id "ENSG00000223972"; gene_version "5"; gene_name "DDX11L1"; gene_source "havana"; gene_biotype "transcribed_unprocessed_pseudogene"; havana_gene "OTTHUMG00000000961"; havana_gene_version "2";
1	havana	transcript	11869	14409	.	+	.	gene_id "ENSG00000223972"; gene_version "5"; transcript_id "ENST00000456328"; transcript_version "2"; gene_name "DDX11L1"; gene_source "havana"; gene_biotype "transcribed_unprocessed_pseudogene"; havana_gene "OTTHUMG00000000961"; havana_gene_version "2"; transcript_name "DDX11L1-002"; transcript_source "havana"; transcript_biotype "processed_transcript"; havana_transcript "OTTHUMT00000362751"; havana_transcript_version "1"; tag "basic"; transcript_support_level "1";
```

Note: The first 5 lines are comments and not useful. Column 1 looks like the "chromosome" column, but to double check, tell awk to omit the first 5 lines and return unique characters in column 1:
```bash
awk 'FNR > 5 { a[$1]++} END {for (b in a) {print b}}' Homo_sapiens.GRCh38.86.gtf
```
```bash
GL000216.2
GL000219.1
KI270733.1
GL000205.2
KI270442.1
KI270727.1
KI270750.1
GL000194.1
KI270731.1
MT
KI270713.1
KI270734.1
KI270728.1
KI270744.1
GL000195.1
KI270711.1
GL000218.1
GL000225.1
KI270726.1
GL000220.1
GL000213.1
GL000009.2
X
KI270721.1
Y
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
```

Now slice the file by column 1 extracting all matches for '22': 
```bash
awk '$1=="22"' Homo_sapiens.GRCh38.86.gtf > chr22.gtf
```
