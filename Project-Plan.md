## Aim 
The aim of this project is to reproduce the study from the paper “Multi-omics reveal the lifestyle of the acidophilic, mineral-oxidizing model species _Leptospirillum ferriphilum_” to assemble a complete genome of _L.ferriphilum_ and characterize different strategic adaptations of the lifestyle of the bacteria to survive its environment. This is useful for further understanding of the bacteria and how it can be used in industrial processes such as biomining.  

## Method
The main analysis that will be performed in this project are: 
De novo assembly of sequences obtained by PacBio long read sequencing. 
Transcriptomics analysis and differential expression analysis of _L.ferriphilum_ grown in two different environments. 

Below is a list of the software that will be used for the different analyses and the estimated times. There are some time bottlenecks with the DNA assembly, alignment and differential expression analysis. 

* Reads quality control: Inside Canu, ~ 15 min per file 
* DNA Assembly:  Canu, ~ 11,5 h
* Assembly evaluation: MUMmerplot and Quast, < 15 min
* Synteny comparison: BLASTn, <10min 
* RNA preprocessing (trimming and quality check): Trimmomatic, < 5 min & FastQC
* Aligner (Mapping): BWA, ~ 5 h 
* Annotation: Prokka
* Differential expression analysis: Htseq, ~ 8 h, Deseq2

The following diagram describes the workflow for the different analyses and the file formats. 

<p align="center">
<img scr="https://imgur.com/DAIYgbk"><img src="https://i.imgur.com/DAIYgbk.png" width="600"/>
</p>

## Data
Pacbio long reads from DNA sequencing will be handled as well as Illumina RNA sequencing reads, both obtained from bacterial samples. The PacBio sequencing data is 10,571 MB large and the Illumina RNA sequencing data is 22,601 MB large. 

### Data handling
In order to keep good organization over the course of the project, a few measures will be taken. The data will be stored so that it is interpretable by external parties and also so that it can be handled effectively. This will be done by, for instance, giving informative names, maintaining consistency, avoiding the use of spaces etc. The metadata will be stored in Excel sheets in a format that can be read by computers and that is understandable to external parties.  

The working directory will be organized with the following things in mind: Data and code files will be kept separately, the files will be given unique and informative names and large files will be compressed to save storage. Below is a diagram of the structure of the main directories. 
<p align="center">
<img src="https://i.imgur.com/0b557f5.png" width="500" />
</p>

## Time plan 
The time span for this project is from the 26/3 to 19/5. This is about 7 weeks. The following deadlines are set for specific steps in this project: 

15/4: Genome assembly and genome annotation, assembly evaluation 

25/4: Synteny comparison

28/4: RNA reads pre-processing and quality control
 
4/5: RNA mapping 

11/5: Differential expression

24/5: Github wiki and presentation slides


