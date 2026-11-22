# Work Plan

Where the project is going. Completed work is recorded in
[WORKLOG.md](WORKLOG.md), and the approved scope is in
[documents/proposal.md](documents/proposal.md).

**Last updated:** November 22, 2026

## Status

| Milestone | Due | State |
| --- | --- | --- |
| Written proposal | Sept 15, 2026 | Submitted |
| Data acquired and cleaned | Sept 28, 2026 | **Done, four days early** |
| Modeling table and baselines | Oct 19, 2026 | Done |
| Midterm presentation and report | Oct 20, 2026 | **Done. Report 49/50, presentation 25/25** |
| Model trained, tuned, audited | Nov 9, 2026 | **Done Nov 21.** Six models tuned on the same time folds, LightGBM chosen |
| Final evaluation and draft report | Nov 30, 2026 | **Final evaluation done Nov 22.** Draft report not started |
| Final report and presentation | **Dec 8, 2026** | Not started |

**All code is done as of November 22, 2026.** What remains is the final report
and the presentation. The final rubric was posted November 4: the report extends
the midterm report and adds Experiments, Discussion and Future Work; the
presentation is 12 to 15 minutes including Q&A, every member speaks, and timing
is now graded.

## Who owns what

The remaining work is split three ways. Recorded September 27, 2026.

| Person | Owns | Covers |
| --- | --- | --- |
| Hashim Khan | EDA | Exploratory analysis of the modeling table, which the project spec requires. Task 8. |
| Mrgaj Iyer | Baseline models | The threshold rule and logistic regression. Tasks 5 and 6. |
| Tyler Katz | Final tuning and evaluation | XGBoost, tuning, calibration against `modeling_calib.parquet`, and the final evaluation on test. The Nov 9 and Nov 30 milestones. |

Column meanings, dataset sizes and what to drop before fitting are in
[documents/data_card.md](documents/data_card.md). Read it before loading the data.

## Current phase: final report and presentation

### Where the code stands

The seven-step code plan from November 10 is complete.

| # | Step | Owner | State |
| --- | --- | --- | --- |
| 1 | Tune logistic regression | Mrgaj | Done |
| 2 | Build and tune LightGBM | Mrgaj | Done; grid widened and rerun Nov 21 |
| 3 | Score every untuned model on the same 4 time folds | Everyone | Done |
| 4 | Widen searches whose best value sits on a grid edge | Hashim, Tyler | Done; random forest and XGBoost rerun on the current data Nov 21 |
| 5 | Score each tuned model once on calib, save `<model>_calib_preds.csv` | Everyone | Done |
| 6 | Compare on calib, pick the best | Tyler | Done, `Models/Comparison/MODEL COMPARISON.ipynb`: LightGBM |
| 7 | Calibrate the chosen model and score test once | Tyler | Done, `Models/Final_Evaluation/final_evaluation.ipynb` |

Also done: the decision tree read-out (section 8 of its notebook) and
permutation importance for LightGBM
(`Models/Final_Evaluation/feature_importance.ipynb`).

**Headline results, for the report:**

| | Calibration (Nov to Dec 2024) | Test (2025) |
| --- | --- | --- |
| LightGBM PR-AUC | 0.1183 | 0.1088 (95% interval 0.099 to 0.118) |
| SMART 5 rule PR-AUC | 0.0073 | 0.0068 |
| Failures caught at the rule's own budget, LightGBM against rule | 72.3% against 50.3% | 69.0% against 52.5% |
| Precision at 1 replacement per 1,000 | 22.2% | 20.4% |

**Figures ready for the report and slides:** `Models/Comparison/` holds PR-AUC
with intervals and failures caught by budget (calib);
`Models/Final_Evaluation/` holds failures caught by budget (2025), the
calibration curve (calib and test) and LightGBM permutation importance.

### What remains

Assignments as sent to the team on November 5, 2026.

