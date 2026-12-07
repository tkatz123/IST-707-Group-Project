# Work Log

What actually got done, newest week first. One entry per week, per person.
Forward-looking plans live in [WORKPLAN.md](WORKPLAN.md).

## Week of November 30 to December 6, 2026

### Tyler Katz

- **December 1: sent Hashim the modeling-phase rows for Section 11**
  (Problems and Challenges): nine rows of challenge, cause and workaround,
  drawn from this log and `WORKPLAN.md`, for the table in 11.4.
- **December 1: restructured `final_report.md` to the final rubric.**
  Renumbered it to 7 Experiments, 8 Best Model, 9 Discussion, 10 Future Work,
  11 Problems and Challenges and 12 Conclusion; removed the midterm's Best
  Model So Far and Future Work plan (both remain in `midterm_report.md`);
  added headings and notes for every teammate section, matching the November
  22 split email; and fixed the in-text section references.
- **Trimmed sections 1 to 4** from about 2,830 to 2,410 words, keeping every
  figure and citation, and added to 4.2 the 40 inputs every model uses,
  checked against each notebook's `build_features`.
- **Wrote Changes Since the Midterm:** the midterm feedback and seven changes
  of course (LightGBM as the final model, one shared and wider feature set,
  logistic regression at 0.0750 rather than 0.082, the SVM on all of train,
  the partly run vendor audit, F1 dropped, and calibration over-predicting
  2025).
- **Drafted Section 8, Best Model:** the tuned settings and what
  "statistically tied" means, calibration, the 2025 test results with a
  confusion matrix at the rule's budget, and results by vendor and for drive
  models never seen in training.
- **Drafted Discussion 9.3 to 9.6:** what the errors show (95.7% of missed
  failures are silent), what the results mean for operators, surprises, and
  what the evidence cannot support. Every number in sections 8 and 9 comes
  from the saved outputs of `final_evaluation.ipynb`,
  `feature_importance.ipynb`, `LIGHTGBM_v1.ipynb` and `test_results.csv`.
- **December 5: reviewed the full report** once Hashim's and Mrgaj's sections
  were in, and wrote Section 12, Conclusion, from the results in Sections 8
  and 9.
- **Fixed five gaps from the review:** added 8.5, Which Inputs the Model
  Relies On (permutation importance from `feature_importance.ipynb`, Figure
  8.3), and pointed the three "Section 8" references and a new 5.3 note at
  it; removed the 5.1 split table that repeated 4.2 and updated the "test held
  out" lines in Sections 5 and 6; corrected "seven places" to six; cut the
  11.3 claim about an age-relative feature no model uses; and deleted a
  leftover comment above 11.4.
- **Cut the report for length:** prose outside tables, references and the AI
  use section went from about 9,430 to about 5,590 words, keeping every table,
  all four figures and all 11 citations. One suggestion dropped from 10.2
  (features that describe a drive without naming its model), since the model
  already uses vendor, capacity and age.
- **Audited every number and citation** in Sections 1 to 12 against the
  notebook outputs, `documents/data_card.md`, the README, or a recomputation
  from `data/modeling/`. Three corrected: Table 9.2's 3-to-4-year failures per
  1,000 windows (1.06 to 1.05), drives a day (236,000 to 235,000), and 6.3's
  "about 12 times better than random", restated as precision (1.3% against
  0.11%) because PR-AUC is only 6.6 times random. All 11 references are cited.
- **Built the final slides:** 11 slides for about 10 minutes, every number from
  the final report, with speaker notes naming the presenter for each slide
  (Tyler 1, 2, 6, 7, 9 and 11; Hashim 3, 8 and 10; Mrgaj 4 and 5).
- **Rewrote my entry in the report's AI use section** to cover the full
  project.
- **AI use this week, for the disclosure:** at my request, Claude trimmed
  sections 1 to 4, wrote the 4.2 feature paragraph, Changes Since the
  Midterm, Section 8 and sections 9.3 to 9.6, restructured the headings, and
  drafted the Section 11 rows. On December 5 it also wrote the Conclusion,
  made the five gap fixes including 8.5, cut the report for length, ran the
  number and citation audit, built the slide deck, and drafted my AI use
  entry.

### Hashim Khan
- **December 2: drafted my final report sections:** trimmed Section 5 by about a third (removed the split table that repeated 4.2, fixed the capacity table, added the Figure 5.1 caption, updated the test-split lines, pointed forward to permutation importance); wrote 9.2 (why the tree models beat the others); wrote Section 10, Future Work; updated Section 11 and added Tyler's modeling-phase rows to 11.4.

