# Predicting Hard Drive Failure from Fleet Telemetry

## Changes Since the Midterm

The midterm report scored 49 of 50, losing its one point for length (23 pages) and minor table and footnote formatting. This report trims the sections carried over from the midterm, replaces the midterm's plans (its Sections 7 and 8) with results, and rechecks every table and footnote. The project changed course in seven places:

- **The best model is LightGBM, not logistic regression.** At the midterm, logistic regression was the only trained model. We have since tuned six model families on the same time-based folds (Section 7). LightGBM, XGBoost and the random forest came out statistically tied on the calibration split, and LightGBM was chosen by a decision rule set before the paired bootstrap and tie-break were run: the highest cross-validated PR-AUC (Section 8).
- **Every model uses the same, wider feature set.** The midterm planned a narrow set (S5, S197 and S198, age, wear counters, temperature and manufacturer) and left out S199. To keep the comparison fair, all six models instead take the same 40 inputs, first set up in the random forest notebook, which also include S1, S3, S7, S192 and S199 (Section 4.2). S1 turned out to be the third most important input (Section 8).
- **Logistic regression scores 0.0750 on the calibration split, not the midterm's 0.082.** The midterm version used its own inputs (every raw SMART column except S4, plus the days between the first and last reading) with default settings; the final version uses the shared inputs and settings tuned on the time folds. We did not isolate which of these differences accounts for the drop.
- **The SVM trains on all of the training split, not a sample.** The midterm planned a sample because an exact SVM is too slow on 170,000 rows. Instead, the SVM approximates its kernel (Nystroem) and trains a linear SVM on the full split, so it sees the same data as every other model.
- **F1 is not reported for the final model.** The midterm promised F1 on the test year. F1 needs a single decision threshold, while the operator's decision is a replacement budget, so we report precision and recall at fixed budgets instead. The planned look at missed failures, false alarms and drive age is in Section 9.3.
- **Calibrated probabilities are reported with a stated limit.** At the midterm, calibration brought logistic regression's average predicted risk to 1.1 times the actual rate. On 2025, LightGBM's calibrated probabilities expect 23% more failures than happened, almost all in the highest-risk tenth of drives, so ranking metrics are the primary result (Section 8.2).

## 1. Problem

Data centers, which now power the boom in artificial intelligence, store their data on **hard drives**: disks spinning at thousands of revolutions per minute. Because drives have moving parts, they eventually fail, and a failure puts the data on them at risk.

Failures are individually rare: in our data, about 1.3% of Backblaze's drives fail per year. Across hundreds of thousands of drives, though, that is about a dozen failures a day, and nobody knows in advance which drives they will be, so replacement is reactive. Operators usually replace a drive once a warning counter trips, but only about half of the failing drives in our data (47.9%) showed any bad sectors in the 30 days before they failed. Our project makes replacement proactive by predicting whether a drive will fail in the next 30 days, from its readings over the past 30 days and how they changed. Operators work with a fixed weekly budget of spare drives and technician hours, so the output is a ranked list with the riskiest drives first, letting them spend that budget on the drives most likely to fail.

## 2. Stakeholders and Significance

Three groups are affected by drive failure, and each needs something different from a prediction.

**Data center and cloud storage operators** such as Backblaze manage hundreds of thousands of drives. Backblaze splits each file into 20 pieces across 20 storage servers, 17 holding the data and 3 holding backup pieces.[^backblaze_durability] Every failed drive uses up part of that safety margin until it is replaced and its data rebuilt, while a drive replaced before it fails never does. Operators replace drives against a fixed budget of spares and technician hours, so they need to know which drives to replace first. Today about half of failing drives show no bad sectors beforehand, so replacing them is emergency work; a ranked list turns some of those failures into planned replacements.

**Enterprise IT teams** run their own storage at a much smaller scale. At Backblaze's failure rate of about 1.3% a year,[^backblaze_drivestats] a team with 500 drives would see only 6 or 7 failures a year: too few to learn failure patterns from its own data, and an outage it may lack the staff or spare parts to absorb. A model trained on a fleet of hundreds of thousands of drives gives these teams an early warning they could not build themselves.

**Drive manufacturers** decide which health readings their drives report, and our data shows those readings are inconsistent. Some are reported on different scales by different manufacturers, and some drive models do not report certain readings at all. Normalized temperature is the clearest case: Seagate reports the actual temperature, Toshiba a constant 100 and WDC about 59 on its own scale, although all their drives run at 32 to 35 °C. Our project can give manufacturers evidence of which readings actually predict failure, which are missing and which are inconsistent, which could help standardize reporting.

## 3. Related Work

Most drives today are monitored with fixed thresholds: drive firmware raises an alarm when a reading crosses a manufacturer limit, and operators like Backblaze investigate a drive once any of a few warning counters goes above zero. Backblaze's 2016 analysis found that 76.7% of failed drives had at least one of its five watched counters above zero, against 4.2% of working drives, which also means 23.3% of failed drives gave no warning on them.[^klein2016] Two 2007 field studies explain why thresholds fall short. At Google, Pinheiro, Weber and Barroso found that some readings are strongly tied to failure (after its first scan error, a drive was 39 times more likely to fail within 60 days), yet over 56% of failed drives had no count in any of the four strongest readings, and they concluded that models built on these readings alone are unlikely to predict individual failures.[^pinheiro2007] Schroeder and Gibson, studying about 100,000 drives, found real-world replacement rates of typically 2 to 4% a year and up to 13% on some systems, far above the 0.88% implied by manufacturer datasheets, and rising steadily with age.[^schroeder2007] Our data shows the same gap: only 47.9% of failed drives showed any bad sectors in their last 30 days.

Machine learning work since then has combined many readings instead of watching each one alone. Murray, Hughes and Kreutz-Delgado showed that support vector machines (SVMs) and a naive Bayes variant beat the drives' built-in threshold alarm while keeping false alarms low.[^murray2005] Li et al. trained decision trees on 25,792 drives, catching over 95% of failures with a false alarm rate under 0.1%, and their regression tree gave each drive a health score instead of a pass or fail.[^li2014] Botezatu et al. at IBM Research predicted disk replacements ahead of time in production data centers.[^botezatu2016] Aussel et al., using the same public Backblaze data as this project, compared SVMs, random forests and gradient-boosted trees and reached over 95% precision and 67% recall on one year of data with roughly 5,000 healthy samples per failure.[^aussel2017] Lu et al. reached a combined precision and recall score of 0.95 ten days ahead across 380,000 drives, but only by adding performance and location data to the drives' own readings, which supports Pinheiro's conclusion that health readings alone have a ceiling.[^lu2020] Amram et al. argue that these models must be interpretable for operators to trust and act on them.[^amram2021]