| Task | Owner | State |
| --- | --- | --- |
| Create `final_report.md` from the midterm report | Tyler | Not started |
| Revise each midterm section and state where the project changed course | Section authors | Not started |
| Experiments section | Mrgaj | Not started |
| Future Work section | Hashim | Not started |
| Discussion section (why LightGBM won, what cannot be concluded) | Everyone | Not started |
| Figures, export to `final_report.pdf`, Blackboard upload | Tyler | Not started |
| AI-use disclosure | Everyone | Not started |
| Slides (about 10 to 14), split the talk, rehearse with a timer, commit `final_slides.pdf` | Everyone | Not started, target Dec 6 |
| Weekly commits and `WORKLOG.md` entries | Everyone | Ongoing |

**AI use is allowed in the final under the same rules as the midterm**
(McSweeney, in person, November 22): every use is documented per person in the
AI-use disclosure. Grading depends on being able to defend the work verbally in
class.

### The modeling table

| split | period | rows | positives | prevalence |
| --- | --- | --- | --- | --- |
| train | 2023-01-01 to 2024-10-21 | 169,827 | 8,087 | sampled to 20:1 |
| calib | 2024-11-01 to 2024-12-20 | 297,009 | 328 | 1 in 905, true |
| test | 2025-01-01 to 2025-12-15 | 3,521,973 | 3,722 | 1 in 946, true |

94 columns: 28 sensors as first, last and delta within the window (84), plus
`capacity_bytes`, `model`, `days_observed`, `days_span`, `drive_days_to_date`,
`serial_number`, `window`, `window_first_date`, `window_last_date` and `label`.

**Recovery is 91.4%:** 12,137 of the 13,282 failure events in the source become
positives. The missing 8.6% is structural and not a defect: a drive that fails in
its first observed window has no preceding window to label, the final window of
the data has no successor to read the outcome from, and windows whose label
period straddles a split boundary are discarded by the buffer described in D2.

**Calibration and test prevalence agree to within 5% of each other** (1 in 905
against 1 in 946) across two independently held-out periods, which is the
strongest available evidence that the labeling is not drifting.

## How to model against this table

The table is not a fresh dataset, it is a pre-split one, so several steps from
Geron chapter 2 invert. **Everything below is a difference from the class
workflow, not a restatement of it.**

### The five columns that are not features

Drop these before fitting: `serial_number`, `window`, `window_first_date`,
`window_last_date`, and `label`.

`window` is the one to watch. It is an integer that increases with time and will
look like a strong feature to any model, while carrying nothing but the date.

### Do not split the data again

**No `train_test_split`, no `StratifiedShuffleSplit`.** The three files are the
split, made chronologically on purpose. A random split would put a drive's
January window in training and its February window in test, which is exactly the
leakage the chronological cut and the boundary buffer exist to prevent.

### Cross-validation has to be time-aware

**Plain `KFold` and `cross_val_score` leak inside the training split**, the same
way a random train/test split would. Use `TimeSeriesSplit`, or build folds by
hand on ordered ranges of the `window` column.

This is the easiest mistake to make here, because `cross_val_score` is the
function chapter 2 reaches for on every model it fits.

### Preprocessing differs per model

| Model | Imputation | Scaling | Encoding for `model` |
| --- | --- | --- | --- |
| Threshold rule (baseline 1) | none | none | none |
| Logistic regression (baseline 2) | required | required | required |
| XGBoost | not needed, handles NaN natively | not needed | required |

- **Baseline 1 fits nothing at all.** It is `smart_5_raw_last > 0`, the rule
  operators use today. No pipeline, no training. It is the number every later
  model has to beat.
- **Logistic regression needs both.** The sensors have genuine missing values, and
  the raw counters span many orders of magnitude (power-on hours in the tens of
  thousands next to reallocated sector counts in the single digits).
- **`model` is a string with 63 categories in train** (72 hard drive models across the whole fleet,
  so test may hold models train never saw). `ColumnTransformer` with one-hot is
  the straightforward choice. **Avoid target encoding**, which fits on the label
  and leaks unless the folds are handled carefully.

### Recalibration, which the class has not covered

