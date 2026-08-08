# PINN-BMS — Technical Report v0.4 (validated baseline)

**Date:** August 2026
**Status:** research baseline, validated on real data, NOT ready for production or for commercial claims about concrete savings.

This document exists so you can show a potential client something real
without overselling it. Everything in it was actually run and verified
in this repository (`pinn-bms train`, `pinn-bms train-multi`,
`pinn-bms validate-severson`) — these are not slide-deck numbers.

---

## 1. What is being predicted

`cycles-to-EOL80`: the number of cycles until capacity drops **and
stays** (≥3 consecutive cycles) below 80% of initial capacity, estimated
from the first 20 recorded cycles of each battery (capacity + voltage +
current + temperature).

This is deliberately the hard task: predicting from early data, not from
a battery whose life is already half-observed (see §5, comparison with
literature).

## 2. Data used (real, not synthetic)

| Source | Total batteries | After consistency filter | After excluding censored | Origin |
|---|---|---|---|---|
| NASA PCoE | 34 | 18 (~2 Ah nominal family) | 10 | Public GitHub mirror (`natskiu/Nasa-Battery`) of the official NASA PCoE `.mat` files |
| CALCE (Univ. of Maryland) | 4 | 4 | 4 | Public GitHub mirror (`XiuzeZhou/CALCE`), pre-extracted curves |

**Why 34 → 18:** the NASA repository bundles several experiments with
cells of very different nominal capacity (0.05 Ah to 2.0 Ah) under one
folder. Treating them as a single fleet destroys the signal. `quality.py`
filters by initial-capacity band (1.4–2.2 Ah, the consistent
~2 Ah/18650 family that the literature also confirms — see §5).

**Why 18 → 10:** 8 of the 18 batteries never crossed the 80% threshold
within the recorded measurements (censored data). Including them as if
they "failed" at their last observed cycle biases the model. They are
excluded, and the count is reported explicitly.

## 3. Real bugs found and fixed during this validation

This is the part that's usually left out, but it's the part that builds
credibility: the pipeline didn't work on the first try, and instead of
forcing a nice-looking number, every anomaly was investigated.

1. **Cycles with an empty `Capacity` array** (`B0050`, `B0052`): an
   uncaught exception at the per-cycle level was discarding the entire
   battery. → Fixed: only the corrupt cycle is dropped, not the battery.
2. **Mixing incompatible cell families**: initial capacities from 0.05
   to 2.0 Ah treated as one homogeneous fleet → 93% MAPE. → Fixed with
   `filter_consistent_capacity_group`.
3. **Mishandled censoring**: batteries that never reached EOL80 were
   labeled with their last cycle as if it were the true failure cycle.
   → Fixed with `drop_censored_targets`, documented as a limitation
   (ideally this needs a survival model, not a plain regressor).
4. **Single-cycle sensor glitches** (`B0026`, `B0042`: capacity drops to
   ≈0 for one cycle, fully recovers the next) were triggering false
   EOL80 positives at cycle 6. → Fixed by requiring 3 consecutive cycles
   below the threshold before declaring EOL80.
5. **Combining datasets with very different life scales** (NASA: tens to
   hundreds of cycles; CALCE: 500-600+) without transforming the target
   degrades the smaller dataset's predictions (dominated by the larger
   one in the loss). → Mitigated (not fully solved) with `log1p` of the
   target.
6. **Quantile crossing**: fitting P10/P50/P90 as three independent
   models gives no guarantee they come out ordered. Found in real
   production use, serving the API on NASA B0006 data: predicted
   P50=61.3 came out above predicted P90=61.1 — a self-contradictory
   interval. → Fixed with `_order_quantiles()` (sorts the three
   predictions), applied consistently in LOBO-CV, production, and the
   API.
7. **API feature mismatch vs. training**: if an API caller sends
   capacity-only cycles (no voltage/current/temperature), the column
   count doesn't match what the model saw during training, and LightGBM
   throws a hard error. → Fixed by always reindexing to the trained
   model's feature schema, filling missing columns with NaN (which
   LightGBM handles natively).
8. **The fix for bug #6 changed the reported numbers**: sorting
   P10/P50/P90 to avoid crossing means the reported "median" becomes the
   numerically middle value of the three, not necessarily the P50
   model's raw output. When crossing occurred, this could substitute the
   point prediction with a different quantile model's output — it
   improves interval consistency, but changes the point-accuracy metric,
   sometimes for the better, sometimes for the worse. This was
   discovered because `pinn-bms train` started reporting MAPE=30.2%
   instead of the originally documented 25.9% — the NASA-only LOBO-CV
   validation had not been re-run after applying the ordering fix. The
   numbers in section 4 are recalculated with the current code; there is
   no shortcut here other than re-running the full pipeline every time
   something touching `modeling.py` changes, and documenting it when the
   number moves.

