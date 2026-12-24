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

## To verify
- Whether the Clariom S array has probes for PLOD3 and LRRN3
- The gene "MDX1" from my notes: check the spelling in the abstract
- PubMed search: has anyone tested PLOD3/LRRN3 or the Shamir signature in this dataset?
- Check the DEG cutoffs and cross-validation details against the paper's Methods

## Next
- Finalise the question, hypothesis, objectives and methods outline
- Fill in the remaining proposal sections
