# R&D → Productivity, EU Panel

**Capstone extension of a 2025 bachelor's thesis — GMM/IV, spatial spillovers, endogenous-growth specifications, causal forests, and cluster stability, on a 29-country EU/EFTA panel, 1998–2024.**

## Abstract

This paper re-examines the relationship between research and development (R&D) expenditure and economic growth in a panel of 29 European economies over 1998–2024, extending the empirical methodology of a prior thesis substantially. The original finding of a negative GERD–growth coefficient (β̂ ≈ −0.025) is shown to be an artefact of ignoring cross-sectional dependence: Pesaran's CD test returns z = 36.2 (p < 10⁻¹⁶), and Driscoll–Kraay standard errors reduce the estimate to β̂ = −0.003 (p = 0.44). Six complementary approaches characterise the null and its heterogeneity: (i) extended fixed-effects models with knowledge stock and frontier distance; (ii) Anderson–Hsiao IV to assess endogeneity direction; (iii) Jordà local projections for dynamic impulse responses; (iv) a Spatial Durbin Model testing knowledge spillovers; (v) Double/Debiased ML and causal forests for heterogeneous treatment effects; and (vi) K-means clustering for country typology. Across all specifications the average GERD effect on growth is statistically indistinguishable from zero. However, the null conceals opposing regime effects: close-to-frontier economies exhibit a persistent negative direct effect consistent with knowledge spillout, while catch-up economies show a delayed positive response at horizon h=8 years. Factor accumulation — savings rate and population growth plus depreciation — remains the dominant and consistently significant channel throughout, consistent with the augmented Solow model of Mankiw, Romer, and Weil (1992).

**Keywords:** R&D, economic growth, panel data, local projections, spatial Durbin, causal forest, Europe

This is the rare kind of result that is more useful precisely *because* it's a well-characterised null — see [Hypothesis Testing & Methodology](Hypothesis-Testing-and-Methodology) for the full pre-registered hypothesis table with honest pass/fail outcomes.

## Headline result

Aggregate GERD spending does **not** significantly predict annual GDP-per-capita growth once cross-sectional dependence is properly accounted for. This null is robust to:

- **Endogeneity correction** — Wu–Hausman p=0.004, instrument relevance F>400
- **Dynamic specification** — local projections null at all horizons h=0…7 for the full panel
- **Spatial structure** — Moran's I=−0.005 (p=0.22); spatial autoregression λ=0.107 (p=0.33)
- **Machine-learning causal inference** — causal forest ATE=+0.004 (SE=0.010)

But the null conceals **economically meaningful heterogeneity**: Innovation Leaders (13 countries, high GERD, near frontier) show mean CATE=−0.008, while Convergence Economies (15 countries) show mean CATE=+0.005 — consistent with the distance-to-frontier mechanism of Aghion, Akcigit, and Howitt (2014).

## Figures

![Fixed-effects vs. IV coefficient comparison](images/04_fe_vs_iv.png)
*GERD coefficient across FE and Anderson–Hsiao IV specifications — endogeneity-corrected estimate.*

![Local projection impulse responses, split by regime](images/05_irf_split.png)
*Jordà local-projection IRFs of GERD on growth, split by distance-to-frontier regime — opposing signs at h=8.*

![Spatial Durbin model effects](images/06_spatial_effects.png)
*Direct/indirect/total spatial effects — non-significant spillovers across all three weight matrices.*

![Causal forest CATE by distance-to-frontier](images/07_cate_dtf.png)
*Heterogeneous treatment effect (CATE) as a function of distance-to-frontier.*

![Country-level CATE](images/07_country_cate.png)
*Per-country causal forest treatment effect estimates.*

![K-means cluster profiles](images/08_cluster_profiles.png)
*Innovation Leaders vs. Convergence Economies — country typology (k=2, bootstrap ARI=1.000).*

## Data

- **Panel:** N=29 (EU-25 + Ireland + Norway + Iceland + Switzerland), 1998–2024
- **Sources:** Eurostat GERD/GDP series, OECD MSTI researcher counts, Penn World Table 10.01 (Feenstra et al. 2021), World Bank WGI, Heritage IEF (manual), PISA (manual)
- **Stack:** Python (ingest/ML/viz) + R (econometrics) + DuckDB (bridge)

## Architecture

```mermaid
flowchart TD
    Eurostat["Eurostat 2026-06 extract"] --> S01["Stage 01 — panel.duckdb, 29x27 coverage gate"]
    PWT["Penn World Table 10.01"] --> S01
    S01 --> S02["Stage 02 — Thesis replication (FE/RE Hausman)"]
    S02 --> S03["Stage 03 — Extended models (knowledge stock, dtf)"]
    S03 --> S04["Stage 04 — System GMM / Anderson-Hsiao IV"]
    S04 --> S05["Stage 05 — Local projections (Jorda)"]
    S05 --> S06["Stage 06 — Spatial Durbin Model"]
    S06 --> S07["Stage 07 — Causal forest / DML"]
    S07 --> S08["Stage 08 — K-means clustering v2"]
    S08 --> S09["Stage 09 — Robustness (H1-H7 hypothesis tests)"]
    S09 --> Draft["reports/main.Rmd -> main.pdf"]
```

## Pages

- [Hypothesis Testing & Methodology](Hypothesis-Testing-and-Methodology)
