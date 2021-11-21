# Download, format and organize open data

## Folder organization
First, move the `genotoscope_data` folder outside the code repository folder.

This folder should be placed in an **analysis root** where genotoscope_data subfolder and vcf and gsvar subfolder are found

## Open data
For ClinVar and gnomAD and their versions March 2021 and Feb 2021 respectively the data are found in the `genotoscope_data` folder.


Then, follow the steps for the gnomAD data:

1. create gnomAD subfolder in genotoscope_data:

* `cd path2analysis_root/genotoscope_data`
* `mkdir gnomAD`

2. create subfolder for used version (GenOtoScope currently uses v2.1 for GRCh37/hg19):

* `cd gnomAD`
* `mkdir gnomAD_v2.1`

3. download files from gnomAD [downloads](https://gnomad.broadinstitute.org/downloads):

* `cd gnomAD_v2.1`
* `wget https://storage.googleapis.com/gcp-public-data--gnomad/release/2.1.1/vcf/exomes/gnomad.exomes.r2.1.1.sites.vcf.bgz`
* `wget https://storage.googleapis.com/gcp-public-data--gnomad/release/2.1.1/vcf/exomes/gnomad.exomes.r2.1.1.sites.vcf.bgz.tbi`


4. rename bgz to gz (to be able to use pyVCF library without errors):

* `mv gnomad.exomes.r2.1.1.sites.1.vcf.bgz gnomad.exomes.r2.1.1.sites.4.vcf.gz`
* `mv gnomad.exomes.r2.1.1.sites.1.vcf.bgz.tbi gnomad.exomes.r2.1.1.sites.1.vcf.gz.tbi`

gnomAD folder is now ready for GenOtoScope to successfully work.