# Input

Three types of input are required for tagdigger_interactive.py:

(1) [FASTQ file(s)](https://github.com/lvclark/tagdigger/wiki/FASTQ-input)

(2) [Tag sequences](https://github.com/lvclark/tagdigger/wiki/Tag-sequences) (any of six formats, with optional file to specify subset of markers)

## (3) Barcode key

The key file indicates the names of FASTQ files that should be read, the barcodes that should be searched for in each file, and the sample name that is associated with each barcode.  It should be in CSV format (comma delimited), as can be produced by LibreOffice Calc or MS Excel.  There should be a header containing the column names "File", "Barcode", and "Sample".  Other columns can be included and will be ignored by the software.  A short example is below.

```
File,Barcode,Sample,
lib01.fasta.gz,AACG,PI230189,
lib01.fasta.gz,TTGACC,KD-230-a,
my-second-lib_fasta.txt,CCGA,foo-2705,
```

If your FASTQ files have already been split by barcode AND the barcode sequence has been removed, you can leave the Barcode column blank and simply list files and sample names.

# Output

If multiple barcodes have the same sample name within and/or among libraries, the read counts will be added together for all identically-named samples.

A CSV file of read counts is output, with samples in rows and tags in columns.

If tags represent pairs of binary SNPs, with alleles labeled '0' or '1', a CSV of numeric diploid genotypes (0, 1, 2) can optionally be written, with samples in rows and markers in columns.