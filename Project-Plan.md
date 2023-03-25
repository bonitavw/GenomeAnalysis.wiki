## Project Aim
* What is the aim of your project? What question(s) do you want to answer with your research?


## Analysis
* What type of analysis will you perform in order to answer these questions? And in which order? Which software will you use? Are there any time bottlenecks? If so, can you identify any analyses that will require longer times?

![Workflow GenomeAnalysis_resize](https://user-images.githubusercontent.com/45999599/227721556-02106939-b927-4073-bc58-9151b8e6d91c.png)


## Timeline
* What is the time frame for your project? Can you define some time checkpoints for when you should have finished certain analyses? When do you need to have finished running all the software so you can start to analyze the data?

| Analysis | Software | Running Time | Deadline | 
|----------|----------|----------|----------|
| Quality Control | FastQC | ~ 10 min |  |
| Pre-processing reads | Trimmomatic | ~ 50 min per file (1 core) |  |  
| Genome Assembly | Spades | ~ 2 hours (1  core) | 13/4 | 
|  | Canu| ~ 4.5 hours (1  core) | 13/4 | 
| Assembly Evaluation | Quast | < 15 min (1  core) | | 
|  | MUMmerplot | < 5 min (1  core) | | 
|  | BCFtools | ~ 90 min (1  core) | | 
| Genome Annotation | Prokka | < 5 min | 13/4 | 
| Alignment | BWA | ~ 30 min (1 core) |  |
| Quality Control | FastQC | ~ 10 min |  |
| Comparative Genomics | | | 19/4 | 
| RNA Mapping | | | 10/5 | 


## Data
* What types of data will you be handling? How much space do you need in order to store the data? (You might not know that in advance, but pay attention to this as you work and manage your available space!)


## Project organization
* How will you organize your data? 
