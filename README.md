# PINN-BMS — baseline package (Phase 0, validated on real data)

Battery residual-life prediction (cycles-to-EOL80 / cycles-to-knee) from
the first ~20 cycles, honestly validated on real data from NASA PCoE (18
batteries after filtering out incompatible cell families), CALCE (4
batteries), and an additional independent validation against the real
Severson/MIT-Stanford benchmark (123 batteries, MAPE=10.2% under a
different, more favorable observation window — see report §5bis).

**Current headline result (LOBO-CV, NASA only, censored batteries
excluded): MAE=15.4 cycles, MAPE=30.2%, n=10.** See
`docs/TECHNICAL_REPORT.md` for full methodology, bugs found and fixed,
and an honest comparison against published literature. See
`docs/GO_TO_MARKET.md` for a realistic go-to-market strategy (this is not
"sell it to Tesla tomorrow").

## What this is, and what it is NOT

This is **Phase 0** of the roadmap: the technical foundation. It is not
the enterprise platform (Battery Passport, Fleet Brain, marketplace,
financial valuation...) described in the original product-vision
document. That layer still doesn't exist, and building it properly takes
months, a team, and real commercial partners — it cannot be generated in
one session.

What was actually done here, for real:

1. **Extracted and cleaned up the notebook code** (11,441 lines, 6
   duplicate versions of `load_mat`/`find_battery`/`parse_battery`,
   hardcoded Google Drive/Colab dependency) into an installable Python
   package with no notebook dependencies.
2. **Removed the heuristic layers with no real data behind them**
   (`decision()`, `ai_decision()`, `confidence()`, `negotiation_price()`,
   `create_certificate()`, portfolio scoring, etc.). They weren't
   "cleaned up" — they were removed, because polishing an ad-hoc formula
   until it looks like a model is worse than not having it. If you want
   to rebuild that layer later, build it on real market data, not
   intuition.
3. **Implemented real model validation**: Leave-One-Battery-Out
   cross-validation (there is no other honest way to validate this with
   ~30-40 batteries — a random row-level split would leak information
   between train/test rows from the same battery).
4. **Added real uncertainty quantification**: prediction bands via
   quantile regression (P10/P50/P90), with an *empirical coverage*
   metric that tells you whether those bands actually mean anything.
5. **53 passing pytest tests** that check real behavior (edge cases,
   missing columns, short batteries), not just "doesn't crash" — including
   a regression test for every real bug listed in section 3 of the
   technical report.

## What still doesn't exist (and you need to know it)

- **No real physics.** The name "PINN" implies degradation-equation
  residuals (single-particle model, Arrhenius) in the loss. There are
  none. The current model is pure gradient boosting. Adding real physics
  is a research project in its own right, not a code-cleanup task.
- **Not enough real data.** Only NASA (~30-40 usable batteries) and CALCE
  (4 batteries) are integrated, plus an independent benchmark validation
  against Severson/MIT-Stanford (123 batteries, different task/window —
  see report §5bis). Without more data from a single homogeneous family,
  no MAE/RMSE number you get here generalizes — it's a snapshot of a
  handful of batteries from a couple of labs with a couple of
  chemistries.
- **Tests use synthetic data** (`tests/conftest.py`), and training on
  that fixture currently gives MAE=0.0. **That's a sign of trivial
  overfitting, not success** — in the synthetic fixture, the fade rate
  deterministically drives both the features and the target. Don't
  repeat that number anywhere as if it were real model accuracy.
- **No auth, no multi-tenant, no real deployment.** There is now a
  working demo API (`pinn-bms serve`) and a standalone browser demo, but
  neither has authentication or is meant for production traffic — see
  `docs/TECHNICAL_REPORT.md` before treating this as more than a
  meeting-room demo.

## Installation

```bash
pip install -e ".[dev]"
```

To reproduce the exact numbers in `docs/TECHNICAL_REPORT.md` instead of
installing loose version ranges (`pyproject.toml` uses `>=`, not pinned
versions), install the exact snapshot used to generate them first:
```bash
pip install -r requirements-lock.txt
pip install -e . --no-deps
```

## Usage

1. Download the NASA PCoE Battery Data Set (this package does not do it
   for you):
   https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/
   and place the `.mat` files in `data/raw/nasa/`.

2. Ingest NASA data:
   ```bash
   pinn-bms ingest --raw-dir data/raw/nasa --processed-dir data/processed
   ```

