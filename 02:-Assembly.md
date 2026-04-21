# Assembly

## Script setup
The primary step of the assembly was long read assembly of Oxford nanopore technonoly (ONT) reads of chromosome 3 of N. japonicum. The assembly was done with the software Canu, which is a de novo whole-genome shotgun (WGS) assembler specifically designed for long-read sequencing technologies. The input to Canu was raw Nanopore reads of chromosome 3 in .fq.gz format, and it outputted the assembly in a .fasta format. The result of the assembly was summarized in a .report file which contained the metrics below. 

## Parameter settings
In the Canu script, all Threads parameters were set to 2 cores to avoid exceeding the UPPMAX limit for this project. This is a large restiriction, as Canu ideally would run on 20 cores or more to optimize its overlapping and consensus algorithms, potentially limiting the performance. The `-nanopore` parameter was utilized, which adapts Canu to ONT reads. 

Table 2. Results from the long-read assembly. 
Metric | Result
-- | --
Total Contigs | 79
Total Assembly Length | 11.43 Mbp
Unassembled Reads | 11.55 Mbp
Number of repeats | 0 


Table 2. shows that the assembly is fragmented into 79 contigs. Ideally, this assembly would result in two contigs, one for each chromosome in pair 3. This is however an unrealistic result from using only long reads since their error rate is relatively high. The benefit of using long reads is their great coverage, which makes it possible to even assemble the reads into contigs. The total length of the assembly was 11.43 Mbp, reflecting the diploid nature of the moss. This seems reasonable compared to the paper (source), where a total genome size of 191,608,406 bp was reported for 14 chromosomes, resulting in the mean chromosome assembly length of 13. 7 Mbp. This validates our assembly result. Moreover, 11.55 Mbp of reads remained unassembled. 
