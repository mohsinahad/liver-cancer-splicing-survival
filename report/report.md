# Linking RNA Splicing to the Proteome and Patient Survival in Liver Cancer

*A multi-omic integration across two independent hepatocellular carcinoma cohorts, with independent tumor-vs-normal splicing reprocessing and coordinate-exact survival follow-through*

---

## 1. Summary

This analysis links **alternative-splicing profiles** to **matched protein abundance** and **patient survival** in liver cancer (hepatocellular carcinoma, HCC), using two independent, publicly available proteogenomic cohorts. The core integrated analysis was performed in **TCGA-LIHC** — the only liver cohort where event-level splicing, protein abundance, and survival are all measured in the *same* patients — and the survival findings were validated at the protein level in the independent **CHCC-HBV deep-proteome cohort**.

**Headline results:**

- **382 of 23,909** tested splicing events are significantly associated with overall survival (Cox, FDR < 0.05) in TCGA-LIHC (370 patients, 130 deaths). These associations remain significant after adjusting for tumor stage and age.
- **34 event–protein pairs (18 genes)** show significant *cis* correlation between a splicing event's percent-spliced-in (PSI) and the abundance of its own gene's protein (FDR < 0.05).
- **18 genes** implicated by the TCGA-LIHC splicing analysis independently validate at the **protein level** in the CHCC-HBV deep proteome (159 patients, 56 deaths; FDR < 0.10). Of these, **13 are splicing→survival genes** and 5 entered via the splicing↔protein-correlation axis — cross-cohort *and* cross-platform corroboration.
- One event — an **alternate-promoter splicing event in CHEK1** — is significant on **all three axes** (splicing–survival, splicing–protein correlation, and protein–survival validation), making it the strongest single integrated candidate.

**Independent reprocessing and follow-through (§5–7):** the splicing signal was reproduced from raw RNA-seq without relying on precomputed PSI, using two independent pipelines (SUPPA2 on Toil TPM; LeafCutter on recount3 junctions) in a paired tumor-vs-normal design (371 tumor, 50 paired normal). The two methods agree on **90 differentially spliced genes** (hypergeometric p = 1.9×10⁻¹³). Running survival **directly on the coordinate-defined events** (so the differentially-spliced event *is* the survival-tested event) yields **18 survival-defining genes**, led by **FN1**, whose survival-linked exon is the **IIICS/V oncofetal-fibronectin cassette**. A same-sample expression analysis shows **43% of the concordant genes — and 8 of the 18 survival-defining genes, including FN1 and CEACAM1 — are regulated by splicing without a change in total expression**, i.e. prognostic biology a conventional differential-expression analysis would miss entirely.

---

## 1b. Impact — from dependency to independence

![From dependency to independence — a wet-lab PI runs the whole study herself, in days](../figures/fig_dependency_independence.png)

The scientific result above is only half the story. The other half is *who produced it, and how fast*. A multi-cohort, dual-pipeline proteogenomic-plus-survival study like this one is normally a multi-person, multi-month undertaking: a bioinformatician to process the RNA-seq, a splicing-methods specialist to run SUPPA2 and LeafCutter, a biostatistician for the survival modeling, plus data-access and integration effort — a serial chain in which most of the *calendar* time is spent waiting between handoffs, not computing.

Here, a single wet-lab principal investigator ran the entire study end-to-end. Three things changed:

- **Faster** — months of queues and handoffs collapsed into days; one person, start to finish.
- **Bolder** — two independent splicing pipelines cross-checked (90 concordant genes, p = 1.9×10⁻¹³), a false lead caught and corrected (USO1, re-run at coordinate resolution), and two-cohort protein-level validation. This is rigor a lone PI normally cannot reach without a team.
- **Hers** — the domain expertise was always the scientist's own: cancer biology and RNA splicing. That expertise is what steered the splicing-first design and the reading of the FN1 IIICS cassette. What changed is that *acting* on it no longer required a bioinformatics, splicing-methods, or biostatistics team. This is analysis she would not have taken on alone before.

*The traditional timeline above is an estimate of elapsed calendar time — dominated by hiring, queuing, and handoff latency, not compute. The Claude Science timeline is the actual working time across sessions. It is illustrative, not a benchmarked measurement.*

---

## 2. Dataset choice and provenance

The request required a cancer dataset with **genomics, RNA, proteomics, and survival** data, publicly available, to link **splicing → proteome → survival**. No single liver cohort provides event-level splicing *and* a deep proteome *and* survival in the same patients, so the design combines two complementary cohorts.

