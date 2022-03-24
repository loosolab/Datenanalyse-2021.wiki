About Work Package 3
====================

WP3 is analyzing cluster- and cell-type-specific transcription factor activity. This is done by pre processing ATACSeq data provided by WP2, running some tools provided by [TOBIAS](https://github.com/loosolab/TOBIAS) and analyzing the TOBIAS output to compare the transcription factor profile of different tissues and cell types.
 
The analysis pursues the following goals:
1. To learn how the transcription factor profile looks like in comparison between clusters
2. To determine similarities in the defining transcription factors of similar cell types in different tissues
3. To perhaps discover similar transcription factor profiles in "unrelated" clusters

For the analysis, transcription factors are clustered into families with similar motifs, as TOBIAS is unable to determine which transcription factor exactly bound to the DNA in the sample, causing transcription factors with similar motifs to score similarly to each other. To prevent the analysis of the defining transcription factors for each cluster to be too cluttered by transcription factors that are hard to discriminate from each other and basically showing redundant information, transcription factor families are utilized to compress the data and allow a more general overview. The performance of the analysis with transcription factor families versus the analysis without family clustering will be compared as well. 

How do we measure cell-type-specific transcription factor activity?
-------------------------------------------------------------------

The data that we analyse is ATAC-seq data. This means that the sample DNA has been processed with Tn5 transposase that cleaves the DNA into small fragments. Region with open chromatin are more susceptible to being fragemented, meaning regions with lots of cleavage sites are more accessible than those with less. In these open regions, we look for sequences that have not been cut. This suggest that the DNA in this open region was occupied by a protein, probably a transcription factor. This is done by [TOBIAS](https://github.com/loosolab/TOBIAS)

Workflow Overview
-----------------
![workflow_wp3](https://user-images.githubusercontent.com/81377794/159946082-e846da11-92a9-47d6-aa9d-c7b35d31a4a6.png)



WP3 scripts
======================

Pre processing
--------------

TOBIAS snakemake pipeline
-------------------------

Post TOBIAS snakemake pipeline
------------------------------

### TF_families.py ### 

Required arguments: [Distance file] (for our analysis: bindetect_distances.txt of the tissue in question)