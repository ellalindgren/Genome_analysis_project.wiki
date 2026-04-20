# Project plan
## Ella Lindgren


## Project overview
### Aim
The aim of this project is to practice common bioinformatic methods, such as genome assembly and gene expression analyses. This is achieved by repeating the bioinformatic analyses from the paper "Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses". That study aimed to produce a chromosome-level genome assembly of N. japonicum to provide valuable insights into heat tolerance mechanisms as well as evolution of resilient plants. However, the goal is not to replicate this study exactly; alternative software and algorithms may be used. Finally, biological conclusions regarding heat tolerance mechanisms and evolution of resilient plants will be evaluated based on the computational results. 

### Data and samples
There are four main types of data used for the bioinformatic work.

 Data type | Read type | Used in |
|-----------|-------------|----------------|
| DNA data| Nanopore (long reads)| Initial assembly |
| DNA data| Illumina (short reads)| Assembly polish|
| Hi-C data| Illumina (short reads) | Scaffolding |
| RNA-seq data | Illumina (short reads)| Differential expression |

Samples were collected from gametophyte stage of moss N. japonicum. 

## Analyses and softwares
The bioinformatic analysis consists of six main steps, beginning with reads preprocessing. Quality control of the reads will be performed using FastQC while the short read preprocessing will be executed with Trimmomatic. The genome assembly starts with assembly of Nanopore reads using the Canu software. The assembly is then polished with Illumina reads using Pilon. In the fourth step, BUSCO and Quast are utilised to evaluate the assembly. BRAKER3 is then used for structural annotation, and EggNOGmapper for functional annotation. Finally, a differential expression analysis is carried out. This involves RNA-seq mapping with STAR and read counting with featureCounts. The expression analysis is then performed with DESeq2 software. 

| Main step | Description | Softwares used |
|-----------|-------------|----------------|
| 1: Reads preprocessing | Clean and trim raw reads | FastQC, Trimmomatic |
| 2: Genome assembly | Assemble genome from reads | Canu |
| 3: Polish of assembly | Correct assembly errors | Pilon |
| 4: Assembly evaluation | Assess assembly quality | BUSCO, Quast |
| 5: Annotation | Identify genes and functions | BRAKER3, EggNOGmapper |
| 6: Expression analysis | Analyze gene expression | STAR, featureCounts, DESeq2 |

The analyses using Canu, Pilon, BREAKER, EggNOGmapper, and featureCounts are expected to take several hours to run. These steps will therefore be performed long before their respective deadlines. 

## Time frame and deadlines

| Deadlines | Date |
|-----------|-------------
| 1: Genome assembly | 16/4
| 2: Annotation| 28/4 
| 3: RNA mapping | 11/5
| 4: Differential expression | 19/5 
| 5: Wiki page | 22/5 


## Data management plan
The working directory will be structured as a tree, which the three main subfolders data, analyses and code. Since the working directory storage amount is limited (32 GB), actions will be taken to keep it to a minimum. For example, raw data files will be accessed using symbolic links and large files (such as FASTQ) will be stored in a compressed form. Metadata will be saved in a .csv file. 