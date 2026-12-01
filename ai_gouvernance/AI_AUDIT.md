# AI audit

## How we used AI

We used an AI assistant (Claude) as a coding partner:
- **Code review**: cleaning and restructuring our draft notebooks (cells, comments, English), and spotting bugs. Examples: the missing area of the two woods, and fake rows created by copying one station's weather to other arrondissements.
- **Modelling suggestions**: the urban − rural target to avoid leakage, a better-suited baseline (Ridge), and a first non-linear model (gradient boosting).
- **Writing support**: part of the final notebooks and report.

Prompts are logged per member in `PROMPT_LOG.md`.

## What the team checks

- [ ] Re-run both notebooks and compare the figures with the report.
- [ ] Validate the choices: rural station (Melun), 3 °C threshold, features used.
- [ ] Check the physical reading of the results.
- [ ] Re-read and adapt the report wording.

## Known limitations

- Only 12 weather stations; arrondissements without a station rely on the model.
- The green-space layer misses the State gardens (Luxembourg, Tuileries, Jardin des Plantes).