Our project builds on this work in three ways. First, it tests on a year the model has never seen. Aussel et al. and Lu et al. trained and evaluated within one short window (one year and two months, respectively), while we train on 2023 and 2024 and test on all of 2025. This matters because the fleet changes: in our data, the failure rate per drive-day fell from about 1 in 21,000 in 2023 to 1 in 27,000 in 2025. Second, instead of accuracy at a fixed alarm threshold, we rank drives by risk and measure how many real failures fall within a fixed replacement budget, extending Li et al.'s health score into the decision an operator actually makes. Third, we compare six models, including the gradient-boosted trees Aussel et al. tested, across three years of data rather than one. We also inherit a limit: the public data holds only drive health readings, so Pinheiro's ceiling applies to our model too, and the extra signals Lu et al. used are not available to us. Because these studies use different datasets, prediction windows and metrics, their numbers are not directly comparable to each other or to ours.

## 4. Dataset

### 4.1 Source

Our data is the Drive Stats dataset that Backblaze, a cloud storage company, publishes from its own fleet.[^backblaze_drivestats] Backblaze takes a daily snapshot of every operational drive, so each row is one drive on one day: the date, serial number, model, capacity, SMART health readings (a raw count and the manufacturer's normalized score for each) and a failure flag. The data is released as one zip file per quarter, with one CSV per day. We used twelve quarters, Q1 2023 through Q4 2025, and split them by time: training on 2023 and 2024 (with the last two months of 2024 held back for calibration, see Section 4.2) and testing on 2025. Backblaze allows public use as long as it is cited as the source; derivative work may be sold, but the data itself may not.[^backblaze_drivestats]

**Where to find the data.** The data is not stored in our repository. It can be downloaded from [Backblaze's Drive Stats page](https://www.backblaze.com/cloud-storage/resources/hard-drive-test-data), and our [README](https://github.com/tkatz123/IST-707-Group-Project#reproducing-the-dataset) lists the commands to download the twelve quarterly archives and the two scripts that rebuild the modeling tables from them (`scripts/build_dataset.py` and `scripts/build_modeling_table.py`). The build is deterministic, so following those steps reproduces the same tables we used.

### 4.2 Size and Features

The twelve quarters hold 314,457,081 drive-days (12.2 GB compressed, about 110 GB as CSV), growing from 21.2 million drive-days in Q1 2023 to 30.6 million in Q4 2025, or roughly 236,000 to 333,000 drives on an average day. The column set grew from 179 in Q1 2023 to 197 from Q2 2024 on, and since we train on 2023 and 2024 and test on 2025, only the 179 columns present in every quarter are usable. From those we kept 33: five that identify the drive and day (date, serial number, model, capacity and the failure flag) and 14 SMART attributes, each raw and normalized. We excluded SMART 187 and 188, even though Backblaze highlights them, because only 35% of drives report them and which drives do depends on the manufacturer, so a model could learn the brand instead of the drive's health. We also removed solid state boot drives, which report readings with different physical meanings: 22 models and 1.142% of rows. That leaves 310,866,734 drive-days across 72 hard drive models. Both figures correct our proposal, which listed 13 SSD models at 0.78% and stated that the best-supported attributes all exceeded 97% coverage.

We then grouped each drive's days into non-overlapping 30-day windows on a fixed calendar starting January 1, 2023, so a window covers the same 30 days for every drive. Each row of the modeling table is one drive over one window, 3,988,809 rows in total. For each of the 14 attributes, in both forms, we record the first reading in the window, the last reading and the change between them (84 SMART features), and five drive descriptors (model, capacity, days observed in the window, days between the first and last reading, and days observed so far) bring the total to 89 candidate features. The label is 1 if the drive records a failure in the next 30-day window and 0 otherwise, and it is the only value that looks forward in time. Of the 13,282 failures in the source data, 12,137 (91.4%) became labeled failures. The rest cannot be labeled: a drive that fails in its first window has no earlier window, the final window has no next window, and windows at split boundaries are removed.

**Features the models use.** All six models take the same 40 inputs: the raw first reading, last reading and change for 12 SMART attributes (S1, S3, S4, S5, S7, S12, S192, S193, S194, S197, S198 and S199); power-on hours at the end of the window (S9) as the drive's age; capacity in TB; days observed in the window; and the manufacturer, grouped into five vendors (Seagate, Toshiba, WDC, HGST and other) and one-hot encoded. Normalized values are left out, because they discard detail and partly encode the manufacturer (Section 5.4), and so is S10, which is always zero. Missing values, such as S197 on two Toshiba models, stay missing for XGBoost and LightGBM, which handle them natively; the other four models fill them with the median and add an indicator column marking which values were missing.

| Split | Period | Rows | Failures | Failure rate |
|---|---|---|---|---|
| Train | Jan 1, 2023 to Oct 21, 2024 | 169,827 | 8,087 | sampled, 20 healthy per failure |
| Calibration | Nov 1 to Dec 20, 2024 | 297,009 | 328 | 1 in 905 (true rate) |
| Test | Jan 1 to Dec 15, 2025 | 3,521,973 | 3,722 | 1 in 946 (true rate) |

We split the table by time, as shown above. Before sampling, the training period had about 1 failure for every 722 windows, so a model would learn to predict "healthy" for almost everything; we kept every failed window and 20 healthy windows for each one. This sampling makes predicted probabilities too high, which is why the calibration split exists: it stays at the true failure rate and is used to correct them. It sits at the end of the training period so that its failure rate (1 in 905) is close to the test year's (1 in 946); calibrating on all of 2023 and 2024 would have carried the higher 2023 rate into every prediction. Finally, a window is kept only if the 30 days it predicts fall in the same split, so no information crosses a boundary between training, calibration and testing.

### 4.3 Why We Trust It

The data is collected automatically by Backblaze, which owns and runs the drives: a daily snapshot of every working drive, with failures recorded by the company that replaces them rather than by customers or manufacturers, and nothing entered by hand. Backblaze has published it consistently since 2013,[^backblaze_drivestats] and outside researchers such as Aussel et al. have used it.[^aussel2017] We also cross-checked Backblaze's published 2025 totals of 115,638,676 drive-days and 4,317 failures.[^backblaze_drivestats] Our cleaned 2025 data holds 116,161,686 drive-days, within 0.5% of theirs (an unexplained gap, but negligible at this size), and Backblaze's 2025 failure rate of 1.36% is in line with the roughly 1.3% we cite in Section 1.

We also checked the data ourselves. Measuring how often each column was filled across all twelve quarters is how we found the 35% coverage that ruled out SMART 187 and 188. In the modeling table, no drive appears twice in the same window in any split, and the three splits do not overlap in time. The labels behave like real failures: 99.96% of failures in the training split fall in the drive's last window. The readings are physically plausible: temperatures range from 13 to 59 °C, power-on hours on a typical drive advance by 24 for every calendar day, and no raw counter is negative. Missing data is low and has known causes: the worst column, SMART 197, is missing on 2.2% of training rows, all from two Toshiba models that do not report it. The full audit is in our EDA notebook (`eda/EDA_HDD_Failure.ipynb`).

The data also has limits. It comes from one company's fleet, so it reflects the drive models Backblaze chose to buy, and our results may not carry over to other hardware. Backblaze does not define exactly when a drive counts as failed, so we rely on its failure flag as given. SMART readings differ across manufacturers in scale, in encoding and in which counters are reported at all (see Sections 2 and 5.4). About 0.2% of rows show a counter that should only increase going down, likely from firmware resets or reused serial numbers, which is too few to affect our results. Lastly, 23 training rows list capacity as unknown; we keep them as missing values rather than dropping them, because 5 of the 23 are failures.

## 5. Exploratory Data Analysis

The exploratory data analysis was carried out in the `EDA_HDD_Failure.ipynb` file, where within class comparisons were carried out. Training data has 8,087 failures and the 20:1 down sampling removed healthy windows at random making the SMART attributes in each class unbiased. Most instances of SMART attributes are zero for most drives, to handle this we used χ² test of independence, Spearman correlation, Kruskal–Wallis, Wilcoxon signed-rank, Wilson intervals and Poisson intervals to analyse the data. The test split (2025) is held out until final evaluation. Real-world failure rates use the calibration split, which keeps the natural failure rate. 

### 5.1 Class Imbalance and the Prior Shift Between Train and the Natural-Rate Fleet


Train has 1 failure for every 20 healthy windows (4.76%), while calib has 1 in 905 (0.110%), a 43× gap (split sizes are in Section 4.2). Once the down-sampling is undone (each kept healthy window stands for about 36 real ones), the train-period rate is 0.139%, close to calib's, so the sampling causes most of that gap. Two things follow. Accuracy is useless, because predicting "healthy" for everything scores about 99.9%. And a model trained at 20:1 over-predicts failure, so we rank with PR-AUC and recalibrate the probabilities on calib.


| Split | Period | Drive-windows | Failures | Failure rate (95% Wilson CI) | Healthy : failed |
|---|---|---|---|---|---|
| Train | Jan 2023 – Oct 2024 | 169,827 | 8,087 | 4.762% (4.662–4.864%) | 20 : 1 |
| Calibration | Nov – Dec 2024 | 297,009 | 328 | 0.110% (0.099–0.123%) | 905 : 1 |
| Test | Jan – Dec 2025 | 3,521,973 | held out | held out | held out |

### 5.2 Analysis 2: Who Fails? Manufacturer, Model and Age

Using the calibration split, HGST drives fail at 2.61% a year, about 3× WDC's 0.85%, and HGST's interval overlaps no other vendor's. Across the 15 models with at least 5,000 windows, failure depends on the model (χ² = 113.9, dof = 14, p ≈ 10⁻¹⁷), but the effect is small (Cramér's V = 0.020). Because failure varies by vendor, a model could learn the brand instead of the drive's health. Section 8.4 checks results by vendor, and Section 10.3 covers the comparison with and without vendor.

Age does not follow the classic reliability curve: AFR is 0.92% in year one, dips to 0.68% in year two, peaks at 3.56% at 5–6 years, then falls to 1.48% at 7–8 and 0.88% at 8–10. Capacity matters too:

  | Capacity | 8 TB | 12 TB | 14 TB | 16 TB | 22 TB |
  |---|---|---|---|---|---|
  | AFR | 1.46% | 2.21% | 1.67% | **0.83%** | 1.27% |

### 5.3 Analysis 3: SMART Signatures of Failing vs Healthy Drives


We compared how often each attribute is non-zero in failing and healthy windows.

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

S4, S9, S12, S193 and S194 are always above zero, so they have no odds ratio, and S10 is always zero. S5, S197 and S198 are the strongest warning signs. A non-zero value raises the odds of failure sharply, but about half of failing drives have S5 = 0. Drives that fail suddenly (electronics, motor or heads) give no warning in these counters, which caps the recall that SMART alone can reach.

### 5.4 Analysis 4: Raw vs Normalized SMART Values (What Normalization Does)

Each attribute has a raw value and a vendor "normalized" score from 1 to 253, computed with an unpublished formula. Normalization throws away most of the detail (Figure 5.1). S1 goes from 72,495 raw values to 80 normalized levels, S7 from 72,332 to 48 and S9 from 53,344 to 100. Normalized S5 stays at 100 until thousands of sectors have been reallocated, which hides the early warning. Toshiba's normalized S9 bottoms out at 1 at about 40,000 hours, so every older Toshiba drive looks the same.

![Figure 5.1](documents/images/5.4A.png)

*Figure 5.1: Distinct raw and normalized values for each SMART attribute in the training split (log scale).*

Normalized values also encode the vendor. Normalized temperature is the actual °C for Seagate (median 32), a falling curve for HGST (median 176), a constant 100 for Toshiba and about 59 for WDC, although all of them run at 32–35 °C. S199's normalized baseline is 100 for WDC and 200 for every other vendor. We therefore use raw values only and keep vendor as an explicit feature.

### 5.5 Analysis 5: Correlation, Redundancy and Degradation

This analysis has 2 parts; (1) a spearman rank correlation, (2) whether the change during a window adds signal beyond the window.

Correlated features waste model capacity and make linear coefficients unstable. The table shows the most redundant attributes:

| Pair | Spearman ρ | Meaning |
|---|---|---|
| S4 Start/Stop ↔ S12 Power Cycles | **+0.997** | Effectively the same variable |
| S1 Read Error ↔ S7 Seek Error | +0.901 | Both encoded by Seagate as composites (a vendor artefact) |
| S9 Power-On Hours ↔ Capacity | **−0.845** | Bigger drives are newer, so age and capacity are confounded |
| S197 Pending ↔ S198 Uncorrectable | +0.803 | Related but not identical; keep both |
| S3 Spin-Up ↔ S7 / S1 / S193 | −0.74 to −0.76 | Vendor encoding again |

We also checked whether the change within a window adds signal beyond the level:

| Attribute | AUC of level | AUC of change | % failed with an increase | % healthy with an increase | Lift |
|---|---|---|---|---|---|
| S5 Reallocated | 0.725 | 0.656 | 32.6% | 0.6% | **54×** |
| S197 Pending | 0.702 | 0.594 | 25.4% | 0.3% | **82×** |
| S198 Uncorrectable | 0.651 | 0.574 | 17.1% | 0.2% | **97×** |
| S193 Load/Unload | 0.602 | 0.567 | 80.0% | 69.8% | 1.1× |
| S9 Power-On Hours | 0.632 | 0.511 | 99.9% | 99.9% | 1.0× |

Many failing drives gain error counts in their last 30 days, while very few healthy drives do. On its own, the change ranks slightly worse than the level, because many failing drives already had errors at the start of the window, so the two carry different information.
## 6. Baselines

Both baselines are built in `baselines/baseline_models.ipynb` and scored on the calibration split, which keeps the natural failure rate of about 1 in 905. The test split stays closed until final evaluation.

### 6.1 Operational Threshold Baseline

The first baseline is the rule operators use today: flag a drive if it has any reallocated sectors (`smart_5_raw_last > 0`). Nothing is trained. On calibration the rule flags about 42 of every 1,000 drives and catches 50.3% of the drives that fail in the next 30 days, but only 1.3% of the drives it flags actually fail, about 1 in 75. Because the rule gives a yes/no answer rather than a ranking, the operator cannot choose how many drives to replace; the data decides that.

### 6.2 Random or Null-Hypothesis Baseline

The second reference point is a model built on no information: it flags drives at random. Its precision is the failure rate (0.11%) at any budget, its recall is the share of drives flagged (1% at 10 per 1,000), and its PR-AUC is the failure rate, 0.0011. We will use this baseline to determine if future models have actually learned the patterns leading to drive failures.

### 6.3 Baseline Evaluation Metrics

Accuracy is not used, since predicting "healthy" for every drive scores about 99.9% (§11.1). The primary metric is precision and recall at a fixed replacement budget: rank drives by risk, replace the top N per 1,000, and measure what share of those were about to fail (precision) and what share of all failures were caught (recall). PR-AUC summarizes the ranking over all budgets. F1 at a single threshold is reported as a secondary figure.

The rule flags more drives than any budget below, so its figures at a budget assume N of its flagged drives are picked at random: precision stays the same and recall scales by N / 42.

| Calibration split | PR-AUC | Precision @ 1 / 1k | Precision @ 10 / 1k | Recall @ 1 / 1k | Recall @ 10 / 1k | F1 |
|---|---|---|---|---|---|---|
| SMART 5 rule | 0.0073 | 1.3% | 1.3% | 1.2% | 12.1% | 0.026 |
| Random | 0.0011 | 0.11% | 0.11% | 0.1% | 1.0% | n/a |

The rule is about 12 times better than random at picking failing drives, but almost every drive it flags is healthy. The trained models in §7 and §8 are compared against these figures.

## 7. Experiments

This section reports how the six models were trained, tuned and compared. Interpretation of the results is in Section 9.

### 7.1 Evaluation Protocol

Every model follows the same protocol, so their scores compare directly:

- **Inputs:** the 40 shared inputs from Section 4.2, built by the same `build_features` function in every notebook.
- **Tuning folds:** four expanding time-based folds on the training split. Each fold trains on all windows before its validation block and skips one window in between, because a window's label looks one window ahead. The folds train on 28,508 to 128,057 windows and validate on 31,106 to 37,027. Random K-fold splits were not used, because they would put a drive's later windows in training and its earlier ones in validation.
- **Tuning metric:** PR-AUC (average precision), averaged over the four folds. Precision, recall and F1 at each model's default cut-off were recorded alongside it. Failures in the training folds are 1 in 21 because of the sampling, so fold scores are far higher than calibration-split scores and are only compared with each other.
- **Model choice:** each tuned model was scored once on the calibration split (297,009 windows, 328 failures, the true failure rate), and the models were compared only on those saved scores. Nothing was tuned on it.
- **Test:** the 2025 split was opened once, for the chosen model only (Section 8).

### 7.2 Model Families

| Model | Why it was tried | Preprocessing beyond the shared inputs |
|---|---|---|
| Logistic regression | Linear, interpretable reference; the midterm's first trained model | Median imputation with missing indicators, signed log, standard scaling; failures weighted up |
| Decision tree | A model that can be read as rules (Li et al.[^li2014]) | Median imputation with missing indicators; failures weighted up |
| Support vector machine | Used on SMART data by Murray et al.[^murray2005] | As logistic regression; RBF kernel approximated with Nystroem, then a linear SVM, so it can train on all 169,827 rows |
| Random forest | Bagged trees, compared on Backblaze data by Aussel et al.[^aussel2017] | Median imputation with missing indicators; failures weighted up |
| XGBoost | Gradient-boosted trees, also compared by Aussel et al. | None: missing values handled natively; failure weight searched |
| LightGBM | A second boosting library, with leaf-wise tree growth | None: missing values handled natively; failure weight searched |

The signed log in logistic regression and the SVM compresses the raw counters, which span several orders of magnitude, so a few drives with huge counts do not dominate the fit.

### 7.3 Hyperparameter Search

Each model was first fit with standard settings (Section 7.4), then searched on the four folds. Grid search was used where the space was small; otherwise a randomized search drew a fixed number of combinations.

*Table 7.1: Search space and best settings for each model.*

| Model | Search | Parameters searched | Best settings |
|---|---|---|---|
| Logistic regression | Grid, 36 combinations | `C` (0.001 to 100), penalty (l1, l2, elastic net), solver | `C`=100, l2, liblinear |
| Decision tree | Random, 100 of 4,320 | depth, leaf size, split size, criterion, `max_features`, leaf cap, pruning (`ccp_alpha`) | depth 15, leaf 100, split 10, entropy, all features, no leaf cap, `ccp_alpha`=1e-5 |
| SVM | Grid, 9 combinations | `C`, kernel `gamma` (1,000 Nystroem components) | `C`=100, `gamma`=0.0003 |
| Random forest | Random, 30 of 3,072 | trees, depth, split size, leaf size, `max_features`, leaf cap | 800 trees, depth 12, split 10, leaf 20, `max_features`=0.5, 1,000 leaves |
| XGBoost | Random, 100 of 62,208 | trees, learning rate, depth, `min_child_weight`, row and column sampling, `gamma`, L2 penalty, failure weight | 500 trees, learning rate 0.04, depth 4, `min_child_weight`=0.5, all rows, 50% of columns, `gamma`=0, L2 1, failure weight 0.5 |
| LightGBM | Random, 100 of 49,152 | leaves, learning rate, trees, `min_child_samples`, row and column sampling, L2 penalty, failure weight | 31 leaves, learning rate 0.03, 400 trees, `min_child_samples`=5, 80% of rows, 40% of columns, no L2, failure weight 1 |

For logistic regression, XGBoost, LightGBM and the random forest, the best scores formed a plateau: the top settings sat within 0.001 to 0.003 of each other while spanning very different values (for XGBoost, 150 to 800 trees and depths of 3 to 8). Logistic regression's best `C` sits on the edge of its grid, but scores were flat from `C`=1 upward, so the grid was not widened. Some saga fits stopped at their iteration limit without converging; none ranked near the top.

### 7.4 Untuned Against Tuned

Table 7.2 scores each model before and after tuning on the same four folds, and on the calibration split. Before-tuning scores were first measured only on the calibration split, where failures are 43 times rarer, so each untuned model was rescored on the folds to make the comparison fair.

*Table 7.2: PR-AUC before and after tuning.*

| Model | Untuned, folds | Tuned, folds (std) | Gain on folds | Untuned, calib | Tuned, calib |
|---|---|---|---|---|---|
| LightGBM | 0.592 | **0.599** (0.032) | 0.007 | 0.1045 | **0.1183** |
| XGBoost | 0.571 | 0.595 (0.029) | 0.024 | 0.1019 | 0.1114 |
| Random forest | 0.577 | 0.581 (0.030) | 0.004 | 0.1045 | 0.1102 |
| SVM | 0.459 | 0.551 (0.029) | 0.092 | 0.0336 | 0.0856 |
| Decision tree | 0.527 | 0.548 (0.033) | 0.021 | 0.0701 | 0.0736 |
| Logistic regression | 0.532 | 0.533 (0.015) | 0.001 | 0.0739 | 0.0750 |

Only the SVM gained clearly more than the fold standard deviation: its starting kernel width (`gamma` of about 0.02) let the boundary bend too sharply, and every top setting used a much smaller value. For the other five models, tuning moved the fold score by less than one standard deviation.

### 7.5 Reruns and Widened Grids

Four searches were rerun after their first results:

- **Random forest and XGBoost** were rerun on November 21 because they had used a copy of the modeling table from before the last SSD models were removed (170,205 training and 297,879 calibration windows, against 169,827 and 297,009), so their rows did not line up with the other models. Both grids were widened at the same time: the random forest's had capped depth at 8, which left the tuned forest below the untuned one, and XGBoost's had capped the number of trees at 150.
- **LightGBM's** first search (20 draws) put `num_leaves` and `min_child_samples` on the edge of their ranges. The grid was widened and the search rerun with 100 draws. The fold score barely moved (0.5985 to 0.5987), but calibration PR-AUC rose from 0.1089 to 0.1183. Two models the folds cannot tell apart differ by 0.009 on the calibration split, which shows how noisy its 328 failures are.
- **The decision tree's** leaf size landed on 100, the top of its first range, so the range was widened to 50 to 500. Larger leaves scored worse, and 100 held.
- **The SVM's** first search (24 combinations) chose `C`=10 and `gamma`=0.001 at the edges of its grid (0.550). A second grid around them chose `C`=100 and `gamma`=0.0003 (0.551), with the top five settings within 0.004.

### 7.6 Comparison on the Calibration Split

The six tuned models were compared on the same 297,009 calibration windows in `Models/Comparison/MODEL COMPARISON.ipynb` (Table 7.3). Budgets follow Section 6.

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

The decision tree's budget figures are approximate, because many windows share a leaf's score and tie at the cut-off.

**Paired bootstrap.** With only 328 failures, small gaps can be noise. We resampled the 297,009 windows with replacement 1,000 times and scored every model on the same draw. LightGBM's lead over XGBoost was 0.0068 (95% interval -0.0073 to 0.0219; it won 81.6% of draws) and over the random forest 0.0081 (-0.0116 to 0.0278; 78.0%). Both intervals include zero, so the three ensembles are statistically tied. Its lead over the SVM (0.0326, interval 0.0058 to 0.0628), logistic regression (0.0433) and the decision tree (0.0447) excludes zero in every case.

**Decision rule.** Written before the bootstrap and tie-break were run: choose the model with the highest calibration PR-AUC if its margin over every other model excludes zero; otherwise break the tie on fold PR-AUC, which rests on 8,087 training failures rather than 328. LightGBM, XGBoost and the random forest were tied; on the folds they scored 0.5987, 0.5952 and 0.5806, so **LightGBM was chosen**. Its fold lead over XGBoost (0.0035) is also small against a fold standard deviation of about 0.03, so XGBoost would have been a defensible alternative.
## 8. Best Model

Our best model is LightGBM, a gradient-boosted tree ensemble. This section reports how it was configured, how its probabilities were calibrated, and how it performed on the 2025 test year, which was scored once, after the model and its calibration were frozen. Why it outperformed the other models is discussed in Section 9.

### 8.1 LightGBM and Its Settings

LightGBM builds decision trees one after another, each focused on the mistakes of the trees before it. It came out statistically tied with XGBoost and the random forest on the calibration split and was chosen on the tie-break, the highest cross-validated PR-AUC (Section 7). Statistically tied means that when the calibration split was resampled 1,000 times, the 95% interval of LightGBM's PR-AUC lead over each of them included zero (a lead of 0.0068 over XGBoost, interval -0.0073 to 0.0219, and 0.0081 over the random forest, interval -0.0116 to 0.0278), so its lead could be noise from the split's 328 failures. It uses the 40 shared inputs (Section 4.2) and handles missing values natively, so S197 stays missing for the two Toshiba models that do not report it.

The tuned settings are 31 leaves per tree, a learning rate of 0.03, 400 trees, at least 5 windows per leaf, 80% of rows and 40% of columns sampled for each tree, no L2 penalty, and no extra weight on failures. Its cross-validated PR-AUC on the four time-based folds is 0.5987 (standard deviation 0.032), against 0.5918 untuned. The ten best settings in the search scored within 0.003 of each other while ranging from 7 to 31 leaves and 200 to 800 trees, so performance sits on a flat plateau rather than depending on one exact setting.

### 8.2 Probability Calibration

Because training was sampled to 20 healthy windows per failure, LightGBM's raw probabilities are far too high: on the calibration split their mean was 0.0278 against an actual failure rate of 0.0011, about 25 times too high. We corrected them on the calibration split, which keeps the true failure rate, comparing two methods out-of-fold over five folds. Sigmoid (Platt) scaling had the lower Brier score (0.001028 against 0.001035 for isotonic regression; a constant prediction at the failure rate scores 0.001103), and it keeps every drive's score distinct, while isotonic regression collapsed the scores into 170 tied values. The final sigmoid, fit on the whole calibration split, has a slope of 0.975 and a shift of 3.97 on the model's log-odds, close to the correction that undoing the sampling alone implies (a slope of 1 and a shift of ln(904 / 20) = 3.81). Calibration does not reorder any drives, so the calibration-split PR-AUC is 0.1183 before and after.

On 2025, the calibrated probabilities still beat a constant on Brier score (0.000993 against 0.001056), but they expect 4,590 failures where 3,722 happened, 23% too many. The excess sits almost entirely in the riskiest tenth of drives, which were expected to produce 3,628 failures and produced 2,759 (Figure 8.1). The probabilities are therefore useful for ranking drives and for rough planning, but not for promising an expected number of failures, so ranking metrics are our primary result.

![Figure 8.1](Models/Final_Evaluation/fig_reliability_calib_vs_test.png)

*Figure 8.1: Reliability of the calibrated probabilities on the calibration split (out-of-fold) and on 2025. Each point is one tenth of the windows, and points on the dashed line are perfectly calibrated.*

### 8.3 Results on the 2025 Test Year

Table 8.1 compares LightGBM with the two baselines on the 2025 test split: 3,521,973 drive windows and 3,722 failures. As in Section 6, drives are ranked by risk and the top N per 1,000 are replaced. The SMART 5 rule gives a yes or no answer, so it is scored only at its own budget, 45.9 replacements per 1,000 in 2025.

*Table 8.1: Ranking results on the 2025 test split.*

| 2025 test split | PR-AUC | Precision @ 1 / 1k | Recall @ 1 / 1k | Precision @ 10 / 1k | Recall @ 10 / 1k | Precision @ rule's budget | Recall @ rule's budget |
|---|---|---|---|---|---|---|---|
| LightGBM (calibrated) | **0.1088** | **20.4%** | **19.3%** | **5.6%** | **53.0%** | **1.6%** | **69.0%** |
| SMART 5 rule | 0.0068 | n/a | n/a | n/a | n/a | 1.2% | 52.5% |
| Random | 0.0011 | 0.11% | 0.1% | 0.11% | 1.0% | 0.11% | 4.6% |

LightGBM's PR-AUC is 0.1088, 16 times the rule's and 103 times random (its ROC-AUC is 0.886, against 0.740 for the rule). A bootstrap that resamples drives rather than windows, since each drive contributes about 10 windows, puts the 95% interval at 0.099 to 0.118, and LightGBM beat the rule in all 200 bootstrap draws, by a margin of 0.093 to 0.112. At the smallest budget, 1 replacement per 1,000 drives, about 1 in 5 replaced drives would have failed within 30 days. At the rule's own budget, LightGBM catches 69.0% of failures against the rule's 52.5% (Figure 8.2).

Table 8.2 shows the confusion matrix at that budget, where both replace the same 161,623 drives. At the same cost, LightGBM turns 613 more failures into planned replacements.

*Table 8.2: Confusion matrix at the SMART 5 rule's budget, 2025 test split.*

| At the rule's budget | Replaced, failed | Replaced, did not fail | Not replaced, failed |
|---|---|---|---|
| LightGBM | **2,567** | 159,056 | **1,155** |
| SMART 5 rule | 1,954 | 159,669 | 1,768 |

Compared with the calibration split, every figure fell slightly in 2025: PR-AUC from 0.1183 to 0.1088, and recall at the rule's budget from 72.3% to 69.0% (the rule's budget is 41.7 per 1,000 on the calibration split and 45.9 on test, so that comparison is approximate). The calibration score sits at the top edge of the test interval, so the drop is modest and partly within noise.

