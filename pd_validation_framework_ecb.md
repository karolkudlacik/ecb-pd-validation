# PD Model Validation Framework

**Based on:** ECB Banking Supervision, *Instructions for reporting the validation results of internal models — IRB Pillar I models for credit risk* (February 2019)

**Model under validation:** Bank Probability of Default (PD) — WoE / logistic scorecard (primary model)

**Framework status:** academic replication of the ECB supplementary validation toolkit; not a regulatory submission

**Target deliverable:** validation report of max. 6 pages

**Version:** 1.3

---

## 0. Purpose and positioning

This framework specifies how the validation tools defined in the ECB instructions (hereafter "the Instructions") are applied to the Bank PD scorecard. The objective is a methodology-faithful validation exercise: every test implemented here is taken directly from the Instructions, every departure from them is recorded in the Deviations Register (Section 6), and nothing is claimed beyond what the data supports.

The model under validation is the **WoE / logistic scorecard**, consistent with the project's own recommendation that it is the appropriate primary model for a regulated setting (XGBoost serves as challenger and is outside the scope of this validation). The variant validated is the **out-of-time scorecard**: the model re-estimated on the pre-2007 development window, evaluated on the 2007–2009 crisis window. This reproduces the situation the Instructions are written for — a model approved at development, monitored on a subsequent observation period.

---

## 1. Section map — what is used from the Instructions

| ECB section | Content | Status in this framework |
|---|---|---|
| 2.3 | General definitions (observation period, customers, defaults, initial validation) | **Adopted** (Section 2 below) |
| 2.4.2 | Validation function's overall assessment — 4-point standardised scale | **Adopted** for the report's conclusion (Section 4) |
| 2.5 (intro) | Grade-scale convention for continuous-PD models | **Adopted** — master scale defined in Section 2 |
| 2.5.3.1 | Predictive ability — Jeffreys test | **Tool 1** |
| 2.5.4.1 + Annex 3.1 | Discriminatory power — current AUC vs. AUC at initial validation, with the Annex 3.1 multi-period aggregation | **Tool 2** |
| 2.5.5.3 | Stability — concentration in rating grades (Herfindahl Index) | **Tool 3** |
| 2.5.2 | Qualitative rating-process tools (overrides, transferred/outdated ratings, technical defaults) | **Excluded** — see Deviations Register |
| 2.5.5.1–2.5.5.2 | Customer migrations, migration-matrix stability | **Excluded** — structurally infeasible (cross-sectional data) |
| 2.4.3 | Portfolio information (RWEA, EAD, exposure values) | **Excluded** — no exposure/regulatory data |
| 2.6–2.10, Annex 3.2 | LGD, ELBE, LGD in-default, CCF, slotting | **Out of scope** — PD-only model |

---

## 2. Mapping ECB concepts to the project

| ECB concept (ref.) | Definition in the Instructions | Mapping in this project |
|---|---|---|
| Rating system / PD model (2.1, fn. 11) | Methods and data used to differentiate and quantify own PD estimates | WoE/logistic scorecard on the 16 final variables, re-estimated on the pre-2007 window (`logit_oot`, `bins_oot`) |
| Initial validation / development (2.3(h)) | Observation period relevant to the latest model approval; the initial sample should be analogous to the observation-period sample | **Pre-2007 development sample (1991–2006).** This is an in-sample, sixteen-year reference rather than the one-year approval-period sample the Instructions envisage — recorded as **Deviation #9** and mitigated in Tool 2 by applying the Annex 3.1 per-period aggregation to the initial side |
| Relevant observation period (2.3(a)) | Uniform one-year period on which validation data are based | **Three consecutive one-year periods: 2007, 2008, 2009.** Grade-level tests are run on the aggregated window; portfolio-level tests are reported per year *and* aggregated — this holds for all three tools. Aggregation across three back-to-back periods follows the low-default option the Instructions provide for discriminatory power (2.5.4.1, point 2) and Annex 3.1 ("Multiple observation periods"); its extension beyond Tool 2 is this framework's own device (**Deviation #1**) |
| Customers, N (2.3(b), 2.5.1(g)) | Non-defaulted obligors at the beginning of the observation period, after exclusions | Bank-year observations in the window. The exclusion categories (transferred ratings, outdated ratings/financial statements, process deficiencies) do not exist in this dataset, so **N = M** (no exclusions) — stated explicitly in the report |
| Defaults, D (2.3(c)) | Customers with ≥ 1 default event during the observation period | `deflag = 1` for the bank-year observation |
| PD (2.5.1(a)) | Final PD used for own-funds calculation, incl. floors/overrides | Raw model PD. No regulatory floors, add-ons, or overrides exist in this setting — noted as a deviation |
| Rating grades (2.5 intro) | Continuous-PD models map PD to the scale used for validation; results reported on number-weighted average PD per grade | **Master scale: 10 grades.** Boundaries = deciles of predicted PD on the *development* sample, held fixed thereafter. Grade 1 = lowest PD. Grade PD for each test = number-weighted mean model PD of the observations in that grade in the relevant period |

