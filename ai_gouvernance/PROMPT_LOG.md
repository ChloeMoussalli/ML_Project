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
| | | | |
| | | | |

## Dorian

| date | tool | prompt (summary) | what was kept / changed |
|---|---|---|---|
| | | | |
| | | | |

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
