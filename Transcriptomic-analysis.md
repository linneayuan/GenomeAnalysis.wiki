# Overview 
<p align="center">
<img src="https://i.imgur.com/dzMiPCF.png" width="600" />
</p> 

# Pre-processing
Since the RNA raw data was obtained from paired-end Illumina sequencing they had to be trimmed so the adapters that were used that aren’t actually a part of the genome can be removed. This was done with Trimmomatic. 

## Method 
Trimmomatic was run in the terminal with [this script](https://github.com/linneayuan/GenomeAnalysis/blob/main/code/trimmomatic_script.sh). This was only done on one sample since trimmed reads were already available and this was done mainly to get an understanding of how to run the software and for the purpose of quality control which was the next step. 

## Results
The output was 4 different files per sample: <br/>
* 1 trimmed paired forward read <br/>
* 1 trimmed unpaired forward read <br/>
* 1 trimmed paired reverse read <br/>
* 1 trimmed unpaired reverse read <br/>

## Discussion 
The results of the trimming were determined in the quality control described in the next section.

# Quality control 
The qualities of the RNA reads were assessed before and after trimming. This was done using FastQC which is a software that does quality control checks on data from high throughput sequencing methods.

## Method 
Fast QC before the trimming was run with [this script](https://github.com/linneayuan/GenomeAnalysis/blob/main/code/qc_rna_script.sh), and after the trimming, it was run with [this script](https://github.com/linneayuan/GenomeAnalysis/blob/main/code/qc_rna_trimmed.sh). The input files before trimming were the RNA raw reads. After trimming the input files were the output files from the previous step with Trimmomatic.

## Results
The results were html files for each of the different input files with multiple figures and tables of information about the reads. The following images show the per base sequence quality of the reads.

Before trimming: 
<p align="center">
<img src="https://i.imgur.com/x2CQrXs.png" width="800"/>
</p>

After trimming: 
<p align="center">
<img src="https://i.imgur.com/Fn1ZWCb.png" width="800"/>
</p>

## Discussion 
There is a clear improvement in the sequence quality after trimming. Before trimming, there were poor quality scores that were less than 20, but afterward the scores are all above 26. So the trimmed reads are better quality and will be used in the analysis moving forward.

# Mapping 
The mapping was done with BWA (Burrows-Wheeler Alignment Tool). According to the BWA manual, it maps low-divergent sequences against a reference. It is a package that contains multiple algorithms. The algorithm used in this case was BWA-MEM which has a good performance on Illumina reads. 

## Method
[This script](https://github.com/linneayuan/GenomeAnalysis/blob/main/code/bwa_script.sh) was used to run BWA. The script sets up an index and then iterates through a text file containing the prefixes of the different sample names. The input files are the trimmed paired reads of each sample. The BWA command was piped with samtools sort, which returns an ordered bam file and avoids an intermediate step of creating a large sam file which saves space.

## Results
The resulting files were sorted bam files for each read. 

## Discussion
These bam files were then used for read counting and differential expression analysis. 

# Differential expression analysis
The differential expression analysis was done with two softwares: Htseq and Deseq2. Htseq is a python package that was used for counting reads and Deseq2 is a package that is included in the R library and was used to analyze the results from Htseq and visualize the output in an MA-plot. 

## Method
Htseq was run on the command line using the following script. The input files were the sorted bam files obtained from the previous step (Mapping) as well as the gff file obtained from the annotation of the genomic analysis. The prefix text file was iterated through here as well in order to loop through the sorted bam files. Then an index file was created and the reads were counted.

The flags used specified: <br/>
f - the format of the input data, in this case, bam. <br/>
r - how the paired-end data is sorted, in this case by position. <br/>
t - the feature time, which was CDS in this case. <br/>
i - the feature ID that will be used to identify the counts in the output table. <br/>
s - if the data is strand-specific or not, in this case, it was reversed. <br/>

The output read counts were then stored in a txt file. 

Deseq2 was then run locally using Rstudio with this R script. The files to read were specified in a vector, and the conditions were stored in another vector. The conditions, in this case, were either batch or continuous cultures, and this was found in the meta-data from the paper. The Deseq data was then generated using the command DESeqDataSetFromHTSeqCount. The data was then used to generate a MA-plot. The MA plot shows the logFC value on the y-axis and the mean of normalized counts on the x-axis. Each point is a gene that is color-coded to show the statistically significant values in blue, and the non-significant values in grey.

A report was also generated which showed the specific genes and their logFC (log fold change) value. The positive logFC values are the genes that have a higher expression in the continuous cultures and the negative values are the genes that have a higher expression in the batch cultures. 

The 7 genes that had the highest positive and lowest negative values were then selected using grep from the gff file. All the genes that weren’t hypothetical proteins were then also removed with grep. This finally showed the genes that had the highest logFC values for both conditions and what the functions of the genes were.

## Results
The resulting MA-plot, as well as the table of the genes and their logFC values, is shown below. 
<p align="center">
<img src="https://i.imgur.com/5PTEjPl.png" width="600" />

| Gene (continuous) | logFC |
| --- | --- |
| Sulfite reductase [ferredoxin] | 5.250 |
| Adenylylsulfate reductase subunit beta | 4.540 |
| Adenylylsulfate reductase subunit alpha | 4.490 |

| Gene (batch) | logFC |
| --- | --- |
| Cation efflux system protein CusA | -4.870 |
| Cation efflux system protein CusA | -4.500 |
| Cation efflux system protein CusB | -5.030 |

</p>