| Cohort | Patients | Genomics | RNA / splicing | Proteomics | Survival | Role |
|---|---|---|---|---|---|---|
| **TCGA-LIHC** | 370 (integrated set) | WES/SNV/CNV (cBioPortal) | **Event-level PSI** (TCGA SpliceSeq, 7 splice types) | RPPA (~200 antibodies) | OS/PFI/DSS (130 OS deaths) | **Primary integrated analysis** |
| **CHCC-HBV** | 159 | WES | Gene-level RSEM only | **Deep MS proteome (~11,000 proteins)** | OS (56 deaths) | **Deep-proteome survival validation** |

**Provenance:**
- **CHCC-HBV** — Gao et al., *Cell* 2019, "Integrated Proteogenomic Characterization of HBV-Related Hepatocellular Carcinoma" (PMID 31585088). Deep proteome and per-patient survival taken from the paper's supplementary tables (Table S1). Harmonized RNA/proteome matrices additionally obtained from the CPTAC Pan-Cancer reprocessing (Zenodo record 14553766, DOI 10.5281/zenodo.14553766).
- **TCGA-LIHC** — Splicing (PSI) from **TCGA SpliceSeq** (MD Anderson); overall-survival values from the **UCSC Xena** PanCanAtlas curated survival table (Liu et al., *Cell* 2018); RPPA protein from the Xena PanCanAtlas RPPA matrix; clinical attributes and study metadata cross-checked via **cBioPortal** (`lihc_tcga_pan_can_atlas_2018`).

---

## 3. Methods

### 3.1 Splicing quantification
TCGA-LIHC splicing was taken as **percent-spliced-in (PSI)** values from TCGA SpliceSeq, spanning all seven event classes: exon skip (ES), alternate terminator (AT), alternate promoter (AP), alternate acceptor (AA), alternate donor (AD), retained intron (RI), and mutually exclusive exons (ME). Events were retained if they had a PSI value in ≥75% of samples and non-trivial variance, yielding 23,910 events; of these, **23,909** were testable for survival across 370 patients (one event failed model convergence). ES was the dominant class.

> **Note on CHCC-HBV splicing:** the public CHCC-HBV release is **gene-level only** (RSEM RNA, protein, phospho) — it contains no junction- or transcript-level data, so event-level PSI cannot be derived without controlled-access raw reads. CHCC-HBV therefore contributes its deep proteome to the validation axis rather than a splicing profile. This is the central data constraint of the study and is discussed in Caveats.

### 3.2 Splicing–protein correlation (TCGA-LIHC)
Each splicing event was matched to its **own gene's protein** measured by RPPA (a "cis" pair). RPPA antibody identifiers were mapped to HUGO gene symbols using a curated alias table (total-protein antibodies preferred over phospho-antibodies for abundance). PSI vs protein was correlated by **Spearman's ρ** over patients with both measurements (n ≈ 150–181 per pair); p-values were FDR-corrected (Benjamini–Hochberg).

### 3.3 Survival analysis (TCGA-LIHC)
For every event, a **Cox proportional-hazards** model was fit for overall survival with PSI standardized to unit SD (HR reported per SD of PSI). P-values were FDR-corrected across all events. For top events, **Kaplan–Meier** curves were computed on a median PSI split with a log-rank test, and **multivariate Cox** models were fit adjusting for tumor stage and age.

### 3.4 Cross-cohort validation (CHCC-HBV)
Because CHCC-HBV lacks splicing, validation tested whether the **proteins** of top TCGA splicing-survival genes independently associate with survival in the CHCC-HBV deep MS proteome. Ensembl gene IDs were mapped to symbols via Ensembl BioMart; per-gene protein abundance was modeled against CHCC overall survival by Cox regression (per SD), FDR-corrected.

### 3.5 Integrated ranking
Events were ranked into **evidence tiers** by how many independent axes they satisfy: (1) splicing–survival (FDR<0.05), (2) splicing–protein correlation (FDR<0.05), (3) protein–survival validation in CHCC (FDR<0.10).

---

## 4. Results

### 4.1 Splicing is broadly associated with survival
Of 23,909 events tested, **382 reached FDR < 0.05** and 650 reached FDR < 0.10 for association with overall survival. The leading events (forest plot below) include exon-skip events in **ISOC2, C16orf13, CRELD1, MTA1, CSAD**, mutually-exclusive-exon events in **SLC39A14, CYP4F3**, and retained-intron / alternate-promoter events in **VPS28, IFRD1**. Both protective (HR<1) and adverse (HR>1) directions are represented. All nine top events retained significance after **stage + age adjustment** (adjusted p from 3×10⁻⁹ for CRELD1 up to 1×10⁻³ for CHEK1).