### Mrgaj Iyer

- **Drafted Section 7, Experiments, of `final_report.md`:** the evaluation
  protocol, the six model families and why each was tried, each model's search
  space and best settings (Table 7.1), untuned against tuned PR-AUC on the same
  four folds and on calib (Table 7.2), the reruns and widened grids, and the
  calibration-split comparison with the paired bootstrap and decision rule
  (Table 7.3). Every number comes from the saved outputs of the six model
  notebooks and `Models/Comparison/MODEL COMPARISON.ipynb`.
- **Drafted Section 9.1, why the three ensembles tied:** they learn the same
  concentrated signal, the calibration split's 328 failures are too few to rank
  them, and tuning found flat plateaus rather than peaks.

## Week of November 16 to 22, 2026

### Tyler Katz

- **November 21: reviewed the four teammate model notebooks** (Mrgaj's
  logistic regression and LightGBM, Hashim's random forest v3 and XGBoost v2).
  Mrgaj's two are sound: current data, the shared features and folds, results
  sections filled in. **Hashim's two had run on the modeling table from before
  the SSD fix** (170,205 training and 297,879 calibration rows, against 169,827
  and 297,009), so their folds and calibration rows differed from every other
  model and their calib predictions could not be lined up with the rest.
- **November 21: reran the random forest and XGBoost on the current data**,
  with the data path fixed and each grid widened to contain both earlier
  winners (random forest 3,072 combinations, 30 draws; XGBoost 62,208
  combinations, 100 draws).
  - Random forest: time-CV PR-AUC 0.577 untuned, **0.581** tuned (800 trees,
    depth 12, `max_features=0.5`); calib PR-AUC **0.1102**.
  - XGBoost: time-CV 0.571 untuned, **0.595** tuned (500 trees, learning rate
    0.04, depth 4); calib **0.1114**.
- **November 21: widened Mrgaj's LightGBM grid and reran it** (`num_leaves`
  and `min_child_samples` had both landed on a grid edge; 49,152 combinations,
  100 draws instead of 20). Tuned time-CV **0.5987**, calib **0.1183**. The
  first run scored 0.5985 on time-CV and 0.1089 on calib: two models tied on
  the training folds differ by 0.009 on calib, which shows how noisy calib is
  with only 328 failures.
- **November 21: wrote the decision tree read-out** (sections 8.1 to 8.3 of
  `DECISION TREE_v1.ipynb`): the readable depth-5 tree (`dt_depth5.joblib`,
  plotted and printed as rules) and the importances of the tuned tree. The root
  split is any reallocated sector (`s5_last`); in the (sampled) training split,
  windows showing both S5 and S197 fail 75% of the time against 1.9% with
  neither; the largest leaf still holds
  27.5% of training failures; `s5_last` and `s197_last` carry 68% of the
  importance, and no S199 column or missing-value indicator is used.
- **November 21: brought the markdown of every model notebook current** with
  the reruns, and corrected several statements that no longer matched the code
  or the outputs.
