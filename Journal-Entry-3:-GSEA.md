# Objective
* Use GSEA to conduct a Preranked Gene Set Enrichment Analysis on a list of mesenchymal and immunoreactive ovarian cancer subtypes.
# Procedure
* Read GSEA Docker link about using GSEA with R. 
* Download GSEA Java GUI Version (v.4.2.3)
* Download Mesenchyman vs Immuno rank file & Human_GOBP_AllPathways_no_GO_iea_March_01_2022_symbol.gmt From the [Baderlab website](http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/)
* Load Data into GSEA.
* Select "Run GSEAPreranked"
* Input gene set, list of Genes, max/min dataset size.
* Select No_Collapse option.

# Results
1. Explain the reasons for using each of the above parameters.
* Rank File & Baderlab dataset file - This is a ranked file of the genes which we will be running the GSEA on, and the datasets which we will be using for our analysis it is essential for the analysis.
* Maximum Geneset Size: 200 - The maximum geneset size is set to eliminate very large genesets which may not be useful for the annotation and analysis that we are doing on our gene set.
* Minimum Geneset Size: 15 - Raising the minimum geneset size, allows us to eliminate geneset with sizes that are too small which may not be specific or useful for the analysis. 
* Gene Set Permutation - Gene set permutation is used because we are using a ranked list of genes rather 

2. What is the top gene set returned for the Mesenchymal seb type? What is the top gene set returned for the Immunoreactive subtype?
* The top gene set returned for the Mesenchymal sub-type is "`HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION`" and the top gene set returned for the Immunoreactive subtype is "`HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE`"

||Mesenchymal TopGS|Immunoreactive TopGS|
|---|---|---|
|PValue|0.0|0.0|
|ES|0.8629147|-0.857996|
|NES|2.5378013|-2.958793|
|FDR|0.0|0.0|
|# Genes in Leading Edge|144|80|
|Top Gene|[FBN1](https://useast.ensembl.org/Homo_sapiens/Gene/Summary?db=core;g=ENSG00000166147;r=15:48408313-48645721)|[PROCR](https://useast.ensembl.org/Homo_sapiens/Gene/Summary?db=core;g=ENSG00000101000;r=20:35172072-35216240)|

# References: 

> Subramanian A, Tamayo P, Mootha VK, Mukherjee S, Ebert BL, Gillette MA, Paulovich A, Pomeroy SL, Golub TR, Lander ES, Mesirov JP. Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proc Natl Acad Sci U S A. 2005 Oct 25;102(43):15545-50. doi: 10.1073/pnas.0506580102. Epub 2005 Sep 30.