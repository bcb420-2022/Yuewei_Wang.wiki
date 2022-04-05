# Assignment 3: Data set Pathway and Network Analysis

## Objective
To recap previous assignments and perform non-thresholded pathway analysis by using the data that was created in Assignment #2.


<div class="time-estimate">
Time estimated:72 h; taken 72 h; date started: 2022-03-31; date completed: 2022-04-03
</div>

## Progress

#### 1. Recap Assignment 1 & 2:

* Assignment 1:

    * Briefly summarized the procedure of normalization and generated the density plots from assignment 1. Re-zoomed in the code of normalization for the saved file (gata3_cleaned_mapped_data.rds) from assignment 1. 


    * Introduced how to save the final coverage of assignment 1 (gata3_cleaned_normalized.rds).

    * More detailed information is in [Assignment 1 page](https://github.com/bcb420-2022/Yuewei_Wang/wiki/Assignment-1).

* Assignment 2:

    * Briefly guided the steps of generating models, conducting the differential expressed genes analysis by using the threshold method and the set up of g:profiler query.

    * More detailed information is in [Assignment 2 page](https://github.com/bcb420-2022/Yuewei_Wang/wiki/Assignment-2).

***

#### 2. Non-thresholded Gene set Enrichment Analysis:

* Load the additional packages for assignment 3: [RCurl](https://cran.r-project.org/web/packages/RCurl/index.html)
* GSEA 4.2.3 software was the platform used. The procedure is similar as [journal entry 3](https://github.com/bcb420-2022/Yuewei_Wang/wiki/Journal-entry3-GSEA). The parameters are same but used more latest release database ([Human_GOBP_AllPathways_no_GO_iea_March_01_2022_symbol.gmt](http://download.baderlab.org/EM_Genesets/) as database,max=**200**, min=**15**, collapse=**non_collapse**). 

* I realized the scale of geneset size was not the same as in the task of assignment 2. So, the g:profiler query was performed again with the regulation of term size from 200 to 15, which could provide a more straightforward comparison between the threshold analysis and non-threshold analysis.

* Performed non-threshold GSEA for the ranked gene list obtained from assignment 2 (`gata3_ranked_genelist.txt`). Set up parameters to regulate the range of geneset size, etc. The parameter configuration is same as the homework assignment 3.
  * Collapse = No_Collapse
  * max gene set size = 200
  * min gene set size = 15

* Compared the top genesets retrieved from GSEA to the results from g:profiler (threshold-methods). The two results have some correlation but not identical top hits. 

***

#### 3. Visualize your Gene set Enrichment Analysis in Cytoscape:

* Download Cytoscape software, EnrichmentMap and AutoAnnotate plugins to perform the network construction. The App Manager plugin was used in the installation of these plugins, which is faster and more convenient. 

* The default FDR (0.1) was used in the enrichment map setting. I additionally modified the p-value cutoff to 0.05. 186 nodes and 496 edges are displayed on the network. 

* The annotation was set by using the default MCL cluster algorithm, no other modifications were made. The option of _create singleton clusters_ and _layout network to prevent cluster overlap_ was found later and used. These two options allowed a better presentation of the graph.

* The publication-ready figure had more spreading displaying within the major themes clusters, which is for a clear view of individual pathways. 

* Finding evidence to support the results of my enrichment analysis was quite challenging for me. There are not many papers related to GATA3 data in terms of hormone regulation, and I was unable to find direct evidence between the top hit genes and GATA3. I eventually found indirect evidence for one of the top genes with its mechanism related to human trophoblast cells activities in the original paper.

***

#### 4. Dark Matter

* I choose the option of dark matter in the last task since it could provide some guides information for the potential analyses later. 

* The FDR was set to 0.001 as the class demo. 

* I observed genes with no annotation and genes annotated but not in the enrichment results.

***

## Results:

* [Assignment 3 Rmd link](https://github.com/bcb420-2022/Yuewei_Wang/blob/main/A3_YueweiWang.Rmd)

* [Assignment 3 html link](https://github.com/bcb420-2022/Yuewei_Wang/blob/main/A3_YueweiWang.html)

## Conclusion and outlook

* Compared to the threshold method results, the non-threshold results are related to it but not identical. Although the top hit geneset from GSEA was not the same as from g:profiler, the several top hits still include several genesets from REACTOME or GO:BP. It is not too bad on dark matter as well. The number of genes with no annotation was not too much, which shows the effect of mapping and normalization. But, the genes not returned in enrichment results were in a really large portion. 

* Next: This is the last assignment in the project. Perhaps for better result interpretation in the non-threshold analysis, I should include the GO iea source in the dataset and check if the genes annotated but not in enrichment results were still in a similar amount.

## Notes and References

Isserlin, R. (2021). Lecture 11: Cytoscape 101. BCB420 - Computational System Biology. Retrieved March 31, 2022

Isserlin, R. (2021). Lecture 11 & 12: Enrichment Map and other Cytoscape Apps. BCB420 - Computational System Biology. Retrieved March 31, 2022

Lee, B., Kroener, L. L., Xu, N., Wang, E. T., Banks, A., Williams, J., Goodarzi, M. O., Chen, Y.-der I., Tang, J., Wang, Y., Gangalapudi, V., &amp; Pisarska, M. D. (2016). Function and hormonal regulation of GATA3 in human first trimester placentation. Biology of reproduction. Retrieved February 07, 2022, from https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5178150/ 