# Data sources

All data used in this project are publicly available and open. No controlled-access data (e.g. dbGaP raw BAMs) were used.

## Cohorts

### TCGA-LIHC (primary integrated cohort)
- **Splicing (PSI):** TCGA SpliceSeq (MD Anderson Bioinformatics), all 7 event classes, LIHC tissue, ≥75% samples-with-value filter.
- **Survival:** UCSC Xena PanCanAtlas curated survival table (Liu et al., *Cell* 2018), OS/PFI/DSS.
- **Protein (RPPA):** UCSC Xena PanCanAtlas RPPA matrix.
- **Clinical/study metadata:** cBioPortal study `lihc_tcga_pan_can_atlas_2018`.
- **Transcript TPM (for SUPPA2):** UC Santa Cruz **Toil** recompute (`tcga_Kallisto_tpm`), kallisto quantification against GENCODE v23.
- **Junction counts (for LeafCutter):** **recount3** LIHC exon-exon junction RangedSummarizedExperiment.

### CHCC-HBV (deep-proteome validation cohort)
- Gao et al., *Cell* 2019, "Integrated Proteogenomic Characterization of HBV-Related Hepatocellular Carcinoma" (**PMID 31585088**).
- Deep MS proteome (~11,000 proteins) and per-patient survival from the paper's supplementary Table S1 (mmc1.xlsx).
- Harmonized RNA/proteome matrices additionally from the CPTAC Pan-Cancer reprocessing, **Zenodo record 14553766** (DOI 10.5281/zenodo.14553766).

## Annotation
- **GENCODE v23** (GTF) — transcript/gene models and exon coordinates.
- **Ensembl REST** — exon identity, transcript ranks, VEP protein mapping.
- **UniProt P02751** — fibronectin (FN1) domain annotation (IIICS/V region).

## Tools
- **SUPPA2** (github.com/comprna/SUPPA) — event generation and PSI from transcript TPM.
- **LeafCutter** — junction-based de novo splicing clusters and differential splicing.
- **Python:** lifelines, scipy, statsmodels, pandas, matplotlib.
- **R:** recount3.

## Data-rights note
CHCC-HBV supplementary data are used here only to compute derived summary statistics (gene-level protein–survival associations). Raw supplementary tables are redistributed by the original publisher, not in this repository.
