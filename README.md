# Predicting the night-time Urban Heat Island of Paris

ESILV — Machine Learning project (EVD 1)
Violette MESLON · Chloé MOUSSALLI · Marin MONJALOUS · Dorian OUCHET

We predict the **night-time Urban Heat Island (UHI)** of Paris, i.e. how much warmer a Paris location is than the countryside at night:

$$\Delta T_{night} = T_{min}^{Paris\ station} - T_{min}^{rural\ (Melun)}$$

The model only uses **physical drivers**: regional weather measured in the countryside (wind, sunshine, humidity, pressure, rain, heat of the previous days), the season, and the urban morphology around the location (green cover, road cover, avenues, distance to water and to the centre). It never sees a Paris temperature. Because the morphology is computed on a 250 m grid covering the whole city, the trained model can estimate the heat-island risk of **every arrondissement**, including the ones without a weather station.

## Repository structure

```
data/
  raw/          original open-data files (Météo-France, opendata.paris.fr, PVGIS)
  processed/    outputs of the notebooks (modelling table, grid features, results)
notebooks/
  data_preparation.ipynb         submission 2 — cleaning, target, morphology features
  baseline_implementation.ipynb  submission 2 — baselines, evaluation, risk map
report/
  Report_Week_1.pdf              submission 1 — project specification
  Report_Submission_2.tex        submission 2 — data preparation and baseline (LaTeX, Overleaf-ready)
  figures/                       figures produced by the notebooks
ai_gouvernance/                  prompt log and AI audit
```

## How to run

```bash
pip install -r requirements.txt
cd notebooks
jupyter nbconvert --to notebook --execute --inplace data_preparation.ipynb          # ~5 min (geometry)
jupyter nbconvert --to notebook --execute --inplace baseline_implementation.ipynb
```

## Data sources

| data | source |
|---|---|
| Daily weather, Paris stations (dept 75) | [meteo.data.gouv.fr](https://meteo.data.gouv.fr/datasets/6569b51ae64326786e4e8e1a) — `Q_75_*_RR-T-Vent` |
| Daily weather, rural reference Melun (77306001) | same dataset — `Q_77_*_RR-T-Vent` and `Q_77_*_autres-parametres`, filtered on Melun |
| Green spaces | [opendata.paris.fr — espaces_verts](https://opendata.paris.fr/explore/dataset/espaces_verts/) |
| Road footprints | [opendata.paris.fr — denominations-emprises-voies-actuelles](https://opendata.paris.fr/explore/dataset/denominations-emprises-voies-actuelles/) |
| Canals | [opendata.paris.fr — plan-de-voirie-voies-deau](https://opendata.paris.fr/explore/dataset/plan-de-voirie-voies-deau/) |
| Arrondissement boundaries | [opendata.paris.fr — arrondissements](https://opendata.paris.fr/explore/dataset/arrondissements/) |
