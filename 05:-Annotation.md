# Annotation
After completing the assembly, the next step was to annotate the genome structurally and functionally. 

## Structural annotation with BRAKER3
The structural annotation was performed using BRAKER3, a pipeline that integrates genomic and RNA-seq data to generate high-quality gene structure annotations. 

### Repeat masking
The masked genome was used as the primary "map" for BRAKER3. This file was generated using RepeatMasker, which identifies repetitive elements and transposable elements, converting them into lowercase letters (softmasking). By using a masked genome, BRAKER3 ignores these repetitive regions when searching for protein-coding genes. This significantly reduces the rate of false positives and accelerates the analysis. This is a crucial step for the repeat-rich genome of the moss _N. japonicum_.

### Transcriptomic HISAT2 mapping
Before running BRAKER3, transcriptomic evidence was prepared using HISAT2. A HISAT2 index was built from the polished _N. japonicum_ chromosome 3 sequence. Then, raw RNA-seq reads (from both control and heat-treated samples) were mapped against this genomic index. This alignment identify splice junctions (introns), which will inform BRAKER3 where genes actively are expressed. Alignments were finally sorted and merged into a single `.BAM` file. 

### BRAKER3 pipeline
Once the input files to were generated, the BRAKER script was submitted as a batch job to the UPPMAX cluster. The BRAKER3 pipeline consists of three stages. First, GeneMark-ETP identifies initial gene structures by analyzing statistical patterns in the genomic sequence and RNA-seq. Then, AUGUSTUS is trained using the gene models produced by GeneMark. In this stage, the software "learns" the species-specific gene patterns of _N. japonicum_, such as splice site signals. In the final prediction, AUGUSTUS combines this gained knowledge with the RNA-seq and generates a `.gtf` file with the structural annotation.  




Functional: 
- eggnogmapper