This option will run a **MISA search** and after will extract only the sequences containing the microssatelites found by the MISA search.

**1.** Type the name of the .FASTA file that you want to use to run the **MISA search**, here is you query sequences. 

Example:

      todos_um_e_dois.fasta

After this phase you are ready, just wait and the **MISA results** will be generated in the same folder that you are working.

##### **VERY IMPORTANT NOTE**
By default, Seqs-Extractor run MISA with default parameters to search for microssatelites. You can modify these parameters if you prefer to (see the section **8. Customize misa.ini file to modify parameters of microssatellites identification** of this manual).

**2.** Fisnish
The final screen will indicate the name of the files (**MISA results files** and the .FASTA file with the sequences extracted). The sequences in .FASTA file generated will be named with the ID of the sequences obtained from the input file **(For use in Trinity Differential Expression pipeline see the section 6 of this manual)**.
