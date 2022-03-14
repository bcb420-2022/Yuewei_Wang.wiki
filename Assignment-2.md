# Assignment 2: Differential Gene expression and Preliminary ORA

## Objective
To recap assignment 1 and perform differential gene expression analysis and thresholded over-representation analysis for assignment 2.


<div class="time-estimate">
Time estimated:72 h; taken 72 h; date started: 2022-03-09; date completed: 2022-03-11
</div>

## Progress

#### 1. Recap Assignment 1:

* Load the necessary packages for assignment 1: GEOmetadb, knitr, edgeR

* Briefly summarized the procedure of normalization and generated the density plots from assignment 1. Re-zoomed in the code of normalization for the saved file (gata3_cleaned_mapped_data.rds) from assignment 1. 


* Introduced how to save the final coverage of assignment 1 (gata3_cleaned_normalized.rds).

* More detailed information is in [Assignment 1 page](https://github.com/bcb420-2022/Yuewei_Wang/wiki/Assignment-1).

***

#### 2. Load Data and Perform Differential Gene Expression:

* Load the additional packages for assignment 2: [ComplexHeatmap](https://jokergoo.github.io/ComplexHeatmap-reference/book/)
* Constructed sample type table for generating different models. There were two columns in the sample table: cell type (control or testing) and sample type (from which patient).
* Load the cleaned, mapped, and normalized data from assignment 1:  _gata3_cleaned_mapped_data.rds_
* Used `ComplexHeatmap` package to create an initial heat map visualization of all data. Generally, the clustering appeared regarding the cell type grouping. But, we still need to apply the model to have a better visualization of differentially expressed genes (DEGs).
* Revisited the MDS plots from assignment 1. Here, the additional version of grouping (different samples type) was applied.
* Based on the MDS plots, two models were built: **cell type model** and **patient model**.
* Performed **limma** analysis using Benjamini–Hochberg testing for both models and compared.
* Performed **edgeR** analysis using Quasi-likelihood test, and compare the results with limma method generated results.
* Generated Volcano plots and the heat maps of top hits from those two methods.

***

#### 3. Thresholded over-representation analysis:

* Used **edgeR** generated thresholded results to perform the later tasks. The threshold used was **0.05**. The reason was explained in the result section.

* Saved generated thresholded gene lists in the directory of `./data`:

    * `gata3_upregulated_genes.txt`
    * `gata3_downregulated_genes.txt`
    * `gata3_ranked_genelist.txt` 

* Used **g:profiler** annotation data tool to query those above gene lists:

    * resources: GO biological process, Reactome, and WikiPathways.
    * Advanced options: Benjamini–Hochberg FDR, 0.05 threldshold.

***

#### 4. Overall Interpretation:

* Extracted the DEGs list from the original study and compared the genes with my results.
* Explored more papers to support the query results.

***

## Results:

* [Assignment 2 Rmd link](https://github.com/bcb420-2022/Yuewei_Wang/blob/main/A2_YueweiWang.Rmd)

* [Assignment 2 html link](https://github.com/bcb420-2022/Yuewei_Wang/blob/main/A2_YueweiWang.html)

## Conclusion and outlook

* Although the generated thresholded genes lists from assignment 2 were not identically as the original paper, no incorrectly classified genes appeared in the result. Around 68% and 78% of genes in original DEGs lists are present in my result, which is not too bad. Using the edgeR method might be one of the reasons that having missing DEGs. But limma method generated thousands of DEGs which might contain false positives. Here I will still use the edgeR QLF result since it is designed for RNASeq. I will correct the code if I made an improper decision.

* Next: Continue to handle the DEGs with the later assignments. Fix any improper command if necessary.

## Notes and References

Gu, Z. (2016) Complex heatmaps reveal patterns and correlations in multidimensional genomic data. DOI: 10.1093/bioinformatics/btw313

Isserlin, R. (2021). Lecture 6: Differential Expression. BCB420 - Computational System Biology. Retrieved March 09, 2022

Isserlin, R. (2021). Lecture 7: Annotation Dataset and Intro to Pathway analysis. BCB420 - Computational System Biology. Retrieved March 09, 2022

Lee, B., Kroener, L. L., Xu, N., Wang, E. T., Banks, A., Williams, J., Goodarzi, M. O., Chen, Y.-der I., Tang, J., Wang, Y., Gangalapudi, V., &amp; Pisarska, M. D. (2016). Function and hormonal regulation of GATA3 in human first trimester placentation. Biology of reproduction. Retrieved February 07, 2022, from https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5178150/ 