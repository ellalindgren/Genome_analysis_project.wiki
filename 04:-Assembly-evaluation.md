# Assembly evaluation
The assembly was evaluated using QUAST (Quality Assessment tool for Genome Assemblies) and BUSCO (Benchmarking Universal Single-Copy Orthologs). 

## QUAST evaluation
To assess the structural integrity of the _N. japonicum_ chromosome 3 assembly, a QUAST evaluation was performed. QUAST analyzes the assembly and generates report files containing several performance indicators. 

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

Table 3. shows that the final assembly consists of 80 contigs with a total length of approximately 11.61 Mbp, This length is highly consistent with the known genome of _N. japonicum_, which has a total size of 191.61 Mbp distributed across 14 chromosomes. An N50 of 200 kbp means that half of the assembly is contained in contigs of this size or larger. Furthermore, an L50 of 19 (meaning just 19 contigs cover half of the genome) shows that despite some fragmentation, the core of the genome is represented by relatively substantial sequences. The value of 0.00 N's per 100 kbp confirms that there are no gaps in the polished contigs. Finally, the GC content of 41.43% is consistent with the reported value in the paper (41.86%) (SOURCE). 

## BUSCO evaluation
BUSCO (Benchmarking Universal Single-Copy Orthologs) is a standard tool for assessing genome assembly completeness based on evolutionarily conserved, single-copy orthologs. The assembly was compared against the embryophyta_odb10 dataset, which contains 1614 genes conserved across land plants.  

Table 4. Result of BUSCO evaluation. 
BUSCO metric | Percentage
-- | --
Complete (C) | 7.6% (123)
Single-copy (S) | 7.4% (120)
Duplicated (D) | 0.2% (3)
Fragmented (F) | 0.4% (6)
Missing (M) | 92.0% (1485)

Table 4. shows a Missing BUSCO score of 92.0%. This is, however, expected for a single chromosome assembly as the BUSCO dataset is designed to evaluate whole-genome assemblies. Consequently, the algorithm only identifies the subset of universal orthologs physically located on chromosome 3. The high ratio of Complete relative to fragmented genes indicates that present genes are recovered with high integrity. 