![Figure 8.2](Models/Final_Evaluation/fig_test_failures_caught_by_budget.png)

*Figure 8.2: Share of 2025 failures caught as the replacement budget grows, for LightGBM, the SMART 5 rule and random selection.*

### 8.4 Results by Vendor and for Unseen Drive Models

Table 8.3 breaks recall at the rule's budget down by vendor. LightGBM catches more failures than the rule for every vendor, and Toshiba is the weakest vendor for both.

*Table 8.3: Share of 2025 failures caught at the rule's budget, by vendor.*

| Vendor | Failures | LightGBM | SMART 5 rule |
|---|---|---|---|
| HGST | 689 | 87.5% | 67.1% |
| WDC | 404 | 71.3% | 44.8% |
| Seagate | 1,499 | 70.8% | 63.4% |
| Toshiba | 1,130 | 54.4% | 31.9% |

The clearest weakness is drive models never seen in training. They make up 2.2% of test windows and 147 of the 3,722 failures (4%). LightGBM catches 22.4% of those failures, against 70.9% on familiar drive models. It still beats the rule there (10.2%), but the fleet keeps adding new drive models, so this group will grow over time (Section 10).

## 9. Discussion

### 9.1 Why the Three Ensembles Tied

LightGBM, XGBoost and the random forest finished within 0.009 PR-AUC of each other on the calibration split, and the bootstrap could not separate them (Section 7.6). Three things explain the tie.

