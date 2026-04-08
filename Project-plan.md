# Project plan
## Ella Lindgren, Genome analysis 

## Aim
The aim of this project is to practice common bioinformatic studies such as genome assembly and gene expression analyses. This is done by repeating the bioinformatic analyses from the paper "Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses", which aimed to produce a chromosome-level genome assembly of N. japonicum to provide valuable insigths into heat tolerance mechanism as well as evolution of resilient plants. However, the goal is not to replicate this study exactly, alternative softwares and algorithms can be used. Finally, the biological conclusions drawn from the computer work should be evaluated. 


## Scope
There are six main steps of the bioinformatic analysis, starting with reads preprocessing. The reads quality control will be done using the software FastQC and the short reads preprocessing will be executed with Trimmomatic. The DNA assembly begins with genome assembling of Nanopore reads (using Canu software). The assembly is then polished with Illumina reads (using Pilon software). In the forth step, BUSCO and Quast softwares are utilised to evaluate the assembly. Then, BREAKER is used for structural annotation and EggNOGmapper for functional annotation. Finally, a differential expression analysis is carried out. This requires with RNA-seq mapping, done with STAR software, and read counting, done with featureCounts. The expression analyses are then run with DESeq2 software. 


| Main step | Description | Softwares used |
|-----------|-------------|----------------|
| 1: Reads preprocessing | Clean and trim raw reads | FastQC, Trimmomatic |
| 2: Genome assembly | Assemble genome from reads | Canu |
| 3: Polish of assembly | Correct assembly errors | Pilon |
| 4: Assembly evaluation | Assess assembly quality | BUSCO, Quast |
| 5: Annotation | Identify genes and functions | BREAKER, EggNOGmapper |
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


## Data
● What types of data will you be handling? How much space do you need in order to
store the data? (You might not know that in advance, but pay attention to this as you
work and manage your available space!)

long reads, short reads, hi c. 2 reads respectively. every folder (?) have 32 gb limit, work clean and remove stuff not needed
Data: we have illumina reads, nanopore reads and HiC reads. This is raw data. 

## Data organization

● How will you organise your data? (see “Project Organization”)
one folder for data and one for code, use dates 
Do the table in the intro pp for metadata. describe the oranisation at p 7 in manual

kolla i pp från intro, timeplan, och 


