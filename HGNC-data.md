# How to recreate HGNC data

1. Navigate to the HGNC [downloads](https://www.genenames.org/download/statistics-and-files/)
2. Download the full data set from the respective [link](http://ftp.ebi.ac.uk/pub/databases/genenames/hgnc/tsv/hgnc_complete_set.txt)
3. Update paths in script `GenOtoScope/extract_gene_strands.py`
4. Run script and save output file (HGNC full data set appended with gene strand) as `/path2genotoscope_data/genotoscope_data/hgnc_complete_set_strand.txt`