**The training split was sampled to 20:1, so the model learns a base rate of
about 1 in 21 when reality is about 1 in 946.** Its predicted probabilities will
be far too high. They are still correctly *ranked*, which is why the proposal
treats ranking metrics as primary, but the probabilities themselves mean nothing
until they are corrected.

`modeling_calib.parquet` exists for this and nothing else. Fit on train, then
calibrate the fitted model against calib, which is at true prevalence.
`sklearn.calibration.CalibratedClassifierCV` is the tool. **`cv="prefit"` was
removed in scikit-learn 1.9 (the version in `.venv`):** wrap the fitted model in
`sklearn.frozen.FrozenEstimator` instead, which keeps it unchanged while only the
calibrator is fit.

**Validate the calibration before relying on it**, per risk 2 in the proposal. If
it does not transfer, drop probability claims and report rank-based precision and
recall at budget only. **Done November 22: it transferred in part. See D6.**

### Do not touch the test set until the end

Chapter 2's data snooping rule, and it matters more here than in a class
exercise. Use train for fitting, calib for calibration and for choosing any
threshold. Every look at test spends some of its value, and there is no second
2025 to fall back on.

### Metrics

Already settled in the proposal, and they are not the class defaults:

- **Primary: precision and recall at a fixed replacement budget.** Replace the
  top N drives per thousand, then report what share of those were genuinely about
  to fail and what share of all failures were caught, against both baselines.
- **PR-AUC, not ROC-AUC.** ROC-AUC flatters models on imbalanced data.
- **A calibration curve.**
- **Never accuracy.** At 1 positive in 946 windows, always predicting "no
  failure" scores 99.89%.

## Decisions made

**D1. Window stride: non-overlapping.** Decided September 24, 2026. Sliding daily
windows would give about 30 overlapping positives per failing drive, each sharing
29 days of telemetry with the next, so near-duplicate rows would land on both
sides of the split and the metrics would measure memorization. Non-overlapping
also matches the approved wording literally. The cost is that less of the data is
used and production scoring would run monthly rather than daily, which belongs in
the report as a stated v1 tradeoff.

**D2. The chronological cut wins, with a buffer.** Decided September 24, 2026.
The proposal asks for splits that are both chronological and grouped by drive,
and a drive in service across the boundary cannot satisfy both. Rather than drop
those drives, which would bias the later splits toward newly installed and
therefore young drives, any window whose label period falls on the other side of
a boundary is discarded. A drive may appear in more than one split, but never
with overlapping or adjacent evidence: the smallest window gap for the 113,178
drives present in both train and test is 4 windows, verified again on
September 30, 2026. The strict variant
is available behind `--drop-boundary-drives` if the team prefers it.

**D3. SMART 187 and 188 are excluded.** Decided September 24, 2026. Both sit at
35% coverage across the fleet, which is a manufacturer split rather than random
missingness, so including them would import exactly the failure mode described in
risk 1. **The proposal's Data section needs correcting in the midterm report:** it
implies the literature-supported attributes all exceed 97% coverage, which holds
for SMART 5, 9, 194, 197 and 198 and does not hold for 187 and 188.

**D4. LightGBM is the final model.** Decided November 21, 2026, by a rule set
out in `Models/Comparison/MODEL COMPARISON.ipynb` section 6 before its bootstrap
ran. LightGBM led on calib PR-AUC but was statistically tied with XGBoost and the
random forest (paired bootstrap, 1,000 draws), so the tie was broken on time-CV
PR-AUC, where LightGBM also led. It is the best-supported choice, not a clear
winner, and the report should say so.

**D5. Sigmoid calibration, not isotonic.** Decided November 22, 2026. Lower
out-of-fold Brier score on calib (0.001028 against 0.001035), two parameters
instead of a step function, and it keeps the ranking intact (isotonic collapsed
the scores to 170 distinct values).

**D6. Probabilities are reported, with their limit stated.** Decided November
22, 2026. On 2025 the calibrated probabilities beat a constant on Brier score
but expected 23% more failures than happened, almost all in the top decile. The
report presents ranking metrics as the primary result, reports the
probabilities as useful for ranking and rough sizing but not for promising an
expected number of failures, and names periodic recalibration on recent months
as future work.