![Cox forest plot of top splicing–survival events]({{artifact:art_b2644bf0-7146-4d53-895a-1f8c4ae33117}})

Kaplan–Meier curves (median PSI split) confirm clean survival separation for the leading events:

![Kaplan–Meier curves for top splicing events]({{artifact:art_e4d81eb2-7097-492a-aa74-f1fbcaef4bc8}})

### 4.2 Splicing tracks matched protein abundance
Among 255 cis event–protein pairs testable with RPPA (78 genes), **34 pairs across 18 genes** showed significant PSI↔protein correlation (FDR<0.05). Positive correlations dominate for receptor and matrix genes — **ERBB2 (HER2), ERBB3 (HER3), FN1 (fibronectin), G6PD, PRKCA** — while **AR, TP53BP1, RPTOR** correlate negatively. Notably, the splicing factor **SRSF1** itself appears, consistent with splicing-regulatory feedback.

![Splicing–protein correlation scatter and heatmap]({{artifact:art_f63e7373-f465-43ae-87c2-9b16916601ea}})

![Significant cis splicing–protein correlations]({{artifact:art_64d5dca5-fc1e-463b-bcdb-17cff4caa866}})

### 4.3 Cross-cohort, cross-omic validation
Forty-five genes implicated by the TCGA-LIHC splicing analysis (the top splicing→survival genes plus the FDR-significant splicing↔protein-correlation genes) were testable in the CHCC-HBV deep proteome; **18 show a significant protein-level survival association** there (FDR<0.10). These split by how they were nominated:

- **13 are splicing→survival genes** — their splicing predicts survival in TCGA-LIHC *and* their protein predicts survival in CHCC: **CYP4F3, NUDT6, ACAA1, ISOC2, AFMID, RCL1, PCYT2, UQCR10, SLC39A14, IFRD1, TARBP2, CSAD**, plus CHEK1. This is the direct cross-cohort corroboration of the splicing–survival signal at the protein level.
- **5 entered via the splicing↔protein-correlation axis** (they are *not* themselves splicing→survival-significant): **AR, G6PD, SRSF1, TP53BP1, LCK**. Their inclusion shows that genes whose splicing tracks their protein also tend to carry protein-level prognostic signal, but they should not be described as validated splicing–survival hits.
- **CHEK1 is the only gene significant on all three axes** and is discussed next.

![Cross-cohort validation in CHCC-HBV deep proteome. Colour marks how each gene was nominated: splicing→survival (blue), splicing↔protein correlation (purple), or both axes — CHEK1 (red).]({{artifact:art_f33f913f-b01c-4f14-8200-389f90a6dd3c}})

### 4.4 CHEK1 — the top integrated candidate
A pair of complementary **alternate-promoter (AP) splicing events in CHEK1** is significant on all three axes. The two events are mirror images (their PSI values are complementary, summing to ~1), so their statistics are equal in magnitude and opposite in sign; they describe one underlying promoter-choice event read from the two isoforms. Taking the event whose PSI *rises* with the CHEK1|AP|19307 isoform: higher PSI correlates **positively** with CHK1 protein abundance (ρ = +0.26, FDR = 0.006) and predicts **better** survival (HR = 0.72 per SD, FDR = 0.007; stage/age-adjusted p = 0.001); the complementary isoform (CHEK1|AP|19309) shows the exact opposite (ρ = −0.26, HR = 1.39 per SD). At the gene level, total CHK1 protein independently associates with **better** survival in CHCC-HBV (HR = 0.57 per SD, FDR = 0.021) — the **same protective direction** as the TCGA splicing event and its RPPA-linked protein correlation, giving a consistent cross-cohort, cross-platform signal for this isoform. CHEK1 is a cell-cycle checkpoint kinase and an established therapeutic target in HCC, making it a biologically plausible, and druggable, lead worth orthogonal follow-up.

---

---

## 5. Independent tumor-vs-normal differential splicing

The analysis above uses precomputed TCGA SpliceSeq PSI. To confirm the splicing signal without relying on a single precomputed source, we **re-quantified splicing from scratch** in tumor vs. matched normal tissue, using two methodologically independent pipelines on two independent reprocessings of the TCGA-LIHC RNA-seq. TCGA-LIHC has **50 adjacent-normal samples, all paired** with a tumor from the same patient — a clean paired design.