**Grade-construction notes.** (i) Cut-points are computed once, on development-sample predictions, and never re-estimated — the current-period population is mapped onto the frozen scale. (ii) Apply `np.unique` to the quantile cut-points **and assert that all K + 1 boundaries are distinct**; on failure, halt and revisit the scale construction rather than silently collapsing grades. (iii) Ten grades keeps every grade populated with a workable default count in the crisis window.

---

## 3. Validation tools

Each tool follows the structure of the Instructions: objective → formula → implementation → reported output. Notation: $N$ = customers, $D$ = defaults, $K = 10$ grades, $\Phi$ = standard normal CDF.

### Tool 1 — Predictive ability: Jeffreys test (ECB 2.5.3.1)

**Objective.** Test whether PD estimates are reliable forecasts of realised default rates, i.e. detect underestimation.

**Formula.** One-sided test with $H_0$: the PD applied to the portfolio/grade at the beginning of the period is **greater than** the true PD (ECB wording). With Jeffreys prior, the posterior is Beta with $a = D + \tfrac{1}{2}$, $b = N - D + \tfrac{1}{2}$, and the p-value is the Beta CDF evaluated at the applied PD:

$$p = F_{\text{Beta}\left(D+\frac{1}{2},\; N-D+\frac{1}{2}\right)}(PD)$$

**Implementation.**
- Run at **portfolio level and for each of the 10 grades** on the aggregated 2007–2009 window (11 tests, as prescribed: number of grades + 1).
- Robustness: portfolio-level test separately for 2007, 2008, 2009 (respects the one-year convention).
- $PD$ per grade = number-weighted mean model PD of current-period observations in the grade (2.5 intro convention).
- `scipy.stats.beta.cdf(pd_grade, D + 0.5, N - D + 0.5)`.

**Reported output (one table).** Grade | applied PD | N | D | observed DR | p-value. Plus the three per-year portfolio rows. The Instructions additionally require the **original exposure at the beginning of the period per grade**; this column is omitted because no exposure data exists (Deviations #4/#5) — the omission is stated in the report next to the table.

**Interpretation convention.** Low p-value ⇒ reject $H_0$ ⇒ evidence of **PD underestimation** in that grade. The Instructions publish no pass/fail thresholds (introduction to Chapter 2, p. 6: the ECB interprets results in context, mindful of small-sample limits); this exercise flags $p < 0.05$ as material and $p < 0.10$ as borderline, **stated in the report as this framework's own convention, not an ECB threshold**.

### Tool 2 — Discriminatory power: current AUC vs. AUC at development (ECB 2.5.4.1 + Annex 3.1)

**Objective.** Test whether the model's rank-ordering power on the current period has deteriorated relative to initial validation.

**Formulas (Annex 3.1).** With $A$ = defaulted customers, $B$ = non-defaulted, and rating order such that a higher rating means better quality:

$$u_{a,b} = \begin{cases} 1 & r(a) < r(b) \\ \tfrac{1}{2} & r(a) = r(b) \\ 0 & r(a) > r(b) \end{cases} \qquad U = \sum_{(a,b)\in A\times B} u_{a,b} \qquad AUC = \frac{U}{|A|\cdot|B|}$$

Variance via the placement vectors $V_{10,a} = \frac{1}{|B|}\sum_b u_{a,b}$ and $V_{01,b} = \frac{1}{|A|}\sum_a u_{a,b}$:

$$s^2 = \frac{\widehat{\operatorname{var}}(V_{10})}{|A|} + \frac{\widehat{\operatorname{var}}(V_{01})}{|B|}$$

Multi-period aggregation (Annex 3.1, "Multiple observation periods"): within each one-year period $t$, replace each customer's rating by its cumulative rank

$$\tilde r^{(t)}(c) = \frac{\left|\{c' \in C^{(t)} : r^{(t)}(c') \le r^{(t)}(c)\}\right|}{\left|C^{(t)}\right|}$$

