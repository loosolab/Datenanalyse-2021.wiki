# What is WP6 about?
Workpackage 6 (WP6) uses the python package TF-COMB (**T**ranscription **F**actor **C**o-**O**ccurence using **M**arket **B**asket analysis)    to find transcription factor (TF) co-occurrences in the data, that is provided by WP1, WP2, WP3 and WP5. TF-COMB is still under development, so the dev-branch of tfcomb was used.

## What are transcription factor co-occurrences? 
A transcription factor (TF) is a Protein, that enhances or represses the transcription of  a gen (gen expression). In most cases, not only one TF is responsible for the activation/repression of a gene, but the interaction of several TFs with each other. For specific gen expression special TF´s occure together and interact. This interaction between specific TF´s can be described as Transcription factor co-occurrences. They enable a wide complexity in gene regulation.

<img width="975" alt="transcription_factor_bdg" src="https://user-images.githubusercontent.com/24395860/160240702-113e422a-5569-461b-9425-1bc74456a720.png">
'Transcription factors: from enhancer binding to developmental control', François Spitz and Eileen E. M. Furlong, Nature Reviews Genetics, 2012

## What is the market basket analysis?
The python library tfcomb, which is used of WP6 to find TF-co-occurences, is based on a market basket analysis. A market basket analysis is a statistical analysis method, that is commonly used for customer profiling. In that case the bought items in the market basket of customers are investigated. Based on the customer transaction statements the commonly co-occurring items, that are bought together by the customers, can be found with the market basket analysis. In TF-comb a market basket analysis is used to find TF´s, which co-occure within a window (default 100 bp) on the DNA or specfic DNA-Region (open chromatin regions). The found TF-co-occurences in TF-COMB are called rules.
The internally used measure of tfcomb for the market basket is the cosine value. 

