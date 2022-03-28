# About WP2
WP2 is using [SnapATAC](https://github.com/r3fang/SnapATAC) for several preprocessing steps of the raw snATAC-seq .fastq files like barcode filtering, bin filtering, clustering and peak calling of each cluster. It's also possible to annotate cell types of each cluster using [Uropa](https://github.com/loosolab/UROPA), [Panglao DB](https://panglaodb.se) and the created peak files. Please note that the cell type annotation script is still experimental.
# Workflow
This chapter will give a short overview over the workflow in our work package. In the scripts section is a detailed description of each script.
The processing can be done manually. We provide a docker Image that automates the processes and is described at the end of this page.

![WP2_Workflow drawio (5)](https://user-images.githubusercontent.com/65766169/160383577-639d66ee-af0a-4bf5-922b-183c92b1ec94.png)

Since the other work packages are based on our data the output files should be arranged in the following folder structure.


### Create .bam and .snap file
The first step in our work package workflow is the creation of a .bam and .snap file from fastq files.
This fastq files are the results from an atac sequencing. The fastq files we used in our project can be found in http://renlab.sdsc.edu/kai/data/fastq/
Beside these files TODO GENEFILES are needed.

The [fasta-to-snap.sh](https://github.com/loosolab/Datenanalyse-2021/blob/wp2/wp2/fasta-to-snap.sh) script will create the files based on [SnapTools](https://github.com/r3fang/SnapTools)

Workpackage 3 needs a different format in the .bam file so with the [parsebam.py](https://github.com/loosolab/Datenanalyse-2021/blob/wp2/wp2/parsebam.py) the format can be parsed.

### Create a cluster assignment table and narrowPeak files with SnapATAC

The cluster assignment table and narrowPeak files are created with [ preprocessing script based on SnapATAC](https://github.com/loosolab/Datenanalyse-2021/blob/wp2/wp2/preprocessing_WP2.R).

# Scripts
## SnapTools
...
## SnapATAC
The next lines explain the usage of the [preprocessing_WP2.R](wp2/preprocessing_WP2.R)-script. This script is based on [this tutorial](https://github.com/r3fang/SnapATAC/blob/master/examples/10X_brain_5k/README.md) of SnapATAC.

The following libraries are required:
```R
library(GenomicRanges)  
library(SnapATAC)
library(viridisLite)
library(ggplot2)
library(rtracklayer)
```

We provide a [blacklist file](wp2/hg38-blacklist.v2_parsed.bed) for specific regions of the hg38 genome

```R

```
...
## Cell  type annotation
...
# Dockerized version of scripts and workflow