- **November 21: built `Models/Comparison/MODEL COMPARISON.ipynb`**, which
  compares all six tuned models on the same 297,009 calibration windows:
  results table (PR-AUC, ROC-AUC, precision and recall at 1 per 1,000, 10 per
  1,000 and the SMART 5 rule's own budget of 41.7 per 1,000), a 1,000-draw
  paired bootstrap, and a decision rule. Calib PR-AUC: LightGBM 0.1183, XGBoost
  0.1114, random forest 0.1102, SVM 0.0856, logistic regression 0.0750,
  decision tree 0.0736, rule 0.0073, random 0.0011. **LightGBM, XGBoost and the
  random forest are statistically tied**; all three beat the other models.
  **LightGBM chosen** on the tie-break (time-CV PR-AUC 0.5987 against 0.5952 and
  0.5806): the best-supported choice, not a clear winner. Two figures saved for
  the report.
- **November 22: corrected the comparison notebook's description of the
  decision rule.** It said the rule was written before any result was seen; the
  calib and time-CV point estimates were already known, and only the bootstrap
  and tie-break had not run.
- **November 22: built `Models/Final_Evaluation/final_evaluation.ipynb`,
  calibration and the final test.**
  - Reloaded the chosen model and confirmed it reproduces calib PR-AUC 0.11827
    and all 297,009 saved scores. Its mean predicted probability was 0.0278
    against an actual rate of 0.0011, about 25 times too high, because training
    is sampled to 20:1.
  - Compared sigmoid and isotonic calibration out-of-fold on calib (5
    stratified folds). **Sigmoid chosen**: Brier 0.001028 against 0.001035,
    both better than a constant at the failure rate (0.001103); isotonic
    collapsed the scores to 170 distinct values. `CalibratedClassifierCV` with
    `cv="prefit"` no longer exists in scikit-learn 1.9, so the model is wrapped
    in `FrozenEstimator` instead.
  - Fit the sigmoid on all of calib and saved it as
    `Models/artifacts/lgbm_calibrated_sigmoid.joblib`. Its two parameters
    (slope 0.975, shift 3.97 on the log-odds) are close to the textbook
    correction for undersampling from 20:1 to 1 in 905 (slope 1, shift 3.81).
  - **Opened the 2025 test split once** (3,521,973 windows, 3,722 failures,
    matching the README). Test PR-AUC **0.1088** (95% interval 0.099 to 0.118,
    from a bootstrap that resamples drives, since each drive contributes about
    10 windows), 16 times the SMART 5 rule. At the rule's own budget (45.9 per
    1,000 in 2025) LightGBM catches **69.0%** of failures against the rule's
    52.5%; at 1 per 1,000, 20.4% precision.
  - **Calibration transfers only in part.** Brier 0.000993 beats a constant at
    the calibration rate, but the model expected 4,590 failures in 2025 against
    3,722 (23% too many), almost all in the top decile. Decided to report the
    probabilities with that limit stated rather than drop them.
  - **Drive model mix checked:** drive models never seen in training hold 147
    of the 3,722 failures, and LightGBM catches 22.4% of them against 70.9% on
    familiar models. LightGBM beats the rule in every vendor; Toshiba is the
    weakest for both.
  - Two figures for the report: failures caught by budget in 2025, and the
    calibration curve for calib and test.
- **November 22: built `Models/Final_Evaluation/feature_importance.ipynb`**,
  permutation importance for LightGBM, refit on fold 3's training months and
  measured on its validation months. **S197 pending sectors and S5 reallocated
  sectors carry about 65% of the total PR-AUC drop**, S1 read error rate a
  further 16%, and nothing else more than 3%. The change in S5 within the window
  matters more than its level, which the SMART 5 rule ignores. One figure for
  the report.
- **AI use this week, for the disclosure:** the grid and path edits to the
  random forest, XGBoost and LightGBM notebooks and all of their rerun
  markdown; the decision tree section 8 markdown; all of the comparison
  notebook (Python and markdown); in `final_evaluation.ipynb`, the markdown,
  two small fixes in section 5, a cleanup pass, and all of section 7 onward
  (test evaluation and figures); and all of `feature_importance.ipynb`. The
  decision tree section 8 code and the `final_evaluation.ipynb` sections 1 to 6
  code are Tyler's.

### Hashim Khan

- **November 14: ran and pushed both notebooks** (commit `e91f0c0`). Random forest: time-CV 0.575, calib 0.0869. XGBoost: time-CV 0.593, calib 0.1251. Both ran on the older modeling table (297,879 calib rows), so Tyler reran them on the current table on November 21.

## Week of November 9 to 15, 2026

### Tyler Katz

- **November 10: audited the repository against the final rubric** after the
  in-class rubric walkthrough. About 10 documented runs so far: the two
  baselines, plus a first fit and a search for each of the decision tree,
  random forest, XGBoost and SVM. **Found that the before-tuning and after-tuning
  numbers could not be compared**: before-tuning scores were on calib (failures
  about 1 in 905, PR-AUC 0.034 to 0.100) and tuned scores on the training folds
  (1 in 21, PR-AUC 0.548 to 0.595), so the jump is mostly the failure rate, not
  tuning.
- **November 10: wrote the seven-step plan for the remaining code work** and
  emailed it to Hashim and Mrgaj with an owner for each step: tune logistic
  regression, build and tune LightGBM, score every untuned model on the same
  folds, widen the searches whose best value sits on a grid edge, score each
  tuned model once on calib, compare and calibrate the best model, and score
  test once. The email also sets out why train, calib and test each have one
  job.
- **November 10: created `Models/artifacts/` for every saved model** (commit
  `d53f0f0`). Moved `dt_best.joblib` and `svm_best.joblib` into it, and set all
  four model notebooks to save both an untuned `<model>_base.joblib` (right
  after the first fit in 5.1) and the tuned `<model>_best.joblib` there.
  Pointed the random forest and XGBoost notebooks at `../../data/modeling/`,
  and moved the `.gitignore` entries for the random forest's large model files
  to the new folder. Made with AI assistance.
- **November 13: steps 3 and 5 of the remaining code plan for the decision
  tree and SVM.**
