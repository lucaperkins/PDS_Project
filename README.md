# DVF Hauts-de-Seine (92), 2021-2025

Final project of "Programming for Data Science" (ESILV, instructor: Hugo Alatrista-Salas).
We follow the KDD process on the French property sales (DVF) of the Hauts-de-Seine: exploration, cleaning, four analysis queries (grouping, pattern mining, temporal forecast, spatial clustering) and an interactive dashboard.

## Team

- Luca PERKINS (leader)
- Faizan NORAT
- Océane de GENTILE
- Myriam SAAID

## Dataset

DVF (*Demandes de valeurs foncières*): the property sales recorded by the French tax administration (DGFiP), département 92 (Hauts-de-Seine), one file per year from 2021 to 2025.

- **Source:** data.gouv.fr, ["Demandes de valeurs foncières géolocalisées"](https://www.data.gouv.fr/datasets/demandes-de-valeurs-foncieres-geolocalisees) (the geolocated version of the DGFiP file).
- **Licence:** Licence Ouverte / Open Licence version 2.0 (Etalab), as stated on the dataset page.
- **Size:** 346,248 rows and 40 columns in the five raw files, for 139,098 distinct sales in 36 communes, from 1 January 2021 to 31 December 2025.
- **What one row means:** one lot or parcel of a sale, not one sale. `id_mutation` identifies the sale and its price (`valeur_fonciere`) is repeated on each of its rows.

The raw files are not committed (they are in `.gitignore`). The cleaned table is committed in `data/processed/dvf_92_clean.csv`.

## How to run

1. Create a virtual environment and install the dependencies (tested with Python 3.12):
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```
2. Download the Hauts-de-Seine (92) file of each year from the dataset page above and save the five files as `data/raw/2021-92.csv`, `data/raw/2022-92.csv`, `data/raw/2023-92.csv`, `data/raw/2024-92.csv` and `data/raw/2025-92.csv`.
3. Open `PDS_notebook.ipynb` and run all the cells. The last cell (`main`) runs the whole pipeline (load, explore, clean, the four queries, the figures) and then launches the dashboard.
4. The dashboard opens at <http://127.0.0.1:8050>. The `main` cell keeps running while the server is up: use the stop button of the cell to stop it. If the port 8050 is already used, stop the previous run first.

The dashboard also writes a standalone copy, `PDS_dashboard.html`. The map tiles are loaded from the internet, so the map needs a connection.

## Repository structure

```text
README.md                 this file
requirements.txt          dependencies
PDS_notebook.ipynb        final notebook (all methods are functions, main at the end)
PDS_dashboard.html        standalone export of the dashboard (written by launch_dashboard)
data/raw/                 raw DVF files (not committed)
data/processed/           cleaned sales file produced by clean_data
results/                  dashboard export in PDF (Dashboard.pdf)
slides/                   presentation (PDF)
scratch/                  exploration notebook used to decide the cleaning (EDA.ipynb), not part of the pipeline
```

## Functions of the notebook

Every method is a function with a comment header (`# Function`, `# Role`, `# Input`, `# Output`), and `main` calls them in order.

| Function | Role |
| --- | --- |
| `load_data` | read the five yearly files and stack them into one DataFrame |
| `explore_data` | one line per column (type, missing values, distinct values, min, max) and global statistics |
| `flag_outliers_iqr` | flag the price outliers inside a commune and a type of property (IQR fences) |
| `clean_data` | apply the 11 cleaning steps and print the number of rows after each one |
| `query_grouping` | Query 1: median price per m² by commune, year and type of property |
| `query_patterns` | Query 2: discretization, `apriori` and association rules |
| `compute_errors` | helper of Query 3: MAE and MAPE |
| `query_temporal` | Query 3: monthly series, Prophet forecast against a seasonal-naive baseline |
| `query_spatial` | Query 4: K-means on position and price per m² |
| `build_figures` | build the four Plotly figures of the dashboard |
| `launch_dashboard` | build the Dash page (figures + descriptions), save the HTML copy and start the app |
| `main` | run the full pipeline |

## Pipeline (KDD)

**Selection and exploration.** The raw data mixes housing with cellars, parking spaces, land and commercial premises, and a sale can have several rows. `explore_data` and the EDA showed 29,280 exact duplicates (8.5%), 13 columns more than 95% empty, a price repeated on every row of a sale, and some impossible coordinates (latitude up to 83°).

**Cleaning and transformation.** We keep the sales of exactly one apartment or one house (`Vente` and VEFA), so that one row is one sale and the price per m² is well defined. We drop the sales without price or surface and the surfaces under 10 m², compute `price_m2` = `valeur_fonciere` / `surface_reelle_bati`, and convert the dates. The outliers (price under 1,000 € per m² or above an IQR fence computed inside each commune and type) are **flagged** in `is_price_outlier`, not removed, and the coordinates outside the department box are set to missing while the sale is kept. Each decision and its reason is in the notebook (section "Cleaning decisions").

| Step | Rows removed | Rows (or sales) left |
| --- | --- | --- |
| Raw data (5 files) | | 346,248 rows, 40 columns |
| 1. Duplicates | 29,280 | 316,968 rows |
| 2. Empty columns | 14 columns | 26 columns |
| 4. Vente and VEFA, apartments and houses | 197,621 rows | 119,347 rows (107,472 sales) |
| 5. Exactly one dwelling | | 103,195 sales |
| 6. Missing price or surface | 42 | 103,153 sales |
| 7. Surface under 10 m² | 134 | 103,019 sales |
| 9. Price outliers | none removed, 1,109 flagged | 103,019 sales |
| 10. Wrong coordinates | none removed, 114 set to missing | 635 sales without coordinates |
| **Clean data** | | **103,019 sales, 32 columns** |

**Data mining and interpretation.** The four queries below all work on the same 101,910 sales (the flagged ones left out). Query 4 uses the 101,292 of them that have coordinates.

## Queries and findings

| Query | Technique | Main finding |
| --- | --- | --- |
| 1. Grouping | `groupby` / `agg` (median price per m² by commune, year and type) | Prices differ a lot between communes: apartments cost about 10,400 to 11,500 € per m² in Neuilly-sur-Seine against about 4,400 to 4,800 € in Gennevilliers. For the department, the apartment median rose from 7,065 € (2021) to 7,169 € (2022), then fell to 6,455 € (2025). 62 of the 360 groups have fewer than 30 sales, so their medians are not reliable. |
| 2. Pattern mining | `apriori` + association rules (`min_support` 0.02, confidence ≥ 0.5, lift ≥ 1.3) | 858 frequent itemsets and 143 rules. A large dwelling (over 120 m²) with no cellar or parking is a house in 96% of the cases (lift 8.5). 87% of the sales in Neuilly-sur-Seine are in the top price quartile, against 25% for the whole department (lift 3.5). Only 6 communes reach the minimum support. |
| 3. Temporal | Prophet (default and multiplicative seasonality) against a seasonal-naive baseline, trained on 2021-2024 and tested on 2025 | Multiplicative Prophet is the best on 2025 (MAE 211, MAPE 12.5%), ahead of the seasonal naive (240, 14.4%) and of default Prophet (579, 38.7%). The forecast for 2026 is about 19,900 sales, with a peak in July (about 2,400) and a low in August (about 1,150). One test year only and a small gap with the baseline: it is an indication, not a reliable gain. |
| 4. Spatial | K-means (k = 6) on scaled latitude, longitude and price per m² | Six zones whose median price goes from 5,778 € per m² (cluster 0, around Colombes) to 13,042 € (cluster 5, around Neuilly-sur-Seine), with clusters 3 and 4 at about 8,500 € (Levallois-Perret, Boulogne-Billancourt). The price is one of the features, so the zones are similar in price by construction. |

The detailed question, method, parameter choices, results and limits of each query are in the Markdown cell before its code in the notebook.

## Dashboard

The dashboard is a [Dash](https://dash.plotly.com/) page with the four figures, one per query, each followed by a short description:

1. Query 1: median price per m² by commune, 2021 to 2025, one panel for apartments and one for houses (click a commune in the legend to hide it).
2. Query 2: the 15 association rules with the highest lift.
3. Query 3: monthly number of sales, the three forecasts of 2025 and the forecast of 2026.
4. Query 4: map of the sales coloured by cluster (a random sample of 20,000 sales keeps it fast).

**To launch it:** run the `main` cell of the notebook, then open <http://127.0.0.1:8050>.

**Evidence of the result:**
- `results/Dashboard.pdf`: the dashboard exported to PDF.
- `PDS_dashboard.html`: the standalone copy, to open in a browser (internet needed for the map tiles).
