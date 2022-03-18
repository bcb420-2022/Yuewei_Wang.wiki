# GSEA

## Objective
To perform a GSEA preranked analysis for the given genes list with multiple parameters and finish homework assignment 3.

<div class="time-estimate">
Time estimated: 2h; taken: 1.5hr ; date started: 2022-03-17; date completed: 2022-03-17
</div>

## Progress

**1. Download software and files:**

* [GSEA download](https://www.gsea-msigdb.org/gsea/downloads.jsp)
* [mesenchymal vs immuno rank file](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
* genesets from [the baderlab geneset](http://download.baderlab.org/EM_Genesets/) collection from **March 1, 2021** containing **GO biological process**, **no IEA and pathways**. 

  * [Human_GOBP_AllPathways_no_GO_iea_March_01_2021_symbol.gmt](http://download.baderlab.org/EM_Genesets/March_01_2021/Human/symbol/Human_GOBP_AllPathways_no_GO_iea_March_01_2021_symbol.gmt)

**2. GSEA preranked parameters:**
* maximum geneset size of **200**
* minimum geneset size of **15**
* gene set permutation
* collapse/remap tp gene symbol: no collapse

## Results

**1. Explain the reasons for using each of the above parameters.**

* maximum geneset size of 200: for having more specific meaningful pathways instead of involving unnecessary pathways in the analysis.
* minimum geneset size of 15 (also the default value): for avoiding the extremely small values.
* gene set permutation: since the dataset is ranked list instead of the phenotype list.
* no collapse: avoid running error. Also, it is recommended parameter setting for the ranked gene list with unique human gene symbols already in the specification ([GSEAPreranked Page](https://www.gsea-msigdb.org/gsea/doc/GSEAUserGuideFrame.html)). 


**2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype?** 
* Mesenchymal subtype: HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
* Immunoreactive subtype: HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE

    **For each of the genesets answer the below questions:**

* What is its pvalue, ES, NES and FDR associated with it.
  * Mesenchymal subtype: pvalue = 0.000, ES = 0.86, NES = 2.58 and FDR = 0.000
  * Immunoreactive subtype: pvalue = 0.000, ES = -0.86, NES = -2.92 and FDR = 0.000

* How many genes in its leading edge?
  * Mesenchymal subtype: 145
  * Immunoreactive subtype: 79

* What is the top gene associated with this geneset.
  * Mesenchymal subtype: FBN1
  * Immunoreactive subtype: PROCR

## Reference
1. Subramanian A, Tamayo P, Mootha VK, Mukherjee S, Ebert BL, Gillette MA, Paulovich A, Pomeroy SL, Golub TR, Lander ES, Mesirov JP. Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proc Natl Acad Sci U S A. 2005 Oct 25;102(43):15545-50. doi: 10.1073/pnas.0506580102. Epub 2005 Sep 30. PMID: 16199517; PMCID: PMC1239896.