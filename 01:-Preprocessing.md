# Preprocessing

Before starting the project, the repository was structured into separate folders for code, analyses, and data. Raw data was accessed using softlinks to optimize storage. The project was integrated with GitHub for version control, and a .gitignore file was configured to exclude raw data and large files, ensuring the repository remained within GitHub’s storage constraints.

## Quality control prior trimming
The first step of the bioinformatic work was to assess the quality of the Illumina and Hi-C chromosome 3 reads using the software FastQC. A .sh script was submitted to UPPMAX (using 2 cores). The overall quality of the reads were high, see Figure 1. 

<img width="1110" height="600" alt="hic_R1_adapter" src="https://github.com/user-attachments/assets/841519aa-4fa3-45bd-9317-f1d656bb374a" />

## Trimming

## Quality control post trimming
discuss results 