# Preprocessing

Before starting the project, the repository was structured into separate folders for code, analyses, and data. Raw data was accessed using softlinks to optimize storage. The project was integrated with GitHub for version control, and a .gitignore file was configured to exclude raw data and large files, ensuring the repository remained within GitHub’s storage constraints.

## Quality control prior trimming
The first step of the bioinformatic work was to assess the quality of the Illumina and Hi-C chromosome 3 reads using the software FastQC. A .sh script was submitted to UPPMAX (using 2 cores). 

<table>
  <tr>
    <td align="center">
      <img width="500" alt="hic_R1_adapter" src="https://github.com/user-attachments/assets/d26a85fc-9d48-4c14-ae47-000d89e5fc2a" />
      <br/><b>(a) Description A</b>
    </td>
    <td align="center">
      <img width="500" alt="hic_R1_perbase" src="https://github.com/user-attachments/assets/5a0a0533-cf35-4128-86e8-4ba6d574e6d1" />
      <br/><b>(b) Description B</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img width="500" alt="hic_R2_adapter" src="https://github.com/user-attachments/assets/ca02c61f-6990-4780-b477-9155ca62d90f" />
      <br/><b>(c) Description C</b>
    </td>
    <td align="center">
      <img width="500" alt="hic_R2_perbase" src="https://github.com/user-attachments/assets/ce5d7fb9-5885-49f3-9a33-76e9446fe8ee" />
      <br/><b>(d) Description D</b>
    </td>
  </tr>
</table>

<p align="center"><i>Figure 1: Overall caption for the entire group.</i></p>

## Trimming

## Quality control post trimming
discuss results 