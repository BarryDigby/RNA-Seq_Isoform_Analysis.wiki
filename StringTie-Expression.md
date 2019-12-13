# Strategy
1. Perform reference guided transcript assembly on each individual sample.
2. Merge transcript predictions from all samples into a single model of the transcriptome. 
3. Annotate this predicted transcriptome with known transcriptome information.
4. Estimate abundance for each of the transcripts in this final transcriptome model in each sample. 

In the final result we have abundance for all the same transcripts across all samples. This includes a combination of predicted and known transcripts. In our output files these appear as transcripts with names like MSTRG.204.5 ('MSTRG' is StringTie nomenclature for predicted transcripts) and ENST00000421865 (ENSEMBL transcript ID).

***
**N.B: StringTie has a 'De Novo' transcript assembly option, where -G is not used. This is not necessary for the human genome which is well annotated. In my experience I have used it once (for OsHV-1 transcriptome assembly), when the organisms genome was poorly annotated. Do not confuse 'predicted transcripts' in the following steps with 'de novo assembly'. We are telling StringTie to take chr22.gtf into consideration when assembling transcripts ```-G``` but also allowing for the assembly of predicted transcripts by removing the ```-e``` option, which tells StringTie to strictly adhere to chr22.gtf.**
***

# 1. Transcript Assembly
Using mapped reads from the output of Hisat2 and samtools, we will use StringTie to assemble these reads. For this step, we will be using the 'Reference Guided' approach with chr22.gtf generated in [Reference & Annotation](https://github.com/BarryDigby/RNA_Seq_Tutorial/wiki/Reference,-Annotation-Files) to aid the assembly of transcripts. 

```bash 
#!/bin/bash

stringtie="/home/barry/Desktop/RNA-Seq-tutorial/bin/stringtie-2.0.5.Linux_x86_64/stringtie"

for f in *.bam*; do

        base=$(basename $f .bam)

        $stringtie $f -l "${base}" -p 4 -G ../Annot/chr22.gtf -o ../Assembly/"${base}".gtf

done
```

# 2. Create a model Transcriptome
In Step 1, Stringtie assigned arbitrary MSTRG transcript IDs to each predicted transcript assembled from the reads. One complication with this method is that in each library a different set of transcripts is likely to be predicted for each library. There may be a lot of similarities but the number of transcripts and their exact structure will differ in the output files for each library. Before you can compare across libraries you therefore need to determine which transcripts correspond to each other across the libraries. 

```bash
ls -1 *rep* > file_list.txt
```

```bash 
#!/bin/bash

stringtie="/home/barry/Desktop/RNA-Seq-tutorial/bin/stringtie-2.0.5.Linux_x86_64/stringtie"

$stringtie --merge -p 8 -G ../Annot/chr22.gtf -o transcripts_merged.gtf file_list.txt
```

***
**Inspect transcripts_merged.gtf and chr22.gtf in IGV and observe splice isoforms**
***

# 3. Annotate predicted transcriptome 

```bash
../bin/gffcompare-0.11.5.Linux_x86_64/gffcompare -r ../Annot/chr22.gtf -o ../gffcomp/gffcmp transcripts_merged.gtf 
```
* ```-r``` : Each sample is matched against this file, and sample isoforms are tagged as overlapping, matching, or novel where appropriate.

# 4. Estimate Transcript Abundance
```bash
#!/bin/bash

stringtie="/home/barry/Desktop/RNA-Seq-tutorial/bin/stringtie-2.0.5.Linux_x86_64/stringtie"

for f in *.bam*; do

        base=$(basename $f .bam)
        mkdir -p ../ballgown/"${base}"

        $stringtie -e -B -G ../gffcomp/gffcmp.annotated.gtf -A "${base}".out -o ../ballgown/"${base}"/"${base}".gtf -p 8 $f

done
```
