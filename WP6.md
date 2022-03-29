# What is WP6 about?
Workpackage 6 (WP6) uses the python package TF-COMB (**T**ranscription **F**actor **C**o-**O**ccurence using **M**arket **B**asket analysis)    to find transcription factor (TF) co-occurrences in the data, that is provided by WP1, WP2, WP3 and WP5. TF-COMB is still under development, so the dev-branch of tfcomb was used.

## What are transcription factor co-occurrences? 
A transcription factor (TF) is a protein, that enhances or represses the transcription of a gen (gen expression). In most cases, not only one TF is responsible for the activation/repression of a gene, but the interaction of several TFs with each other. For specific gen expression special TFs occur together and interact. This interaction between specific TFs can be described as transcription factor co-occurrences. They enable a wide complexity in gene regulation.

<img width="975" alt="transcription_factor_bdg" src="https://user-images.githubusercontent.com/24395860/160240702-113e422a-5569-461b-9425-1bc74456a720.png">
'Transcription factors: from enhancer binding to developmental control', François Spitz and Eileen E. M. Furlong, Nature Reviews Genetics, 2012

## What is the market basket analysis?
The python library tfcomb, which is used by WP6 to find TF co-occurrences, is based on a market basket analysis. A market basket analysis is a statistical analysis method, that is commonly used for customer profiling. In that case the bought items in the market basket of customers are investigated. Based on the customer transaction statements the commonly co-occurring items, that are bought together by the customers, can be found with the market basket analysis. In TF-COMB a market basket analysis is used to find TFs, which co-occur within a window (default 100 bp) on the DNA or specfic DNA-Region (open chromatin regions). The found TF co-occurrences in TF-COMB are called rules.
The internally used measure of tfcomb for the market basket is the cosine value. 

