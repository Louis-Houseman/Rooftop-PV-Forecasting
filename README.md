# Short-horizon rooftop PV power forecasting

Direct **60-minute-ahead** forecasts (twelve 5-minute steps) of rooftop photovoltaic power, using only information available at the forecast origin: lagged generation, lagged weather, and calendar features. No future weather, no future power.

University of Bristol · PHYS30053 Advanced Computational Physics and Machine Learning · **83%**

**[Report (PDF)](report/Houseman_Short_Horizon_PV_Forecasting.pdf)** · **[Analysis notebook](rooftop_pv_forecasting.ipynb)**

The work answers two questions on the Lin *et al.* (2025) Hong Kong rooftop PV dataset (60 installations, 2021–2023, 5-minute generation):

1. **Same site.** Can a compact GRU beat persistence and Ridge on a locked chronological test window?
2. **Unseen sites.** Does that advantage survive when every test window comes from an installation that was held out of both training and model selection?

Headline result: on a single site the GRU cuts test MAE by **32% vs Ridge** and **53% vs persistence**. Trained on a pool of sites, it cuts MAE by **54% vs both baselines** and is best on **all 10 held-out installations** ($R^2 = 0.84$).

## Results

Errors are in physical kW, averaged over all test windows and all 12 forecast steps. Model selection used validation MAE only; the test set was evaluated once.

### Part I — one installation, chronological split

| Model | MAE | RMSE | Skill vs persistence | $R^2$ |
|---|---:|---:|---:|---:|
| Persistence | 0.3885 | 0.7609 | 0.00 | 0.51 |
| Ridge | 0.2667 | 0.4548 | 0.31 | 0.82 |
| **GRU** | **0.1817** | **0.4277** | **0.53** | **0.84** |

<p align="center">
  <img src="results/figures/fig_final_model_comparison.png" width="420" alt="Part I test MAE and RMSE for persistence, Ridge, and GRU">
</p>

Ridge already captures most of the short-horizon linear structure. The GRU's extra gain appears at longer lead times and on partly cloudy days, where a fixed lag map stops being a good description of the recent trajectory.

<p align="center">
  <img src="results/figures/fig_per_horizon_mae.png" width="520" alt="Test MAE versus forecast horizon for the three Part I models">
  <img src="results/figures/fig_physics_mae_by_regime.png" width="420" alt="Test MAE by daily weather regime">
</p>

<p align="center">
  <img src="results/figures/fig_forecast_partly_cloudy.png" width="720" alt="Example 60-minute forecast on a partly cloudy test day">
</p>

### Part II — pooled model, site-held-out split

Sites were filtered, then assigned 40 / 10 / 10 to train / validation / test with a fixed seed. Every reported Part II metric is transfer to installations unseen during training *and* selection.

| Model | MAE | RMSE | Skill vs persistence | $R^2$ |
|---|---:|---:|---:|---:|
| Persistence | 0.8849 | 2.2414 | 0.00 | 0.39 |
| Ridge | 0.8810 | 1.6164 | 0.00 | 0.68 |
| **GRU** | **0.4044** | **1.1439** | **0.54** | **0.84** |

A single global Ridge map barely improves typical error across heterogeneous unseen sites (it does clip the largest misses: RMSE 1.62 vs 2.24 kW). The GRU remains best at every horizon and on every held-out site.

<p align="center">
  <img src="results/figures/fig_part2_final_comparison.png" width="420" alt="Part II pooled test MAE and RMSE">
  <img src="results/figures/fig_part2_horizon_degradation.png" width="480" alt="Pooled test MAE versus forecast horizon on held-out sites">
</p>

<p align="center">
  <img src="results/figures/fig_part2_site_mae.png" width="820" alt="Per-site test MAE on the ten held-out installations">
</p>

Remaining error is concentrated on the largest, most volatile systems. Transfer is strong, but not uniform in difficulty.

## Method, in brief

- **Target.** PV power (kW) at $t+5,\ldots,t+60$ min; one 12-dimensional output, not a recursive rollout.
- **Features.** Causal past power, nearest-station weather available at or before $t$, and cyclical time-of-day / time-of-year encodings. Part I keeps temperature on top of the autoregressive baseline; Part II is strongest with past power alone (weather and static site metadata both *hurt* pooled validation MAE).
- **Part I split.** Chronological 70 / 15 / 15 on the automatically chosen site (most usable merged rows). Windows never cross split boundaries. Scalers fit on train only.
- **Part II split.** Site-level 40 / 10 / 10 after excluding systems whose 95th-percentile power is far above the pool or below 0.5 kW.
- **Models.** Persistence (last observed power held for 60 min); multi-output Ridge; one-layer GRU with a linear 12-step head.
- **Training.** MAE in scaled target units, Adam, gradient clipping, early stopping on validation MAE. Part II adds `ReduceLROnPlateau` once pooling makes the validation curve smooth enough to trust.
- **Selection.** Validation MAE only. Part I: small Cartesian GRU grid (lookback × hidden size × dropout). Part II: one-at-a-time sweep around a pooled anchor (fits are much more expensive). Locked configs were retrained once for the reported test numbers.

The notebook is the complete, assessed analysis (data audit, architecture screen, sweeps, ablations, seed checks, physics-style diagnostics, and every figure in the report). Sweeps are gated behind `RERUN_*` flags; the default path rebuilds figures from raw data plus the locked summaries.

## Quick start

```bash
git clone https://github.com/Louis-Houseman/Rooftop-PV-Forecasting.git
cd Rooftop-PV-Forecasting
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS / Linux: source .venv/bin/activate
pip install -r requirements.txt
```

1. Download the Dryad dataset ([doi:10.5061/dryad.m37pvmd99](https://doi.org/10.5061/dryad.m37pvmd99)) and unzip it so that `solar_data/Dataset/` contains `Metadata/` and `Time series dataset/`. Details in [`solar_data/README.md`](solar_data/README.md).
2. Open `rooftop_pv_forecasting.ipynb` **from this directory** (the notebook uses `Path.cwd()` as the project root).
3. Run all cells. Default flags skip the long CPU sweeps and still regenerate the report figures.

The dataset is about 300 MB compressed / 1 GB uncompressed and is **not** in this repository.

## Repository layout

```
.
├── rooftop_pv_forecasting.ipynb   # full analysis (Part I + Part II)
├── report/                        # submitted report
├── results/figures/               # report figures
├── results/tables/                # locked metrics and diagnostics
├── solar_data/                    # download the Dryad dump here (gitignored)
├── requirements.txt
└── LICENSE
```

## Data

Lin, Z. *et al.* (2024). *A high-resolution three-year dataset supporting rooftop photovoltaics (PV) generation analytics* [Dataset]. Dryad. https://doi.org/10.5061/dryad.m37pvmd99

Associated paper: Lin *et al.*, *Scientific Data* **12**, 63 (2025).

The dataset is published on Dryad under CC0. This repo redistributes only derived tables and figures from the analysis, not the raw time series.

## Generative AI

ChatGPT, Cursor, and Claude were used for advisory discussion, limited code drafting, and refactoring, as declared in the report and in notebook comments. Modelling decisions, execution, interpretation, and the written argument are the author's.

## License

Original code and writing in this repository are released under the [MIT License](LICENSE). The Dryad dataset remains under its own terms (CC0); please cite Lin *et al.* if you reuse it.