then merge the periods and compute one AUC on $\tilde r$ (ties take the $\tfrac{1}{2}$ term).

Test statistic and p-value, with $H_0$: the AUC at the time of development is **smaller than** the AUC for the relevant observation period (ECB wording), the development AUC treated as deterministic:

$$S = \frac{AUC_{init} - AUC_{curr}}{s} \qquad p = 1 - \Phi(S)$$

**Implementation.**
- **Scale.** Ratings enter the computation on the frozen **10-grade scale** — the Instructions require the discriminatory-power scale to be identical to the predictive-ability scale (2.5.4, last paragraph). The Annex 3.1 merge is a within-period rank transformation *of those grade-scale ratings*, sanctioned by the Annex itself, so the identical-scale requirement is preserved.
- **Orientation.** With Grade 1 = lowest PD, use the reversed grade index as the rating so that "higher rating = better quality" holds and AUC > 0.5 means defaulters sit in worse grades.
- **$AUC_{curr}$ (primary).** The Annex 3.1 aggregation of the three one-year periods 2007, 2008, 2009: within-period $\tilde r$, merged, one AUC; $s^2$ from the placement vectors computed on the merged $\tilde r$ ranking. This is the multi-period computation the Instructions prescribe when aggregation is used — the aggregation itself being the optional low-default device of 2.5.4.1, scope point 2 (fn. 36); pooling raw grades across periods is *not* an ECB construct and is retained only as a descriptive figure (below).
- **$AUC_{init}$ (primary).** The development sample comprises sixteen one-year periods (1991–2006). Per 2.5.4.1 — "If the AUC at the time of development is based on a sample comprising multiple observation periods, $AUC_{init}$ is calculated in accordance with the aggregation method described in the annex, Section 3.1" — $AUC_{init}$ is computed with the same $\tilde r$ merge across the development years and treated as deterministic in the test. Its sample variance $s^2_{init}$ is nevertheless computed with the same estimator, because the ECB reporting list requires it.
- **Robustness / descriptive.** (i) Per-year grade-scale AUCs for 2007, 2008, 2009. (ii) Pooled raw-grade AUCs on the development and 2007–09 windows — kept as descriptive figures and as an identity check against a reference implementation, since the pooled grade AUC equals the standard AUC on the grade index.

**Reported output.** $AUC_{init}$, $AUC_{curr}$, $s^2$, $S$, p-value; **and, completing the Instructions' reporting list:** $s^2_{init}$ (variance of the AUC in the initial-validation sample), an explicit indication that the calculation is based on multiple (three) observation periods aggregated per Annex 3.1, and the initial-sample details (start date, end date, number of customers $N$). Per-year AUCs and the pooled figures as a one-line robustness note.

**Interpretation convention.** Low p-value ⇒ the drop in discriminatory power between development and the crisis window is statistically significant. A significant drop is a *finding to report and explain*, not automatically a model failure — the report should link it to the regime change (crisis window) and to the population-stability evidence.

### Tool 3 — Stability: concentration in rating grades (ECB 2.5.5.3)

**Objective.** Test whether the grade distribution has become significantly more concentrated than at development (loss of meaningful dispersion).

**Formulas.** With $R_i$ = relative frequency of grade $i$ (number-weighted):

$$CV = \sqrt{K \sum_{i=1}^{K}\left(R_i - \frac{1}{K}\right)^2} \qquad HI = 1 + \frac{\log\!\left(\frac{CV^2 + 1}{K}\right)}{\log(K)}$$

