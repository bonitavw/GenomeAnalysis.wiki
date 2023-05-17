## 1. Preprocessing
### Quality control, a comparison from before and after trimming


FastQC is a popular bioinformatics tool used to evaluate the quality of high-throughput sequencing data. It provides a comprehensive report that identifies potential issues in the data. The report includes graphs and statistics on various quality measures like sequence quality, length distribution, GC content, and adapter contamination. 

The table below shows the Per Base Sequence Quality plot for read file 1 and 2, both before and after trimming. This plot provides an overview of the quality scores for each base position in the sequencing reads. It shows the average quality score (phred score) on the y-axis and the position in the read on the x-axis. The plot helps identify regions of the read that may have lower quality scores and helps determine if the reads are in need of filtering or trimming. 

Read File 1 showed good quality both before and after trimming, with high-quality scores throughout the reads. In contrast, Read File 2 initially had poor quality at the end of the reads. However, after trimming, the quality of Read File 2 improved significantly, indicating successful improvement of the data.

|             |  Before trimming          |  After trimming
|:-----------:|:-------------------------:|:-------------------------:
| Read File 1 | ![fastqc_1](https://github.com/bonitavw/GenomeAnalysis/assets/45999599/0b47fede-1e43-41ce-b0d6-46231778efad)  |  ![fastqc_1p](https://github.com/bonitavw/GenomeAnalysis/assets/45999599/9a847a5e-e49f-481a-a008-4e8c2e8380ac)
| Read File 2 | ![fastqc_2](https://github.com/bonitavw/GenomeAnalysis/assets/45999599/19c246e4-8765-45d3-b959-1e6936713ac1)  |  ![fastqc_2p](https://github.com/bonitavw/GenomeAnalysis/assets/45999599/8c8e2840-8c01-4c7f-bc8f-01959829e21d)


## 3. Genome Evaluation

### Quast

| Genome statistics           | Canu    | Spades   |
|-----------------------------|---------|----------|
| Genome fraction (%)         | 84.942  | 81.566   |
| Duplication ratio           | 1.04    | 1.004    |
| Largest alignment           | 137654  | 78437    |
| Total aligned length        | 2577175 | 2383583  |
| NGA50                       | 29113   | 23387    |
| LGA50                       | 27      | 36       |
| # misassemblies             | 189     | 70       |
| Misassembled contigs length | 2762476 | 1909199  |
| # mismatches per 100 kbp    | 390.14  | 359.33   |
| # indels per 100 kbp        | 20      | 13.9     |
| # contigs                   | 10      | 191      |
| Largest contig              | 2762476 | 114283   |
| Total length                | 3115044 | 2929089  |

When examining the results from Quast and comparing the reports of both Canu and Spades assemblies, it becomes clear that the Canu assembly outperforms the Spades assembly in several key aspects:
* Genome fraction: The Canu assembly has a higher genome fraction (84.942%) compared to the Spades assembly (81.566%).
* Largest alignment: The largest alignment in the Canu assembly (137,654) is significantly larger than the largest alignment in the Spades assembly (78,437).
* NGA50 and LGA50: The Canu assembly has a higher NGA50 (29,113) and a lower LGA50 (27) compared to the Spades assembly (NGA50: 23,387, LGA50: 36). This means that the Canu assembly has longer, more contiguous sequences that cover the same fraction of the reference genome.


### Synteny analysis with Mummerplot

Synteny comparison is used to analyze and compare the organization and arrangement of genes or genetic sequences between different genomes. It helps identify regions of similarity or conservation, as well as structural variations, between genomes of closely related species. The red lines represent forward alignments, while the blue lines represent reverse alignments. 
In the figure for the Canu assembly, there are four clear lines visible, of which two would be inversions. The length of the lines represents the size of the aligned regions.



| Canu assembly | Spades assembly |
|---------|---------|
| <img src="https://github.com/bonitavw/GenomeAnalysis/blob/main/analysis/03_assembly_evaluation/mummerplot_output_canu/mummerplot_output_canu.png" > | <img src="https://github.com/bonitavw/GenomeAnalysis/blob/main/analysis/03_assembly_evaluation/mummerplot_output_spades/mummerplot_output_spades.png" >|


## 4. Genome Annotation

During annotation, six types of features were detected: contigs, bases, CDS, rRNA, tRNA and tmRNA. From the list, the most reliable types of features are bases, contigs and CDS, in this particular order. Since all features are ultimately composed of bases, they are considered to be the most reliable type. CDS refers to the coding region of the sequence, which play a major role in genome expression and are therefore highly conserved.

| Type    | Count   |
|---------|---------|
| contigs | 10      |
| bases   | 3115044 |
| CDS     | 3093    |
| rRNA    | 18      |
| tRNA    | 70      |
| tmRNA   | 1       |

The distribution of genes per contig is shown in the table below.
| Contig      | Count   |
|-------------|---------|
| tig00000001 | 2762476 |
| tig00000002 | 199383  |
| tig00000003 | 22773   |
| tig00000004 | 14735   |
| tig00000005 | 40014   |
| tig00000006 | 15014   |
| tig00000007 | 16045   |
| tig00000008 | 15429   |
| tig00000009 | 24949   |
| tig00000012 | 4226    |

### Genes related to drug resistance

During the analysis of the genome annotation file, a search for genes related to drug resistance was performed. The search focused on identifying genes associated with the keywords "resistance" and "drug" in the annotation file. The results revealed several genes that are potentially involved in drug resistance mechanisms. 

When searching for the word "resistance":
| Contig      | ID             | Gene   | Product                                                                         |
|-------------|----------------|--------|---------------------------------------------------------------------------------|
| tig00000001 | EJCDLKNP_00358 | ohrR   | Organic hydroperoxide resistance transcriptional regulator                      |
| tig00000001 | EJCDLKNP_00359 | ohrA   | Organic hydroperoxide resistance protein OhrA                                   |
| tig00000001 | EJCDLKNP_00480 | tetA   | Tetracycline resistance protein%2C class C                                      |
| tig00000001 | EJCDLKNP_00629 | fosX   | Fosfomycin resistance protein FosX                                              |
| tig00000001 | EJCDLKNP_01045 | lnrL   | Linearmycin resistance ATP-binding protein LnrL                                 |
| tig00000001 | EJCDLKNP_01176 | bmr3   | Multidrug resistance protein 3                                                  |
| tig00000001 | EJCDLKNP_01878 | ohrB_1 | Organic hydroperoxide resistance protein OhrB                                   |
| tig00000001 | EJCDLKNP_02581 | yheI   | putative multidrug resistance ABC transporter ATP-binding/permease protein YheI |
| tig00000001 | EJCDLKNP_02582 | yheH   | putative multidrug resistance ABC transporter ATP-binding/permease protein YheH |
| tig00000002 | EJCDLKNP_02795 | ohrB_2 | Organic hydroperoxide resistance protein OhrB                                   |
| tig00000005 | EJCDLKNP_03039 | vanA_1 | Vancomycin/teicoplanin A-type resistance protein VanA                           |
| tig00000005 | EJCDLKNP_03079 | vanA_2 | Vancomycin/teicoplanin A-type resistance protein VanA                           |


When searching for the word "drug":
| Contig      | ID             | Gene   | Product                                                                         |
|-------------|----------------|--------|---------------------------------------------------------------------------------|
| tig00000001 | EJCDLKNP_01134 | NA     | Putative multidrug export ATP-binding/permease protein                          |
| tig00000001 | EJCDLKNP_01176 | bmr3   | Multidrug resistance protein 3                                                  |
| tig00000001 | EJCDLKNP_01279 | yfmO_1 | Multidrug efflux protein YfmO                                                   |
| tig00000001 | EJCDLKNP_01280 | yfmO_2 | Multidrug efflux protein YfmO                                                   |
| tig00000001 | EJCDLKNP_01768 | NA     | Multidrug efflux system permease protein                                        |
| tig00000001 | EJCDLKNP_01769 | NA     | Multidrug efflux system ATP-binding protein                                     |
| tig00000001 | EJCDLKNP_01792 | emrB   | Multidrug export protein EmrB                                                   |
| tig00000001 | EJCDLKNP_02581 | yheI   | putative multidrug resistance ABC transporter ATP-binding/permease protein YheI |
| tig00000001 | EJCDLKNP_02582 | yheH   | putative multidrug resistance ABC transporter ATP-binding/permease protein YheH |


## 6. Comparative Genomics
The results display the top five genes that were upregulated and downregulated in the experimental conditions compared to the control condition (condition_Serum_vs_BH). The log2 fold change represents the magnitude of change in gene expression, with positive values indicating upregulation and negative values indicating downregulation. The statistical significance of the differential expression was evaluated using the statistical test, and p-values were adjusted for multiple testing using the padj (adjusted p-value) column. The padj values reflect the significance of the differential expression after correcting for the false discovery rate (FDR).

The top 5 upregulated genes, sorted by log2 fold change:
|ID             |Gene                 |Product                                                      |log2FoldChange   |pvalue           |padj                  |
|---------------|---------------------|-------------------------------------------------------------|-----------------|-----------------|-----------------------|
|EJCDLKNP_00593 |purS                 |Phosphoribosylformylglycinamidine synthase subunit PurS     |9.5398617023098  |0                |0                      |
|EJCDLKNP_00592 |purQ                 |Phosphoribosylformylglycinamidine synthase subunit PurQ     |9.17932537423024 |4.73329538080752e-85 |2.27501109183133e-84  |
|EJCDLKNP_00594 |purC                 |Phosphoribosylaminoimidazole-succinocarboxamide synthase    |9.01881644996045 |1.14766784290543e-117|7.10844164966582e-117 |
|EJCDLKNP_00591 |purL                 |Phosphoribosylformylglycinamidine synthase subunit PurL     |8.94826111153743 |3.61830248804034e-90 |1.82986206634229e-89  |
|EJCDLKNP_00590 |purF                 |Amidophosphoribosyltransferase                              |8.8327096770055  |2.96677317419673e-144|2.1475148470571e-143  |

The paper described that a gene cluster involved in purine biosynthesis was among the most upregulated genes when E. faecium was grown in human serum. This upregulation suggests that these genes contribute significantly to the bacterium's ability to proliferate in such conditions. This table of the top 5 most up-regulated genes highlights the importance of purine biosynthesis, as all of the five genes were involved in this process. Notably, the gene purF was found in both the paper, as well as this analysis.  

The top 5 downregulated genes, sorted by log2 fold change:
| ID             | Gene   | Product                                           | log2FoldChange   | pvalue            | padj               |
|----------------|--------|---------------------------------------------------|------------------|-------------------|--------------------|
| EJCDLKNP_01859 | lacS   | Lactose permease                                 | -6.19945192684783| 0                 | 0                  |
| EJCDLKNP_00196 | lacC_1 | Tagatose-6-phosphate kinase                       | -6.07351405036102| 0                 | 0                  |
| EJCDLKNP_00844 | acpA   | Acyl carrier protein                              | -5.71420051141841| 0                 | 0                  |
| EJCDLKNP_00843 | fabD   | Malonyl CoA-acyl carrier protein transacylase     | -5.6805569957461 | 0                 | 0                  |
| EJCDLKNP_00197 | fruA_1 | PTS system fructose-specific EIIABC component     | -5.55612096076346| 0                 | 0                  |


MA plots are used to provide a graphical representation of the differences in gene expressions between two conditions. The grey dots represent genes that do not show much variation in expression levels, while the blue dots indicate genes with high differential expression levels. The triangles at the top and bottom of the plot indicate genes with exceptionally high or low expression levels. This plot shows that a majority of the genes are differentially expressed, with a vast percentage even showing high differential expression levels.

![MAplot](https://github.com/bonitavw/GenomeAnalysis/blob/main/analysis/06_comparative_genomics/MAplot.png)

The heatmap was constructed by filtering genes based on their p-value and log2 fold change, resulting in the selection of the top 50 genes. Among these genes, 46 showed upregulation in the serum condition. In contrast, four genes exhibited upregulation specifically in the 'BH' condition, while the remaining genes showed downregulation. These four genes (IDs: EJCDLKNP_01859, EJCDLKNP_00196, EJCDLKNP_00844, EJCDLKNP_00843) that were downregulated in the serum condition were previously identified as the top downregulated genes in the table provided above, providing further insight into their functional role.


![heatmap](https://github.com/bonitavw/GenomeAnalysis/blob/main/analysis/06_comparative_genomics/heatmap.png)