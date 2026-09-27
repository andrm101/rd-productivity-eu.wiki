# Hypothesis Testing & Methodology

## Pre-registered hypotheses (Stage 09 robustness)

Status as of Stage 09 (`src/R/09_robustness.R`, run 2026-09-25 — full point estimates in `reports/09_robustness_summary.csv`). Findings are reported honestly: **only H4 (a pre-existing rejection) and H6 came back supported — the rest are genuine nulls, not forced to look positive.**

| H | Statement | Tested by | Result |
|---|---|---|---|
| H1 | γ_GOVERD > γ_BERD (public R&D effect > private), p<0.05 | Stage 09 | **Not supported** (diff=+0.040, p=0.35) |
| H2 | LP impulse response of GERD on TFP peaks at 5–7 years | Stage 05, robustness-checked in Stage 09 | **Not supported** (peak h=8 baseline, h=2 ex-COVID) |
| H3 | GERD × distance-to-frontier interaction is negative | Stage 09 direct test | **Not supported** (p=0.79, sign not robust to swapping dtf for rel_frontier) |
| H4 | Indirect/direct SDM effect ratio > 1 (research-collaboration weights) | Stage 06; jackknife-confirmed in Stage 09 | **Rejected** — spatial spillovers non-significant across all 3 weight matrices (λ=0.107, p=0.33); null robust to leave-one-country-out jackknife (29/29) |
| H5 | Catch-up cluster absorbs more spillovers than innovator cluster | Stage 09 | **Not supported** (interaction p=0.43) |
| H6 | Bootstrap-ARI ≥ 0.75 for k=2 clusters | Stage 09 | **Supported** (mean ARI=1.000, B=200) |
| H7 | GERD coefficient smaller in 2011–2024 than 1998–2010 (Bloom et al. "ideas getting harder to find") | Stage 09 | **Not supported** — coefficient magnitude grew 0.002→0.014, opposite of the predicted direction |

## The core identification problem, and how it's resolved

The prior thesis found a negative GERD–growth coefficient (β̂ ≈ −0.025). Stage 09 shows this is an artefact of **ignoring cross-sectional dependence**:

- **Pesaran's CD test:** z = 36.2, p < 10⁻¹⁶ → strong cross-sectional dependence present, standard panel SEs are invalid.
- **Fix:** Driscoll–Kraay standard errors → coefficient shrinks to β̂ = −0.003, p = 0.44 — statistically indistinguishable from zero.

## Six complementary robustness approaches

1. **Extended fixed-effects** with perpetual-inventory knowledge stock and distance-to-frontier terms (Stage 03).
2. **Anderson–Hsiao IV** to assess endogeneity direction. Wu–Hausman test: p=0.004 (endogeneity present); instrument relevance F>400 (strong instruments) (Stage 04).
3. **Jordà local projections** for dynamic impulse responses at horizons h=0…7 — null for the full panel at every horizon (Stage 05).
4. **Spatial Durbin Model** testing knowledge spillovers via 3 alternative weight matrices (geographic, trade, research-collaboration) — all non-significant (Stage 06).
5. **Double/Debiased ML + causal forests** (Chernozhukov et al. 2018; Wager and Athey 2018) for heterogeneous treatment effects — average treatment effect +0.004 (SE 0.010), but substantial CATE heterogeneity across countries (Stage 07).
6. **K-means clustering** (k=2) for country typology, validated by bootstrap Adjusted Rand Index (Stage 08).

## Heterogeneity behind the null

The average-effect null conceals a genuine regime split, consistent with Aghion, Akcigit, and Howitt's (2014) distance-to-frontier mechanism:

| Regime | n countries | Mean CATE |
|---|---|---|
| Innovation Leaders (high GERD, near frontier) | 13 | **−0.008** |
| Convergence Economies | 15 | **+0.005** |

Interpretation: R&D spending exhibits a *negative* direct association with growth for frontier economies (consistent with knowledge "spillout" — R&D benefits diffuse abroad faster than they accrue locally) and a *delayed positive* response for catch-up economies (visible at local-projection horizon h=8), while factor accumulation (savings rate, population growth + depreciation) remains the dominant, consistently significant growth channel across the full panel throughout — consistent with the augmented Solow model (Mankiw, Romer, and Weil, 1992).

## Data & seeding

- **Panel:** N=29 European economies (EU-25 + Ireland, Norway, Iceland, Switzerland), 1998–2024 (~783 country-year observations, unbalanced)
- **Sources:** Eurostat GERD/GDP (2026-06 extract), OECD MSTI, Penn World Table 10.01 TFP (Feenstra, Inklaar, and Timmer 2021), World Bank WGI, Heritage IEF, PISA 2022
- **Coverage gate:** ≥95% non-missing for `ln_y_pc, gerd_pct, savings_pct, n_g_d, tertiary_25_64` over 29×27=783 country-years before Stage 02 proceeds (`reports/01_audit_log.md`)
- Seeds fixed throughout (`set.seed(42)` / `np.random.seed(42)`)

---

**Full derivation, literature review, and results narrative:** `reports/main.Rmd` (rendered to `reports/main.pdf`). Full hypothesis registry and point estimates: `reports/09_robustness_summary.csv`.