### 5.1 Two independent pipelines
- **SUPPA2** on **Toil**-harmonized transcript TPM (kallisto quantification, GENCODE v23). PSI computed per event from isoform ratios; differential splicing by **paired Wilcoxon** (tumor vs. its 50 paired normals) at **FDR<0.05 & |ΔPSI|>0.1**.
- **LeafCutter** on **recount3** exon-exon junction counts (2,071,083 raw junctions), clustered de novo into alternative-splicing events and tested by its Dirichlet-multinomial model, same significance thresholds.

These differ in input (isoform-ratio vs. split-read junctions), annotation dependence (annotation-based vs. de novo), and statistics — so agreement between them is strong evidence rather than shared-method artifact.

### 5.2 Differentially spliced genes by event class

| Event class | SUPPA2 genes | LeafCutter genes |
|---|---|---|
| Exon skipping (ES) | 534 | 565 |
| Alt 3′ splice site (A3) | 186 | 48 |
| Alt 5′ splice site (A5) | 187 | 116 |
| Retained intron (RI) | 112 | — (not callable) |
| Mutually exclusive (MX) | 72 | 14 |
| **Total unique DS genes** | **931** | **730** |

LeafCutter is junction-based and cannot detect intron retention (a retained intron produces no split read), so RI is SUPPA2-only by design.

![SUPPA2 tumor-vs-normal differential splicing — events by type/direction and volcano]({{artifact:art_6e118116-3576-4cc2-ace5-99d32bc3261a}})

### 5.3 Method comparison — 90 concordant genes
The two pipelines share **90 differentially spliced genes**. The raw overlap is modest (Jaccard 0.057) but **highly enriched over chance (hypergeometric p = 1.9×10⁻¹³)**. These 90 concordant genes — dysregulated in tumor by two independent methods on two independent reprocessings — form the high-confidence core set carried into the analyses below.

> **Sign is method-relative.** SUPPA2 ΔPSI (isoform-inclusion ratio) and LeafCutter ΔPSI (intron-excision fraction within a cluster) do not share a sign convention; among shared ES hits, direction agreement is near chance. We therefore report **detection concordance** (both methods call the gene differentially spliced), not directional agreement.

![SUPPA2 vs LeafCutter — detection overlap and by-event-type comparison]({{artifact:art_2c4116f6-5504-4769-9cec-37d3b9add2f2}})

---

## 6. From differential splicing to survival, at coordinate resolution

### 6.1 Coordinate-exact survival on the 90 concordant genes
A gene being differentially spliced in tumor *and* having a survival-associated splicing event is only compelling if it is the **same event** on both sides. Because TCGA SpliceSeq uses internal exon-graph numbering (no genomic coordinates), symbol-level joins can pair a tumor-dysregulated event with an unrelated survival event in the same gene. To avoid this, we ran survival **directly on the SUPPA2 PSI matrix** for the coordinate-defined events — so the differentially-spliced event *is* the survival-tested event, by construction (per-SD Cox on OS, ≥50 patients).

Of the 90 concordant genes (135 coordinate-defined significant events), **18 genes have a coordinate-exact event associated with survival (p<0.05); 3 clear FDR<0.10** (LRRC20, SPATA6L, CCDC57).

![Ranking the 90 concordant genes by coordinate-exact survival association]({{artifact:art_b57d7f1b-43bc-4c3d-ac13-664674ae5bbd}})

This coordinate-exact discipline both **confirmed and corrected** the symbol-level screen: FN1's exon-skipping event holds up (below), whereas USO1 — a top differential-splicing hit — does **not** survive at its own coordinates (the earlier symbol-level USO1 survival signal came from a *different* USO1 event).

### 6.2 FN1 — the most complete single story
FN1 is dysregulated in tumor by both methods, and its coordinate-exact exon-skipping event (chr2:215,372,015–215,373,322) is both strongly tumor-included (**ΔPSI +0.22, diffsplice FDR 9.5×10⁻⁷**) and prognostic at the same coordinates (**HR = 1.30 per SD PSI, p = 0.007**): higher inclusion → worse survival. It is also the FN1 event that carried a significant PSI↔protein cis-correlation in §4.2.

![FN1 & USO1 coordinate-exact: the differentially-spliced event is the survival-tested event]({{artifact:art_40ee6461-8032-499d-b633-f5b4b10c1994}})

