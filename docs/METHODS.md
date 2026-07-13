# Methods

Full narrative methods are in `report/report.pdf` (§3, §5–7). This is a condensed reference.

## 1. Splicing → protein → survival (TCGA-LIHC)
- **PSI:** TCGA SpliceSeq, 7 event classes; QC = PSI in ≥75% samples & non-trivial variance → 23,910 events; 23,909 testable for survival (370 patients, 130 OS deaths).
- **Splicing↔protein (cis):** each event matched to its own gene's RPPA total-protein antibody (curated alias map); Spearman ρ over patients with both; Benjamini–Hochberg FDR.
- **Survival:** per-event Cox PH on OS, PSI standardized per SD (HR per SD); FDR across all events; top events also KM (median split, log-rank) + stage/age-adjusted Cox.
- **Cross-cohort validation:** for top TCGA splicing genes, test whether the CHCC-HBV deep-proteome protein associates with CHCC OS (Cox per SD, FDR); ENSG→symbol via Ensembl BioMart.
- **Integrated ranking:** evidence tiers = number of axes satisfied (splicing–survival FDR<0.05; splicing–protein FDR<0.05; CHCC protein–survival FDR<0.10).

## 2. Independent tumor-vs-normal differential splicing
Design: 371 tumor + 50 adjacent-normal (all 50 paired to a same-patient tumor).
- **SUPPA2:** events generated from GENCODE v23 (SE/SS/RI/MX/FL, strict); PSI per event from Toil transcript TPM (linearized from log2); paired Wilcoxon tumor vs its 50 paired normals; significant at **FDR<0.05 & |ΔPSI|>0.1**.
- **LeafCutter:** recount3 junctions filtered (≥30 reads, ≥10 samples), de novo clustering (max intron 100 kb; drop introns <0.1% of cluster reads); Dirichlet-multinomial differential splicing; same significance thresholds. LeafCutter cannot call retained introns (junction-based).
- **Comparison:** gene-level detection overlap; hypergeometric enrichment; by event class. **Only detection concordance is reported, not ΔPSI sign** (the two methods use different PSI definitions).

## 3. Coordinate-exact survival and expression
- **Coordinate-exact survival:** for the 90 concordant genes, survival Cox run **directly on SUPPA2 PSI** of the coordinate-defined significant events — the differentially-spliced event is the survival-tested event by construction. (TCGA SpliceSeq uses internal exon numbering with no genomic coordinates, so it cannot be coordinate-matched.)
- **Expression:** Toil transcript TPM summed to gene level; paired Wilcoxon tumor vs normal on the same 50 pairs. "Splicing-only" = no ≥1.5× significant expression change. This is a nonparametric test, not a DESeq2/edgeR count model; exact fold-changes would shift modestly under a count model.

## Reproducibility notes
- Analyses executed in Python (lifelines, scipy, statsmodels, pandas, matplotlib) and R (recount3, LeafCutter).
- Every figure was rendered with an automated text-overlap check.
- Result tables in `tables/` are the machine-readable record; the report embeds the figures.
