# Annotation
After completing the assembly, the next step was to annotate the genome structurally and functionally, to determine the genomic location of the genes and their biological function. 

## Structural annotation using BRAKER3
The structural annotation was performed using BRAKER3, a pipeline that integrates genomic and RNA-seq data to generate high-quality gene structure annotations. 

### Repeat masking
The masked genome was used as the primary "map" for BRAKER3. This file was generated using RepeatMasker, which identifies repetitive elements and transposable elements, converting them into lowercase letters. This procedure is known as softmasking. By using a masked genome, BRAKER3 ignores these repetitive regions when searching for protein-coding genes. This significantly reduces the rate of false positives and accelerates the analysis. This is a crucial step for the repeat-rich eukaryotic genome of the moss _N. japonicum_. 

Table 5. Result from repeat masking.
Metric | Result
-- | --
Total Sequence Length | 11,607,884 bp
Bases Masked | 126,507 bp
Percentage Masked | 1.09%
Primary Repeat Type | Simple Repeats 

The article (source) reported that the _N. japonicum_ genome consisted of 34.74% repetitive elements. + here we have 1.09%, gene dense region or non fitting library or both?

### Transcriptomic HISAT2 mapping
Before running BRAKER3, transcriptomic evidence was prepared using HISAT2. A HISAT2 index was built from the polished _N. japonicum_ chromosome 3 sequence. Then, raw RNA-seq reads (from one control and one heat-treated samples) were mapped against this genomic index. This alignment identify splice junctions (introns), which will inform BRAKER3 where genes actively are expressed. Alignments were finally sorted and merged into a single `.BAM` file. 


Metric | Result
-- | --
Total RNA-seq Reads (Merged) | 88,547,293
Reads Mapped to Chromosome 3 | 7,876,250
Mapping Rate (to Chr 3) | 8.89%
Properly Paired Reads | 6,630,504

+ write

### BRAKER3 pipeline
Once the input files to were generated, the BRAKER3 script was submitted as a batch job to the UPPMAX cluster. The BRAKER3 pipeline consists of three stages. First, GeneMark-ETP identifies initial gene structures by analyzing statistical patterns in the genomic sequence and RNA-seq. Then, AUGUSTUS is trained using the gene models produced by GeneMark. In this stage, the software "learns" the species-specific gene patterns of _N. japonicum_, such as splice site signals. In the final prediction, AUGUSTUS combines this gained knowledge with the RNA-seq and generates a `.gtf` file with the structural annotation.  

## Functional annotation using EggNOGmapper
The functional annotation was performed using EggNOGmapper, a tool that utilizes a precomputed database of orthology entries. This process compares the proteins predicted during structural annotation against genes from a common ancestor in other organisms (orthologs). The pipeline relies on the evolutionary principle that orthologous genes are highly likely to retain the same biological function across different species. 

To ensure high accuracy, EggNOGmapper was configured to use Hidden Markov models for its search algorithm.  The resulting output provides a functional profile for each predicted protein containing standard identifiers such as:
* gene ontology (GO) terms that categorizes genes by biological process, molecular function and cellular components
* KEGG (metabolic) pathways 
* and COG/NOG categories that assigns genes to broad functional groups.  