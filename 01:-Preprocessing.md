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
      <img width="500" alt="hic_R1_perbase" src="https://github.com/user-attachments/assets/6066e7ad-4459-46b5-87ea-9d40939688e9"/>
      <br/><b>(b) Description B</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img width="500" alt="hic_R2_adapter" src="https://github.com/user-attachments/assets/3e2691e1-c86d-4634-aae6-80b64a91744a" />
      <br/><b>(c) Description C</b>
    </td>
    <td align="center">
      <img width="500" alt="hic_R2_perbase" src="https://github.com/user-attachments/assets/01962661-1c22-40d3-8738-9c7fb7512020"/>
      <br/><b>(d) Description D</b>
    </td>
  </tr>
</table>

<p align="center"><i>Figure 1: Overall caption for the entire group.</i></p>

## Trimming

## Quality control post trimming
discuss results 