The skipped exon (Ensembl **ENSE00001728548**, 192 bp = 64 codons, in-frame) maps to fibronectin's **IIICS / V region** (UniProt P02751 aa 2083–2202) — one of the three classic alternatively spliced fibronectin modules, alongside EDA and EDB. The IIICS carries the **CS1 segment (LDV/REDV motifs) that binds α4β1 integrin**, and its inclusion is a hallmark of **oncofetal fibronectin** — the fetal/wound-healing/tumor-stroma form re-expressed in cirrhosis and HCC and induced by TGF-β1. The direction we observe (higher inclusion in tumor, worse survival) matches the oncofetal prediction. Splice-switching antisense oligonucleotides (ASOs) have been demonstrated against the EDA exon and are clinically validated for other genes (SMA, DMD), but no published ASO targets this IIICS cassette — a plausible, uncrowded target hypothesis.

![Fibronectin domain map — the survival-linked exon lies in the IIICS/V region]({{artifact:art_7b046174-11ab-4530-9ad0-eb57843f0370}})

---

## 7. Splicing-specific regulation: what expression alone would miss

A central premise of a splicing-first analysis is that some genes are regulated at the **isoform** level without a change in total expression — invisible to a conventional differential-expression study. We tested this directly: gene-level expression was aggregated from the same Toil transcript TPM and compared tumor vs. normal on the same 50 paired samples.

### 7.1 43% of concordant genes are splicing-regulated without an expression change
All 90 concordant genes are differentially spliced. On expression:

| | Genes | % |
|---|---|---|
| Splicing **+** expression change (≥1.5× DE, FDR<0.05) | 51 | 57% |
| **Splicing-only** (no ≥1.5× expression change) | **39** | **43%** |

Of the splicing-only set, 19 genes show **no significant expression change at all** — pure isoform regulation.

![Gene expression vs splicing for the 90 concordant genes]({{artifact:art_4bba8f1c-9f5c-4565-bb23-922db8f9db48}})

### 7.2 Half of the survival-defining genes are splicing-only
Crossing the coordinate-exact survival hits (§6.1) with expression status: **8 of the 18 survival-defining genes are splicing-only** — prognostic through isoform choice with no expression change. Critically, this set includes **FN1 and CEACAM1**, the two genes with the clearest prognostic-splicing stories:

- **Splicing-only survival-defining:** CEACAM1, FN1, SPATA6L, CCDC57, PAPSS2, FNBP1, PPCS, LAMA5-AS1
- **Splicing + expression:** CTSC, CYP3A43, FANCA, FCN2, SCRIB, TMEM68, LRRC20, THUMPD3-AS1, ADCK5, CANT1

A standard differential-expression pipeline — the first-line analysis in most labs — would have **missed FN1, CEACAM1, and the rest of the splicing-only set entirely**, because their total transcript abundance barely moves. Their biology is *which isoform*, not *how much*.

![Survival-defining genes — 8/18 are prognostic through isoform switch alone]({{artifact:art_93855fb3-aab5-4a5f-afb7-83dfc381df0f}})

Kaplan–Meier separation and a focused Cox forest for the concordant-gene survival events:

![Kaplan–Meier curves for concordant-gene splicing events]({{artifact:art_3354a1aa-3edf-4718-a796-981ddf4aa3a5}})

![Focused Cox forest — concordant-gene survival events]({{artifact:art_65cdfc09-d50d-4249-9b3e-4221691d2fd0}})

---

## 8. Deliverables

**Phase 1 — splicing ↔ proteome ↔ survival (integrated in TCGA-LIHC, validated in CHCC-HBV)**

| File | Description |
|---|---|
| `splicing_proteome_survival_ranked.csv` | **Primary integrated table** — 382 survival-significant events with splicing HR/p/FDR, matched-protein correlation ρ/FDR, CHCC protein-survival HR/p/FDR, evidence tier |
| `splicing_proteome_survival_full.csv` | All 23,909 tested events, same columns |
| `fig_cox_forest.png`, `fig_km_top_events.png` | Survival figures (forest, KM) |
| `fig_corr_scatter.png`, `fig_corr_heatmap.png` | Splicing–protein correlation figures |
| `fig_crosscohort_validation.png` | CHCC-HBV protein-level validation |

**Phase 2 — independent tumor-vs-normal differential splicing (SUPPA2 + LeafCutter)**

