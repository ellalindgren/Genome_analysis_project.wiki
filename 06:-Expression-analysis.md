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
Gene ID | log2​ Fold Change | Adjusted p-value | Direction | Functional Annotation (EggNOG)
-- | -- | -- | -- | --
g1103 | 10.71 | $2.09 \times 10^{-5}$ | Upregulated | AMP-dependent synthetase
g2253 | 7.66 | $4.53 \times 10^{-29}$ | Upregulated | Not found (Novel Orphan Gene)
g2059 | 7.93 | $2.01 \times 10^{-5}$ | Upregulated | Not found (Novel Orphan Gene)
g641 | -9.23 | $3.29 \times 10^{-4}$ | Downregulated | ERD4 (Early Responsive to Dehydration 4)

Some of the most critical components of heat stress response genes are showed in Table 10. The gene g1103 showed an Log2 fold change of 10.71 while g2253 showed the highest statistical significance of `p_ajd=4.53*10^(-29)`, and gene g2059 obtained both a high Log2 fold change and adjusted p-value. This suggests that these genes are fundamental for the survival of _N. japonicum_ during heat shock. The most downregulated gene was g641, indicating that its function is not proritized during heat shock. 

![Volcano Plot of Chromosome 3](https://github.com/user-attachments/assets/43bba3da-4316-4201-940b-ff7a86e7a246)
Figure 9 (?). Volcano plot of differently expressed genes on chromosome 3 in _N. japonicum_. Red dots indicate significant changes (p_adj<0.1). 

To visualize the relationship between the magnitude of change and statistical significance for all genes, a volcano plot was generated (Figure 9). It illustrates the transcriptional shift in _N. japonicum_ under heat stress. Genes g1103, g2059, g2253 (all upregulated) and g641 (downregulated) are highlighted due to their extreme log fold change and statistical significance.

### Biological interpretation
The gene g1103 exhibited the highest magnitude of upregulation on chromosome 3. Functional annotation identified it as AMP-dependent synthetase, which is a large enzyme family involved in activating molecules. This enzymes massive induction indicates that the moss is shifting its chemical resources toward the production of protective synthetase-driven compounds. 

Interestingly, genes g2059 and g2253 did not return hits during functional annotation. This lack of orthology suggests they may be novel stress-response genes or orphan genes unique to _N. japonicum_. These hypothetical proteins likely represent specialized evolutionary adaptations to thermal stress that are not yet characterized in standard plant databases, making them primary targets for future experimental validation.

The differential expression analysis also identifies genes that are significantly suppressed under heat stress, with the most extreme being g641. This dramatic downregulation of genes like g641 reflects a metabolic shutdown, where non-essential processes are paused to save energy for more important pathways. g641 is functionally annotated as Early responsive to dehydration 4. This shows that heat stress is handled very differently from dehydration stress in the moss. 



