## 1 - Running MISA and extracting sequences maintaining the additional information in the title 
### _After update 1.1 Seqs-Extractor automatically detects the sequence ID and does not require this option anymore_

For users who needs to use extracted sequences of MISA search in Trinity RNA-Seq differential expression pipeline (Grabherr, M. G et al 2011) (https://github.com/trinityrnaseq/trinityrnaseq/wiki/Trinity-Differential-Expression), **Seqs-Extractor** allows a running-extraction that generates a .FASTA file whose sequences are named exactly as it was in the input file, maintaining additional information as **length** and **path** of the sequences in its titles.
NOTE: This option works only in RNA-Seq data assembled with Trinity (Grabherr, M. G et al 2011). 

**6.1** Type the name of the .FASTA file that you want to use to run the **MISA search** (example: ***assembled_by_Trinity.fasta***). Here is you query sequences.

The final screen will indicate the name of the files (**MISA results files** and the **.FASTA file with the sequences extracted**). The sequences in .FASTA file generated will be named with the full title of the sequence obtained from the input file. It will be stored in the same directory you are working.

## Running an example for MISA analysis

The folder **Opt_4_5_6_MISA_Examples** contain three files:

- **M.musculus_NCBI_entire_genome.fasta.misa** 
The file above is the MISA results performed over ***M.musculus_NCBI_entire_genome.fasta***

- **M.musculus_NCBI_entire_genome.fasta.statistics** 
The file above is the MISA statistics performed over ***M.musculus_NCBI_entire_genome.fasta***

-  **M.musculus_NCBI_entire_genome.fasta.MISA_extracted_seqs.fasta** 
The file above contains only the MISA positive sequences extracted by **Seqs-Extractor** from ***M.musculus_NCBI_entire_genome.fasta***
