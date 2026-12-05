# Predicting Hard Drive Failure from Fleet Telemetry

## Changes Since the Midterm

The midterm lost a point for excessive length, this report trims the carried-over sections and replaces the midterm's plans with results. Six things changed:

- **The best model is LightGBM, not logistic regression.** We tuned six model families (Section 7). LightGBM, XGBoost and the random forest tied statistically, and LightGBM won a tie-break set in advance (Section 7.6).
- **All models share one wider feature set.** The midterm planned a narrow set without S199. All six models now take the same 40 inputs, adding S1, S3, S7, S192 and S199 (Section 4.2). S1 became the third most important input (Section 8.5).
- **Logistic regression scores 0.0750 on the calibration split, not 0.082.** The midterm version used different inputs and default settings; we did not isolate which change caused the drop.
- **The SVM trains on the full training split, not a sample.** It approximates its kernel (Nystroem) and fits a linear SVM.
- **F1 is not reported for the final model.** F1 needs one threshold, while operators work to a replacement budget, so we report precision and recall at fixed budgets. Missed failures, false alarms and drive age are in Section 9.3.
- **Calibrated probabilities carry a stated limit.** On 2025 they expect 23% more failures than happened, so ranking metrics are the primary result (Section 8.2).

## 1. Problem

Data centers store their data on hard drives, which have moving parts and eventually fail, putting that data at risk. Failures are individually rare (about 1.3% of Backblaze's drives a year), but across hundreds of thousands of drives that is about a dozen a day, and nobody knows in advance which ones. Operators usually replace a drive once a warning counter trips, yet only 47.9% of failing drives in our data showed any bad sectors in their last 30 days. We predict whether a drive will fail in the next 30 days from its last 30 days of readings and how they changed. Operators have a fixed budget of spare drives and technician hours, so the output is a ranked list, riskiest first.

## 2. Stakeholders and Significance

**Data center and cloud storage operators** such as Backblaze run hundreds of thousands of drives. Backblaze splits each file into 20 pieces on 20 servers, 17 holding data and 3 holding backup pieces,[^backblaze_durability] and each failed drive uses up part of that margin until it is replaced and rebuilt. With a fixed budget, operators need to know which drives to replace first; a ranked list turns some emergency replacements into planned ones.

**Enterprise IT teams** run far fewer drives. At about 1.3% a year,[^backblaze_drivestats] 500 drives see 6 or 7 failures a year: too few to learn from, and an outage they may lack the spares to absorb. A model trained on a large fleet gives them a warning they could not build.

**Drive manufacturers** choose which readings their drives report, and those readings are inconsistent: normalized temperature is the actual temperature for Seagate, a constant 100 for Toshiba and about 59 for WDC, though all run at 32 to 35 °C. Evidence of which readings predict failure could help standardize reporting.

## 3. Related Work

Drives are mostly monitored with fixed thresholds. Backblaze found that 76.7% of failed drives had one of its five watched counters above zero, against 4.2% of working drives, so 23.3% gave no warning.[^klein2016] At Google, Pinheiro, Weber and Barroso found a drive 39 times more likely to fail within 60 days after its first scan error, yet over 56% of failed drives showed none of the four strongest signals; they concluded that these readings alone are unlikely to predict individual failures.[^pinheiro2007] Schroeder and Gibson found real replacement rates of 2 to 4% a year, far above the 0.88% that datasheets imply.[^schroeder2007]

Machine learning combines readings instead. Murray, Hughes and Kreutz-Delgado beat the built-in threshold alarm with SVMs and naive Bayes.[^murray2005] Li et al.'s decision trees caught over 95% of failures with under 0.1% false alarms, and their regression tree gave each drive a health score.[^li2014] Botezatu et al. predicted disk replacements in production data centers.[^botezatu2016] On the same Backblaze data, Aussel et al. compared SVMs, random forests and gradient-boosted trees, reaching over 95% precision and 67% recall on one year.[^aussel2017] Lu et al. reached a combined precision and recall score of 0.95 ten days ahead, but only by adding performance and location data, which supports Pinheiro's ceiling.[^lu2020] Amram et al. argue that operators need interpretable models to act on them.[^amram2021]

We extend this work in three ways. We test on an unseen year (train on 2023 and 2024, test on 2025), where Aussel et al. and Lu et al. stayed within one short window; this matters because the failure rate per drive-day fell from about 1 in 21,000 in 2023 to 1 in 27,000 in 2025. We rank drives and count failures caught within a replacement budget, turning Li et al.'s health score into the operator's actual decision. And we compare six models over three years. We inherit Pinheiro's ceiling, since the public data holds only SMART readings. The studies differ in data, horizon and metric, so their numbers are not directly comparable to ours.

## 4. Dataset

### 4.1 Source

Our data is Backblaze's Drive Stats, a daily snapshot of every operational drive in its fleet.[^backblaze_drivestats] Each row is one drive on one day: date, serial number, model, capacity, SMART readings (raw and normalized) and a failure flag, released as one zip file per quarter. We used Q1 2023 to Q4 2025. Backblaze allows public use with citation, but the data itself may not be sold.[^backblaze_drivestats] It is not stored in our repository; our [README](https://github.com/tkatz123/IST-707-Group-Project#reproducing-the-dataset) lists how to download the twelve archives and rebuild the modeling tables with `scripts/build_dataset.py` and `scripts/build_modeling_table.py`, which is deterministic.

### 4.2 Size and Features

The twelve quarters hold 314,457,081 drive-days (about 110 GB as CSV), roughly 235,000 to 333,000 drives a day. Only the 179 columns present in every quarter are usable, and we kept 33: five identifiers (date, serial number, model, capacity, failure flag) and 14 SMART attributes, raw and normalized. We excluded SMART 187 and 188, which only 35% of drives report, depending on the manufacturer, so a model could learn the brand instead of health. Removing 22 SSD boot drive models (1.142% of rows) left 310,866,734 drive-days across 72 hard drive models, correcting our proposal (13 SSD models, 0.78%, and over 97% coverage for the best-supported attributes).

We grouped each drive's days into non-overlapping 30-day windows on a fixed calendar from January 1, 2023, giving 3,988,809 drive-windows. For each SMART value we record the first reading, the last reading and the change between them; with five drive descriptors, that makes 89 candidate features. The label is 1 if the drive fails in the next window. Of 13,282 failures, 12,137 (91.4%) could be labeled; the rest fall in a drive's first window, the final window or at a split boundary.

**Model inputs.** All six models take the same 40 inputs: first, last and change for 12 raw SMART attributes (S1, S3, S4, S5, S7, S12, S192, S193, S194, S197, S198, S199), power-on hours (S9) as age, capacity, days observed, and vendor (Seagate, Toshiba, WDC, HGST, other), one-hot encoded. Normalized values are dropped because they lose detail and encode the vendor (Section 5.4), and S10 is always zero. XGBoost and LightGBM handle missing values natively; the other models use the median plus a missing-value indicator.

| Split | Period | Rows | Failures | Failure rate |
|---|---|---|---|---|
| Train | Jan 1, 2023 to Oct 21, 2024 | 169,827 | 8,087 | sampled, 20 healthy per failure |
| Calibration | Nov 1 to Dec 20, 2024 | 297,009 | 328 | 1 in 905 (true rate) |
| Test | Jan 1 to Dec 15, 2025 | 3,521,973 | 3,722 | 1 in 946 (true rate) |

We split by time. Before sampling, training had about 1 failure per 722 windows, so we kept every failure and 20 healthy windows for each. Sampling inflates predicted probabilities, so the calibration split, at the true rate, corrects them; it sits at the end of training so its rate (1 in 905) matches the test year's (1 in 946). A window is kept only if the 30 days it predicts fall in the same split, so no information crosses a boundary.

### 4.3 Why We Trust It

Backblaze collects the data automatically from drives it owns, records failures itself and has published the data since 2013;[^backblaze_drivestats] Aussel et al. used it too.[^aussel2017] Our cleaned 2025 data holds 116,161,686 drive-days, within 0.5% of Backblaze's published 115,638,676, and its published 2025 failure rate of 1.36% matches the roughly 1.3% in Section 1. Our own checks: no drive appears twice in a window, the splits do not overlap in time, 99.96% of training failures fall in the drive's last window, temperatures range from 13 to 59 °C, power-on hours advance 24 a day, and no raw counter is negative. The worst missing column, S197 (2.2% of training rows), is missing only on two Toshiba models that do not report it (`eda/EDA_HDD_Failure.ipynb`).

The data has limits. It comes from one company's fleet, so results may not transfer to other hardware. Backblaze does not define "failed", so we use its flag as given. SMART encoding differs by vendor (Section 5.4). About 0.2% of rows show a counter that should only rise going down, too few to matter. And 23 training rows with unknown capacity are kept as missing, since 5 are failures.

## 5. Exploratory Data Analysis

The EDA (`eda/EDA_HDD_Failure.ipynb`) uses only the training and calibration splits. Random down-sampling leaves each class's readings unbiased, so within-class comparisons use train, while real-world failure rates use calibration, which keeps the natural rate. Because most SMART counters are zero for most drives, we used non-parametric and exact methods: χ² tests, Spearman correlation, Kruskal–Wallis, Wilcoxon signed-rank, and Wilson and Poisson intervals.

### 5.1 Class Imbalance and Prior Shift

Train has 1 failure per 20 healthy windows (4.76%), calibration 1 in 905 (0.110%), a 43× gap. Undoing the sampling (each kept healthy window stands for about 36) gives a train-period rate of 0.139%, close to calibration's, so sampling causes most of the gap. Accuracy is therefore useless (predicting "healthy" scores about 99.9%), and a model trained at 20:1 over-predicts failure, so we rank with PR-AUC and recalibrate on the calibration split.

### 5.2 Analysis 2: Who Fails? Manufacturer, Model and Age

On the calibration split, HGST drives fail at 2.61% a year, about 3× WDC's 0.85%, with an interval that overlaps no other vendor's. Across the 15 models with at least 5,000 windows, failure depends on the model (χ² = 113.9, dof = 14, p ≈ 10⁻¹⁷), but weakly (Cramér's V = 0.020). Because failure varies by vendor, a model could learn brand instead of health (Sections 8.4 and 10.3). Failure does not follow the classic reliability curve: 0.92% a year in year one, 0.68% in year two, a peak of 3.56% at 5 to 6 years, then 1.48% at 7 to 8 and 0.88% at 8 to 10. By capacity:

| Capacity | 8 TB | 12 TB | 14 TB | 16 TB | 22 TB |
|---|---|---|---|---|---|
| AFR | 1.46% | 2.21% | 1.67% | **0.83%** | 1.27% |

### 5.3 Analysis 3: SMART Signatures of Failing vs Healthy Drives

| Attribute | % non-zero, healthy | % non-zero, failed | Odds ratio (95% CI) |
|---|---:|---:|---:|
| S5 Reallocated Sectors | 3.4% | **47.9%** | 25.9 (24.6–27.3) |
| S197 Current Pending Sectors | 1.2% | **41.5%** | **59.0 (55.4–62.9)** |
| S198 Offline Uncorrectable | 0.8% | **30.9%** | 55.9 (52.0–60.2) |
| S1 Read Error Rate | 42.1% | 57.3% | 1.84 |
| S7 Seek Error Rate | 42.0% | 54.8% | 1.67 |
| S192 Power-Off Retract | 87.7% | 89.9% | 1.24 |
| S199 UltraDMA CRC Errors | 1.4% | 1.6% | 1.09 (0.9–1.3) |
| S3 Spin-Up Time | 50.4% | 35.3% | 0.54 |

S4, S9, S12, S193 and S194 are always non-zero and S10 always zero, so they have no odds ratio. S5, S197 and S198 are the strongest warning signs, and the final model relies most on S197 and S5 (Section 8.5). Yet about half of failing drives have S5 = 0: drives that fail suddenly (electronics, motor or heads) give no warning, which caps the recall SMART can reach.

### 5.4 Analysis 4: Raw vs Normalized SMART Values

Each attribute has a raw value and a vendor "normalized" score from 1 to 253, computed by an unpublished formula. Normalizing discards detail (Figure 5.1): S1 drops from 72,495 distinct values to 80, S7 from 72,332 to 48 and S9 from 53,344 to 100. Normalized S5 stays at 100 until thousands of sectors are reallocated, hiding the early warning, and Toshiba's normalized S9 bottoms out at about 40,000 hours.

![Figure 5.1](documents/images/5.4A.png)

*Figure 5.1: Distinct raw and normalized values for each SMART attribute in the training split (log scale).*

Normalized values also encode the vendor. Normalized temperature is °C for Seagate (median 32), a falling curve for HGST (median 176), a constant 100 for Toshiba and about 59 for WDC, though all run at 32 to 35 °C; S199's baseline is 100 for WDC and 200 for the others. We therefore use raw values and keep vendor as an explicit feature.

### 5.5 Analysis 5: Correlation, Redundancy and Degradation

Correlated features waste model capacity and destabilize linear coefficients. The most redundant pairs:

| Pair | Spearman ρ | Meaning |
|---|---|---|
| S4 Start/Stop ↔ S12 Power Cycles | **+0.997** | Effectively the same variable |
| S1 Read Error ↔ S7 Seek Error | +0.901 | Both encoded by Seagate as composites (a vendor artefact) |
| S9 Power-On Hours ↔ Capacity | **−0.845** | Bigger drives are newer, so age and capacity are confounded |
| S197 Pending ↔ S198 Uncorrectable | +0.803 | Related but not identical; keep both |
| S3 Spin-Up ↔ S7 / S1 / S193 | −0.74 to −0.76 | Vendor encoding again |

Whether the change within a window adds signal beyond the level:

| Attribute | AUC of level | AUC of change | % failed with an increase | % healthy with an increase | Lift |
|---|---|---|---|---|---|
| S5 Reallocated | 0.725 | 0.656 | 32.6% | 0.6% | **54×** |
| S197 Pending | 0.702 | 0.594 | 25.4% | 0.3% | **82×** |
| S198 Uncorrectable | 0.651 | 0.574 | 17.1% | 0.2% | **97×** |
| S193 Load/Unload | 0.602 | 0.567 | 80.0% | 69.8% | 1.1× |
| S9 Power-On Hours | 0.632 | 0.511 | 99.9% | 99.9% | 1.0× |

A rising error count is 54× to 97× more common in failing drives. Alone, the change ranks slightly worse than the level, because many failing drives already had errors at the window's start, so the two carry different information.

## 6. Baselines

Both baselines (`baselines/baseline_models.ipynb`) are scored on the calibration split; their 2025 results are in Section 8.3.

### 6.1 Operational Threshold Baseline

Today's rule flags a drive with any reallocated sectors (`smart_5_raw_last > 0`). On calibration it flags about 42 drives per 1,000 and catches 50.3% of drives that fail within 30 days, but only 1.3% of flagged drives fail (about 1 in 75). It answers yes or no, so the operator cannot set the budget.

### 6.2 Random Baseline

Flagging drives at random gives precision equal to the failure rate (0.11%) at any budget, recall equal to the share flagged, and a PR-AUC of 0.0011. It is the floor any learned model must beat.

### 6.3 Baseline Evaluation Metrics

The primary metric is precision and recall at a fixed budget: rank drives by risk, replace the top N per 1,000, and measure the share that were about to fail (precision) and the share of all failures caught (recall). PR-AUC summarizes the ranking over all budgets; F1 is shown for the baselines only. The rule flags more drives than either budget, so its budget figures assume N of its flagged drives picked at random: precision unchanged, recall scaled by N / 42.

| Calibration split | PR-AUC | Precision @ 1 / 1k | Precision @ 10 / 1k | Recall @ 1 / 1k | Recall @ 10 / 1k | F1 |
|---|---|---|---|---|---|---|
| SMART 5 rule | 0.0073 | 1.3% | 1.3% | 1.2% | 12.1% | 0.026 |
| Random | 0.0011 | 0.11% | 0.11% | 0.1% | 1.0% | n/a |

The rule's precision is about 12 times random's (1.3% against 0.11%), but almost every drive it flags is healthy.

## 7. Experiments

This section reports how the models were trained, tuned and compared; Section 9 interprets the results.

### 7.1 Evaluation Protocol

- **Inputs:** the 40 shared inputs (Section 4.2), built by one `build_features` function.
- **Tuning folds:** four expanding time-based folds on train, each skipping one window before validation because labels look one window ahead (28,508 to 128,057 training and 31,106 to 37,027 validation windows). Random K-fold would put a drive's later windows in training and earlier ones in validation.
- **Tuning metric:** PR-AUC averaged over the folds. Fold failures are 1 in 21 because of sampling, so fold scores sit far above calibration scores and are compared only with each other.
- **Model choice:** each tuned model was scored once on the calibration split; nothing was tuned on it.
- **Test:** 2025 was scored once, for the chosen model only (Section 8).

### 7.2 Model Families

| Model | Why it was tried | Preprocessing beyond the shared inputs |
|---|---|---|
| Logistic regression | Linear, interpretable reference; the midterm's first trained model | Median imputation with missing indicators, signed log, standard scaling; failures weighted up |
| Decision tree | A model that can be read as rules (Li et al.[^li2014]) | Median imputation with missing indicators; failures weighted up |
| Support vector machine | Used on SMART data by Murray et al.[^murray2005] | As logistic regression; RBF kernel approximated with Nystroem, then a linear SVM, so it can train on all 169,827 rows |
| Random forest | Bagged trees, compared on Backblaze data by Aussel et al.[^aussel2017] | Median imputation with missing indicators; failures weighted up |
| XGBoost | Gradient-boosted trees, also compared by Aussel et al. | None: missing values handled natively; failure weight searched |
| LightGBM | A second boosting library, with leaf-wise tree growth | None: missing values handled natively; failure weight searched |

The signed log compresses counters that span several orders of magnitude, so a few huge counts do not dominate the fit.

### 7.3 Hyperparameter Search

Each model was searched on the four folds, by grid where the space was small and by random draws otherwise.

*Table 7.1: Search space and best settings for each model.*

| Model | Search | Parameters searched | Best settings |
|---|---|---|---|
| Logistic regression | Grid, 36 combinations | `C` (0.001 to 100), penalty (l1, l2, elastic net), solver | `C`=100, l2, liblinear |
| Decision tree | Random, 100 of 4,320 | depth, leaf size, split size, criterion, `max_features`, leaf cap, pruning (`ccp_alpha`) | depth 15, leaf 100, split 10, entropy, all features, no leaf cap, `ccp_alpha`=1e-5 |
| SVM | Grid, 9 combinations | `C`, kernel `gamma` (1,000 Nystroem components) | `C`=100, `gamma`=0.0003 |
| Random forest | Random, 30 of 3,072 | trees, depth, split size, leaf size, `max_features`, leaf cap | 800 trees, depth 12, split 10, leaf 20, `max_features`=0.5, 1,000 leaves |
| XGBoost | Random, 100 of 62,208 | trees, learning rate, depth, `min_child_weight`, row and column sampling, `gamma`, L2 penalty, failure weight | 500 trees, learning rate 0.04, depth 4, `min_child_weight`=0.5, all rows, 50% of columns, `gamma`=0, L2 1, failure weight 0.5 |
| LightGBM | Random, 100 of 49,152 | leaves, learning rate, trees, `min_child_samples`, row and column sampling, L2 penalty, failure weight | 31 leaves, learning rate 0.03, 400 trees, `min_child_samples`=5, 80% of rows, 40% of columns, no L2, failure weight 1 |

For logistic regression, the random forest, XGBoost and LightGBM, the top settings scored within 0.001 to 0.003 of each other across very different values (XGBoost: 150 to 800 trees, depths 3 to 8), a plateau. Logistic regression's best `C` sits on its grid edge, but scores were flat from `C`=1 up. Some saga fits hit their iteration limit; none ranked near the top.

### 7.4 Untuned Against Tuned

Untuned models were first scored only on the calibration split, so each was rescored on the folds for a fair comparison (Table 7.2).

*Table 7.2: PR-AUC before and after tuning.*

| Model | Untuned, folds | Tuned, folds (std) | Gain on folds | Untuned, calib | Tuned, calib |
|---|---|---|---|---|---|
| LightGBM | 0.592 | **0.599** (0.032) | 0.007 | 0.1045 | **0.1183** |
| XGBoost | 0.571 | 0.595 (0.029) | 0.024 | 0.1019 | 0.1114 |
| Random forest | 0.577 | 0.581 (0.030) | 0.004 | 0.1045 | 0.1102 |
| SVM | 0.459 | 0.551 (0.029) | 0.092 | 0.0336 | 0.0856 |
| Decision tree | 0.527 | 0.548 (0.033) | 0.021 | 0.0701 | 0.0736 |
| Logistic regression | 0.532 | 0.533 (0.015) | 0.001 | 0.0739 | 0.0750 |

Only the SVM gained more than a fold standard deviation: its default kernel width (`gamma` about 0.02) bent the boundary too sharply, and every top setting used a much smaller one.

### 7.5 Reruns and Widened Grids

- **Random forest and XGBoost** were rerun on the current table (they had used one from before the last SSD models were removed: 170,205 training and 297,879 calibration windows) with wider grids: the forest's depth cap of 8 had left it below its untuned score, and XGBoost's tree cap was 150.
- **LightGBM's** first 20 draws put `num_leaves` and `min_child_samples` on their range edges. A widened 100-draw rerun barely moved the fold score (0.5985 to 0.5987) but raised calibration PR-AUC from 0.1089 to 0.1183, which shows how noisy 328 failures are.
- **Decision tree:** leaf size landed on 100, the top of its range; widening to 50 to 500 confirmed 100.
- **SVM:** the first grid chose `C`=10 and `gamma`=0.001 at its edges; a second grid chose `C`=100 and `gamma`=0.0003 (fold PR-AUC 0.551).

### 7.6 Comparison on the Calibration Split

Table 7.3 compares the six tuned models on the 297,009 calibration windows (`Models/Comparison/MODEL COMPARISON.ipynb`). Budgets follow Section 6; the decision tree's budget figures are approximate, because many windows share a leaf's score.

*Table 7.3: Tuned models on the calibration split.*

| Model | PR-AUC (95% interval) | ROC-AUC | Precision @ 1 / 1k | Recall @ 10 / 1k | Recall @ rule's budget |
|---|---|---|---|---|---|
| LightGBM | **0.1183** (0.092 to 0.155) | 0.888 | 22.2% | **58.2%** | 72.3% |
| XGBoost | 0.1114 (0.087 to 0.146) | **0.889** | **22.6%** | 55.8% | **72.9%** |
| Random forest | 0.1102 (0.083 to 0.147) | 0.879 | 21.2% | 55.8% | 72.0% |
| SVM | 0.0856 (0.062 to 0.116) | 0.881 | 14.8% | 50.0% | 68.6% |
| Logistic regression | 0.0750 (0.052 to 0.106) | 0.888 | 14.8% | 45.4% | 67.7% |
| Decision tree | 0.0736 (0.056 to 0.099) | 0.859 | 15.2% | 56.1% | 69.2% |
| SMART 5 rule | 0.0073 | 0.731 | n/a | n/a | 50.3% |
| Random | 0.0011 | 0.500 | 0.11% | 1.0% | 4.2% |

**Paired bootstrap.** We resampled the calibration windows 1,000 times and scored every model on each draw. LightGBM's lead over XGBoost was 0.0068 (95% interval -0.0073 to 0.0219) and over the random forest 0.0081 (-0.0116 to 0.0278). Both intervals include zero, so the three ensembles are tied. Its leads over the SVM (0.0326, interval 0.0058 to 0.0628), logistic regression (0.0433) and the decision tree (0.0447) all exclude zero.

**Decision rule**, set before the bootstrap was run: choose the highest calibration PR-AUC if its margin over every model excludes zero; otherwise break the tie on fold PR-AUC, which rests on 8,087 failures rather than 328. On the folds LightGBM scored 0.5987, XGBoost 0.5952 and the random forest 0.5806, so **LightGBM was chosen**. Its lead over XGBoost (0.0035) is small against a fold standard deviation of about 0.03, so XGBoost was a defensible alternative.

## 8. Best Model

LightGBM builds trees in sequence, each correcting the errors of the ones before it. This section covers its settings, calibration, 2025 results and the inputs it relies on; Section 9 explains why it won.

### 8.1 LightGBM and Its Settings

The tuned model uses 31 leaves, a learning rate of 0.03, 400 trees, at least 5 windows per leaf, 80% of rows and 40% of columns per tree, no L2 penalty and no extra weight on failures. Its fold PR-AUC is 0.5987 (standard deviation 0.032) against 0.5918 untuned. The ten best settings scored within 0.003 of each other across 7 to 31 leaves and 200 to 800 trees, so performance does not hinge on one setting. It handles missing values natively, so S197 stays missing for the two Toshiba models that lack it.

### 8.2 Probability Calibration

Trained at 20:1, LightGBM's mean raw probability on the calibration split was 0.0278 against an actual rate of 0.0011, about 25 times too high. We compared two corrections out-of-fold over five folds of the calibration split. Sigmoid (Platt) scaling had the lower Brier score (0.001028, against 0.001035 for isotonic regression and 0.001103 for a constant at the failure rate) and keeps every score distinct, while isotonic collapsed them into 170 values. The final sigmoid has a slope of 0.975 and a shift of 3.97 on the log-odds, close to what undoing the sampling implies (slope 1, shift ln(904 / 20) = 3.81). Calibration does not reorder drives, so PR-AUC is unchanged at 0.1183.

On 2025 the calibrated probabilities still beat a constant on Brier score (0.000993 against 0.001056) but expect 4,590 failures against 3,722 actual, 23% too many, almost all in the riskiest tenth (3,628 expected, 2,759 actual; Figure 8.1). They suit ranking and rough planning, not failure counts, so ranking metrics are our primary result.

![Figure 8.1](Models/Final_Evaluation/fig_reliability_calib_vs_test.png)

*Figure 8.1: Reliability of the calibrated probabilities on the calibration split (out-of-fold) and on 2025. Each point is one tenth of the windows; points on the dashed line are perfectly calibrated.*

### 8.3 Results on the 2025 Test Year

Table 8.1 compares LightGBM with both baselines on 3,521,973 test windows and 3,722 failures. The rule is scored only at its own budget, 45.9 replacements per 1,000 in 2025.

*Table 8.1: Ranking results on the 2025 test split.*

| 2025 test split | PR-AUC | Precision @ 1 / 1k | Recall @ 1 / 1k | Precision @ 10 / 1k | Recall @ 10 / 1k | Precision @ rule's budget | Recall @ rule's budget |
|---|---|---|---|---|---|---|---|
| LightGBM (calibrated) | **0.1088** | **20.4%** | **19.3%** | **5.6%** | **53.0%** | **1.6%** | **69.0%** |
| SMART 5 rule | 0.0068 | n/a | n/a | n/a | n/a | 1.2% | 52.5% |
| Random | 0.0011 | 0.11% | 0.1% | 0.11% | 1.0% | 0.11% | 4.6% |

LightGBM's PR-AUC of 0.1088 is 16 times the rule's and 103 times random (ROC-AUC 0.886 against 0.740). A bootstrap that resamples drives rather than windows, since each drive contributes about 10 windows, gives a 95% interval of 0.099 to 0.118, and LightGBM beat the rule in all 200 draws. At 1 replacement per 1,000 drives, about 1 in 5 replaced drives would have failed. At the rule's budget it catches 69.0% of failures against 52.5% (Figure 8.2): replacing the same 161,623 drives, it turns 613 more failures into planned replacements (Table 8.2).

*Table 8.2: Confusion matrix at the SMART 5 rule's budget, 2025 test split.*

| At the rule's budget | Replaced, failed | Replaced, did not fail | Not replaced, failed |
|---|---|---|---|
| LightGBM | **2,567** | 159,056 | **1,155** |
| SMART 5 rule | 1,954 | 159,669 | 1,768 |

Every figure fell slightly from the calibration split: PR-AUC from 0.1183 to 0.1088, and recall at the rule's budget from 72.3% to 69.0% (at budgets of 41.7 and 45.9 per 1,000, so that comparison is approximate). The calibration score sits at the top of the test interval, so the drop is modest and partly noise.

![Figure 8.2](Models/Final_Evaluation/fig_test_failures_caught_by_budget.png)

*Figure 8.2: Share of 2025 failures caught as the replacement budget grows, for LightGBM, the SMART 5 rule and random selection.*

### 8.4 Results by Vendor and for Unseen Drive Models

LightGBM catches more failures than the rule for every vendor; Toshiba is the weakest for both (Table 8.3).

*Table 8.3: Share of 2025 failures caught at the rule's budget, by vendor.*

| Vendor | Failures | LightGBM | SMART 5 rule |
|---|---|---|---|
| HGST | 689 | 87.5% | 67.1% |
| WDC | 404 | 71.3% | 44.8% |
| Seagate | 1,499 | 70.8% | 63.4% |
| Toshiba | 1,130 | 54.4% | 31.9% |

The clear weakness is drive models absent from training: 2.2% of test windows and 147 failures (4%). LightGBM catches 22.4% of these against 70.9% on familiar models (the rule catches 10.2%). Fleets keep adding new models, so this group will grow.

### 8.5 Which Inputs the Model Relies On

Permutation importance shuffles an input and records how much PR-AUC falls. Each attribute's first, last and change columns were shuffled together, ten times. Because the calibration and test splits already had roles, the chosen settings were refit on the last training fold and measured on its validation months (33,501 windows, 1,604 failures, unshuffled PR-AUC 0.6455). That data is sampled at 20:1, so only the drops are comparable (`Models/Final_Evaluation/feature_importance.ipynb`).

S197 pending sectors (a drop of 0.243) and S5 reallocated sectors (0.238) carry about 65% of the total drop (Figure 8.3). S1 read error rate is third (0.117, 16%), and nothing else reaches 0.022. Vendor costs 0.016, temperature 0.003 and S199 almost nothing. Shuffled one at a time, the change in S5 is the most important column (0.058, against 0.034 for its last value): the model uses how fast the count grows, which the rule ignores.

![Figure 8.3](Models/Final_Evaluation/fig_lgbm_permutation_importance.png)

*Figure 8.3: Drop in PR-AUC when each input is shuffled, LightGBM, last training fold. Whiskers show the standard deviation over ten shuffles.*

## 9. Discussion

### 9.1 Why the Three Ensembles Tied

LightGBM, XGBoost and the random forest finished within 0.009 PR-AUC of each other on the calibration split, for three reasons.

- **They learn the same concentrated signal.** All three can split on whether a counter is above zero and combine S5 with S197, and those two carry about 65% of the importance (Section 8.5). Once that is captured, little remains to separate them; most remaining errors are silent failures (Section 9.3).
- **The calibration split cannot rank them.** Its 328 failures give LightGBM an interval of 0.092 to 0.155, wide enough to contain all three, and two LightGBM runs tied on the folds differed there by 0.009.
- **Tuning found plateaus, not peaks.** Tuning moved each by less than a fold standard deviation, and the untuned random forest and LightGBM already scored 0.1045. The advantage comes from the model family, not the settings. Tuning mattered only for the SVM; logistic regression barely moved (0.532 to 0.533), having little to tune beyond its penalty.

### 9.2 Why the Tree Models Beat the Others

The ensembles beat logistic regression, the SVM and the single tree (PR-AUC 0.110 to 0.118 against 0.074 to 0.086), and the bootstrap shows the gap is real (Section 7.6). The signal has four traits that suit trees:

- **Mostly-zero counters.** S5, S197 and S198 are zero for 97 to 99% of healthy drives (Section 5.3), and what matters is whether a counter is above zero: one tree split. Logistic regression gives each signed-log counter one weight, so 0 to 1 and 100 to 101 count almost alike.
- **Thresholds.** Risk jumps at a cutoff (odds ratios of 26 to 59 for any non-zero value), which trees split on directly. The SVM's best `gamma` was very small, close to a linear boundary, so it behaved like logistic regression.
- **Interactions.** In the decision tree, windows with both S5 and S197 above zero fail 75% of the time, against 1.9% with neither. Trees nest one split inside another; a linear model only adds them.
- **Change within the window.** A rising counter is 54× to 97× more common in failing drives (Section 5.5), and the change in S5 is the model's most important column (Section 8.5).

A single tree has only one set of splits, so its scores take as many values as it has leaves, and its largest leaf holds 27.5% of training failures. Ensembles combine many trees, giving each drive its own score and a finer ranking.

### 9.3 What the Errors Show

We call a failure *warned* if the drive ended its window with S5, S197 or S198 above zero, and *silent* otherwise.

*Table 9.1: Warned and silent failures caught at the rule's budget, 2025 test split.*

| 2025 failures | Count | Share | Caught by LightGBM | Caught by SMART 5 rule |
|---|---|---|---|---|
| Warned (S5, S197 or S198 above zero) | 2,443 | 65.6% | **98.0%** | 80.0% |
| Silent (none of the three) | 1,279 | 34.4% | 13.6% | 0% |

LightGBM catches 98.0% of warned failures against the rule's 80.0%, and **1,105 of its 1,155 misses (95.7%) are silent.** Its remaining error is the ceiling Pinheiro et al. predicted:[^pinheiro2007] failures with no SMART warning. The 13.6% it catches among silent failures is the only margin left on these inputs.

False alarms mirror this: 127,745 of the 159,056 healthy drives it replaces (80.3%) showed a warning sign, against 5.5% of all healthy windows. They are damaged drives that did not fail within 30 days; some may fail later, so the count overstates waste by an amount we cannot measure.

By age (Table 9.2), recall rises from 45.6% under 1 year to about 80% from 5 years on, because young drives fail with the least warning. That is also where the model gains most over the rule (45.6% against 21.4% under 1 year).

*Table 9.2: Failures caught at the rule's budget by drive age (from S9 power-on hours), 2025 test split.*

| Age (years) | Failures | Failures per 1,000 windows | LightGBM | SMART 5 rule |
|---|---|---|---|---|
| Under 1 | 430 | 0.76 | 45.6% | 21.4% |
| 1 to 2 | 238 | 0.40 | 52.9% | 21.8% |
| 2 to 3 | 310 | 0.70 | 60.0% | 41.9% |
| 3 to 4 | 495 | 1.05 | 68.5% | 55.4% |
| 4 to 5 | 827 | 1.14 | 68.7% | 51.4% |
| 5 to 6 | 712 | 1.87 | 79.5% | 64.2% |
| 6 to 8 | 523 | 2.55 | 83.2% | 70.2% |
| 8 and over | 187 | 1.30 | 80.7% | **84.0%** |

### 9.4 What This Means for Operators

At the rule's budget, the model would have caught 2,567 of 2025's failures instead of 1,954, cutting unplanned failures from 1,768 to 1,155, a third fewer, with about as many healthy drives replaced (159,056 against 159,669). Each of those is a drive replaced before it erodes the redundancy margin (Section 2). The operator can also set the budget: at 1 per 1,000, 1 in 5 replacements would have failed (20.4%), against about 1 in 83 for the rule at its own budget, and at 10 per 1,000 the model catches 53.0% of failures.

Three limits apply:

- **It ranks; it does not forecast.** Its probabilities over-predicted 2025 by 23%, so sizing spare stock from them would overbuy without recalibration.
- **Redundancy is still needed.** A third of failures are silent, and it catches 13.6% of those.
- **It transfers best to similar fleets.** On unseen drive models it catches 22.4% against 70.9%, so an enterprise team with different drives would see weaker results.

For manufacturers, S197 and S5 carry about 65% of the signal and S1 16%, while temperature and S199 add almost nothing. S1's encoding differs by manufacturer (Section 11.2); a standard encoding would let operators trust it.

### 9.5 Surprises

- **The rule beats the model on the oldest drives:** 84.0% against 80.7% at 8 years and over (Table 9.2). The rule spends 20.1% of its replacements there, the model 8.3%, because many old drives carry a few reallocated sectors without failing. With 187 failures and 4% of windows, this is a small cost of a sound trade-off.
- **S1 read error rate ranks third,** where we expected S198. Seagate encodes S1 differently (Section 5.5), so its importance may partly reflect vendor (Section 10.4).
- **2025 drives showed more warnings without failing.** The failure rate fell, yet the rule flagged more drives (45.9 per 1,000 against 41.7) and its precision fell from 1.33% to 1.21%. The same shift explains the over-prediction: a model calibrated once drifts, even when its ranking holds.
- **Temperature carries almost no signal** (a drop of 0.003), despite being a common intuition and a midterm-planned input.

### 9.6 What We Cannot Conclude

- **That LightGBM beats XGBoost or the random forest:** they are tied, and it won a tie-break.
- **That the model works on another fleet:** all our data comes from one operator.
- **That it reads health rather than brand:** the comparison without vendor was not run (Section 10.3).
- **Whether silent failures are predictable:** our data holds only SMART readings.
- **Whether the 2025 over-prediction lasts:** we have one test year.
- **How many false alarms were wasted:** the label covers only 30 days.
- **That important inputs cause failure:** importance measures what the model relies on, not cause, and was measured on a training fold.

## 10. Future Work

### 10.1 Periodic Recalibration on Recent Months

The ranking held in 2025, but the probability scale drifted as the fleet changed (Section 8.2). Refitting only the sigmoid, monthly, on the latest one or two months is cheap and would keep the probabilities usable for planning spares.

### 10.2 Drive Models Not Seen in Training

Recall on unseen drive models is 22.4% against 70.9% (Section 8.4), and fleets add models every year. Retraining often enough that new models enter training soon after deployment should narrow the gap; recall on unseen models before and after would measure by how much.

### 10.3 The Comparison With and Without Vendor

Planned at the midterm but not run. Shuffling vendor costs only 0.016, but permutation importance understates a feature when other inputs carry the same information, such as attributes only some vendors report. Retraining without vendor and rescoring would settle it: a small drop means the model learns health, not brand.

### 10.4 Checking S1 Within Each Vendor

Seagate encodes S1 differently, so S1 may act as a vendor flag. Measuring its importance within each vendor would tell: if shuffling it still lowers PR-AUC within Seagate alone and within the others, it carries health information; if not, it should be normalized per vendor or dropped.

### 10.5 Signals Beyond SMART

A third of 2025 failures were silent, and no tuning can find what the data lacks. Lu et al.'s gains came from performance and location data,[^lu2020] which Backblaze does not publish, so the next real gain needs such data or an operator that collects it.

## 11. Problems and Challenges

### 11.1 Class Imbalance

At 1 failure per 905 windows, accuracy is meaningless (Section 5.1), so we use PR-AUC and budget metrics. The 20:1 training sample inflates probabilities, so we calibrate (Section 8.2). S5 is non-zero for 3.4% of healthy drives, so an "S5 above zero" rule is right only 1.3% of the time and the threshold must be chosen explicitly (Section 6.1). Drive models with few failures need exact Poisson intervals, since normal intervals give negative bounds.

### 11.2 Missing and Vendor-Dependent SMART Attributes

S197 is missing on 2.2% of training rows, all from two Toshiba models (MG08ACA16TEY, MG07ACA14TEY). The gap is tied to the model, so median filling alone would make these drives look healthy; XGBoost and LightGBM keep them missing, and the other models add a missing indicator. SMART is loosely standardized: Seagate stores S1 and S7 as 48-bit composites in the tens of millions, so raw values do not compare across vendors (Section 5.4).

### 11.3 Temporal Shift and Unseen Drive Models

Training covers January 2023 to October 2024 and testing 2025, as in deployment. Train holds 63 of the 72 drive models, 67% of test drives never appear in train (largely because sampling removed most healthy windows), and capacity is tied to age (ρ = −0.845). We therefore use vendor and capacity rather than model identity.

### 11.4 Challenges Encountered and Workarounds

| Challenge | Why it was a problem | Workaround |
|---|---|---|
| Down-sampled training data | Failure rates computed on train are inflated about 43× | Real-world rates (AFR by vendor, model, age and capacity) computed on the natural-prevalence calibration split. Where train was needed (risk by bucket), negatives re-weighted ×36 |
| Rare events near 0% | Normal-approximation confidence intervals produced impossible negative bounds for small windows (e.g. 1 failure in 258 rows gives −0.37% to 1.15%) | Wilson score intervals for proportions; exact Poisson intervals for annualised rates |
| Zero-inflated, heavy-tailed counters | Means, Pearson correlation and t-tests dominated by outliers | Non-parametric tests (Spearman, Kruskal–Wallis, Wilcoxon signed-rank), odds ratios, log-scale plots |
| Odds ratios for counters that are always non-zero | "Odds of failure if non-zero" is undefined when nearly every drive is non-zero (e.g. S9, S194) | Reported "n/a" for those attributes and relied on univariate ROC-AUC instead |
| Vendor-encoded attributes | Apparent signal in S1, S3, S7 and normalized S194/S199 reflects manufacturer, not health | Within-vendor AUC computed alongside pooled AUC; vendor-confounded attributes flagged |
| Before-tuning and after-tuning scores could not be compared | Untuned models were first scored on calib (failures about 1 in 905) and tuned models on the training folds (1 in 21), so the jump came mostly from the failure rate, not tuning | Rescored every untuned model on the same 4 time-based folds as the search |
| Two models ran on an older copy of the modeling table | The random forest and XGBoost ran on the table from before the SSD fix (170,205 train and 297,879 calib rows, against 169,827 and 297,009), so their folds and calib predictions did not line up with the other models | Reran both on the current table on November 21, with widened grids |
| Best values on the edge of the search grid | A winner on the edge means the true best may lie outside the grid (the decision tree's leaf size, all three SVM values in its first round, LightGBM's num_leaves and min_child_samples) | Widened each grid and reran until the best value sat inside it |
| An exact kernel SVM could not fit the training data | SVC cannot fit about 170k rows in reasonable time | Approximated the RBF kernel with Nystroem and trained a LinearSVC on it |
| Calib is noisy | Only 328 failures; two LightGBM settings tied on the folds (0.5985 and 0.5987) scored 0.1089 and 0.1183 on calib | 1,000-draw paired bootstrap and a decision rule; the three ensembles tied, and the tie was broken on time-CV PR-AUC |
| Predicted probabilities about 25 times too high | Training is sampled to 20:1, so the mean prediction was 0.0278 against an actual rate of 0.0011 | Sigmoid calibration fit on calib (`cv="prefit"` was removed in scikit-learn 1.9, so the model is wrapped in `FrozenEstimator`) |
| Calibration transferred to 2025 only in part | Expected 4,590 failures in 2025 against 3,722 actual (23% too many), almost all in the top tenth | Ranking metrics are the primary result; probabilities are reported with this limit; recalibration is in Future Work |
| Test windows from the same drive are not independent | Each drive contributes about 10 windows, so resampling windows would understate the uncertainty | The test PR-AUC interval (0.099 to 0.118) comes from a bootstrap that resamples drives |
| Saved models would not load in a new notebook | Pickle stores `build_features` and `signed_log` by name, not by code | The comparison and final evaluation notebooks define those functions before `joblib.load` |

## 12. Conclusion

Today's rule, replacing any drive with reallocated sectors, caught 52.5% of 2025's failures within 30 days, and only about 1 in 83 of the drives it flagged failed. Of six tuned models, the three tree ensembles tied, and LightGBM won a tie-break set in advance. On 2025, scored once after the model was frozen, it reached a PR-AUC of 0.1088, against 0.0068 for the rule and 0.0011 for random selection. At the rule's budget it caught 2,567 failures instead of 1,954, a third fewer unplanned failures with about as many healthy drives replaced. It also lets operators choose the budget: at 1 replacement per 1,000 drives, about 1 in 5 replaced drives would have failed.

The model catches 98.0% of warned failures, and 95.7% of its misses gave no warning, so most remaining error is the SMART ceiling, not something tuning can fix. It is weaker on unseen drive models (22.4% against 70.9%), and its probabilities over-predicted 2025 by 23%, so it should be used as a ranking and recalibrated regularly. Within those limits, it turns about a third of the failures today's rule misses into planned replacements.

## AI Use Disclosure

This course allows AI tools as long as every use is documented. Uses are listed below by team member. Every number in AI-assisted text was checked against the notebooks' saved outputs or the pipeline's output, and each of us can explain the work listed under our name.

### Tyler Katz

Tool: Claude (Anthropic), used through Claude Code.

- **Data pipeline:** Claude wrote `scripts/build_dataset.py`, `scripts/build_modeling_table.py` and `documents/data_card.md` at my request, to requirements I set. I reviewed and ran them.
- **Model notebooks:** I wrote the Python for the decision tree and SVM notebooks; Claude wrote their markdown. At my direction, Claude made the grid and data-path edits to the random forest, XGBoost and LightGBM notebooks and wrote the markdown for each notebook's rerun results.
- **Comparison and evaluation:** Claude wrote all of `Models/Comparison/MODEL COMPARISON.ipynb` (Python, markdown and figures) and all of `Models/Final_Evaluation/feature_importance.ipynb`. In `Models/Final_Evaluation/final_evaluation.ipynb`, I wrote the code for sections 1 to 6; Claude wrote the markdown, two small fixes in section 5, a cleanup pass, and all of section 7 onward (test evaluation and figures). Claude also updated `WORKPLAN.md` and `WORKLOG.md` at my request.
- **Midterm report, carried into this one:** Claude corrected the EDA and Problems and Challenges sections to match the fixed EDA notebook, formatted Mrgaj's results section as markdown, wrote its logistic regression results from the saved outputs of `baselines/baseline_models.ipynb`, made Related Work consistent with the plans and challenges sections, and corrected typos. Claude also reviewed the EDA and baseline notebooks against the rules in `WORKPLAN.md`; I sent the resulting fix lists to Hashim and Mrgaj.
- **Final report:** Claude helped cut down the final report from ~9,000 words to ~6,000 words (excluding tables)
- **Slides:** Claude generated the first draft of the midterm deck, which the team revised, and the final deck (`final_slides.pptx`), including the speaker notes, from each report's content.

### Hashim Khan

- Tool: Claude (Anthropic), used through Claude Code.

- **EDA Notebook**: Claude helped debug code and helped make the notebook look aesthetically better. It helped make the graphs look more organized and color coded them. It was also used to derive meaningful information from the results.

- **Report, written by me**: It proofread my part to make sure English language was followed, no grammatical error or spelling mistakes were made. It also cross checked the balues in the report with the ones in the notebook.

### Mrgaj Iyer

Tool: Claude (Anthropic).

- **Code:** I used Claude only to review my code in `baselines/baseline_models.ipynb` and point out any gaps.
- **Report, written by me:** section 7, except the logistic regression results in 7.4 and 7.5 and the note under the 7.4 table (see Tyler's entry). Claude proofread my sections and helped with formatting.
- **Final code:** Claude helped review the final code.
- **Final report:** Claude assisted with formatting and language.


## References

[^backblaze_durability]: Backblaze. "Resiliency, Durability, and Availability." *Backblaze B2 Cloud Storage Documentation*. Accessed October 15, 2026. https://www.backblaze.com/docs/cloud-storage-resiliency-durability-and-availability

[^backblaze_drivestats]: Backblaze. "Hard Drive Reliability Test Data." *Backblaze Drive Stats*, Q1 2023 through Q4 2025 quarterly archives. Accessed October 15, 2026. https://www.backblaze.com/cloud-storage/resources/hard-drive-test-data

[^pinheiro2007]: Pinheiro, E., Weber, W.-D. and Barroso, L. A. "Failure Trends in a Large Disk Drive Population." *Proceedings of the 5th USENIX Conference on File and Storage Technologies (FAST '07)*, 2007. https://www.usenix.org/legacy/event/fast07/tech/full_papers/pinheiro/pinheiro.pdf

[^schroeder2007]: Schroeder, B. and Gibson, G. A. "Disk Failures in the Real World: What Does an MTTF of 1,000,000 Hours Mean to You?" *Proceedings of the 5th USENIX Conference on File and Storage Technologies (FAST '07)*, 2007. https://www.usenix.org/legacy/event/fast07/tech/schroeder/schroeder.pdf

[^klein2016]: Klein, A. "What SMART Stats Tell Us About Hard Drives." *Backblaze Blog*, October 6, 2016. https://www.backblaze.com/blog/what-smart-stats-indicate-hard-drive-failures/

[^murray2005]: Murray, J. F., Hughes, G. F. and Kreutz-Delgado, K. "Machine Learning Methods for Predicting Failures in Hard Drives: A Multiple-Instance Application." *Journal of Machine Learning Research*, 6, 2005, pp. 783-816. https://jmlr.org/papers/v6/murray05a.html

[^li2014]: Li, J., Ji, X., Jia, Y., Zhu, B., Wang, G., Li, Z. and Liu, X. "Hard Drive Failure Prediction Using Classification and Regression Trees." *2014 44th Annual IEEE/IFIP International Conference on Dependable Systems and Networks (DSN)*, 2014, pp. 383-394. https://doi.org/10.1109/DSN.2014.44

[^botezatu2016]: Botezatu, M. M., Giurgiu, I., Bogojeska, J. and Wiesmann, D. "Predicting Disk Replacement towards Reliable Data Centers." *Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining*, 2016, pp. 39-48. https://doi.org/10.1145/2939672.2939699

[^aussel2017]: Aussel, N., Jaulin, S., Gandon, G., Petetin, Y., Fazli, E. and Chabridon, S. "Predictive Models of Hard Drive Failures Based on Operational Data." *16th IEEE International Conference on Machine Learning and Applications (ICMLA)*, 2017, pp. 619-625. https://doi.org/10.1109/ICMLA.2017.00-92

[^lu2020]: Lu, S., Luo, B., Patel, T., Yao, Y., Tiwari, D. and Shi, W. "Making Disk Failure Predictions SMARTer!" *18th USENIX Conference on File and Storage Technologies (FAST '20)*, 2020, pp. 151-167. https://www.usenix.org/conference/fast20/presentation/lu

[^amram2021]: Amram, M., Dunn, J., Toledano, J. J. and Zhuo, Y. D. "Interpretable Predictive Maintenance for Hard Drives." arXiv:2102.06509, 2021. https://arxiv.org/abs/2102.06509
