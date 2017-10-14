
***
## The option **2** will perform a BLAST search using NCBI-BLAST+ and after that will extract all sequences that match in a specific percentage (specified by user) with the subject database.


This option will perform a BLAST search using NCBI-BLAST+ and after it will extract only the sequences that match with the subject database, in a specific percentage defined by the user.

**EXAMPLE: After a BLAST run you can use the tabular BLAST format to extract from your query dataset only the sequences that match in a specific percentage of hits, like 100%.**

**2.1**	You will be asked to choose between BLASTn or BLASTx (**Others BLAST+ tools are not available at this moment**).

**2.2**	Type the name of .FASTA file you want to use in the BLAST search
Example: ***M.musculus_NCBI_entire_genome.fasta***). Here is your query sequences.

**2.3**	You will decide to format a BLAST database or to use an already formatted (see NCBI BLAST+ documentation to more details). 
	
**2.3.1	[Format a BLAST database]** Enter the name of .FASTA file that you want to format (example: ***Mus_musculus_uniprot_swisprot.fasta***):

**2.3.1.1**	The software will run the following command to format BLAST database:

**NOTE: This command will be performed automatically and depends of your choice in item 2.1**
#### IF YOU DECIDE TO USE BLASTx
	makeblastdb -in name_of_your_database_to_BLAST.fasta -dbtype prot

#### IF YOU DECIDE TO USE BLASTn
	makeblastdb -in name_of_your_database_to_BLAST.fasta -dbtype nucl


**2.3.2	[Use a database ALREADY formatted]** Enter the name of .FASTA file you want to use as BLAST preformated database. This command is useful if you already performed `makeblastdb` command and do not want run it again.

**2.4**	Enter the expected value (E-value) that you want to use in the BLAST search.
Example:

    1e-20


**2.5**	Enter how many CPU-cores you want to use in the BLAST search.

NOTE: In the linux Mint/Ubuntu environment the command `nproc` shows the total number of threads available in the machine

Example:

    12

**2.6**	Enter the format of BLAST results output file you want to be generated. Here you can type help to get all available formats, or you can read the [BLAST+ documentation](https://www.ncbi.nlm.nih.gov/books/NBK279690/) to get more help.

Example: type `6` to generate a file in tabular format or `5` to generate a XML format
        
    6
**2.7**	In this phase you can insert additional BLAST parameters separated by spaces and starting with dashes, or you can just hit ENTER key to skip

Example: 

    -max_target_seqs 1 -num_descriptions 10

**2.8**	Some BLAST parameters are **mandatory** to use these tools, they are:

	-query			Your .FASTA file

	-db 			The database to BLAST

	-e-value 		The expected value of BLAST search

	-num_threads 	The number of CPU cores to parallel processing of BLAST search

	-outfmt			The output format of BLAST results
**NOTE: You can add other BLAST parameters (see topic **1.7** of this section)**
After this phase you are ready, just wait and the BLAST results will be generated in the same folder that you are working.
This can take a long time and depends of the size of your datasets (query.fasta and database) and the "power" of you machine.
    -max_target_seqs 1 -num_descriptions 10

**2.9**	Some BLAST parameters are **mandatory** to use these tools, they are:

	-query			Your .FASTA file

	-db 			The database to BLAST

	-e-value 		The expected value of BLAST search

	-num_threads 	The number of CPU cores to parallel processing of BLAST search

	-outfmt			The output format of BLAST results
**NOTE: However, you can add other BLAST parameters (see topic **2.7** of this manual)**

**2.10**	Now you can choose a specific percentage to extract your sequences, you can type **help** and see all available options and you will see the screen bellow:
Bellow the **Help** page

	type  10  to get only the sequences that match with 10%	
	type  20  to get only the sequences that match with 20%	
	type  30  to get only the sequences that match with 30%		
	type  40  to get only the sequences that match with 40%		
	type  50  to get only the sequences that match with 50%		
	type  60  to get only the sequences that match with 60%		
	type  70  to get only the sequences that match with 70%		
	type  80  to get only the sequences that match with 80%		
	type  90  to get only the sequences that match with 90%		
	type  100  to get only the sequences that match with 100%
	type  10-100  to get only the sequences that match with 10% to 100% of hits	
	type  20-100  to get only the sequences that match with 20% to 100% of hits	
	type  30-100  to get only the sequences that match with 30% to 100% of hits	
	type  40-100  to get only the sequences that match with 40% to 100% of hits	
	type  50-100  to get only the sequences that match with 50% to 100% of hits	
	type  60-100  to get only the sequences that match with 60% to 100% of hits	
	type  70-100  to get only the sequences that match with 70% to 100% of hits	
	type  80-100  to get only the sequences that match with 80% to 100% of hits	
	type  90-100  to get only the sequences that match with 90% to 100% of hits	

	Or type all to no filter and get all sequences the match in the blast search.

**2.11**	The final screen will indicate the **name of files**, and **the created database files** will be stored in the same directory you are working and you can delete it if you prefer to.