# What is WP6 about?
Workpackage 6 (WP6) uses the python package TF-COMB (**T**ranscription **F**actor **C**o-**O**ccurence using **M**arket **B**asket analysis)    to find transcription factor (TF) co-occurrences in the data, that is provided by WP1, WP2, WP3 and WP5. TF-COMB is still under development, so the dev-branch of tfcomb was used.

## What are transcription factor co-occurrences? 
Transcription factor co-occurrences are based on the thought that transcription factors rather act together than alone to obtain the needed complextity in gene regulation.

## What is the market basket analysis?
The used python module in WP6 is based on a market basket analysis. It is a statistical analysis method commonly used for customer profiling. In that case you have for example different shopping items like milk and bread. Based on the customer transaction statements the commonly co-occurring items can be discribed, which are also called rules in the the TF-COMB application. The market basket analysis method is used in TF-COMB for the co-occurrences of transcription factors within a default window of 100 bp on the DNA.

![MarketBasketAnalysis_picture](https://user-images.githubusercontent.com/93196332/159233217-782dda91-605a-41eb-bda3-055d4ae06bca.JPG)

## General Workflow of TF-COMB
The general workflow of TF-COMB is shown in the following figure. 
![Workflow_TFCOMB](https://user-images.githubusercontent.com/93196332/159234725-e37b0a1c-3acc-4271-ac26-7a293b7218ae.JPG)

The first step is filling in the binding sites. Here we have different otions like data of ChIP-seq, motif sanning or footprinting as input data. In our task as WP6 we use can use the clustered output data of WP1 and WP2 of single cell ATAC-seq.... ??? as input, WP3's ... ??? output data or WP5 new found motifs as input data. Based on the input data a COMB object is created with whom the market basket analysis is performed and the TF rules are found. After that there are in the last step multiple ways to present the data for example in a network plot, a heatmap or ascatter plot. In addition to that there are also possibilities for further analysis like a differential analysis, an orientation analysis or a distance analysis which have been used in WP6.

## Differential analysis
By doing a differential analysis we compare an object 1 versus an object 2 and create an new object (1 vs. 2). This allows a better comparison of TF co-occurences between different clusters. This enables for example the identification of TF co-occurences which are appearing only in a specific cluster/ celltype.

## Orientation analysis
The orientation analysis deals with the way of binding of a TF-pair on the DNA. As is is shown in the figure, there are 4 different ways of binding for a TF-pair. The first two ways describe the ways of binding of a TF pair on the same strand, so wether TF1 or TF2 in a TF-pair is binding first or second. The last two describe the binding of a TF-pair on different stands as convergent of divergent.
![orientationbindingways](https://user-images.githubusercontent.com/93196332/159242431-6917dc68-66eb-42e0-a8ec-18251d0325ea.png)

The results can be displayed in a heatmap or as a table with the TF-pair for each way of binding.

## Distance analysis
In the distance analysis the binding distance between the TF of a TF-pair is considerd in more detail in which the results of the previously perfomred market basket analysis can be used. The results can be displayed in a figure with the counts over die binding distance for a specific TF-pair or as a table with the TF-pair and the information about the binding distance.

# Workflow WP6
The general workflow of WP6´s in comparison to the other workpackages.
![workflow_wp6](https://user-images.githubusercontent.com/24395860/159979311-ebcb7851-5b82-42b0-b40b-1a63a6f820ac.svg)

# What biological questions we are trying to answer? 
## 1. Are there TF co-occurences which only appear in one cluster/ celltype of a tissue?
## 2. Are there differnces  in the binding distance between TF1 and TF2 of the same TF-pair?
We are looking at 4 different situations. First we are looking at two cluster of the same celltype in a tissue. and our assumption would be, that if there is a difference it would be rather low. As second we want to look at two clusters from different celltypes in a tissue. And there we would assume, if we find a difference it could be bigger than in the first investigation. The next one would be a look at two clusters from the same celltype in different tissues, where the difference could be bigger than with the same celltpye in one tissue. And as last we would look at different celltypes in different tissues, where the difference could be the most.
## 3. Are the TF co-occurences from the output of WP1, WP2 and WP3 comparable or different?
## 4. Are there TF co-occurences with the newly discovered motifs of WP5?
## 5. Are the top 50 TF-pairs of the binding orientation have a preferred binding distacne in a celltype?
So the question is about the correlation between the binding distance and the orientation of the TF pairs. By looking at the top 50 TF of each way of binding we want to check if those TF-pairs have a preferred way of binding depending on the way of orientation. 


## Results to biological questions