- **Step 3, untuned models scored on the time folds** (new section 6.2 in both
  notebooks). `cross_validate` on the untuned model with the same 4 time-based
  folds and the same four metrics as the search, so the before-tuning number is
  on the same scale as the tuned one. The old before-tuning numbers were on
  calib, where failures are 1 in 905 rather than 1 in 21, so they could not be
  compared with the search scores.
  - Decision tree: untuned PR-AUC **0.527** (std 0.034) against tuned 0.548
    (std 0.033). Tuning gained 0.021, less than one std, so the starting
    settings were already close to the best a single tree can do.
  - SVM: untuned PR-AUC **0.459** (std 0.044) against tuned 0.551 (std 0.029).
    Tuning gained 0.092, about two std, mostly from the much smaller `gamma`.
    The untuned SVM also used 500 kernel components against the tuned 1,000,
    so part of the gap is the component count.
- **Added the same section 6.2 (markdown, empty code cell and a results
  placeholder) to the random forest and XGBoost notebooks**, so all four model
  notebooks match for Hashim's step 3 and can serve as templates for Mrgaj's.
  The random forest version notes that its untuned model uses
  `class_weight="balanced_subsample"` while every tuned setting uses
  `"balanced"`.
- **Fixed two errors in the existing markdown**: the XGBoost search section
  still said it had not been run, so it now records the saved results (5.6
  minutes, PR-AUC 0.595, std 0.030); the random forest section named the wrong
  results file (`rf_search_results.csv`, not `rf_search_results_ranked.csv`).
- **Step 4 for the SVM skipped, by decision.** The plan was to widen `C` past
  100, but the search already shows a plateau (`C` from 10 to 100 adds almost
  nothing) and the search takes over 30 minutes.
- **Step 5, each tuned model scored once on calib** (new section 7 in all four
  notebooks, filled in for the decision tree and SVM). The tuned model is loaded
  from `Models/artifacts/<model>_best.joblib`, the file the final test will use,
  and its predictions are saved as `<model>_calib_preds.csv` with the columns
  `serial_number`, `window`, `label` and `prob`.
  - Decision tree: calib PR-AUC **0.0736**, against 0.0701 untuned.
  - SVM: calib PR-AUC **0.0856**, against 0.0336 untuned, about 2.5 times
    higher. Its `prob` column holds margin scores, not probabilities, until
    Platt scaling in step 6.
  - Both files hold 297,009 rows and 328 failures, matching calib exactly.
- Saved the untuned models as `dt_base.joblib` and `svm_base.joblib` in
  `Models/artifacts/`.
- **Found that the saved pipelines need `build_features` (and, for the SVM and
  logistic regression, `signed_log`) defined before `joblib.load`**, because
  pickle stores those functions by name, not by code. The comparison and final
  test notebooks will have to define them or import them from a shared file.
- Calib PR-AUC of the tuned models so far: SVM 0.0856, decision tree 0.0736.
- The markdown in sections 6.2 and 7 was drafted with AI assistance; the code
  is Tyler's. To be recorded in the AI-use disclosure.

### Hashim Khan

- **November 13: reviewed the random forest notebook.** Found that the saved results did not match the notebook's own search, that the calib predictions had 297,879 rows instead of 297,009, and that `min_samples_leaf` sat on the edge of the grid. Also noted that the untuned and tuned models used different `class_weight` settings, and that the saved pipeline needs `build_features` defined before `joblib.load`.
- **November 14: ran and pushed both notebooks** (commit `e91f0c0`). Random forest: time-CV 0.575, calib 0.0869. XGBoost: time-CV 0.593, calib 0.1251. Both ran on the older modeling table (297,879 calib rows), so Tyler reran them on the current table on November 21.

### Mrgaj Iyer

- **November 15: completed steps 1, 2, 3 and 5 of the code plan** for
  logistic regression and LightGBM, following the structure of the decision
  tree notebook (same `build_features`, time folds and four metrics).
  - **Logistic regression** (`Models/Logistic_Regression/LOGISTIC
    REGRESSION_v1.ipynb`): untuned model (`C=1`, balanced) with a signed log
    before the scaler; grid search over `C`, penalty and solver (36
    combinations, 88 minutes). Time-CV PR-AUC 0.532 untuned, **0.533** tuned
    (`C=100`, l2, liblinear); calib 0.0739 untuned, **0.0750** tuned. Tuning
    made no real difference.
  - **LightGBM** (`Models/LightGBM/LIGHTGBM_v1.ipynb`): untuned model on
    default settings, with `subsample_freq=1` so the search's `subsample`
    values take effect; randomized search with 20 draws. Time-CV PR-AUC 0.592
    untuned, **0.5985** tuned; calib 0.1045 untuned, **0.1089** tuned.
  - Both notebooks score the untuned model on the same four time folds after
    6.1, and score the tuned model once on calib, saving
    `lr_calib_preds.csv` and `lgbm_calib_preds.csv`. Saved models are in
    `Models/artifacts/` (scikit-learn 1.6.1).
  - **Added `lightgbm` to `requirements.txt`.**
  - Known warnings: "Unknown solver options: iprint" on the lbfgs fits, from
    scikit-learn 1.6.1 running with a newer SciPy, which does not change the
    fits; and "max_iter was reached" on some saga fits, none of which ranked
    near the top.

