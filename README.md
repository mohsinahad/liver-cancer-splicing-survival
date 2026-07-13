# Splicing → Proteome → Survival in Hepatocellular Carcinoma

Linking alternative-splicing profiles to matched protein abundance and patient survival in liver cancer, using public proteogenomic cohorts. Built with [Claude Science](https://www.anthropic.com) for the Researcher Track.

## What this project does

**Author:** Dr. Safiya Khurshid (sole author). **Built with:** Claude Science.
**Repository:** https://github.com/mohsinahad/liver-cancer-splicing-survival

Hepatocellular carcinoma (HCC) RNA is heavily alternatively spliced, but which splicing events matter for patient outcome — and whether they act at the isoform level rather than through total expression — is not systematically mapped. This project:

1. **Links splicing to protein and survival** in TCGA-LIHC (the only liver cohort with event-level splicing, protein, and survival in the *same* patients), and validates survival-associated genes at the protein level in the independent CHCC-HBV deep-proteome cohort.
2. **Independently re-quantifies tumor-vs-normal splicing** from raw RNA-seq with two orthogonal pipelines (SUPPA2 on Toil transcript TPM; LeafCutter on recount3 junctions), instead of trusting a single precomputed source, and compares them.
3. **Traces the signal to coordinate resolution** — running survival on the exact differentially-spliced events — and shows that a large fraction of prognostic splicing (including the lead gene **FN1**) occurs *without* a change in total gene expression, i.e. biology a conventional differential-expression analysis would miss.

## Headline findings

- **382 / 23,909** splicing events associate with overall survival in TCGA-LIHC (Cox, FDR<0.05); stage/age-adjusted.
- **18 genes** validate at the protein level in the independent CHCC-HBV deep proteome (13 splicing→survival + 5 splicing↔protein-correlation).
- Two independent reprocessings agree on **90 differentially spliced genes** (hypergeometric p = 1.9×10⁻¹³).
- **18 survival-defining genes** at coordinate resolution; **8 of them — including FN1 and CEACAM1 — are prognostic through isoform switch alone**, with no expression change.
- **FN1**: the survival-linked exon is the **IIICS/V oncofetal-fibronectin cassette** (192 bp, in-frame; higher inclusion → worse OS) — an uncrowded splice-switching-ASO target hypothesis.

## Impact — from dependency to independence

![From dependency to independence — a wet-lab PI runs the whole study herself, in days](figures/fig_dependency_independence.png)

This is normally a multi-person, multi-month effort: a bioinformatician to process the RNA-seq, a splicing specialist to run SUPPA2/LeafCutter, a biostatistician for the survival models, plus data-access and integration work — a serial chain where most of the calendar time is spent *waiting between handoffs*. Here a single wet-lab PI ran the entire study end-to-end. Three things changed:

- **Faster** — months of queues and handoffs collapsed into days; one person, start to finish.
- **Bolder** — two independent splicing pipelines cross-checked (90 concordant genes, p=1.9×10⁻¹³), a false lead caught and corrected (USO1, re-run at coordinate resolution), and two-cohort protein-level validation. Rigor a lone PI normally can't reach without a team.
- **Hers** — the domain expertise was always the scientist's own (cancer biology and RNA splicing). What changed is that acting on it no longer required a bioinformatics, splicing-methods, or biostatistics team. This is analysis she would not have taken on alone before.

*The traditional timeline is an estimate of elapsed calendar time — dominated by hiring, queuing and handoff latency, not compute. The Claude Science timeline is actual working time across sessions. Illustrative, not a benchmarked measurement.*

## Repository layout

```
report/     Full scientific report (Markdown + PDF, 20 pp, all figures embedded)
figures/    14 publication-styled analysis figures (PNG)
tables/     11 result tables (CSV) — full evidence trail from screen to coordinate-exact hits
docs/       Methods, data sources, and reproducibility notes
```

## Key deliverables

| File | What it is |
|---|---|
| `report/report.pdf` | The full writeup — start here |
| `tables/splicing_proteome_survival_ranked.csv` | Primary integrated table (382 events, all three evidence axes + tier) |
| `tables/diffsplice_combined_by_type.csv` | SUPPA2 vs LeafCutter method comparison, by event type |
| `tables/coordinate_exact_survival_90genes.csv` | Coordinate-exact survival across the 90 concordant genes |
| `tables/survival_defining_splicing_only.csv` | The 18 survival-defining genes, splicing-only flagged |

## Data & methods

All inputs are **public and open** (TCGA SpliceSeq, UCSC Xena PanCanAtlas, cBioPortal, Toil, recount3, GENCODE v23, Ensembl/UniProt, and Gao et al. *Cell* 2019 supplementary tables). No controlled-access data (e.g. dbGaP BAMs) were used. See [`docs/DATA_SOURCES.md`](docs/DATA_SOURCES.md) and [`docs/METHODS.md`](docs/METHODS.md).

## License

Released under the MIT License — see [`LICENSE`](LICENSE).

## Citation

Khurshid S. *Splicing → Proteome → Survival in Hepatocellular Carcinoma.* 2026. Please also cite the underlying data sources listed in `docs/DATA_SOURCES.md`, in particular Gao et al., *Cell* 2019 (PMID 31585088) for CHCC-HBV and the TCGA Research Network for TCGA-LIHC.
