# Hisat2
HISAT2 is a fast and sensitive alignment program for mapping next-generation sequencing reads (both DNA and RNA) to a population of human genomes. HISAT2 uses a large set of small GFM indexes that collectively cover the whole genome (each index representing a genomic region of 56 Kbp, with 55,000 indexes needed to cover the human population). These small indexes (called local indexes), combined with several alignment strategies, enable rapid and accurate alignment of sequencing reads. This new indexing scheme is called a Hierarchical Graph FM index (HGFM).

For the tutorial, we will perform read mapping, and pipe the output directly to samtools to convert the SAM file to a BAM file, and sort it. This reduces the amount of steps, memory, and computational work for the workflow. The following code is a snippet from ```new_tuxedo.nf``` in the **<> code** section:

```nextflow
process Hisat2_Alignment {
	publishDir "BAMS/", mode:'copy'

	input:
	set val(key), file(reads) from read_ch
	file hisat_index from hs2_indices.collect()
	file ss from splice_sites1.collect()
	
	output:
	file "${key}.summary.txt" into alignment_stats
	set val(key), file("${key}.bam") into hisat_bams
        
	script:
	index_base = hisat_index[0].toString() - ~/.\d.ht2l?/
        """
	export SM=`cut -d'_' -f2 <<< ${key}`
	export LB=`cut -d'_' -f1,2,3 <<< ${key}`
	export ID=`cut -d'_' -f2,3 <<< ${key}`
	export PU=`zcat < ${reads[0]} | head -n1 | awk 'BEGIN{FS=":"; OFS"."} {print \$3"_"\$4"_"\$10}'`
	export PL="ILLUMINA"	
	
	echo ${index_base}
	
	hisat2 -p 8 \
	--rg-id=\$ID \
	--rg SM:\$SM \
	--rg LB:\$LB \
	--rg PL:\$PL \
	--rg PU:\$PU \
	--known-splicesite-infile $ss \
	--no-mixed \
	--no-discordant \
	-x $index_base \
	--dta \
	--rna-strandness RF \
	-1 ${reads[0]} \
	-2 ${reads[1]} \
	--summary-file ${key}.summary.txt | samtools view -Sbh - > ${key}.bam
	"""
}

process Sort_Index_Bams {
	publishDir "BAMS/", mode:'copy'

	input:
	set val(key), file(bam) from hisat_bams

	output:
	set val(key), file("${key}.bam") into hisat_bams1
	file "${key}.bam.bai" into indexed

	script:
	def avail_mem = task.memory == null ? '' : "-m ${task.memory.toBytes() / task.cpus}"
	"""
	samtools sort \\
	$bam \\
	-@ ${task.cpus} $avail_mem \\
	-o ${key}.bam
	samtools index ${key}.bam
	"""
}
```

Hisat2 requires you to provide 'Read Group' information for each sample. It is good practice to learn how to identify patterns in the fastq sample names, and exploit them using regex (like in the code above) to save yourself the trouble of manually entering these fields. The concept of Read Group identifiers will come up again in Variant calling using GATK, so it is best to get comfortable with it now.

### Read Group Example
Take a sample from our analysis:
```bash 
hcc1395_normal_rep1_r1.fastq.gz 
hcc1395_normal_rep1_r2.fastq.gz

hcc1395_tumor_rep3_r1.fastq.gz
hcc1395_tumor_rep3_r2.fastq.gz
```

* SM = Sample. The name of the sample sequenced in this read group. We can think of this in terms of cell conditions. In our case, it is ```tumor``` or ```normal```. 

* ID = IDentifier. A unique identifier for the Read Group. The ID must be unique for each bam file, so we can use ```normal_rep1``` for example. 

* LB = DNA preparation library identifier. Not relevant for RNA-Seq. In GATK, MarkDuplicates will use this information to determine which samples were derived from the same library, but split over multiple lanes to achieve greater sequencing depth. See the image below for an example of samples split over lanes (L001, L002).
We will use the full sample name for this tutorial. 

![](https://github.com/BarryDigby/RNA_Seq_Tutorial/blob/master/images/LB_example.png)

 
* PU = Platform Unit. Unique identifier for the sequencer unit used to perform the sequencing. This can be retrieved from the fastq header, e.g: ```@HWUSI-EAS100R:6:73:941:1973#0/1``` 
HWUSI-EAS100R is the unique instrument name. Not needed for RNA-Seq, will need for BQSR in GATK. 

* PL = Platform used. Illumina.
