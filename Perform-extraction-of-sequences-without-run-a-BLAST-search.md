### The option **3** allow you to only extract your sequences using the BLAST results file (if you already performed a BLAST search), however you will need a **tabular BLAST results file** to use this option. 

At time, BLAST extractor only can run with tabular file format. See [BLAST+ documentation](https://www.ncbi.nlm.nih.gov/books/NBK279690/) to get help about tabular format.

To perform the sequences extraction you will need your **.FASTA file and the BLAST tabular results**.

**3.1**	Type the name of .FASTA file you want to use (example: ***M.musculus_NCBI_entire_genome.fasta***). Here is your query sequences.

**3.2**	Enter the name of file containing the **blast result in tabular format** (**outfmt6**, See BLAST+ Documentation to get help about tabular format).

**3.3**	Now you can choose a specific percentage to extract your sequences, you can type **help** and see all available options and you will see the screen bellow:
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