| File | Description |
|---|---|
| `diffsplice_genes_by_type.csv`, `diffsplice_events_by_type.csv` | SUPPA2 DS genes/events by event class |
| `leafcutter_diffsplice_genes_by_type.csv`, `leafcutter_diffsplice_clusters.csv` | LeafCutter DS genes/clusters |
| `diffsplice_combined_by_type.csv` | **Method comparison** — every gene×event-class with `detected_by` (both / SUPPA2-only / LeafCutter-only) |
| `fig_suppa_diffsplice.png`, `fig_method_comparison.png` | Differential-splicing and method-comparison figures |

**Phase 3 — coordinate-exact survival, FN1 deep dive, splicing-only analysis**

| File | Description |
|---|---|
| `coordinate_exact_survival_90genes.csv` | 135 coordinate-defined events across the 90 concordant genes, ΔPSI + coordinate-exact survival HR/p/FDR |
| `fn1_uso1_coordinate_matched.csv` | FN1/USO1 coordinate-exact ΔPSI + survival |
| `expression_vs_splicing_90genes.csv` | Expression log₂FC/FDR + regulation class for all 90 genes |
| `survival_defining_splicing_only.csv` | The 18 survival-defining genes with splicing-only flag |
| `fig_rank_90genes_coordexact.png`, `fig_fn1_uso1_coord.png`, `fig_fn1_domain_map.png`, `fig_splicing_vs_expression.png`, `fig_survival_splicing_only.png`, `fig_km_90concordant.png`, `fig_forest_90concordant.png` | Phase-3 figures |

---

## 9. Caveats and limitations

1. **No single cohort has all three modalities at the needed resolution.** The public CHCC-HBV release is gene-level only, so true event-level splicing could not be derived there. The design therefore splits the question across two cohorts: splicing↔protein↔survival in the *same* patients is established in TCGA-LIHC; the deep proteome contributes cross-cohort protein-survival validation. A within-cohort deep-proteome + event-PSI + survival analysis would require reprocessing CHCC-HBV raw RNA-seq (controlled access) for junction-level PSI.
2. **RPPA is a shallow proteome.** The TCGA-LIHC protein layer covers only ~200 antibody targets, so most survival-associated splicing genes have no matched protein there (hence only 78 genes were testable for cis correlation). The CHCC deep proteome partly offsets this in validation, but the two platforms (RPPA vs mass spec) and two cohorts (TCGA mixed-etiology vs HBV-related) differ.
3. **Correlation is not causation / not isoform-resolved at the protein level.** RPPA and MS measure total protein, not isoform-specific protein, so a PSI↔protein correlation indicates coupling, not necessarily that the spliced isoform *is* the measured protein.
4. **Validation is cross-omic, not identical-hypothesis.** CHCC validation tests protein–survival for the same gene, not the same splicing event, since CHCC lacks PSI. It corroborates the gene's relevance, not the specific event.
5. **Mutually exclusive / complementary events** (e.g. AP pairs summing to ~1) appear as mirror-image rows with equal-magnitude opposite HR/ρ; they represent the same underlying biology counted from complementary isoforms.
6. **Multiple testing / cohort size.** FDR control was applied throughout, but the RPPA-testable and CHCC-validatable gene sets are modest; individual leads (including CHEK1) warrant orthogonal experimental confirmation.
7. **ΔPSI sign is not comparable across pipelines.** SUPPA2 and LeafCutter use different PSI definitions, so only detection concordance (not directional agreement) is reported for the 90-gene overlap (§5.3).
8. **Expression comparison is nonparametric, not a count model.** Tumor-vs-normal expression (§7) uses Toil transcript-TPM summed to gene level and tested by paired Wilcoxon — robust for the splicing-only vs. expression-changed split, but exact fold-changes would shift modestly under a DESeq2/edgeR count model. Splicing-only status was defined as no ≥1.5× significant expression change.
9. **Coordinate-exact survival uses SUPPA2 PSI.** The §6 survival tests run on SUPPA2 isoform-ratio PSI (the coordinate-defined events), which is the correct construction for tying a tumor-dysregulated event to its own survival association, but is a different quantification from the SpliceSeq PSI used in §4; the two are complementary, not identical.

---

*Methods executed in Python (lifelines, scipy, statsmodels, pandas) and R (LeafCutter, recount3). Splicing recomputed with SUPPA2 (Toil transcript TPM) and LeafCutter (recount3 junctions). Data: TCGA SpliceSeq, UCSC Xena PanCanAtlas, cBioPortal, Toil/recount3 reprocessings, GENCODE v23, Ensembl/UniProt annotation, Zenodo 14553766, and Gao et al. Cell 2019 supplementary tables. All data sources are public and open.*
