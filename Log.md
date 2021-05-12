### 9/4 

Made directories 

Set up soft links to raw data 

Ran assembly through Canu: runtime 03:53:25


### 14/4 

Consensus from assembly:  contigs:	   2 sequences, total length 2630333 bp (including 0 repeats of total length 0 bp).

MUMmer runs with assembly using a given reference (gives a graphical output): Output can be found in github, the assembly was good!  

QUAST run with assembly (gives textual output): 

Issues with github commit, accidentally removed all results when trying to push them and realizing they were too big. 

Running assembly again. 

To do: 
* Put assembly results in result folder 
* Re-run MUMer and run quast on new assembly 
* Annotate 

### 15/4 

Second assembly done: 1 sequences, total length 2574017 bp

Redid mummer run

Ran Quast

Ran Prokka for annotation, summary: 

contigs: 1

bases: 2574017

CDS: 2579 (paper 3: 2,541)

CRISPR: 1

rRNA: 6

tRNA: 48

tmRNA: 1


### 25/4 

BLASTn alignment of assembly and closely related strain ML-04

FastQC of RNA reads before trimming 

Trimmomatic on RNA raw data 


To do: 
* More detailed representation of directories and data files in the project plan 
* Start writing report on GitHub 
* Mapping

### 27/4 
Trimmomatic on RNA raw reads 

### 28/4
Trimmomatic on RNA raw reads 
Apparently only a few of the raw files needed to be trimmed to see how it works
Started bwa alignment and samtools on the trimmed reads that we were given with the raw data 

### 29/4
Trying to run BWA again after it failed 

### 3/5  
Bwa failed last time, not enough space on my computer. Retried it using SNICTMP this time. 

### 4/5

Bwa failed again, trying to run again. Disk quota exceeded again. 
Trying new script, seems to be working. 
Wrote script for htseq

To do: 
* Run fastq again
* Run htseq 
* Run deseq

Retried BWA again, successful 

Ca 5h 

### 6/5 

Ran Htseq count, failed 

### 7/5 

Ran htseq again, failed

Ca 7h 

### 11/5 

Last htseq job ended, checked output and realized there were errors, rerunning again. 

To do: 
* Run fastq again
* Run deseq (MA-plot) 

### 12/5 
htseq successful. 

Ran fastqc on trimmed reads, successful. 

Deseq2 ran, plotted MA plot
