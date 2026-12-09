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
| | | | |
| | | | |

## Code reviews to come (submission 3)

Each member can submit their part to the AI for a review and suggestions of better models. Log every review in your table above.

| member | code to review | review asked |
|---|---|---|
| Chloé | data-preparation additions (buildings, missing gardens) | bugs, readability, data leakage |
| Dorian | evaluation metrics and risk maps | correctness of the metrics, map design |
| Marin | advanced models (Random Forest, gradient boosting, MLP) | better-suited models, hyper-parameter tuning |
| Violette | model training and tuning | leave-one-station-out selection, calibration |
