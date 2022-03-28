## About WP4 
Work package 4 is working with the algorithm `Cicero`, calculating if open chromatin regions can be scored by co-accessibility to gain in the next step an insights into potential gene expression. 
The algorithm runs in `R`. All written R Scripts are provided in the folder [R Scripts](link). 

## Workflow
The work flow is as follows: 
![Workflow_WP4 drawio](https://user-images.githubusercontent.com/93346891/160443619-14132211-3e6b-4607-90e6-5c5b8fda728a.png)

### Set up
The set up of this workflow is provided in the file `Install_MC.R`. It runs under R version 4.1.2, and gives installation instructions to install `Cicero` and its dependency package `Monocle3`. 

### Modify Data 
The next step is to read in the input data provided by work package 1. The code is stored in `Create_CDS.R` and provides instructions how to create required file formats to fed into `Cicero`. 
To be able to connect peaks to clusters to answer one of the research questions, a separate matrix must be created and read out. This is the first output and can be further processed by the code in `Link_Peaks_Clusters.R`. 

### Run Algorithm
The created cds object has to be further processed in order to run `Cicero` and create the co-accessibility scores. This code is stored in the Script `Create_Cicero_CDS.R`. 

### Analysis
The output of the previous script is then a cds object that can be calculated regarding the co-accessibility of peaks. The created output files are the co-accessibility-scores (conns.csv), the annotated cds object (cds_sites) and a gene activity matrix connecting both. To annotate the cds object the information provided from the input file `homo_sapiens.104.main.Chr.gtf` os needed. For the purpose of the creation of the co-accessibility-scores the information provided in the file `homo_sapiens.104.main.Chr.fa.fai` is needed. 
The output files are fed into the following step of biological analysis of this data. 

Click here for more information to the [example Run](https://github.com/loosolab/Datenanalyse-2021/blob/wp4/wp4/Example%20Case/Example%20Run.md). 

### Biological Analysis
This code is found in the script `Biological_approaches.R`. The research questions are answered as well as a cicero connection plot is created. 
Click here for more information to the [biological Analysis](https://github.com/loosolab/Datenanalyse-2021/blob/wp4/wp4/Example%20Case/Example%20Run.md). 