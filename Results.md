## 1. Preprocessing
### Quality control, a comparison from before and after trimming


|             |  Before trimming          |  After trimming
|:-----------:|:-------------------------:|:-------------------------:
| Read File 1 | ![fastqc_1](https://github.com/bonitavw/GenomeAnalysis/assets/45999599/0b47fede-1e43-41ce-b0d6-46231778efad)  |  ![fastqc_1p](https://github.com/bonitavw/GenomeAnalysis/assets/45999599/9a847a5e-e49f-481a-a008-4e8c2e8380ac)
| Read File 2 | ![fastqc_2](https://github.com/bonitavw/GenomeAnalysis/assets/45999599/19c246e4-8765-45d3-b959-1e6936713ac1)  |  ![fastqc_2p](https://github.com/bonitavw/GenomeAnalysis/assets/45999599/8c8e2840-8c01-4c7f-bc8f-01959829e21d)


## 3. Genome Evaluation

### Quast
| Genome statistics           | Canu    | Quast    |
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


When looking at the output of Quast, and comparing both reports, I can note that the Canu assembly is better than the Spades assembly for the following reasons:
* Genome fraction: The Canu assembly has a higher genome fraction (84.942%) compared to the Spades assembly (81.566%).
* Largest alignment: The largest alignment in the Canu assembly (137,654) is significantly larger than the largest alignment in the Spades assembly (78,437).
* NGA50 and LGA50: The Canu assembly has a higher NGA50 (29,113) and a lower LGA50 (27) compared to the Spades assembly (NGA50: 23,387, LGA50: 36). This means that the Canu assembly has longer, more contiguous sequences that cover the same fraction of the reference genome.

### Mummerplot
Canu:
<img src="https://github.com/bonitavw/GenomeAnalysis/blob/main/analysis/03_assembly_evaluation/mummerplot/mummerplot_output_canu.png" width=50% height=50%>

## 4. Genome Annotation

| Type    | Count   |
|---------|---------|
| contigs | 10      |
| bases   | 3115044 |
| CDS     | 3093    |
| rRNA    | 18      |
| tRNA    | 70      |
| tmRNA   | 1       |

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


Grep search on the word 'resistance' in the .gff file:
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

notice the word 'efflux'.
Grep search on the word 'drug' in the .gff file:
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
Top 20 genes:
| ID             | baseMean         | log2FoldChange    | lfcSE              | stat              | annotation                                    |
|----------------|------------------|-------------------|--------------------|-------------------|-----------------------------------------------|
| EJCDLKNP_00047 | 6620.53028080524 | 2.328629700876    | 0.0594933368350068 | 39.1410168727635  | hypothetical protein                          |
| EJCDLKNP_00099 | 7656.56822325175 | 3.83753295267185  | 0.0616138805548659 | 62.2835782799722  | putative siderophore-binding lipoprotein YfiY |
| EJCDLKNP_00122 | 122502.597806576 | 3.0887344250216   | 0.0548943078150024 | 56.2669345504974  | Carbamate kinase 1                            |
| EJCDLKNP_00127 | 56983.1337153985 | -2.80404516667345 | 0.0590787467629699 | -47.4628410437271 | 30S ribosomal protein S2                      |
| EJCDLKNP_00143 | 4863.43424612287 | 2.59243847446843  | 0.0661380187386431 | 39.1974014932764  | Xylulose-5-phosphate phosphoketolase          |
| EJCDLKNP_00147 | 6984.1898993058  | 2.60503821314871  | 0.064870858391898  | 40.1572952435923  | Glucose 1-dehydrogenase 4                     |
| EJCDLKNP_00148 | 5573.15109579231 | 3.13288256121273  | 0.0683790151563025 | 45.8164329224617  | Glucose uptake protein GlcU                   |
| EJCDLKNP_00157 | 8634.09849982439 | -2.21109060755004 | 0.0583915640563821 | -37.8666104133644 | Heat-inducible transcription repressor HrcA   |
| EJCDLKNP_00189 | 51250.0256295152 | -2.13381484155204 | 0.0495050387301234 | -43.1029829748146 | Trigger factor                                |
| EJCDLKNP_00192 | 5741.70301339169 | 2.97033287121468  | 0.0721404793644623 | 41.1742879640182  | hypothetical protein                          |
| EJCDLKNP_00193 | 1487.85402053637 | 5.29938442387791  | 0.121985990685724  | 43.4425657740558  | hypothetical protein                          |
| EJCDLKNP_00195 | 11124.9816273881 | -5.47009582177448 | 0.075312788279     | -72.6316996989971 | HTH-type transcriptional repressor GlcR       |
| EJCDLKNP_00196 | 18103.1754762889 | -6.07351405036102 | 0.0998591117056271 | -60.820829933527  | Tagatose-6-phosphate kinase                   |
| EJCDLKNP_00197 | 16465.267307955  | -5.55612096076346 | 0.0635950189706988 | -87.3672348981203 | PTS system fructose-specific EIIABC component |
| EJCDLKNP_00272 | 9896.38191884137 | 4.66301487608024  | 0.072710676545185  | 64.131089100546   | hypothetical protein                          |
| EJCDLKNP_00312 | 2486.2076577362  | 5.00877081098267  | 0.101513452531166  | 49.3409561599229  | hypothetical protein                          |
| EJCDLKNP_00313 | 1900.7517887588  | 4.41566781001682  | 0.0962668770865232 | 45.8690251897138  | Sugar phosphatase YidA                        |
| EJCDLKNP_00314 | 7541.24211313225 | 7.54590535967176  | 0.111075884480725  | 67.9346862277851  | General stress protein A                      |
| EJCDLKNP_00315 | 4989.63184274338 | 7.41888497068555  | 0.127406231605198  | 58.230157796951   | General stress protein A                      |
| EJCDLKNP_00317 | 7245.05853343552 | 7.5683166860869   | 0.121838348313451  | 62.1176894701167  | hypothetical protein                          |




![MAplot](https://github.com/bonitavw/GenomeAnalysis/blob/main/analysis/06_comparative_genomics/MAplot.png)
![histogram](https://github.com/bonitavw/GenomeAnalysis/blob/main/analysis/06_comparative_genomics/histogram.png)
![heatmap](https://github.com/bonitavw/GenomeAnalysis/blob/main/analysis/06_comparative_genomics/heatmap.png)