Each of these has a regression test in `tests/` that fails if the bug is
reintroduced.

## 4. Results (Leave-One-Battery-Out CV — the only honest validation at this data volume)

| Scenario | n batteries | MAE (cycles) | RMSE | MAPE | 80%-interval coverage |
|---|---|---|---|---|---|
| NASA only (~2Ah family, censored excluded) | 10 | **15.4** | 22.4 | 30.2% | 70.0% |
| NASA + CALCE combined, raw scale | 14 | 34.5 | 51.0 | 55.9% | 64.3% |
| NASA + CALCE combined, `log1p(target)` | 14 | 26.5 | 35.0 | 34.5% | 71.4% |

*(Numbers recalculated on August 5, 2026 after fixing bug #8 — before
that fix this table showed MAPE=25.9%/25.9%/34.3% respectively; see bug
#8 for the full explanation of why the number changed.)*

**Honest read:** the best result (NASA only) has a MAPE of ~30% with
only 10 batteries. It's a reasonable baseline, not a sellable product.
Combining datasets without extra care makes things worse — more data
doesn't help if it isn't harmonized properly; this is exactly the kind
of nuance an enterprise client expects you to understand before you ask
for their budget.

The 80%-interval coverage (70-71%) is reasonably close to the ideal
(80%), suggesting the uncertainty bands are roughly honest, though
n=10-14 is too small to trust that figure precisely.

## 5. Comparison with published literature (context, not a direct benchmark)

An important methodological caveat before comparing anything: most RUL
prediction papers on NASA/CALCE **start predicting from 50-70% of the
battery's life already observed** — a substantially easier task than
predicting from the first 20 cycles, which is what this pipeline does.
Comparing MAE directly without that caveat would be misleading.

With that in mind, some reference points found in recent literature:

- A recent multi-task SOH/RUL prediction study reports MAE of ~3.5
  cycles on NASA cells and ~35.8 on CALCE cells — but starting from
  partially observed life, not pure early-cycle data.
- Independent confirmation that the standard NASA PCoE cells
  (B0005/B0006/B0007/B0018 and similar families) are commercial 18650
  cells at ~2 Ah nominal — matches the consistency filter derived here
  entirely empirically, without having read that figure beforehand.
- Work that does compare NASA vs. CALCE in the same framework reports
  consistently larger errors on CALCE than on NASA (same pattern seen
  here: the combined 34.5 MAE is dominated by the worse fit on the
  CALCE family).

**Honest conclusion:** the current result (MAE=15.4, MAPE=30% on real
early-cycle data) is a reasonable starting point for a baseline with no
physics, but it doesn't compete with published methods that use much
more observed-life information, more sophisticated architectures (signal
decomposition, data augmentation, deep learning), or far more battery
volume. Closing that gap is exactly the technical roadmap in section 7.

## 5bis. Independent validation against the real Severson/MIT-Stanford benchmark

Access was obtained to the actual dataset used in Severson et al. (2019,
*Nature Energy*) — 123 homogeneous LFP/graphite batteries, the field's
reference benchmark — via a public GitHub mirror with features already
extracted following the paper's original methodology (dQ/dV peaks,
capacity curve fits, temperature deltas).

**Critical caveat, underlined because it's easy to miss:** these
features use information up to **cycle 250** (window I=30 to
J∈{100,150,200,250}), not our own pipeline's first ~20 cycles. It's an
easier task, with much richer features (derived from full dQ/dV curves,
not just capacity statistics). **This is not directly comparable to the
section 4 result.**

Result (LOBO-CV, n=123, `pinn-bms validate-severson`):

| Metric | Value |
|---|---|
| MAE | 88.8 cycles |
| RMSE | 139.3 cycles |
| MAPE | 10.2% |
| 80%-interval coverage | 56.1% |

**Honest read, in both directions:**

- The 10.2% MAPE is in the same order of magnitude as the
  single-digit/low-double-digit errors reported in the original paper
  with similar feature-based models — without having exactly replicated
  their train/test protocol, so this is an approximate comparison, not a
  certified reproduction of the paper.
- **Uncertainty calibration here is poor** (56% coverage vs. an 80%
  target, with and without `log1p`) — the P10-P90 intervals are
  systematically too narrow on this dataset. This is a real finding,
  not hidden: with n=123 and 72 features, the current quantile models
  (independent per-quantile LightGBM) don't calibrate well here, likely
  due to relative overfitting given the feature-to-sample ratio. See the
  roadmap: conformal prediction is the correct fix, not hand-tuning the
  quantiles until they "look right."
- **What this does demonstrate:** this package's validation methodology
  (LOBO-CV, `_order_quantiles`, a reproducible pipeline via
  `pinn-bms validate-severson`) works just as well on a serious reference
  dataset as it does on the small in-house datasets — it isn't a
  methodology that only "works" at n=10.