**They learn the same signal.** All three are tree ensembles on the same 40 inputs, so all three can split on whether a counter is above zero and combine S5 with S197 (Section 9.2). The signal itself is concentrated: S197 and S5 carry about 65% of LightGBM's permutation importance (Section 8). Once a model has captured those counters and their changes, there is little left in the inputs to separate a good ensemble from a slightly better one. The remaining errors are mostly silent failures that no SMART-based model sees (Section 9.3).

**The calibration split is too small to rank them.** Its 328 failures give LightGBM a 95% interval of 0.092 to 0.155, wide enough to contain all three ensembles. The two LightGBM runs make the same point: tied on the folds (0.5985 and 0.5987), they differed by 0.009 on the calibration split, as much as the gap between the three ensembles.

**Tuning found plateaus, not peaks.** For all three, the top settings scored within 0.002 to 0.003 of each other on the folds while spanning very different trees, depths and learning rates, and tuning moved each one by less than a fold standard deviation (0.004 to 0.024; Table 7.2). The untuned random forest and LightGBM already scored 0.1045 on the calibration split. Most of the ensembles' advantage therefore comes from the model family, not from the settings. Tuning mattered for only one model, the SVM, whose starting kernel width was badly chosen; for logistic regression it changed nothing (0.532 to 0.533), because a linear model has little to tune beyond the strength of its penalty.


