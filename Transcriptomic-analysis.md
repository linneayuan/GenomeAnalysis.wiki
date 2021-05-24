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

# Mapping 

# Differential expression analysis 