## 6. What this means for "saving a client 2% of their budget"

With the current data and validation, **that claim cannot be made yet**,
and saying it in a meeting before being able to back it up with real
client data would be the fastest way to close an enterprise door.

What can honestly be said today, with evidence:

- A reproducible, tested pipeline exists that predicts residual life
  from early-cycle data with a quantified error (~30% MAPE) and
  reasonably calibrated uncertainty bands.
- The pipeline automatically detects and fixes several kinds of real
  data-quality problems (fleet heterogeneity, censoring, sensor
  glitches) that in practice destroy the accuracy of ad-hoc models.
- It's already set up to bring in more data sources (multi-dataset
  architecture via `combine_capacity_only`).

The "2% savings" claim can only be made after running this on real
**client** data and measuring the error on their own fleet — that is
exactly what's offered as a pilot (see `docs/GO_TO_MARKET.md`).

## 6bis. Second-life applicability (raised by a real pilot conversation)

A prospective pilot partner (a second-life storage operator) asked
whether this system can give meaningful estimates when batteries enter
their system already at 60-70% state of health, with no first-life data
available. Honest answer: **not yet, and there's real reason to doubt it
would transfer well without validation.**

Why: every dataset used anywhere in this report (NASA, CALCE, Severson)
is first-life cycling data starting near 100% nominal capacity. The
feature-target relationship the model learned is specific to that early
degradation regime. Batteries entering second life at 60-70% SoH are
already at or near the accelerated, less linear "knee" degradation phase
that's well documented in battery-aging literature — there's no strong
basis to assume the same early-cycle signal predicts remaining life the
same way there.

**What was done about it:**

1. **Architecture**: `compute_eol_80()` now accepts an optional
   `reference_capacity` mapping, so the EOL80 threshold can be defined
   relative to a battery's true original nominal capacity instead of
   always relative to wherever the provided data happens to start. This
   makes the pipeline *capable* of handling a second-life framing
   correctly — it does not make it *validated* for one. Zero second-life
   data has been run through this pipeline as of this writing.
2. **Reference datasets identified for future validation** (not yet
   accessed — hosted on OSF/Stanford servers outside this environment's
   network access):
   - Moy, Khan, Fasolato, Pozzato, Allam, Onori (2024), "Second-life
     lithium-ion battery aging dataset based on grid storage cycling,"
     *Data in Brief* 57, 111046 — 6 NMC cells, real first-life-to-second-life
     transition, grid storage duty cycles, Stanford Energy Control Lab.
   - Cui, Khan, Pozzato, Singh, Sharma, Onori (2024), "Taking second-life
     batteries from exhausted to empowered," *Cell Reports Physical
     Science* 5, 101941 — 8 retired Nissan Leaf cells, 15 months of grid
     storage cycling, closer to a real EV-fleet second-life scenario than
     any single-cell lab dataset.
3. **Next step, concretely**: get early second-life cycle data (first
   15-20 cycles after entering second-life service) plus known outcomes
   for a sample of batteries — either from the pilot partner directly,
   or from the Stanford datasets above — and run the same
   leave-one-battery-out validation used everywhere else in this report.
   Until that's done, any second-life prediction from this system is an
   untested extrapolation, and should be presented as exactly that.

**Update — real second-life data obtained (August 2026):** access was
gained to part of the actual Moy/Khan/Onori dataset referenced above (6
INR21700-M50T cells, Stanford SECL, real second-life grid-storage
cycling, raw Arbin RPT exports). This is a genuine, if small, first look
at real second-life behavior — not another public benchmark, but the
actual target domain.