$H_0$: current HI is **lower** than HI at development; p-value:

$$p = 1 - \Phi\left(\sqrt{K-1}\;\frac{(CV_{curr} - CV_{init})}{\sqrt{CV_{curr}^2\left(0.5 + CV_{curr}^2\right)}}\right)$$

**Implementation.**
- $CV_{init}, HI_{init}$: grade distribution of the development sample (which is uniform by construction of decile boundaries — $HI_{init} \approx 0$; state this in the report, it makes the test a clean read on population drift).
- **Current side — per-year tests (primary).** The Instructions define $R_i$ at the *beginning of the relevant one-year observation period*; with three back-to-back periods, the test is therefore run separately for 2007, 2008 and 2009, each year's cohort constituting that period's beginning-of-period population, each tested against the same $CV_{init}$.
- **Pooled 2007–2009 (aggregate view).** Reported alongside the per-year results as this framework's aggregation device (Deviation #1) — not an ECB construct — keeping Tool 3 on the same per-year-and-aggregated footing as Tools 1–2.
- **Number-weighted only.** The exposure-weighted variant required by the Instructions cannot be computed (no exposure data) — recorded as a deviation.

**Reported output.** Per-year and pooled $HI_{curr}$, $CV_{curr}$ and p-values, against $HI_{init}$, $CV_{init}$; **and, completing the Instructions' reporting list:** details of the $CV_{init}$ sample (start date, end date, number of customers, number of rating grades $K$). Plus the grade-distribution bar comparison (the one chart this section needs).

**Interpretation convention.** Low p-value ⇒ concentration has increased significantly ⇒ the population is bunching into fewer grades than at development. Because $CV_{init} \approx 0$ by construction, the test degenerates: at $CV_{init} = 0$ the statistic reduces (for $CV_{curr} > 0$) to $\sqrt{K-1}\,/\sqrt{0.5 + CV_{curr}^2}$ — decreasing in $CV_{curr}$, approaching $\sqrt{2(K-1)} \approx 4.24$ as $CV_{curr} \to 0$, i.e. $p \approx 1.1 \times 10^{-5}$ for $K = 10$. The test therefore rejects at any conventional level for arbitrarily small concentration, its p-value is near-constant (so the per-year p-values nearly coincide), and, being decreasing, it stops rejecting at 5% precisely in the extreme-concentration region $CV_{curr} > 1.68$ ($K = 10$; $CV_{max} = \sqrt{K-1} = 3$). The p-value carries essentially no information about the size of the shift — the report must read the grade shares and may quote the p-value only with this caveat. Cross-reference with the existing development-phase PSI analysis (project Phase 11.6) as complementary evidence produced outside this framework.

---

## 4. Overall assessment (ECB 2.4.2)

The report concludes with the standardised 4-point scale from the Instructions:

1. **Adequate with no deficiencies**
2. **Adequate with minor deficiencies** — no significant bias in risk estimates
3. **Major deficiencies** — significant bias (ECB benchmark: potential RWEA impact ≥ ±5% and < ±10%)
4. **Severe deficiencies** — severe bias (ECB benchmark: potential RWEA impact ≥ ±10%)

**Adaptation:** the RWEA-impact quantification cannot be computed (no exposure/capital data); the grade is assigned **qualitatively**, justified by the three tools' results, with this adaptation stated next to the grade.

---

## 5. Report skeleton — 6-page budget

| Page | Content |
|---|---|
| 1 | Header (model, scope, observation period, framework reference) · executive summary of the three tools' results · overall assessment (2.4.2 scale) |
| 2 | Scope and concept mapping (condensed Section 2 table) · Deviations Register (condensed Section 6 table) |
| 3 | Master scale construction · portfolio composition per grade (N, D, applied PD, observed DR) |
| 4 | Tool 1 — Jeffreys test: results table + reading |
| 5 | Tool 2 — AUC test: Annex 3.1 results + per-year/pooled robustness line · Tool 3 — concentration: per-year + pooled results + grade-distribution chart |
| 6 | Findings and their interpretation · limitations · conclusion and assessment grade restated |

Hard constraints: max one figure per tool; every table fits the page width; no content spills to page 7. Language: English.

