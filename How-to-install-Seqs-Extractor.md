# Minimum System Requirements
	- Linux Debian based operating system, at time Seqs-Extractor does not work in CentOS/Red Hat.
	- MAC OSX Snow Leopard or higher
	- Internet access is required during installation process
## Download Seqs-Extractor
Click [here](https://github.com/patrick-douglas/Seqs-Extractor/releases) to download the latest version of **Seqs-Extractor**

# How to install, uninstall or reinstall:
>## NOTE: Make sure you have downloaded the latest [release of SeqsExtractor](https://github.com/patrick-douglas/Seqs-Extractor/releases)
### # Linux Mint/Ubuntu
Open a terminal window and type the following commands:

	$ sudo -i

	$ cd (to folder where you unpack the software files, EXAMPLE "cd /home/jhon/Downloads/seqs-extractor/Linux-Debian")

	$ chmod +x installer.sh

	$ ./installer.sh
### # Mac OSX
Open a terminal window and type the following commands:

	$ cd (to folder where you unpack the software files, EXAMPLE "cd /home/jhon/Downloads/seqs-extractor")

	$ chmod +x installer.sh

	$ ./installer.sh
	
You will be asked to choose an option as bellow:
------------------------------------------------

	1 To install Seqs-Extractor and all required tools
	2 To uninstall Seqs-Extractor and all required tools
	3 To reinstall Seqs-Extractor and all required tools

By using option 1 or 3, you agree with the installation of BLAST+ standalone tools (Altschul, et al 1990), SAMTOOLS (Li, et al., 2009) 
and MISA (Thiel, 2003), which are required to some analyses.

**NOTE: Option 3 only is available for Linux Mint/Ubuntu**