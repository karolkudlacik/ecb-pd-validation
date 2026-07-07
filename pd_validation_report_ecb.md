# Validation Report — Bank PD Scorecard

**ECB supplementary validation toolkit for IRB Pillar I PD models — academic replication**

| | |
|---|---|
| **Model under validation** | WoE / logistic scorecard on 16 financial ratios (the project's primary model), re-estimated on the pre-2007 development window — the "out-of-time scorecard" |
| **Portfolio** | 35,000 banks, one row per bank-year; customers = bank-year observations (N = M, zero exclusions) |
| **Relevant observation period** | 2007–2009: three consecutive one-year periods. Grade-level tests on the aggregated window; portfolio-level tests per year *and* aggregated |
| **Initial validation reference** | Development window 1991–2006 (16 one-year periods, in-sample — Deviation #9) |
| **Methodology** | `pd_validation_framework_ecb.md` v1.1.1, built on ECB Banking Supervision, *Instructions for reporting the validation results of internal models — IRB Pillar I models for credit risk*, February 2019 ("the Instructions") |
| **Status** | Academic replication — **not a regulatory submission**. Single-author project; validation independence simulated by strict code separation (Deviation #7) |

## Executive summary

Three validation tools from the Instructions were applied on the frozen 10-grade master scale.

| Area (ECB 2.5) | Tool · ECB ref. | Key result | Verdict |
|---|---|---|---|
| Predictive ability | Jeffreys test · 2.5.3.1 | Applied portfolio PD 0.86% vs. realised crisis DR 7.53% — a ~9× understatement; all 11 prescribed tests reject (aggregate log₁₀ p ≈ −369) | **Severe deficiency** |
| Discriminatory power | Current AUC vs. AUC at development, Annex 3.1 merge on both sides · 2.5.4.1 | AUC 0.886 → 0.796; S = 10.35, p ≈ 2.0×10⁻²⁵ — significant deterioration, but absolute ranking power remains strong | Adequate, deterioration documented |
| Stability | Concentration in rating grades · 2.5.5.3 | Per-year HI 0.0012–0.0016 (pooled 0.0002); every grade within ±1.3 pp of the uniform 10% share | Adequate (formal rejections immaterial) |

## Overall assessment (ECB 2.4.2 scale)

### 4 — Severe deficiencies identified

The scorecard understates crisis-window default rates by roughly a factor of nine across the entire scale. Under any reasonable risk-weight function, a PD bias of this size implies an own-funds impact far beyond the ±10% RWEA benchmark the Instructions attach to grade 4. The RWEA quantification cannot be computed (no exposure or capital data), so the grade is assigned **qualitatively** — an explicit adaptation of the ECB scale. The deficiency is confined to **calibration level under a regime change**: discriminatory power and population stability are sound (Sections 5–6). Surfacing this failure mode is the purpose of the exercise.

<div class="pagebreak"></div>

## 1. Scope and concept mapping

The ECB concepts are mapped to the academic setting as follows (framework Section 2, condensed).

| ECB concept (ref.) | Mapping in this exercise |
|---|---|
| Rating system / PD model (2.1, fn. 11) | WoE/logistic scorecard on 16 final variables, re-estimated on the pre-2007 window; reproduction gated by MLE-convergence and parity checks against the development notebook before any validation computation |
| Relevant observation period (2.3(a)) | Three back-to-back one-year periods, 2007–2009. Aggregation across them follows the low-default option the Instructions provide for discriminatory power (2.5.4.1, point 2; Annex 3.1); its extension beyond Tool 2 is this framework's own device — Deviation #1 |
| Initial validation / development (2.3(h)) | The 1991–2006 development window (16 one-year periods, in-sample) — Deviation #9, mitigated in Tool 2 by the Annex 3.1 per-period merge on the initial side |
| Customers N (2.3(b), 2.5.1(g)) | Bank-year observations; the ECB exclusion categories are structurally absent, so N = M with zero exclusions |
| Defaults D (2.3(c)) | `deflag = 1` during the observation year |
| PD (2.5.1(a)) | Raw model PD — no regulatory floors, MoC or overrides exist in this setting (Deviation #6) |
| Rating grades (2.5 intro) | 10-grade master scale, frozen decile boundaries from development predictions; grade PD = number-weighted mean model PD (Section 3) |

**Model variables** (`model_variables.csv`; names mapped from `Description_PD.txt`):

| Category | Variables |
|---|---|
| Liquidity and Funding (7) | Loans to Customer Deposits · Market Funding minus liquid assets to Total assets · Liquid Assets to Total Deposits and Borrowing · Customer Deposits to Total Funding excl Derivatives · Market Funding to Total Funding · Interbank Assets to Interbank Liabilities · Interest Expense to Average Interest-bearing Liabilities |
| Profitability and Earnings (4) | Operating Profit to Risk-Weighted Assets · ROAA · ROAE · Interest Income to Avg Earning Assets over Interest Expense to Avg Interest-bearing Liabilities |
| Asset Quality (3) | Loan Loss Reserve to Non-Performing Assets · Texas Ratio · Impairment charges to Pre-Impairment Operating Profit |
| Capital and Leverage (2) | Tier 1 Regulatory Capital Ratio · Total Regulatory Capital Ratio |

## 2. Deviations Register (condensed)

Every departure from the Instructions (framework Section 6).

| # | ECB requirement | Status in this exercise |
|---|---|---|
| 1 | One-year observation periods; aggregation exists only for discriminatory power (2.2, 2.3(a), 2.5.4.1(2)) | Portfolio-level results per year for all tools; grade-level Jeffreys and pooled Tool 3 aggregate 2007–09 (own device, flagged wherever used) |
| 2 | Qualitative rating-process tools (2.5.2) | Not performed — no rating process exists; the monitored deficiency categories are structurally absent (N = M) |
| 3 | Customer migrations, migration-matrix z-tests (2.5.5.1–2) | Structurally infeasible — cross-sectional data; obligors cannot be tracked period-start to period-end |
| 4, 5 | Portfolio information: RWEA, EAD, exposures (2.4.3); exposure-weighted HI (2.5.5.3) | Not reported / number-weighted only — no exposure or capital data |
| 6 | PD includes floors, MoC, overrides (2.5.1(a)) | Raw model PD — no regulatory layers exist in this setting |
| 7 | Independent internal validation function (1.1) | Single author; independence simulated by strict separation of development and validation code |
| 8 | ECB reporting templates and naming convention (2.2) | This report instead |
| 9 | Initial-validation sample analogous to the observation-period sample: a one-year period tied to the latest approval (2.3(h)) | The 16-year development window, in-sample, serves as the reference for AUC_init and CV_init; the 2.3(h) fallback (2006 alone) would be equally in-sample and materially thinner. Mitigated by the Annex 3.1 per-period merge on the initial side |

<div class="pagebreak"></div>

## 3. Master rating scale and portfolio composition

**Construction** (`master_scale_cuts.csv`). Ten grades; boundaries are the deciles of predicted PD on the development sample, computed once and **frozen** — the 2007–09 population is mapped onto the unchanged scale. Grade 1 = lowest PD. All eleven boundaries are distinct (checked at run time). Interior boundaries are left-closed: a PD exactly on a cut falls to the lower grade; current-period PDs above the development maximum map to grade 10, below the minimum to grade 1. The same scale is used for predictive ability and discriminatory power, as the Instructions require (2.5.4, last paragraph).

| Grade | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| PD upper bound (%) | 0.0113 | 0.0301 | 0.0591 | 0.1045 | 0.1697 | 0.2772 | 0.4668 | 0.8535 | 1.8705 | 74.1839 |

**Portfolio composition — current window, 2007–09, on the frozen scale** (`portfolio_composition_current.csv`). By construction the development distribution is uniform at 10.0% per grade. The current-window shares stay within 9.69–10.44% — the stability evidence of Tool 3 is visible already here. Grade-level N, D, applied PD and observed DR are reported once, in the Tool 1 table (Section 4).

Applied PD is the number-weighted mean model PD per grade (2.5 intro convention). Sample sizes per one-year period (from `tool1_jeffreys.csv`): 2007 — N 2,932, D 164 (DR 5.59%); 2008 — N 2,879, D 285 (9.90%); 2009 — N 2,745, D 195 (7.10%). Development reference (`portfolio_composition_development.csv`): N 22,407, D 194 (DR 0.87%).

<div class="pagebreak"></div>

## 4. Tool 1 — Predictive ability: Jeffreys test (ECB 2.5.3.1)

One-sided test, H₀: the PD applied at the beginning of the period is **greater than** the true PD. With the Jeffreys prior the posterior is Beta(D + ½, N − D + ½); the p-value is its CDF at the applied PD. Run at portfolio level and per grade (11 tests, as prescribed), plus per-year portfolio robustness. The Instructions' reporting list also requires original exposure per grade; that column is **omitted** for lack of exposure data (Deviations #4/#5). Exact log₁₀ p is computed in 50-digit arithmetic where the double-precision p-value underflows. All values from `tool1_jeffreys.csv`.

| Level | N | D | Applied PD (%) | Observed DR (%) | p-value | log₁₀ p |
|---|---|---|---|---|---|---|
| Grade 1 | 855 | 4 | 0.005 | 0.468 | 1.4×10⁻⁸ | −7.8 |
| Grade 2 | 843 | 6 | 0.020 | 0.712 | 4.0×10⁻⁹ | −8.4 |
| Grade 3 | 854 | 15 | 0.044 | 1.756 | 2.8×10⁻²⁰ | −19.5 |
| Grade 4 | 893 | 33 | 0.079 | 3.695 | 3.9×10⁻⁴⁴ | −43.4 |
| Grade 5 | 862 | 27 | 0.135 | 3.132 | 2.5×10⁻²⁸ | −27.6 |
| Grade 6 | 842 | 44 | 0.219 | 5.226 | 2.0×10⁻⁴⁵ | −44.7 |
| Grade 7 | 861 | 52 | 0.363 | 6.039 | 1.8×10⁻⁴⁵ | −44.7 |
| Grade 8 | 833 | 76 | 0.636 | 9.124 | 3.4×10⁻⁶¹ | −60.5 |
| Grade 9 | 829 | 104 | 1.233 | 12.545 | 4.5×10⁻⁶⁹ | −68.3 |
| Grade 10 | 884 | 283 | 5.739 | 32.014 | 1.3×10⁻¹²⁸ | −127.9 |
| **Portfolio 2007–09** | **8,556** | **644** | **0.861** | **7.527** | **< 10⁻³⁰⁰** | **−369.4** |
| portfolio 2007 | 2,932 | 164 | 0.817 | 5.593 | ~0 | −79.5 |
| portfolio 2008 | 2,879 | 285 | 0.896 | 9.899 | ~0 | −192.1 |
| portfolio 2009 | 2,745 | 195 | 0.871 | 7.104 | ~0 | −107.8 |

**Reading.** H₀ is rejected at every level — all 11 prescribed tests and all three one-year periods. The aggregated-portfolio p-value underflows double precision; its exact magnitude, **log₁₀ p ≈ −369**, is reported instead. The applied portfolio PD (0.86%) reproduces the development-window default rate (0.87%) almost exactly, while the realised crisis rate is 7.53% — an understatement of roughly **9×** across the whole scale (Figure 1). The ranking stays intact: observed DR rises monotonically from 0.47% (grade 1) to 32.0% (grade 10), with one minor inversion between grades 4 and 5. This is the expected behaviour of a point-in-time model calibrated on a benign window and carrying none of the regulatory calibration layers the ECB's PD definition presumes — long-run averaging, downturn adjustment, margin of conservatism (Deviation #6). The Instructions publish no significance thresholds (Chapter 2 introduction, p. 6); under this framework's p < 0.05 convention the finding is material.

![Figure 1 — applied PD vs. realised default rate by grade, 2007–09 (log scale)](validation_outputs/fig_tool1_calibration.png)

<div class="pagebreak"></div>

## 5. Tool 2 — Discriminatory power (ECB 2.5.4.1 + Annex 3.1) · Tool 3 — Stability (ECB 2.5.5.3)

### Tool 2 — current AUC vs. AUC at initial validation

AUC from the Mann–Whitney U statistic on the frozen grade scale (ties at ½), variance from the Annex 3.1 placement vectors; H₀: the AUC at development is **smaller than** the current AUC; the development AUC is treated as deterministic. Both sides span multiple one-year periods and are therefore computed on the Annex 3.1 within-period cumulative-rank merge — for AUC_init this is what the Instructions require. Values from `tool2_auc.csv` / `tool2_auc_per_year.csv`.

| Side | Window | Periods | N | AUC | s² |
|---|---|---|---|---|---|
| Initial validation (deterministic) | 1991–2006 | 16 × one-year | 22,407 | **0.8858** | 8.90×10⁻⁵ (reported; excluded from S) |
| Current | 2007–2009 | 3 × one-year | 8,556 | **0.7960** | 7.52×10⁻⁵ |

**Test: S = 10.35, p = 2.0×10⁻²⁵.** Robustness: per-year grade-scale AUCs 0.789 (2007), 0.795 (2008), 0.818 (2009); pooled raw-grade AUCs 0.884 → 0.800 (descriptive only — raw pooling is not an ECB multi-period construct).

**Reading.** The deterioration is statistically unambiguous, and every aggregation choice lands in the same narrow band. Two qualifications: the **absolute** level near 0.80 through the 2007–09 regime change remains strong, and grade-scale AUCs sit slightly below continuous-PD ones because within-grade ties score ½ — a property of the prescribed method, not deterioration. A significant drop is a finding to explain, not by itself a failure: Tool 3 shows the population did not drift, so the drop reflects a changed default relationship in the crisis.

### Tool 3 — concentration in rating grades

**Objective.** Test whether the population has become significantly more concentrated in the grades than at development.

**Test.** With $R_i$ the (number-weighted) share of grade $i$:

$$CV = \sqrt{K \sum_{i=1}^{K}\left(R_i - \tfrac{1}{K}\right)^2}, \qquad HI = 1 + \frac{\log\!\big((CV^2+1)/K\big)}{\log K}$$

$H_0$: current HI $<$ HI at development; p-value $= 1 - \Phi\!\left(\sqrt{K-1}\,\dfrac{CV_{curr}-CV_{init}}{\sqrt{CV_{curr}^{2}\,(0.5 + CV_{curr}^{2})}}\right)$, computed as `norm.sf`.

**Scope — per-year primary** (framework v1.1, change #4). The Instructions define $R_i$ at the beginning of the relevant one-year observation period, so with three back-to-back periods the test runs separately for 2007, 2008 and 2009 — each year's cohort is that period's beginning-of-period population — against the same $CV_{init}$. The pooled 2007–09 view is reported alongside as this framework's aggregation device (**Deviation #1**); this keeps Tool 3 per-year-and-aggregated like Tools 1–2. The exposure-weighted variant cannot be computed: no exposure data (**Deviation #5**). The $CV_{init}$ sample details required by the ECB reporting list (window, $N$, number of grades) are printed and exported.

Initial sample (ECB reporting list): 1991–2006, $N = 22{,}407$, $K = 10$; $CV_{init} = 0.0002$, $HI_{init} \approx 0$ (uniform by construction). Values from `tool3_herfindahl.csv`.

| Period | Scope | CV_curr | HI_curr | p-value | Max share dev. from 10% |
|---|---|---|---|---|---|
| 2007 | per-year (beginning-of-period) | 0.0603 | 0.0016 | 1.3×10⁻⁵ | 1.15 pp |
| 2008 | per-year (beginning-of-period) | 0.0607 | 0.0016 | 1.3×10⁻⁵ | 1.28 pp |
| 2009 | per-year (beginning-of-period) | 0.0519 | 0.0012 | 1.3×10⁻⁵ | 1.00 pp |
| Pooled 2007–09 | aggregate (Deviation #1) | 0.0229 | 0.0002 | 1.3×10⁻⁵ | 0.44 pp |

**Reading.** All three periods agree: the crisis-window banks spread across the frozen scale essentially as the development population did — **the population being scored has not drifted** (Figure 2). The formal test nonetheless rejects everywhere. This is a **small-denominator artefact**: with CV_init ≈ 0 by construction, the test's scale factor is tiny, so economically negligible movements register as significant. Verdict: statistically significant, economically immaterial — **stability adequate**, consistent with the development-phase PSI (< 0.10).

<img src="validation_outputs/fig_tool3_distribution.png" alt="Figure 2 — grade distribution on the frozen scale: development vs. current" width="430">

<div class="pagebreak"></div>

## 6. Findings, limitations and conclusion

### Findings and their interpretation

The three tools give one consistent picture. **Calibration fails severely**: applied PDs reproduce the benign development-window default rate (0.86% vs. 0.87%) while the crisis realises 7.53% — a ~9× understatement rejected by every Jeffreys test (aggregate log₁₀ p ≈ −369). **Discrimination deteriorates but holds**: the drop from 0.886 to 0.796 is highly significant, yet ranking power near 0.80 remains usable and observed default rates still rise monotonically across the scale. **Stability is intact**: grade shares stay within ±1.3 pp of uniform in every year; the formal rejections are a disclosed small-denominator artefact.

Because the population did not drift, the calibration failure cannot be attributed to a change in *who* is being scored — it reflects a change in the *default relationship itself* under crisis conditions. That is precisely the failure mode a point-in-time scorecard calibrated on 1991–2006 must exhibit in 2007–09 when it carries no long-run-average calibration, no downturn adjustment and no margin of conservatism — the regulatory layers the ECB's PD definition (2.5.1(a)) presumes; their absence is logged as Deviation #6.

### Limitations

All nine departures from the Instructions are catalogued in the Deviations Register (Section 2); the material ones for reading this report are: the initial-validation reference is the in-sample, sixteen-year development window rather than an approval-period sample (#9, mitigated by the Annex 3.1 merge on the initial side); no exposure or capital data exists, so exposure-weighted measures, the original-exposure column and the RWEA quantification behind the assessment grade are all unavailable (#4, #5); portfolio-level aggregation of 2007–09 beyond Tool 2 is this framework's own device, always reported next to the ECB-literal per-year results (#1); and the validation is a single-author academic exercise with simulated independence (#7). The Instructions' own caution applies throughout: statistical results are interpreted in context, particularly for small samples (Chapter 2 introduction) — the Tool 3 reading is the clearest instance.

### Conclusion

**Overall assessment: 4 — Severe deficiencies identified** (ECB 2.4.2 scale, assigned qualitatively). The deficiency is confined to calibration level under a regime change; rank-ordering and population stability are sound. **Recommendation:** before any production-style use, recalibrate to a long-run average default rate spanning at least one full cycle, add an explicit downturn / margin-of-conservatism layer, and re-run this validation end-to-end. This confirms and quantifies the forward-looking note in the development project.

*Report generated from `credit_risk_pd_ecb_validation.ipynb` (framework v1.1.1); every number, table and figure above is taken unmodified from the notebook's exported artifacts in `validation_outputs/`.*
