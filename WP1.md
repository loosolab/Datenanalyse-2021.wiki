# About WP1
The provided notebooks use scanpy and episcanpy for processing of anndata files.
Anndata files should contain barcodes and corresponding peak locations of open chromatin regions.

After filtering the data, cells are clustered with louvain algorithm.
Next the peaks are assigned to genes and non-assigned/intergenics are removed.

The [SCSA](https://github.com/bioinfo-ibms-pumc/SCSA) script is used to assign cell types to each cluster, based on the most relevant marker genes.


# Workflow
![workflow_wp1](https://user-images.githubusercontent.com/29857016/160399299-2a548c4c-88fc-423b-882d-1138348304fb.png)

