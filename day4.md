# Day 4: Literature summary

Note: this paragraph started as a model written with AI help, and I adapted it

## Synthesis table

| Paper | Tissue | Samples | Method | Main finding |
|---|---|---|---|---|
| Koks et al. (long-read RNA-seq) | Whole blood | 145 individuals, PD patients and age-matched controls | Oxford Nanopore long-read RNA-seq; DGE, DEX, DTU and alternative splicing analysis with tools such as DRIMSeq, DEXSeq and stageR | PD patients showed widespread differences in alternative splicing and isoform usage, including in genes whose overall expression did not differ from controls |
| Shamir et al. (2017) | Whole blood | 523 individuals recruited; 486 sample profiles after preprocessing (205 PD, 233 controls, 48 other neurodegenerative diseases) | Training, validation and independent test cohorts; batch-effect reduction; cross-validation; pathway enrichment | Reproducible 87-gene blood signature separating idiopathic PD from controls |
| Locascio et al. |Whole blood sample | About 500 PD patients and 363 controls  | Longitudinal measurement of SNCA transcript levels, with follow-up  | Lower SNCA transcript levels in blood associated with early-stage PD |
| Guo et al. | Blood and brain (substantia nigra) | 9 public GEO datasets, 309 controls and 308 PD, plus a private Qilu cohort | limma (p < 0.01), WGCNA (Braak-stage module), 9-gene model, immune infiltration, validation in blood | PLOD3 and LRRN3 proposed as candidate blood biomarkers, associated with immune infiltration in the substantia nigra |


## Paragraph
Peripheral blood is a less invasive alternative to brain tissue for finding biomarkers of Parkinson's disease (PD), and several studies have examined its gene expression from different angles. Shamir et al. (2017) identified an 87-gene whole-blood signature that separated idiopathic PD patients from controls in both a validation and an independent test cohort. Locascio et al. reported that lower SNCA transcript levels in blood were associated with early-stage PD. A long-read sequencing study of 145 individuals found widespread differences in alternative splicing and isoform usage in PD, including in genes whose overall expression did not differ from controls. Guo et al. combined public blood and brain datasets and proposed PLOD3 and LRRN3 as candidate blood biomarkers, linked to immune infiltration in the substantia nigra. However, these studies differ in design, data and methods, and most rely on whole blood, so the contribution of specific cell types such as PBMCs remains unclear.

## To verify

- Paper 1 (long-read RNA-seq): confirm the first author and publication year, and whether the study includes GBA1 and LRRK2 mutation carriers
- Paper 3 (Locascio): confirm the number of PD patients versus controls (about 500 and 363), the type of blood sample, and the length of follow-up
- Paper 3: check whether neuroimaging was used to confirm early-stage PD, since the title mentions it
- Paper 4 (Guo): find the size of the private Qilu validation cohort, and where the number 58 comes from
- Paper 4: confirm how PLOD3 and LRRN3 were validated in blood
- Paper 4: check how blood and brain datasets were handled (analysed separately or pooled), and whether the DEG p-value cutoff was FDR-adjusted
- Publication years for papers 1, 3 and 4 (only Shamir et al., 2017 is confirmed)
- Check that "most studies rely on whole blood" holds for all four papers before using it in the paragraph
