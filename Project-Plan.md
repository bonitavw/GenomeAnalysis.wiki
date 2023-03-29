## Project Aim
* What is the aim of your project? What question(s) do you want to answer with your research?


## Analysis
* What type of analysis will you perform in order to answer these questions? And in which order? Which software will you use? Are there any time bottlenecks? If so, can you identify any analyses that will require longer times?

![Workflow GenomeAnalysis_resize](https://user-images.githubusercontent.com/45999599/227721556-02106939-b927-4073-bc58-9151b8e6d91c.png)


## Timeline
* What is the time frame for your project? Can you define some time checkpoints for when you should have finished certain analyses? When do you need to have finished running all the software so you can start to analyze the data?
Running time is estimated based on the fact that it uses 1 core. 

| Analysis | Type | Software | Running Time | Deadline | 
|----------|----------|----------|----------|----------|
| Quality Control | Illumina | FastQC | ~ 10 min | 14/4 |
| | PacBio | Inside Canu |  | 14/4 |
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
* What types of data will you be handling? How much space do you need in order to store the data? (You might not know that in advance, but pay attention to this as you work and manage your available space!)
During this project, both RNAseq 


## Project organization
* How will you organize your data? 
```bash
genome_analysis/
│
├── analysis/
│ ├── preprocessing/
│ │ ├── RNA-seq/
│ │ │ ├── sample_1_trimmed.fastq.gz
│ │ │ ├── sample_2_trimmed.fastq.gz
│ │ │ └── ...
│ │ │
│ │ └── Tn-seq/
│ │ ├── sample_1_trimmed.fastq.gz
│ │ ├── sample_2_trimmed.fastq.gz
│ │ └── ...
│ │
│ ├── alignment/
│ │ ├── RNA-seq/
│ │ │ ├── sample_1.bam
│ │ │ ├── sample_2.bam
│ │ │ └── ...
│ │ │
│ │ └── Tn-seq/
│ │ ├── sample_1.bam
│ │ ├── sample_2.bam
│ │ └── ...
│ │
│ └── README.md
|
├── code/
│ ├── preprocessing/
│ ├── alignment/
│ ├── quantification/
│ ├── essential_genes/
│ ├── differential_expression/
│ ├── integration/
│ └── README.md
│
├── data/
│ ├── metadata/
│ │ └── sample_information.csv 
│ ├── raw_data/
│ │ ├── RNA-seq/
│ │ │ ├── sample_1.fastq.gz
│ │ │ ├── sample_2.fastq.gz
│ │ │ └── ...
│ │ │
│ │ └── Tn-seq/
│ │ ├── sample_1.fastq.gz
│ │ ├── sample_2.fastq.gz
│ │ └── ...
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
