## Project Aim

The project is based on the paper 'RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum' published by Xinglin Zhang et al. The aim of the project is to 

The main analyses that are included in this study are:
* Genome assembly on E. faecium
* Differential gene expression of E. faecium on human serum against rich medium using RNA-Seq data.
* Identification of genes that contribute to survival and growth in human serum using Tn-Seq data.

## Analysis

![Workflow GenomeAnalysis_resize](https://user-images.githubusercontent.com/45999599/227721556-02106939-b927-4073-bc58-9151b8e6d91c.png)


## Timeline

During this project, there are two main checkpoints that need to be considered. The first checkpoint is on the 14th of April, for which the genome assembly and genome annotation need to be finished. The second checkpoint on the 2nd of May requires the comparative genomics to be finished. According to these deadlines, the timeline (see below) has been created. The running time is estimated based on the fact that it uses 1 core. 

| Analysis | Type | Software | Running Time | Deadline | 
|----------|----------|----------|----------|----------|
| Quality Control | Illumina | FastQC | ~ 10 min | 14/4 |
| | PacBio | Inside Canu | - | 14/4 |
| Pre-processing reads | Illumina | Trimmomatic | ~ 50 min per file |14/4 |  
| Genome Assembly | Illumina | Spades | ~ 2 hours | 14/4 | 
|  | PacBio | Canu | ~ 4.5 hours|14/4 | 
| Assembly Evaluation | Fasta | Quast | < 15 min|14/4 | 
|  | Fasta | MUMmerplot | < 5 min  |14/4 | 
|  | Fasta | BCFtools | ~ 90 min | 14/4| 
| Genome Annotation | Bacteria | Prokka | < 5 min | 14/4 | 
| Alignment | DNA & bacterial RNA | BWA (paired-end reads) | ~ 30 min  | 2/5 |
|  | DNA & bacterial RNA | BWA (single reads) | < 15 min  | 2/5 |
| Comparative Genomics | Count features | Htseq (paired-end reads) | ~ 2-7 hours  |  2/5 | 
| | Count features | Htseq (single reads) | < 10 min|  2/5 | 
| | Comparison | Deseq2 | Variable |  2/5 | 


## Data
_What types of data will you be handling? How much space do you need in order to store the data? (You might not know that in advance, but pay attention to this as you work and manage your available space!)_
During this project, both RNAseq 


## Project organization

The organization of the working directory of this project is shown below. The analysis, code, results, and data are each in a separate folder, with all folders having their own README file containing information about that specific directory. The data is not stored in the working directory, as there is not enough storage available, therefore, symbolic links (indicated by '->') are used. 

```bash
genome_analysis/
│
├── analysis/
│ ├── 01_preprocessing/
│ ├── 02_genome_assembly/
│ ├── 03_assembly_evaluation/
│ ├── 04_genome_annotation/
│ ├── 05_alignment/
│ ├── 06_comparative_genomics/
│ └── README.md
|
├── code/
│ ├── 01_preprocessing/
│ ├── 02_genome_assembly/
│ ├── ...
│ └── README.md
│
├── data/
│ ├── metadata/
│ │ └── sample_information.csv 
│ ├── raw_data/
│ │ ├── genomics_data/
│ │ │ ├── Illumina/
│ │ │ | ├── E745-1.L500_SZAXPI015146-56_1_clean.fq.gz ->
│ │ │ | └── E745-1.L500_SZAXPI015146-56_2_clean.fq.gz ->
│ │ │ ├── Nanopore/
│ │ │ | └── E745_all.fasta.gz ->
│ │ │ └── PacBio/
│ │ │   ├── m131023_233432_42174_c100519312550000001823081209281335_s1_X0.1.subreads.fastq.gz ->
│ │ │   ├── m131023_233432_42174_c100519312550000001823081209281335_s1_X0.2.subreads.fastq.gz ->
│ │ │   └── ...
│ │ │
│ │ └── transcriptomics_data/
| |     ├── RNA-Seq_BH/
| |     ├── RNA-Seq_Serum/
| |       ├── untrimmed/
| |       └── ...
| |     └── ...
│ │ 
│ ├── trimmed_data/
│ └── README.md
│
├── logs/
│ └── README.md
│
├── results/
│ ├── figures/
│ ├── reports/
│ ├── tables/
│ └── README.md
│
├── scratch/
│ └── README.md
|
└── README.md
```
