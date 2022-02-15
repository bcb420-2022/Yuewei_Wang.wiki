# Assignment 1: Data set selection and initial Processing

## Objective
To select an expression dataset interested and finish assignment 1 for cleaning data and normalization.


<div class="time-estimate">
Time estimated:72 h; taken  h; date started: 2022-02-07; date completed: 2022-
</div>

## Progress

#### 1. Select an Expression Data Set:

* Run the similar code as lecture 3 demo to query dataset from `GEOmetadb` about GATA3: 

    * SQL search keywords: `gpl.organism LIKE '%Homo sapiens%` for human gene; `gse.submission_date > '2015-01-01'` for more recent data; `gpl.technology LIKE '%high-throughput seq%` for high-throughput method.

    * Format regulation: select `$supplementary_file` in format of `txt` with title contains `count`.

    * Query results:

>       [1] "GSE72141_RNAseq.raw_counts_per_gene.txt.gz"                          
>       [2] "GSE72141_RNAseq.raw_counts_per_gene.txt.gz"                          
>       [3] "GSE72141_RNAseq.raw_counts_per_gene.txt.gz"                          
>       [4] "GSE85995_all_samples.counts.txt.gz"                                  
>       [5] "GSE99479_gene_counts_per_sample.RNA-seq_ProgesteroneTreatment.txt.gz"
>       [6] "GSE99479_gene_counts_per_sample.RNA-seq_ProgesteroneTreatment.txt.gz"
>       [7] "GSE122848_T47D_GATA3_variants_log2_norm_counts.txt.gz"               
>       [8] "GSE128458_readCounts.txt.gz"                                         
>       [9] "GSE151076_raw_counts_OE_T.txt.gz"  


* Dataset selection:

  * Candidates should have: 1. row count data; 2. at least 3 biologically replicates. 

  * Choice: **GSE85995** 
 [	Function and hormonal regulation of GATA3 in human first trimester placentation](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE85995)

* Read the paper of the dataset:

    * The study is investigating the hormonal effect of GATA3 in HTR8/SVneo cell trophoblast migration.
    * Hypothesis: GATA3 is hormonally regulated and plays an important functional role in trophoblast migration, invasion, and placentation.
    * Found 1: GATA3 expression was hormonally regulated by estradiol in HTR8/SVneo first trimester trophoblast cells. 
    * Found 2: GATA3 knockdown resulted in decreased HTR8/ SVneo cell migration and invasion compared with controls.

* Terms associated with the dataset:

    * Control (C): HTR8/SVneo cells transferred with scrambled siRNA
    * Testing condition (G): HTR8/SVneo cells transferred with GATA3 siRNA knockdown
    * Replication cycles : 3 
    * Samples : 6 in total (C1, C2, C3, G1, G2, G3)
    * Dimention of orginal data: 27791 rows (genes) with 7 columns (row identifier + 6 samples expression values)
    * Row identifiers: in format of `{_Ensembl ID_}.{_version_}_{_HGNC symbol_}`

***

### 2. Clean the data and map to HUGO symbols:

* Duplicate row identifiers: no duplicates
* Filter low count: n = 3 for CPM as recommendation in `edgeR` protocol, similar as lecture notes. Filtered out 12825 rows.
* Isolated gene identifiers out (Ensembl ID and HGNC symbol). 
* Used `biomaRt` package to map the genes via Ensembl ID first, then HGNC symbol. Cleaned the rows that failed on both queries and add the latest HGNC symbols for each kept row.
* All mapped HGNC symbols are unique, which makes the decision to exclude relatively simple.
* Final coverage: **12464** rows across 8 columns (original identifier, new added HGNC symbol, 6 samples expression values) 

***

### 3. Apply Normalization:

* Pre-normalization:

    * Density plot: Normal distribution in general; variation occurs on peak and edge.

* TMM normalization:

    * Used `edgeR` package to perform TMM method, similar code as lecture 4 demo.

* Post-normalization:

    * Density plot: no significant change. The plot remains normal distribution. Some variations have been improved.
    * MDS plot: the distance between similar expression samples was reduced after the normalization.

***

### Results:

* [Assignment 1 Rmd link](https://github.com/bcb420-2022/Yuewei_Wang/blob/5cc740ded7cfd3b837f261551ddc337a4b8a1c2a/A1.Rmd)

* [Assignment 1 html link](https://github.com/bcb420-2022/Yuewei_Wang/blob/5cc740ded7cfd3b837f261551ddc337a4b8a1c2a/A1.html)

## Conclusion and outlook

* The cleaning process is critical to reject outliers and duplicates of datasets. For the datasets with more than one gene identifier (like my selected dataset), multi-pathway verification might contribute to the mapping, avoiding over-filtered or deleting thus damaging the dataset. Normalization allows avoiding the scale variation among expression values. Fortunately, my final coverage dataset displayed a relatively standard normal distribution overall. No obvious variations were needed to fix.

* Next: Continue to handle the dataset with the later assignments. Fix any improper command if necessary.

## Notes and References

Isserlin, R. (2021). Lecture 3: Different Platforms for measuring Expression Datameasuring Expression Data. BCB420 - Computational System Biology. Retrieved February 07, 2022

Isserlin, R. (2021). Lecture 3: Finding Expression Data. BCB420 - Computational System Biology. Retrieved February 07, 2022

Isserlin, R. (2021). Lecture 4: Exploring the data and basics of Normalization. BCB420 - Computational System Biology. Retrieved February 12, 2022.

Isserlin, R. (2021). Lecture 5: Data exploration and Identifier mapping. BCB420 - Computational System Biology. Retrieved February 14, 2022.

Lee, B., Kroener, L. L., Xu, N., Wang, E. T., Banks, A., Williams, J., Goodarzi, M. O., Chen, Y.-der I., Tang, J., Wang, Y., Gangalapudi, V., &amp; Pisarska, M. D. (2016). Function and hormonal regulation of GATA3 in human first trimester placentation. Biology of reproduction. Retrieved February 07, 2022, from https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5178150/ 