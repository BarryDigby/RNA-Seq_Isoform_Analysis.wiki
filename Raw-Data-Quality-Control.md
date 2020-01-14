# FastQC
Run fastqc on all fastq samples in the directory, and then use MultiQC to concatenate the results into a .html file. MultiQC can recognise several other tools diagnostic reports (see here for more information: https://multiqc.info/). 

The script to run FastQC and MultiQC on the raw reads is available in the **<> code** section of this repository as ```Raw_read_QC.nf```. 

```nextflow
#!/usr/bin/env nextflow

params.reads = "/data/MA5112/Practicals/RNA-Seq/Stringtie_Practical/Data/*{1,2}.fastq.gz"
Channel
        .fromFilePairs( params.reads )
        .set { read_files_fastqc }

process fastqc {
        publishDir "fastqc/Pre-Trim/", mode: 'copy'

        input:
        set val(name), file(reads) from read_files_fastqc

        output:
        file "*_fastqc.{zip,html}" into fastqc_results

        script:
        """
        fastqc -q $reads
        """
}

process multiqc {
        publishDir "fastqc/Pre-Trim/", mode: 'copy'

        input:
        file ('*') from fastqc_results.collect().ifEmpty([])

        output:
        file "multiqc_report.html" into multiqc_report
        file "multiqc_data"

        script:
        """
        multiqc .
        """
}
```

### Inspect output 
For RNA-Seq experiments, the main statistics you should worry about are:
* Adapter Contamination
* Sequence length distribution
* Per Sequence Quality Scores

### Adapter Contamination
![](https://github.com/BarryDigby/RNA_Seq_Tutorial/blob/master/images/fastqc_adapter_content_plot.png)

There is a small amount of adapter contamination in each sample that we must trim before aligning reads. 

### Sequence Length Distribution
Uniform sequence distribution length is typical from an Illumina sequencing run. Widely varying sequence length distributions indicate that the reads have been trimmed in some manner, and you are not working with 'Raw data'.
**N.B**: For miRNA sequencing, the aim is to have the sequence length distribution peak at ~22nt. 

### Per Sequence Quality Scores
![](https://github.com/BarryDigby/RNA_Seq_Tutorial/blob/master/images/fastqc_per_sequence_quality_scores_plot.png)

### Overview
![](https://github.com/BarryDigby/RNA_Seq_Tutorial/blob/master/images/fastqc-status-check-heatmap.png)
