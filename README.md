# DVF Hauts-de-Seine (92), 2021-2025

Final project of "Programming for Data Science" (ESILV, instructor: Hugo Alatrista-Salas).

## Team

- Luca PERKINS (leader)
- Faizan NORAT
- Océane de GENTILE
- Myriam SAAID

## Dataset

DVF (Demandes de valeurs foncières): French property sales, département 92 (Hauts-de-Seine), one file per year from 2021 to 2025.
Source: data.gouv.fr, "Demandes de valeurs foncières géolocalisées". 346,248 rows and 40 columns in the raw files.
One row is one lot or parcel of a sale; `id_mutation` identifies the sale.

TODO: add the exact download link and the licence.

## How to run

1. Create a virtual environment and install the dependencies:
   `python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt`
2. Put the five raw files (`2021-92.csv` to `2025-92.csv`) in `data/raw/`.
3. Open `Perkins_notebook.ipynb` and run all cells. The last cell (`main`) runs the full pipeline and launches the dashboard.

## Repository structure

```text
README.md                 this file
requirements.txt          dependencies
Perkins_notebook.ipynb    final notebook (all methods are functions, main at the end)
data/raw/                 raw DVF files (not committed)
data/processed/           cleaned sales file produced by clean_data
scratch/                  personal experiments (not part of the deliverable)
results/                  figures, dashboard export (HTML/PDF), screenshots
slides/                   presentation (PDF)
```

## Pipeline (KDD)

TODO: one paragraph on the cleaning decisions (duplicates, one row per sale, filters, dropped columns) with the before/after table.

## Queries and findings

| Query | Technique | Main finding |
| --- | --- | --- |
| 1. Grouping | groupby / agg | TODO |
| 2. Pattern mining | apriori + association rules | TODO |
| 3. Temporal | Prophet forecast vs baseline | TODO |
| 4. Spatial | spatial clustering | TODO |

## Dashboard

TODO: screenshot in `results/` and how to launch it.
