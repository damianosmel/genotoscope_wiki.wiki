# How to update/download UniProt data

## GRCh38/hg38 data
* Navigate to the genome annotation bed files for the latest version of UniProt genome [downloads](https://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/genome_annotation_tracks/UP000005640_9606_beds/) for Human genome (taxid: 9606)
* Create a subfolder named by the UniProt version for example: `mkdir /path2genotoscope_data/genotoscope_data/uniprot_feb_2021`
* Download the domains and repeats beds file on this new folder:

  `cd /path2genotoscope_data/genotoscope_data/uniprot_feb_2021`

  `wget https://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/genome_annotation_tracks/UP000005640_9606_beds/UP000005640_9606_domain.bed`

  `wget https://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/genome_annotation_tracks/UP000005640_9606_beds/UP000005640_9606_repeat.bed`

## Convert to GRCh37/hg19 data
GenOtoScope uses GRCh37 genome coordinates, therefore we need to convert the coordinates in the bed files, previously downloaded, from GRCh38 to GRCh37.

Steps for conversion:
1. Download `liftover` command from UCSC [downloads](http://hgdownload.cse.ucsc.edu/admin/exe/) and change mode for user in local machine

2. Download the chain file `hg38ToHg19.chain.gz` from [page](http://hgdownload.cse.ucsc.edu/goldenPath/hg19/liftOver/)

3. Convert the domains and repeats beds in GRCh37 coordinates.

   Here the example for domains:
`./liftOver /path2genotoscope_data/genotoscope_data/uniprot/uniprot_feb_2021/annotations/UP000005640_9606_domain.bed hg38ToHg19.over.chain.gz /path2genotoscope_data/genotoscope_data/uniprot/uniprot_feb_2021/UP000005640_9606_domain_hg19.bed /path2genotoscope_data/genotoscope_data/uniprot/uniprot_feb_2021/UP000005640_9606_domain_hg19_unlifted.bed -bedPlus=3`

## Format bed files
To have pybedtools utilities work without errors, during ACMG/AMP evidence examination, **all** lines in a bed file need to be of the **same** length of columns.

* To do so, update the paths in the script `GenOtoScope/format_uniprot_beds.py`
* Run the script for both domains and repeats bed files.