## Week of November 2 to 8, 2026

### Tyler Katz

- **Pushed the SVM notebook, its search results and the October 26 worklog
  entry** (November 2, commit `55376d2`). The SVM work itself is logged under
  the week of October 26.
- **Reviewed the final rubric against the repository** (November 5, the day
  after it was posted), with AI assistance, and sent Hashim and Mrgaj the list
  of what the final report and code still need.

### Hashim Khan

- **November 7: completed steps 3 and 5 of the code plan for the random forest and XGBoost.** Wrote the section 6.2 code (the untuned model scored with `cross_validate` on the same 4 time folds and four metrics as the search) and the section 7 code (the tuned model loaded from `Models/artifacts/` and scored once on calib, with predictions saved to `rf_calib_preds.csv` and `xgb_calib_preds.csv`). Saved them as new notebooks, `RANDOM FOREST_v3.ipynb` and `XGBoost_V2.ipynb`, leaving the earlier versions unchanged.


### Mrgaj Iyer

- No commits this week.

## Week of October 26 to November 1, 2026

### Tyler Katz

- **Built and tuned the decision tree** (`Models/Decision_Tree/DECISION TREE_v1.ipynb`),
  adapted from Hashim's random forest notebook with the same features,
  preprocessing and time-based folds, so the models compare directly.
  - First tree (depth 10, leaf 20): calibration PR-AUC 0.0701, ROC-AUC 0.879,
    against 0.082 for logistic regression and 0.0995 for the untuned forest.
  - Randomized search over 100 of 4,320 combinations (400 fits, under a
    minute), adding split rule and cost-complexity pruning (`ccp_alpha`) to the
    grid. The first search picked a leaf size of 100 at the edge of its range;
    widened to 50 to 500 and re-run, larger leaves scored worse, so 100 holds.
  - Best: depth 15, leaf 100, entropy, `ccp_alpha=1e-5`, time-CV PR-AUC
    **0.548** (std 0.033). Pruning barely mattered. The best depth-5 tree
    scores 0.530 and is small enough to draw in full.
  - Saved `dt_best.joblib` and `dt_search_results_ranked.csv`.
- **Built and tuned the SVM** (`Models/SVM/SVM_v1.ipynb`).
  - An exact kernel SVM (`SVC`) cannot fit 170k rows in reasonable time, so
    the notebook approximates the RBF kernel with `Nystroem` and trains a
    `LinearSVC` on it.
  - Numeric columns get the baseline's signed log transform and standard
    scaling, which an SVM needs and the trees did not.
  - SVMs give margin scores, not probabilities, so the calibration table uses
    margin thresholds and drops the Brier score until calibration.
  - First SVM: calibration PR-AUC 0.0336, ROC-AUC 0.879. Its default `gamma`
    was far larger than anything that ranked well in tuning.
  - Grid search in two rounds. The first (24 combinations, 96 fits, 12.6 min)
    put all three best values on the edge of the grid; the second (9
    combinations, 36 fits, 31.7 min) moved past them.
  - Best: `C=100`, `gamma=0.0003`, 1,000 components, time-CV PR-AUC **0.551**
    (std 0.029). The top 5 settings are within 0.004. Every top setting uses a
    very small `gamma`, so the SVM does best with a smooth, nearly linear
    boundary.
  - Saved `svm_best.joblib` and `svm_search_results_ranked.csv`.
- Time-CV PR-AUC so far: random forest 0.573, SVM 0.551, decision tree 0.548.
- The markdown in both notebooks was drafted with AI assistance; to be
  recorded in the AI-use disclosure.

