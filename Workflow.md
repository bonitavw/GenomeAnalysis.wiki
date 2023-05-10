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
```

## 1. Preprocessing

### Quality Control
**Tool: FastQC**

To check the quality of the data, the program 'fastqc' is used both before and after trimming. It uses the basic settings, only adding the '-o' to specify in which directory the output file will be created. Once the program is finished, it creates an HTML file for each fastq file, displaying the quality of the reads. 

```
fastqc -o ${ANALYSIS_DIR}/01_preprocessing/ ${ILLUM_DATA}/*
```

### Trimming
**Tool: Trimmomatic**

```
trimmomatic PE -threads 2 ${ILLUM_DATA}/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz ${ILLUM_DATA}/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz \
              ${TRIM_DATA}/E745-1.L500_SZAXPI015146-56_1P_clean.fq.gz ${TRIM_DATA}/E745-1.L500_SZAXPI015146-56_1U_clean.fq.gz \
             ${TRIM_DATA}/E745-1.L500_SZAXPI015146-56_2P_clean.fq.gz ${TRIM_DATA}/E745-1.L500_SZAXPI015146-56_2U_clean.fq.gz \
           ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.39/rackham/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:30

```

### Quality Control
**Tool: FastQC**

After trimming, the quality control step is repeated to check if the quality has improved. 

```
fastqc -o ${ANALYSIS_DIR}/01_preprocessing/ ${TRIM_DATA}/*
```


## 2. Genome Assembly

### Illumina data
**Tool: SPAdes**

As the sequenced genome of E. faecium E745 is a clinical isolate, the flag '--isolate' is used to improve the running time and quality of the assembly. 

```
spades.py --pe1-1 ${TRIM_DATA}/E745-1.L500_SZAXPI015146-56_1P_clean.fq.gz --pe1-2 ${TRIM_DATA}/E745-1.L500_SZAXPI015146-56_2P_clean.fq.gz \
    --isolate -o ${ANALYSIS_DIR}/02_genome_assembly/spades_output
```

### PacBio data
**Tool: Canu**

```
canu -p pacbio -d ${ANALYSIS_DIR}/02_genome_assembly/canu_output/ genomeSize=2.8m useGrid=true gridOptions="-A uppmax2023-2-8 -t 05:00:00" -pacbio-raw ${PACBIO_DATA}/*.subreads.fastq.gz &>> mylogcanu
```

## 3. Genome Evaluation
**Tool: Quast**

Quast can run both with and without a reference genome, but in this case, I chose to work with a reference. As a reference, I used the genome of Enterococcus faecium found on NCBI. I downloaded the genome in fasta format (link: https://www.ncbi.nlm.nih.gov/genome/?term=Enterococcus%20faecium[Organism]&cmd=DetailsSearch).  The tool was run on both the contig.fasta files from Canu and Spades, produced in the previous step. 

Canu input file:
```
quast.py ${ANALYSIS_DIR}/02_genome_assembly/canu_output/pacbio.contigs.fasta -r ${REFERENCE} -o ${ANALYSIS_DIR}/03_assembly_evaluation/quast_output_canu/
```

Spades input file:
```
quast.py ${ANALYSIS_DIR}/02_genome_assembly/spades_output/contigs.fasta -r ${REFERENCE} -o ${ANALYSIS_DIR}/03_assembly_evaluation/quast_output_spades/
```

**Tool: MUMmerplot**
```
mummer -mum -b ${REFERENCE} ${ANALYSIS_DIR}/02_genome_assembly/canu_output/pacbio.contigs.fasta > ${ANALYSIS_DIR}/03_assembly_evaluation/mummerplot/output_canu.mum
mummerplot -Q ${ANALYSIS_DIR}/02_genome_assembly/canu_output/pacbio.contigs.fasta -t png -p ${ANALYSIS_DIR}/03_assembly_evaluation/mummerplot/mummerplot_output_canu \
${ANALYSIS_DIR}/03_assembly_evaluation/mummerplot/output_canu.mum

```

**Comparison**

When looking at the output of Quast, and comparing both reports, I can note that the Canu assembly is better than the Spades assembly for the following reasons:
-   Genome fraction: The Canu assembly has a higher genome fraction (84.942%) compared to the Spades assembly (81.566%).
-    Largest alignment: The largest alignment in the Canu assembly (137,654) is significantly larger than the largest alignment in the Spades assembly (78,437). 
-    NGA50 and LGA50: The Canu assembly has a higher NGA50 (29,113) and a lower LGA50 (27) compared to the Spades assembly (NGA50: 23,387, LGA50: 36). This means that the Canu assembly has longer, more contiguous sequences that cover the same fraction of the reference genome.


## 4. Genome Annotation
**Tool: Prokka**
```
prokka ${ANALYSIS_DIR}/02_genome_assembly/canu_output/pacbio.contigs.fasta --outdir ${ANALYSIS_DIR}/04_genome_annotation/
```

## 5. Alignment
**Tool: BWA**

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
**Tool: HTSeq**

The tool HTSeq is used to count the number of reads that map on the genomic features. It requires the BAM alignment files to be sorted and the features file (.gff) stripped from nucleotide sequences. The features file contains information about genomic features, such as gene locations and annotations. It can be downloaded from NCBI, but in this case the .gff file was produced during annotation. 

```
DIR="BH"
FILE="ERR1797974"

BAM_FILE="/domus/h1/bonitavw/GenomeAnalysis/analysis/05_alignment/${DIR}/trim_paired_${FILE}_aligned.bam"
GFF_FILE="/domus/h1/bonitavw/GenomeAnalysis/analysis/04_genome_annotation/GFF_file.gff"
COUNT_FILE="/domus/h1/bonitavw/GenomeAnalysis/analysis/06_comparative_genomics/htseq_counts_${DIR}_${FILE}.txt"

htseq-count --format=bam --i=locus_tag --type=CDS ${BAM_FILE} ${GFF_FILE} > ${COUNT_FILE}
```