![MarketBasketAnalysis_picture](https://user-images.githubusercontent.com/93196332/159233217-782dda91-605a-41eb-bda3-055d4ae06bca.JPG)

## General Workflow of TF-COMB
The general workflow of TF-COMB is shown in the following figure (Created by Mette Bentsen, Vannessa Heger). 

![Workflow_TFCOMB](https://user-images.githubusercontent.com/93196332/159234725-e37b0a1c-3acc-4271-ac26-7a293b7218ae.JPG)
Tfcomb searches for TF-motifs (DNA-Basepair sequence, that is typical for a TF), that co-occure within a bp-window on the DNA. For this tfcomb needs the following input data: A complete genome as reference, DNA-Regions to search in for TF´s (e.g. Chip-seq-, ATAC-data etc.) and a file with known TF-motifs (jaspar or hocomoco).    
The first step is filling in this input data. WP6 is useing the clustered output data of WP1 and WP2 (single cell ATAC-Seq-Data of different human tissues), a jaspar file (JASPAR2020_CORE_vertebrates.meme, [https://jaspar.genereg.net/](https://jaspar.genereg.net/)) and the corresponding human genome (homo_sapiens.104.mainChr.fa) as input data for tfcomb. Another approach of WP6 is using WP3's Tobias bindect output data for the clustered ATAC-Seq-Data and WP5´s new found motifs as input data for the jaspar TF-motifs. Based on the input data a COMB object is created, that performs the market basket analysis. The results are TF-rules (TF-co-occurences) that are found in the clustered single cell ATAC-Seq-data. At the last step multiple ways to present the data are possible for example a network plot, a heatmap or a scatter plot of the found TF-rules. In addition to that there are possibilities for further analysis like a differential analysis, an orientation analysis or a distance analysis which have been used in WP6.

## Differential analysis
The differential analysis of tfcomb compares the found TF-rules in one or more CombObj with each other. For this a DiffCombObj is used. As a result of the differential analysis a new TF-rules list is genreated by tfcomb, that contains the differences (cosine, log2fc) between the compared Objects. So the differential analysis can show the differently occureing TF-co-occurences in two CombObj. Wp6 is using this analysis to find differences in the TF-co-occurences between cluster (celltypes) of  human tissue, that are provide through the clustered single cell ATAC-seq data of WP1,WP2 and WP3. This  probably enables the identification of TF co-occurrences which are appearing only in a specific cluster (celltype).

## Orientation analysis
The orientation analysis deals with the way of binding of a TF-pair on the DNA. As it is shown in the figure, there are four  different ways of binding for a TF-pair. The first two ways describe the ways of binding of a TF-pair on the same strand, so wether TF1 or TF2 is binding first or second. The last two ways describe the binding of a TF-pair on different stands as convergent or divergent.
![orientationbindingways](https://user-images.githubusercontent.com/93196332/159242431-6917dc68-66eb-42e0-a8ec-18251d0325ea.png)

The results can be displayed in a heatmap or as a table with the TF-pair for each way of binding.  
Exemplary data with "WP2 - A8CPH_esophagus_muscularis_mucosa_c10" (Stromal cells)

![orientationheatmap_esophagusmucosa_C10Stromalcells](https://user-images.githubusercontent.com/93196332/160102077-83a2ed67-8f0c-4a9b-857d-bf5665f9e6a6.JPG)
![orientationtableTF1-TF2_esophagusmucosa_C10Stromalcells](https://user-images.githubusercontent.com/93196332/160102354-1f2615e0-03dc-4a8f-9c80-6e007595b3bc.JPG)


## Distance analysis
In the distance analysis the binding distance between the TFs of a TF-pair is examined in more detail. For this analysis the results of a previously performed market basket analysis can be used. The results can be displayed in a figure with the counts over die binding distance for a specific TF-pair or as a table with the TF-pair and the information about the binding distance.

Exemplary data with "WP2 - A8CPH_esophagus_muscularis_mucosa_c10" (Stromal cells)  
![distanceplot_esophagusmucosa_C10Stromalcells](https://user-images.githubusercontent.com/93196332/160103778-c262c4a1-fe38-4b46-9765-bf765e8c82b1.JPG)


# Workflow WP6
The general workflow of WP6 in comparison to the other workpackages.
![workflow_wp6_white](https://user-images.githubusercontent.com/24395860/160248609-a00033aa-c432-4697-be59-64be23651bd5.svg)


WP1 and WP2 clustered single cell ATAC-Seq Data from 'A cell atlas of chromatin accessibility across 25 adult human tissues'. They provide those data as .bed-files to WP6. Each cluster (celltype), that was found by WP1/2, has his own .bed-file and they are organized per tissue. The .bed-files contain open-chromatin regions, which are investigated by WP6 with tfcomb to find Tf-co-occurences. For investigation of the data, WP6 uses a juypter-notbook per WP to import, analyse and answer WP6´s biological questions (BioQ1). The import per WP produces CombObj.pkl (market basket analysis), DiffComb.pkl and results with intersting TF-co-occurences (differential analysis), which are used in the following distance or orientation analysis, that are also done in different juypter-notebooks (BioQ 2, BioQ5).

WP3 is investigating the data of WP1/2 with TOBIAS. This tool is producing TF-binding-sites, that are investigated by WP6 with another tfcomb function, but with the same analysing steps, that are used for the data of WP1/2. The output files are remain the same as before. 

WP5 does find possible new TF-motifs in the open chromatin regions in the data of WP3. WP6 is using those new TF-motifs to find TF-co-occurences with those new motifs. The motifs are delivered to WP6 as a position frequncy matrix in a jaspar file format. A python notebook exists (wp5_new_motif*.ipynb), that merges the new motifs of WP5 to the jaspar_vertebrates-file, that is already used for WP1/2/3´s tfcomb analyses. As soon as new motifs of WP5 are delivered the new motifs can be merged and the whole analysis could be ran again with the newly found motifs.           

# What biological questions can be investigated with the notebooks of WP6? 
## 1. Are there TF co-occurrences which only appear in one cluster/ celltype of a tissue?
## 2. Are there differences in the binding distance between TF1 and TF2 of the same TF-pair?
With this biological question we investigate if a same TF-pair can have different binding distances in two different clusters.
For this we are looking at four different situations. First we are looking at **two cluster of the same celltype in a tissue**. Our assumption would be that if there is a difference in the binding distance it would be rather low since the two clusters are of the same celltype. As second we want to look at **two clusters from different celltypes in a tissue**. And there we would assume, if we find a difference it could be bigger than in the first investigation since the celltypes differ. The next one would be a look at **two clusters from the same celltype in different tissues**, where the difference could be bigger than with the same celltpye in one tissue. And as last we would look at ** two different celltypes in different tissues**, where the difference could be the most. Having those four different situations we can make an evalutation it there are differnences in the binding distance between the same TF-pairs and if the vary depending on the similarity of the two compared clusters.
### Exemplary results
a)  
![distancedistribution_esophagus mucosa cluster1 fibroblasts vs  esophagus mucosa cluster7 fibroblasts](https://user-images.githubusercontent.com/93196332/160156340-0969c052-0a3e-4ff9-9cf5-e81f72ec7069.JPG)
![distanceplot_esophagus mucosa cluster1 fibroblasts vs  esophagus mucosa cluster7 fibroblasts](https://user-images.githubusercontent.com/93196332/160156338-8c4e66aa-e5e0-4159-b024-d099ff6995ad.JPG)

b)  
![distancedistribution_esophagus mucosa cluster1 fibroblasts vs  esophagus mucosa cluster9 adipocyte progenitor cells](https://user-images.githubusercontent.com/93196332/160156336-6d3e1e3f-fc20-452b-98a7-f4c3da60a698.JPG)
![distanceplot_esophagus mucosa cluster1 fibroblasts vs  esophagus mucosa cluster9 adipocyte progenitor cells](https://user-images.githubusercontent.com/93196332/160156335-8edc848b-18b3-4145-b57d-b388e8d88c40.JPG)

c)  
![distancedistribution_esophagus mucosa cluster1 fibroblasts vs  colon cluster7 fibroblasts](https://user-images.githubusercontent.com/93196332/160156333-a00a9c5d-2939-410a-ba8f-9485fdf31462.JPG)
![distanceplot_esophagus mucosa cluster1 fibroblasts vs  colon cluster7 fibroblasts](https://user-images.githubusercontent.com/93196332/160156329-ff03352d-a9bb-4aa9-8f07-c765b1e24254.JPG)

d)  
![distancedistribution_esophagus mucosa cluster1 fibroblasts vs   colon cluster3 enterocytes](https://user-images.githubusercontent.com/93196332/160156327-4930062f-971e-4bc4-a43c-1faef789c07c.JPG)
![distanceplot_esophagus mucosa cluster1 fibroblasts vs   colon cluster3 enterocytes](https://user-images.githubusercontent.com/93196332/160156323-b5b0e2c9-ed63-4925-90e1-73d95edd0436.JPG)





## 3. Are the TF co-occurrences from the output of WP1, WP2 and WP3 comparable or different?
## 4. Are there TF co-occurrences with the newly discovered motifs of WP5?
## 5. Are the top 50 TF-pairs of the binding orientation have a preferred binding distance in a celltype?
So the question is about the correlation between the binding distance and the orientation of the TF-pair in a chosen cluster.It was hypothesised that the binding distance could be greater if the TF-pair binds on the same strand as if they bind on two strands due to spatial restrictions. By looking at the top 50 TF-pairs of each way of binding we want to check if those TF-pairs have a preferred range of binding distance depending on the way of orientation. The results are visualized in an plot.

A preferred binding distance can be assumed if especially many grey/blue points occur more frequently at a certain range of a distance than in the other distances. These findings can be compared over the four different binding orientations and can be compared among each other. In addition to that the plots can be compared to other clusters and examined for similarities.

### Exemplary results
In the first combiplot the cluster 10 of esophagus muscularis mucosa which was annotated as Stromal cells was used. It stands out that especially in the convergent plot (bottom left) are TF-pairs at a binding distance betweeen 0 and 20 occurring in clusters with a great peak heights and mainly in the convergent orientation. Also in the TF2-TF1 plot (top right) there are TF-pairs clustered at a binding distance of 35 and 45. In the plot of the TF1-TF2 and divergent orientation, the TF-pairs are spread over the whole range of the possible binding distances and no particular accumulations discernible.  

Exemplary data with **"WP2 - A8CPH_esophagus_muscularis_mucosa_c10" (Stromal cells)**  
![top50combiplotorientationdistanceheatmap_esophagusmucosa_C10Stromalcells](https://user-images.githubusercontent.com/93196332/160107269-22c0b897-8691-4ffa-b3ec-7b3ddde959d3.JPG)  


In the second combiplot the cluster 3 of colon transverse which was annotated as Enterocytes was used. In comparison to the combiplot the distribution of the TF-pairs looks different. There are no clusters in any of the plots visible. Only a slightly higher occurrence of binding distances between 0 and 20 are in the plots of the TF1-TF2 and TF2-TF1 orientation noticeable.  

Exemplary data with **"WP2 - ACCQ1_colon_transverse_c3" (Enterocytes)**  
![top50combiplotorientationdistanceheatmap_colontransvers_C3Enterocytes](https://user-images.githubusercontent.com/93196332/160105751-cdc7a755-c2c2-4c06-8c7d-e2cdb9ee799e.JPG)

As a result of those analysed clusters it is still not possible to make statements about the correlation of the binding orientation to the binding distance. The hypothesis that the binding distance could be greater if the TF-pair binds on the same strand due to spatial restrictions could not be verified. This has also to do with the fact that the there is not only one form of TFs and they can also align themselves away from the strand.  
But it can be seen that in the top50 TF-pairs of an orientation of a cluster there can be an accumulation of TF-pairs to a certain binding distance. In this context it could also be interesting to look further in the TF-pairs and literature sources.



