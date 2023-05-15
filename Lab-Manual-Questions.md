## FastQC
- What is the structure of a FASTQ file?
> Each sequence in a FASTQ file consists of four lines:
> 1. A sequence identifier, starting the line with an '@', and includes additional cluster and run information
> 2. The amino acid sequence
> 3. A '+' sign, which acts as a separator
> 4. The base call quality scores, which are based on Phred +33 encoding


- How is the quality of the data stored in the FASTQ files? How are paired reads identified?
> The quality of the data is stored in the fourth line of each sequence, as explained in the previous question. The paired ends are identified by the sequence identifier in the first line. When working with paired-end data, two read files are passed onto the tool (R1, R2) and in both files, the sequence will have the same sequence identifier, ending with either 1 (forward strand) or 2 (reverse strand). 

- How is the quality of your data?
> The quality of the data is generally good, especially in read File 1. In read file 2 there is a sharp decrease in quality at the end of the sequences. 

- What can generate the issues you observe in your data? Can these cause any
problems during subsequent analyses?


## Trimmomatic
- How many reads have been discarded after trimming?

> | # reads before trimming | # reads after trimming | Discarded reads |
> |-------------------------|------------------------|-----------------|
> | 1666667                 | 1546653                | 120014          |

- How can this affect your future analyses and results?
> Discarding reads while trimming can have several consequences on future analysis and the result:
> 1. It can impact the statistical power of the analysis, as well as reduce the depth and coverage of the data. 
> 2. It can introduce bias, as it might have selectively removed reads from certain samples or conditions. 
> 3. It can influence the quality of the mapping, since there are fewer reads available, the read mapping could have a lower coverage and overall accuracy.
 
- How is the quality of your data after trimming?


- What do the LEADING, TRAILING and SLIDINGWINDOW options do?
> To assess the quality of the reads, Trimmomatic uses a 'sliding window'. For example, in the methods, there was chosen for a sliding window of 4:20, meaning that it checks 4 bases (the window) and cuts when the average quality drops below 20. The 'leading' and 'trailing' variables specify the quality under which the beginning or end of the read is trimmed. 


## Assembly
- What information can you get from the plots and reports given by the assembler (if
you get any)?
- What intermediate steps generate informative output about the assembly?
- How many contigs do you expect? How many do you obtain?

- What is the difference between a ‘contig’ and a ‘unitig’?
> A contig is formed by aligning and overlapping short DNA fragments, merging it into one continuous DNA sequence. A unitig is based upon a contig, but had any gaps and repetitive regions removed to form a unique genomic region. 

- What is the difference between a ‘contig’ and a ‘scaffold’?
> A contig is a continuous DNA sequence that is the product of aligning and overlapping short DNA fragments during sequencing. A scaffold, or a supercontig, organizes and combines multiple contigs to form a broader picture of the genome. 

- What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?
> K-mers are subsequences of a specific length. Choosing a small k-mer improves sensitivity but increases computational complexity, while a large k-mer enhances specificity but may reduce sensitivity and increase computational demands. When working with Illumina data, a common practice is to work with a k-mer size between 31 to 51. 

- Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?
> The read-correction step handles errors and inaccuracies in the raw sequencing data before passing the file onto the assembler. It removes any mismatched bases, indels, or low-quality regions. It aims to improve the accuracy of the input data, leading to a better quality of the assembled genome. 

- How different do different assemblers perform for the same data?
- Can you see any other letter apart from AGTC in your assembly? If so, what are
those?

## Assembly Evaluation
- What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of
the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
> N50 represents the contig or scaffold size at which half of the total assembly size is contained in contigs or scaffolds of that size or larger. It is a measure of the assembly's contiguity or average contig length. Similar to N50, N90 represents the contig or scaffold size at which 90% of the total assembly size is contained in contigs or scaffolds. 


- How does your assembly compare with the reference assembly? What can have
caused the differences?
- Why do you think your assembly is better/worse than the public one?

## Annotation
- What types of features are detected by the software? Which ones are more reliable
a priori?
> During annotation, six types of features were detected: contigs, bases, CDS, rRNA, tRNA and tmRNA. From the list, the most reliable types of features are bases, contigs and CDS, in this particular order. Since all features are ultimately composed of bases, they are considered to be the most reliable type. CDS refers to the coding region of the sequence, which play a major role in genome expression and are therefore highly conserved. 

- How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?
> | Feature Type | Count   |
> |---------|---------|
> | contigs | 10      |
> | bases   | 3115044 |
> | CDS     | 3093    |
> | rRNA    | 18      |
> | tRNA    | 70      |
> | tmRNA   | 1       |
>
> The authors only disclosed the number of contigs that they found, which was 15 before filtering, and 5 contigs after filtering. 

- Why is it more difficult to do the functional annotation in eukaryotic genomes?
> It can be more difficult due to the presence of introns, alternative splicing or other complex regulatory elements. 

- How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?
> 1361 genes are labelled as hypothetical proteins, which means that it was not found in any of the protein databases, or have no known function. One possibility to tackle this problem is by performing functional analyses, to provide insights in the gene's role. 

- How can you evaluate the quality of the obtained functional annotation?
- How comparable are the results obtained from two different structural annotation
software?

## Mapping
- What percentage of your reads map back to your contigs? Why do you think that
is?
- What potential issues can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?
- What percentage of reads map to genes?
- How many reads do not map to genes? What does that mean? How does that
relate to the type of sequencing data you are mapping?
- What do you interpret from your read coverage differences across the genome?
- Do you see big differences between replicates?

## Post-Mapping Analysis
- What is the structure of a SAM file, and how does it relate to a BAM file?
> A Sequence Alignment/Map (SAM) file is used to store sequence information and has the following structure:
> 1. Header: starts with '@' and provides information about the reference genome used, sequencing platform and other data
> 2. Alignment records: consist of several, tab separated fields including; mapping quality, CIGAR string, and FLAGS indicating properties of the alignment. 
>
> Since the SAM file can be relatively big in size, it can be converted into a BAM (binary) file to save space. 

- What is the structure of vcf and bcf files?
> A Variant Calling Format (VCF) is used to store information about genetic variants and has the following structure:
> 1. Header: starts with '##' or '#', depending on the information it's providing
> 2. Variant Records: contains information about the individual genetic variants, and includes; quality scores, reference- and alternate alleles observed. 
>
> Just like the BAM, the BCF is the binary variant of the VCF file, to offer more efficient storage and faster processing. 

- How many SNPs and INDELs do you get?
- How is the quality of those variants?
- What is the difference between the variant quality, the mapping quality and the
fastq quality?
- How are these variants distributed along the genome?

## Read Counting
- What is the distribution of the counts per gene? Are most genes expressed? How
many counts would indicate that a gene is expressed?

## Expression Analysis
- If your expression results differ from those in the published article, why could it be?
- How do the different samples and replicates cluster together?
- What effect and implications has the p-value selection in the expression results?
- What is the q-value and how does it differ from the p-value? Which one should you
use to determine if the result is statistically significant?

- Do you need a normalization step? What would you normalize against? Does
DESeq do it?
> Normalization is needed, but it is already a built-in step during the DESeq analysis.

- What would you do to increase the statistical power of your expression analysis?
