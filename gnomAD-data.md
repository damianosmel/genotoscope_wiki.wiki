# How to update/download gnomAD

## VCF files
Please follow the description at [Installation Guide/Open data](https://github.com/damianosmel/genotoscope_wiki/wiki/Open-data)

## pLoF variants
* Navigate to gnomAD [downloads](https://gnomad.broadinstitute.org/downloads)
* Select gnomAD version for GRCh37
* Make current directory the genotoscope_data subfolder with the respective version of gnomAD: `cd /path2genotoscope_data/gnomAD/gnomAD_v2.1`
* Download all pLoF variants: 

   `wget https://storage.googleapis.com/gcp-public-data--gnomad/papers/2019-flagship-lof/v1.0/gnomad.v2.1.1.all_lofs.txt.bgz`