# Day 6: Analysis Plan

## Research question
Which genes and pathways differ in blood cells (PBMCs) between untreated Parkinson's patients and healthy people in GSE290333, and do they overlap with findings from earlier blood studies?

## Data
- Dataset: GSE290333, PBMCs from newly diagnosed, drug-naive PD patients and healthy controls, Affymetrix Clariom S microarray
- Sample size: 23 PD and 16 controls recruited; 38 samples after quality control (one removed)
- Original paper: Navarrete et al. (PMID 41038741) [copy the full title from PubMed]
- Metadata available: [open a few samples on the GEO page and list the characteristics you see, e.g. age, sex]

## Analysis steps
1. Download the data and check the metadata
2. Quality control (PCA, boxplots, outlier check)
3. Differential expression with limma
4. Cutoffs: try adj. p < 0.1 (as in the paper) and adj. p < 0.05, with |log2FC| > 0.5
5. Functional enrichment (GO and KEGG) on the differentially expressed genes
6. Compare my gene list with the paper's list of 22 genes
7. Check these genes in a larger blood dataset (GSE99039)

## Expected limitations
- Only about 38 samples, so results are a first clue, not proof
- Different platform and cohort in the validation dataset, so I compare gene direction, not raw values

## Gene list check
- The 22 differentially expressed genes (18 up, 4 down in PD) appear in Fig. 4 of Navarrete et al. I checked the figure against the list I found, and they match.
- The authors' cutoffs: adjusted p < 0.1 and |log2 fold change| > 0.5.
- Top upregulated genes include DEFA1, DEFA1B, DEFA3 and LTF, which are mostly produced by neutrophils. Idea to check later: does this agree with the neutrophil differences in Huang et al. 2021?
- A few controls cluster with patients in the heatmap, so the separation is imperfect.

## My own addition (planned)
- Run my own comparison and see whether I get the same genes
- Try a stricter cutoff and report what changes
- Check the genes in GSE99039

## Reproducibility
- Tools: R (GEOquery, limma, clusterProfiler)
- Repo structure: data, scripts, results, figures, README
