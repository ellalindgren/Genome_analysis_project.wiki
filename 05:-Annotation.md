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

The article (source) reported that the _N. japonicum_ genome consisted of 34.74% repetitive elements. This is a lot greater than the observed masking rate of 1.09% (Table 5), possibly due to chromosome 3 being a more gene-dense region than the genome on average. All observed repeats were classified as simple repeats. These results are heavily dependent on the repeat library used ("land plants"), which might not have captured all species specific repeats for _N. japonicum_. 

### Transcriptomic HISAT2 mapping
Before running BRAKER3, transcriptomic evidence was prepared using HISAT2. A HISAT2 index was built from the polished _N. japonicum_ chromosome 3 sequence. Then, raw RNA-seq reads (from one control and one heat-treated sample) were mapped against this genomic index. This alignment identify splice junctions (introns), which will inform BRAKER3 where genes actively are expressed. Alignments were finally sorted and merged into a single `.bam` file. 

Table 6. Result from HISAT2 mapping. 
Metric | Control_1 | Heat_treated_1
-- | -- | --
Total Reads | 21,684,383 | 22,254,075
Concordant Exactly 1 Time | 1,534,108 (7.07%) | 1,584,036 (7.12%)
Multi-mapped (>1 times) | 95,977 (0.44%) | 101,131 (0.45%)
Overall Alignment Rate | 8.16% | 8.24%

The mapping rate to chromosome 3 is around 8% for both samples. Approximately 7% of the reads in both samples mapped in the correct orientation and distance (concordant), which will be a great source of information when defining gene boundaries in the BRAKER3 pipeline. The amount of multi-mapped genes is low, suggesting that genes are distinct and share low sequence similarity. 

### BRAKER3 pipeline
Once all the input files to were generated, the BRAKER3 script was submitted as a batch job to the UPPMAX cluster. The BRAKER3 pipeline consists of three stages. First, GeneMark-ETP identifies initial gene structures by analyzing statistical patterns in the genomic sequence and RNA-seq. Then, AUGUSTUS is trained using the gene models produced by GeneMark. In this stage, the software "learns" the species-specific gene patterns of _N. japonicum_, such as splice site signals. In the final prediction, AUGUSTUS combines this gained knowledge with the RNA-seq and generates a `.gtf` file with the structural annotation. The flag `--softmasking` was used to handle the repetitive elements. 

Table 7. Result from structural annotation. 
Metric | Count
-- | --
Number of genes | 2315 
Number of transcripts | 2799

Table 7 shows that 2315 genes were found at a sequence of length 11.5 Mb. This corresponds to a gene density of approximately 20 genes per 100 kb. The reported average gene density from the paper is 14.39 genes per 100 kb, suggesting that chromosome 3 is gene dense. This supports the low masking rate of chromosome 3 - most of this chromosome is coding regions. The presence of 2799 transcripts indicates that several genes undergo alternative splicing, a process in which a singe pre-mRNA is sliced in multiple ways to produce distinct mature mRNA variants.

## Functional annotation using EggNOGmapper
The functional annotation was performed using EggNOGmapper, a tool that utilizes a precomputed database of orthology entries. This process compares the proteins predicted during structural annotation against genes from a common ancestor in other organisms (orthologs). The pipeline relies on the evolutionary principle that orthologous genes are highly likely to retain the same biological function across different species. 

To ensure high accuracy, EggNOGmapper was configured to use Diamond for its search algorithm. The resulting output provides a functional profile for each predicted protein containing standard identifiers such as:
* gene ontology (GO) terms that categorizes genes by biological process, molecular function and cellular components
* KEGG (metabolic) pathways 
* and COG/NOG categories that assigns genes to broad functional groups.  

Table 8. Result from functional annotation
Metric | Count 
-- | --
Total unique annotated genes | 1661
Annotation success rate | 71.7%
Top GO term | GO:0005575: Cellular component
Top (known) COG category | O: Post-translational modification, protein turnover, chaperone
Top KEGG pathway | K00430: Peroxidase

The functional annotation successfully assigned identities to 1,661 genes (Table 8), representing a 71.7% success rate. The remaining 654 genes are considered orphan genes or hypothetical proteins; these may represent proteins unique to _N. japonicum_ or novel genes not yet characterized in plant databases. The top functional hits, specifically COG Category O and Peroxidases (K00430), confirm that the annotation captured the molecular machinery essential for maintaining protein stability and managing oxidative stress—key components of the moss's physiological response to thermal shifts.
