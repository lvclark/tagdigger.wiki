For reference, here is the list of internal functions in TagDigger.

Core TagDigger program:

* `combine_barcode_and_cutsite`: Add restriction cut sites to the end of each barcode in a list
* `tree_one_level`: Take a set of sequences, sort them by the first letter, return a set of lists.
* `tree_recursive`: Build tree recursively for indexing sequences (either barcodes or tags) rapidly
* `build_sequence_tree`: Give each sequence a number to use for indexing, then build tree
* `sequence_index_lookup`: Lookup a sequence in an index tree, and get the index
* `enumerate_cut_sites`: Given an ambiguous cut site written in IUPAC codes, generate all possible cut sites
* `find_tags_fastq`: Make indexing trees for barcodes, cut sites, and tags, then go through a FASTQ file and count up instances of barcode*tag combos
* `isFastq`: Check the first four lines of a file, return 1 if is it an unzipped FASTQ file, 2 if it is gzipped FASTQ file, and 0 if it is neither or if it can't be opened
* `readBarcodeKeyfile`: Read in a csv file containing file names, barcodes, and sample names, and output a dictionary containing this information

Reading tags:

* `compareTags`: Find SNP alleles within a set of sequence tags representing the same locus
* `readTags_UNEAK_FASTA`: Read in pairs of tags from a FASTA file output by the TASSEL UNEAK pipeline
* `readTags_Rows`: Read a CSV of sequence tags, where each row has a marker name, an allele name, and a tag sequence
* `readTags_Columns`: Read a CSV of sequence tags, where each row has a marker name and two tag sequences representing two alleles
* `readTags_Merged`: Read a CSV of sequence tags, where each row has a marker name and a tag sequence with polymorphic nucleotides in square brackets separated by a forward slash