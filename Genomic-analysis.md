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
Two different softwares were used for the assembly evaluation: Mummerplot and Quast. Mummerplot is a plotting tool for the MUMmer package. MUMmer (is an aligner which, according to its manual, uses a suffix tree algorithm which makes it useful for efficiently aligning larger files. This means that a reference is needed. It identifies the Maximum Unique Matches between the two input sequences. Quast (QUality ASsessment Tool) is a tool that evaluates assemblies. The documentation says that this is done by calculating several metrics, and it can be used both with and without a reference. 

## Method
[This script](https://github.com/linneayuan/GenomeAnalysis/blob/main/code/mummer_script.sh) was used to run MUMmer, and then [this script](https://github.com/linneayuan/GenomeAnalysis/blob/main/code/mummerplot_plot.sh) was used to run Mummerplot. [This script](https://github.com/linneayuan/GenomeAnalysis/blob/main/code/quast_script.sh) was then used to run Quast.

For both methods, the paper’s finished assembly was used as reference. 

## Results
The results from Mummerplot are shown in the dotplot below: 
<p align="center">
<img src="https://raw.githubusercontent.com/linneayuan/GenomeAnalysis/main/code/results/mummer_results/mummer2.png" width="600"/>
</p>

The results from Quast can be found in [this report](https://github.com/linneayuan/GenomeAnalysis/blob/main/code/results/quast_results/results_2021_04_15_12_03_44/report.txt), and two of the generated plots are shown below: 
<p align="center">
<img src="https://i.imgur.com/XRznX6s.png" width="600"/>
<img src="https://i.imgur.com/C4hbjPW.png" width="600"/>
</p>

## Discussion
The Mummer plot showed that the assembly and the reference are both very similar since there is a straight line going right through. This also means that the assembly and reference both started in the same place since there isn’t a break in the line. This could have been different since the genome is circular. 

The Quast results also show that the assembly and the reference are very similar. The cumulative length plot shows that the assembly and contig 1 and the match, which also further strengthens the result from MUMmer. The GC content is also very similar, and there were no misalignments. 

This means that the assembly was acceptable and further analyses can be made. 


# Annotation
The annotation was done with Prokka, which is an annotation tool for prokaryotic genomes.

## Method 
[This script](https://github.com/linneayuan/GenomeAnalysis/blob/main/code/prokka_script.sh) was used to run Prokka. The output included a gff file that was viewed in IGV (interactive genomics viewer). 

## Results
The txt file output from the annotation showed the following results: 

| Prokka results |
| --- |
| contigs: 1 |
| bases: 2574017 | 
| CDS: 2579 | 
| CRISPR: 1 | 
| rRNA: 6 | 
| tRNA: 48 | 
| tmRNA: 1 | 

This picture shows a snapshot of what was seen in IGV of the gff file. 
<p align="center">
<img src="https://i.imgur.com/i9aJHEX.png" width="1000" />
</p>

## Discussion 
In order to decide if the annotation was acceptable it was compared to the annotation results from the paper. The paper mentioned a _nif_ cluster that was found in the completed genome as opposed to the existing draft genome. A part of this cluster is shown in the IGV view above which is a good sign that the assemblies and annotations are similar. The comparison of the numerical outputs were also similar:

| Prokka results | Paper's results |
| --- | --- |
| CDS: 2579 | CDS: 2541 |
| CRISPR: 1 | CRISPR: 1 |
| rRNA: 6 | rRNA: 6 |
| tRNA: 48 | tRNA: 48 |
| tmRNA: 1 | tmRNA: 1 |


This means that the gff file can be further used in the transcriptomic analysis in the mapping process. 

# Synteny comparison 
A synteny comparison was made where the assembled genome was compared to a closely related genome of the strain ML-04. Synteny is the conservation of the order of genomic blocks between related species, which results from having a common ancestor. 

## Method
The synteny comparison was done locally in the browser-based aligner Blastn. 

## Results
The alignment had a sequence identity 92.95%. The following dot plot was generated. 
<p alignment="center">
<img src="https://i.imgur.com/fjEXZOz.png" width="600" />
</p>

## Discussion 
The alignment's high percentage identity and dot plot both indicate that the sequences are similar and that there is synteny between the two strains. There are however also some indels shown in the dot plot and an inversion. The prominent indel could be the _nif_ cluster that was found in the assembly, but not in ML-04. 
