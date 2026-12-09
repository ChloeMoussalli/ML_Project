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


### AI Audit — Urban Morphology from Geometries

* **Initial AI draft issues:**
  * Aggregated green spaces, roads, and water by arrondissement from attribute columns instead of geometries.
  * Left `Superficie totale réelle` empty for the Bois de Boulogne and Bois de Vincennes (~1,700 ha combined), making the 12th and 16th arrondissements appear mostly mineral.
  * Used arrondissement averages rather than local station surroundings (hundreds of metres) and duplicated station weather data across stationless arrondissements.

* **Corrections (reviewed by Violette):**
  * Rebuilt layers from polygons and computed urban morphology within circular buffers around each point of interest.

* **Known limitation & next step:**
  * `espaces_verts` covers only City of Paris green spaces, omitting State- or Senate-managed parks (Jardin du Luxembourg ≈ 23 ha, Tuileries, Jardin des Plantes) and resulting in ~3% green cover within 500 m of the Luxembourg station.
  * Official data is kept as-is for now; adding these parks from OpenStreetMap would be a great way of improving our project to gain accuracy

* In 03_model_dvlp_experimentation.ipynb, the main issues are methodological: models appear to be trained on 1990–2014 only, without refitting on train + validation before the test, and repeated tuning on 2015–2019 may overadapt feature selection, hyperparameters, and ensemble weights. The internal early stopping should also be checked, as it may mix time periods. Finally, some target-day weather variables may only become available after the predicted night, so the prediction task should be clearly defined as either retrospective estimation or true forecasting.