**D7. Feature importance on the chosen model only, and no anomaly detection
pass.** Decided November 21 and November 10, 2026. The rubric asks why the best
model won, not for importance on every model; permutation importance is
measured on LightGBM. Isolation Forest was mentioned in class but is not in the
final rubric.

## Risks being actively watched

Full statements, mitigations and fallbacks are in the proposal. Current state:

1. **Missing SMART columns tracking manufacturer rather than chance.** Now
   concrete rather than hypothetical: SMART 187 and 188 sit at 35% coverage,
   which is a manufacturer split, not random missingness. See D3.
2. **Class imbalance and recalibration transfer. Tested November 22, 2026:
   partial transfer.** Calibrated on Nov to Dec 2024, the model's probabilities
   over-predict 2025 failures by 23%, concentrated in the highest-risk decile.
   Ranking is unaffected. See D6.
3. **Distribution shift between training years and the test year. Measured
   September 24, 2026, and it is real.** The failure rate per drive-day falls
   steadily across the three years:

   | year | average drive-days per failure |
   | --- | --- |
   | 2023 | about 21,000 |
   | 2024 | about 22,700 |
   | 2025 | about 27,000 |

   **In the modeling table that becomes a 30% gap in base rate between the period
   we fit on and the period we are judged on:** training sits at roughly 1
   positive in 722 windows before sampling, test at 1 in 946. A model that learns the 2023 and
   2024 base rate will systematically over-predict on 2025.

   **This is why the calibration slice sits at the end of the training span rather
   than being drawn from all of it.** Calibration (November and December 2024) is
   at 1 in 905 and test is at 1 in 946, about four and a half percent apart, because they are
   adjacent in time. Calibrating against the full training span would have
   imported the 2023 base rate and biased every predicted probability upward.

   **Drive model mix, checked November 22, 2026.** Drive models never seen in
   training make up 2.2% of test windows and 147 of its 3,722 failures. LightGBM
   catches 22.4% of those failures at the rule's budget, against 70.9% on
   familiar models (the rule catches 10.2%). By vendor, LightGBM beats the rule
   everywhere; Toshiba is the weakest for both. This belongs in the report's
   limitations.

   **For the report:** this belongs in the results section as a property of the
   data, not as a caveat at the end. It is the clearest evidence that the
   chronological split was the right choice, because a random split would have
   hidden it completely.
4. **Data volume outrunning the schedule.** Closed. The full narrowing pass over
   314 million rows runs in about four minutes, and the proposal's fallback to a
   reduced quarter range is not needed.

## How the data is shared

The 12.2 GB of raw archives and the 6.1 GB narrowed dataset stay local to each
machine and are gitignored. What is committed is the scripts that rebuild them,
so anyone can reproduce them from the public archives. Reproduction steps are in
[README.md](README.md).

**Nothing under `data/` is committed.** The scripts reproduce all of it from the
public archives, and reproduction steps are in [README.md](README.md).

**The three modeling files are distributed to the team directly, by email**,
because `modeling_test.parquet` is 141 MB and GitHub rejects any file over 100 MB.
Rather than split the set across two distribution methods, all three travel the
same way.

| File | Size |
| --- | --- |
| `modeling_train.parquet` | 9.0 MB |
| `modeling_calib.parquet` | 13.0 MB |
| `modeling_test.parquet` | 141.4 MB |

**If any of the three is rebuilt, it has to be re-sent.** That is the cost of
distributing data outside version control, and it is why the scripts and the
locked column list are committed: the files can always be regenerated identically
from them. Anyone unsure whether their copy is current should rerun
`scripts/build_modeling_table.py` and check the row counts against the table in
the modeling table section above.

**Rebuilt September 30, 2026. Delete any copy from September 27.** The training
split's negative sampling used a seed that changed on every run, so rebuilds
drew different negatives. It now uses a fixed seed, and a second build was
compared against the first and matched exactly. Calib and test were never
sampled and are unchanged apart from the SSD fix.
