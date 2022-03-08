# Objective
* Use G:Profiler to run an enrichment analysis on the given gene list.
# Procedure
* Visit G:Profiler Web Page.
* Select GO Biological Processes, Reactome and Wiki Pathways under the "data sources" tab.
* Change the "Significance Threshold" option in the "Advanced Options tab to "Benjamini-Hochberg FDR"
* Altered the gene size option and observed the affects on the results.
# Results
1. What is the top term returned in each data source? 
| Data Source | Top Term|
|---|---|
| GO: Biological Processes | Immune System Process|
| Reactome | Immune System|
| Wiki Pathways | TYROBP Causal Network in Microqlia|

2. 3. How many genes are in each of the above genesets returned? How many genes from our query are found in the above genesets?
||#Genes in Term (2.)|Genes from query found in dataset.|
|---|---|---|
|GO: Biological Pathways|2748|287|
|Reactome|2041|218| 
|Wiki Pathways|63|27|
* This database was published in Nucleic Acid Res. (2020).
> The Alliance of Genome Resources: Building a Modern Data Ecosystem for Model Organism Databases. 2019. The Alliance of Genome Resources Consortium. Genetics. doi: 10.1534/genetics.119.302523. PMID: 31796553;  PMCID: PMC6893393.
4. Change G:Profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?
* Yes there was a change in the results: The top terms from each source are as follows:
| Data Source | Top Term|
|---|---|
| GO: Biological Processes | Antigen Processing & Presentation|
| Reactome | Immune System|
| Wiki Pathways | TYROBP Causal Network in Microqlia|

4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)
* The data can be accessed via their web portal [https://www.alliancegenome.org/ Alliance of Genome Resources]
5. How is the data formatted and released? Does it exist in some sort of standard file format?
* Data is formatted in .tsx .txt and .json formats. 
6. What identifiers are associated with these annotations?
* Gene symbols and GO Terms are among some of the identifiers that can be used to search for genes in this database.