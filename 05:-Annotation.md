# Annotation
After completing the assembly, the next step was to annotate the genome structurally and functionally. 

## Structural annotation with BRAKER3
The structural annotation was performed using BRAKER3, a pipeline that integrates genomic and RNA-seq data to generate high-quality gene structure annotations. 

### Repeat masking
The masked genome was used as the primary "map" for BRAKER3. This file was generated using RepeatMasker, which identifies repetitive elements and Transposable Elements (TEs), converting them into lowercase letters (softmasking). By using a masked genome, BRAKER3 ignores these repetitive regions when searching for protein-coding genes. This significantly reduces the rate of false positives and accelerates the analysis. This is a crucial step for the repeat-rich genome of the moss _N. japonicum_.

### Transcriptomic HISAT2 mapping
Before running BRAKER3, transcriptomic evidence was prepared using HISAT2. A HISAT2 index was built from the polished _N. japonicum_ Chromosome 3 sequence. Then, RNA-seq reads were mapped to 
Before executing the BRAKER script, Hisat2 was used to perform indexing and RNA sequence reads mapping. What was mapped to what here? Hisat2 used two samples, one control sample and one heat treated sample. 


Once the input files to were generated, the BRAKER script was submitted as a batch job to UPPMAX. The BRAKER3 pipeline consists of three stages. First, GeneMark-ETP generates a training set of genes based on statistical patterns in the data. Secondly, AUGUSTUS is teached the high-quality genes found by GeneMark. It thereby learns the genomic patterns of the samples, such as length of exons and splice signals. Finally, AUGUSTUS combines its gained knowledge with information in the RNA reads, generating a .gtf file of the structural annotation. 




Functional: 
- eggnogmapper