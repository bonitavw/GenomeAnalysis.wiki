## Project Aim
* What is the aim of your project? What question(s) do you want to answer with your research?


## Analysis
* What type of analysis will you perform in order to answer these questions? And in which order? Which software will you use? Are there any time bottlenecks? If so, can you identify any analyses that will require longer times?

![Workflow GenomeAnalysis_resize](https://user-images.githubusercontent.com/45999599/227721556-02106939-b927-4073-bc58-9151b8e6d91c.png)


## Timeline
* What is the time frame for your project? Can you define some time checkpoints for when you should have finished certain analyses? When do you need to have finished running all the software so you can start to analyze the data?
Running time is estimated based on the fact that it uses 1 core. 

| Analysis | Software | Running Time | Deadline | 
|----------|----------|----------|----------|
| Quality Control | FastQC | ~ 10 min | 13/4 |
| Pre-processing reads | Trimmomatic | ~ 50 min per file | 13/4 |  
| Genome Assembly | Spades | ~ 2 hours | 13/4 | 
|  | Canu| ~ 4.5 hours| 13/4 | 
| Assembly Evaluation | Quast | < 15 min|13/4 | 
|  | MUMmerplot | < 5 min  |13/4 | 
|  | BCFtools | ~ 90 min | 13/4| 
| Genome Annotation | Prokka | < 5 min | 13/4 | 
| Alignment | BWA (paired-end reads) | ~ 30 min  | 19/4 |
| | BWA (single reads) | < 15 min  | 19/4 |
| Comparative Genomics | Htseq (paired-end reads) | ~ 2-7 hours  |  10/5 | 
| | Htseq (single reads) | < 10 min|  10/5 | 
| | Deseq2 | Variable |  10/5 | 


## Data
* What types of data will you be handling? How much space do you need in order to store the data? (You might not know that in advance, but pay attention to this as you work and manage your available space!)


## Project organization
* How will you organize your data? 