### 9.2 Why the Tree Models Beat the Others

The three tree ensembles beat logistic regression, the SVM and the single decision tree on the calibration split (PR-AUC 0.110 to 0.118 against 0.074 to 0.086), and the paired bootstrap shows the gap is not noise (Section 7.6). The EDA explains why. The signal has four features, and trees suit all four:

- **Counters that are mostly zero.** S5, S197 and S198 are zero for 97 to 99% of healthy drives (Section 5.3). What matters most is whether a counter is above zero, which a tree captures in one split. Logistic regression must squeeze these counters through a signed log and give each a single weight, so a jump from 0 to 1 and a jump from 100 to 101 count almost alike.
- **Threshold effects.** Risk jumps at a cutoff rather than rising steadily (odds ratios of 26 to 59 for any non-zero value). Trees split on cutoffs directly. The SVM did best with a very small `gamma` (Section 7.3), which is close to a linear boundary, so in practice it behaved much like logistic regression.
- **S5 and S197 together.** In the decision tree, training windows showing both S5 and S197 fail 75% of the time, against 1.9% with neither. That is an interaction: one counter matters more when the other is also above zero. Trees model this by splitting on one inside the other. A linear model only adds the two up, unless the interaction is written in by hand.
- **Changes within the window.** A rising counter is 54× (S5) to 97× (S198) more common in failing drives (Section 5.5). Permutation importance confirms it: the change in S5 is the single most important column (a PR-AUC drop of 0.058, against 0.034 for its last value), and S197 follows the same order.