### Hashim Khan
- **October 27: built and tuned the random forest** (`RANDOM FOREST_annotated.ipynb`, later renamed `RANDOM FOREST_v2.ipynb`), with the shared features, preprocessing and time-based folds. Untuned calib PR-AUC 0.0995; tuned time-CV PR-AUC 0.573 (std 0.032) after a 36-minute randomized search.
- **October 28: fixed bugs in the random forest notebook** and saved the ranked results to `rf_search_results_ranked.csv`.
- **October 29: built and tuned XGBoost** (`XGBoost_V1.ipynb`) on the same features and folds, leaving missing values for XGBoost to handle itself. Untuned calib PR-AUC 0.0927; tuned time-CV PR-AUC 0.595 (std 0.030), 5.6-minute search.

## Week of October 13 to 19, 2026

### Tyler Katz

- **Wrote sections 1 to 4 of the midterm report**: Problem, Stakeholders and
  Significance, Related Work, and Dataset. Cut the section skeleton for these
  from 19 subsections down to the rubric's own headings, with Dataset split into
  Source, Size and Features, and Why We Trust It.
- **Rebuilt Related Work in response to the proposal feedback** that the
  literature review was too narrow. It now covers current threshold practice,
  the two 2007 field studies, and machine learning work from 2005 to 2021
  (Murray et al., Li et al., Botezatu et al., Aussel et al., Lu et al., Amram et
  al.), plus Backblaze's own 2016 SMART analysis, then states where this project
  fits and what it inherits as a limit. Nine sources, cited with GitHub footnotes.
- **Corrected the proposal's dataset figures in the report**: 22 SSD models and
  1.142% of rows (not 13 and 0.78%), and SMART 187 and 188 at 35% coverage, so
  excluded.
- **Cross-checked our data against Backblaze's published totals.** Our cleaned
  2025 data holds 116,161,686 drive-days against Backblaze's published
  115,638,676, within 0.5%. Counted from the per-quarter build output, without
  opening the test file.
- Added where the data can be found (Backblaze's Drive Stats page and the
  README's rebuild steps), since the rubric does not allow submitting data.
- **Moved `midterm_report.md` to the repository root**, where the rubric
  requires it, and updated its image path to `documents/images/`.
- **Sent Hashim a fix list for the EDA notebook** (October 15) after reviewing
  it against the split rules in WORKPLAN.md.
- **Corrected sections 5 and 9 of the report against the fixed EDA notebook**: calibration-split figures (1 in 905, 43x, weight x36) in place of
  test-split ones, removed claims and tests the notebook no longer computes, and
  fixed the capacity table.
- **Reviewed Mrgaj's logistic regression notebook and sent a fix list**
  (October 17): the no-training baseline was missing, the threshold was chosen
  on the train fold rather than calib, and the data path failed from the repo
  root.
- **Moved `baseline_models.ipynb` into `baselines/`**, so its
  `../data/modeling` path resolves and matches section 6.
- **Added Mrgaj's section 7 text to the report** and filled in the logistic
  regression results in 7.4 and 7.5 from the notebook's saved outputs.
- Fixed two inconsistencies between sections: section 3's model count (six, to
  match section 8) and section 8.1's handling of missing S197 values (to match
  9.2).

### Hashim Khan

- **Wrote section 5, Exploratory Data Analysis** (October 13): the five
  analyses (class imbalance and prior shift; failure by manufacturer, model and
  age; SMART signatures of failing vs healthy drives; raw vs normalized SMART
  values; correlation, redundancy and degradation), with the 5.4A figure.
- **Wrote section 9, Problems and Challenges** (October 13 to 15): class
  imbalance, missing and manufacturer-dependent SMART attributes, temporal shift
  and unseen drive models, and the challenges and workarounds table.
- **Fixed the EDA notebook from the October 15 review**: the test
  split now loads only the serial number and window keys, Analysis 2 and the
  chi-square test run on calib, the negative weight is corrected to 36.05, and
  the overclaims and contradictions are fixed. Updated section 5 to match.
- **Wrote section 8, Future Work** (October 18): the six models, tuning
  and calibration, the manufacturer-bias audit, the final evaluation plan, and the
  timeline.

### Mrgaj Iyer

- **Built the logistic regression baseline** (October 16):
  chronological fit and validation folds, signed-log scaling, a budget table on
  calib, and a Platt calibration check.
- **Reworked it into `baseline_models.ipynb` after the October 17 review**: added the SMART 5 rule as the no-training baseline, chose the
  threshold on calib, split calib 50/50 by drive (half A picks the threshold and
  fits Platt scaling, half B checks both), left window 17 out as a gap between
  fit and validation, added an S197 missing indicator, and used vendor and
  capacity in place of drive model. PR-AUC 0.082 against 0.0073 for the rule and
  0.0011 for random.
