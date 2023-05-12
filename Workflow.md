## General

```
#!/bin/bash -l
#SBATCH -A uppmax2023-2-8
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 2
#SBATCH -t 01:00:00
#SBATCH -J trimming
#SBATCH -o /domus/h1/bonitavw/GenomeAnalysis/logs/trimming.log
#SBATCH --mail-type=ALL
#SBATCH --mail-user vanwaardenburgbonita@gmail.com
```

Variables that are used:
```
ILLUM_DATA="/domus/h1/bonitavw/GenomeAnalysis/data/raw_data/genomics_data/Illumina"
TRIM_DATA="/domus/h1/bonitavw/GenomeAnalysis/data/trimmed_data/genomics_data/Illumina"
PACBIO_DATA="/domus/h1/bonitavw/GenomeAnalysis/data/raw_data/genomics_data/PacBio"
REFERENCE="/domus/h1/bonitavw/GenomeAnalysis/data/raw_data/GCF_009734005.1_ASM973400v2_genomic.fna.gz"
ANALYSIS_DIR="/domus/h1/bonitavw/GenomeAnalysis/analysis"
```

Modules:
```
module load bioinfo-tools
module load FastQC
module load trimmomatic/0.39
module load spades
module load quast
module load MUMmer/3.23
module load prokka
module load bwa
module load samtools
module load htseq
module load R/4.1.1
module load R_packages/4.1.1 
```

## 1. Preprocessing

### FastQC
**Quality Control**

To check the quality of the data, the program 'fastqc' is used both before and after trimming. It uses the basic settings, only adding the '-o' to specify in which directory the output file will be created. Once the program is finished, it creates an HTML file for each fastq file, displaying the quality of the reads. 

```
fastqc -o ${ANALYSIS_DIR}/01_preprocessing/ ${ILLUM_DATA}/*
```

### Trimmomatic
**Trimming**

```
trimmomatic PE -threads 2 ${ILLUM_DATA}/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz ${ILLUM_DATA}/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz \
              ${TRIM_DATA}/E745-1.L500_SZAXPI015146-56_1P_clean.fq.gz ${TRIM_DATA}/E745-1.L500_SZAXPI015146-56_1U_clean.fq.gz \
             ${TRIM_DATA}/E745-1.L500_SZAXPI015146-56_2P_clean.fq.gz ${TRIM_DATA}/E745-1.L500_SZAXPI015146-56_2U_clean.fq.gz \
           ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.39/rackham/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:30

```

### FastQC
**Quality Control**

After trimming, the quality control step is repeated to check if the quality has improved. 

```
fastqc -o ${ANALYSIS_DIR}/01_preprocessing/ ${TRIM_DATA}/*
```


## 2. Genome Assembly

### SPAdes
**Illumina data**

As the sequenced genome of E. faecium E745 is a clinical isolate, the flag '--isolate' is used to improve the running time and quality of the assembly. 

```
spades.py --pe1-1 ${TRIM_DATA}/E745-1.L500_SZAXPI015146-56_1P_clean.fq.gz --pe1-2 ${TRIM_DATA}/E745-1.L500_SZAXPI015146-56_2P_clean.fq.gz \
    --isolate -o ${ANALYSIS_DIR}/02_genome_assembly/spades_output
```

### Canu
**PacBio data**

```
canu -p pacbio -d ${ANALYSIS_DIR}/02_genome_assembly/canu_output/ genomeSize=2.8m useGrid=true gridOptions="-A uppmax2023-2-8 -t 05:00:00" -pacbio-raw ${PACBIO_DATA}/*.subreads.fastq.gz &>> mylogcanu
```

## 3. Genome Evaluation
### Quast