**Two more real data-quality issues found and fixed while integrating it**
(bugs #9 and #10, continuing the numbering from section 3):

9. **Cumulative capacity across sub-steps, not a clean reading**: the
   naive approach (max of the Discharge_Capacity(Ah) column across a
   whole RPT file) gave values 4-10x larger than the cells' nominal
   capacity and wildly inconsistent between files, because the RPT
   protocol bundles a formation charge/discharge, a reference discharge,
   and a long grid-duty-cycle simulation all under one Cycle_Index, and
   Arbin's capacity counters accumulate across those sub-steps. →
   `second_life_loader.py` isolates the single, short constant-current
   discharge sub-step (identified by a sustained current below
   -1.0A) rather than taking the file-wide maximum.
10. **Silent protocol/rate change for two of the six channels**: for V4
    and W10 specifically, the reference-discharge current dropped from
    ~-4.3/-4.6A (2022-2023 campaign) to ~-1.05A (2024-2025 campaign) — a
    ~4x change not explained by aging, most likely a channel
    reconfiguration between test campaigns. Taking those later readings
    at face value would have shown a fake ~77% "capacity cliff" for
    those two batteries. → Excluded automatically: the loader computes
    each battery's own typical discharge-current magnitude and flags any
    reading that falls outside the expected 3.5-5.5A band as
    incomparable, rather than silently including it.

**Update — full dataset obtained (August 2026):** the initial upload
covered 7 of 18 cycling rounds (65 checkpoints); the complete release
(2.03GB across 3 archives, integrity-verified via sha256 against the
values the user copied from GitHub) covers all 18 rounds — **186
checkpoints across the same 6 batteries**, spanning October 2022 to
January 2025 (up to 813 days of real second-life service).

| Battery | Capacity loss | Observation span | Checkpoints |
|---|---|---|---|
| G1 | 4.21% | 813 days (Oct 2022 – Jan 2025) | 34 |
| V5 | 5.62% | 813 days | 34 |
| W8 | 4.30% | 813 days | 34 |
| V4 | 3.70% | 519 days (Oct 2022 – Mar 2024) | 28 |
| W10 | 3.38% | 519 days | 28 |
| W9 | 3.14% | 519 days | 28 |

(V4/W10's later 2024-2025 readings are still excluded for the
discharge-rate mismatch described above — bug #10 — now confirmed against
6 flagged files instead of 2, at the same magnitude, in the fuller data.)

**Still zero batteries have crossed EOL80**, even at up to 2.2 years of
real service — confirming this isn't a fluke of a short observation
window. Fade rate is a slow, fairly narrow band: 1.6-2.4%/year across all
six cells (`compute_fade_rate()`, a linear fit — see caveats in its
docstring about not assuming that rate holds near end-of-life).

**A fade-rate LOBO-CV validation was run** (predict %/year fade from the
first 8 checkpoints ≈ 6 months, using the same `extract_early_cycle_features`
+ `leave_one_battery_out_cv` machinery as everything else in this
package): MAE=0.2 pp/year, MAPE=12.7%, but **80%-interval coverage=33%**
and, more importantly, **n=6 is nowhere near enough to conclude anything**.
With only six batteries whose fade rates already sit in a narrow
1.6-2.4%/year band, a model that just predicted "the group average" for
every battery would already score a low MAE — this result is consistent
with that, not with genuine early-signal predictive skill. Do not repeat
the 12.7% MAPE figure as if it were comparable to the NASA/CALCE/Severson
validations elsewhere in this report; it isn't, at this n.

**What this dataset is genuinely useful for right now, honestly:**
- A real, verified data point for a second-life pilot conversation: "these
  specific second-life cells, under this specific grid-storage duty
  cycle, fade at roughly 1.6-2.4%/year" — useful operational information
  on its own, independent of any prediction model.
- A working, tested extraction pipeline (`second_life_loader.py`) ready
  to reprocess this dataset as more checkpoints are added, or to run
  against a different second-life fleet's RPT exports in the same Arbin
  format.
- Two more real, documented data bugs (see §3, bugs #9-10) — the pattern
  holds: real data breaks naive assumptions every time it's touched.

**What it is not yet:** evidence that early second-life cycles predict
long-term fade behavior. Answering that needs either many more batteries
in this same duty cycle, or enough additional time for these six to show
real divergence in their fade trajectories.

## 7. Prioritized technical roadmap

1. More data from a single homogeneous family (target: 50+ batteries of
   one chemistry/manufacturer) — this is the only thing that has
   actually moved the needle in this validation.
1bis. **Second-life data**: 186 checkpoints across the 6 real batteries
   in §6bis are integrated and being tracked. `compute_fade_rate()` (the
   %/year target, since no battery has an EOL80-crossing event yet) is
   implemented and validated end-to-end via
   `pinn-bms inspect-second-life` — but at n=6, treat the current
   MAPE=12.7% as a demonstration that the pipeline runs, not as evidence
   the model has learned anything real (see §6bis for why). The concrete
   next step is more batteries in this same duty cycle, not more
   feature engineering on six data points.
2. Survival model (Cox / AFT) instead of excluding censored batteries —
   recovers signal from the 8 excluded batteries.
3. **Conformal prediction instead of independently-fit quantiles.** The
   §5bis finding (56% real coverage vs. an 80% target on the
   Severson/MIT benchmark, n=123) shows that fitting three separate
   quantile models doesn't calibrate well outside very small datasets.
   Conformal prediction gives real coverage guarantees, not approximate
   ones — this is the correct fix, not another patch.
4. Robust smoothing (rolling median) as an alternative/complement to the
   N-consecutive-cycles confirmation for EOL80, evaluated with the same
   test suite.
5. Real physics: an Arrhenius/capacity-fade-style residual term in the
   loss — validated against the current baseline, not blindly replacing
   it.
6. Minimal API (`predict_with_uncertainty` already exists) wrapped in
   FastAPI — already implemented as a demo, see `api.py` and
   `pinn-bms serve`.