Permutation importance also confirms that the ensembles rely on exactly these signals: S197 and S5 together carry about 65% of the drop in PR-AUC (Section 8).

**Why one tree is not enough.** The single decision tree uses the same splits but has only one set of them. Its scores take only as many values as it has leaves, so many drives tie, and its largest leaf still holds 27.5% of training failures. The random forest averages hundreds of trees and the boosted models add many small corrections, which gives each drive its own score and a much finer ranking.

### 9.3 What the Errors Show

The confusion matrix in Table 8.2 says how many failures LightGBM misses; splitting those misses by what the drive looked like says why. We call a failure *warned* if, at the end of its window, the drive showed any of the three strongest warning counters (S5 reallocated, S197 pending or S198 offline uncorrectable sectors), and *silent* otherwise. Table 9.1 splits the 2025 failures this way, at the rule's budget.

*Table 9.1: Warned and silent failures caught at the rule's budget, 2025 test split.*

| 2025 failures | Count | Share | Caught by LightGBM | Caught by SMART 5 rule |
|---|---|---|---|---|
| Warned (S5, S197 or S198 above zero) | 2,443 | 65.6% | **98.0%** | 80.0% |
| Silent (none of the three) | 1,279 | 34.4% | 13.6% | 0% |

On warned failures the model is close to its ceiling: it catches 98.0% of them, against 80.0% for the rule, which watches only S5. **Of the 1,155 failures LightGBM misses, 1,105 (95.7%) are silent.** Almost all of its remaining error is therefore the limit the literature predicted (Section 3): drives that fail without a SMART warning, which Pinheiro et al. concluded readings like these cannot predict.[^pinheiro2007] A better model trained on the same readings has little room left to gain on warned failures, and the 13.6% it catches among silent failures is the only margin left on these inputs.

