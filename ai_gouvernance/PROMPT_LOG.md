# Prompt log

One table per team member. Each member logs **their own** prompts as they use an AI tool: date, tool, prompt (or a short summary), and what was kept or changed.

## Violette

| date | tool | prompt (summary) | what was kept / changed |
|---|---|---|---|
| 2026-12-01 | Claude | Review our data-prep code: clean it up, split it into commented cells and translate it to English. Then rethink the baseline: predict the temperature, deduce the heat island, avoid leakage (e.g. air density) and consider working per night. | Code restructured; target redefined as the night-time urban − rural difference (Melun as rural station); Ridge baseline + gradient boosting; risk map per arrondissement. |
| 2026-12-02 | Claude | Rewrite the AI-use section of the report and reorganise this log per member. | This file and the AI paragraph of the report. |

## Chloé

| date | tool | prompt (summary) | what was kept / changed |
|---|---|---|---|

| 2026-11-26 | Gemini | Start the data-preparation notebook: load multiple CSV files, clean missing/erroneous values, standardize formats, and build the initial dataset. | Kept CSV loading, cleaning, and dataset structuring steps; refined column filtering and leakage checks as the pipeline evolved. |

| 2026-12-05 | Gemini | Build and run the data-prep and ML pipeline on the base notebooks (`uhi_station_night.csv`, 14 weather + 8 morphology features, chronological splits 1990–2014 / 2015–2019 / 2020–2026, no target/ID leakage), replace missing `CatBoost` with `ExtraTreesRegressor`, add engineered interaction features and `M5_Blend_ET_MLP_HGB`, fix runtime bugs (`KeyError`, `ValueError`, MLP convergence), and run monthly, regime, and station error analysis. | Kept the base notebooks structure and chronological split; kept `All_27` features, `M1_ExtraTrees_tuned`, `M2_HGB_tuned`, `M3_RandomForest`, `M4_MLP_tuned` (`max_iter=300`), and `M5_Blend_ET_MLP_HGB` (Test RMSE 1.3183 °C, R² 0.5522); updated markdown cells and documented extreme-UHI underprediction and station `75110001` errors. |

| | | | |

## Dorian

| date | tool | prompt (summary) | what was kept / changed |
|---|---|---|---|
| 2026-12-09 | GitHub Copilot | Review the repository and propose notebook cells to compare at least four relevant regression models for predicting night-time UHI, with a chronological evaluation, baseline comparison, and LOSO analysis. | Proposed an experimental workflow using Ridge, HistGradientBoosting, Random Forest, and Extra Trees, with a naive mean reference and regression metrics. Review and adapt the code and results before use. | 
| 2026-12-09 | GitHub Copilot | Write explanatory Markdown cells in English to introduce each modeling code cell, and explain what LOSO is and why it is relevant. | Provided Markdown cell drafts and an explanation of LOSO as a complementary spatial-generalization evaluation. |

## Marin

| date | tool | prompt (summary) | what was kept / changed |
|---|---|---|---|
| 2026-12-06 | Claude | Review the week-3 advanced models (Random Forest, HistGradientBoosting, MLP, Extra Trees): are they suited to our data (12 stations, 8 morphology features with only 12 distinct values)? Suggest a small hyper-parameter grid per family that can be scored on validation in reasonable time. | Kept one factory per family (`make_forest`, `make_hgb`, `make_mlp`, `make_ridge`) with imputation inside the pipeline; small grids on `min_samples_leaf` / `max_features` for the forests, `max_leaf_nodes` / `learning_rate` for HGB, `hidden_layer_sizes` / `alpha` + early stopping for the MLP. Dropped the larger grids (too slow for the gain). |
| 2026-12-07 | Claude | Structure the final-tests notebook: compare every model (week-2 baselines B0–B2, week-3 models, structured variants E1–E5 from `03_model_improvements`) with one protocol: config chosen on validation 2015–2019, final fit on 1990–2019, single evaluation on the test period 2020–2026. Map the sections to the week-4 objectives. | Kept the section plan and the objectives table at the top of `04_final_tests.ipynb`; added a leakage guard and the check that LARIBOISIERE is never seen in the training years. |
| 2026-12-07 | Claude | The MLP has the best validation MAE but I don't trust a 765-night / 5-station validation set. How can I choose the final model without looking at the test period? | Rule written before using the test set: paired night-block bootstrap on validation to detect ties, then leave-one-station-out MAE on the training years as tie-break, then parsimony for the stack. Result: Extra Trees selected (LOSO 0.855 °C vs 1.525 °C for the MLP). |
| 2026-12-08 | Claude | The test rows are not independent (4 stations share the same weather every night). How do I put a confidence interval on the test MAE and test whether Extra Trees is really better than the other models? | Kept `night_bootstrap_mae` (2,000 resamples of whole nights, paired between models): 95 % CI on each MAE, ΔMAE vs Extra Trees and share of resamples where a model beats it. Conclusion kept in the text: Extra Trees and Random Forest are statistically tied; all other models significantly worse. |
| 2026-12-08 | Claude | In-depth evaluation of Extra Trees: which plots and breakdowns show where and when the model fails? Also turn the regression output into a probability of a strong-UHI night (ΔT ≥ 3 °C) to compare with the week-2 logistic regression. | Kept observed vs predicted hexbin + calibration, residuals per decile (regression to the mean), errors per station / month / year / weather regime, summer-2022 heat-wave time series, and the Gaussian error model with σ estimated on validation only. Rewrote the interpretation paragraphs myself from the printed numbers. |
| 2026-12-09 | Claude | Interpretation and demo: permutation importance on test (per feature and per block weather vs morphology), partial dependence with ICE and the wind × road interaction, then apply the final model to the 250 m grid to rebuild the arrondissement risk map. | Kept block permutation (morphology +0.70 °C vs weather +0.39 °C), PDP/ICE figures, `predict_grid` by chunks of 50 nights, heat-wave and single-night maps, and the Spearman check against the week-2 map (0.979). |
| 2026-12-09 | Claude | Help me list the limitations of the dataset and of the model, and realistic improvements, for the last section and the report. Review the notebook for inconsistencies between the text and the printed results. | Kept the limitations (12 locations, green-biased network, unbalanced splits, incomplete green-space source, under-prediction of extreme nights, 2026 bias to monitor) and the improvement ideas; fixed a few sentences in the markdown that did not match the outputs. |

## Code reviews to come (submission 3)

Each member can submit their part to the AI for a review and suggestions of better models. Log every review in your table above.

| member | code to review | review asked |
|---|---|---|
| Chloé | data-preparation additions (buildings, missing gardens) | bugs, readability, data leakage |
| Dorian | evaluation metrics and risk maps | correctness of the metrics, map design |
| Marin | advanced models (Random Forest, gradient boosting, MLP) | better-suited models, hyper-parameter tuning |
| Violette | model training and tuning | leave-one-station-out selection, calibration |
