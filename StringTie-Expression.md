# Strategy
For this section, we will make use of the "merge" option in StringTie that sets it apart from Kallisto and other transcript quantification tools. The first step in this process is to use the mapped reads from the previous section and assemble them into transcripts. We will use the chr22.gtf file generated in [Reference & Annotation](https://github.com/BarryDigby/RNA_Seq_Tutorial/wiki/Reference,-Annotation-Files) to aid the assembly of transcripts. 

```bash 
#!/bin/bash

stringtie="/home/barry/Desktop/RNA-Seq-tutorial/bin/stringtie-2.0.5.Linux_x86_64/stringtie"

for f in *.bam*; do

        base=$(basename $f .bam)

        $stringtie $f -l "${base}" -p 4 -G ../Annot/chr22.gtf -o ../Assembly/"${base}".gtf

done
```
The Assembly directory now contains individual sample GTF files. We can merge the tumor and normal GTF files separately to generate a 'consensus' transcriptome for each condition. 

```bash 
#!/bin/bash

stringtie="/home/barry/Desktop/RNA-Seq-tutorial/bin/stringtie-2.0.5.Linux_x86_64/stringtie"

$stringtie --merge -p 8 -G ../Annot/chr22.gtf -o normal_merged.gtf normal_list.txt

$stringtie --merge -p 8 -G ../Annot/chr22.gtf -o tumor_merged.gtf tumor_list.txt
```

