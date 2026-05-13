# Expression analysis

## Read counting with featureCounts

To quality gene expression, the structural information from the BRAKER3 annotation was combined with the HISAT2 alignment data using featureCounts. The flag -p specified that the data was paired-end. The generated `.txt` file served as the raw input for the expression analysis. 

Table 9. Result from read counting. 
Metric | Control_1 | Heat_treated_1
-- | -- | --
Assigned fragments | 2,835,008 | 2,887,722
Unassigned_NoFeatures | 435,044 | 461,130
Unassigned_Unmapped | 39,832,024 | 40,839,019

The rows Assigned fragments to the Unassigned_NoFeatures in Table 9 indicate that when a read was mapped to chromosome 3, it was mapped to a predicted gene with great majority (roughly 86% of the cases). This confirms that the structural annotation captured the most of the transcribed regions. Furthermore, the high number of Unassigned_Unmapped reads is expected, since we map reads only against chromosome 3. 

## Differential expression analysis with DESeq2
This statistical analysis was performed in R using the DESeq2 package, which identifies significant changes in gene expression between experimental conditions. DESeq2 uses Wald test to calculate the Log2 fold change and the adjusted p-value for every gene on chromosome 3. The threshold for the adjusted p-value was set to 0.1. 

The output of the `summary(res)` was: 
* Total genes with nonzero counts: 1815
* Upregulated: 266 (15%)
* Downregulated (271 (15%)
* Outliers/low counts: 0 (0%)

The nonzero count means that out 1815 genes (out of 2315) had at least one read mapped to them, and therefore are expressed in the conditions Control/Treated. The 266 upregulated genes show higher expression in the heat-treated sample compared to control. These genes are expected to produce heat-shock proteins or other molecules that supports the moss's anti-stress system. The 271 downregulated genes are expected to maintain other functions less prioritized during the heat shock, and could be related to for example growth. 

Table 10. Three examples of top 10 upregulated genes. 
Gene ID | Log2 Fold Change | Adjusted p-value | Interpretation | EggNOG-mapper description
-- | -- | -- | -- | --
g1103 | 10.71 | $2.09 \times 10^{-5}$ | Most massive induction | AMP-dependent synthetase
g2059 | 7.93 | $2.01 \times 10^{-5}$ | High significance and high fold change | Not found
g2253 | 7.66 | $4.53 \times 10^{-29}$ | Most statistically significant | Not found 

To identify the most critical components of the heat stress response, genes were ranked by their Log2 Fold change. The gene g1103 showed an Log2 fold change of 10.71 while g2253 showed the highest statistical significance of `p_ajd=4.53*10^(-29)`, suggesting that these genes are fundamental for the survival of _N. japonicum_ during heat shock. 

Interestingly, genes g2059 and g2253 did not return hits during functional annotation. This lack of orthology suggests they may be novel stress-response genes or orphan genes unique to N. japonicum. These hypothetical proteins likely represent specialized evolutionary adaptations to thermal stress that are not yet characterized in standard plant databases, making them primary targets for future experimental validation.


![Volcano Plot of Chromosome 3](https://github.com/user-attachments/assets/43bba3da-4316-4201-940b-ff7a86e7a246)

To visualize the relationship between the magnitude of change and statistical significance for all genes, a volcano plot was generated (Figure XXXX), highlighting these top candidates. 

