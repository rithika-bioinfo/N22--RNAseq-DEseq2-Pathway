# N22 RNA-seq - DESeq2, PCA and Pathway Analysis

## Samples
N22 Control vs N22 Heat Stress

## Methods
- DESeq2 for differential expression (padj < 0.05, log2FC > 0)
- Top 500 UP genes selected by smallest padj
- ShinyGO enrichment, Species: Oryza sativa circum-Aus1 var. N22

## Results
- Total genes: 25,724
- UP significant: 5,361
- Top 500 mapped: 500/500 (100%)
- Top pathway: GO:0044183 Protein folding chaperone, FDR 8.0E-13, 17 genes
- 2nd: GO:0140662 ATP-dependent protein folding chaperone, FDR 1.8E-11, 15 genes

## PCA

![PCA](PCA%20plot.png)
![PCA Heat vs Ctrl](PCA%20HEAT%20VS%20CTRL.png)

## Files
- `PCA plot.png` - PCA plot
- `PCA HEAT VS CTRL.png` - PCA Heat vs Control
- `DESeq2_Result.txt` - Full DESeq2 output
- `N22_Top500_UP_ShinyGO.xlsx.csv` - ShinyGO enrichment results

## Tools
Nextflow 26.10.8 verified with `nextflow -version`, Java 25, WSL Ubuntu