---

## 6. Deviations Register

Every departure from the Instructions, stated plainly. This table appears (condensed) in the report itself.

| # | ECB requirement | Status here | Reason |
|---|---|---|---|
| 1 | One-year observation periods, consistent end dates (2.2, 2.3(a)); the multi-period aggregation option exists in the Instructions **only for discriminatory power** (2.5.4.1(2), Annex 3.1) | Portfolio-level results per year for all three tools; grade-level Jeffreys tests and the pooled Tool 3 view aggregate 2007–09 | Default counts per grade-year too thin for grade-level tests; extending aggregation beyond Tool 2 is this framework's own device and is flagged as such wherever used |
| 2 | Qualitative rating-process tools: overrides, transferred/outdated ratings, technical defaults (2.5.2) | Not performed | No rating process or manual underwriting exists in an academic dataset; the monitored deficiency categories are structurally absent (N = M) |
| 3 | Customer migrations and migration-matrix z-tests (2.5.5.1–2.5.5.2) | Not performed | Dataset is cross-sectional (35,000 unique IDs = 35,000 rows); the same obligor cannot be tracked from period start to period end |
| 4 | Portfolio information: RWEA, EAD, exposure values (2.4.3) | Not reported | No exposure or regulatory-capital data in the dataset |
| 5 | Exposure-weighted Herfindahl Index (2.5.5.3) | Number-weighted only | Same as #4 |
| 6 | PD includes regulatory floors, MoC, overrides (2.5.1(a)) | Raw model PD used | No regulatory adjustments exist in this setting |
| 7 | Validation performed by an independent internal validation function (1.1) | Performed by the model developer, as a separate exercise in a separate notebook | Single-author academic project; independence is simulated by strict separation of development and validation code, not by organisational separation |
| 8 | Reporting via ECB templates and naming convention (2.2) | Six-page report instead | Templates target supervisory data collection; a written report better serves the academic/portfolio purpose |
| 9 | Initial-validation sample analogous to the observation-period sample, i.e. a one-year period tied to the latest model approval (2.3(h)) | The sixteen-year development window (1991–2006), **in-sample**, serves as the initial-validation reference for $AUC_{init}$ and $CV_{init}$; $AUC_{init}$ applies the Annex 3.1 per-period merge across those years | No held-out approval-period sample exists in the academic setting; the 2.3(h) fallback — the one-year period immediately preceding the current observation period (2006) — would be equally in-sample and materially thinner, so the full development window is used as the more informative reference. The Annex merge removes between-year level effects; the in-sample, multi-year character remains and is disclosed |

---

## 7. Deliverables and workflow

1. **`pd_validation_framework_ecb.md`** — this document (repo, alongside the project).
2. **`credit_risk_pd_ecb_validation.ipynb`** — separate notebook implementing Tools 1–3 exactly as specified above; imports/reproduces the OOT scorecard, builds the master scale, produces every table and figure the report needs. No development code is modified.
   - **Environment (reproducibility).** The notebook must pin `pandas>=2.0,<3` and `setuptools<81` and record the executed versions in its header: `scorecardpy 0.1.9.7` calls `pd.to_numeric`/`pd.to_datetime` with `errors='ignore'` (removed in pandas 3.0) and imports `pkg_resources` (removed in setuptools 81), so an unpinned environment fails before the parity check can run.
   - **Parity check.** After re-creating the OOT scorecard, assert the continuous-PD AUCs against the development notebook's reported values (in-sample 0.9018; OOT 0.8062) before any validation computation.
   - **Variable names.** Map the 16 final model variables to their business names via `Description_PD.txt` (positional mapping; the category suffixes verify the alignment) for use in the report's scope section.
3. **`pd_validation_report_ecb`** (md → pdf) — the ≤ 6-page report following the Section 5 skeleton.

Execution order: master scale → portfolio composition table → Tool 1 (grade-level on the aggregated window + per-year portfolio rows) → Tool 2 ($\tilde r$-merged $AUC_{init}$ and $AUC_{curr}$; per-year and pooled figures as robustness) → Tool 3 (per-year tests + pooled aggregate view) → assessment → report assembly.
