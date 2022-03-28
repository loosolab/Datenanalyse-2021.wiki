# About WP1
The provided notebooks use [scanpy](https://github.com/theislab/scanpy) and [episcanpy](https://github.com/colomemaria/epiScanpy) for processing of anndata files.
Anndata files should contain barcodes and corresponding peak locations of open chromatin regions.

After filtering the data, cells are clustered with louvain algorithm.
Next the peaks are assigned to genes and non-assigned/intergenics are removed.

The [SCSA](https://github.com/bioinfo-ibms-pumc/SCSA) script is used to assign cell types to each cluster, based on the most relevant marker genes.


# Workflow
![workflow_wp1](https://user-images.githubusercontent.com/29857016/160399299-2a548c4c-88fc-423b-882d-1138348304fb.png)

### Preprocessing with scATAC-prepro pipeline
This part was skipped due to unevitable errors which originates from a combination of the given data and parameters in the pipeline.

In principle, this part aligns the fasta files, derives the open chromatin regions and assignes them to each barcode, which results in .h5ad files.