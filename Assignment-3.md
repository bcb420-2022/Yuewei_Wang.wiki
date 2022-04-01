# Assignment 3: Data set Pathway and Network Analysis

## Objective
To recap previous assignments and perform non-thresholded pathway analysis by using the data that was created in Assignment #2.


<div class="time-estimate">
Time estimated:72 h; taken  h; date started: 2022-03-31; date completed: 2022-
</div>

## Progress

#### 1. Recap Assignment 1 & 2:

* Assignment 1:

    * Load the necessary packages for assignment 1: GEOmetadb, knitr, edgeR

    * Briefly summarized the procedure of normalization and generated the density plots from assignment 1. Re-zoomed in the code of normalization for the saved file (gata3_cleaned_mapped_data.rds) from assignment 1. 


    * Introduced how to save the final coverage of assignment 1 (gata3_cleaned_normalized.rds).

    * More detailed information is in [Assignment 1 page](https://github.com/bcb420-2022/Yuewei_Wang/wiki/Assignment-1).

* Assignment 2:

    * More detailed information is in [Assignment 2 page](https://github.com/bcb420-2022/Yuewei_Wang/wiki/Assignment-2).

***

#### 2. Non-thresholded Gene set Enrichment Analysis:

* Load the additional packages for assignment 3: [RCurl](https://cran.r-project.org/web/packages/RCurl/index.html)
* GSEA 4.2.3 software was the platform used. The procedure is similar as [journal entry 3](https://github.com/bcb420-2022/Yuewei_Wang/wiki/Journal-entry3-GSEA). The parameters are same but used more latest release database ([Human_GOBP_AllPathways_no_GO_iea_March_01_2022_symbol.gmt](http://download.baderlab.org/EM_Genesets/) as database,max=**200**, min=**15**, collapse=**non_collapse**). 

* I realized the scale of geneset size was not the same as in the task of assignment 2. So, the g:profiler query was performed again with the regulation of term size from 200 to 15, which could provide a more straightforward comparison between the threshold analysis and non-threshold analysis.
* 

***

#### 3. Visualize your Gene set Enrichment Analysis in Cytoscape:

* 

***

#### 4. Overall Interpretation:

* 

***

## Results:

* [Assignment 3 Rmd link]()

* [Assignment 3 html link]()

## Conclusion and outlook

* 

* Next: 

## Notes and References

Isserlin, R. (2021). Lecture 11: Cytoscape 101. BCB420 - Computational System Biology. Retrieved March 31, 2022

Isserlin, R. (2021). Lecture 11 & 12: Enrichment Map and other Cytoscape Apps. BCB420 - Computational System Biology. Retrieved March 31, 2022

Lee, B., Kroener, L. L., Xu, N., Wang, E. T., Banks, A., Williams, J., Goodarzi, M. O., Chen, Y.-der I., Tang, J., Wang, Y., Gangalapudi, V., &amp; Pisarska, M. D. (2016). Function and hormonal regulation of GATA3 in human first trimester placentation. Biology of reproduction. Retrieved February 07, 2022, from https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5178150/ 