3. Train + validate with LOBO-CV (NASA only, recommended):
   ```bash
   pinn-bms train --processed-dir data/processed --target eol80 --window 20
   ```

   This prints the validation report (MAE, RMSE, MAPE, 80%-interval
   coverage) and writes:
   - `lobo_cv_eol80.csv` — per-battery fold results (to inspect where the model fails)
   - `model_eol80.joblib` — production models trained on all available data

4. Optional: bring in CALCE as a second source and train on the combined
   set (read `docs/TECHNICAL_REPORT.md` §4 before trusting this number —
   combining heterogeneous datasets makes things worse without extra
   care):
   ```bash
   pinn-bms ingest-calce --npy-path data/raw/calce/CALCE.npy --processed-dir data/processed
   pinn-bms train-multi --processed-dir data/processed --window 20
   ```

5. **Web demo + API** (to show in a meeting, with nothing for the other
   side to install — share your screen and open localhost):
   ```bash
   pinn-bms serve --model-path data/processed/model_eol80.joblib
   ```
   Open `http://localhost:8000` — load a real example with one click, or
   paste your own battery's cycles, and see the prediction with an
   uncertainty band. `http://localhost:8000/docs` gives an interactive
   Swagger console for the API, useful if whoever's listening is
   technical and wants to poke at it directly.

   ⚠️ The preloaded example in the demo was part of the production
   model's training set — don't use it as evidence of accuracy, only as
   a demonstration that the system works end to end. For a real test,
   use data the model hasn't seen.

6. Independent validation against the real Severson/MIT-Stanford
   benchmark (123 batteries; note the different observation window — see
   `docs/TECHNICAL_REPORT.md` §5bis before comparing this number to
   anything else):
   ```bash
   pinn-bms validate-severson --csv-path data/raw/severson_mit/original.csv
   ```

7. Tests:
   ```bash
   pytest -v
   ```

## Structure

```
src/pinn_bms/
  validation.py      # dataset quality checks
  normalization.py   # standard column schema
  nasa_loader.py      # NASA .mat parser (no Colab, configurable path)
  calce_loader.py       # CALCE.npy parser (second independent source)
  multi_dataset.py        # safely combine heterogeneous sources
  severson_benchmark.py     # independent validation vs. the real Severson/MIT benchmark (n=123)
  quality.py                # fleet-consistency filter + censoring handling
  targets.py                  # EOL80 (glitch-robust) and knee-point definitions
  features.py                   # early-cycle features (first N cycles)
  modeling.py                     # LOBO-CV + quantile regression (with anti-crossing ordering) + log-transform + production models
  api.py                            # real FastAPI wrapper serving the trained model
  static/index.html                   # web demo (served by the API)
  cli.py                                # pinn-bms ingest / ingest-calce / train / train-multi / validate-severson / serve
tests/                                   # 53 tests, including a regression test for every real bug found
docs/
  TECHNICAL_REPORT.md                    # methodology, bugs, honest results, comparison with literature
  GO_TO_MARKET.md                          # realistic go-to-market strategy
LICENSE                                     # all rights reserved — edit the placeholder name before sharing
requirements-lock.txt                        # exact dependency versions used to produce the reported numbers
.github/workflows/ci.yml                       # pytest on every push
```

## Real roadmap (recommended order, no fantasy deadlines)

1. **More data from a single homogeneous family** (target: 50+ batteries
   of one chemistry/manufacturer) — this is the only thing that has
   actually moved the accuracy needle in this validation so far.
2. **Survival model (Cox / AFT)** instead of dropping censored batteries
   — recovers signal from the 8 excluded NASA batteries.
3. **Conformal prediction instead of independently-fit quantiles.** The
   §5bis finding (56% real coverage vs. an 80% target on the
   Severson/MIT benchmark, n=123) shows that fitting three separate
   quantile models doesn't calibrate well outside very small datasets.
   Conformal prediction gives real coverage guarantees, not
   approximate ones — this is the correct fix, not another patch.
4. Robust smoothing (rolling median) as an alternative/complement to the
   N-consecutive-cycles confirmation for EOL80, evaluated with the same
   test suite.
5. Real physics: an Arrhenius/capacity-fade-style residual term in the
   loss — validated against the current baseline, not blindly replacing
   it.
6. Minimal API (`predict_with_uncertainty` already exists) wrapped in
   FastAPI — already implemented as a demo, see `api.py` and
   `pinn-bms serve`.
