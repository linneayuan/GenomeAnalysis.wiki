# Overview
<p align="center">
<img src="https://i.imgur.com/V6M905H.png" width="600" />
</p>

# Genome assembly & quality control
According to the Canu documentation, Canu is a whole-genome shotgun de novo assembler that specializes in long-read technologies such as Pac-bio or Oxford Nanopore sequencing. Canu also includes pre-processing as it performs 3 different steps: correction, trimming, and assembly. The correction phase improves the accuracy of the bases in the reads, the trimming phase trims the reads and removes adapters, and then the assembly is made.

## Method
Canu was run using this [script](https://github.com/linneayuan/GenomeAnalysis/blob/main/code/assembly_script.sh). 

With the flags specifying: <br>
-p the prefix for the output files <br>
-d the output directory <br>
-pacbio the technology used for the input reads <br>

As well as the parameter genomeSize specifying the approximate genome size. 

The output contains a report file which shows a log of most of the analysis, including an analysis summary. The output also includes the assembled reads as a fasta file. 

## Results
The result of the assembly was one contig with a total length of 2574017 bp. 

## Discussion
It’s hard to draw any conclusions about the assembly before doing a quality check. However, the assembly has roughly the same length as the papers contig 1 which had a length of 2,569,357 bp. In the paper, they also got a second contig, but they seemed unsure about its origin and excluded it. Therefore, I decided to move on with the next analysis. 

# Assembly evaluation

# Annotation

# Synteny comparison 