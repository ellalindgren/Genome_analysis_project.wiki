# Assembly polish
## Script setup
The second stage of the assembly process involved aligning high-accuray Illumina short reads against the initial long-read assembly, a procedure known as assembly polishing. This polishing was performed using Pilon, which takes the long-read assembly (and aligned short reads) as input and generate a refined consensus `.fasta` file. This the final assembly. 

This step works as error correction of the initial assembly. While long reads provide excellent structural continuity, they are prone to systematic errors, particularly around homopolymers. Pilon addresses these by identifying and correcting small insertions and deletions and single-nucleotide substitutions.  

## Results and discussion
The Illumina polishing utilized a mean coverage of 336x, meaning that each  nucleotide was verified against an avergae of 336 independent Illumina short reads. This exceptionally high coverage indicates a very high quality for the final assembly. 

It is important to note that while this polishing ensures the accuracy of the sequence, it does not resolve the fragmentation issues caused by the initial `genomeSize` parameter setting in Canu. However, this polishing step successfully maximized the reliability of the assembly, providing a trustworthy foundation for downstream analysis. 