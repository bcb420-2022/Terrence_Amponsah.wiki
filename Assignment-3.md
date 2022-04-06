# Objective
* Perform non-thresholded pathway analysis on ranked gene list from Assn. 2.
* Visualize results with cytoscape + EnrichmentMap.

# Procedure
* Started by using GSEA to perform the analysis and using the GSEA GUI to connect with Cytoscape to visualize. 
* Attempted RStudio (docker) communication with Cytoscape (did not work :(( Took lots of time 😢)
* Moved back to Cytoscape and used the AutoAnnotate app to create auto annotations for the Enrichment Map. 
* Attempted to use the GUI feature to download from baderlab directly to the Cytoscape UI (workaround: direct download using reported error link)
* Loaded Transcription Factors, DrugBank_all, and miRs geneset gmt files into Cytoscape.
* Created export image files of enrichment map. 
* Used autoannotate cytoscape app to annotate network and create themes. 
* Collapsed themes to create theme network.
* Analyzed 'mrna translation trna' theme.
* Uploaded the .Rmd, .html, .

# Results
Can be seen in the A3_TerrenceAmponsah.Rmd file.

# References: 

> Subramanian A, Tamayo P, Mootha VK, Mukherjee S, Ebert BL, Gillette MA, Paulovich A, Pomeroy SL, Golub TR, Lander ES, Mesirov JP. Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proc Natl Acad Sci U S A. 2005 Oct 25;102(43):15545-50. doi: 10.1073/pnas.0506580102. Epub 2005 Sep 30.

> Uku Raudvere, Liis Kolberg, Ivan Kuzmin, Tambet Arak, Priit Adler, Hedi Peterson, Jaak Vilo: g:Profiler: a web server for functional enrichment analysis and conversions of gene lists (2019 update) Nucleic Acids Research 2019; doi:10.1093/nar/gkz369 [PDF].

> Suppli MP, Rigbolt KTG, Veidal SS, Heebøll S et al. Hepatic transcriptome signatures in patients with varying degrees of nonalcoholic fatty liver disease compared with healthy normal-weight individuals. Am J Physiol Gastrointest Liver Physiol 2019 Apr 1;316(4):G462-G472. PMID: 30653341

> Shannon, P., Markiel, A., Ozier, O., Baliga, N. S., Wang, J. T., Ramage, D., … Ideker, T. (2003). Cytoscape: a software environment for integrated models of biomolecular interaction networks. Genome Research, 13(11), 2498–2504.

> Enrichment Map: A Network-Based Method for Gene-Set Enrichment Visualization and Interpretation
Merico D, Isserlin R, Stueker O, Emili A, Bader GD
PLoS One. 2010 Nov 15;5(11):e13984.