- **Wrote section 6, Baselines**, and updated 9.2 to describe the
  S197 indicator.
- **Wrote section 7, Best Model So Far** (October 18), sent to Tyler and added to
  the report.

## Week of October 6 to 12, 2026

### Tyler Katz

- No commits this week.

### Hashim Khan

- **Built the EDA notebook (`EDA_HDD_Failure.ipynb`):**
  - Documented dataset provenance, dataset sizes, and a feature catalogue.
  - Completed a 12-point data-quality audit, with all checks passing.
  - Analyzed missing values and identified gaps associated with specific drive models, indicating that average imputation may be inappropriate.
  - Conducted five statistical analyses:
    1. Class imbalance and differences in failure rates across dataset splits.
    2. Failure rates by manufacturer, model, and age.
    3. SMART warning signs in failing versus healthy drives.
    4. Raw versus vendor-normalized SMART values.
    5. Correlation, feature redundancy, and changes within each window.
  - Reviewed the charts for readability and color-blind accessibility, fixing overlapping labels and titles.

- **Created the midterm report skeleton** (`documents/midterm_report.md`,
  October 8).

### Mrgaj Iyer

- No commits this week.

## Week of September 29 to October 5, 2026

### Tyler Katz

- **Fixed the negative-sampling seed** in `scripts/build_modeling_table.py`. It
  mixed the seed with Python's `hash()`, which changes every time Python starts,
  so each rebuild drew a different set of training negatives. Replaced with a
  fixed seed of 42.
- **Rebuilt the modeling table and verified it is reproducible.** A second run
  into a separate folder produced a training file identical to the first
  (`DataFrame.equals`). Train 169,827 rows (8,087 positives), calib 297,009
  (328), test 3,521,973 (3,722). The difference from the September 27 figures is
  exactly the four SSD models removed that day.
- Checked the rebuilt training file for data quality before EDA starts. The notes
  are in `documents/data_card.md` under "Worth knowing before EDA".
- Moved the EDA output files into `eda/outputs/` and updated the paths in
  `eda/column_coverage.py`, `scripts/build_dataset.py` and the README. Re-ran both
  scripts on Q1 2023 to confirm they still work: the column list and the
  narrowed Parquet matched the committed versions exactly.
- Updated the README, WORKPLAN and data card to the rebuilt numbers. Several
  still carried figures from before the SSD fix.

### Hashim Khan

- **Focus:** Understanding the modeling files and building the analysis.
- **Profiled the three modeling files:**
  - Train: 169,827 windows, including 8,087 failures.
  - Calibration: 297,009 windows, including 328 failures.
  - Test: 3,521,973 windows.
  - Confirmed that the datasets contain Backblaze SMART data organized into 30-day windows and are split chronologically. The training set was down-sampled to exactly 20 healthy windows per failure.

- **Set up the environment:** Installed the plotting, statistical analysis, and notebook libraries, including `matplotlib`, `seaborn`, `scipy`, `scikit-learn`, `nbformat`, and `nbconvert`.


### Mrgaj Iyer

- No commits this week.

## Week of September 22 to 28, 2026

### Tyler Katz

- Downloaded all twelve quarterly Backblaze Drive Stats archives, Q1 2023 through
  Q4 2025. 11 GB compressed, about 110 GB of CSV, held in `data/raw/` and
  gitignored.
- Rewrote `eda/column_coverage.py` to read from the zips directly rather than a
  directory of loose CSVs, to scan quarters in parallel, and to answer a question
  the single-quarter version could not: which columns exist in every quarter.
- Ran the coverage pass over all twelve quarters. **314,457,081 drive-days.**
  Results in `eda/coverage_all_quarters.csv` and `eda/coverage_by_quarter.csv`.
- **Found that the schema drifts across the project's date range.** Q1 2023 ships
  179 columns, Q2 2023 ships 186, Q3 2023 through Q1 2024 ship 193, and Q2 2024
  onward ship 197. 179 columns are common to all twelve quarters. Since we train
  on 2023 to 2024 and test on 2025, any column missing from the early quarters
  would be absent in training and present in test, so only the common 179 are
  usable.
- Locked the modeling column set at **33 columns**: 5 identifiers plus 14 SMART
  attributes in raw and normalized form (1, 3, 4, 5, 7, 9, 10, 12, 192, 193, 194,
  197, 198, 199). Written to `eda/locked_columns.txt`.
- **Found that SMART 187 and 188 have only 35% coverage**, not the 97% the
  proposal's Data section implies for the literature-supported attributes. Both
  are among Backblaze's own five headline stats, so this needs addressing in the
  midterm report. See the open decision in WORKPLAN.md.
