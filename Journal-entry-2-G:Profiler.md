# G:Profiler

## Objective
To run g:profiler enrichment analysis with given genes list as well as multiple parameters and finish homework assignment 2.

<div class="time-estimate">
Time estimated: 2h; taken:  h; date started: 2022-03-02; date completed: 2022-
</div>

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

   * Wiki pathways: remained as before.

**5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?**
  
* 

**6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?**

* 

## Reference

1. Uku Raudvere, Liis Kolberg, Ivan Kuzmin, Tambet Arak, Priit Adler, Hedi Peterson, Jaak Vilo: g:Profiler: a web server for functional enrichment analysis and conversions of gene lists (2019 update) Nucleic Acids Research 2019; doi:10.1093/nar/gkz369