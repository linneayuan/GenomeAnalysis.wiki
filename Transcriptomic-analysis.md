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
There is a clear improvement in the sequence quality after trimming. Before trimming, there were poor quality scores that were less than 20, but afterwards the scores are all above 26. So the trimmed reads are better quality and will be used in the analysis moving forward.

# Mapping 

# Differential expression analysis 
