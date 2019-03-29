### Download Example Files
To download exemples files mentioned in the section bellow open a terminal windows and hit:
```
SeqsExtractor -d
```
#### This will create a folder called `example_files`, this folder contains a file `example_files.tar.gz` that contain the following folders:

### 1. M.musculus_data
This folder contains two .FASTA files, the first ***M.musculus_NCBI_entire_genome.fasta*** is the complete genome of mouse (*Mus musculus*) with nucleotide sequences, this file can be used as **query** sequences for the **BLASTx/BLASTn** search. The second file in this folder is ***Mus_musculus_uniprot_swisprot.fasta*** that contains all available protein sequences of mouse obtained in **The universal protein resource (UniProt)** by searching for "mouse" in the search field and filtering the search to show only Reviewed sequences (http://www.uniprot.org/uniprot/?query=mouse&fil=reviewed%3Ayes&sort=score). This file can be used as **subject database** of BLASTx search (`-db`).

Using **SeqsExtractor** you can run BLASTx search and easily generate the result file in all available BLAST+ formats, in this example we used option **../SeqsExtractor-blast-and-extract ** to generate a tabular file, so the **Seqs-Extractor** run will result in the file **blastx-evalue_1e-3.outfmt6**

### 2. M.musculus_100pct_Extracted_seqs
Here we used the **Seqs-Extractor** to extract from our **query** file (**M.musculus_NCBI_entire_genome.fasta**) only the top hits of **100%** of similarity that we get from the previous BLAST search. If you already runned a BLAST search, you can directly extract sequences, however your BLAST results file need to be in the tabular format. You can also run SeqsExtractor to perform a BLAST search and extract sequences.

The folder **M.musculus_100pct_Extracted_seqs** contains two files:
- The file bellow is a list containing the sequences IDs with 100% of similarity (according to BLASTx result) of **query vs subject database**.

`list_of_tophit-100%.txt`


-   The file bellow contains the extracted sequences, only sequences that matched 100% against the **subject database**.


`seqs_only_the_tophit_100%_M.musculus_NCBI_entire_genome.fasta`

### 3. Opt_1_2_3_BLAST_results
The folder **Opt_1_2_3_BLAST_results** contains the results of a BLASTx search performed in Seqs-Extractor using the following BLASTx parameters:

	$ makeblastdb -in Mus_musculus_uniprot_swisprot.fasta -dbtype prot

	$ blastx -query M.musculus_NCBI_entire_genome.fasta -db Mus_musculus_uniprot_swisprot.fasta -out blastx-evalue_1e-3.outfmt6 -evalue 1e-3 -num_threads 12 -outfmt 6
NOTE: The query fasta and the subject database used are in the folder **M.musculus_data**