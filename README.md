# Systems Microbiology (UNIL): CRISPRi-seq analysis tutorial

Course materials for Systems Microbiology course to analyse a CRISPRi-seq chemogenetic screen in R. 
The tutorial walks through the full analysis of a *Streptococcus pneumoniae* D39V CRISPRi library screened with and without linezolid:

- data loading and quality checks (raw and normalized counts, heatmaps, PCA)
- differential enrichment analysis with DESeq2, including the condition × induction interaction
- volcano and scatter plots (static and interactive)
- KEGG pathway enrichment of hits with clusterProfiler and pathview
- exporting tables and figures

To run the analysis yourself, install the packages listed at the start of the tutorial. 
The KEGG pathway section needs an internet connection.

## Data
The data in this tutorial were reused from:
Sewgoolam B, Janssen AB, Martin LS, Rengifo-Gonzalez M, de Bakker V, Rozendal B, Cremers AJH, Veening J-W. A functional genetic landscape of antibiotic sensitivity across the pneumococcal pangenome reveals conserved and lineage-specific vulnerabilities. *bioRxiv* (2026). <https://doi.org/10.64898/2026.02.26.708248>