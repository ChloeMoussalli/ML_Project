# AI audit

How AI assistance was used in the project, what was checked by the team, and the remaining risks.

## Submission 2 — data preparation and baseline (2026-12-01)

**Tool:** Claude (Claude Code, agent mode), used by Violette. The prompt is in `PROMPT_LOG.md`.

**What the AI did**
- Read the existing notebooks, the raw data and the team notes, and listed the problems of the first draft:
  - the green area of the Bois de Boulogne and the Bois de Vincennes was missing (empty `Superficie totale réelle`);
  - the weather of one station was copied to arrondissements without a station, which created fake rows;
  - the PVGIS typical meteorological year was joined on (month, day) as if it were real weather;
  - the target was the Paris temperature itself, with lagged Paris temperatures as inputs (leakage).
- Proposed the new target, the night-time UHI = Tmin(Paris station) − Tmin(Melun, rural), and downloaded the Melun data and the arrondissement boundaries from the official open-data portals (meteo.data.gouv.fr, opendata.paris.fr).
- Wrote the code of both notebooks, ran them end to end, and drafted the report.

**What the team must check before submitting**
- [ ] Re-run both notebooks from scratch (`data_preparation.ipynb`, then `baseline_implementation.ipynb`) and compare the figures with the report.
- [ ] Check the choice of the rural station (Melun) and of the 3 °C threshold for a "strong" heat-island night.
- [ ] Check the physical reading of the Ridge coefficients (report section 5).
- [ ] Re-read the report and adapt the wording; it must reflect the team's own understanding.

**Known risks and limitations**
- The local metric projection is an approximation (error < 1 % at the scale of Paris).
- The green-space layer misses the State gardens (Luxembourg, Tuileries, Jardin des Plantes). This is documented, not corrected.
- Results rely on 12 stations; conclusions about arrondissements without a station are model extrapolations.
