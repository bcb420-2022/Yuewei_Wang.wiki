# G:Profiler

## Objective
To run g:profiler enrichment analysis with given genes list as well as multiple parameters and finish homework assignment 2.

<div class="time-estimate">
Time estimated: 2h; taken:  2h; date started: 2022-03-02; date completed: 2022-03-03
</div>

## Progress

**1.g:Profiler:**

* Parameters selected: 

   * Advanced options : Significance threshold -> Benjamini-Hochberg FDR; All results;

   * Data Resources: Gene Ontology -> Go biologoical process; biological pathways -> Reactome and Wiki pathways

**2. Excel for query result in CSV file:**

* Filtered the rows contained *TFEC* and remove duplicates, collect their *'term_name'*.
## Results

**1. What is the top term returned in each data source?**

* Go biologoical process: immune response

* Reactome: Immune System

* Wiki pathways: Allograft Rejection

**2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)**

* Go biologoical process: 1888

* Reactome: 2041

* Wiki pathways: 88

**3. How many genes from our query are found in the above genesets?**

* Go biologoical process: 253

* Reactome: 221

* Wiki pathways: 32

**4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**
 
* Yes, the results changed into:

   * Go biologoical process: antigen processing and presentation (*127* genes are in the genesets, *45* genes are intersected with my query)

   * Reactome: Immunoregulatory interactions between a Lymphoid (*181* genes are in the genesets, *47* genes are intersected with my query)

   * Wiki pathways: remained the same as before.

**5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?**
  
* According to Shilpi et al. (2019), the 4 molecular subtypes are mesenchymal (M), immunoreactive (I), differentiated (D), and proliferative (P). I think this list is associated with the *immunoreactive* subtype since the above query results are more related to the immune aspect.

**6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?**

* In the term size of 0 to 10000, TFEC is associated with 74 terms including *response to stimulus*, *response to stress*, *cellular response to stimulus*, *positive regulation of biological process*, *positive regulation of cellular process*, etc.

* In the term size of 5 to 200, no term is related to TFEC.

## Reference

1. Uku Raudvere, Liis Kolberg, Ivan Kuzmin, Tambet Arak, Priit Adler, Hedi Peterson, Jaak Vilo. g:Profiler: a web server for functional enrichment analysis and conversions of gene lists (2019 update) Nucleic Acids Research 2019; doi:10.1093/nar/gkz369

2. Arunima Shilpi, Manoj Kandpal, Yanrong Ji, Brandon L. Seagle, Shohreh Shahabi, and Ramana V. Davuluri. Platform-Independent Classification System to Predict Molecular Subtypes of High-Grade Serous Ovarian Carcinoma. JCO Clinical Cancer Informatics. 2019 :3, 1-9