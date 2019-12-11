# FastQC

Run fastqc on all fastq samples in the directory:
```bash
for f in *fastq.gz*; do fastqc -t 8 $f -o ../QC/raw/ ; done
```
Use MultiQC to concatenate the results. In reality you will be working with anywhere from 60 to several hundred FASTQ files. MultiQC offers a way to concatenate the results of FastQC .html files. MultiQC can recognise several other tools diagnostic reports and concatenate them into a single .html file (see here for more information: https://multiqc.info/). 

Simply cd into the directory containing the .html files and run 
```bash 
~/.local/bin/multiqc .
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
