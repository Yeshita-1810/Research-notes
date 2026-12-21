Paper: Guo et al. - Identification of PLOD3 and LRRN3 as potential biomarkers for Parkinson's disease

Summary: Used public blood and brain expression data to build a 9-gene PD model
  and found PLOD3 and LRRN3 as blood biomarkers linked to immune infiltration in the substantia nigra.

Problem /gap: need reliable biomarkers for PD diagnosis

Data used: 9 GEO datasets (309 control, 308 PD; GSE99039 = about 71%) + private Qilu cohort

Methods / tools: limma (DEGs, p<0.01), WGCNA (Braak stage module), 9-gene model, enrichment, immune infiltration

Key findings:
  - 9-gene signature predicts PD risk
  - PLOD3 and LRRN3 validated as blood biomarkers
  - both correlate with immune infiltration in SN

Limitations:
  - DEG cutoff p<0.01 (unclear if FDR-adjusted)
  - mixes blood and brain datasets, mixed platforms
  - one dataset dominates the sample size
  - code only partly available on request; Qilu data restricted
  - immune link is correlational, mechanism untested

How it helps my project: blood-based biomarker workflow for PD, same disease and tissue family as my PBMC data

Questions I still have: AUC of the model? how was validation done? were blood and brain analysed separately?