The false alarms tell the same story from the other side. Of the 159,056 healthy drives LightGBM replaces, 127,745 (80.3%) were showing a warning sign, against 5.5% of all healthy windows. Its false alarms are not random healthy drives; they are drives with sector damage that did not fail within the next 30 days. Some of them may fail later than the 30-day label can see, so the error count overstates how many replacements were truly wasted, by an amount we cannot measure.

Errors also depend on age (Table 9.2). Recall rises from 45.6% for drives under a year old to about 80% from 5 years on, because young drives fail with the least warning. That is also where the model gains most over the rule: under 1 year it catches 45.6% of failures against 21.4%, and from 1 to 2 years 52.9% against 21.8%.

*Table 9.2: Failures caught at the rule's budget by drive age (from S9 power-on hours), 2025 test split.*

| Age (years) | Failures | Failures per 1,000 windows | LightGBM | SMART 5 rule |
|---|---|---|---|---|
| Under 1 | 430 | 0.76 | 45.6% | 21.4% |
| 1 to 2 | 238 | 0.40 | 52.9% | 21.8% |
| 2 to 3 | 310 | 0.70 | 60.0% | 41.9% |
| 3 to 4 | 495 | 1.06 | 68.5% | 55.4% |
| 4 to 5 | 827 | 1.14 | 68.7% | 51.4% |
| 5 to 6 | 712 | 1.87 | 79.5% | 64.2% |
| 6 to 8 | 523 | 2.55 | 83.2% | 70.2% |
| 8 and over | 187 | 1.30 | 80.7% | **84.0%** |

### 9.4 What This Means for Operators

For the stakeholder this project was built for, an operator with a fixed budget of spare drives and technician hours, the result is practical. Replacing the same number of drives the SMART 5 rule flags today, the model would have caught 2,567 of 2025's failures instead of 1,954, cutting unplanned failures from 1,768 to 1,155, a third fewer, with almost the same number of healthy drives replaced (159,056 against 159,669). Every failure moved from the unplanned column to the planned one is a drive replaced before it erodes the redundancy margin described in Section 2.

The model also lets an operator choose the budget, which the rule cannot. At 1 replacement per 1,000 drives each 30-day period, about 1 in 5 replaced drives would have failed (20.4% precision), against about 1 in 83 for the rule at its own budget. A team that can only act on a short list gets a short list worth acting on, and a team with more capacity can move down the ranking (53.0% of failures caught at 10 per 1,000).

Three conditions limit how far this goes:

- **The model is good enough as a ranking, not as a forecast.** Its calibrated probabilities over-predicted 2025 by 23% (Section 8.2), so an operator sizing a stock of spare drives from them would overbuy. Using them that way would need periodic recalibration on recent months.
- **It does not remove the need for redundancy.** About a third of failures are silent and the model catches only 13.6% of those, so failures with no warning remain routine.
- **It transfers best to fleets like Backblaze's.** On drive models it never saw in training it catches 22.4% of failures against 70.9% on familiar ones (Section 8.4). An enterprise IT team, the second stakeholder in Section 2, can borrow what it learned only if its drives resemble Backblaze's; a fleet of different models would get much weaker results.

For drive manufacturers, the permutation importance gives the evidence Section 2 promised. S197 pending sectors and S5 reallocated sectors carry about 65% of the model's signal, and S1 read error rate a further 16%, while temperature and S199 contribute almost nothing. Because S1's raw value is encoded differently by different manufacturers (Section 11.2), part of its importance may come from telling drive types apart; a standard encoding would let operators use it with confidence.

### 9.5 Surprises

**The rule beats the model on the oldest drives.** For drives 8 years and older, the rule catches 84.0% of failures against LightGBM's 80.7% (Table 9.2), the only group where the rule wins. The cause is visible in where each method spends its budget: the rule spends 20.1% of its replacements on these drives, while LightGBM spends 8.3%, because many old drives carry a few reallocated sectors without failing and the model has learned to discount them. The group holds only 187 failures and 4% of windows, so this is a small cost of a sound trade-off, not a flaw in the model.

**S1 read error rate is the third most important input.** We expected the three sector counters, not S1, to follow S5 and S197. The midterm EDA flagged S1 as encoded differently by Seagate (Section 5.5), so its importance may partly reflect the model telling vendors apart rather than reading errors, and our permutation test cannot separate the two.

**Drives in 2025 showed more warning signs without failing.** The failure rate fell from 2024 to 2025, yet the rule flagged more drives (45.9 per 1,000, against 41.7 on the calibration split), and its precision fell from 1.33% to 1.21%. The same shift explains why the calibrated probabilities over-predicted 2025: the highest-risk drives failed less often than the same scores implied in late 2024. A model calibrated once and left alone drifts, even when its ranking holds.

**Temperature carries almost no signal.** It was one of the inputs planned at the midterm, and drive temperature is a common intuition for failure, yet shuffling it lowers PR-AUC by only 0.003.

### 9.6 What We Cannot Conclude

- **That LightGBM is better than XGBoost or the random forest.** The three are statistically tied on the calibration split (Section 7), and LightGBM was chosen on a tie-break. It is the best-supported choice, not a proven winner.
- **That the model would work on another company's fleet.** All of our data comes from one operator, and the model is much weaker on drive models it has not seen.
- **That the model reads drive health rather than brand.** The comparison with and without the vendor feature was not run. Shuffling vendor costs little (0.016), which suggests the model does not lean on it directly, but S1 may carry vendor information indirectly.
- **Whether silent failures can be predicted at all.** Our data holds only SMART readings. Lu et al. reached much higher scores by adding performance and location data,[^lu2020] which suggests other signals could help, but we cannot test that here.
- **Whether the over-prediction in 2025 is lasting.** We have one test year, so we cannot tell a one-off shift from a trend.
- **How many false alarms were really wasted.** The label covers only the next 30 days, so a replaced drive that would have failed in month two counts as a false alarm.
- **That the important inputs cause failure.** Permutation importance measures what the model relies on, not what makes drives fail, and it was measured on one of the training folds, not on the test year.

## 10. Future Work

### 10.1 Periodic Recalibration on Recent Months

The model was calibrated once, on late 2024 data, and by 2025 it expected 23% more failures than actually happened (Section 8.2). However its ranking of drives still held up, so the issue is the probability scale, not the order. The drive fleet changes over time as older models retire and new ones arrive, so a calibration fitted on one period drifts. A simple fix is to refit the sigmoid calibrator on the latest one or two months of data on a regular schedule, such as monthly. This is cheap because only the calibrator is refitted, not the whole model. It would keep the probabilities usable for planning spare drive stock and replacement budgets. 

### 10.2 Drive Models Not Seen in Training

