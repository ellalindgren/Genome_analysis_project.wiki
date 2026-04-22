# Assembly

## Script setup
The primary step of the assembly involved the long read assembly of Oxford Nanopore Technology (ONT) reads of chromosome 3 of _N. japonicum_. The assembly was performed using Canu, a _de novo_ whole-genome shotgun (WGS) assembler specifically designed for noisy long-read sequencing technologies. The input conisted of raw Nanopore reads in `.fq.gz` format, and the final output was a assembly in `.fasta` format. The results was summarized in a `.report` file, from which the key metrics below were extracted. 

## Parameter settings
In the Canu script, all `Threads` parameters were set to 2 cores to comply with UPPMAX project resource limits. This is a significant constraint, as Canu typically requires 20 or more cores to optimize its overlapping and consensus algorithms. Such a limitation may have impacted the overall performance. The `-nanopore` flag was used to adapt the assembler to the specific error profile of ONT reads. 

Notably, the `genomeSize` parameter was incorrectly set to `2.5 m`, suggesting that the genome was of size 2.5 Mbp. Because Canu uses this estimate to calculate target coverage and downsample the data, valid reads were likley discarded as redundant once the 2.5 Mbp threshold was met. This essentially forced the assembler to ignore a large portion of the input data as the chromosomal length far exceeded this estimate. 

## Results and discussion
Table 2. Results from the long-read assembly. 
Metric | Result
-- | --
Total Contigs | 79
Total Assembly Length | 11.43 Mbp
Unassembled Reads | 11.55 Mbp
Number of unresolved repeats | 0 

Table 2. shows that the assembly resulted in 79 contigs. While a single contiguous scaffold for each chromosome would be ideal, a fragmented "draft" assembly is expected when using raw long reads. It is important to clarify that the primary benefit of long reads is their length, which allows them to span complex repetitive regions that short reads cannot resolve.

The total assembly length of 11.43 Mbp is consistent with biological expectations for _N. japonicum_. Given a reported total genome size of ~191.6 Mbp across 14 chromosomes (averaging ~13.7 Mbp per chromosome), our result validates that the majority of the genomic space was successfully captured (SOURCE)

The 11.55 Mbp of unassembled reads is the most significant consequence of the genomeSize parameter error. The assembler likely categorized these reads as noise or excessive coverage for a 2.5 Mbp genome and excluded them from the final contigs. However, the report indicates 0 unresolved repeats, a very positive sign that the reads that were used successfully spanned the repetitive elements of the chromosome.

Despite sub-optimal `genomeSize` settings, the assembly achieved its primary goal by capturing contigs with a biologically appropriate total length. Short-read polishing was then employed as a corrective measure to resolve consensus errors and provide an accurate final assembly for downstream annotation. 