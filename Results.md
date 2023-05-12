## 3. Genome Evaluation
**Comparison**

When looking at the output of Quast, and comparing both reports, I can note that the Canu assembly is better than the Spades assembly for the following reasons:
* Genome fraction: The Canu assembly has a higher genome fraction (84.942%) compared to the Spades assembly (81.566%).
* Largest alignment: The largest alignment in the Canu assembly (137,654) is significantly larger than the largest alignment in the Spades assembly (78,437).
* NGA50 and LGA50: The Canu assembly has a higher NGA50 (29,113) and a lower LGA50 (27) compared to the Spades assembly (NGA50: 23,387, LGA50: 36). This means that the Canu assembly has longer, more contiguous sequences that cover the same fraction of the reference genome.

## 6. Comparative Genomics

![MAplot](https://github.com/bonitavw/GenomeAnalysis/blob/main/analysis/06_comparative_genomics/MAplot.png)
![histogram](https://github.com/bonitavw/GenomeAnalysis/blob/main/analysis/06_comparative_genomics/histogram.png)
![heatmap](https://github.com/bonitavw/GenomeAnalysis/blob/main/analysis/06_comparative_genomics/heatmap.png)