The model does much worse on drive models it never saw in training: it catches 22.4% of their failures, against 70.9% on familiar ones (Section 8.4). This matters in practice because data centers add new drive models every year, and those drives would be the least protected. Two steps could help. First, retrain the model often enough that new drive models enter the training data soon after they are deployed. Second, test features that describe a drive without naming its exact model, such as vendor, capacity and age. These would let the model apply what it learned from similar drives to new ones. Comparing recall on unseen models before and after would show whether this works. 

### 10.3 The Comparison With and Without Vendor

The midterm planned to train the model twice, with and without the vendor feature, to check whether it predicts failure from drive health or simply learns which brands fail more often. This comparison was not run. Permutation importance gives a partial answer: shuffling vendors costs only 0.016 PR-AUC, which suggests the model does not rely much on vendors directly. However, permutation importance can understate a feature's role when other inputs carry the same information, such as attributes that only some vendors report. The proper test is a model retrained without a vendor and scored on the same calibration and test splits. If its PR-AUC barely drops, the model is learning health signals rather than brand. 

### 10.4 Checking S1 Within Each Vendor

S1 read error rate is the third most important input, but Seagate encodes it differently from other vendors (Section 5.5), so its values cannot be compared across brands. This raises the question of whether S1 actually measures read errors or simply helps the model tell vendors apart. Measuring S1's importance separately within each vendor would answer this. If shuffling S1 still lowers PR-AUC within Seagate drives alone, and within the other vendors alone, it carries real health information. If its importance disappears within each vendor, it was mostly acting as a vendor flag. The result would show whether S1 should be kept as it is, normalized per vendor, or dropped. 

### 10.5 Signals Beyond SMART

About a third of 2025 failures were silent: the drives showed no warning signs in their SMART data before failing, and the model catches only 13.6% of them (Section 9.3). More tuning cannot fix this, because the information is not in the data. Lu et al. reached much higher scores by adding performance data, such as disk latency, and location data, such as the drive's position in the server rack. Backblaze does not publish either, so the next real gain needs a dataset that includes them, or a partnership with an operator that collects them. Until then, silent failures set a ceiling on what any SMART-based model can achieve.


## 11. Problems and Challenges

### 11.1 Class Imbalance

In the natural-rate calibration data, about 1 in 905 drive windows ends in failure. This led to four major problems:
1. Misleading Metrics: Accuracy can not be used to test how good the model is. If the model guessed healthy for all the drives then it would get an accuracy of about 99.9%. We therefore use precision recall curves to test how good the model is.

2. Prior Shift Between Train and the Natural-Rate Fleet: We down sampled the train set to a 1:20 ratio, which led to a 4.76% positive rate, 43 times the calibration prevalence. A model trained on this data produces an inflated failure rate.

3. Cost of False Positives: The EDA shows how hard precision will be. S5 is non-zero for 47.9% of failing windows but also for 3.4% of healthy ones. At the natural rate of about 905 healthy windows per failure, a simple "S5 is non-zero" rule would be right only about 1.3% of the time (§6.1). Thus the threshold we choose must be explicit and not a default value.

4. Limited data for some groups: some drive models have so few failures that a normal-approximation interval gives impossible negative bounds, so the EDA uses exact Poisson intervals for their failure rates. In 2025 the same problem shows up as weak results on drive models never seen in training (Section 8.4).

### 11.2 Missing and Manufacturer-Dependent SMART Attributes

S197 is missing for 2.2% of training rows. Every missing value comes from two Toshiba variants (MG08ACA16TEY, MG07ACA14TEY) that do not report the attribute. This missingness is tied to the model, not random, so filling it with the median alone would make these drives look healthy. XGBoost and LightGBM keep the values missing and handle them natively; the other four models fill in the median and add a "was missing" indicator column, so the gap stays visible.

Another issue we observed is the Vendor specific encoding on the SMART attributes. SMART is only loosely standardised. Seagate stores S1 (read error rate) and S7 (seek error rate) as 48-bit composite values in the tens of millions, while other vendors use different encodings, so the raw values are not comparable across manufacturers. The normalized temperature is the actual °C for Seagate, a falling curve for HGST and a constant 100 for Toshiba. Thus some attributes partly encode the manufacturer rather than the health of the drive.

### 11.3 Temporal Distribution Shift and Unseen Drive Models

The training set covers Jan 2023 to Oct 2024 and the test set covers 2025, so evaluation reflects real-world deployment on future data. Train contains 63 of the dataset's 72 drive models, and 67% of the drives in the test set never appear in train, largely because down-sampling removed most healthy windows from train. Capacity is also strongly tied to age (ρ = −0.845): newer drives are bigger. Taking all this into account we decided to use vendor and capacity features rather than raw model identity, and to consider age relative to each model's population.

### 11.4 Challenges Encountered and Workarounds

<!-- Hashim: add the modeling-phase rows Tyler sent on December 1 to this table. -->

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

<!-- Tyler. The text below is the midterm conclusion; rewrite it around the final results. -->

Drive replacement today is reactive. The rule operators rely on, flagging any drive with reallocated sectors, catches about half of the drives that fail in the next 30 days, but only about 1 in 75 of the drives it flags actually fails. Our first trained model, logistic regression on SMART readings, their 30-day changes and drive characteristics, ranks drives far better: its PR-AUC is 0.082, against 0.0073 for the rule and 0.0011 for random selection. At a budget of 1 replacement per 1,000 drives, about 1 in 6 drives it flags goes on to fail. For an operator with a fixed weekly budget of spare drives and technician hours, that is the difference between a list that is mostly noise and one worth acting on.

These results come from the calibration split. The 2025 test year has not been touched and will be scored once, after the final model is locked. The results also have a ceiling: about half of failing drives show no warning in their SMART counters, so no model built on these readings alone will catch every failure. The rest of the project trains and tunes six models, audits them for manufacturer bias, and reports final test results.

## AI Use Disclosure

This course allows AI tools as long as every use is documented. Uses are listed below by team member. Every number in AI-assisted text was checked against the notebooks' saved outputs or the pipeline's output, and each of us can explain the work listed under our name.

### Tyler Katz

Tool: Claude (Anthropic), used through Claude Code.

- **Code:** Claude helped write `scripts/build_dataset.py`, `scripts/build_modeling_table.py` and `documents/data_card.md` at my request, to requirements I set. I reviewed the output.
- **Report, written by me:** sections 1, 2 and 4.1, and the first paragraph of 4.3. Claude checked them for accuracy and typos.
- **Report, edits by Claude at my request:** corrected sections 5 and 9 to match the fixed EDA notebook; formatted Mrgaj's section 7 text as markdown; wrote the logistic regression results in 7.4 and 7.5 and the note under the 7.4 table from the saved outputs of `baselines/baseline_models.ipynb` (not re-run); made sections 3, 8.1 and 9.2 consistent; trimmed the opening of 7.4; corrected typos and one figure in 9.1 to match 6.1.
- **Review:** Claude reviewed the EDA notebook and the baseline notebook against the rules in WORKPLAN.md. I sent the resulting fix lists to Hashim and Mrgaj.
- **Slides:** Claude generated the first draft of the slide deck (`midterm_slides.pptx`) from this report's content, including the suggested speaker notes. The team reviewed and revised it.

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
