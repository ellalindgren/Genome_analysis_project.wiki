# Assembly evaluation
The assembly was evaluated using QUAST (Quality Assessment tool for Genome Assemblies) and BUSCO (Benchmarking Universal Single-Copy Orthologs). 

## QUAST evaluation
To assess the quality and structural metrics of the _N. japonicum_ chromosome 3 assembly, a QUAST evaluation was performed. QUAST takes the assembly as input, and outputs `.report `files with several evaluation metrics. 

Table 3. Results from QUAST evaluation. 
Metric | Value
-- | --
Total Length | 11.61 Mbp
Number of Contigs | 80
N50 | 200,019 bp
L50 | 19
Largest Contig | 544,313 bp
GC Content | 41.43%
N's per 100 kbp | 0.00

Table 3. shows that the final assembly consists of 80 contigs with a total length of approximately 11.61 Mbp, indicating that Pilon successfully filled in gaps in the initial assembly. The total length is highly consistent with the known genome of `N. japonicum`, which has a total size of 191.61 Mbp distributed across 14 chromosomes. An N50 of 200 kbp means that half of the assembly is contained in contigs of this size or larger. Obtaining an L50 of 19 (meaning just 19 contigs cover half of the genome) shows that despite the fragmentation, the core of the genome is represented by relatively substantial sequences. Zero N's per 100 kbp confirms that there are no gaps in the polished contigs, indicating that they are very clean. The GC content of 41.43% is consistent with the reported value in the paper (41.86%). 

## BUSCO evaluation
BUSCO (Benchmarking Universal Single-Copy Orthologs) is a widely used tool for assessing genome assembly completeness based on evolutionarily conserved genes. The script used compared the assembly to a dataset containing genes crucial for land plants, and generated a `.txt` file with the evaluation. 

Table 4. Result of BUSCO evaluation. 
BUSCO metric | Percentage
-- | --
Complete (C) | 7.6% (123)
Single-copy (S) | 7.4% (120)
Duplicated (D) | 0.2% (3)
Fragmented (F) | 0.4% (6)
Missing (M) | 92.0% (1485)

Table 4. shows a high Missing BUSCO score of 92.0%. This is, however, expected for a single chromosome assembly. The BUSCO dataset searches for universal genes spread across the entire genome, and thus finds only a subset of these located at chromosome 3. The high percentage of Complete relative to fragmented genes indicates that present genes aer recovered with high integrity. 
