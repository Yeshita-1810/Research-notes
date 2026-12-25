# Day 5: Dataset and research question (in progress)

## Dataset: GSE290333
- Tissue: PBMCs (lymphocytes, monocytes, dendritic cells)
- Patients: de novo, drug-naive, sporadic PD, early stage (Hoehn and Yahr I-II), no family history
- Controls: healthy, age- and sex-matched
- Recruited from two hospitals in Spain
- Platform: Affymetrix Clariom S Array (GPL23159)
- Samples: 38 after quality control (22 PD, 16 controls); one sample excluded at QC
- Original preprocessing: RMA normalisation, low-expression filtering, 18,091 probes
- Associated paper: Navarrete et al., Neurotherapeutics 2025 (PMID 41038741)

## Associated paper: what it did and found
- Whole-transcriptome analysis of PBMCs found differentially expressed genes (DEGs)
- Some DEGs have immune-related functions (for example CHI3L1, FAM198B, ID3, PROK2)
- GSEA found changes in immune pathways, including IL-6/JAK/STAT3 signalling
- Cross-validated against two whole-blood datasets, with moderate to high correlation in expression patterns
- Authors report robust and reproducible transcriptional changes in PBMCs at early-stage PD

## How they did it
- Tool: limma, with sex as a covariate
- DEG cutoff: FDR-adjusted p < 0.1 and |log2FC| > 0.5
- Result: 23 probes mapping to 22 DEGs
- Cross-validation datasets:
  - Craig et al. 2021 (PPMI cohort): whole-blood RNA-seq, n = 1,599
  - Calligaris et al. 2015 (GSE72267): whole-blood microarray, early-stage drug-naive PD

## Draft research question (to finalise)
Are candidate blood biomarkers from earlier PD studies (PLOD3 and LRRN3 from Guo et al., and the 87-gene signature from Shamir et al.) differentially expressed in PBMCs from de novo, drug-naive PD patients?

## Draft objectives (to finalise)
1. Reproduce the original limma analysis on GSE290333 and compare with the 22 reported DEGs
2. Test the candidate genes for differential expression, with correction across that short list
3. Compare the direction of change with GSE99039 and GSE72267

## Limitations (so far)
- Small sample (38), one cohort, one platform
- Original study used a lenient FDR threshold (< 0.1)
- Clariom S may not include probes for every candidate gene
  
 ## Resolved 
- Confirmed: PLOD3 and LRRN3 both have probes on GPL23159

## Original code (found on GitHub)
- Repository: mguillotfer/parkinson-microarray-analysis
- Scripts, in order: 01 load data, 02 normalise and filter, 03 differential expression, 04 GSEA and CIBERSORTx input, 05 comparison with other studies
- Script 02: RMA normalisation, then removes probes with no gene annotation, then keeps probes with expression > 4 (log2) in at least 16 samples; result is 18,091 probes
- Script 03: limma with Condition + Sex, FDR adjustment, volcano plot and heatmap
- Licence: not checked yet

## To verify (updated)
- Do the PLOD3 and LRRN3 probes pass the filter above? (needs the data)
- Where is matrix_dir defined? (probably script 01)
- Does the repository have a LICENSE file? (check README)
- PubMed searches: GSE290333; PLOD3 LRRN3 Parkinson PBMC; PLOD3 Parkinson peripheral blood mononuclear cells
