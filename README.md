# PINN-BMS — baseline package (Phase 0, validated with real data)

Prediction of battery remaining useful life (cycles-to-EOL80 / cycles-to-knee) from the first ~20 cycles, with honest validation on real NASA PCoE data (18 batteries after filtering incompatible families) and CALCE data (4 batteries).

**Current result (LOBO-CV, NASA only, excluding censored data): MAE=15.3 cycles, MAPE=25.9%, n=10.** See `docs/TECHNICAL_REPORT.md` for the complete methodology, bugs found and fixed, and an honest comparison with published literature. See `docs/GO_TO_MARKET.md` for a realistic commercial strategy (it is not "sell this to Tesla tomorrow").


## Installation

```bash
pip install -e ".[dev]"

```

## Usage

1. Download the NASA PCoE Battery Data Set (this package does not do it for you):
[https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/)
and place the `.mat` files in `data/raw/nasa/`.
2. Ingest NASA:
```bash
pinn-bms ingest --raw-dir data/raw/nasa --processed-dir data/processed

```


3. Training + LOBO-CV validation (NASA only, recommended):
```bash
pinn-bms train --processed-dir data/processed --target eol80 --window 20

```


This prints the validation report (MAE, RMSE, MAPE, 80% interval coverage) and saves:
* `lobo_cv_eol80.csv` — result per battery (to inspect where the model fails)
* `model_eol80.joblib` — production models trained on all data


4. Optional: incorporate CALCE as a second source and train combined (see `docs/TECHNICAL_REPORT.md` §4 before trusting this number — combining heterogeneous datasets blindly worsens the result):
```bash
pinn-bms ingest-calce --npy-path data/raw/calce/CALCE.npy --processed-dir data/processed
pinn-bms train-multi --processed-dir data/processed --window 20

```


5. **Web demo + API** (to show in a meeting, without the other person needing to install anything — share screen and open localhost):
```bash
pinn-bms serve --model-path data/processed/model_eol80.joblib

```


Open `http://localhost:8000` — load a real example with one click or paste the cycles of your own battery, and see the prediction with the uncertainty band. `http://localhost:8000/docs` provides an interactive Swagger console of the API, useful if your audience is technical and wants to test the API directly.
⚠️ The preloaded example in the demo was part of the model's training — do not use it as proof of accuracy, only as a demonstration that the system works end-to-end. For a real test, use data the model has not seen.
6. Tests:
```bash
pytest -v

```



## Structure

```
src/pinn_bms/
  validation.py      # dataset quality
  normalization.py   # standard column schema
  nasa_loader.py     # NASA .mat parser (no Colab, configurable path)
  calce_loader.py    # CALCE.npy parser (second independent source)
  multi_dataset.py   # combine heterogeneous sources safely
  quality.py         # fleet consistency filter + censorship handling
  targets.py         # EOL80 definition (glitch robust) and knee-point
  features.py        # early-cycle features (first N cycles)
  modeling.py        # LOBO-CV + quantile regression (with non-crossing order) + log-transform + production
  api.py             # real FastAPI API serving the trained model
  static/index.html  # web demo (served by the API)
  cli.py             # pinn-bms ingest / ingest-calce / train / train-multi / serve
tests/               # 51 tests, including regression tests for each real bug found
docs/
  TECHNICAL_REPORT.md      # methodology, bugs, honest results, literature comparison
  GO_TO_MARKET.md          # realistic go-to-market strategy
.github/workflows/ci.yml   # pytest on every push

```

## Real Roadmap (recommended order, no fantasy dates)

1. **Integrate more public datasets** (CALCE, Oxford, Toyota) with the same `normalize_battery_dataset()` — this is what will most improve the quality of the MAE number you can show someone.
2. **Publish the real LOBO-CV result** (on real data, not synthetic) as a baseline — compare it against published baselines in RUL (remaining useful life) prediction papers before making any accuracy claims.
3. **Real physics, if you want the name "PINN"**: add a residual term (e.g., Arrhenius/capacity-loss fade model) to the model's loss. This is an ML/physics sub-project, with its own validation.
4. **Minimal API** (FastAPI) wrapping `predict_with_uncertainty()`, before thinking about a dashboard, passport, or marketplace.
5. Only after 1-4: assess if the business layers (passport, fleet optimizer, valuation) make sense, and build them on real market data, not heuristics.
