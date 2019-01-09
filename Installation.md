### 1. Clone Repository 

Commands to clone repository and check directory contents:
```
$ git clone <projecturl>
$ cd <projecturl>
```
Ensure the required 19 scripts and this directory structure exists:
```
CopyNumberPipeline/
├── header.sh
├── PIPELINE_bins.sh
├── PIPELINE_VNOWCHI.sh
├── README.md
├── results
│   ├── <genome>_chr_sizes.txt (RheMac8 and UMD3.1.1 provided)
│   ├── <genome>.txt (Tab delimited file containing sample name, embryo name, and blastomeres per embryo)
├── scripts
│   ├── aggregate_samples_by_embryo.R
│   ├── count_bin_reads.R
│   ├── download.sh
│   ├── get_copy_number_and_classify.R
│   ├── header_bwa.sh
│   ├── make_bins.R
│   ├── make_bins.sh 	*********really need???
│   ├── plot_copy_number.R
│   ├── plot_many.R
│   ├── plot_raw.R
│   ├── run_bwa_mem_pe.sh
│   ├── run_bwa_mem_se.sh
│   ├── run_fastuniq_pe.sh
│   ├── run_fastx_collapser_se.sh
│   └── summarize_v2.sh
├── setup.sh
└── symlinkFiles.sh		(optional)

1 directory, 19 files
```

### 2. Install Software Tools
Install the following software tools using download.sh (tools will be installed in your user ACC home directory):

| Tool Name     | Version        |
| ------------- | -------------- |
| FastQC        | 0.10.1         |
| Trimmomatic   | 0.35           |
| FASTX-Toolkit | 0.0.13         |
| BWA-MEM       | 0.7.9a-r786    |
| SAMtools      | 0.1.19-44428cd |
| BEDtools      | 2.25.0         |
| FastUniq      | 1.1            |

Command to download scripts: 
```
$ ./scripts/download.sh yourUsername
```

### 3. Install R Packages
Install the following R packages for R version 3.5.0 (`*`packages from Bioconductor version 3.7):

| R Package          | Version     |
| ------------------ | ----------- |
| GenomicAlignments* | 1.12.1      |
| DNAcopy*           | 1.54.0      |
| HMMcopy*           | 1.22.0      |
| IRanges*           | 2.14.11     |
| GenomicRanges*      | 1.32.7      |
| dplyr              | 0.7.99.9000 |
| ggplot2            | 3.0.0       |

Command to install R packages: 
```
$ R
> source("https://bioconductor.org/biocLite.R")
> biocLite(c("GenomicAlignments", "DNAcopy", "HMMcopy", "IRanges", "GenomicRanges"))
> install.packages("dplyr")
> install.packages("ggplot2")
```