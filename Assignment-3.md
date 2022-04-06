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

# Results
Can be seen in the A3_TerrenceAmponsah.Rmd file.

# References: 

> Subramanian A, Tamayo P, Mootha VK, Mukherjee S, Ebert BL, Gillette MA, Paulovich A, Pomeroy SL, Golub TR, Lander ES, Mesirov JP. Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proc Natl Acad Sci U S A. 2005 Oct 25;102(43):15545-50. doi: 10.1073/pnas.0506580102. Epub 2005 Sep 30.

> G:PROFILER

> DATASET

> Cytoscape

> EM