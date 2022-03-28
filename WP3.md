About Work Package 3
====================

WP3 is analyzing cluster- and cell-type-specific transcription factor activity. This is done by pre processing ATAC-Seq data provided by WP2, running some tools provided by [TOBIAS](https://github.com/loosolab/TOBIAS) and analyzing the TOBIAS output to compare the transcription factor profile of different tissues and cell types.
 
The analysis pursues the following goals:
1. To learn how the transcription factor profile looks like in comparison between clusters
2. To determine similarities in the defining transcription factors of similar cell types in different tissues
3. To perhaps discover similar transcription factor profiles in "unrelated" clusters

For the analysis, transcription factors are clustered into families with similar motifs, as TOBIAS is unable to determine which transcription factor exactly bound to the DNA in the sample, causing transcription factors with similar motifs to score similarly to each other. To prevent the analysis of the defining transcription factors for each cluster to be too cluttered by transcription factors that are hard to discriminate from each other and basically showing redundant information, transcription factor families are utilized to compress the data and allow a more general overview. The analysis can be done with and without the family clustering, according to the desired data resolution. 

How do we measure cell-type-specific transcription factor activity?
-------------------------------------------------------------------

The data that we analyse is ATAC-seq data. This means that the sample DNA has been processed with Tn5 transposase that cleaves the DNA into small fragments. Region with open chromatin are more susceptible to being fragemented, meaning regions with lots of cleavage sites are more accessible than those with fewer. In these open regions, we look for sequences that have not been cut. This suggest that the DNA in this open region was occupied by a protein, probably a transcription factor. This observation is done by [TOBIAS](https://github.com/loosolab/TOBIAS). TOBIAS first does a bias correction, as the transposase does not cleave every sequence equally and has a higher affinity to certain motifs. Afterwards, TOBIAS calculates "footprinting scores" based on the properties of the cutsites. Lastly, TOBIAS assigns these footprinting scores to possible transcription factors that could have bound to this sequence based on binding motifs found there. For more information on this process, please check the [TOBIAS wiki](https://github.com/loosolab/TOBIAS/wiki).
Footprinting scores show a correlation to the expression level of the transcription factor, so it can be derived that a transcription factor with an exeptionally high footprinting score plays an active role in the inspected cell. 

Workflow Overview
-----------------
![workflow_wp3](https://user-images.githubusercontent.com/81377794/159946082-e846da11-92a9-47d6-aa9d-c7b35d31a4a6.png)



WP3 scripts
======================

Pre processing
--------------
For preprocessing Workpackage 3 provides two utility bash scripts, that can be used to sort and index .sam or .bam files, that WP2 produces. The Endproduct will be a sorted .bam file and a .bam.bai file as the index.
Depending on the input file you want to use either "preprocessingSam.sh" "or preprocessingBam.sh". Both scripts can be started with the input filename as the only input parameter like this:
```bash
./preprocessingSam.sh sample.sam
```
The scripts are using [Samtools](http://www.htslib.org/).

Clustering
----------
The clustering script produces a seperate .bam file for each cluster in the assignment table from WP2. It also generates a "snakemakeIn.txt" text file containing the paths and names of the newly created cluster .bam files for later use in the Snakemake pipeline.

Running the clustering script:
```bash
./cluster.py -b input/sample_sorted.bam -t input/cluster_assignment_table.tsv -o clusterBams/
```
The parameters the script expects are the .bam file (-b), the .tsv file (-t) and the desired output path (-o).

TOBIAS snakemake pipeline
-------------------------
Before running the snakemake pipeline you need to prepare the "config.yaml" to suit your needs. The one provided in this repository can be used as a template. Below "data" you can paste the content of "snakemakeIn.txt" produced by the clustering script. Please also check the paths below "run_info" and make sure they point to the correct files for your analysis. For more details on the pipline check the [TOBIAS snakemake repository](https://github.molgen.mpg.de/loosolab/TOBIAS_snakemake).

You can run the snakemake pipeline like this:
```bash
conda activate tobias_snakemake_env
snakemake --configfile config.yaml --use-conda --cores [NUMBER_OF_CORES] --conda-prefix /tmp --keep-going
```
The parameter "--configfile" followd by the path to the file is required to tell snakemake which file to use.
"--use-conda" tells snakemake to use the anaconda to manage the environments during the analysis.
"--cores" followed by a number sets the number of parallel processes snakemake can run at the same time.
"--conda-prefix" followed by a path sets the path for temporary conda environments during the run.
"--keep-going" tells snakemake to continue executing all tasks that it can even if it encounters an error in one of them. It is optional and should not be neccessary. 

Post TOBIAS snakemake pipeline
------------------------------

### TF_families.py ### 
>Clusters transcription factors into families based on motif similarity.

>**Required arguments**: 

>>*[Distance file]* (for our analysis: bindetect_distances.txt of the tissue in question)

>**Output**: 

>>*TF_families.tsv* (a tsv that contains a first column made out of cluster names and a second column containing all transcription factors in this cluster)

>![TF_families](https://user-images.githubusercontent.com/81377794/160147467-769ef8ff-87f8-4663-a9ec-7aadcbf9e3e0.png)

### CompareClusterScore ###
>Extract the score columns out of a bindetect_results.txt file and merges them together in a single CLARION file. Can also merge multiple bindetect_results.txt files at once. 
>The data is normalized and z scores are calculated. 

>**Required arguments**:

>>*bindetect_results.txt* (output of TOBIAS BINDetect, any amount of input files are allowed)

>**Optional Arguments**: 
>> **-n** : used to switch off normalization. Use "None" to turn it off.

>> **-z** : used to switch off z score calculation

>> **-o** : used to give the output file a custom name. Default is "ClusterComparison"

>> **-f** : used to provide the script with a TF_families.tsv file to group the score of similar transcription factors togther (take the mean score of all the TFs in the cluster)

>> **-s** : used to turn on short names. Does not work when using a family file

>**Output**: 

>>*ClusterComparison.clarion* (file containing the scores of each cluster and transcription factor separated in columns. Usable with WIlsOn)

>>*ClusterComaprison.tsv* (used to generate the clarion file and can be used if the clarion header is not wanted)

>![CC](https://user-images.githubusercontent.com/81377794/160147735-67d0ad0f-fd57-4b7f-80d6-b2ba8422b6dd.png)

### WIlsON ###

>WIlsON is an interactive workbench for analysis visualization of mulzi-omics data. We use it to create a heatmap that shows the z score discrepancies between clusters and visualize the transcription factor profile of them. 
>After setting up WIlsON, for example with the help of a [docker container](https://hub.docker.com/r/loosolab/wilson/), you can access it through your browser via localhost. There, you can select or upload your data, select the columns you want to compare and generate the heatmap with your desired properties. The plot can also be downloaded as a png.

>**Required input**:
>> *ClusterComparison.clarion* (clarion file containing the scores of the transcription factors per cluster)

>**Output**
>> *Heatmap* 

>![liver_heatmap](https://user-images.githubusercontent.com/81377794/160215528-da532355-43e8-4d03-b3bd-abc839ca6e67.png)


***IMGAES TODO***

### DefiningTF.py ###

>This script extracts the top transcription factors of each cluster by z score and down in a column. This can be used to identify the transcription factors that have a remarkably high footprinting score in a cluster in comparison to their scores in other clusters.

>**Required arguments**: 

>>*CluserComparison.clarion* (file provided by CompareClusterScore.py)

>**Optionals arguments**:
>>**-q**: Sets the quantile used to extract the top transcription facors. Default is .95, meaning the top 5% transcription factors by z score are extracted.

>>**-o**: used to give the output file a custom name. 

>**Output**: 

>>*importantTFsPerCluster.tsv* (file containing columns with the clusters in the heads and the defining transcription factors in tail of the columns)

>![DTF](https://user-images.githubusercontent.com/81377794/160147957-0c60ce13-5b88-4e10-b89d-0d7bfdf959eb.png)

### Profile Similarity ###

>Script to generate a bubble plot that shows the defining transcrption factor profile for each cluster and how these profile overlap or differ.
Transcription factor playing an important role in multiple clusters are highlighted.
 
>**Required arguments**: 

>>*importantTFsPerCluster.tsv* (the data for x axis, y axis and bubble colors)

>**Optional arguments**: 

>>**-f**: *TF_families.tsv* (used to adjust bubble size proportional to TF family size)

>>**-t**: used to give the plot a custom title. Default: "Bubble Plot of the Defining Transcription Factors per Cluster"

>>**-o**: used to give the output files custom names. Default: "similarity.tsv" and "SimilarityBubblePlot.png"

>***Output***: 

>>*similarity.tsv* (tsv with the first column containing the transcription factors and the second column containing the clusters that have them in their defining transcription factors

>>*SimilarityBubblePlot.png* (file containing the image of the bubble plot)

>![S](https://user-images.githubusercontent.com/81377794/160148272-8b0953be-d384-456b-96a4-27051cda2057.png)

>![liver](https://user-images.githubusercontent.com/81377794/160215563-406dcbf1-6f68-4729-98f9-dac3bda0a82e.png)


### oneTissueAnalysis.sh ###

>Utility script to execute all of the scripts mentioned in this section in their default setting in one command. The output is organized and renamed according to the users preferences as well. Only suitable to do the analysis on a single tissue with transcription factors grouped into families.

>The script needs to be executed in the tissue directory created by the snakemake pipeline, where it can see the *output* directory. It will create a new directory "Analysis" to store the output of the command. 

>`bash PATH/TO/FILE/oneTissueAnalysis.sh [NAME]`

>The [NAME] argument is optional, but highly recommended to avoid confusion and conflicts when conducting a comparative analysis between tissues. 