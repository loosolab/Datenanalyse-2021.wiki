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
The next lines explain the usage of the [preprocessing_WP2.R script](wp2/preprocessing_WP2.R). This script is based on [this tutorial](https://github.com/r3fang/SnapATAC/blob/master/examples/10X_brain_5k/README.md) of SnapATAC.

The following libraries are required:
```R
library(GenomicRanges)  
library(SnapATAC)
library(viridisLite)
library(ggplot2)
library(rtracklayer)
```

We provide a [blacklist file](wp2/hg38-blacklist.v2_parsed.bed) for specific regions of the hg38 genome. Add the paths of the blacklist file and the corresponding [gtf file](http://ftp.ensembl.org/pub/release-104/gtf/homo_sapiens/):
```R
blacklist_regions = "path" # path to blacklist file
gtf.gr = rtracklayer::import("path") # path to .gtf file
```

Next, create a folder for the analysis and load a .snap file which has been created with SnapTools before:
```R
# load .snap file
s_file="path" # path to .snap file
sample_name = "sample" # sample name (folder name)

# set/getwd and create folder
setwd("/home/rstudio/workspaces/stud3/rstudio_workspace/Datenanalyse_2/Datenanalyse-2021")
dir.create(file.path(getwd(), sample_name))
setwd(file.path(getwd(), sample_name))

x.sp = createSnap(
  file=s_file,
  sample=sample_name,
  num.cores=6
)
x.sp
```

After loading the .snap file to a snap object, add the bin matrix:
```R
# add bin matrix
x.sp = addBmatToSnap(x.sp, bin.size=5000, num.cores=6)
x.sp = makeBinary(x.sp, mat="bmat")
x.sp
```

The next lines will perform the barcode filtering.
```R
# barcode filtering
gene.gr = gtf.gr[gtf.gr$type == "gene"]
# extract promoter region for each gene
promoter.gr = reduce(promoters(gene.gr, upstream=2000, downstream=0))
# find promoter overlapping bins 
ov = findOverlaps(x.sp@feature, promoter.gr)
idy = queryHits(ov)
log_cov = log10(SnapATAC::rowSums(x.sp, mat="bmat")+1)
promoter_ratio = Matrix::rowSums(x.sp@bmat[,idy]) / Matrix::rowSums(x.sp@bmat)
png(filename="barcodes.png", width=6, height=4, units="in", res=300)
plot(log_cov, promoter_ratio, cex=0.5, col="grey", xlab="log(count(bins))", ylab="Promoter ratio", ylim=c(0,1 ))
dev.off()
```
barcodes.png show the promoter ratio and bin coverage of all cells:
![barcodes](https://user-images.githubusercontent.com/79805670/160449280-4515ad54-36d5-42a2-aed6-83ed9fc07920.png)

Choose the cutoffs to filter barcodes:
```R
idx = which(promoter_ratio > 0.3 & promoter_ratio < 0.6 & log_cov > 2.5)
x.sp = x.sp[idx,]
```

Bin filtering will be done by overlapping blacklist- or unwanted chromosome regions. Finally bins with a low coverage will also be filtered:
```R
# bin filtering
black_list = read.table(blacklist_regions)
black_list.gr = GRanges(
  black_list[,1], 
  IRanges(black_list[,2], black_list[,3])
)
idy = queryHits(findOverlaps(x.sp@feature, black_list.gr))
if(length(idy) > 0){x.sp = x.sp[,-idy, mat="bmat"]}
x.sp

# remove unwanted chromosomes
chr.exclude = seqlevels(x.sp@feature)[grep("random|chrM|chrX|chrY", seqlevels(x.sp@feature))]
idy = grep(paste(chr.exclude, collapse="|"), x.sp@feature)
if(length(idy) > 0){x.sp = x.sp[,-idy, mat="bmat"]}
x.sp

# calc log10(bin coverage)
bin.cov = log10(Matrix::colSums(x.sp@bmat)+1)

# plot histogram of bin coverage
png(filename="hist.png", width=6, height=4, units="in", res=300)
hist(
  bin.cov[bin.cov > 0], 
  xlab="log10(bin cov)", 
  main="log10(bin Cov)", 
  col="lightblue", 
  xlim=c(0, 5)
)
dev.off()

# filter bins with low coverage
bin.cutoff = quantile(bin.cov[bin.cov > 0], 0.95)
idy = which(bin.cov <= bin.cutoff & bin.cov > 0)
x.sp = x.sp[, idy, mat="bmat"];
x.sp
```

```R

```
```R

```
...
## Cell  type annotation
...
# Dockerized version of scripts and workflow