Quast can run both with and without a reference genome, but in this case, I chose to work with a reference. As a reference, I used the genome of Enterococcus faecium found on NCBI. I downloaded the genome in fasta format (link: https://www.ncbi.nlm.nih.gov/genome/?term=Enterococcus%20faecium[Organism]&cmd=DetailsSearch).  The tool was run on both the contig.fasta files from Canu and Spades, produced in the previous step. 

Canu input file:
```
quast.py ${ANALYSIS_DIR}/02_genome_assembly/canu_output/pacbio.contigs.fasta -r ${REFERENCE} -o ${ANALYSIS_DIR}/03_assembly_evaluation/quast_output_canu/
```

Spades input file:
```
quast.py ${ANALYSIS_DIR}/02_genome_assembly/spades_output/contigs.fasta -r ${REFERENCE} -o ${ANALYSIS_DIR}/03_assembly_evaluation/quast_output_spades/
```

### MUMmerplot
```
mummer -mum -b ${REFERENCE} ${ANALYSIS_DIR}/02_genome_assembly/canu_output/pacbio.contigs.fasta > ${ANALYSIS_DIR}/03_assembly_evaluation/mummerplot/output_canu.mum
mummerplot -Q ${ANALYSIS_DIR}/02_genome_assembly/canu_output/pacbio.contigs.fasta -t png -p ${ANALYSIS_DIR}/03_assembly_evaluation/mummerplot/mummerplot_output_canu \
${ANALYSIS_DIR}/03_assembly_evaluation/mummerplot/output_canu.mum

```

### Comparison

When looking at the output of Quast, and comparing both reports, I can note that the Canu assembly is better than the Spades assembly for the following reasons:
-   Genome fraction: The Canu assembly has a higher genome fraction (84.942%) compared to the Spades assembly (81.566%).
-    Largest alignment: The largest alignment in the Canu assembly (137,654) is significantly larger than the largest alignment in the Spades assembly (78,437). 
-    NGA50 and LGA50: The Canu assembly has a higher NGA50 (29,113) and a lower LGA50 (27) compared to the Spades assembly (NGA50: 23,387, LGA50: 36). This means that the Canu assembly has longer, more contiguous sequences that cover the same fraction of the reference genome.


## 4. Genome Annotation
### Prokka
```
prokka ${ANALYSIS_DIR}/02_genome_assembly/canu_output/pacbio.contigs.fasta --outdir ${ANALYSIS_DIR}/04_genome_annotation/
```

## 5. Alignment
### BWA

```
DIR="Serum"
FILE="ERR1797969"

PASS1="/proj/genomeanalysis2023/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_${DIR}/trim_paired_${FILE}_pass_1.fastq.gz"
PASS2="/proj/genomeanalysis2023/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_${DIR}/trim_paired_${FILE}_pass_2.fastq.gz"

bwa mem ${ANALYSIS_DIR}/02_genome_assembly/canu_output/pacbio.contigs.fasta ${PASS1} ${PASS2} | samtools view -b | samtools sort \
-o ${ANALYSIS_DIR}/05_alignment/${DIR}/trim_paired_${FILE}_aligned.bam
samtools index ${ANALYSIS_DIR}/05_alignment/${DIR}/trim_paired_${FILE}_aligned.bam
```


## 6. Comparative Genomics
### HTSeq

The tool HTSeq is used to count the number of reads that map on the genomic features. It requires the BAM alignment files to be sorted and the features file (.gff) stripped from nucleotide sequences. The features file contains information about genomic features, such as gene locations and annotations. It can be downloaded from NCBI, but in this case the .gff file was produced during annotation. 

```
DIR="BH"
FILE="ERR1797974"

BAM_FILE="/domus/h1/bonitavw/GenomeAnalysis/analysis/05_alignment/${DIR}/trim_paired_${FILE}_aligned.bam"
GFF_FILE="/domus/h1/bonitavw/GenomeAnalysis/analysis/04_genome_annotation/GFF_file.gff"
COUNT_FILE="/domus/h1/bonitavw/GenomeAnalysis/analysis/06_comparative_genomics/htseq_counts_${DIR}_${FILE}.txt"

htseq-count --format=bam --i=locus_tag --type=CDS ${BAM_FILE} ${GFF_FILE} > ${COUNT_FILE}
```

### DESeq2
The sbatch script:
```
Rscript -e 'library("DESeq2"); sink("/domus/h1/bonitavw/GenomeAnalysis/analysis/06_comparative_genomics/topGenes.txt"); source("R_DESeq2_analysis.R")'
```

The R script:
```
#!/usr/bin/env Rscript

library("DESeq2")
library("apeglm")
library(ggplot2)
library(pheatmap)
```

```
directory <- "/domus/h1/bonitavw/GenomeAnalysis/analysis/06_comparative_genomics/htseq_counts/"

serum_files <- grep("Serum", list.files(directory), value=TRUE)
BH_files <- grep("BH", list.files(directory), value=TRUE)

serum_samples <- sub("_Serum.txt", "", serum_files)
BH_samples <- sub("_BH.txt", "", BH_files)

serum_conditions <- rep("Serum", length(serum_samples))
BH_conditions <- rep("BH", length(BH_samples))

sampleTable <- DataFrame(sampleName = c(BH_samples, serum_samples),
                         fileName = c(BH_files, serum_files),
                         condition = factor(c(BH_conditions, serum_conditions)))

ddsHTSeq <- DESeqDataSetFromHTSeqCount(sampleTable = sampleTable, directory = directory, design = ~condition)
dds <- DESeq(ddsHTSeq)
```

```
res <- results(dds)
resFilt <- res[which(res$padj < 0.05 & abs(res$log2FoldChange) > 1),]

topGenes <- head(resFilt[order(resFilt$padj),], n=20)
write.table(topGenes, file = "/domus/h1/bonitavw/GenomeAnalysis/analysis/06_comparative_genomics/topGenes.txt", sep = "\t", quote = FALSE)
```
The top 5 genes are:
| gene           | baseMean         | log2FoldChange    | lfcSE              | stat              | pvalue | padj |
|----------------|------------------|-------------------|--------------------|-------------------|--------|------|
| EJCDLKNP_00047 | 6620.53028080524 | 2.328629700876    | 0.0594933368350068 | 39.1410168727635  | 0      | 0    |
| EJCDLKNP_00099 | 7656.56822325175 | 3.83753295267185  | 0.0616138805548659 | 62.2835782799722  | 0      | 0    |
| EJCDLKNP_00122 | 122502.597806576 | 3.0887344250216   | 0.0548943078150024 | 56.2669345504974  | 0      | 0    |
| EJCDLKNP_00127 | 56983.1337153985 | -2.80404516667345 | 0.0590787467629699 | -47.4628410437271 | 0      | 0    |
| EJCDLKNP_00143 | 4863.43424612287 | 2.59243847446843  | 0.0661380187386431 | 39.1974014932764  | 0      | 0    |


```
## make the MA plot
pdf("/domus/h1/bonitavw/GenomeAnalysis/analysis/06_comparative_genomics/MAplot.pdf")
res <- lfcShrink(dds, coef="condition_Serum_vs_BH", type="apeglm")
plotMA(res, main="MA Plot", ylim=c(-2,2))
dev.off()
```

![MAplot](https://github.com/bonitavw/GenomeAnalysis/blob/main/analysis/06_comparative_genomics/MAplot.pdf)


```
## make the histogram
pdf("/domus/h1/bonitavw/GenomeAnalysis/analysis/06_comparative_genomics/histogram.pdf")
hist(res$pvalue[res$baseMean > 1], breaks = 0:20/20,
     col = "grey50", border = "white")
dev.off()
```
![histogram](https://github.com/bonitavw/GenomeAnalysis/blob/main/analysis/06_comparative_genomics/histogram.pdf)


```
## make the heatmap
pdf("/domus/h1/bonitavw/GenomeAnalysis/analysis/06_comparative_genomics/heatmap.pdf")

topVarGenes <- head(order(rowVars(assay(rlog(dds))), decreasing = TRUE), 20)
mat <- assay(rlog(dds))[ topVarGenes, ]
mat <- mat - rowMeans(mat)
anno <- as.data.frame(colData(rlog(dds))[, c("condition","sizeFactor")])

pheatmap(mat, annotation_col = anno)

dev.off()
```

![heatmap](https://github.com/bonitavw/GenomeAnalysis/blob/main/analysis/06_comparative_genomics/heatmap.pdf)