# Prompt log

Record of the prompts given to AI assistants during the project, with the date, the tool and what was kept.

| date | member | tool | prompt (summary) | what was produced | kept / changed |
|---|---|---|---|---|---|
| 2026-12-01 | Violette | Claude (Claude Code, agent mode) | "Analyse the dataset and what has been done in the GitHub repo, then finish submission 2. Clean the data-prep code: split it into cells, add `#` comments, write everything in English. Baseline: predict the temperature, then deduce the heat island. Do not use the air density (leakage). Rethink the target definition. Consider working per night instead of per day. Add a real ML dimension." The assistant also read the team notes (Google Doc, tabs "Onglet 1" and "notes"). | Rewritten `data_preparation.ipynb` and `baseline_implementation.ipynb`; new rural reference station (Melun) and arrondissement boundaries in `data/raw`; geometry-based morphology features; submission-2 report (`report/Report_Submission_2.tex`); README and requirements. | To be reviewed by the team, see `AI_AUDIT.md`. |
