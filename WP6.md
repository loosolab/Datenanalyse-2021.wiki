# What is WP6 about?
In WP6 the python module TF-COMB, which is still under development, is used. The **T**ranscription **F**actor **C**o-**O**ccurence using **M**arket **B**asket analysis can beused to find the transcription factor (TF) co-occurences based on the data of the WP1, WP2, WP3 and WP5.

## What are transcription factor co-occurences? 
Transcription factor co-occurences are based on the thought that transcription factors rather act together than alone to obtain the needed complextity in gene regulation.

## What is the market basket analysis?
The used python module in WP6 is based on a market basket analysis. It is a statistical analysis methods commonly used for customer profiling. In that case you have different items like mild and bread and based on the customer transactions statements of the commonly co-occurung items can made which are also called rules in the the TF-COMB application. The market basket analysis method is used in TF-COMB for the co-occurences of transcription factors within a default window of 100 bp on the DNA.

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

## Distance analysis
In the distance analysis the binding distance between the TF of a TF-pair is considerd in more detail. 

# What biological questions we are trying to answer?

## Results to biological questions