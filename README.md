# ECB PD Validation — Academic Replication

Academic replication of the ECB supplementary validation toolkit for IRB Pillar I PD models, applied to a WoE / logistic scorecard that predicts bank defaults from 16 financial ratios. The scorecard is estimated on the 1991–2006 development window and validated out-of-time on the 2007–2009 crisis window. **Not a regulatory submission**: single-author project; validation independence is simulated by strict separation of development and validation code.

Methodology: ECB Banking Supervision, *Instructions for reporting the validation results of internal models — IRB Pillar I models for credit risk*, February 2019 ("the Instructions"), adapted per `pd_validation_framework_ecb.md`. Every departure from the Instructions is catalogued in the report's Deviations Register (9 items).

## Results

Three tools, run on a frozen 10-grade master scale (decile boundaries from development predictions). Validation window 2007–09: N = 8,556 bank-years, D = 644. Development reference 1991–2006: N = 22,407, D = 194.

| Tool (ECB ref.) | Key result | Verdict |
|---|---|---|
| 1 — Predictive ability: Jeffreys test (2.5.3.1) | Applied portfolio PD 0.86% vs. realised crisis DR 7.53% — a ~9× understatement; all 11 prescribed tests reject (aggregate log₁₀ p ≈ −369) | Severe deficiency |
| 2 — Discriminatory power: current AUC vs. AUC at development (2.5.4.1, Annex 3.1) | AUC 0.886 → 0.796; S = 10.35, p ≈ 2×10⁻²⁵ — significant deterioration; absolute ranking power remains strong | Adequate, deterioration documented |
| 3 — Stability: concentration in rating grades (2.5.5.3) | Per-year HI 0.0012–0.0016; every grade within ±1.3 pp of the uniform 10% share | Adequate (formal rejections are a small-denominator artefact) |

**Overall assessment: 4 — Severe deficiencies identified** (ECB 2.4.2 scale, assigned qualitatively — no exposure or capital data for the RWEA quantification). The deficiency is confined to calibration level under a regime change: the population did not drift (Tool 3), so the ~9× miss reflects a changed default relationship in the crisis — the expected failure mode of a point-in-time model carrying no long-run averaging, downturn adjustment or margin of conservatism. Surfacing this failure mode is the purpose of the exercise.

## Reproduction

Data is not available. Every analysis can be done only based on notebook.

## Reference

ECB Banking Supervision (2019), *Instructions for reporting the validation results of internal models — IRB Pillar I models for credit risk*, February 2019.