- **Corrected the SSD exclusion.** The proposal says 13 SSD models and 0.78% of
  rows, which comes from matching "SSD" in the model string. Four Micron models
  carry no "SSD" in their name (`MTFDDAV240TCB`, `MTFDDAV480TCB`,
  `MTFDDAV480TDS`, `Micron 5300 MTFDDAK480TDS`) and one has the part number
  mid-name rather than as a prefix. Across the full fleet the real figure is
  **18 models and 0.864% of rows.**
- Wrote `scripts/build_dataset.py` and built the narrowed dataset:
  **311,740,279 rows across 12 Parquet files, 5.7 GB**, in `data/processed/`.
  Reconciles exactly against the coverage count minus the SSD rows.
- Added `requirements.txt` so all three of us resolve the same package versions.
- Wrote `scripts/build_modeling_table.py` and built the modeling table.
  **The engineering problem it solves:** the data is partitioned by date and every
  feature is per drive over time, so a drive's history is spread across up to
  twelve files and the full dataset is about 68 GB in memory. It runs in two
  stages, first repartitioning into 64 buckets keyed on a hash of
  `serial_number` so every row for a drive lands in one bucket, then windowing
  each bucket independently in parallel.
- **Modeling table: 170,205 training rows at 20:1, 297,879 calibration rows and
  3,531,820 test rows at true prevalence, 94 columns, built in 3.5 minutes.**
  12,155 of the 13,307 source failure events become positives, 91.3%.
- **Found and fixed a labeling bug during validation.** The minimum-observed-days
  filter was being applied before labeling, which meant a window too sparse to be
  a feature row was also removed as a label source, so the window before it lost
  its successor and any failure in it vanished. Recovered 2.4% of positives.
- **Removed `failed_in_window` from the output.** It records whether the drive
  failed during the window itself, which is needed to label the previous window
  and is zero on all but 6 of 4 million rows afterwards. A column named that,
  sitting beside the label, is an invitation to train on it.
- Split the remaining work with the team: Hashim takes EDA, Mrgaj takes the
  baseline models, Tyler takes final tuning and evaluation. Recorded in
  WORKPLAN.md.
- Added `documents/data_card.md`: every column in the modeling table explained,
  the size of each dataset, and what to drop before fitting.
- **Found four SSD models that got past the SSD filter** while writing the data
  card: `DELLBOSS VD`, `WDC WDS250G2B0A`, `Seagate IronWolf ZA250NM10002` and
  `WD Blue SA510 2.5 250GB`. None has "SSD" or a Micron part number in its model
  string. They account for 500 training rows (18 positives) and 870 calibration
  rows, and they move the true SSD share to **22 models and 1.142% of rows**, not
  the 18 models and 0.864% recorded above.
- **Fixed the SSD filter and rebuilt the pipeline the same day.** All 22 SSD
  models are now excluded, and the narrowed dataset holds 310,866,734 rows.

### Hashim Khan

- No commits this week.

### Mrgaj Iyer

- No commits this week.

## Week of September 15 to 21, 2026

No commits were made to the repository this week. The written
proposal were both due September 15 and the week went to coursework.

## Week of September 8 to 14, 2026

### Tyler Katz

- Created the repository and the proposal template.
- Wrote the Data and Methods section of the proposal.
- Wrote `eda/column_coverage.py` and ran it over Q1 2025 to establish the column
  coverage figures cited in the proposal. Outputs committed as
  `eda/coverage_q1_2025.csv` and `eda/models_q1_2025.csv`.
- Inspected a full quarter before committing to the dataset: 90 daily files,
  no missing or duplicate days, 27,799,986 rows, 318,426 distinct drives,
  1,067 recorded failures.
- Added `pjmcswee` and both teammates as repository collaborators.
- Edited, checked against the rubric, and submitted the proposal.

### Hashim Khan

- Wrote the Introduction section of the proposal.
- Wrote the Literature Review, including the two 2007 papers (Pinheiro et al.
  and Schroeder and Gibson) and the references.

### Mrgaj Iyer

- Wrote the Project Plan section of the proposal.
- Wrote the Risks section.

## Week of September 1 to 7, 2026

- Project assigned in class September 1. Teams collected September 8.
- Team formed: Tyler Katz, Hashim Khan, Mrgaj Iyer.
- Topic chosen: predicting hard drive failure from Backblaze Drive Stats fleet
  telemetry. Checked against the instructor's stated exclusions (no
  recommendation systems, no reinforcement learning, no agents).
