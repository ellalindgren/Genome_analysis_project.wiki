# Preprocessing

Before starting the project, the repository was structured into separate folders for code, analyses, and data. Raw data was accessed using softlinks to optimize storage. The project was integrated with GitHub for version control, and a `.gitignore` file was configured to exclude raw data and large files, ensuring the repository remained within GitHub’s storage constraints.

## Quality control prior trimming
Before using the data for analyses, it is recommended to asses its quality so that low-quality data or remaining adapters can be removed prior analysis. Thus, quality control of the Illumina and Hi-C chromosome 3 reads using the software FastQC was done. The report obtained from the FastQC analysis was analysed. 


### Illumina reads
<table>
  <tr>
    <td align="center">
      <img width="500" alt="illumina_R1_adapter" src="https://github.com/user-attachments/assets/7faa4081-3183-4478-a1c6-cf049e21f6a3" />
      <br/><b>(a) Illumina R1 adapter content</b>
    </td>
    <td align="center">
      <img width="500" alt="illumina_R1_perbase" src="https://github.com/user-attachments/assets/f1a2363e-36ca-437b-b7a2-ef79a24399f9"/>
      <br/><b>(b) Illumina R1 per base sequence quality</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img width="500" alt="illumina_R2_adapter" src="https://github.com/user-attachments/assets/78b575d4-b9b0-40db-8ef0-3a85999be654" />
      <br/><b>(c) Illumina R2 adapter content</b>
    </td>
    <td align="center">
      <img width="500" alt="illumina_R2_perbase" src="https://github.com/user-attachments/assets/dcfbbb05-b89c-4966-889a-89f9e881a365"/>
      <br/><b>(d) Illumina R2 per base sequence quality</b>
    </td>
  </tr>
</table>

<p align="center"><i>Figure 1: Results from FastQC report of Illumina reads.</i></p>

As seen in Figures 1a and 1c, the adapter content is almost at zero, indicating that reads are of high quality and of the reported size (150 bps. If the reads were shorter, the adapter content would show in the plot). Figures 1b and 1d show the per base sequence quality for read 1 (R1) and read 2 (R2). Both reads are of good quality, even though the quality decreases towards the end of the read. This pattern is however expected for Illumina reads, since errors are amplified along the sequence. Ideally, the Phred score on the y-axis should be greater than 28 (green area).


### Hi-C reads

<table>
  <tr>
    <td align="center">
      <img width="500" alt="hic_R1_adapter" src="https://github.com/user-attachments/assets/d26a85fc-9d48-4c14-ae47-000d89e5fc2a" />
      <br/><b>(a) Hi-C R1 adapter content</b>
    </td>
    <td align="center">
      <img width="500" alt="hic_R1_perbase" src="https://github.com/user-attachments/assets/6066e7ad-4459-46b5-87ea-9d40939688e9"/>
      <br/><b>(b) Hi-C R1 per base sequence quality </b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img width="500" alt="hic_R2_adapter" src="https://github.com/user-attachments/assets/3e2691e1-c86d-4634-aae6-80b64a91744a" />
      <br/><b>(c) Hi-C R2 adapter content </b>
    </td>
    <td align="center">
      <img width="500" alt="hic_R2_perbase" src="https://github.com/user-attachments/assets/01962661-1c22-40d3-8738-9c7fb7512020"/>
      <br/><b>(d) Hi-C R2 per base sequence quality </b>
    </td>
  </tr>
</table>

<p align="center"><i>Figure 2: Results from FastQC report of Hi-C reads.</i></p>

The Hi-C reports showed great quality of the reads. The adapter content (Figure 2a and 2c is very low, and the per base sequence quality greater than 28 for both reads (Figure 2b and 2d). 

Quality assessment of the Nanopore reads was executed using FastQC, but this job failed several times and no report was produced. This is however expected, since FastQC is an algorithm designed for short reads (Nanopore reads are long reads). Even if a report would have been produced, its reliability is uncertain if the algorithm is adapted for other applications. 

## Trimming
Although the Illumina reads were of high quality from start, they were trimmed to remove lower-quality regions towards the end and possible adapter fragments. The trimming was done using the Trimmomatic software. 


The Illumina short-read data was filtered to remove low-quality bases and short fragments. The high survival rate indicates excellent library quality.

Table 1. Trimming results summary

| Category | Read Count | Percentage |
| :--- | :---: | :---: |
| **Input Read Pairs** | 20,979,851 | 100.00% |
| **Both Surviving (Paired)** | 20,737,992 | 98.85% |
| **Forward Only Surviving** | 147,044 | 0.70% |
| **Reverse Only Surviving** | 88,049 | 0.42% |
| **Dropped** | 6,766 | 0.03% |

The result in Table 1 confirms the FastQC plots: the DNA reads are of high quality and only a small proportion of DNA was removed due to poor quality. While the trimming script using Trimmomatic was successful, the adapter clipping step was not performed due to an error. However, the impact of this issue was considered negligible as the FastQC analysis showed no adapter content (Figures 1a and 1c).


## Quality control post trimming


<table>
  <tr>
    <td align="center">
      <img width="500" alt="illumina_R1_adapter_POST" src="https://github.com/user-attachments/assets/7faa4081-3183-4478-a1c6-cf049e21f6a3" />
      <br/><b>(a) Illumina R1 adapter content post trimming</b>
    </td>
    <td align="center">
      <img width="500" alt="illumina_R1_perbase_POST" src="https://github.com/user-attachments/assets/976fd1fe-01a4-4bfc-a8e8-4b911d06c2c6"/>
      <br/><b>(b) Illumina R1 per base sequence quality post trimming</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img width="500" alt="illumina_R2_adapter_POST" src="https://github.com/user-attachments/assets/db36eecb-8216-4985-b131-51ef114c2a20" />
      <br/><b>(c) Illumina R2 adapter content post trimming</b>
    </td>
    <td align="center">
      <img width="500" alt="illumina_R2_perbase_POST" src="https://github.com/user-attachments/assets/8329a991-5ec3-4968-8fb6-c6137746ed4f"/>
      <br/><b>(d) Illumina R2 per base sequence quality post trimming</b>
    </td>
  </tr>
</table>

<p align="center"><i>Figure 3: Results from FastQC report of Illumina reads post trimming.</i></p>
A second quality assessment of the Illumina reads was done with FastQC after trimming to evaluate impact. As shown in Figure 3a and 3c, the adapter content remains at very low levels, as expected. Figure 3b and 3d demonstrate that both reads maintained high-quality per base scores. These plots are very similar Figure 1b and 1d, suggesting that read quality was already high to prior trimming. Consequently, this FastQC analysis indicates that the trimmed reads are ready for use in the genome assembly. 