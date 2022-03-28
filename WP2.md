# About WP2
WP2 is using [SnapATAC](https://github.com/r3fang/SnapATAC) for several preprocessing steps of the raw snATAC-seq .fastq files like barcode filtering, bin filtering, clustering and peak calling of each cluster. It's also possible to annotate cell types of each cluster using [Uropa](https://github.com/loosolab/UROPA), [Panglao DB](https://panglaodb.se) and the created peak files. Please note that the cell type annotation script is still experimental.
# Workflow
![WP2_Workflow drawio (5)](https://user-images.githubusercontent.com/65766169/160383577-639d66ee-af0a-4bf5-922b-183c92b1ec94.png)

### Create .bam and .snap file
The first step in our workpackage workflow is the creation of a .bam and .snap file from fastq files.
This fastq files are the results from an atac sequencing. The fastq files we used in our project can be found in http://renlab.sdsc.edu/kai/data/fastq/
Beside these files TODO GENEFILES are needed.

The [fasta-to-snap.sh](https://github.com/loosolab/Datenanalyse-2021/blob/wp2/wp2/fasta-to-snap.sh) script will create the files based on [SnapTools](https://github.com/r3fang/SnapTools)


# Scripts
## SnapTools
...
## SnapATAC
...
## Cell  type annotation
...