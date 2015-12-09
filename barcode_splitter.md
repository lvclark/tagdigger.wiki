barcode_splitter.py is a program for splitting one FASTQ file into multiple files according to barcode.

Although tagdigger_interactive.py works with libraries from any enzyme combination, the barcode splitter currently only supports PstI-MspI and NsiI-MspI.  Available adapter sequences include those from [Poland *et al.* (2012)](http://dx.doi.org/10.1371/journal.pone.0032253) and those used in the [Sacks lab](http://openwetware.org/wiki/Sacks:RAD-seq), designed by Megan Hall.  New enzyme combinations and adapters can be easily added by editing tagdigger_fun.py (which I am happy to do upon request).

# Input

Two input types are required for barcode_splitter.py:

(1) [FASTQ files](https://github.com/lvclark/tagdigger/wiki/FASTQ-input)

(2) Barcode key: Similar to the format for [tagdigger_interactive.py](https://github.com/lvclark/tagdigger/wiki/tagdigger_interactive), but with column headers "Input File", "Barcode", and "Output File".

# Output

The output FASTQ files are uncompressed, with barcodes, adapter sequence, and potentially chimeric sequence clipped out.  The comment line for each read has the barcode appended to it.

Optionally, the barcode splitter can also generate a CSV file listing MD5 checksums for each output FASTQ file.