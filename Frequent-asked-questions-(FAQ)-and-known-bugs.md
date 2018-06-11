**Error**:

        misa.pl not found or misa.pl permission denied

**Possible solution**: Check if you are running the **Seqs-Extractor** in the same hard disk of your Linux system as well

**Error**:

        The program 'blastx' is currently not installed. You can install it by typing:sudo apt-get install ncbi-blast+

        dpkg: error processing archive blast+.tools/ncbi-blast_2.6.0+-2_amd64.deb (--install): conflicting packages - not installing ncbi-blast 
        Errors were encountered while processing: blast+.tools/ncbi-blast_2.6.0+-2_amd64.deb


**Possible solution**: Run `sudo apt-get purge blast2 -y` and try install **Seqs-Extractor** again 