![MarketBasketAnalysis_picture](https://user-images.githubusercontent.com/93196332/159233217-782dda91-605a-41eb-bda3-055d4ae06bca.JPG)

## General Workflow of TF-COMB
The general workflow of TF-COMB is shown in the following figure (Created by Mette Bentsen, Vannessa Heger). 

![Workflow_TFCOMB](https://user-images.githubusercontent.com/93196332/159234725-e37b0a1c-3acc-4271-ac26-7a293b7218ae.JPG)
Tfcomb searches for TF-motifs (DNA-basepair sequence, that is typical for a TF), that co-occur within a bp-window on the DNA. For this tfcomb needs the following input data: a complete genome as reference, DNA-Regions to search in for TFs (e.g. Chip-seq-, ATAC-data etc.) and a file with known TF-motifs (jaspar or hocomoco).    
The first step is filling in this input data. WP6 is using the clustered output data of WP1 and WP2 (single cell ATAC-Seq-Data of different human tissues), a jaspar file (JASPAR2020_CORE_vertebrates.meme, [https://jaspar.genereg.net/](https://jaspar.genereg.net/)) and the corresponding human genome (homo_sapiens.104.mainChr.fa) as input data for tfcomb. Another approach of WP6 is the use of WP3's Tobias bindect output data for the clustered ATAC-Seq-Data and WP5´s new found motifs as input data for the jaspar TF-motifs. Based on the input data a COMB object is created, that performs the market basket analysis. The results are TF-rules (TF co-occurrences) that are found in the clustered single cell ATAC-Seq-data. At the last step multiple ways to present the data are possible for example a network plot, a heatmap or a scatter plot of the found TF-rules. In addition to that there are possibilities for further analysis like a differential analysis, an orientation analysis or a distance analysis which have been used in WP6.

## Differential analysis
The differential analysis of tfcomb compares the found TF-rules in one or more CombObj with each other. For this a DiffCombObj is used. As a result of the differential analysis a new TF-rules list is genreated by tfcomb, that contains the differences (cosine, log2fc) between the compared objects. So the differential analysis can show the differently occurring TF-co-occurrences in two CombObj. WP6 is using this analysis to find differences in the TF co-occurrences between cluster (celltypes) of  human tissue, that are provide through the clustered single cell ATAC-seq data of WP1, WP2 and WP3. This  probably enables the identification of TF co-occurrences which are appearing only in a specific cluster (celltype).

## Orientation analysis
The orientation analysis deals with the way of binding of a TF-pair on the DNA. As it is shown in the figure, there are four different ways of binding for a TF-pair. The first two ways describe the ways of binding of a TF-pair on the same strand, so whether TF1 or TF2 is binding first or second. The last two ways describe the binding of a TF-pair on different strands as convergent or divergent.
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


WP1 and WP2 clustered single cell ATAC-Seq Data from 'A cell atlas of chromatin accessibility across 25 adult human tissues'. They provide those data as .bed-files to WP6. Each cluster (celltype), that was found by WP1/2, has his own .bed-file and they are organized per tissue. The .bed-files contain open-chromatin regions, which are investigated by WP6 with tfcomb to find TF co-occurrences. For investigation of the data WP6 uses a juypter notebook per WP to import, analyse and answer WP6´s biological questions (BioQ1). The import per WP produces CombObj.pkl (market basket analysis), DiffComb.pkl and results with intersting TF co-occurrences (differential analysis), which are used in the following distance or orientation analysis, that are also done in different juypter notebooks (BioQ2, BioQ5).

WP3 is investigating the data of WP1/2 with TOBIAS. This tool is producing TF binding sites, that are investigated by WP6 with another tfcomb function, but with the same analysing steps, that are used for the data of WP1/2. The output files are remain the same as before. 

WP5 does find possible new TF-motifs in the open chromatin regions in the data of WP3. WP6 is using those new TF-motifs to find TF co-occurrences with those new motifs. The motifs are delivered to WP6 as a position frequency matrix in a jaspar file format. A python notebook exists (wp5_new_motif*.ipynb), that merges the new motifs of WP5 to the jaspar_vertebrates-file, that is already used for WP1/2/3´s tfcomb analyses. As soon as new motifs of WP5 are delivered the new motifs can be merged and the whole analysis could be ran again with the newly found motifs.           

# What biological questions can be investigated with the notebooks of WP6?  
In the following chapters the biological questions are explained and examplary results are shown. Also the approach of the jupyter notebooks are explained. The detailed steps of each notebook are explained in the notebook itself.


## 1. Are there TF co-occurrences which only appear in one cluster/ celltype of a tissue?
To answer this question the jupyter notebooks ```wp1_tf_cooccurences.ipynb```, ```wp2_tf_cooccurences.ipynb``` and ```wp3_tf_cooccurences.ipynb```are used. The answer of this question delivers interesting TFco-occurrences that could be used to identify a celltype or reveal special TF interrelationships of a celltype in a tissue. For example if a TF co-occurrence only appears in one cluster/ celltype of a tissue, this TF-Pair could activate a gene, that encodes for a protein, which is important for the cell differentiation. WP6 tries to identify those TF-pairs, so that they could be examined in the laboratory.
### Approach
We import the data of WP1/2/3 and do a market basket analysis with tfcomb to find TF co-occurrences for each cluster/celltype that were found by WP1/2. The information, which cluster were found in which tissue is also saved. To find differences in the found TF co-occurrences between the cluster, we do a tfcomb differential analysis with all cluster/celltypes in a tissue. As a result the differences between all cluster are calculated through generating a log2foldchange (log2fc) for the cosine values of the tf-pairs. A log2fc for a TF-pair (TF1-TF2) of two cluster (cluster1/cluster2, contrast) with a high negative or high positve value, shows that this TF-pair is often found in one cluster but not in the other. While a log2fc near 0 shows that the TF-pair does appear in both clusters. As a result of this calculation a long rule list with the cosines and log2fc of the compared cluster is generated. Each tissue has one differential analysis with all cluster in it. The rule list of each tissue is filtered to find TF-pairs that only appear in one cluster. To find this TF-pairs the list is filtered seperately from the view of one cluster. This is done for each cluster. For the filtering all TF-pairs are removed from the list, that have a log2fc or cosine under or over a specific threshold. The used thresholds (log2fc = 0.1, cosine = 0.001) are calculated over all TF-pairs of each contrast with a tfcomb function. The resulting lists per cluster contain TF-pairs that show significant differences in the investigated cluster compared to all the other cluster of that tissue. The final step is to filter the list again, to find TF-pairs with the same log2fc in each contrast (compared cluster). The result is a list with TF co-occurrences which only appear in one cluster/ celltype of the investigated tissue. The last filter step works, because in the differential analysis, during the log2fc calculation, tfcomb is using a pseudo count, when the cosine of one TF-pair is 0 or does not exists. If the cosine is 0 in all compared cluster except one, each contrast contains the same value and indicates this TF-pair only appear in this cluster.

### Result:
In the investigated tissues (Tissues: WP1: 10, WP2: 8, WP3: 4) three cluster/celltypes could be found with TF co-occurrences that only appear in one cluster/ celltype of a tissue. This are ~5% of all investigated Cluster in WP2´s data (N=61)

right_lobe_of_liver_c5_Cholangiocytes:
Count of found TF-pairs:     1

upper_lobe_of_left_lung_c2_Adipocytes:
Count of found TF-pairs:     27

colon_transverse_c5_Microfold_cells: 
Count of found TF-pairs:     9

Snapshot of the resulting list of the cluster: colon_transverse_c5_Microfold_cells
<img width="991" alt="eg" src="https://user-images.githubusercontent.com/24395860/160291599-df2bab13-90c5-4844-a25e-b658d9c5e6ac.png">

Furthermore 37% of WP1´s, 30 % of WP2´s and 26 % of WP3`s investigated cluster have tf-pairs that show a significant difference in the log2fc to the other cluster in the tissue. They do not have the same value for the log2fc, but have a value in the threshold, so this TF-pairs are significant different in the investigated celltypes of the tissue.
   
<img width="742" alt="grafik" src="https://user-images.githubusercontent.com/24395860/160287707-eb857fd3-42d1-4569-8136-432fb9c36ad6.png">

### Why do we not find more TF co-occurrences which only appear in one cluster/ celltype of a tissue?
There could be serveral reasons:
1. The clustering of WP1/2 could have faults. This would explain, why we can not find any only appearing TF-pairs in WP1. They do a different clustering than WP2.  
2. We are filtering very strictly. Due to this filtering many TF-pairs are filtered out. If we would allow TF-pairs to occur not only in one cluster of a tissue, but in two, three or more, we could probably find some more interesting TF-pairs. Especially for tissues with a celltype that has more than one cluster this could lead to new results. Another approach could be to vary the thresholds.
3. There just no TF co-occurrences that are only occurring in one cluster of a tissue.
4. Our approach is not good.  
...

  

## 2. Are there differences in the binding distance between TF1 and TF2 of the same TF-pair?
To answer this question the jupyter notebooks ```sl_final_analysis_differenceindistanceofsameTFpairs_part1.ipynb``` and ```sl_final_analysis_differenceindistanceofsameTFpairs_part2.ipynb```are used. 
With this biological question we investigate if a same TF-pairs can have different binding distances in two different clusters. We made this assumption because we saw that this was the case in our test data. Then we thought that not only the TF-pairs between clusters can vary but also the binding distance between transcription factors can change within a TF-pair for example in cluster A to cluster B.  


### Exemplary results

Exemplary data with **"WP2 - A8CPH_esophagus_muscularis_mucosa_c1 (Fibroblasts) vs. ACCQ1_colon_transverse/ACCQ1_colon_transverse_c3 (Enterocytes)**  
In the first plot you see the distribution of the differences in binding distance. You see the occurrence of TF-pairs over the particular difference in binding distance. We sorted out TF-pairs according to peak height under 2.8 and TF-pair count under 100. A zero distance in binding distance means that the transcription factors in a TF-pair have the same binding distance in different clusters. So if there is a high occurrence in the zero difference in binding distances a lot of TF-pairs have the same binding distance. But it is important to check the number of TF-pairs combinations that are found in both clusters if you want to compare several plots with each other. Since less found TF-pairs combinations between two cluster result in less zero differences in binding distances and can not be compared one to one with two clusters with twice as many commmon TF-pairs.  

![distancedistribution_esophagus mucosa cluster1 fibroblasts vs   colon cluster3 enterocytes](https://user-images.githubusercontent.com/93196332/160276907-ef2d40ac-a5cb-499f-824a-faf73aec4e99.JPG)  
In the secound plot you can see the differences in binding distance over the TF-pairs and the average peak height of those achieved by the color gradation from yellow to blue. We sorted out the TF-pairs according to peak height under 2.8, TF-pair count under 100, a difference in binding distance under 10. Also we ranked and plotted then the top100 regarding the noisiness. You can use this plot to pick interesting TF-pairs and look them up more closely or compare the plot between different celltype clusters.

![distanceplot_esophagus mucosa cluster1 fibroblasts vs   colon cluster3 enterocytes](https://user-images.githubusercontent.com/93196332/160276917-5259f5be-1aef-46a5-bba3-89a82f6d77c6.JPG)



## 3. Are the TF co-occurrences from the output of WP1, WP2 and WP3 comparable or different?
Due to time we could not finish to work on this question, because the imports of all tissues was not completed. For the type of results please look at question 1.  Basically we would like to compare the results from question 1 for the different data of WP1/2/3. It would be interesting to see if we find the same only appearing TF co-occurrences with the data of all three WP´s or an almost equal number of TF pairs.
## 4. Are there TF co-occurrences with the newly discovered motifs of WP5?
WP5 find new TF-motifs in the data of WP3. WP6 offers a notebook that merges the new motifs to the existing TF-motifs in a jaspar file. This merged jaspar file could be used to run the market basket analysis and investigate if the new motifs have TF co-occurrences.
Due to time we could not run the analysis with the new motifs.
## 5. Are the top 50 TF-pairs of the binding orientation have a preferred binding distance in a celltype?
To answer this question the jupyter notebook ```sl_inal_analysis_top50orientation-preferredbindingdistance.ipynb``` is used.  
So the question is about the correlation between the binding distance and the orientation of the TF-pair in a chosen cluster. It was hypothesised that the binding distance could be greater if the TF-pair binds on the same strand as if they bind on two strands due to spatial restrictions. By looking at the top 50 TF-pairs of each way of binding we want to check if those TF-pairs have a preferred range of binding distance depending on the way of orientation. The results are visualized in an plot.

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



